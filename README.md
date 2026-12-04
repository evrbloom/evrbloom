# Hi, I'm evrbloom

> **AI 应用工程 · 业务自动化 · 后端与平台开发 · 开发型 FDE**  
> Turning messy business rules, probabilistic model outputs, and risky external side effects into deterministic, auditable, offline-reproducible engineering systems.

专注于**业务建模、确定性规则门禁与高可靠自动化工程**。下面三个从真实业务抽离的独立开源核心仓库，分别对应工程体系中三个关键维度——**领域规则与契约底座**、**异步消息流与外部副作用控制**、**状态持久化与并发栅栏**。

---

## 核心项目矩阵 / Featured Engineering Showcase

| 项目 | 证明的工程维度 | 关键机制与边界 | 技术栈 | 实测验证基线 |
| --- | --- | --- | --- | --- |
| **[media-pipeline](https://github.com/evrbloom/media-pipeline)**<br>[![CI](https://github.com/evrbloom/media-pipeline/actions/workflows/build.yml/badge.svg)](https://github.com/evrbloom/media-pipeline/actions/workflows/build.yml) | **异步消息流水线与外部副作用一致性** | Confirm-Before-ACK、3 次失败预算与死信路由、OpenAI SDK `max_retries=0` 与确定性输出验收、Redis Lua `fail-closed` 限流、上传前置校验 → CAS 抢占 → `upload_uncertain` 保留文件与确认落库后清理 | `Python 3.11` · `RabbitMQ` · `PostgreSQL` · `Redis` · `Docker` | `97 pytest` + Ruff 零错 + 7 组离线断言 + 本机 `docker build` & `--network none` 断网容器实测 + 远端 `Offline CI` 通过 |
| **[kukuwod](https://github.com/evrbloom/kukuwod)**<br>[![CI](https://github.com/evrbloom/kukuwod/actions/workflows/ci.yml/badge.svg)](https://github.com/evrbloom/kukuwod/actions/workflows/ci.yml) | **领域建模、确定性规则纠错与受限运行时基础层** | `prescription_basis_v1` 计划与完成事实分离、`MOVEMENT_UNRESOLVED`（`review`/待确认）防遮蔽优先级、`WeakSet` 同入口回放主错优先于清理失败、面向小程序禁 `eval`/`new Function` 约束手写零依赖 JSON Schema 校验器与双模式深拷贝器 | `Node.js 22` · `CommonJS` · Zero Runtime Deps | `31 node:test`（19 unit + 12 integration）+ ESLint 0 warning / Prettier + 零依赖 7 命令 + 远端 `Offline CI` 通过 |
| **[job-workbench](https://github.com/evrbloom/job-workbench)**<br>[![CI](https://github.com/evrbloom/job-workbench/actions/workflows/ci.yml/badge.svg)](https://github.com/evrbloom/job-workbench/actions/workflows/ci.yml)| **可追溯数据建模、可解释规则与并发状态栅栏** | `Job` / `JobSnapshot` / `SearchObservation` / `RawResponse` 分离、三级去重与 `409 job_identity_conflict` 整批回滚、单条 `SAVEPOINT` 局部损坏隔离、声明式 TOML 可解释打档（`MatchReason`）与异常清空旧分、18 列防公式注入 BOM CSV、`ConfigBundle` 基线锁死 + `sys.addaudithook` 离线隔离、Flow 幂等与 `execution_epoch`/`attempt` 防过期栅栏 | `Python 3.13` · `FastAPI` · `SQLAlchemy` · `SQLite` · `TOML` | `29 pytest` + 15 业务离线演示（含 48 行筛选与 CSV 回读）+ 32 Flow 校验 + Ruff 零错（注：不含真实 LLM 匹配链路） |

<!--
待 job-workbench 完成远端推送且 Offline CI 跑绿后，将上表第 3 行的 `Offline Verified · CI Pending Push` 替换为真实徽章：
[![CI](https://github.com/evrbloom/job-workbench/actions/workflows/ci.yml/badge.svg)](https://github.com/evrbloom/job-workbench/actions/workflows/ci.yml)
-->

---

## 工程能力拼图 / System Coverage

```mermaid
flowchart LR
    subgraph Domains["Three Complementary Problem Domains"]
        D1["Domain Rules & Restricted Runtime → kukuwod"]
        D2["Async Queues & External Side Effects → media-pipeline"]
        D3["Stateful Storage & Concurrency Fences → job-workbench"]
    end

    subgraph SharedDiscipline["Shared Engineering Discipline"]
        P1["Deterministic Gating over Probabilistic / Messy Inputs"]
        P2["Failure-First Protection (Preserve Facts & Audit Evidence)"]
        P3["Factory-Decoupled Semi-Open Core & Zero-Secret Offline Repro"]
    end

    D1 --> P1
    D1 --> P2
    D2 --> P1
    D2 --> P2
    D3 --> P2
    D3 --> P3
    D1 --> P3
    D2 --> P3
```

---

## 贯穿三个项目的工程原则

- **概率与外部输入必须经由确定性契约门禁**：模型与采集入口只产出待校验数据；JSON Schema、单位换算、状态迁移与字段权限均由确定性代码裁定，拒绝静默编造或放行脏数据。
- **失败路径优先保护既有合法事实与人工核查现场**：上传超时转 `upload_uncertain` 并保留媒体文件，半损坏抓取批次通过单条 `SAVEPOINT` 仅回滚坏条目（保留合法序列 `[1, 3]`），规则异常清空旧分不伪造，未识别动作 `MOVEMENT_UNRESOLVED` 不被同规则其他 patch 遮蔽。
- **半开源边界通过架构解耦显式声明**：完整业务词库、线上 Prompt、Chrome MV3 扩展端与生产凭据保留在私有工程域；公开核心通过工厂注入与适配器抽象保持架构完整，且全部支持零密钥一键离线复现。
- **所有能力主张严格绑定实测命令与诚实边界**：明确区分离线模拟边界与真实基础设施集成，保留而不全局屏蔽已知依赖弃用警告，绝不使用未经远端实跑通过的静态绿色徽章。

---

## Engineering & AI Workflow Note

三个仓库的核心业务抽象、数据与状态契约、异常保护边界及自动化验收标准均由作者主导设计与把关；开发过程中结合 AI 编码助手加速局部模块实现、重构整理与测试文档编写，所有合入公开分支的代码均经过作者人工审查及本地确定性测试闭环验证。

<!--
## Contact (按需取消注释并填写)
- Email: your-public-email@example.com
- Portfolio / Blog: https://example.com
-->
