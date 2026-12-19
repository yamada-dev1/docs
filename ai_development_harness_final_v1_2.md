# 専用AI開発基盤 構想・基本設計案

- **版**: 最終整理案 1.2
- **基準日**: 2026-12-19
- **位置付け**: 構想・基本アーキテクチャ。詳細設計・実装仕様ではない。
- **主な改訂**: 作業単位ごとのコンテキスト最適化、新規Agentセッション、成果物の検証・確定、次工程への明示的な引き継ぎを中核概念として追加。並列性よりも、作業境界と情報投入の最適化を優先する。

## 0. 要約・最終方針

本基盤は、汎用AIエージェント製品に開発工程・業務知識・品質管理を委ねるのではなく、**開発作業を小さく明確な単位に分け、各作業に最適な知識・入力・Toolsを与え、検証済み成果物を介して次の作業へ引き継ぐ専用AI開発基盤**とする。

重視するのは、Agentを多数並列に動かすこと自体ではない。各作業に不要な会話履歴や情報を持ち込まず、必要な情報だけで新しいセッションを開始し、定義された成果物を確実に作成・検証し、次の作業に必要な情報だけを渡すことである。

基本構成は次のとおり。

- **DBOS Transact**：Workflow/Stepの永続実行、中断・再開、リトライ、実行履歴。
- **pydantic-graph**：開発工程・工程内作業のWorkflow構造、順序、分岐、合流。
- **PydanticAI**：各作業専用のAgent Session、Agent Loop、LLM接続、Tool Calling、構造化出力。
- **Work Definition / Work Executor**：作業内容・入力・出力・Knowledge・Tools・完了条件の定義と実行。
- **Context Builder**：作業単位で必要な情報を選択・構成し、実行コンテキストを準備。
- **Artifact / Handoff**：成果物の検証・確定・版管理と、次作業への入力引き継ぎ。
- **独自Controller**：上記の接合、実行可否・状態遷移・品質ゲート・成果物確定を制御。

Workflowとして管理する処理は規模にかかわらずGraphで表現する。一方、Agent内部の反復はPydanticAIに任せる。作業単位の実行は原則として逐次的に進め、並列実行は独立性と復旧性を確認した後に追加する。

**目標は、LLMに開発工程全体を自由に任せることでも、固定手順を機械的に流すことでもない。開発活動の枠組み・制約・品質ゲートを基盤で確立し、その中でAIが作業ごとに最適化されたコンテキストを使って柔軟に作業できる状態である。**

## 1. 目的と基本方針

汎用AIエージェント製品への依存から脱却し、システム開発に特化した専用AI開発基盤を構築する。基盤の大部分は既存ライブラリの組み合わせで実現し、独自実装は業務固有の作業定義、コンテキスト構築、Tools・Knowledge接続、実行制御、成果物検証に集中させる。

### 基本方針

1. **全体構造は先に設計する。** 後から必要になると予見できる責務・接続境界・制御機構は最初から設計に含める。
2. **初期実装は必要最小限にする。** 構造を先に固めることと、すべての機能を最初から作り込むことは区別する。
3. **作業を中心に設計する。** 工程を単にAgentへ指示するのではなく、目的・入力・知識・Tools・出力・完了条件を持つ作業単位として定義する。
4. **作業ごとにセッションとコンテキストを分離する。** 次の作業へ前工程の会話履歴をそのまま渡さず、新しいセッションに必要な情報だけを投入する。
5. **成果物を工程間の正式なインターフェースにする。** 成果物を検証・確定してから、次の作業の入力として引き渡す。
6. **Workflowの表現を統一する。** Workflowとして定義・管理する処理はGraphで表現し、規模による実装方式の分裂を避ける。
7. **並列性より作業品質を優先する。** まず作業境界、コンテキスト、成果物、引き継ぎの精度を確立し、並列化は必要に応じて追加する。
8. **実行の安全性と品質判定は基盤側で担保する。** LLMへの指示やコンテキストだけを安全境界・品質保証にしない。
9. **差し替え可能性は実際に必要な境界に設ける。** 将来の全Runtime・全Pluginに対応する汎用基盤は作らない。

## 2. 基本概念と責務の境界

設計上、Workflow、Work Definition、Work Instance、Execution Attempt、Agent Session、Context Package、Artifact、Handoffを区別する。これらを一つの「Agent実行」や「タスク」にまとめないことが重要である。

| 概念 | 意味 | 主な役割 |
|---|---|---|
| **Workflow** | 複数の作業と条件付き遷移を組み合わせた全体の流れ | 作業順序、分岐、差し戻し、合流、完了条件を定義 |
| **Work Definition** | 再利用可能な作業の定義・テンプレート | 目的、入力契約、Knowledge、Tools、制約、出力契約、品質条件を規定 |
| **Work Instance** | Workflow上に配置された具体的な作業の実行対象 | Work Definitionに実際の入力、対象、参照バージョン等を結び付ける |
| **Execution Attempt** | Work Instanceの1回の実行試行 | 開始・終了・再試行・失敗を識別し、実行条件と結果を追跡 |
| **Agent Session** | 1つの作業試行に対応するAgentの会話・実行セッション | 作業専用の新規コンテキストでAgent Loopを実行 |
| **Context Package** | Agent Session開始時に投入する作業専用の情報一式 | 必要な指示・入力・Knowledge・Tool仕様・制約を構成 |
| **Artifact** | 作業が生成する成果物 | 次工程へ渡す、検証済みの情報・データ・ファイル |
| **Handoff** | 成果物等を後続作業の入力へ対応付ける定義・処理 | 後続作業へ渡す情報を選択し、次のWork Instanceを開始 |

### 概念間の関係

- WorkflowはGraphとして定義し、作業単位を順序・条件に従って呼び出す。
- Work Definitionは作業の再利用可能な定義であり、Graphの構造そのものとは分ける。
- Work InstanceはWork Definitionに実際の対象・入力・参照バージョンを結び付けた具体的な作業である。
- Work Instanceの実行試行ごとにExecution Attemptを作成し、原則として新しいAgent Sessionを開始する。
- Context BuilderはWork DefinitionとWork InstanceからContext Packageを生成する。
- Agentの応答をそのまま次工程へ渡すのではなく、Output ContractとValidatorを通してArtifactとして確定する。
- Handoffは確定済みArtifactと必要な参照情報を、後続Work Instanceの入力契約へ対応付ける。

### 最も重要な境界

**会話履歴を工程間のインターフェースにしない。成果物と明示的な入力参照を工程間のインターフェースにする。**

前工程のAgentが何を考え、どのような会話をしたかを、次工程がすべて把握する必要はない。次工程に必要な判断・根拠・未解決事項があれば、それらを構造化された成果物として前工程に出力させる。会話履歴は調査・監査・同一実行の復旧など必要な用途で保持できるが、通常の工程引き継ぎには使用しない。

## 3. 柔軟にするもの／基盤側で固定するもの

| 領域 | Work Definition / Contextで変更するもの | 基盤側で固定・検証するもの |
|---|---|---|
| 開発活動 | 目的、作業内容、役割、Workflowテンプレート | 実行状態、許可された遷移、実行履歴 |
| 作業単位 | 入力、参照対象、作業条件、出力契約 | 作業状態、Attempt、Sessionのライフサイクル |
| Agent | 作業指示、役割、モデル設定、出力形式 | Session分離、利用機能、実行上限 |
| Context | 必要な資料、Knowledge、入力情報、参照範囲 | Context構築ルール、出典・版の追跡、機密情報管理 |
| Tools | 作業で利用可能なToolの候補 | 実行権限、引数検証、副作用管理、実行記録 |
| Knowledge | 参照する仕様・ソース・DB情報等 | 取得範囲、出典、版・リビジョンの追跡 |
| 成果物 | 出力内容・形式・品質基準 | Output Contractの検証、合否確定、保存・版管理 |
| Handoff | 次作業へ渡す成果物・項目・参照 | 入力契約との整合、遷移可否、状態確定 |

ここでいうContextはプロンプト本文だけではない。作業目的、入力、制約、成果物形式、参照資料、情報の出典、利用可能なToolsなどを含む作業実行時の入力情報一式である。ただし、Contextで変更できるのは、事前に用意された実行機能・Workflow・Toolの範囲内である。Contextだけで未実装の処理能力や新しい実行コードが生まれるわけではない。

## 4. 基本アーキテクチャ

```mermaid
flowchart TD
    U[利用者 / 開発者] --> API[操作API・薄いController]
    API --> D[DBOS Transact Workflow]
    D --> G[pydantic-graph]
    G --> WI[Work Instance Executor]
    WI --> WD[Work Definition / Input Contract]
    WI --> CB[Context Builder]
    WD --> CB
    H[前工程の確定Artifact / Handoff] --> WI
    K[Knowledge Adapter] --> CB
    T[Tool Registry / Policy] --> CB
    CB --> CP[Context Package / Version Manifest]
    CP --> A[PydanticAI: 新規Agent Session]
    A --> M[LLM / Model Provider]
    A --> TA[Tool Adapter]
    TA --> X[ローカル処理・MCP・既存ツール]
    A --> OUT[Output Contract]
    OUT --> V[Validator / Quality Gate]
    V -->|合格| AR[Artifact Repository]
    V -->|不合格| FIX[修正・再試行・差し戻し]
    AR --> HO[Handoff Resolver]
    HO --> G
    D --> J[(DBOS System Database)]
    AR --> META[(タスク・Artifact管理情報)]
```

図は論理的な責務関係を示す。DBOS WorkflowがGraphを実行し、GraphのノードからWork Instance Executorを呼び出す。Executorは作業定義と入力を基にContext Packageを構築し、PydanticAIで新規Sessionを開始する。出力はValidatorで検証し、合格した場合にArtifactとして確定する。Handoff Resolverが後続作業の入力を構成し、Graphが次の作業へ進む。

### 採用候補と責務

| 構成 | 主な責務 | 方針 |
|---|---|---|
| **DBOS Transact (Python)** | Workflow/Step、永続実行、障害後の再開、キュー、待機・通知 | 実行・耐障害性の主軸 |
| **pydantic-graph** | 全体工程・工程内作業のGraph表現、分岐、並列、合流 | Workflowの標準表現 |
| **PydanticAI** | 作業専用Agent Session、Agent Loop、LLM接続、Tool Calling、構造化出力 | Agent実行の主軸 |
| **Work Definition / Executor** | 作業の契約・実行条件の解決、Agent起動、結果受け渡し | 作業単位の共通実行方式 |
| **Context Builder** | 必要な入力・Knowledge・Tool仕様・制約の選択と構成 | 作業ごとのコンテキスト最適化の中心 |
| **Artifact / Handoff** | 出力の確定、版管理、後続作業への引き継ぎ | 工程間データ連携の主軸 |
| **独自Controller** | 上記の接合、状態遷移、実行可否、結果確定 | 薄いアプリケーション層に限定 |
| **Tool Adapter** | 既存ツールや外部機能の接続 | 少数の共通契約で差し替え可能にする |
| **Knowledge Adapter** | 仕様・ソース・DB情報等の検索・取得 | 情報源ごとの取得方法を隠蔽する |
| **Validator / Gate** | 機械的な検査、承認条件、実行可否 | LLMの自己評価だけで合格にしない |

## 5. Workflowの3階層とGraphの位置付け

3階層は、Workflowの**制御対象を整理する概念モデル**である。3つの独立したエンジンを導入するという意味ではない。

| 階層 | 制御対象 | 例 | 主な実装 |
|---|---|---|---|
| **1. 全体工程管理** | 1件の開発作業全体 | 仕様分析 → 設計 → 実装 → テスト → 完了 | pydantic-graph + DBOS Workflow |
| **2. 工程内管理** | 個々の工程・活動 | 仕様解析 → 項目抽出・業務ルール抽出・DB調査 → 統合・検証 | pydantic-graph + DBOS Workflow/Step |
| **3. Agent活動管理** | 個々のAgent Session内の実行 | LLM要求 → Tool利用 → 結果評価 → 継続／終了 | PydanticAI。DBOSDurabilityで永続実行 |

### Graphの標準化方針

**Workflowとして定義し、実行・進捗・結果を管理する作業は、規模にかかわらずGraphで表現する。** 全体工程だけGraphにし、簡単な工程内作業は別の独自Python制御にする、といった方式の分裂は避ける。

- 大きな開発工程も、工程内のまとまった作業もGraphとして定義する。
- 単純な一本道の作業もGraphで表現してよい。必要なら開始→1ノード→終了の小さなGraphにできる。
- 小さな作業を親Graphのノードとして表現できる場合、必ずしも独立Graphに分割しない。
- 文字列整形、データ変換、共通ロジックなど、Workflowとして独立管理しない補助処理は通常のPython関数にする。
- Agent内部のLLM・Tool反復はPydanticAIに任せ、外側のGraphでAgent Loopを再実装しない。

統一するのはWorkflowの表現形式であり、すべての関数をGraphノードにすることではない。Graphのノード粒度で作業のまとまりを表し、ノード内部の実装量で複雑さを調整する。

### Graphに統一するメリット

1. 工程規模ごとに逐次Python処理とGraphの2方式を扱う必要がなく、Controllerの実行・監視・結果連携を共通化しやすい。
2. 一本道の作業を分岐・並列・合流へ拡張しても、親側のWorkflow呼び出し契約を維持しやすい。
3. 工程内作業を独立Graphとして呼び出すか、親Graphのノードに含めるかを、再利用・独立実行の必要性で選べる。
4. Graph構造を基に作業経路を把握できる。GraphBuilderには構造をMermaid形式で出力する機能もある。

### Graphの粒度

| 対象 | 方針 |
|---|---|
| 開発全体の工程 | Graphにする |
| 工程内のまとまった作業 | Graphにする |
| 独立実行・再利用する作業 | 独立Graphとして定義する |
| 小さな逐次作業 | 親Graphのノード、または1ノードGraph |
| 単なる補助関数・データ変換 | Graph化せずノード内部で実装 |
| Agent内部の思考・Tool利用ループ | PydanticAIに任せる |

Graphを分割する判断は処理行数や分岐の有無ではなく、独立した作業単位として定義・再利用・実行・監視する価値があるかで行う。

### Graphの実装方式

初期の標準としては、型付きのStep・Edge・Decision・Spread・Joinを宣言的に記述できる`GraphBuilder`を第一候補とする。従来の`BaseNode`方式も利用可能だが、初期段階では両方式を無秩序に混在させず、基本方式を一つ選ぶ。複雑なノードの責務を通常の関数・クラスに分離することは妨げない。

## 6. 作業定義とWork Instance

作業の最適化を実現する中心は、Agentそのものではなく、**何をどの条件で実行させるかを定義するWork Definition**である。

### Work Definition

Work Definitionは、繰り返し利用する作業の定義である。例えば「仕様書から画面項目・入力制約・イベントを抽出する」「DBFluteの既存コードを調査し、変更候補を特定する」「実装差分をテストする」といった作業の型を定義する。

最低限、次の情報を持つ。

- `work_definition_id` / `version`
- `goal`：作業目的・期待する状態
- `role` / `instructions`：Agentの役割と作業指示
- `input_contract`：必須入力、任意入力、参照対象、形式
- `knowledge_refs`：利用するKnowledgeや検索範囲
- `tool_ids`：利用を許可されたTool識別子
- `constraints`：作業上の制約、禁止事項、実行範囲
- `output_contract`：期待するArtifactの形式・スキーマ
- `quality_gate_id`：適用する検証条件
- `model_profile`：モデルと実行パラメータの指定（必要な場合）
- `retry_policy`：再試行の条件・上限（基盤側の上限を超えない）

Work Definitionは、当初からファイル・サービス・レジストリへ細分化しない。Pydanticモデル等の一つの型付き構造として管理し、独立した変更・再利用の必要が生じた部分だけを分離する。

### Work Instance

Work Instanceは、Workflow内に配置された具体的な作業の実行対象である。Work Definitionに、作業対象、実際の入力参照、上流Artifact、対象ブランチやCommit、適用する定義バージョンなどを結び付ける。

最低限、次の情報を追跡する。

- `work_instance_id` / `workflow_instance_id`
- `work_definition_id` / `work_definition_version`
- `input_refs`：明示的な入力Artifact・外部参照
- `target_refs`：対象ソース、画面、API、テーブルなど
- `dependency_refs`：先行作業や必要な前提条件
- `state`：作業の実行状態
- `attempt_ids`：Execution Attemptの履歴
- `artifact_refs`：確定した出力

Work DefinitionとWork Instanceを分けることで、作業の型を再利用しながら、個々の実行では異なる対象・入力・Knowledgeを与えられる。

### GraphとWork Definitionの境界

- GraphテンプレートはPythonコードとして事前定義し、工程構造・処理ノード・遷移可能な経路を表す。
- GraphのWorkノードは、Work Definitionを指定または解決し、Work Instance Executorへ作業を委譲する。
- Work Definitionは作業の内容・入出力・利用可能な情報・品質条件を定義する。
- Agentの構造化結果を使って、Graph内の事前定義済みDecisionを選択することはできる。
- Contextから任意のGraphコードを生成・実行する汎用DSLは、現時点では作らない。

この境界により、作業内容の柔軟性を確保しながら、LLMによる任意Workflow制御や任意コード実行を防ぐ。

## 7. 作業単位のセッション管理

### 基本原則：1つの作業試行に新しいAgent Sessionを割り当てる

作業単位ごとにAgent Sessionを分ける。次の作業へ進むときは原則として新しいSessionを開始し、前工程の会話履歴・内部推論・Tool呼び出し履歴を、そのまま次工程へ引き継がない。

```mermaid
flowchart TD
    W1[Work Instance A] --> C1[Context Package A]
    C1 --> S1[新規 Agent Session A]
    S1 --> O1[Output / Artifact A]
    O1 --> V1{Validation}
    V1 -->|合格| H[Handoff]
    V1 -->|不合格| R[修正・再試行・差し戻し]
    H --> W2[Work Instance B]
    W2 --> C2[Context Package B]
    C2 --> S2[新規 Agent Session B]
    S2 --> O2[Output / Artifact B]
```

これは単に会話を短くするための分割ではない。**作業境界とコンテキスト境界を一致させ、Agentに渡す情報を作業目的に合わせて最適化するための設計**である。

### Sessionの単位とライフサイクル

- 原則として、1つのExecution Attemptに1つの新規Agent Sessionを割り当てる。
- Session内のLLM要求・Tool利用・結果評価・継続／終了はPydanticAIのAgent Loopに任せる。
- Session開始前にContext Packageを構築し、作業中に必要となった追加情報も、許可されたKnowledge/Tool経由で取得する。
- 作業完了・失敗・キャンセル時には、そのSessionの実行を終了する。
- 次のWork Instanceでは、別のContext Packageを用意し、新しいAgent Sessionを開始する。
- 会話履歴を次工程へ渡すのは例外とする。必要な判断・根拠・未解決事項は、Artifactまたは明示的なDecision Recordに抽出して渡す。

### 再試行・修正・復旧の区別

| 状況 | Sessionの扱い | 引き継ぐ情報 |
|---|---|---|
| Workflow/プロセス障害から同じ実行を復旧 | 同じExecution AttemptをDBOSの永続実行機構で再開・リプレイ | 同一Attemptの記録済みStep結果・Agent実行記録を利用 |
| 一時的な実行エラー後の再試行 | 新しいAttempt・新しいSessionを原則とする | 同じ入力スナップショットと定義版。必要に応じて失敗情報を構造化して追加 |
| Validatorの指摘を受けて修正 | 新しいAttempt・新しいSession | 元入力、確定前の出力、検証指摘を明示的な入力として渡す |
| 前工程へ差し戻し | 対象となる前工程の新しいAttempt・新しいSession | 差し戻し理由、修正対象、参照すべき成果物 |
| 人間による追加判断・入力変更 | 変更を記録した新しいContext Packageで新しいSession | 承認・指示・変更された入力を明示的に追加 |

同一実行の障害復旧と、作業をやり直す再試行は異なる。DBOSによる復旧では、同じ論理的な実行Attemptを継続できるよう記録を利用する。一方、明示的に再試行・修正する場合は、過去の会話状態を持ち越さず、新しいSessionで始める。

### セッション分離のメリット

1. **不要な履歴の排除**：前工程の長い会話、試行錯誤、無関係なTool出力が次工程のコンテキストを圧迫しない。
2. **知識の最適化**：作業の目的に応じてKnowledgeと入力範囲を切り替えられる。
3. **責務の明確化**：作業の入力・出力・完了条件が明確になり、失敗箇所を特定しやすい。
4. **再現性・監査性**：何を投入してどの成果物を作ったかをAttempt単位で追跡できる。
5. **モデル・役割の最適化**：作業ごとに適切なAgent指示・モデル設定・Tool構成を選択できる。

## 8. Context BuilderとContext Package

Context Builderは、作業定義に基づき、Agent Sessionに必要な情報だけを収集・整理する。大量の資料や会話履歴を一律に渡すのではなく、**何が必要かを作業単位で選択し、適切な粒度に絞って投入する**。

### Context Packageの構成要素

| 要素 | 内容 |
|---|---|
| 作業指示 | 目的、役割、実施事項、判断基準、終了条件 |
| 入力データ | 前工程Artifact、対象ソース、仕様書の抜粋、具体的な入力値 |
| Knowledge | 作業に必要な規約、業務知識、技術資料、DBメタデータ、関連コード |
| Tool仕様 | 使用できるTool、その用途、引数・出力形式、制約 |
| 制約・権限 | 読み取り／書き込み範囲、禁止操作、承認要件、実行上限 |
| Output Contract | 期待する成果物、型・スキーマ、必須項目、根拠・参照の要件 |
| Quality Gate | 検証項目、合格条件、機械判定・人間承認の条件 |
| Provenance | 参照元、バージョン、Commit、DBメタデータの版など |

### Context構築の方針

- **入力はArtifact参照を基本とする。** 必要な内容だけを取得・抜粋し、巨大なファイルや全ソースを無条件にプロンプトへ埋め込まない。
- **Knowledgeは作業目的に合わせる。** 仕様分析、設計、実装、テストで必要な情報源・検索範囲・取得粒度を変える。
- **Toolは作業に必要なものだけ提示する。** 利用候補を減らし、Toolの説明と引数仕様も必要な範囲で与える。
- **指示と参照データを分離する。** 仕様書、README、ソースコメント等の取得内容はデータとして扱い、信頼された実行指示として扱わない。
- **前工程の判断は構造化情報として渡す。** 判断理由や未解決事項が必要なら、専用のArtifact項目として明示する。
- **トークン量だけでなく情報の適合性を重視する。** 文字数を減らすこと自体が目的ではなく、必要情報の欠落を防ぎながら無関係な情報を除く。

### Context Manifestと再現性

Context Packageの作成時には、実際の情報をすべて重複保存するのではなく、少なくとも次のManifestを記録する。

- Work DefinitionとそのVersion
- Workflow / GraphテンプレートとそのVersion
- 入力Artifact IDとVersion、対象Git Commit・ファイル参照
- Knowledge参照元・版・検索条件・取得結果の識別情報
- Tool ID・Version・許可された権限範囲
- Agent設定、Model Provider / Model ID、主要実行パラメータ
- Prompt / instruction templateのVersion
- Output Contract / Quality GateのVersion
- Context Packageの識別子、必要に応じて内容Hash

認証情報・秘密情報をログやManifestへ平文保存しない。再現性のために必要な設定・参照を残しつつ、秘密値はSecret管理機構から実行時に解決する。

Contextを完全再現するために、全プロンプト・全データを無制限に複製する仕組みは作らない。初期段階では参照元の版、定義版、Tool実行履歴、Agent設定を追跡できることを優先する。

## 9. Output Contract、Artifact、Handoff

### Agentの「完了」と作業の「完了」は別

Agentが完了を宣言しただけではWork Instanceを完了扱いにしない。Agent出力をOutput Contractに照らして検査し、Quality Gateを通過し、Artifactを確定して初めて作業完了とする。

```mermaid
flowchart TD
    A[Agent Session] --> O[Raw Output]
    O --> C[Output Contract Check]
    C --> Q[Quality Gate]
    Q -->|合格| P[Artifactを確定・版管理]
    Q -->|不合格| F[修正・再試行・差し戻し]
    P --> H[Handoff Mapping]
    H --> N[次のWork InstanceのInput Contract]
```

### Output Contract

Output Contractは、Agentが何を返すかだけでなく、基盤が何を検証するかを定義する。

- 成果物の種類・形式（JSON、Markdown、ファイル、コード差分、テスト結果など）
- 必須項目・型・スキーマ・識別子
- 対象とした仕様・ソース・DB等の参照情報
- 判断結果、根拠、前提、未解決事項
- 変更内容・副作用・生成ファイルの一覧
- 後続作業が利用するための情報
- 作業固有の完了条件

自由記述を許す場合も、後続作業のために必要な情報は構造化フィールドとして持たせる。

### Validator / Quality Gate

- スキーマ、必須項目、参照整合性、ファイル生成状態などを機械的に検査する。
- ソースコードなら構文、コンパイル、静的解析、テスト等を適用する。
- 仕様と生成物の整合性は、機械検証可能な項目と人間の判断が必要な項目を分ける。
- LLMによる自己評価は補助情報とし、唯一の合否判定にしない。
- 不合格の場合はArtifactを正式成果物として公開せず、修正・再試行・前工程への差し戻し・人間確認のいずれかへ進める。

### Artifact

Artifactは、Work Instanceが生成し、Validatorを通過して確定した成果物である。作業中の一時出力や未検証の候補と、正式に確定したArtifactを区別する。

最低限、次を管理する。

- Artifact ID、種類、Version、保存先
- 作成元Work Instance / Execution Attempt
- 適用したOutput Contract / Quality GateのVersion
- 入力Artifact・参照対象・Context Manifestへの関連
- 検証結果・承認情報
- 作成日時、内容Hash等の完全性情報
- 状態（Draft、Validated、Approved、Superseded等、必要な状態に限定）

Artifactは原則として不変の版として扱い、更新時は新しいVersionを作成する。Git管理対象のソースコード等は、Git CommitやPatchなど既存の正本に結び付ける。

### Handoff

Handoffは、確定Artifactを後続Work InstanceのInput Contractへ対応付ける処理である。前工程の出力をすべて無条件に渡すのではなく、次工程の目的に必要なArtifact・項目・参照だけを選ぶ。

- どのArtifactのどのVersionを渡すか
- 後続Work Definitionのどの入力に対応させるか
- 必要な補足情報・Decision Record・未解決事項
- 対象ソースや仕様などの参照バージョン
- 後続作業を開始可能にする条件

WorkflowはHandoffの成立後に次のWork Instanceへ進む。成果物が未検証、参照版が不整合、必須入力が欠落している場合は遷移させない。

## 10. DBOSとGraphの関係

DBOSとpydantic-graphは競合するワークフローエンジンではなく、担当範囲が異なる。

- **pydantic-graph**：何をどの順序・条件で実行するかというWorkflow構造を表す。
- **DBOS Workflow**：Graph実行を永続的に進め、実行履歴を記録し、障害後に再開する。
- **DBOS Step**：再実行を避けたい外部I/O・非決定的処理などの結果をチェックポイントする。

### GraphとDBOS Stepの区別

Graphノードは業務上の作業単位、DBOS Stepは耐障害性のためのチェックポイント単位である。

- 純粋で決定的な軽い処理はGraphノード内で直接実行してよい。障害後に再実行されても問題ない。
- LLM要求、外部API、DB・ファイルアクセス、Git変更など、非決定的または副作用のある処理はDBOS Step、またはDBOS連携済みAgent経由で実行する。
- 全Graphノードを機械的にDBOS Step化しない。チェックポイントの記録コストと再実行コストを比較し、必要な境界に置く。
- 一つのDBOS WorkflowからGraph全体を実行する方式を基本とする。Graphごとに必ずDBOS Workflowを作るわけではない。
- 独立してキューイング・並列実行・キャンセル・再試行・ライフサイクル管理したいGraphのみ、DBOSの子Workflowとして切り出す。

### Graphの永続化・再開

pydantic-graph v2はGraph自身の状態スナップショット・再開機能を提供しない。したがって、Graphの実行をDBOS Workflow内で行い、外部I/Oや非決定的処理の結果をDBOS Stepに記録する。復旧時はWorkflowとGraphのコードが再実行され、完了済みStepの記録結果が再利用されることで、同じ入力・結果に基づく経路を再現する。

成立条件は次のとおり。

1. DBOS Workflow本体は決定的にする。同じ入力と記録済みStep結果から、同じStepを同じ順序・引数で呼び出す。
2. 時刻取得、乱数、外部アクセス、LLM応答などをWorkflow本体で直接取得せず、StepまたはDBOS連携機能を通す。
3. Graphの分岐判断に使う非決定的な値は、DBOS Stepの戻り値など、復旧時に同じ値を取得できるものにする。
4. Graphノードの実行中に副作用を直接行わない。副作用を伴う処理はDBOS Stepに分離し、冪等性も確保する。
5. Graphの状態・中間結果は再実行可能な型・データとして扱う。プロセス内の一時オブジェクトだけを復旧の根拠にしない。
6. 工程Graphから工程内Graphを呼び出す場合は、明示的な関数・ノード・子Workflowによる合成として実装する。pydantic-graphに汎用的なネスト／永続化機能が備わっているとは仮定しない。

### Agent SessionとDBOSの復旧

Agent Sessionの分離とDBOSの永続実行は矛盾しない。対象を区別する。

- 同じExecution Attemptが障害で中断された場合は、DBOSの記録を利用して**同じ論理実行を復旧**する。これは新しい作業への履歴引き継ぎではない。
- Work Instanceが正常終了し、次のWork Instanceへ進む場合は、前Sessionの会話履歴を引き継がず、Context Packageを新たに作り、新規Agent Sessionを開始する。
- 明示的な再試行・修正作業では新しいExecution Attempt・Sessionを作り、前回の会話全体ではなく、入力Artifactと必要な検証指摘等を明示的に渡す。

PydanticAIの`DBOSDurability`は、Agent実行のモデル要求・Tool通信等をDBOSの耐障害実行と接続するために使う。Agentを新規作成・実行する際に、前Work Instanceのmessage historyを渡さないことがセッション分離の基本となる。

### 並列実行

DBOSは並列Stepを扱えるが、同一Workflow内の非同期処理はStep開始順の決定性が必要になる。pydantic-graphの並列実行機能とDBOSのStep記録を組み合わせる場合は、開始順の予約などDBOS側の要件を満たす必要がある。

本基盤では並列性を第一の設計目標にしない。

- まず逐次Graph・逐次Agent実行で、作業の分離、Context、Artifact、Handoff、復旧性を確立する。
- 並列化は、相互依存しない作業が明確で、入力・出力契約と成果物の競合回避ができる場合に限る。
- 独立した並列作業は、開始順を決定できる形にするか、DBOS子Workflowへ分離する。
- 完了順が変わっても結果が変わらないよう、入力・出力を識別子で対応付け、合流時の順序・集約方法を明示する。
- Graphが並列処理を記述できることと、DBOS上で安全に復旧できることは別々にテストする。

## 11. AgentとDBOSの接続

PydanticAIのAgent内部制御はPydanticAIに任せ、DBOSの永続実行と接続する。現行のPydantic AI公式資料では、新規実装は`DBOSDurability` CapabilityをAgentに付与し、`agent.run()`を明示的に`@DBOS.workflow`内で実行する方式が案内されている。従来の`DBOSAgent`ラッパー方式は非推奨として扱う。

- `DBOSDurability`は、AgentがDBOS Workflow内で動作する際にモデル要求・MCP通信などをDBOS Stepへルーティングする。
- `DBOSDurability`を付けただけでは永続化されない。`agent.run()`をDBOS Workflow内から呼ぶ必要がある。
- Agent名やMCP Toolset IDなど、復旧時に識別に使う値は安定させる。
- Agentに登録した独自Tool関数の全てが自動的にDBOS Stepになるわけではない。I/Oや副作用を伴うToolは明示的にDBOS Step化するか、DBOS上で安全に実行できるTool Adapterを通す。
- Toolがファイル更新、Git操作、外部API更新などを行う場合、Step再試行時の二重実行を防ぐため、冪等性キー・状態確認・実行結果の照合を設ける。
- DBOSDurabilityにはTool並列実行のモードがあるが、利用可能なモード・制約は採用バージョンに依存する。最初から無制限な並列実行を前提にしない。

## 12. ToolとKnowledgeの差し替え

### Tool

Tool差し替えのために、最初から汎用Plugin Marketplaceや巨大なTool Gatewayを作る必要はない。次の最小契約を揃え、実行方式ごとのAdapterを設ける。

- 安定したTool IDとVersion
- 入力・出力スキーマ
- 用途と副作用の有無
- 必要な権限・実行範囲
- 実行結果・エラー形式
- タイムアウト・リトライ可否などの実行条件

プロセス内Python関数で足りるものをMCP化する必要はない。Node.js等の既存資産や別プロセス・別環境のToolを接続する場合は、MCPまたは明示的なAPI Adapterを利用する。

許可されたTool群の提示と実行時チェックは共通の経路に集約する。ファイル書き込み・コマンド実行・Git操作等の危険な操作は、LLMの判断ではなく、ホスト側の権限・実行環境でも制限する。

### Knowledge

Knowledgeは情報源ごとの取得方式をAdapterの背後に隠す。初期の共通操作は原則として次で足りる。

- `search(query, scope)`：対象範囲から候補を検索
- `read(resource_ref, range)`：指定した情報を取得

取得結果には出典と版・リビジョンを付ける。DBFluteのメタデータ照会や生成クラスのメソッド解決など、ドメイン固有の操作は専用Toolとして残す。すべてを汎用検索APIに押し込めない。

最初からベクトルDB、共通RAG基盤、汎用ナレッジ管理製品を追加する必要はない。既存のファイル構造、Git、DBメタデータ、SQLite FTS等を活用し、検索精度が不足した対象だけを強化する。

### 作業定義との結び付け

ToolとKnowledgeは全Agentへ一律に公開するのではなく、Work Definitionで利用候補・検索範囲を宣言し、Context BuilderとTool実行側の両方で制御する。ContextにTool IDが書かれているだけでは権限を与えない。実行時の認可は必ずホスト側で再検証する。

## 13. 独自実装として残す範囲

独自Controllerを小さくすることは重要だが、独自実装がControllerだけで済むわけではない。業務開発固有の価値は主に次の部分にある。

1. **Work Definition / Work Instance管理**：作業の目的・入力・出力・利用知識・Tool・完了条件を定義する。
2. **Context Builder**：作業ごとに必要な情報を選び、版・出典を追跡可能なContext Packageにする。
3. **Domain Tool / Knowledge Adapter**：既存の仕様書、ソースコード、DBFlute、DBメタデータなどを正確に扱う。
4. **Artifact / Handoff**：成果物の確定・版管理と、後続作業の入力への対応付けを行う。
5. **Validator / Gate**：仕様との整合性、生成物の構造、コンパイル・テスト、レビュー条件を機械的に検証する。
6. **薄いController / Work Executor**：DBOS、Graph、Agent、Adapterの呼び出し・結果連携・状態確定を行う。
7. **最小の運用操作**：開始、状態確認、承認・差し戻し、再実行、キャンセルなど。

Policyは最初から独立したポリシーエンジンにしない。まずPythonの型付き関数・設定で、実行可否・承認要否・品質ゲートを明示する。複雑なルール管理が実際に必要になった時点で専用エンジンを評価する。

## 14. 状態・成果物・永続化

状態を二重管理しないため、次の区別を守る。

| データ | 正本・保管先 | 用途 |
|---|---|---|
| DBOS Workflow/Stepの実行状態 | DBOS System Database | 実行再開・Step再利用・実行履歴 |
| Work Definition / Workflow定義 | Git等のバージョン管理 | 作業内容・工程構造の正本 |
| Work Instance / Execution Attemptの業務状態 | 必要最小限のアプリケーション管理データ | タスク状態、Attempt、承認、成果物参照、定義版 |
| Context Manifest | Artifact/タスク管理ストア | 入力・Knowledge・Tool・モデル等の追跡 |
| Artifact | Git、ファイル保管先、成果物Store等 | 開発成果物そのもの |
| LLM会話・実行記録 | DBOS履歴等、必要な範囲で保存 | 同一実行の復旧、調査・監査・品質改善 |

DBOSの実行ジャーナルを成果物管理DBとして使わない。一方で、DBOSのWorkflow状態をそのまま別DBへ全面複製する専用Repositoryも作らない。画面表示や業務上必要な状態だけをアプリケーション側で保持する。

### 作業状態の例

Work Instanceは少なくとも、次のような状態を区別できるようにする。実際の状態名・遷移は実装時に確定する。

- `pending`：実行待ち
- `preparing`：入力・Contextを準備中
- `running`：Agent作業中
- `validating`：出力検証中
- `waiting_approval`：人間の判断待ち
- `completed`：Artifact確定・Handoff可能
- `failed`：再試行対象または処理不能
- `blocked`：入力不足・上流未完了等で実行不可
- `cancelled`：明示的なキャンセル

Agent Sessionの状態とWork Instanceの状態を同一視しない。Agentが出力を返してSessionが終了しても、Validatorが未完了ならWork Instanceは`validating`等の状態に留まる。

### DBOS System Database

DBOS PythonはSQLiteを利用でき、公式資料では本番利用にPostgreSQLを推奨している。既存業務DBがMySQLであっても、DBOSのSystem DatabaseにそのMySQLをそのまま指定できるとは考えない。

- 開発・単一プロセスの検証：SQLiteを選択肢とする。
- 本番・複数プロセス運用：PostgreSQLを基本候補とする。
- PostgreSQLを別途用意する運用負荷は、DBOS採用判断に含める。

## 15. 人間による介入と品質ゲート

人間による承認・差し戻しは、後付けの例外機能ではなく、最初から実行モデルに含める。ただし、初期に大規模な管理画面を作る必要はない。

- DBOS Workflowを承認待ちで安全に停止し、承認結果を受けて再開できるようにする。
- 最小の操作UIまたはCLIで、タスク一覧、現在工程、Work Instance、Artifact、承認・差し戻し・再実行・キャンセルを扱えるようにする。
- 承認は対象ArtifactのVersionと判断者・判断時点を記録する。
- 承認後に入力やArtifactが変更された場合は、古い承認をそのまま有効とみなさず、再検証・再承認の要否を判定する。
- LLMによる自己評価は参考情報とし、型・構文・コンパイル・テスト・成果物の整合性など機械判定できる項目はValidatorで確認する。
- 高リスク操作、仕様の曖昧さ、品質ゲート不合格など、基準に該当する場合は人間へ戻す。

## 16. 移植性・抽象化の範囲

目指す移植性は、まず**同じWork Definition・Context構成・Tool/Knowledge契約・Artifact契約を使い、接続先を差し替えて異なる開発活動を実現できること**である。

一方、基準実装はPythonを中心とする。DBOS Transact Python、PydanticAI、pydantic-graphのコードや実行モデルが、そのまま別言語・別Agent Runtimeへ移植できるわけではない。

- Work Definition、Input/Output Contract、Tool/Knowledge識別子、Artifact参照はシリアライズ可能な形にする。
- Python固有のGraph定義、Agent実装、DBOS実装は実装層に閉じ込める。
- 別Runtime・別言語向けの実装は、実際に第2の実行環境が必要になってから追加する。
- 全言語共通のWorkflow DSLや、複数Workflowエンジンを交換するための抽象化は現時点では作らない。

これは将来の差し替えを妨げないための境界設計であり、現時点で複数環境への対応を実装するという意味ではない。

## 17. 最初から設計するもの／先行実装しないもの

### 最初から設計に含める

- 3階層のWorkflow概念と各責務
- Workflow表現としてのGraph統一方針とGraphの粒度
- Work Definition / Work Instance / Execution Attemptの区別
- 作業ごとに新しいAgent Sessionを開始する原則
- 同一Attemptの障害復旧と、新しいAttemptによる再試行の区別
- Context BuilderとContext Package / Manifest
- Input Contract / Output Contract
- Artifactの確定・版管理とHandoff
- DBOSによる永続実行・再開とStep境界
- GraphとDBOSの決定性・復旧上の接続方法
- PydanticAI AgentとDBOSの接続
- Tool/Knowledgeの差し替え境界
- 実行権限と品質ゲート
- Work Instance・Session・Artifact・入力参照の対応関係
- 人間承認・差し戻しの流れ
- 実行ログと最低限の追跡情報

### 現時点では実装しない／必要性を確認してから判断する

- 並列Agent実行の最大化や複雑な分散スケジューラ
- 複数Agent Runtime・複数Workflowエンジンへの完全対応
- 任意のGraphをLLMやJSONから動的生成する汎用DSL
- 独自Workflowエンジン
- 汎用Plugin Marketplaceや大規模なTool Registry製品
- OPA/Cedar等の独立した汎用Policyエンジン
- 専用RAGプラットフォームやベクトルDBの先行導入
- 専用Observability基盤や高度な管理コンソール
- すべてのGraphノードをDBOS Step化すること
- すべてのGraphを独立したDBOS Workflowとして起動すること
- 補助関数や単なるデータ変換までGraph化すること
- 前工程の会話履歴を後続工程へ自動転送する仕組み
- Contextを無制限に保存・複製する仕組み

## 18. 初期実装で確認すべき一連の流れ

全体設計を先に定めたうえで、初期実装では一連の開発活動を通して、作業単位の分離・Context・Artifact/Handoffと、各ライブラリの接合・復旧性を確認する。

1. 開発タスクを登録し、Workflow / GraphのVersionを固定する。
2. 最初のWork Instanceを生成し、Work Definition・入力参照・対象ソース版を確定する。
3. Context Builderが必要な仕様情報・既存コード・DBFlute情報・Tool仕様を選択し、Context Manifestを作成する。
4. DBOS Workflow内で新しいExecution Attemptを開始し、そのAttempt専用のAgent Sessionを開始する。
5. PydanticAI Agentが許可されたToolsを利用して作業し、Output Contractに沿った結果を返す。
6. Validatorが出力を検査し、不足・矛盾・品質不合格があれば、修正・再試行・差し戻し・人間確認の定義済み経路へ進める。
7. 合格した出力をArtifactとして確定し、作成元Attempt・Context Manifest・入力参照・検証結果と関連付ける。
8. Handoff Resolverが後続Work DefinitionのInput Contractに合わせてArtifact・項目・参照を割り当てる。
9. 次のWork Instanceを開始し、前工程の会話履歴を渡さず、新しいContext PackageとAgent Sessionで作業を行う。
10. 最終工程まで同じ流れを繰り返し、全体Workflowの完了条件を満たしたら完了とする。

### 初期検証の重点項目

- 作業定義に応じてKnowledge・Tools・入力が適切に切り替わること。
- 前工程の会話履歴を次工程へ持ち込まず、成果物・必要なDecision Recordだけで作業を継続できること。
- 次工程のContext Packageが、指定した入力・Knowledge・Tool・定義Versionに基づいて構築されること。
- Agentの自己申告だけではWork Instanceが完了せず、Validator通過後にArtifactが確定すること。
- ArtifactのVersion・出典・検証結果を追跡できること。
- Handoff時に後続のInput Contractと整合性を検証できること。
- 同一Attemptの障害復旧ではDBOSの記録済みStep結果が利用されること。
- 明示的な再試行では新しいAttempt・Sessionが作成されること。
- 承認待ちから再開でき、承認対象Artifactが変更された場合の扱いが明確であること。
- Tool権限違反を拒否でき、外部副作用を冪等に扱えること。
- Workflow・Graph・Work Definition・Output ContractのVersion変更時の扱いが定義されていること。
- 逐次実行を基準に復旧を確認したうえで、必要な並列処理を追加検証できること。

## 19. 採用上のリスク・確認事項

| 項目 | 評価・対処 |
|---|---|
| DBOSの永続化DB | 既存MySQLとは別にPostgreSQLが必要になる可能性が高い。運用負荷と費用を採用判断に含める。 |
| Graph v2の非永続性 | Graph自身のスナップショット・再開はない。DBOS Workflowの再実行とStep記録で成立する設計・テストが必須。 |
| GraphとDBOS Stepの境界 | Graphノードは業務上の作業単位、DBOS Stepはチェックポイント単位。全ノードをStep化せず、I/O・非決定性・副作用の境界に置く。 |
| DBOSの決定性・例外 | Workflowの分岐とStep開始順を再現できるようにする。非決定的処理はStepへ。クラッシュ復旧と業務例外の再試行は別扱いにする。 |
| Agent Sessionの復旧 | 同一Attemptの障害復旧ではDBOS記録を利用し、次作業・明示的再試行では新規Sessionを使う。両者を混同しない。 |
| Contextの過不足 | 情報を減らすこと自体を目的にしない。必要情報の欠落を検出する評価ケースを用意し、情報選択の精度を測る。 |
| Knowledgeの陳腐化 | Context Manifestへ参照元・Versionを記録し、対象ソースや仕様が更新された場合に再実行・再検証が必要か判断する。 |
| Artifactの整合性 | 未検証出力を正式Artifactとして公開しない。Artifact Versionと承認対象を結び付ける。 |
| Handoffの不整合 | 後続Input Contractとの対応関係を明示し、必須情報不足やVersion不整合を検出してから次作業へ進む。 |
| 外部副作用 | DBOS Stepは再試行され得る。ファイル・Git・外部API操作は冪等化または実行結果の照合が必要。 |
| Agent並列実行 | PydanticAIとDBOS連携の並列実行にはバージョン・実行モード上の制約がある。逐次実行を基準にし、並列の復旧を個別に検証する。 |
| Workflowコードの更新 | Step構成・順序の変更は復旧に影響する。`application_version`、旧Workflowの完了待ち、または互換性維持の運用方針が必要。 |
| API変化 | PydanticAI HarnessやDBOS連携APIは更新され得る。依存バージョン固定と更新テストを行う。 |
| 他Runtimeへの移植 | 基準実装はPython固有。共通契約を保つことで将来のAdapter追加を可能にするが、完全移植性は保証しない。 |
| Graph標準化のコスト | 単純作業にもGraph定義の初期記述が必要になる。その代わり実行経路・状態・可視化・Controllerの扱いを統一する。Graphノードの粒度を大きく保ち、補助関数まで細分化しない。 |

## 20. 最終方針

本基盤は、**作業単位ごとに専用の入力・Knowledge・Tools・制約を組み立て、新規Agent Sessionで実行し、検証済みArtifactを次の作業へ引き継ぐことで、開発活動全体を最適化する専用AI開発基盤**とする。

- DBOS Transactを永続Workflow実行の主軸とする。
- pydantic-graphを全体工程・工程内作業を含むWorkflowの標準表現とする。Workflowとして管理する処理はGraphに統一し、複雑さはGraphのノード粒度で調整する。
- DBOS WorkflowはGraph実行の永続化・復旧単位とし、DBOS Stepは外部I/O・非決定的処理・副作用など必要な境界に配置する。
- PydanticAIは各作業のAgent Sessionと、その内部の判断・反復・Tool Callingを担う。
- 1つのExecution Attemptに新しいAgent Sessionを割り当て、次のWork Instanceへは原則として会話履歴を引き継がない。
- Work Definition / Work Instanceにより、目的・入力・Knowledge・Tools・制約・出力形式・完了条件を作業ごとに定義する。
- Context Builderが作業に必要な情報だけを選択・構成し、Context Manifestで入力・参照元・定義Versionを追跡する。
- Output ContractとValidatorにより出力を検証し、合格した成果物だけをArtifactとして確定する。
- Handoffにより、確定Artifactと必要な参照情報を後続作業のInput Contractへ対応付ける。
- ToolとKnowledgeは小さな共通契約とAdapterで差し替えられるようにする。
- 権限・状態遷移・品質判定・成果物保存の確定は基盤側で行う。
- 並列性は優先目標とせず、まず逐次的な作業の分離・コンテキスト最適化・成果物品質・引き継ぎの確実性を確立する。
- 独自Controllerは接合層に留め、汎用Workflowエンジン、Plugin基盤、Runtime抽象化を作り込まない。
- 全体構造は先に固め、初期実装では代表的な一連の開発活動を通して接合・復旧・品質を検証する。

**本基盤の最適化単位はAgentや並列タスクの数ではなく、明確な入出力と完了条件を持つ「作業」である。** 作業ごとに必要な情報を最適化し、新しいセッションで実行し、検証済みの成果物だけを次工程へ渡す。この一連の仕組みを開発基盤の中心に置く。

---

## 参考資料（公式資料を中心に確認）

以下は2026-12-19時点で確認した資料。APIや推奨方式は変更され得るため、実装時には採用バージョンのドキュメントを再確認する。

### DBOS Transact

1. [DBOS Python Programming Guide](https://docs.dbos.dev/python/programming-guide) — Workflow/Stepと実行復旧の基本。
2. [DBOS Workflows](https://docs.dbos.dev/python/tutorials/workflow-tutorial) — Workflowの決定性、並列Step、再実行。
3. [DBOS Steps](https://docs.dbos.dev/python/tutorials/step-tutorial) — I/O・非決定的処理をStepにする考え方。
4. [DBOS Configuration](https://docs.dbos.dev/python/reference/configuration) — SQLite / PostgreSQLと`application_version`。

### PydanticAI / pydantic-graph

5. [Pydantic AI: Durable Execution with DBOS](https://pydantic.dev/docs/ai/capabilities/durable_execution/dbos/) — `DBOSDurability`の利用方法、旧`DBOSAgent`の非推奨化、Agent・Toolsetの要件。
6. [Pydantic AI: DBOS Durability API](https://pydantic.dev/docs/ai/api/pydantic-ai/durable_exec/) — `DBOSDurability`のAPIと並列実行モード。
7. [Pydantic Graph: Graph Builder](https://pydantic.dev/docs/ai/graph/builder/) — GraphBuilder、Step、Decision、Spread、Join、可視化。
8. [Pydantic Graph: Graph Builder API](https://pydantic.dev/docs/ai/api/pydantic_graph/graph_builder/) — Graphの型・API。
9. [Pydantic Graph: Persistence and Resumability](https://pydantic.dev/docs/ai/graph/builder/) — Graph自体は状態スナップショットを行わず、耐障害実行はDurable Executionに委ねる説明。
