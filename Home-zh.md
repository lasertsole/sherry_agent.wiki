# Sherry Wiki

> **Sherry Wiki** · [English](Home) · **中文** · [日本語](Home-ja) · [한국어](Home-ko)

Sherry Agent 的机制级文档：上下文治理、工具与安全、记忆、任务编排与评估。由仓库的 `docs/` 目录生成。

| 主题 | 来源 |
| :--- | :--- |
| [用户登录（账户保护）](auth-zh) | `docs/auth` |
| [🔎 Code Intel：面向子代理的四层代码检索](code-intel-zh) | `docs/code-intel` |
| [🧭 上下文治理：持久化、驱逐、切片与溢出裁剪](context-governance-zh) | `docs/context-governance` |
| [🗜️ 驱逐、媒体与溢出](context-governance-eviction-zh) | `docs/context-governance/eviction` |
| [经验体系架构](experience-zh) | `docs/experience` |
| [🛡️ 文件写入安全](file-safety-zh) | `docs/file-safety` |
| [⏳ 长时任务：TaskFlow、预算、截止时间、记忆与连续性](long-running-tasks-zh) | `docs/long-running-tasks` |
| [🧩 TaskFlow 引擎 — DAG、重试、预算、截止时间与面板](long-running-tasks-engine-zh) | `docs/long-running-tasks/engine` |
| [🚦 判断门 — 谁决定一个步骤或一个流程算完成](long-running-tasks-gates-zh) | `docs/long-running-tasks/gates` |
| [📋 验证证据账本 — 审计轨迹](long-running-tasks-gates-evidence-ledger-zh) | `docs/long-running-tasks/gates/evidence-ledger` |
| [🚦 并发 Lane — MAIN · SUBAGENT · NUDGE · NESTED](long-running-tasks-lanes-zh) | `docs/long-running-tasks/lanes` |
| [🧠 记忆与连续性](long-running-tasks-memory-zh) | `docs/long-running-tasks/memory` |
| [TaskFlow — 支持 DAG 依赖的持久化多步骤任务流](long-running-tasks-taskflow-zh) | `docs/long-running-tasks/taskflow` |
| [规划与纪律层 — 建立在 TaskFlow 之上](long-running-tasks-todolist-zh) | `docs/long-running-tasks/todolist` |
| [📦 TodoList 数据层 — 计划、Boulder、账本与 todos.db](long-running-tasks-todolist-data-zh) | `docs/long-running-tasks/todolist/data` |
| [🛡️ TodoList 强制执行层 — E1–E7 与编排纪律](long-running-tasks-todolist-enforcement-zh) | `docs/long-running-tasks/todolist/enforcement` |
| [🔁 失控循环防护：护栏、熔断器与崩溃门控](loop-prevention-zh) | `docs/loop-prevention` |
| [Plan-Then-Execute 计划模式](plan-mode-zh) | `docs/plan-mode` |
| [🧰 程序化工具调用（PTC）](ptc-zh) | `docs/ptc` |
| [🛡️ 工具沙箱：terminal、python_repl 与 PTC](sandbox-zh) | `docs/sandbox` |
| [🧱 隔离能力与优先级](sandbox-isolation-zh) | `docs/sandbox/isolation` |
| [会话级内存架构（SESSION 计划）](session-memory-zh) | `docs/session_memory` |
| [🔁 流恢复](stream-recovery-zh) | `docs/stream-recovery` |
| [🧩 子代理设计：两轴角色、权限守卫与分层完成门禁](subagent-zh) | `docs/subagent` |
| [🗜️ 上下文压缩：Summarization 中间件](summarization-zh) | `docs/summarization` |
| [🧠 摘要压缩内部机制 — 截断、压缩、摘要与护栏](summarization-internals-zh) | `docs/summarization/internals` |
| [🧭 摘要压缩触发 — 生命周期 T1–T5 与溢出路由](summarization-triggers-zh) | `docs/summarization/triggers` |
| [威胁模型](threat-model-zh) | `docs/threat-model` |
| [🛡️ 128K MAX_TOKEN 强制闸门](token-guard-zh) | `docs/token-guard` |
| [🛡️ 执法、接口与前端](token-guard-enforcement-zh) | `docs/token-guard/enforcement` |
| [🧵 工具并行安全](tool-parallel-safety-zh) | `docs/tool-parallel-safety` |

[Repository](https://github.com/lasertsole/sherry_agent) · [Docs source](https://github.com/lasertsole/sherry_agent/tree/dev/docs)
