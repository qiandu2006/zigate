# zigate

[English](README.md) · [中文设计](docs/design.md) · [English design](docs/design.en.md)

zigate 是一个计划用 **Zig 0.17.1** 实现的个人大模型网关。它为 Agent 提供本地模型入口，让你在同一会话中切换模型和 API 渠道，切回时优先使用原渠道和凭证。

**当前状态：技术设计阶段。** 首个可运行版本计划支持 OpenAI Chat Completions 和 Anthropic Messages 的同协议转发。下表是实现范围。

| 能力 | 设计 |
|---|---|
| 模型接入 | 直连官方 API 或兼容中转站，支持模型别名、SSE 和工具调用 |
| 路由 | 支持手动指定渠道、按优先级选择及会话亲和 |
| 容错 | 在安全重放条件下有限重试和切换，保留每次尝试的记录 |
| 缓存 | 保留上游缓存参数与消息前缀，记录实际缓存读写量 |
| 计费 | 按模型、渠道和上游尝试统计 Token 与估算费用 |
| 部署 | 单进程、JSON 配置、内嵌 SQLite，默认仅监听本机 |

Emacs 可通过 ACP 连接 Agent，再由 Agent 调用 zigate。Agent 管理会话、工具执行和 MCP。zigate 负责模型协议、渠道选择和请求计量。上游缓存是否命中由供应商决定。

## 路线图

1. **v0.1** 原生协议转发、流式输出、手动渠道切换和取消。
2. **v0.2** 常用跨协议转换、会话亲和、故障转移和 SQLite 计量。
3. **v0.3** Gemini、成本感知路由、熔断及本地统计面板。
4. **v1.0** 协议兼容性、跨平台、长连接稳定性与性能验收。

## 许可

项目采用 **MIT + NO CLAUDE（MITNC-1.0）**，标识为 `LicenseRef-MITNC-1.0`。适用范围及限制以 [LICENSE](LICENSE) 全文为准。
