# zigate

[简体中文](README.zh-CN.md) · [English design](docs/design.en.md) · [中文设计](docs/design.md)

zigate is a personal LLM gateway designed for **Zig 0.17.1**. It gives an agent one local endpoint for switching models and API channels within a conversation. When you switch back to a model, zigate prefers its previous channel and credential.

**Status: design stage.** The first runnable milestone targets native forwarding for OpenAI Chat Completions and Anthropic Messages. The table describes planned capabilities.

| Capability | Design |
|---|---|
| Model access | Official APIs and compatible relays, model aliases, SSE and tool calls |
| Routing | Explicit channel selection, ordered candidates and session affinity |
| Recovery | Bounded retries and failover when safe to replay, with per-attempt records |
| Caching | Preserve upstream cache controls and message prefixes. Record reported cache usage. |
| Metering | Report tokens and estimated charges by model, channel and upstream attempt |
| Deployment | Single local process with JSON configuration and embedded SQLite |

Emacs can connect to an agent through ACP, and the agent can call zigate. The agent owns conversations, tool execution and MCP. zigate handles protocol compatibility, routing and metering. Cache hits depend on the upstream provider.

## Roadmap

1. **v0.1** Native protocol forwarding, streaming, manual channel selection and cancellation.
2. **v0.2** Common protocol conversions, session affinity, failover and SQLite metering.
3. **v0.3** Expand protocol and provider support, including Gemini. Add cost-aware routing, circuit breaking and a local dashboard across configured model channels.
4. **v1.0** Protocol compatibility, cross-platform validation, stream stability and performance tests.

## License

The project uses **MIT + NO CLAUDE (MITNC-1.0)**, identified by `LicenseRef-MITNC-1.0`. See [LICENSE](LICENSE) for the full terms.
