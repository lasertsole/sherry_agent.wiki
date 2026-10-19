# Sherry Wiki

> **Sherry Wiki** · [English](Home) · [中文](Home-zh) · **日本語** · [한국어](Home-ko)

Sherry Agent の機構ドキュメント：コンテキスト管理、ツールと安全性、記憶、オーケストレーション、評価。リポジトリの `docs/` から生成。

| トピック | ソース |
| :--- | :--- |
| [ユーザーログイン（アカウント保護）](auth-ja) | `docs/auth` |
| [🔎 Code Intel：サブエージェントのための四層コード検索](code-intel-ja) | `docs/code-intel` |
| [🧭 コンテキスト統治：永続化、退避、スライス、オーバーフロー・クリップ](context-governance-ja) | `docs/context-governance` |
| [🗜️ 退避、メディア、オーバーフロー](context-governance-eviction-ja) | `docs/context-governance/eviction` |
| [経験システムアーキテクチャ](experience-ja) | `docs/experience` |
| [🛡️ ファイル書き込みの安全性](file-safety-ja) | `docs/file-safety` |
| [⏳ 長時間タスク：TaskFlow、予算、締め切り、記憶、継続性](long-running-tasks-ja) | `docs/long-running-tasks` |
| [🧩 TaskFlow エンジン — DAG、再試行、予算、締め切りとボード](long-running-tasks-engine-ja) | `docs/long-running-tasks/engine` |
| [🚦 判定ゲート — ステップ／フローが「完了」と言えるのは誰の判定か](long-running-tasks-gates-ja) | `docs/long-running-tasks/gates` |
| [📋 エビデンス台帳 — 検証監査トレイル](long-running-tasks-gates-evidence-ledger-ja) | `docs/long-running-tasks/gates/evidence-ledger` |
| [🚦 並行レーン — MAIN · SUBAGENT · NUDGE · NESTED](long-running-tasks-lanes-ja) | `docs/long-running-tasks/lanes` |
| [🧠 メモリと継続性](long-running-tasks-memory-ja) | `docs/long-running-tasks/memory` |
| [TaskFlow — DAG 依存関係を持つ永続的マルチステップタスクフロー](long-running-tasks-taskflow-ja) | `docs/long-running-tasks/taskflow` |
| [TaskFlow 上の計画・規律レイヤー](long-running-tasks-todolist-ja) | `docs/long-running-tasks/todolist` |
| [📦 TodoList データレイヤー — プラン、Boulder、台帳、todos.db](long-running-tasks-todolist-data-ja) | `docs/long-running-tasks/todolist/data` |
| [🛡️ TodoList 強制レイヤー — E1–E7 とオーケストレーター規律](long-running-tasks-todolist-enforcement-ja) | `docs/long-running-tasks/todolist/enforcement` |
| [🔁 暴走ループ防止：ガード、ブレーカー、クラッシュゲーティング](loop-prevention-ja) | `docs/loop-prevention` |
| [Plan-Then-Execute プランモード](plan-mode-ja) | `docs/plan-mode` |
| [🧰 プログラム的ツール呼び出し（PTC）](ptc-ja) | `docs/ptc` |
| [🛡️ ツールサンドボックス: terminal、python_repl、PTC](sandbox-ja) | `docs/sandbox` |
| [🧱 分離機能と優先順位](sandbox-isolation-ja) | `docs/sandbox/isolation` |
| [セッションメモリ設計（SESSION プラン）](session-memory-ja) | `docs/session_memory` |
| [🔁 ストリーム回復](stream-recovery-ja) | `docs/stream-recovery` |
| [🧩 サブエージェント設計：二軸ロール、権限ガード、階層化された完了ゲート](subagent-ja) | `docs/subagent` |
| [🗜️ コンテキスト圧縮：Summarization ミドルウェア](summarization-ja) | `docs/summarization` |
| [🧠 Summarization 内部 — 切り詰め、圧縮、要約、ガード](summarization-internals-ja) | `docs/summarization/internals` |
| [🧭 Summarization トリガー — ライフサイクル T1–T5 とオーバーフロー判定](summarization-triggers-ja) | `docs/summarization/triggers` |
| [脅威モデル](threat-model-ja) | `docs/threat-model` |
| [🛡️ 128K MAX_TOKEN ガード](token-guard-ja) | `docs/token-guard` |
| [🛡️ 適用、エンドポイント、フロントエンド](token-guard-enforcement-ja) | `docs/token-guard/enforcement` |
| [🧵 ツール並列安全](tool-parallel-safety-ja) | `docs/tool-parallel-safety` |

[Repository](https://github.com/lasertsole/sherry_agent) · [Docs source](https://github.com/lasertsole/sherry_agent/tree/dev/docs)
