# WaLiAPI 核心架构

> 依据 **main 分支实际代码**（版本 0.4.4，提交 `5c9f1ee`）梳理，不采用根目录 `waliapi_*_20260718.md` 与 `docs/waliapi-architecture.drawio`（后者描述的「出口统一 OpenAI Chat」已不成立）。
> 所有结论均标注代码位置；与 `AGENTS.md` 冲突处以代码为准。

## 0. 事实基线

| 项 | 实测值 | 取证 |
|:---|:---|:---|
| 版本 | 0.4.4（`package.json` / `Cargo.toml` / `tauri.conf.json` 三处一致） | — |
| Rust 后端规模 | `src-tauri/src` 约 13.6 万行 | `find src-tauri/src -name '*.rs'` |
| 前端规模 | `src` 约 2.55 万行，10 个页面 | `src/pages/` |
| 测试标注 | 1428 处 `#[test]` / `#[tokio::test]` | 全文检索 |
| 迁移文件 | 52 个，编号 001–053（**缺 049**） | `src-tauri/migrations/` |
| 物理表 | 35 张（含 1 张 FTS5 虚拟表 `kb_chunks_fts`） | `migrations/*.sql` |
| 桌面 Tauri 命令 | 173 个注册在 `invoke_handler` | [lib.rs](../src-tauri/src/lib.rs#L300-L478) |
| Web 管理面命令分发 | 179 个 `match cmd` 分支（与上表**手工双维护**） | [admin_routes.rs](../src-tauri/src/server/admin_routes.rs#L395-L459) |
| MCP 静态工具 | 29 个（KB 13 + Wiki 16）+ 动态 `software__*` | [mcp/handlers.rs](../src-tauri/src/services/mcp/handlers.rs#L127) |
| 内置安全规则 | 25 条（b001–b025） | [security/rules.rs](../src-tauri/src/security/rules.rs#L54) |

进程只有一个：**单 Axum Router + 单 SQLite**。四种鉴权域挂在同一端口 8777 上。

---

## 1. 全局分层图

```mermaid
flowchart TB
    subgraph CALLER["调用方"]
        direction LR
        U1["OpenAI SDK<br/>Chat Completions / Responses"]
        U2["Anthropic SDK / Claude Code<br/>Messages"]
        U3["MCP 客户端<br/>Claude Desktop 等"]
        U4["浏览器<br/>Web 管理面板 SPA"]
        U5["桌面 Webview<br/>tauri://localhost"]
    end

    subgraph AXUM["Axum HTTP 服务 · 127.0.0.1:8777 · server/router.rs"]
        direction TB
        M1["数据面 /v1/* · /health<br/>API Key 鉴权 · 宽松 CORS · X-Request-Id"]
        M2["服务面 /api/kb/* · /api/wiki/*<br/>require_admin"]
        M3["MCP /mcp<br/>require_mcp"]
        M4["管理面 /admin/api/*<br/>会话 Cookie + CSRF"]
        M5["静态资源 SPA fallback<br/>rust-embed · 仅 embed-web 构建"]
    end

    subgraph GATE["请求预处理 · server/handlers.rs"]
        direction LR
        G1["API Key 鉴权<br/>sk-waliapi-* + 配额"]
        G2["安全审计门<br/>security/gate.rs"]
        G3["语义缓存<br/>semantic_cache.rs"]
    end

    subgraph BRAIN["路由与执行 · core/ + endpoint_executor/"]
        direction LR
        B1["RoutePlan<br/>route_plan.rs"]
        B2["AttemptFlow<br/>attempt.rs"]
        B3["PlanExecutor<br/>plan_executor.rs"]
        B4["StreamSupervisor<br/>stream_supervisor.rs"]
        B5["Driver<br/>endpoint_executor/driver.rs"]
    end

    subgraph PROTO["协议层 · protocol/"]
        direction LR
        P1["CodecRegistry<br/>codec/registry.rs"]
        P2["directions<br/>双向转换"]
        P3["sse_bridge.rs<br/>上游 SSE 归一"]
        P4["responses/<br/>事件装配 + 续传"]
    end

    subgraph UP["上游 · endpoint_executor/mod.rs（新轨）/ adaptor/（旧轨）"]
        direction LR
        E1["URL 矩阵 + 鉴权矩阵<br/>bearer / x-api-key / query_key"]
        E2["reqwest 客户端池<br/>流式无总超时 / 阻塞分桶"]
        E3["adaptor::get_adaptor<br/>openai / claude / gemini / deepseek / custom"]
    end

    subgraph SVC["服务子系统 · services/"]
        direction LR
        S1["knowledge<br/>RAG 全链路"]
        S2["wiki<br/>文件 + DB 双存储"]
        S3["mcp<br/>29 工具"]
        S4["software<br/>外部软件对接"]
    end

    subgraph DATA["持久化"]
        direction LR
        D1["SQLite WAL<br/>35 表 · 迁移 001-053"]
        D2["data_dir/hnsw_indexes<br/>kb_&lt;id&gt;.hnsw"]
        D3["data_dir/wiki/&lt;project&gt;/<br/>Markdown + frontmatter"]
        D4["settings.json<br/>tauri-store / headless 文件"]
    end

    U1 --> M1
    U2 --> M1
    U3 --> M3
    U4 --> M4
    U5 --> M4
    M1 --> G1 --> G2 --> G3 --> B1
    M2 --> S1
    M2 --> S2
    M3 --> S3
    M4 -.->|"/admin/api/invoke"| CMD["commands/*<br/>173 个 Tauri command"]
    B1 --> B2 --> B3 --> B5
    B5 --> B4
    B5 --> P1
    B5 --> E1 --> E2
    P1 --> P2 --> P3
    S1 --> B5
    S2 --> E3
    S3 --> S1
    S3 --> S2
    CMD --> D1
    S1 --> D1
    S1 --> D2
    S2 --> D1
    S2 --> D3
    B5 --> D1
    G1 --> D1
    B5 -. 写日志/用量 .-> D1
    AXUM --> D4
```

要点：

- **数据面的协议多样性只体现在入口和最末端**：入口三种协议（Chat / Responses / Messages）由 `protocol/codec` 归一，出口按渠道声明的「原生端点」直连，不再强制统一成 OpenAI Chat。
- **两套转发实现并存**：`endpoint_executor/`（新轨，RoutePlan 驱动）与 `adaptor/` + `core/proxy.rs`（旧轨）。HTTP 数据面默认走新轨；KB RAG / Wiki 的内部模型调用仍直接调旧轨（见 §7）。

---

## 2. 请求入口与协议接入

### 2.1 路由清单（[server/router.rs](../src-tauri/src/server/router.rs#L69-L166)）

| 分组 | 路径 | 鉴权 | 说明 |
|:---|:---|:---|:---|
| 数据面 | `POST /v1/chat/completions` | `sk-waliapi-*` | OpenAI Chat |
| | `POST /v1/responses` | 同上 | OpenAI Responses（含 `previous_response_id` 语义） |
| | `GET /v1/responses/{id}/events` | 同上 | 断线续传回放，`offset` 起播 |
| | `POST /v1/messages` | 同上 | Anthropic Messages，body 上限 32 MB |
| | `POST /v1/messages/count_tokens` | 同上 | 原生 `count_tokens` 直连或本地估算 |
| | `POST /v1/embeddings` | 同上 | Embedding |
| | `GET /v1/models` | 同上 | 聚合渠道模型清单 |
| | `POST /v1/completions`、`/v1/images/generations`、`/v1/audio/*` | 同上 | **501 占位未实现**（[handlers.rs](../src-tauri/src/server/handlers.rs#L3892)） |
| | `GET /health` | 无 | 端口与运行状态 |
| 服务面 | `/api/kb/*`、`/api/wiki/*` | `require_admin` | 管理员 token，或降级到「已授权知识库的 API Key」 |
| | `/api/wiki/projects/{id}/assets/{token}/{*file}` | token 即凭证 | `<img>` 无法带 Bearer，单独装配 |
| MCP | `/mcp`（POST）、旧版 SSE | `WALIAPI_MCP_TOKEN` | API Key 仅可用无会话 POST |
| 管理面 | `/admin/api/auth/login`（公开）、`logout`、`check`、`change-password`、`change-username`、`invoke`、`events` | 会话 Cookie + `X-Requested-With` | [admin_routes.rs](../src-tauri/src/server/admin_routes.rs#L46-L54) |
| 静态 | 其余全部路径 | 无 | SPA fallback，仅 `embed-web` 构建内嵌 |

### 2.2 中间件与公共前置

```mermaid
flowchart LR
    REQ["HTTP 请求"] --> L1["DefaultBodyLimit 50MB<br/>messages 32MB"]
    L1 --> L2["request_id 中间件<br/>X-Request-Id &gt; Wali-Trace-Id &gt; UUIDv4<br/>回写响应头"]
    L2 --> L3["CORS 仅数据面<br/>服务面/管理面无宽松 CORS"]
    L3 --> L4["域鉴权<br/>API Key / ADMIN / MCP / 会话"]
    L4 --> L5["handler"]
```

`trace_id` 会随 `AuditedRequest` 贯通到 `request_logs.trace_id`，测试用端到端断言锁定「响应头 == 落库值」（[router.rs](../src-tauri/src/server/router.rs#L598-L672)）。

### 2.3 三个协议入口汇聚到一个出口

```mermaid
flowchart TB
    H1["handle_chat_completions<br/>handlers.rs:613"] --> C1["audit_original_with_headers<br/>安全门"]
    H2["handle_responses<br/>handlers.rs:3207"] --> C1
    H3["handle_messages<br/>handlers.rs:2301"] --> C1
    H4["handle_embeddings<br/>handlers.rs:3896"] --> C1
    C1 --> C2{"Block?"}
    C2 -->|是| X1["451 拒绝 · 不触上游"]
    C2 -->|否| C3["semantic_cache::lookup<br/>仅 chat 端点"]
    C3 -->|命中| X2["X-Cache: hit + 照常记账"]
    C3 -->|未命中| C4["maybe_route_plan<br/>handlers.rs:151"]
    C4 --> C5{"new_routeplan 开?"}
    C5 -->|是| C6["authorize_and_plan_with_accounts"]
    C5 -->|否| C7["legacy 旧轨<br/>handle_stream / proxy::handle_request"]
    C6 --> C8{"is_stream"}
    C8 -->|是| C9["driver::route_stream_plan"]
    C8 -->|否| C10["driver::route_plan_response"]
```

> **现状重要事实**：[feature_flags::read_feature_flags](../src-tauri/src/core/feature_flags.rs#L57-L66) 把 `new_routeplan`、`cross_protocol_codec`、`native_responses` 硬编码为 `true`，`maybe_route_plan` 因此不再返回 `Ok(None)`。**HTTP 数据面的旧轨（`handle_stream`、`proxy::handle_request`）已不可达**，仅剩内部子系统与测试在用。

---

## 3. 路由与渠道调度（含故障切换）

### 3.1 数据结构

```mermaid
classDiagram
    class RoutePlan {
        groups
        max_attempts_total
        non_idempotent
    }
    class RouteGroup {
        id
        tier
        downstream
        upstream_protocol
        upstream_endpoint
        candidates
        max_attempts
    }
    class RouteGroupCandidate {
        candidate
        tier
        upstream_protocol
        upstream_endpoint
        auth_provider
        native_base_url
    }
    class RouteCandidate {
        channel_or_account
        priority_weight
        identity_revision
        mapping_json
    }
    RoutePlan "1" --> "*" RouteGroup
    RouteGroup "1" --> "*" RouteGroupCandidate
    RouteGroupCandidate --> RouteCandidate
```

`EndpointKind` 只有 5 个：`ChatCompletions` / `Responses` / `Messages` / `CountTokens` / `Embeddings`；`GroupTier` 只有 `Native`（上游原生支持该协议）与 `Conversion`（需 codec 转换）。

### 3.2 规划到执行的时序

```mermaid
sequenceDiagram
    participant H as handler
    participant RP as route_plan
    participant AF as AttemptFlow
    participant PE as plan_executor
    participant DR as driver
    participant EX as endpoint_executor
    participant UP as 上游

    H->>RP: authorize_and_plan_with_accounts(key, model, endpoint, channels, accounts)
    RP->>RP: authorize_request 校验 Key 允许模型
    RP->>RP: resolve_route_candidates 模型匹配 + 渠道状态 + 端点能力
    RP->>RP: order_by_priority_weight 优先级降序/同优先级按权重
    RP->>RP: build_route_plan 分 Native/Conversion 组
    RP-->>H: RoutePlan
    H->>AF: apply_retry_budget 来自设置 retry.enabled / retry.times
    loop 预算内
        AF->>PE: next_step Execute(group, candidate, attempt_no)
        PE->>DR: build_prepared_attempt 采样模型映射 + codec 编码
        DR->>EX: 发送 url/auth/headers
        EX->>UP: HTTP / SSE
        UP-->>EX: 状态码 + body / 字节流
        alt 2xx
            EX-->>PE: AttemptSuccess
        else 失败
            EX-->>PE: AttemptFailure + FailureClass
            PE->>AF: record_failure 决定是否跨组
        end
    end
```

### 3.3 故障切换语义（[core/attempt.rs](../src-tauri/src/core/attempt.rs#L32-L205)）

| FailureClass | 触发条件 | 组内 | 跨组 |
|:---|:---|:---|:---|
| `CallerTerminal` | 本地 schema/codec 不支持、上游 400/422 | 立刻终止 | 否 |
| `ChannelAuthTerminal` | 401/403 | 换下一个候选 | **否**（渠道 Key 问题不得靠换协议掩盖） |
| `EndpointUnsupported` | 405/501，或 404 且 body 证明「路径不存在」 | 换候选 | **可以** |
| `Retryable` | 连接失败/超时、408/409/429/5xx/529 | 换候选 | **可以** |
| `UpstreamProtocolError` | 首帧前无法解码 | 换候选 | 否 |
| `CommittedStreamError` | 下游已提交后出错 | 终止，只发协议可表达的 error | 否 |

其它调度要素：

- **尝试预算**：默认组内 3 / 总量 6；设置中心「失败自动重试」经 `retry_budget_from_settings` 映射为 `次数+1` 与 `×2`，关闭即 `(1,1)`（[route_plan.rs](../src-tauri/src/core/route_plan.rs#L280-L290)）。非幂等 Responses 请求强制 1 次。
- **多 Key 负载**：主 Key + `channel_api_keys` 扩展 Key 按权重随机，实现收敛在 [core/weighted_key.rs](../src-tauri/src/core/weighted_key.rs)；主 Key 可单独停用（迁移 044）。
- **被动冷却**：`channel_mode_health` 按「渠道 × 端点 × 是否流式」记 `consecutive_failures`，连续失败 ≥2 写 `cooldown_until`，候选查询时过滤未到期冷却（[db/repository.rs](../src-tauri/src/db/repository.rs#L141)、#L456-L477）。
- **主动探测**：[health_probe.rs](../src-tauri/src/health_probe.rs) 每 300 s 对启用渠道发 `GET {base}/models`，失败渠道**沉底不剔除**；与冷却表正交，只记状态翻转。OAuth 账号渠道不参与探测。
- **Auth 账号候选**：`auth_accounts`（Codex / Kimi / Gemini / Grok / WorkBuddy / Qoder）作为请求级候选混入同一 RoutePlan，账号可用时**强制**走新轨（[handlers.rs](../src-tauri/src/server/handlers.rs#L377-L385)）。

---

## 4. 协议转换与上游适配

### 4.1 两套协议模型之间的抗腐层

```mermaid
flowchart LR
    subgraph DOWN["下游协议（EntryKind）"]
        C["ChatCompletions"]
        R["Responses"]
        M["Messages"]
        CT["CountTokens"]
        EM["Embeddings"]
    end
    subgraph MAP["core/protocol_boundary.rs"]
        DP["downstream_protocol()"]
        UPF["upstream_protocol(protocol, endpoint)"]
    end
    subgraph CODEC["protocol/codec · Protocol"]
        PC["Chat"]
        PR["Responses"]
        PM["Messages"]
        PG["Gemini"]
        PQ["Qoder"]
    end
    subgraph TRANSPORT["上游传输"]
        T1["OpenAI / chat_completions"]
        T2["OpenAI / responses"]
        T3["Anthropic / messages, messages_beta"]
        T4["Gemini / generate_content"]
        T5["Qoder / agent_chat"]
        T6["Ollama / api_chat（不在 codec 矩阵内）"]
    end
    C --> DP --> PC
    R --> DP --> PR
    M --> DP --> PM
    CT --> DP -->|None 原生旁路| T3
    EM --> DP -->|None 原生旁路| T1
    T1 --> UPF --> PC
    T2 --> UPF --> PR
    T3 --> UPF --> PM
    T4 --> UPF --> PG
    T5 --> UPF --> PQ
    T6 --> UPF -->|None 直通| T6
```

- 只有「上游传输 + 上游端点」这一对组合才能决定 codec 协议；单看传输协议会把 OpenAI 的 `responses` 误判成 `chat_completions`（[protocol_boundary.rs](../src-tauri/src/core/protocol_boundary.rs#L33-L61)）。
- `CountTokens` / `Embeddings` 返回 `None` 是**显式原生直通信号**，不是缺映射。

### 4.2 Codec 矩阵

```mermaid
flowchart LR
    CH["Chat Completions"]
    MS["Anthropic Messages"]
    RS["Responses"]
    CH <-->|"chat ↔ messages"| MS
    CH <-->|"chat ↔ responses"| RS
    MS <-->|"messages ↔ responses"| RS
    GM["Gemini generateContent"] -->|"专属 codec"| CH
    QD["Qoder agent_chat"] -->|"专属 codec"| CH
```

- 转换是**严格双向**的：每种方向都有 request encode、非流式 decode、流式 decode 三段（`protocol/codec/chat`、`messages`、`responses_codec`、`directions`、`ports`）。
- 不支持的特性在任何上游调用**之前**以稳定错误码 + JSON Pointer 拒绝，绝不静默丢字段（[codec/mod.rs](../src-tauri/src/protocol/codec/mod.rs#L1-L22)）。
- `protocol/legacy/` 仍在使用，但定位已变：`responses_to_openai` / `openai_to_responses` 成为 Responses codec 的中间表示与 auth-account 信封装配原语（[codec/registry.rs](../src-tauri/src/protocol/codec/registry.rs#L103)）。

### 4.3 渠道身份与上游 URL / 鉴权矩阵

渠道的「身份」由 `channels.protocol` + `channels.provider` + `native_base_url` + `native_endpoints`（迁移 015、020）描述，`channel_identity.rs` 负责解析与版本化（`identity_revision` / `preset_revision`），`channel_presets.rs` 提供预设（protocol 仅 `openai` / `anthropic` / `ollama`，provider 12 种）。

| 上游端点 | 最终路径 | 鉴权 |
|:---|:---|:---|
| `chat_completions` | `<native_base>/chat/completions` | `Authorization: Bearer` |
| `responses` | `<native_base>/responses` | `Bearer` |
| `messages` | `<native_base>/messages`（Base 自带 `/v1`） | `x-api-key` + `anthropic-version` |
| `count_tokens` | `<native_base>/messages/count_tokens` | `x-api-key` |
| `embeddings` | `<native_base>/embeddings` | `Bearer` |
| `api_chat`（Ollama） | `<native_base>/api/chat` | `optional_bearer`（空 Key 不带） |
| Gemini legacy | `<base>/v1beta/models/{m}:generateContent?key=` | `query_key` |

（矩阵定义见 [endpoint_executor/mod.rs](../src-tauri/src/endpoint_executor/mod.rs#L1-L31)）

`adaptor/` 五个适配器（openai / claude / gemini / deepseek / custom）只服务旧轨：`forward()` 用于非流式，`forward_stream()` 用于旧流式路径，`get_adaptor` 对未知 type 回落 `custom`（[adaptor/mod.rs](../src-tauri/src/adaptor/mod.rs#L361-L382)）。reqwest 客户端策略同文件：流式客户端按代理分桶单例、仅 `connect_timeout=10s`；阻塞客户端按 `(timeout_secs, proxy)` 分桶。

---

## 5. 流式链路

### 5.1 提交屏障状态机（[core/stream_supervisor.rs](../src-tauri/src/core/stream_supervisor.rs#L1-L60)）

```mermaid
stateDiagram-v2
    [*] --> Planned
    Planned --> Connecting
    Connecting --> UpstreamHeadersReceived
    UpstreamHeadersReceived --> FirstFrameBufferedAndValidated
    FirstFrameBufferedAndValidated --> DownstreamCommitted
    DownstreamCommitted --> Streaming
    Streaming --> Completed
    Streaming --> Aborted
    UpstreamHeadersReceived --> Aborted : 换上游仍可
    FirstFrameBufferedAndValidated --> Aborted : 换上游仍可
    DownstreamCommitted --> Aborted : 不可再换上游
```

规则：**下游未提交前允许换上游/换 codec；一旦提交，只能发协议可表达的 error**。这解释了为什么 `CommittedStreamError` 被定义为不可重试。

### 5.2 流式数据通路

```mermaid
sequenceDiagram
    participant C as 客户端
    participant DR as driver::route_stream_plan
    participant SUP as StreamSupervisor
    participant UP as 上游
    participant PUMP as StreamPumpCore (sse.rs)
    participant BR as UpstreamSseBridge
    participant DB as stream_segments

    C->>DR: POST /v1/... stream=true
    DR->>UP: 发起请求
    UP-->>DR: 响应头
    DR->>SUP: on_headers
    DR->>PUMP: buffer_first_record 首帧（first_frame_timeout 默认 60s）
    PUMP-->>DR: 首帧 + 残留字节
    DR->>SUP: on_first_frame_validated
    DR->>DB: append_stream_frame seq=1
    DR-->>C: 提交 200 + text/event-stream
    loop 每个上游 chunk
        UP-->>PUMP: bytes
        PUMP->>BR: 归一为 OpenAI SSE 记录
        BR-->>PUMP: 下游协议 SSE
        PUMP-->>C: 写出
        PUMP->>DB: 逐帧持久化
    end
    PUMP-->>SUP: Completed / Aborted
```

- 字节级重组器处理被任意分割的 SSE 记录，CJK 与多字节字符不截断（[protocol/sse_bridge.rs](../src-tauri/src/protocol/sse_bridge.rs#L1-L20)、`endpoint_executor/sse.rs`）。
- 空闲超时 `stream.idle_timeout_secs` 默认 120 s；首帧 `stream.first_frame_timeout_secs` 默认 60 s（[driver.rs](../src-tauri/src/endpoint_executor/driver.rs#L2379-L2400)）。
- **断线续传**：帧写入 `stream_segments`，`GET /v1/responses/{id}/events?offset=N` 按 `seq` 回放；首帧超出 `stream.resume_ttl_secs`（默认 24 h）返回 410，原流无终止帧时合成 `incomplete` 收尾（[router.rs 测试](../src-tauri/src/server/router.rs#L420-L506)）。
- Responses 事件侧另有独立装配器 `protocol/responses/assembler.rs`（`ResponsesSseAssembler`），负责把零散事件合成完整 envelope 供回放与 auth 账号信封使用。

---

## 6. 管理面、数据库与迁移

### 6.1 管理面（Web 面板 / 桌面 UI 共用同一命令层）

```mermaid
flowchart LR
    subgraph FE["前端（同一套 src/ 代码）"]
        R1["src/lib/runtime.ts<br/>invoke(command, args)"]
    end
    R1 -->|桌面: __TAURI_INTERNALS__| T1["Tauri IPC<br/>invoke_handler 173 命令"]
    R1 -->|浏览器| W1["POST /admin/api/invoke<br/>{cmd, args} + Bearer/Cookie"]
    W1 --> W2["admin_routes::dispatch<br/>179 分支 match"]
    T1 --> CM["commands/*<br/>channel / api_key / log / settings / kb / wiki ..."]
    W2 --> CM
    CM --> DB[("SQLite")]
    CM -->|进度事件| EV["EventSink"]
    EV -->|桌面| E1["app.emit → Webview"]
    EV -->|headless| E2["/admin/api/events SSE"]
```

- 会话：`admin_users` 表 + 内存 `SessionStore`（重启失效），Cookie `waliapi_admin_token`（HttpOnly）+ Bearer 双通道；改密吊销其它会话；`LoginThrottle` 指数退避（第 7 次 429，[admin_auth.rs](../src-tauri/src/server/admin_auth.rs)）。
- 首装：`ensure_initial_admin` 生成随机初始密码写入数据目录 `INITIAL_PASSWORD`，首次登录成功后删除该文件。
- CSRF：管理面要求 `X-Requested-With: XMLHttpRequest`，且**不附带任何 CORS 头**。

### 6.2 数据库与迁移

- 启动即 `sqlx::migrate!` 全量执行；迁移前 `VACUUM INTO` 备份 `waliapi.db.pre-upgrade-<时间戳>`，保留最近 3 份；WAL 为**best-effort**（SQLite ≥ 3.51.3 才启用，失败沿用旧 journal 模式继续启动）（[db/mod.rs](../src-tauri/src/db/mod.rs#L1-L90)）。
- 表按域分组（共 35 张）：

| 域 | 表 |
|:---|:---|
| 渠道与鉴权 | `channels`、`channel_api_keys`、`channel_mode_health`、`auth_accounts`、`auth_reset_operations`、`api_keys`、`api_key_knowledge_access`、`api_key_wiki_access`、`admin_users` |
| 日志与统计 | `request_logs`、`log_attempts`、`log_prompt_parts`、`request_security_findings`、`stream_segments`、`usage_stats` |
| 安全 | `security_builtin_rules`、`security_custom_rules` |
| 知识库 | `kb_knowledge_bases`、`kb_documents`、`kb_chunks`、`kb_chunks_fts`(FTS5)、`kb_sources`、`kb_conversations`、`kb_tasks`、`kb_index_meta` |
| Wiki | `wiki_projects`、`wiki_pages`、`wiki_sources`、`wiki_graph_edges`、`wiki_sessions`、`wiki_reviews`、`wiki_ingest_queue` |
| 其它 | `prompt_templates`、`semantic_cache`、`software_instances`、`software_tool_logs` |

- 迁移按主题推进：001–007 基础与日志、008–014 / 025 / 031 / 037 / 040 / 043 知识库、015 / 020 / 041 / 044 渠道身份、017–018 / 050–052 Wiki、019 / 021 / 036 / 042 / 045 Auth 账号、024 管理面、032 流式分段、035 语义缓存、053 软件对接。**049 号缺失**（编号不连续，新增迁移应继续用 054）。

### 6.3 常驻后台循环（桌面与 headless 各自 spawn 同一组）

| 循环 | 来源 | 作用 | 关键配置 |
|:---|:---|:---|:---|
| 日志保留 | [audit_log.rs](../src-tauri/src/audit_log.rs) | 正文落库级别（basic/brief/detailed）+ 过期清理 | `log.detail_level` 等 |
| OTLP 导出 | [otlp_exporter.rs](../src-tauri/src/otlp_exporter.rs) | 按 `seq` 游标增量导出 `request_logs` | 默认关闭 |
| 渠道探测 | [health_probe.rs](../src-tauri/src/health_probe.rs) | 300 s 一轮 `GET /models` | 可整体关闭 |
| 语义缓存清理 | [semantic_cache.rs](../src-tauri/src/semantic_cache.rs) | TTL 过期清理 | 缓存未启用时空转 |
| Auth 账号维护 | [auth_provider/maintenance.rs](../src-tauri/src/auth_provider/maintenance.rs) | Token 刷新、配额重置 | — |

---

## 7. 子系统：知识库 RAG / Wiki / MCP

```mermaid
flowchart TB
    subgraph KB["knowledge · RAG"]
        direction LR
        K1["upload/importer<br/>base64 + hash 落盘"] --> K2["parser / code_parser<br/>tree-sitter 7 语言"]
        K2 --> K3["ocr（扫描版 PDF）<br/>pdfium + VLM"]
        K3 --> K4["splitter<br/>按类型分块"]
        K4 --> K5["embedder<br/>复用渠道 Embedding"]
        K5 --> K6["index.rs<br/>HNSW 索引 save/load"]
        K4 --> K7[("kb_chunks + FTS5")]
        K6 --> K8["retriever<br/>hybrid · RRF 融合"]
        K7 --> K8
        K8 --> K9["rag.rs<br/>rewrite → rerank → answer"]
    end
    subgraph WIKI["wiki"]
        direction LR
        W1["ingest<br/>源 → 实体/概念/摘要页"] --> W2["Markdown + frontmatter<br/>data_dir/wiki/&lt;project&gt;"]
        W2 --> W3["wiki_pages / wiki_graph_edges"]
        W3 --> W4["search / ask / graph"]
    end
    subgraph MCP["mcp"]
        direction LR
        M1["/mcp JSON-RPC<br/>initialize / tools/list / tools/call"] --> M2["29 静态工具<br/>KB 13 + Wiki 16"]
        M2 --> M3["software__* 动态工具<br/>mcp_bridge"]
    end
    M2 --> KB
    M2 --> WIKI
    K9 --> GW["内部模型调用"]
    W4 --> GW
    GW -->|"proxy::handle_request（旧轨）"| ROUTE["渠道选择与失败切换"]
```

### 7.1 知识库 RAG

- **存储**：元数据与 chunk 在 SQLite（`kb_*` + FTS5 虚拟表），向量索引 `data_dir/hnsw_indexes/kb_<id>.hnsw`（bincode 序列化，[retriever.rs](../src-tauri/src/services/knowledge/retriever.rs#L39-L41)、[index.rs](../src-tauri/src/services/knowledge/index.rs#L513)）。
- **检索融合**：`search_mode` = keyword / vector / hybrid，hybrid 默认 `rrf`（可从设置 `kb.fusion_mode` 改加权），CJK 用 bigram 分词。
- **问答链路**：query rewrite → 检索 → rerank → answer，三段各自有预算（`budget.rs`，超时映射为阶段化错误码）；会话落 `kb_conversations`。
- **Embedding 复用渠道**：`embedder::embed` 与 `plan_internal_embeddings` 走网关自己的渠道选择，不伪造外部 API Key（[embedder.rs](../src-tauri/src/services/knowledge/embedder.rs#L17-L60)）。
- **双模式客户端**：`ModelClient::Internal`（桌面/管理面内部）直连旧轨 `proxy::handle_request`，路由组名 `kb-internal` / `kb-rewrite` / `kb-rerank`；`ModelClient::ApiKey`（外部 API Key 调用 RAG）走 `handle_knowledge_model` → 完整 RoutePlan 授权（[model_client.rs](../src-tauri/src/services/knowledge/model_client.rs#L400-L480)）。
- **鉴权**：`api_key_knowledge_access` 授权表；`require_admin` 在无 ADMIN token 时降级到 `knowledge_access::require_read_access`（[admin.rs](../src-tauri/src/server/admin.rs#L153-L169)）。

### 7.2 Wiki

- **双存储**：正文即文件系统 Markdown + frontmatter（`data_dir/wiki/<project>/wiki/{entities,concepts,summaries,index.md,log.md}`），DB 只存项目/页面/来源/图谱边/会话/评审元数据，便于 Git 化与手工编辑。
- **摄入管道**：来源（文件/目录，PDF 可走 OCR）→ 抽取 → 分页建模（实体/概念/摘要）→ 写文件 → 更新 `wiki_graph_edges`（`[[wikilinks]]` 解析）。带取消与队列（`wiki_ingest_queue`）。
- **chat 走旧轨**：Wiki 问答直接 `proxy::handle_request`，`api_key_id` 记调用方 Key 或渠道 ID，`api_key_name` 回退 `Wiki Chat`（[wiki/handlers.rs](../src-tauri/src/services/wiki/handlers.rs#L815-L835)）。

### 7.3 MCP

- 端点：`/mcp` 支持 Streamable HTTP（无会话 POST）与旧版 SSE 会话；JSON-RPC 分发在 `services/mcp/handlers.rs`。
- 工具 29 个静态 + `software::*` 动态命名空间；工具实现直接调用 knowledge/wiki 服务层（不经 HTTP 回环）。
- 凭证独立：`WALIAPI_MCP_TOKEN`；仅持 API Key 的调用方只能访问无会话 POST 且**看不到**未授权的 KB/Wiki 工具（scoped 分发层）。

### 7.4 software（附带说明）

`services/software/` 是「外部软件能力对接」：把已安装 CLI / OpenAPI / MCP 服务包装成工具，经 `mcp_bridge` 进 `/mcp` 命名空间，高危操作走 `approval.rs` 的桌面弹窗确认（headless 无审批 UI）。它与网关转发链路正交，属于 MCP 工具面扩展。

---

## 8. 桌面端与 headless Web 两种形态

```mermaid
flowchart TB
    subgraph SRC["同一份 Rust 库 crate（src-tauri/src/lib.rs）"]
        L1["AppState（db / auth_service / settings / events / data_dir ...）"]
        L2["server::start_server → router::build_router"]
        L3["services / core / protocol / db"]
    end
    B1["bin: waliapi（main.rs）<br/>feature desktop-ui（默认）"] --> L1
    B2["bin: waliapi-web（bin/waliapi-web.rs）<br/>--no-default-features --features embed-web"] --> L1
    L1 --> L2 --> L3
    B1 --> X1["Tauri 2 窗口 + 托盘 + 插件<br/>OAuth 开浏览器 / 文件对话框 / 自启"]
    B2 --> X2["无窗口：Ctrl-C 退出的纯服务<br/>rust-embed 内嵌 web/dist"]
    X1 --> P1["127.0.0.1:8777 默认"]
    X2 --> P2["0.0.0.0:8777（Docker）"]
```

| 差异点 | 桌面端 | headless（`waliapi-web`） |
|:---|:---|:---|
| feature | `default = ["desktop-ui"]` | `--no-default-features --features embed-web` |
| 交互界面 | Tauri Webview 加载 `dist/` | 浏览器访问内嵌 SPA（`static_assets.rs`） |
| 命令分发 | 真实 `AppHandle` + `invoke` | `tauri::test::mock_app()` 得到 `State<'static, Arc<AppState>>`，由 `/admin/api/invoke` 分发 |
| 事件 | `app.emit` 推给 Webview，同时广播 SSE | 仅 SSE `/admin/api/events` |
| 数据目录 | `app_data_dir()` | 显式参数 > `WALIAPI_DATA_DIR` > `XDG_DATA_HOME` > 平台默认 |
| 桌面专属命令 | 可用 | 返回「仅桌面版可用」（按命令分支处理） |

`release` profile `lto="fat"` + `codegen-units=1` 是双形态成立的前提：让链接器把 headless 二进制里未引用的 wry/webkit 代码整段丢弃。前端侧 `web/vite.config.ts` 用 `@app` alias 复用 `../src`，把 `@tauri-apps/*` 全部替换为 HTTP shim（`web/src/lib/tauri-shim.ts` 等），因此**页面代码只有一份**。

---

## 9. 结构风险速览（供后续改造排序）

| # | 现象 | 证据 | 影响 |
|:---|:---|:---|:---|
| 1 | 数据面双轨：`endpoint_executor` 新轨与 `adaptor`/`proxy` 旧轨并存；HTTP 入口旧轨已不可达 | [feature_flags.rs](../src-tauri/src/core/feature_flags.rs#L57) 硬编码 true；`handlers.rs#L787-L853` 仍保留 `handle_stream` 分支 | 同一语义存在两份实现，改渠道行为必须双改；旧轨分支不可测（无入口覆盖） |
| 2 | 内部子系统（KB/Wiki）反向依赖旧轨 `proxy::handle_request` | `knowledge/model_client.rs#L451`、`wiki/handlers.rs#L823` | 新轨的 RoutePlan 能力（Auth 账号、跨协议转换、分组预算）对内部 RAG/Wiki 不可用，故障切换语义与数据面不一致 |
| 3 | 命令清单三处手工维护：`invoke_handler` 173、`/admin/api/invoke` 179 分支、前端 `invoke` 字符串 | [lib.rs](../src-tauri/src/lib.rs#L300-L478)、[admin_routes.rs](../src-tauri/src/server/admin_routes.rs#L395-L459) | 新增命令漏注册会「桌面可用、Web 静默失败」，无编译期约束 |
| 4 | 大文件集中：`handlers.rs` 5799 行、`driver.rs` 4247 行、`route_plan.rs` 3601 行 | 行数统计 | 单文件职责过多，评审与并行改动冲突成本高 |
| 5 | 迁移编号缺 049，`docs/` 与 `AGENTS.md` 的版本/结构描述滞后于代码 | `migrations/`、`AGENTS.md`（写 0.3.5） | 新人易按旧文档判断；迁移顺延规则需口头约定 |
| 6 | 语义缓存只覆盖 Chat 非流式写入 | [semantic_cache.rs](../src-tauri/src/semantic_cache.rs#L1-L20) 自述「诚实边界」 | Responses/Messages 无缓存收益，流式响应不写入 |

> 以上仅为结构性观察，未做任何代码改动。若需要，可以按「先消除双轨→再收敛命令清单→再拆大文件」的顺序排出可独立交付的阶段。
