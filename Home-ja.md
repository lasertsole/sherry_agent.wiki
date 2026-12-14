# Sherry Wiki

> **Sherry Wiki** · [English](Home) · [中文](Home-zh) · **日本語** · [한국어](Home-ko)

Sherry Agent の機構ドキュメント：コンテキスト管理、ツールと安全性、記憶、オーケストレーション、評価。リポジトリの `wiki/` から生成。

| トピック | ソース |
| :--- | :--- |
| [🔎 Code Intel：サブエージェントのための四層コード検索](code-intel-ja) | `wiki/code-intel` |
| [🧭 コンテキスト統治：永続化、退避、スライス、オーバーフロー・クリップ](context-governance-ja) | `wiki/context-governance` |
| [🗜️ 退避、メディア、オーバーフロー](context-governance-eviction-ja) | `wiki/context-governance/eviction` |
| [🧱 安定したシステムプロンプトとリマインダー層](context-governance-system-reminder-ja) | `wiki/context-governance/system-reminder` |
| [🔧 ツール結果エンリッチメントキュー](context-governance-tool-result-enrichment-ja) | `wiki/context-governance/tool-result-enrichment` |
| [🐞 デバッグループ：ブラウザ捕捉と LSP 編集時診断](debug-loop-ja) | `wiki/debug-loop` |
| [デスクトップ自動化（CUA）](desktop-ja) | `wiki/desktop` |
| [評価](evals-ja) | `wiki/evals` |
| [🧪 プロダクト側の評価実践知見](evals-product-practices-ja) | `wiki/evals/product-practices` |
| [🛡️ プロダクト側の B クラス評価実践知見](evals-product-practices-b-ja) | `wiki/evals/product-practices-b` |
| [経験システムアーキテクチャ](experience-ja) | `wiki/experience` |
| [専門家チームモード](expert-team-ja) | `wiki/expert-team` |
| [🛡️ ファイル書き込みの安全性](file-safety-ja) | `wiki/file-safety` |
| [🏢 Fleet デプロイ：テナントごとに 1 つの Sherry cell](fleet-ja) | `wiki/fleet` |
| [有限状態機械マトリクスカバレッジ](fsm-coverage-ja) | `wiki/fsm-coverage` |
| [GraphRAG パスクエリ](graph-rag-ja) | `wiki/graph-rag` |
| [🛡️ 高リスク操作の保護](high-risk-guard-ja) | `wiki/high-risk-guard` |
| [🔁 LDW リプレイ](ldw-ja) | `wiki/ldw` |
| [🔁 LLM リトライ予算とカウント](llm-retry-ja) | `wiki/llm-retry` |
| [🧠 LLM Wiki グラフ層](llm-wiki-ja) | `wiki/llm-wiki` |
| [🧠 ローカルモデル daemon：Embed、Reranker、ローカル Chat](local-model-daemons-ja) | `wiki/local-model-daemons` |
| [⏳ 長時間タスク：TaskFlow、予算、締め切り、記憶、継続性](long-running-tasks-ja) | `wiki/long-running-tasks` |
| [🧩 TaskFlow エンジン — DAG、再試行、予算、締め切りとボード](long-running-tasks-engine-ja) | `wiki/long-running-tasks/engine` |
| [🚦 判定ゲート — ステップ／フローが「完了」と言えるのは誰の判定か](long-running-tasks-gates-ja) | `wiki/long-running-tasks/gates` |
| [📋 エビデンス台帳 — 検証監査トレイル](long-running-tasks-gates-evidence-ledger-ja) | `wiki/long-running-tasks/gates/evidence-ledger` |
| [🚦 並行レーン — MAIN · SUBAGENT · BACKGROUND_REVIEW · NESTED](long-running-tasks-lanes-ja) | `wiki/long-running-tasks/lanes` |
| [🧠 メモリと継続性](long-running-tasks-memory-ja) | `wiki/long-running-tasks/memory` |
| [TaskFlow — DAG 依存関係を持つ永続的マルチステップタスクフロー](long-running-tasks-taskflow-ja) | `wiki/long-running-tasks/taskflow` |
| [TaskFlow 上の計画・規律レイヤー](long-running-tasks-todolist-ja) | `wiki/long-running-tasks/todolist` |
| [📦 TodoList データレイヤー — プラン、Boulder、台帳、registry.db](long-running-tasks-todolist-data-ja) | `wiki/long-running-tasks/todolist/data` |
| [🛡️ TodoList 強制レイヤー — E1–E7 とオーケストレーター規律](long-running-tasks-todolist-enforcement-ja) | `wiki/long-running-tasks/todolist/enforcement` |
| [🛠️ WorkMode サブメカニズム — タスクレベルの信頼性と調整](long-running-tasks-workmode-ja) | `wiki/long-running-tasks/workmode` |
| [🔁 暴走ループ防止：ガード、ブレーカー、クラッシュゲーティング](loop-prevention-ja) | `wiki/loop-prevention` |
| [🖼️ メディアパイプライン：圧縮、ネイティブ読み込み、履歴予算、Artifact、画像生成](media-pipeline-ja) | `wiki/media-pipeline` |
| [ミーティングモード](meeting-mode-ja) | `wiki/meeting-mode` |
| [パッケージ版デスクトップの起動信頼性](packaged-desktop-ja) | `wiki/packaged-desktop` |
| [Plan-Then-Execute プランモード](plan-mode-ja) | `wiki/plan-mode` |
| [🧰 プログラム的ツール呼び出し（PTC）](ptc-ja) | `wiki/ptc` |
| [ライブ配信の安全フィルター](safety-filter-ja) | `wiki/safety-filter` |
| [🛡️ ツールサンドボックス: terminal、python_repl、PTC](sandbox-ja) | `wiki/sandbox` |
| [🧱 分離機能と優先順位](sandbox-isolation-ja) | `wiki/sandbox/isolation` |
| [セッションメモリ設計（SESSION プラン）](session-memory-ja) | `wiki/session_memory` |
| [🔁 ストリーム回復](stream-recovery-ja) | `wiki/stream-recovery` |
| [🧩 サブエージェント設計：二軸ロール、権限ガード、階層化された完了ゲート](subagent-ja) | `wiki/subagent` |
| [🗜️ コンテキスト圧縮：Summarization ミドルウェア](summarization-ja) | `wiki/summarization` |
| [🧠 Summarization 内部 — 切り詰め、圧縮、要約、ガード](summarization-internals-ja) | `wiki/summarization/internals` |
| [🧭 Summarization トリガー — ライフサイクル T1–T5 とオーバーフロー判定](summarization-triggers-ja) | `wiki/summarization/triggers` |
| [スーパーエージェント](super-agent-ja) | `wiki/super-agent` |
| [脅威モデル](threat-model-ja) | `wiki/threat-model` |
| [Session Token 予算](token-budget-ja) | `wiki/token-budget` |
| [🛡️ 200K MAX_TOKEN ガード](token-guard-ja) | `wiki/token-guard` |
| [🛡️ 適用、エンドポイント、フロントエンド](token-guard-enforcement-ja) | `wiki/token-guard/enforcement` |
| [🧵 ツール並列安全](tool-parallel-safety-ja) | `wiki/tool-parallel-safety` |
| [🧩 WASM プラグイン宿主](wasm-plugins-ja) | `wiki/wasm-plugins` |

[Repository](https://github.com/lasertsole/sherry_agent) · [Docs source](https://github.com/lasertsole/sherry_agent/tree/dev/wiki)
