# Sherry Wiki

> **Sherry Wiki** · [English](Home) · **中文** · [日本語](Home-ja) · [한국어](Home-ko)

Sherry Agent 的机制级文档：上下文治理、工具与安全、记忆、任务编排与评估。由仓库的 `wiki/` 目录生成。

| 主题 | 来源 |
| :--- | :--- |
| [🔎 Code Intel：面向子代理的四层代码检索](code-intel-zh) | `wiki/code-intel` |
| [🧭 上下文治理：持久化、驱逐、切片与溢出裁剪](context-governance-zh) | `wiki/context-governance` |
| [🗜️ 驱逐、媒体与溢出](context-governance-eviction-zh) | `wiki/context-governance/eviction` |
| [🧱 稳定系统提示词与提醒层](context-governance-system-reminder-zh) | `wiki/context-governance/system-reminder` |
| [🔧 工具结果增强队列](context-governance-tool-result-enrichment-zh) | `wiki/context-governance/tool-result-enrichment` |
| [🐞 调试闭环：浏览器捕获 + LSP 编辑期诊断](debug-loop-zh) | `wiki/debug-loop` |
| [桌面自动化（CUA）](desktop-zh) | `wiki/desktop` |
| [评测](evals-zh) | `wiki/evals` |
| [🧪 产品侧的评测实战经验](evals-product-practices-zh) | `wiki/evals/product-practices` |
| [🛡️ 产品侧的 B 类评测实战经验](evals-product-practices-b-zh) | `wiki/evals/product-practices-b` |
| [经验体系架构](experience-zh) | `wiki/experience` |
| [专家团模式](expert-team-zh) | `wiki/expert-team` |
| [🛡️ 文件写入安全](file-safety-zh) | `wiki/file-safety` |
| [🏢 Fleet 部署：每租户一个 Sherry cell](fleet-zh) | `wiki/fleet` |
| [有限状态机矩阵覆盖](fsm-coverage-zh) | `wiki/fsm-coverage` |
| [GraphRAG 路径查询](graph-rag-zh) | `wiki/graph-rag` |
| [🛡️ 高危操作防护](high-risk-guard-zh) | `wiki/high-risk-guard` |
| [🔁 LDW 重放](ldw-zh) | `wiki/ldw` |
| [🔁 LLM 重试预算与计数](llm-retry-zh) | `wiki/llm-retry` |
| [🧠 LLM Wiki 图层](llm-wiki-zh) | `wiki/llm-wiki` |
| [🧠 本地模型 Daemon：Embed、Reranker 与本地 Chat](local-model-daemons-zh) | `wiki/local-model-daemons` |
| [⏳ 长时任务：TaskFlow、预算、截止时间、记忆与连续性](long-running-tasks-zh) | `wiki/long-running-tasks` |
| [🧩 TaskFlow 引擎 — DAG、重试、预算、截止时间与面板](long-running-tasks-engine-zh) | `wiki/long-running-tasks/engine` |
| [🚦 判断门 — 谁决定一个步骤或一个流程算完成](long-running-tasks-gates-zh) | `wiki/long-running-tasks/gates` |
| [📋 验证证据账本 — 审计轨迹](long-running-tasks-gates-evidence-ledger-zh) | `wiki/long-running-tasks/gates/evidence-ledger` |
| [🚦 并发 Lane — MAIN · SUBAGENT · BACKGROUND_REVIEW · NESTED](long-running-tasks-lanes-zh) | `wiki/long-running-tasks/lanes` |
| [🧠 记忆与连续性](long-running-tasks-memory-zh) | `wiki/long-running-tasks/memory` |
| [TaskFlow — 支持 DAG 依赖的持久化多步骤任务流](long-running-tasks-taskflow-zh) | `wiki/long-running-tasks/taskflow` |
| [规划与纪律层 — 建立在 TaskFlow 之上](long-running-tasks-todolist-zh) | `wiki/long-running-tasks/todolist` |
| [📦 TodoList 数据层 — 计划、Boulder、账本与 registry.db](long-running-tasks-todolist-data-zh) | `wiki/long-running-tasks/todolist/data` |
| [🛡️ TodoList 强制执行层 — E1–E7 与编排纪律](long-running-tasks-todolist-enforcement-zh) | `wiki/long-running-tasks/todolist/enforcement` |
| [🛠️ WorkMode 子机制 — 任务级可靠性与协调](long-running-tasks-workmode-zh) | `wiki/long-running-tasks/workmode` |
| [🔁 失控循环防护：护栏、熔断器与崩溃门控](loop-prevention-zh) | `wiki/loop-prevention` |
| [🖼️ 媒体流水线：压缩、原生读取、历史预算、Artifact 与图片生成](media-pipeline-zh) | `wiki/media-pipeline` |
| [会议模式](meeting-mode-zh) | `wiki/meeting-mode` |
| [打包桌面端启动可靠性](packaged-desktop-zh) | `wiki/packaged-desktop` |
| [Plan-Then-Execute 计划模式](plan-mode-zh) | `wiki/plan-mode` |
| [🧰 程序化工具调用（PTC）](ptc-zh) | `wiki/ptc` |
| [直播安全过滤器](safety-filter-zh) | `wiki/safety-filter` |
| [🛡️ 工具沙箱：terminal、python_repl 与 PTC](sandbox-zh) | `wiki/sandbox` |
| [🧱 隔离能力与优先级](sandbox-isolation-zh) | `wiki/sandbox/isolation` |
| [会话级内存架构（SESSION 计划）](session-memory-zh) | `wiki/session_memory` |
| [🔁 流恢复](stream-recovery-zh) | `wiki/stream-recovery` |
| [🧩 子代理设计：两轴角色、权限守卫与分层完成门禁](subagent-zh) | `wiki/subagent` |
| [🗜️ 上下文压缩：Summarization 中间件](summarization-zh) | `wiki/summarization` |
| [🧠 摘要压缩内部机制 — 截断、压缩、摘要与护栏](summarization-internals-zh) | `wiki/summarization/internals` |
| [🧭 摘要压缩触发 — 生命周期 T1–T5 与溢出路由](summarization-triggers-zh) | `wiki/summarization/triggers` |
| [超级智能体](super-agent-zh) | `wiki/super-agent` |
| [威胁模型](threat-model-zh) | `wiki/threat-model` |
| [Session Token 预算](token-budget-zh) | `wiki/token-budget` |
| [🛡️ 200K MAX_TOKEN 强制闸门](token-guard-zh) | `wiki/token-guard` |
| [🛡️ 执法、接口与前端](token-guard-enforcement-zh) | `wiki/token-guard/enforcement` |
| [🧵 工具并行安全](tool-parallel-safety-zh) | `wiki/tool-parallel-safety` |
| [🧩 WASM 插件宿主](wasm-plugins-zh) | `wiki/wasm-plugins` |

[Repository](https://github.com/lasertsole/sherry_agent) · [Docs source](https://github.com/lasertsole/sherry_agent/tree/dev/wiki)
