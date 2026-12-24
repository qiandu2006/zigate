# zigate technical design

Review draft 0.1 · 2026-12-24 · [中文设计](design.md) · [README](../README.md)

**Use a single agent to switch models within a conversation. When switching back, prefer the previous channel and credential. Record the routing decision, usage, cost, and point of failure for each request.**

This document specifies planned behavior. Performance figures are acceptance targets pending measurement.

## 1. Switching models in a conversation

Emacs connects to one agent through the Agent Client Protocol (ACP). A user reads code with model A, reviews it with B, then returns to A for edits. The agent owns the conversation and tool history. Each request supplies a model, a stable session ID and replayable messages. The gateway can restore routing without storing source files.

| Turn | Input | Target | Expected decision |
|---|---|---|---|
| 1 | Session s1, A | relay1 / k1 | Select by priority and bind after success |
| 2 | s1, B | relay2 / k2 | Bind B and retain A's binding |
| 3 | s1, A | relay1 / k1 | Restore the binding and read upstream cache usage |
| 4 | s1, A, relay1 connection fails | relay3 / k3 | Fail over only to an authorized equivalent deployment |
| 5 | s1, A, explicitly pinned to relay1 | relay1 only | Return an error if relay1 is unavailable |

Switches take effect at request boundaries. In-flight streams keep their selected model. Clients without a session ID can still make requests, with affinity disabled. Restoring a binding only restores routing. Prefix changes, cache expiry and relay-side account assignment can still cause misses.

- The agent owns ACP, message history, context compression, MCP, tool approval and execution. The gateway forwards tool definitions, calls and results.
- Deploy a single-user process bound to 127.0.0.1 by default. Use Zig 0.17.1, JSON configuration, embedded SQLite and a static management page. Validate Linux x86_64 first and macOS arm64 next.
- Start with API keys. Personal subscriptions require a separate design once an official authorization mechanism is verified. Multi-tenancy, clustering, vector databases, full-response caching and semantic caching are out of scope.
- The project uses MIT + NO CLAUDE 1.0, identified by `LicenseRef-MITNC-1.0`. Section 2 defines excluded parties and reserved rights. Messages compatibility can be developed with local mock servers and synthetic fixtures. See [LICENSE](../LICENSE).

## 2. Architecture and request lifecycle

```mermaid
flowchart TD
    A["Agent"] --> B["Local authentication and validation"]
    B --> C["Select model, channel and credential"]
    D["Read-only configuration snapshot"] --> C
    E["Session bindings and cooldown state"] --> C
    C --> F{"Matching protocol and capabilities?"}
    F -->|Yes| G["Forward or rewrite target model"]
    F -->|Conversion needed| H["Validate and translate fields"]
    G --> I["Connection pool and upstream request"]
    H --> I
    I --> J["Forward or translate response events"]
    J --> A
    J -.-> K["Usage queue"]
    K --> L[("SQLite")]
    L --> M["Local dashboard"]
```

1. Assign a request ID, validate the local token, body size, protocol and model, and pin the configuration version. Give each upstream attempt its own attempt number.
2. Filter candidates by capability, authorization and availability. Rank eligible targets and record the reason, such as explicit, binding, priority or fallback. Fail locally if no target matches.
3. Retain message and tool ordering and extension fields on the native path. Rewrite only the target field when resolving an alias and recalculate body length. Reject duplicate top-level model fields. Translate other requests through an intermediate representation (IR).
4. Validate completed non-streaming responses before delivery. Forward valid stream events as they arrive. Committing downstream headers closes the failover window.
5. Record completion, upstream failure, cancellation or unknown outcome. Meter each attempt, update the binding after successful completion and release resources.

| Resource | Ownership and limit | Exhaustion behavior |
|---|---|---|
| Configuration snapshot | Validate before atomic publication. Reclaim after the last reader releases it. | Retain previous snapshot on validation error |
| Request memory | Request-local arena. Default body limit 16 MiB and total in-flight body budget 128 MiB. | Reject oversize bodies with 413 and refuse new reservations when the aggregate budget is exhausted |
| Stream buffers | Bounded per direction. Reuse or free chunks as they are forwarded. | Pause upstream reads and cancel on timeout |
| Connection pools | Isolated by origin, proxy, TLS settings and identity. Default total concurrency 16. | Return 429 when full |
| Binding table | In memory, at most 4096 entries, default idle expiry 60 minutes. | Evict least recently used bindings. Select again after restart. |
| Usage queue | Dedicated SQLite writer, at most 4096 entries. | Count dropped records and expose the accounting gap |

The request arena holds data with request lifetime. Stream chunks have bounded lifetimes. Usage records own their data independently of the request arena.

## 3. Configuration and interfaces

A **model** is the logical selection presented to the caller. A **channel** defines an upstream origin and protocol. A **deployment** maps a model to its upstream name on a channel. A **credential** belongs to one channel. A model can have multiple deployments, and a deployment can use multiple authorized credentials.

```json
{
  "version": 1,
  "listen": "127.0.0.1:8787",
  "token_env": "ZIGATE_TOKEN",
  "channels": [
    {"id":"relay1","origin":"https://one.example.org","protocol":"chat","keys":[{"id":"k1","env":"RELAY1_KEY"}]},
    {"id":"relay3","origin":"https://three.example.org","protocol":"chat","keys":[{"id":"k3","env":"RELAY3_KEY"}]}
  ],
  "models": [
    {"id":"A","aliases":["coding"],"capabilities":["text","tools","stream"],
     "deployments":[
       {"channel":"relay1","upstream":"model-a","priority":10},
       {"channel":"relay3","upstream":"vendor/model-a","priority":20}
     ]}
  ],
  "routing":{"max_attempts":2,"cross_model":false,"binding_idle_s":3600},
  "timeouts_ms":{"connect":5000,"first_event":60000,"idle":90000,"total":600000}
}
```

Reject duplicate IDs and aliases, dangling references, missing secrets, invalid timeouts, unknown protocols and non-local plaintext origins. An origin contains scheme, host and port. Configure a path prefix separately. Disable automatic cross-origin redirects. All upstream destinations come from configuration.

```bash
curl -N http://127.0.0.1:8787/v1/chat/completions \
  -H "Authorization: Bearer $ZIGATE_TOKEN" \
  -H 'Content-Type: application/json' \
  -H 'X-Zigate-Session: s1' \
  -d '{"model":"coding","stream":true,"messages":[{"role":"user","content":"Explain this function"}]}'
```

| Endpoint or field | Contract |
|---|---|
| GET /v1/models | Enabled logical models and capabilities |
| POST /v1/chat/completions, /v1/responses | Separate OpenAI protocol handlers |
| POST /v1/messages | Anthropic Messages |
| POST /v1beta/models/{model}:generateContent, :streamGenerateContent | Gemini, with model selection in the path |
| X-Zigate-Session | Optional opaque local session ID. Logs use a keyed digest. |
| X-Zigate-Channel, X-Zigate-Credential | Optional hard constraints. Credential aliases require an explicit channel. |
| X-Zigate-Request-Id | Response correlation ID |
| GET /admin/v1/status, /requests, /usage | Local management API with a separate token and paginated results |
| POST /admin/v1/reload | Validate and publish configuration. Errors include field paths with sensitive values redacted. |

Prefer headers for selection. Clients without custom headers can use configured aliases pinned to a channel. Consume local authentication and routing headers, allowlist upstream headers and inject the selected credential. The management page is read-only by default. Apply channel changes through configuration reload.

## 4. Protocol compatibility and stream handling

| Capability | Native path | Translation |
|---|---|---|
| Text, conversation, system instructions | Preserve original structure | Preserve ordering and instruction hierarchy. Reject unrepresentable inputs. |
| Images | Preserve fields | Require an encoding and media type supported by the target |
| Parallel tool calls | Preserve IDs and deltas | Demultiplex by index and keep stable associations with results |
| Reasoning signatures and provider-specific tools | Preserve fields | Return 422 with the field path if no equivalent exists |
| Server-side conversation references | Pin deployment and credential | Require replayable history to migrate |
| Usage | Preserve original fields | Normalize reported counts and mark missing values unknown |

Start with native forwarding. Next, implement bidirectional Chat and Messages conversion and the stateless Responses subset targeting Chat and Messages. Then add native Gemini and bidirectional Chat conversion. Reject unverified conversions before upstream dispatch.

The streaming state machine waits for the response, reads events, delivers deltas and records completion or interruption. HTTP chunks can split SSE events or UTF-8 sequences. Handle CRLF, blank lines, multiline data and comments. Recognize protocol-specific terminal events and treat premature EOF as interruption. Assemble tool arguments by index and validate JSON when complete. Interleaved fragments 0a, 1a, 0b and 1b produce 0a+0b and 1a+1b with separate IDs. A missing terminal marker must not produce a synthetic success.

## 5. Routing, recovery and caching

Apply explicit constraints, capability and authorization filters, valid bindings, optional cost routing, static priority and stable ID in order. Lower numeric priority wins. The binding key includes local identity, session, canonical model and upstream protocol. The value stores deployment, credential version and last successful use. Revalidate bindings after reload. Serialize initial selection briefly per key, release the lock before network I/O and prevent stale completions from overwriting newer bindings.

| Condition | Behavior |
|---|---|
| Connection failure before sending request | Try an equivalent deployment within the shared deadline and attempt limit |
| 400, 403 or 404 | Return the original protocol error |
| 401 | Flag the credential and prompt for configuration review |
| 429 | Honor Retry-After and the provider's limit scope |
| Explicitly retryable transient failure | Retry with backoff only when replay is allowed and downstream response is uncommitted |
| Timeout after sending, before receiving a response | Record outcome_unknown by default. The attempt may have incurred charges. |
| Interrupted committed stream | Report interruption in protocol or close the connection |
| Client cancellation | Cancel upstream, stop retries and preserve known usage |

Allow at most two attempts per logical request. The circuit breaker opens for 30 seconds after three consecutive connection failures, then allows one probe. Exclude client cancellations and input errors. Return 503 when no deployment is available or 429 when limits are the only blocker.

Preserve session affinity, system and tool prefixes and cache-control fields. Measure cache hits from upstream usage. Store per-segment digests and lengths for prefix diagnostics. These identify changes visible to the gateway. Cross-model fallback is off by default and requires both capability and data-destination checks when enabled.

## 6. Metering and reconciliation

Meter per upstream attempt. Count logical requests independently. Partition input into ordinary input I, cache reads R and separately billed cache writes W. Track output as O. Keep provider-specific billing tiers separate. Rates are per million tokens.

**Estimated cost = (I × input rate + R × read rate + W × write rate + O × output rate) × channel multiplier × FX rate ÷ 1,000,000.**

Use wide integers and fixed-point rates, then round to the target currency's micro-unit. Persist the rate version and original currency amount. Mark missing usage, rates or FX as unknown. For 100,000 input tokens including 95,000 cache reads and 1,000 output tokens, rates of 2, 0.2 and 10 USD yield **USD 0.039**. If an earlier attempt has an unknown outcome, show the known charge and the pending attempt.

| SQLite table | Key and fields |
|---|---|
| requests | request_id, start time, session digest, logical model, configuration version, outcome |
| attempts | (request_id, attempt_no), channel, credential alias, routing reason, status, first-content latency, total duration |
| usage | (request_id, attempt_no), token categories, source, rate version and amounts |
| prices | (deployment ID, effective time), token rates, multiplier, currency, FX |

Index time, model and channel. A single writer commits every 100 records or 250 ms. Write related records in one transaction and update idempotently. Retain detail for 90 days by default. A crash may lose uncommitted records. Disk failures degrade statistics while forwarding continues. Budget alerts are advisory by default.

- Cache hit rate divides known read tokens by known input tokens. Show usage coverage separately and leave a zero denominator undefined.
- Measure first-content latency to visible content or tool-argument deltas. Exclude heartbeats, handshakes and empty role events. Report generation speed only when the generation interval can be measured.
- Apply cost routing only among equivalent candidates without a valid binding. Estimate from comparable usage and fall back to priority when history is insufficient. Unknown prices remain unknown.

## 7. Feature inventory and milestones

| Module | P0 Core | P1 Full personal edition | P2 Optional |
|---|---|---|---|
| M01 Protocols | F01 HTTP, F02 Chat and Responses, F03 Messages, F05 translation, F06 streaming | F04 Gemini | |
| M02 Resources | F07 model aliases, F08 channels, F09 credentials, F10 deployments | | |
| M03 Routing | F11 manual selection, F12 priority, F13 session affinity | F14 cost routing | F15 adaptive routing |
| M04 Recovery | F16 bounded retries, F17 failover, F19 rate limits | F18 circuit breaker | |
| M05 Caching | F20 cache fields, F21 prefix preservation, F22 cache usage | F23 miss diagnosis | |
| M06 Billing | F24 pricing, F25 estimated costs | F26 budgets and available allowances | |
| M07 Observability | F27 request logs, F29 persistence | F28 latency percentiles | |
| M08 Management | F30 configuration, authentication and reload | F31 admin API, F32 single-page UI | |

| Milestone | Exit criteria | Person-days |
|---|---|---:|
| v0.1 | Native Chat and Messages, two mock channels, manual routing, cancellation and logs | 5–8 |
| v0.2 | All P0, switch-back, tools, failover and usage acceptance, followed by one week of trial use | 15–22 |
| v0.3 | All P1, Gemini integration, cost routing, circuit breaker and reconciled dashboard | 15–25 |
| v1.0 | Compatibility, platform, stability and performance acceptance | 10–15 |

The estimate totals 45–70 person-days for one developer familiar with Zig and reusing networking and SQLite libraries. Trial observation can overlap development. It excludes F15, complete upstream coverage and subscription integrations. Validate connection reuse, cancellable reads, stream flushing and SQLite linkage on Zig 0.17.1 before pinning libraries. References: [Zig downloads](https://ziglang.org/download/) and [Bifrost](https://github.com/maximhq/bifrost).

## 8. Acceptance tests

| Test | Procedure and expected result |
|---|---|
| T01 Routing | Replay the five-turn example and a request without a session. Targets match the table and the stateless request does not inherit a binding. |
| T02 Tools | Interleave two tool calls, return results in reverse order and resume generation. IDs and results remain associated without duplicate execution. |
| T03 Streaming | Split a multibyte, multiline event at every byte boundary. Output stays equivalent. Truncation does not appear successful. |
| T04 Recovery | Inject failures before connection, after send and after first event. Only the first fails over by default. |
| T05 Limits | Return 429 with Retry-After and cancel the client. Honor cooldown and stop all attempts on cancellation. |
| T06 Billing | Replay the pricing example with duplicate terminal events and missing usage. Record 39,000 microdollars once and identify unknown values. |
| T07 Reload | Rotate a key during streaming and then load invalid configuration. In-flight work keeps its snapshot, new work uses the replacement and invalid configuration is rejected. |
| T08 Isolation | Inspect echoed headers and persisted records. Local tokens, routing headers, raw session IDs, message bodies and plaintext credentials are absent. |
| T09 Resources | Combine slow clients, oversize bodies and a blocked writer. Memory stays bounded, cancellation works and accounting gaps are visible. |
| T10 Compatibility | Send a provider-only state reference or reasoning field. Native forwarding preserves it. Unsupported conversion fails before dispatch. |

### Performance

Use a local mock upstream, identical event sequences and connection-reuse conditions. Compare direct access, native forwarding and translation. Record CPU, OS, Zig version, optimization mode and commit. Warm up for 30 seconds, run each case three times for at least 60 seconds, and report sample count, P50/P95/P99, peak RSS, allocations and error rate.

| Scenario | Initial gate |
|---|---|
| 4 KiB body, 16 concurrent requests, warm connections | P99 time-to-first-content difference versus direct access ≤1 ms native, ≤5 ms translated |
| 128 KiB, 1 MiB and 10 MiB bodies with concurrency 1 and 8 | Report throughput and peak RSS. Check for unnecessary full-body copies. |
| 100 concurrent streams for 30 minutes | Raise the configured limit for the test. Mix slow readers and cancellations and verify connection cleanup. |
| 24 hours of repeated opens and cancellations | No crashes or reported leaks. Active requests and buffers return to idle levels. |

For individual stage timing, instrument parsing, routing, encoding and first-event forwarding using a monotonic clock. Consider SIMD, lock-free structures or custom allocators only for measured bottlenecks.

## 9. Decisions

1. Ship native forwarding first, followed by a stateless translation subset with explicit compatibility limits.
2. Honor explicit routing and valid session bindings. Keep cross-model failover disabled by default and preserve uncertainty in cost comparisons.
3. Publish the full MITNC-1.0 license at the repository root.
