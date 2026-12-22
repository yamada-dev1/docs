# 専用AI開発基盤：実装方針・構成見直し案

- **版**: Ver.1.3
- **基準日**: 2026-12-22
- **位置付け**: 既存のVer.1.2構想を、実装着手後の見直しと人間向けUI/UXを含む実装方針へ具体化したもの
- **対象**: Work Unit、Workflow、Context、Agent Session、Artifact/Handoff、管理UI、実行管理
- **前提**: 既存実装は稼働を開始している。全面的な作り直しではなく、責務・データ契約・UIの境界を確認し、必要な箇所を段階的に修正する

---

## 0. 結論・推奨方針

本基盤は、**作業単位（Work Unit）を中心に、定義・組み合わせ・実行・検証・引き継ぎを、人間が理解・調整しやすい形で管理する専用AI開発基盤**とする。

最適化の中心はAgentの数や並列性ではない。各作業に必要な入力・Knowledge・Tools・指示・制約を選び、作業専用の新しいAgent Sessionで実行し、検証済み成果物だけを次の作業へ渡すことにある。

この目的に対し、実装方針を次のように整理する。

1. **Work Unitを基盤の中心概念にする。** Work Unitは、目的・入力・Context・Tools・出力・検証条件を持つ再利用可能な作業定義とする。
2. **外部定義による追加・変更を最初から設計する。** Work UnitやWorkflowを、毎回Pythonコードの変更なしに追加・複製・編集できるようにする。ただし、未登録の新しい実行能力まで設定ファイルだけで生み出せるとはしない。
3. **Workflow/Graphは採用するが、GraphをUI・設計の主役にしない。** GraphはWork Unit同士の順序・条件分岐・差し戻しを表す実行構造であり、Work Unitの定義・Context・実行の価値を置き換えるものではない。
4. **通常操作はフォームとテンプレートを中心にする。** Graph Canvasは全体の流れを把握・編集する補助画面とし、全ての設定をノード上で直接編集させない。
5. **UI/UXを後付けにしない。** Work Unitの作成・複製・検証・公開、Workflowの構成、実行状況・成果物・承認の確認を、基盤の主要機能として扱う。
6. **AIによる定義作成・改善を支援する。** AIは定義案を作成・修正できるが、検証・人間の承認・公開を経ずに本番利用できないようにする。
7. **実行機構は既存ライブラリへ委譲する。** PydanticAIをAgent Runtime、DBOSを永続実行の基盤、pydantic-graphをWorkflow構造の実行表現として利用する。独自実装は定義管理・Context最適化・業務固有Tools/Knowledge・成果物・操作UIに集中する。
8. **柔軟性と安全性を両立する。** 外部定義から任意Pythonコードや任意Shellを実行させず、事前登録されたNode Type、Tool、Knowledge Adapter、Validatorの組み合わせに制限する。

本基盤の価値は、汎用AgentやWorkflow Engineを再実装することではない。**業務システム固有の開発作業を、使いやすいUIから構成・改善し、再現可能な形で実行できること**にある。

## 1. これまでの構想からの主な見直し

Ver.1.2では、Workflowとして管理する処理を規模にかかわらずGraphで表現する方針を強く置いていた。これを次のように修正する。

| 項目 | 旧整理 | 見直し後 |
|---|---|---|
| 中心概念 | Workflow / GraphとWork Unitを同格に扱う | Work Unitを中心に置き、Workflowは作業を組み合わせる定義とする |
| Graphの役割 | Workflowは原則すべてGraphで表現 | Graphは工程間の制御構造を表現する。単純な処理の細分化や過剰なGraph化はしない |
| 外部追加 | Work Definitionを定義できるが、Graph構造との接続を主に想定 | UI/APIからWork UnitとWorkflowを追加・複製・編集できることを主要要件にする |
| UI/UX | 最小操作UIを後段で整備 | Work Unit Editor、Workflow Designer、Run Consoleを中核機能として設計 |
| Graph編集 | Graphの構造・実行管理を重視 | 通常操作はフォーム・テンプレート。Canvasは可視化と必要な構造編集に使用 |
| 拡張方式 | Tool/Knowledge Adapterを用意 | 定義だけで可能な変更と、新しいコード実装が必要な拡張を明確に分離 |
| AIによる構成支援 | Agent実行を中心に検討 | AIによる定義案生成・差分提案・テスト補助を追加。ただし承認前はDraft扱い |
| 既存実装の見直し | 全体構造の初期実装 | 現行稼働を維持しながら、定義・実行・UIの境界を段階的に分離 |

### 変更しない基本方針

- 作業ごとに新しいAgent Sessionを開始する。
- 前工程の会話履歴ではなく、検証済みArtifactと明示的なInput/Handoffを後続作業へ渡す。
- 作業ごとに必要なKnowledge・Tools・指示・制約を変える。
- Agentの自己申告だけで作業完了にせず、Validatorと基盤側の状態確定を通す。
- 並列性よりも、作業分離・Context最適化・成果物品質・引き継ぎの確実性を優先する。
- 基盤の責務・差し替え境界を先に整理し、初期実装の機能範囲は必要最小限にする。

## 2. 目指す利用体験

利用者がPythonコードやGraphの内部構造を理解しなくても、次の作業ができることを目標とする。

1. 既存Work Unitを検索し、複製して新しい作業を作る。
2. 画面上で目的・指示・入力・Knowledge・Tools・出力・検証条件を設定する。
3. 作業単体をサンプル入力で試し、LLM応答・Tool利用・成果物・検証結果を確認する。
4. 作業をWorkflowに配置し、順序・分岐・承認・差し戻し先を設定する。
5. Workflow全体を事前検証し、公開する。
6. 実行中の各Work Unit、Agent Session、Tool実行、成果物、承認待ちを一画面で把握する。
7. 失敗した作業だけを適切な意味で再試行・修正・差し戻しできる。
8. 過去の定義と新しい定義を比較し、必要なら以前の版へ戻す。

UIは「Graphを作るための画面」ではなく、**Work Unitを管理し、Workflowとして組み合わせ、実行結果を運用する画面**とする。

## 3. 中心となる概念モデル

以下の概念を分けて管理する。

| 概念 | 意味 | 主な管理内容 |
|---|---|---|
| **Work Unit Definition** | 再利用可能な作業定義 | 目的、Instructions、Input/Output Contract、Knowledge、Tools、Validator、実行制約 |
| **Workflow Definition** | Work Unit等を組み合わせる工程定義 | ノード、順序、条件、承認、差し戻し、完了条件 |
| **Workflow Version** | 公開済みWorkflowの不変な版 | 参照するWork Unit Version、接続、条件、設定 |
| **Workflow Instance** | 具体的な開発タスクに対するWorkflow実行 | 実行対象、入力、採用したWorkflow Version、全体状態 |
| **Work Unit Instance** | Workflow上の個別作業実体 | 対象、入力、依存関係、状態、成果物 |
| **Execution Attempt** | Work Unitの1回の実行試行 | Session、Context、実行記録、出力、失敗・再試行 |
| **Agent Session** | 1 Attemptに対応するAgent実行セッション | LLMメッセージ、Tool実行、最終出力 |
| **Context Manifest** | そのAttemptに投入・参照した情報の記録 | 入力、Knowledge、Tools、Prompt/Definition Version、モデル、出典 |
| **Artifact** | 作業で生成した成果物 | ファイル・構造化データ・検証結果・版・由来 |
| **Handoff** | 前工程のArtifactを後続Inputへ対応付ける処理 | 入力項目のマッピング、参照、必要な変換 |

### 境界の原則

- Work Unit Definitionは「どのような作業か」を定義する。
- Workflow Definitionは「どのWork Unitを、どの順番・条件で実行するか」を定義する。
- Workflow Instance / Work Unit Instanceは「今回、何を対象として実行しているか」を保持する。
- Execution Attemptは「その作業を何回、どの条件で実行したか」を記録する。
- Context Manifestは「その実行に実際に何が投入・参照されたか」を追跡する。
- Artifact/Handoffは「何が成果として確定し、次の作業に何が渡ったか」を保証する。

**会話履歴は工程間の正式なインターフェースにしない。** 同じAttemptの調査・復旧に必要な履歴は保存してよいが、次のWork Unitには、整理・検証されたArtifactと必要な参照情報を渡す。

## 4. 推奨アーキテクチャ

```mermaid
flowchart TB
    UI[管理UI / 操作UI] --> API[基盤API / Controller]
    API --> DEF[Definition Registry]
    DEF --> WV[Workflow Definition Version]
    DEF --> WUV[Work Unit Definition Version]
    API --> RUN[Workflow Runtime]
    RUN --> DBOS[DBOS Durable Workflow]
    DBOS --> GRAPH[pydantic-graph 実行表現]
    GRAPH --> EXEC[Work Unit Executor]
    WUV --> EXEC
    EXEC --> CB[Context Builder]
    KB[Knowledge Catalog / Adapters] --> CB
    TR[Tool Catalog / Policy] --> EXEC
    CB --> CM[Context Package / Manifest]
    CM --> PAI[PydanticAI Agent Session]
    PAI --> LLM[LLM Provider]
    PAI --> TOOLS[許可されたTools]
    EXEC --> VAL[Validator / Quality Gate]
    VAL --> ART[Artifact Store]
    ART --> HO[Handoff Resolver]
    HO --> EXEC
    DBOS --> SYS[(DBOS System DB)]
    API --> APP[(基盤管理DB)]
    ART --> META[(Artifact Metadata)]
```

### コンポーネント責務

| コンポーネント | 責務 | 方針 |
|---|---|---|
| **管理UI** | Definitionの作成・編集、Workflow構成、実行確認、承認、成果物閲覧 | 人間の操作性を重視して独自最適化 |
| **基盤API / Controller** | 認証・認可、定義の検証・公開、実行要求、状態遷移・結果確定 | 薄いアプリケーション層。独自Workflow Engineにはしない |
| **Definition Registry** | Work Unit / Workflowの定義、Version、Draft/Published状態管理 | 不変Versionと履歴を保持 |
| **DBOS** | 永続実行、Stepジャーナル、障害復旧、バックグラウンド実行 | 実行耐障害性の主軸 |
| **pydantic-graph** | Workflowの順序・分岐・遷移の実行表現 | 事前定義されたNode Handlerから構築 |
| **Work Unit Executor** | Definition解決、Context構築、Agent/処理起動、結果連携 | 共通実行方式 |
| **PydanticAI** | Agent Loop、LLM呼び出し、Tool Calling、構造化出力 | 個別作業のAgent Runtime |
| **Context Builder** | 入力・Knowledge・Tool仕様・制約の選択と構成 | 最適化の中心。選択根拠を記録 |
| **Tool Catalog / Adapter** | 利用可能な処理と権限の管理 | 登録済み機能だけを公開 |
| **Knowledge Catalog / Adapter** | 仕様書・ソース・DB情報等の検索・参照 | 出典・Versionを保持 |
| **Validator / Gate** | 出力形式・整合性・品質・承認条件の検査 | LLMの自己評価だけに依存しない |
| **Artifact / Handoff** | 成果物確定、版管理、後続入力のマッピング | 工程間の正式なデータ契約 |

### 状態の正本を分ける

| データ | 正本 | 用途 |
|---|---|---|
| Work Unit / Workflow Definition | Definition Registry | 設定の版管理・公開状態 |
| Workflow / Work Unit Instanceの業務状態 | 基盤管理DB | UI表示、承認、実行対象・Artifact参照 |
| DBOS Workflow / Step状態 | DBOS System DB | 再開・ジャーナル・実行耐障害性 |
| Artifact本体 | Artifact Store / Git等 | 成果物の内容 |
| Artifactの属性・系譜 | 基盤管理DB | Version、生成元、検証・承認、参照関係 |
| Agent実行記録 | 必要範囲で保存する実行記録 | 調査・監査・復旧。会話履歴を次工程へ自動継承しない |

同じ状態を複数のDBに正本として持たない。DBOSは実行ジャーナル、基盤管理DBは業務上の状態・定義・参照、Artifact Storeは成果物本体を担当する。

## 5. Work Unit Definition：外部追加・編集の中核

### 5.1 定義の構成

Work Unit Definitionは、UI/APIから扱える構造化データとして保持する。初期段階ではJSON Schema/Pydantic Model等で厳格に型を定義し、画面側はその型に沿った専用フォームを提供する。

最低限のフィールド候補：

| 項目 | 目的 | UI上の扱い |
|---|---|---|
| `id`, `version`, `name`, `description` | 識別・版管理・表示 | 基本情報 |
| `execution_kind` | Agent処理、登録済み決定的処理、人間判断等の種類 | 登録済み種類から選択 |
| `goal`, `instructions` | 作業目的・Agentへの指示 | 指示エディタ、テンプレート、AI作成支援 |
| `input_contract` | 必須入力、任意入力、型、参照形式 | 入力項目エディタ |
| `context_profile` | 共通指示、作業固有Context、情報量上限等 | Context設定 |
| `knowledge_refs` | 利用するKnowledge Packや取得範囲 | Knowledge選択 |
| `tool_refs` | 利用可能なTool | Tool選択と権限表示 |
| `model_profile` | Provider、モデル、パラメータ、予算 | 承認済みProfileから選択 |
| `output_contract` | 出力形式・Schema・Artifact種類 | 出力項目エディタ |
| `validator_refs` | 適用する検証器・品質ゲート | 検証項目選択 |
| `retry_policy` | 再試行上限・条件 | 基盤の上限内で選択 |
| `approval_policy` | 人間承認の要否・条件 | 承認ルール選択 |
| `resource_limits` | Token、時間、Tool実行数等 | 制限値を設定 |
| `tags`, `category`, `owner` | 検索・分類・責任者 | 管理情報 |

全項目を一画面に並べるのではなく、「基本」「入力/出力」「Context」「Tools」「品質・実行」「詳細」のように区分する。

### 5.2 定義だけで追加できること／コードが必要なこと

| 追加・変更内容 | UI/定義だけで可能か | 条件 |
|---|---|---|
| 既存Work Unitの複製・指示変更 | 可能 | 登録済み実行機能の範囲 |
| Knowledgeの差し替え・追加 | 可能 | Knowledge Adapterが登録済み |
| 利用Toolの変更 | 可能 | Tool Catalogに登録済み、権限承認済み |
| Input/OutputのSchema変更 | 原則可能 | 対応する型・Artifact Handlerがある |
| Validatorの組み合わせ変更 | 可能 | Validator Catalogに登録済み |
| Workflowへの作業追加・順序変更 | 可能 | 許可されたNode Typeの範囲 |
| 新しい独自解析機能の追加 | 不可 | Python等でTool/Adapter実装が必要 |
| 新しい実行方式・特殊Nodeの追加 | 不可 | 登録済みHandlerの実装・テスト・デプロイが必要 |
| 任意コードの実行 | UI定義からは許可しない | 開発・レビュー・デプロイされた拡張としてのみ導入 |

**外部定義による柔軟性は「既存能力の構成変更」を容易にするもの**であり、設定ファイルだけで未実装の能力を生成する仕組みではない。この境界をUIにも明示する。

### 5.3 Work Unitの再利用と個別設定

- Work Unit Definitionは再利用可能なテンプレートとして管理する。
- Workflow NodeはWork Unit Definitionの特定Versionを参照する。
- Workflow Node側で上書きできる値は、入力参照・対象・許可された実行Profile等に限定する。
- Instructions、Tool権限、Validatorなど重要な定義をNodeごとに無制限に上書きできないようにする。
- 共通Work Unitを変更した場合、利用中のWorkflowに影響する範囲を一覧表示する。

## 6. Workflow DefinitionとGraphの位置付け

### 6.1 Graphは導入するが、主役ではない

pydantic-graphはWorkflowの制御フローを表現する実行部品として採用候補を維持する。ただし、利用者が直接扱う中心データはWorkflow Definitionであり、Graphライブラリの内部オブジェクトではない。

- UI/APIのWorkflow Definitionを正本とする。
- Definitionを検証し、登録済みNode Handlerと条件式からpydantic-graphのGraphを構築する。
- Graphオブジェクトは実行時に生成する。DBにPythonオブジェクトを保存しない。
- 同じDefinition Versionと同じ実装Versionから、再現可能なGraphを構築する。
- Agent内部のTool Calling LoopをGraphで再実装しない。
- 文字列処理や軽微な変換をGraph Nodeへ細分化しない。

Pydantic公式も、制御フローが複雑な場合にはGraphを使い、一般的なAgentでは通常のPythonの方が短くなる場合が多いと説明している。今回Graphを採用する理由は全処理をGraph化することではなく、外部定義で管理するWorkflowの実行構造を一貫して扱うためである。

### 6.2 最小Node Type

最初のUI/DSLは、必要最小限のNode Typeに限定する。

| Node Type | 役割 |
|---|---|
| `work_unit` | Work Unit Definitionを呼び出す |
| `condition` | 検証済みの結果・明示状態に基づいて分岐する |
| `approval` | 人間の承認・差し戻しを待つ |
| `subworkflow` | 登録済みWorkflowを呼び出す。初期は必要性があれば |
| `start` / `end` | Workflowの開始・終了 |

Tool呼び出し、LLM呼び出し、Validatorを全て独立Graph Nodeにする必要はない。原則としてWork Unit Executor内部の処理として扱う。

### 6.3 Workflow Definitionの考え方

```yaml
workflow_id: screen_change
version: 3
name: 画面変更

nodes:
  - id: analyze
    type: work_unit
    work_unit_ref: analyze_screen_spec@2

  - id: design
    type: work_unit
    work_unit_ref: design_screen@4

  - id: implement
    type: work_unit
    work_unit_ref: implement_screen@3

  - id: review
    type: work_unit
    work_unit_ref: review_changes@2

  - id: approval
    type: approval
    approval_policy: implementation_review

  - id: test
    type: work_unit
    work_unit_ref: test_screen@2

edges:
  - from: analyze
    to: design
  - from: design
    to: implement
  - from: implement
    to: review
  - from: review
    to: approval
  - from: approval
    to: test
    when: approved
  - from: approval
    to: implement
    when: changes_requested
```

これは概念例であり、採用する実スキーマはPydantic Model/JSON Schemaで厳密に定義する。任意Python式、任意コード、自由形式の式評価は埋め込まない。条件は許可された状態値・比較・登録済みCondition Handlerに限定する。

### 6.4 外部定義をGraphへ変換する方式

- 定義に含まれるNode Typeを許可リストと照合する。
- Work Unit参照とVersionの存在を検証する。
- Input/Output ContractとEdgeのデータ引き継ぎを検証する。
- 到達不能Node、循環、終端のない経路、未定義分岐、矛盾する条件を検出する。
- GraphBuilderへNode HandlerとEdgeを組み立て、Graph構造検証後に実行可能とする。
- Graphの構築結果・定義Version・実装VersionをRunに紐付ける。

外部定義から任意のPython関数を生成・実行する汎用Graph DSLは作らない。UIで選択できるのは、コード側で登録・テストされた能力だけにする。

### 6.5 DBOSとpydantic-graphの接続で守ること

Graphの採用と永続実行を混同しない。pydantic-graphは実行経路を表し、DBOSはWorkflow/Stepの実行ジャーナルと復旧を担当する。両方の状態を同じ正本として持たない。

- DBOS Workflowの開始時に、Workflow Instanceが参照するWorkflow Definition VersionとWork Unit Definition Versionを固定する。
- Graphは固定済みDefinition Snapshotと登録済みHandler群から決定的に構築する。復旧時に`latest`定義を再取得して経路が変わる設計にしない。
- GraphのNode実行中に外部I/O、LLM呼び出し、非決定的な検索、副作用を実施する場合は、DBOS StepまたはPydanticAIのDBOS Durable Execution連携など、採用する永続化方式でジャーナル対象にする。
- PydanticAI側のDBOSDurabilityと、Agent全体を包むDBOS Stepを無計画に二重適用しない。どのLLM要求・Tool呼び出しがどこで記録され、どの単位で再実行されるかをPoCで確認する。
- Graphの分岐条件は、DBOSで記録・再利用できる結果、または固定済みのWorkflow Instance Stateに基づかせる。復旧時に外部状態を読み直して別経路へ分岐しないようにする。
- DBOS Stepの戻り値はシリアライズ可能にし、巨大な画像・文書・コード一式はArtifact Storeへの参照を返す方式を優先する。
- Graphの再構築、Node実行、失敗・再開、分岐後の復旧を含むクラッシュテストを行う。

pydantic-graphのGraphをDBOSの単一Step内で丸ごと実行すれば常に適切な復旧になる、と仮定しない。Graphのどの粒度でDBOS Workflow/Stepを置くかは、復旧要件と副作用境界を基に決める。特に「Graphの途中で停止した場合、どのNodeから再開し、LLM/Toolを二重実行しないか」を実証することを採用条件に含める。

## 7. UI/UX：人間が使いやすい管理・運用環境

UI/UXは実装の付属物ではなく、基盤の主要機能として扱う。機能を増やす前に、利用者が日常的に行う操作を整理し、設定と実行の導線を短くする。

### 7.1 画面構成

| 画面・領域 | 主な用途 | 優先度 |
|---|---|---|
| **Work Unit Catalog** | 一覧、検索、分類、複製、新規作成、Version・公開状態の確認 | 最優先 |
| **Work Unit Editor** | 目的、入力/出力、Instructions、Knowledge、Tools、検証条件の編集 | 最優先 |
| **Workflow Catalog / Designer** | Workflowの一覧、複製、作業配置、順序・分岐・承認の編集 | 最優先 |
| **Run Console** | 実行一覧、進捗、Node状態、Session、Tool実行、エラー、再試行 | 最優先 |
| **Artifact Viewer** | 成果物のプレビュー、差分、Version、生成元、検証結果 | 最優先 |
| **Approval Inbox** | 承認待ち、判断根拠、承認・差し戻し | 最優先 |
| **Knowledge Catalog** | 情報源、Knowledge Pack、更新・Version、参照範囲の管理 | 次段階 |
| **Tool Catalog / Permission** | Toolの説明、Schema、副作用、権限、利用可能Work Unit | 次段階 |
| **Model Profile** | Provider、モデル、パラメータ、予算、利用制約 | 次段階 |
| **Evaluation / Improvement** | Work Unitの品質評価、実行比較、改善履歴 | 後続 |

### 7.2 Work Unit Editor：フォーム中心

Work Unitを作成・変更する際は、Graphノードを直接いじるのではなく、専用フォームで設定する。

推奨タブ構成：

1. **基本情報**：名前、目的、カテゴリ、対象工程、Owner、Tags。
2. **入力**：必須/任意入力、型、参照Artifact、対象ソース、サンプル。
3. **Agent指示**：Role、Instructions、共通ルールからの継承、AIによる下書き生成。
4. **Context / Knowledge**：使用するKnowledge Pack、検索範囲、情報量上限、出典ポリシー。
5. **Tools**：利用可能Tool、必要権限、副作用、実行制限。
6. **出力**：Output Contract、Artifact形式、必須項目、サンプル。
7. **品質・実行**：Validator、承認条件、リトライ条件、時間/Token上限。
8. **テスト・公開**：サンプル実行、検証結果、Version差分、公開操作。

常用項目を既定表示し、細かなモデル設定・制約値などは詳細領域へ格納する。必須設定が欠けた場合は、保存・公開前に具体的な不足と修正箇所を表示する。

### 7.3 Workflow Designer：線形編集を簡単にし、Graphは必要時に使う

Workflow DesignerはCanvasだけにしない。少なくとも次の2つの編集方法を持たせる。

- **Sequence View**：Work Unitを上から順番に並べ替える。通常の逐次工程ではこちらを既定にする。
- **Graph View**：条件分岐、承認、差し戻し、Subworkflow等が必要な場合に視覚的に編集する。

両者は同じWorkflow Definitionを編集するビューとし、別の定義形式を持たせない。

Graph ViewのNodeには作業名・概要・状態程度を表示する。詳細なInstructionsやTool設定はNodeクリックでWork Unit Editorを開いて編集する。大きなフォームをNode内へ詰め込まない。

UIが防ぐべきこと：

- 存在しないWork Unit/Versionへの参照
- 未接続・到達不能のNode
- 成果物が後続Input Contractに渡らない接続
- 条件の網羅漏れ
- 不適切な循環・無限再試行
- 承認を経ずに高リスク操作へ進む経路

### 7.4 Run Console：実行状況を人間が理解できること

実行画面では、次の情報を同じRunに関連付けて表示する。

- Workflow全体の状態と現在位置
- Work Unitごとの状態、開始・終了・経過時間
- Execution AttemptとAgent Sessionの識別子
- 利用したWork Unit / Workflow / Tool / KnowledgeのVersion
- Model Provider、モデル名、Token・コスト等の利用情報
- Toolの呼び出し履歴、結果、エラー
- Validatorの合否と不合格理由
- Artifactの一覧・プレビュー・差分
- 承認待ち・人間判断の内容

LLMの非公開な内部推論をそのまま可視化する設計にはしない。人間が必要とするのは、指示・入力の要約、Tool実行、検証結果、成果物、判断理由として明示的に出力されたDecision Recordである。

### 7.5 エラー・再実行UX

「再実行」を一つのボタンにまとめず、操作の意味を明示する。

| 操作 | 意味 | Sessionの扱い |
|---|---|---|
| 同一Attemptの復旧 | プロセス停止等から同じ実行を継続 | DBOSジャーナルに従って再開。完了済みStepを不必要に再実行しない |
| 新しいAttemptで再試行 | 同じWork Instanceを新しい試行として実行 | 新しいAgent Sessionを作る |
| 修正して再実行 | 指摘・修正条件を追加して作業をやり直す | 新しいAttempt/Session。修正指示を明示入力にする |
| 上流へ差し戻し | 前工程のArtifact自体を作り直す | 対象の上流Work Unitから新しい実行を作る |
| Nodeから再開 | そのNode以降を再実行 | 下流Artifactの有効性を再評価し、必要なものをStale扱いにする |
| Cancel | Workflow/Work Unitを停止する | キャンセル状態・中断位置を記録 |

下流成果物が古い入力に基づく場合、無条件にそのまま有効としない。再実行時は影響範囲を表示し、下流Artifactの再検証・再生成要否を判定する。

### 7.6 操作性の基本原則

- よく使う操作は画面上の主要導線へ配置し、専門用語だけに依存しない。
- 新規作成は空白から始めず、テンプレート・複製・既存定義から開始できる。
- 変更前後の差分を表示する。
- Draft、Validation Failed、Published、Deprecated等の状態を明確にする。
- 編集中の定義と実行中の定義を混同させない。
- UI操作とDefinition Versionを監査可能にする。
- 誤操作による公開・権限拡大を防ぐ確認を設ける。
- YAML/JSONの直接編集は高度な利用者向けの任意機能にとどめ、通常操作の必須条件にしない。

## 8. Graph Editorの実装候補と使い方

### 8.1 Graph EditorライブラリはUI部品として評価する

Graph編集UIとWorkflow実行Engineを同一視しない。Canvasライブラリはノードの表示・接続・選択・移動・編集イベントを担当し、実行はBackendのDefinition ValidatorとWorkflow Runtimeが担当する。

候補：

| 候補 | 特徴 | 評価 |
|---|---|---|
| **Rete.js v2** | TypeScript中心。Angular/React/Vue等のRenderer、Node/Connectionカスタマイズ、Dataflow/Control Flow関連機能 | Angularを採用する場合の有力候補。MIT。Editor機能だけ利用し、Engineは必要性を分けて評価 |
| **React Flow / XYFlow** | React向けのカスタマイズ可能なNode Editor。選択、接続、Zoom、MiniMap等 | Reactを採用する場合の有力候補。Angular主体なら適合性が低い |
| **LangSmith Studio** | LangGraphのGraph可視化、Run/Thread管理、Debug、Trace、Prompt実験等 | LangGraphを採用した場合の開発・Debug参考。専用基盤のWork Unit管理UIそのものではない |

Rete.js v2は公式にAngular Rendererを提供し、Angular 20/21/22を含む対応を案内している。また、Control Flow EngineとDataflow EngineはEditorから独立した処理機構として説明されている。今回利用するなら、Canvas/Node UIの部品として採用し、ProductionのWorkflow実行・永続化はBackendに任せる。

一方、Angular Rendererは`@angular/elements`を利用する。公式ドキュメントは、Web Componentsを登録解除できない制約により、同一IDのNodeを再作成した際に古いComponent/DIデータが残る可能性を注意事項として挙げている。採用PoCでは、Nodeの追加・削除・再追加、同一ID再利用、DI Serviceの更新、画面遷移後の破棄・再生成を確認する。Angularとの統合互換性だけで本番採用を決めない。

### 8.2 Graph Editorを採用しても、独自エンジンを作らない

- Rete.jsは視覚編集UIに使用する。
- UI上のNode/EdgeはWorkflow Definitionへ変換してAPIに保存する。
- Workflow Definitionの正本はBackendのDefinition Registryとし、Canvas内部の状態やRete独自JSONを正本にしない。
- BackendはDefinitionを検証し、pydantic-graphへ構築する。
- Rete.jsの実行EngineをProductionの業務Workflowとして使用しない。
- Canvasで扱うNode TypeはBackendの許可リストと一致させる。
- Editor側にしか存在しないNodeや属性を保存できないようにする。

## 9. Definitionのライフサイクルとバージョン管理

外部定義を自由に変更できることと、実行中のWorkflowが変更で壊れないことを両立する。

推奨ライフサイクル：

```text
Draft
  ↓
Validate
  ↓
Dry Run / Sample Run
  ↓
Review / Approval
  ↓
Published (immutable version)
  ↓
Deprecated (new executions blocked, existing runs retained)
```

### 必須ルール

- 公開済みDefinition Versionは原則変更不可。編集時は新Versionを作る。
- Workflow公開時に、参照する全Work UnitのVersionを固定する。
- Workflow Instance開始時にWorkflow Version、Work Unit Version、Tool/Knowledge Version、Model Profile、Executor releaseをスナップショット参照する。
- 実行途中で`latest`や可変Aliasを再解決しない。
- Definition変更は新規実行から有効にし、既存Instanceは開始時の参照を維持する。
- Deprecatedは既存実行を無効化する意味ではない。新規実行の抑止と既存Runの保持を分ける。
- Version差分と利用中Workflowを表示する。
- Rollbackは旧Versionを再公開・再指定する方式とし、履歴を消さない。

### DBOSのWorkflowコードVersionとの区別

Work Unit/Workflow DefinitionのVersionと、DBOSの`application_version`は別物である。

- Definition Version：ユーザーが編集する作業・工程の設定版。
- Executor/Application Version：Python実装、Node Handler、DBOS Workflow/Stepコードの版。

設定だけの変更でPythonアプリケーションVersionを毎回変える必要はない。一方、実行中Workflowの復旧に関わるコード・Step順序を変更する場合は、DBOSのWorkflow Code Versioning/Patching等の方針が必要になる。Definition Snapshotだけで、旧実装コードとの互換性まで保証されるわけではない。

## 10. Context / Knowledge / Toolの構成

### 10.1 Context Builder

Context BuilderはWork Unit DefinitionとWork Unit Instanceから、Attempt専用Contextを構築する。

Context Packageに含む候補：

- Agent共通ルール（最小限）
- Work UnitのInstructions / Role
- 今回の作業目的・完了条件
- Input Contractに対応する実入力
- Handoffされた上流Artifact・Decision Record
- Knowledge検索結果・参照文書
- 対象ソース・DBメタデータ等の参照情報
- 許可されたToolsとその説明
- 制約・権限・実行上限
- Output Contract

情報を少なくすること自体を目的にしない。必要な情報を欠落させず、不要な情報を抑える。大きな資料は検索・参照Toolでオンデマンド取得し、全情報を毎回プロンプトへ投入しない。

### 10.2 Knowledge Catalog

Knowledgeは情報源と用途を明確にして、Work Unitから選択可能にする。

例：

- 業務用語・業務ルール
- Excel仕様書・画面仕様・機能ID
- アーキテクチャ・コーディング規約
- Java/RESTEasy/Guiceの実装規約
- Angular共通部品・画面パターン
- DBメタデータ・DBFlute生成クラス・メソッド情報
- API仕様・外部連携仕様
- テスト標準・品質基準

Knowledge Packは検索対象・取得方法・更新方式・出典・Versionを持つ。単なるMarkdownファイル群と、検索可能なKnowledge Sourceを区別する。

### 10.3 Tool Catalog

Toolは実行可能な能力であり、Knowledgeとは別に管理する。

最低限、次のメタデータを持つ。

- `tool_id` / `version` / name / description
- Input/Output Schema
- 副作用分類（read-only、workspace write、external write等）
- 必要権限・実行範囲
- timeout / retry / idempotencyの条件
- 実行環境（プロセス内、別プロセス、MCP、sandbox等）
- 使用ログ・エラー形式

Work Unit側でTool利用を選択できても、実行時の認可はホスト側で再確認する。設定ファイル上のTool IDだけで権限を与えない。

### 10.4 Context Manifest

Attemptごとに以下を記録する。

- Work Unit / Workflow Definition Version
- 実際に投入したInput ArtifactとVersion
- Knowledge参照元・Version・検索クエリ・取得範囲
- Tool ID/Versionと利用可能だった権限
- Instructions / 共通ルールのVersion
- Provider / Model / 設定値
- Contextのサイズ・Token見積り等のメトリクス
- 実行時刻とContext組立て結果の識別子

機密データや巨大な文書をManifestへ重複保存しない。本文は保管ポリシーに従って参照・ハッシュ・限定スナップショットで追跡する。

## 11. Agent Session、復旧、再試行

- Work UnitのExecution Attemptごとに原則新規Agent Sessionを作成する。
- Attempt内の一時的なAPI失敗・プロセス再起動ではDBOSのDurable Executionを利用して同一Attemptを復旧する。
- 利用者が明示的に再試行・修正を指示した場合は、新しいAttemptと新しいAgent Sessionを作成する。
- 後続Work Unitは新規Sessionとし、前工程の会話履歴を自動継承しない。
- DBOSのWorkflow内では決定的な制御を維持し、外部API・LLM・I/O・非決定的処理は適切なStepとして記録する。
- Stepの完了結果はシリアライズ可能でなければならない。外部副作用は冪等化、idempotency key、結果照合を考慮する。
- PydanticAIのDBOS Durable Execution連携を使う場合は、採用バージョンの対応範囲・Tool/MCPのジャーナル対象・並列実行制約を確認する。

### 状態例

`pending` → `preparing` → `running` → `validating` → `waiting_approval`（必要時）→ `completed`

例外状態：`blocked`、`failed`、`cancelled`、`rework_requested`、`stale`。

Agent Sessionが終了した時点でWork Unitを完了にしない。Output Validator、必要な承認、Artifact確定、Handoff準備が終わって初めてWork Unitを完了とする。

## 12. Artifact / Handoff

### Artifact

Artifactは検証前の一時出力と、後続工程で利用できる確定成果物を区別する。

- Candidate：Agentが出力した直後
- Validated：機械検証に合格
- Approved：人間承認が必要な場合に承認済み
- Published/Committed：後続工程から正式参照可能
- Superseded/Stale：新しいVersionや上流変更により旧版になった

Artifact Metadataには、生成元Work Unit/Attempt、入力参照、Context Manifest、Validator結果、承認情報、Version、Content Hashを関連付ける。

### Handoff

Handoffは、前工程の出力を次工程Input Contractへ割り当てる処理とする。

- 出力Artifactの種類とVersionを特定する。
- 後続Input項目とのMappingを検証する。
- 必要な場合のみ登録済みの決定的Transformを実行する。
- 必須項目不足、型不整合、上流Versionの不一致があれば次工程へ進めない。
- 次工程のWork Instanceに入力参照を固定する。

自由形式の会話要約をHandoffの正本にしない。必要な要約・判断・未解決事項は構造化Artifactとして作業成果に含める。

## 13. 人間の承認と品質ゲート

人間の介入は例外的なUI操作ではなく、Workflowの通常の制御要素として定義する。

- 承認待ちはWorkflowを安全に停止し、承認・差し戻し後に再開できる。
- 承認対象はArtifact Versionと結び付ける。
- 承認後にArtifact・入力が変われば承認の有効性を再評価する。
- LLM自己評価は参考情報とする。
- Schema、必須項目、参照整合性、コンパイル、テスト、静的解析など機械判定できる項目はValidatorへ出す。
- 重大な仕様判断、権限拡大、外部副作用、品質不合格などは人間判断へ回す。
- Approval Inboxには、対象・変更内容・判断が必要な理由・推奨案・選択肢・関連Artifactを表示する。

## 14. セキュリティ・安全な拡張

Work Unit/Workflowの外部定義は、LLMへの指示だけでなく実行可能なToolや権限を構成するため、重要な制御設定として扱う。

- 外部定義から任意Pythonコード・任意Shell・任意Importを実行させない。
- Node Type、Tool、Knowledge Adapter、Validatorは登録済みIDから選択する。
- Tool権限はDefinitionの記述だけで決まらず、実行時の認可で再チェックする。
- 高リスクToolは明示承認、限定Workspace、sandbox、実行ログを要求する。
- AI生成DefinitionはDraftとして保存し、Schema検証・参照検証・Dry Run・人間承認後に公開する。
- Definition変更者、承認者、公開者、変更差分を監査記録する。
- Knowledgeに含まれるPrompt Injectionや不正な命令文は信頼された指示として扱わない。Knowledgeはデータとして処理し、Tool権限はホスト側で制限する。
- 秘密情報、API Key、認証情報はDefinitionやContext Manifestへ平文で保存しない。

## 15. 既存製品から参考にする点

既存製品はそのまま置き換え先とみなすのではなく、UI/UX・定義・実行管理の参考として評価する。

| 製品 | 参考にする点 | そのまま採用しにくい点 |
|---|---|---|
| **LoopForge** | 視覚的LOOP Designer、Agent/Script/Human Gate、Role再利用、Node単位の状態・ログ・Artifact、Pause/Retry/Rerun | Docker/Sandbox構成、汎用Coding CLI中心の実行モデル、業務固有Context/Contractは個別設計が必要 |
| **Archon** | YAML Workflow、Fresh Context、Agent/Command/Script/Pause/Loopの構成、QueueとHuman Decision | 公式ドキュメントはYAML Workflowを中心に説明。高機能なビジュアルDesignerが標準で揃うとは判断しない |
| **LangSmith Studio** | Graph可視化、Run/Thread、Trace、Prompt実験、Agent構成の試作 | LangGraph/Agent Server/LangSmithの前提があり、Work Unit Catalogや業務固有Definition UIをそのまま代替するものではない |
| **n8n** | Canvas編集、実行履歴、エラー表示、Node設定の操作性 | 業務開発のWork Unit、Agent Session、Artifact/Handoffに特化していない |

LoopForgeは現在、Agent・Script・Human Gate・Sub-LOOPを組み合わせる視覚的LOOP Designer、Roleの再利用、実行履歴、Tool Trace、Artifact、承認を公開しており、UI/UXの参考度が高い。一方、標準構成ではDocker Socketを利用するSandboxがあり、READMEは信頼されたチーム向けの境界として扱うよう注意している。

ArchonはWorkflowをYAMLで記述する方針を明示している。Work Unit/Workflowの概念は参考になるが、今回の「人がGUIで使いやすく設定・変更する」要件を満たすかは別評価とする。

### 参考にする設計パターン

- LoopForgeから：RoleとWorkflowの分離、Node単位のRun表示、ArtifactとHuman Gateの統合。
- Archonから：Workflow Definitionの所有・Version管理、Fresh Context、Agentと決定的Scriptの分離。
- LangSmith Studioから：実行Trace、Node状態、Prompt試験・評価の見せ方。
- n8nから：Canvas編集・Node設定・実行履歴の操作パターン。

## 16. 推奨する実装技術の役割

| 領域 | 推奨候補 | 方針 |
|---|---|---|
| Agent Runtime | PydanticAI | Agent Loop、モデル接続、Tool Calling、構造化出力 |
| Durable Execution | DBOS Transact | Workflow/Stepの永続実行、障害復旧 |
| Workflow Graph | pydantic-graph | Workflow Definitionを実行可能なGraphへ変換。複雑な分岐・状態遷移に使用 |
| Definition Model | Pydantic / JSON Schema | Definitionの型・検証・API契約 |
| Backend API | 現行Backend構成を優先 | 現在の実装資産を活用し、責務を明確化 |
| Definition Registry | 現行DB/Repositoryを基に選択 | 公開Versionの不変性と履歴を保証 |
| UI | 既存のフロントエンド基盤を優先 | Angular利用時はRete.js v2 Angular Rendererを候補にする |
| Graph UI | Rete.js v2等 | 表示・編集のみ。Backendの実行正本にはしない |
| Artifact Store | Git / File Store / DB Metadata等 | 内容とメタデータを分離し、Versionと系譜を保持 |

### Graphライブラリについて

- pydantic-graphはGraphBuilderでNode/Edgeを組み立て、検証・実行・Mermaid描画する機能を持つ。
- 公式ドキュメントは、複雑な制御フローを明示したい場合にGraphを使い、通常のAgent処理では通常Pythonが簡潔な場合もあるとしている。
- 今回の採用理由は、任意のGraph機能を全て使うためではなく、Workflow Definitionを構造化された実行経路として扱うため。
- LangGraphへ切り替える理由がUIだけなら、まずUI側のGraph Editorを分離する。UI EditorとRuntimeは同一ライブラリである必要がない。

### Angularを利用する場合のGraph UI候補

Rete.js v2は公式Angular Rendererを提供し、Angular 20/21/22への対応を案内している。Node、Connection、Socket、Input Controlを独自Componentに置き換えられ、Control Flow関連の仕組みも存在する。MIT Licenseである。

ただし、Rete.jsのEngineを本番Workflow Runtimeとして採用することは推奨しない。UIで編集したGraph DefinitionをBackendへ渡し、Backend側でpydantic-graphに変換する境界を保つ。

## 17. 実装の優先順位

既に稼働している実装を一度に作り直すのではなく、現状のコードを次の責務に分類し、差分の大きい部分から段階的に整理する。

### Phase 0：現状実装の棚卸しと境界確認

- Work Unit、Workflow、Agent Session、Context、Tool、Artifact、状態管理がどこに実装されているか一覧化する。
- 定義値とPythonコードが混在している箇所を抽出する。
- 画面・API・DBOS・Agent Runtimeが同じ状態を二重管理していないか確認する。
- 実行中Definitionが変更され得る箇所を確認する。
- 現行の動作を保持したまま移行できる境界を定める。

**成果物**：現行構成図、責務マッピング、変更影響一覧、移行優先度。

### Phase 1：Definition SchemaとVersioning

- Work Unit DefinitionとWorkflow DefinitionのPydantic Model/JSON Schemaを固定する。
- Draft/Published/DeprecatedとVersion管理を実装する。
- Workflowが参照するWork Unit Versionを固定する。
- Definition Validator（Schema、参照、Node Type、Tool/Knowledge、条件、接続）を実装する。
- 稼働中Runが開始時のDefinition Versionを保持する。

**この段階ではGraph UIを作り込まない。** 外部定義の保存・検証・読込が安定することを先に確認する。

### Phase 2：共通Work Unit Executor

- Work Unit Definitionを受け取り、Inputを解決する。
- Context BuilderでContext Package/Manifestを構築する。
- PydanticAIで新規Sessionを起動する。
- 許可ToolだけをAgentへ提供する。
- Output ContractとValidatorで出力を検証する。
- Artifactを確定し、Handoffを構成する。
- 同一Attemptの復旧と新規Attemptの再試行を区別する。

### Phase 3：Work Unit Catalog / Editor

- 一覧・検索・分類・複製・新規作成。
- 基本情報、Input/Output、Instructions、Knowledge、Tools、Validationのフォーム。
- 保存前のSchema検証・参照検証。
- サンプル入力による単体実行。
- Definition Version差分と公開操作。

### Phase 4：Workflow Designer

- Sequence Viewを先に実装する。
- Work Unitの追加、順序変更、接続、Input Mapping。
- Condition、Approval、差し戻しの最小Node Type。
- 必要な部分にGraph Viewを追加する。
- UI定義とBackend Definition Schemaの相互変換を検証する。
- Graph構造検証と実行前プレビューを提供する。

### Phase 5：Run Console / Artifact / Approval

- Workflow/Work Unitの状態一覧。
- Node Timeline、Tool Trace、エラー、コスト・時間。
- Artifactプレビュー、Version、差分、生成元。
- Approval Inbox。
- Retry / Rework / Resume / Cancelの操作意味を明示。
- 再実行後の下流ArtifactのStale判定。

### Phase 6：AIによる定義作成・改善支援

- 自然文からWork Unit DefinitionのDraftを作成。
- 既存Work Unitを基に指示・Knowledge・Toolの変更案を作成。
- Workflowの構成案を作成。
- Schema/Reference ValidationとサンプルRunを自動実行。
- 変更差分・影響Workflow・必要権限を人間へ提示。
- 承認後のみPublishedへ変更。

### Phase 7：最適化・高度化

- Work Unitごとの品質・成功率・再試行率・Token/Cost・実行時間を集計。
- Context選択の漏れ・過剰投入を評価。
- Work Unitのテンプレート・標準パターンを整備。
- 必要な作業に限定して並列実行・Subworkflowを追加。
- 高度なGraph可視化・評価Dataset・改善支援を追加。

## 18. 初期の受け入れ条件

次のシナリオを、UI操作を中心に一通り実行できることを最初の到達点とする。

1. UIから既存Work Unitを複製し、別名・別Versionで保存できる。
2. Instructions、Knowledge、Tools、Input/Output Contractを変更できる。
3. 未登録Toolや無効なSchema参照を保存・公開できない。
4. Work Unit単体をサンプルInputで実行し、Context Manifest、Tool Trace、出力、Validator結果を確認できる。
5. Workflow Designerで複数Work Unitを順番に並べ、接続できる。
6. 条件分岐とApprovalを設定し、Workflow全体の構造検証ができる。
7. Workflow公開時にWork Unit/Workflow Versionが固定される。
8. 実行中にDefinitionを編集しても、実行中Instanceの参照Versionが変化しない。
9. 作業ごとに新しいAgent Sessionが起動し、前工程の会話履歴を自動継承しない。
10. Output Validatorに合格した成果物だけが次工程へ渡る。
11. 失敗時に同一Attemptの復旧と、新しいAttemptでの再試行を選び分けられる。
12. Artifactを確認し、承認・差し戻しができる。
13. 上流成果物が更新されたとき、影響する下流成果物をStaleとして認識できる。
14. UI上で誰が何を変更・公開・承認したか追跡できる。
15. 新しいWork Unitを追加するために、既存RuntimeのPythonコード変更が不要なケースと、必要なケースを明確に判別できる。

## 19. 先行実装しないもの

- 任意Pythonコードや任意ShellをUIから登録・実行できる機能。
- LLMが自由にGraphコードを生成し、承認なしで即時実行する機能。
- 独自Workflow Engineや汎用DSL処理系の再実装。
- 全てのAgent Runtime・Workflow Engineへの完全な差し替え対応。
- Plugin Marketplaceや外部開発者向け拡張SDKの先行構築。
- 大規模なRAG基盤・Vector DBを必要性の検証前に導入すること。
- 並列Agent数の最大化、複雑な分散スケジューラ。
- Graph Canvasだけで全ての編集操作を行うUI。
- 全Work Unitの設定を巨大な一画面に表示するUI。
- LLMの内部推論を全て保存・表示する機能。
- Work Unitの実行ごとに異なるPythonコードを動的ロードする機構。

## 20. 既存実装を見直す際の判断基準

次の観点で現行実装を点検する。

| 点検項目 | 見直しが必要な状態 | 目指す状態 |
|---|---|---|
| Work Unitの追加 | Pythonコード内に作業定義が埋め込まれている | Definition Registry経由で追加・Version管理できる |
| Workflowの変更 | Graphコードを直接変更しないと工程変更できない | UI/APIのWorkflow Definitionから変更できる |
| Context構築 | すべてのAgentへ共通の大量指示・知識を投入 | Work Unitごとに選択・追跡できる |
| Session | 複数作業が同じ会話履歴を共有 | Attemptごとに独立Sessionを開始 |
| Tool権限 | Prompt上の指示だけで利用範囲を制御 | Host側で許可Tool・引数・権限を検証 |
| 出力確定 | Agentの完了応答で終了 | ValidatorとArtifact確定を経て終了 |
| Handoff | 会話や自由形式要約を次作業に渡す | Input Contractに合わせてArtifactを渡す |
| Version | 実行中に最新Definitionを参照し直す | Run開始時のVersion Snapshotを保持 |
| Graph UI | Node内部にすべての設定を詰め込む | Canvasは構造、詳細は専用フォーム |
| Run管理 | ログが分散し作業状態が分からない | Workflow/Work Unit/Attempt/Artifactを関連表示 |
| 再実行 | 常に最初から実行、または同じ会話を再利用 | 復旧・新Attempt・修正・差し戻しを区別 |

## 21. 最終的な推奨構成

**基本構成**

- PydanticAI：各Work UnitのAgent Runtime。
- DBOS Transact：永続実行・中断/再開・Stepジャーナル。
- pydantic-graph：Workflow Definitionを実行するGraph表現。
- Definition Registry：Work Unit/Workflowの外部定義・Version・公開管理。
- Work Unit Executor：定義を共通実行する。
- Context Builder：作業専用のContextを構築する。
- Tool/Knowledge Catalog：既存能力を登録し、Work Unitから選択する。
- Validator / Artifact / Handoff：成果物の品質・確定・引き継ぎを管理する。
- 管理UI：Work Unit Editor、Workflow Designer、Run Console、Artifact Viewer、Approval Inboxを提供する。

**重要な設計判断**

- Graphは導入するが、基盤の主役はWork UnitとDefinition Registryである。
- Workflowは外部定義可能とし、Backendで検証してpydantic-graphへ構築する。
- CanvasはGraphを操作する唯一の方法にせず、Sequence Viewとフォーム編集を標準にする。
- UI側のGraph EditorとBackendのWorkflow Runtimeを分離する。
- 既存Angular基盤を使う場合、Rete.js v2 Angular RendererをGraph Editor候補としてPoCする。
- Definitionの変更は新Versionとして公開し、実行中Runは開始時Snapshotを使う。
- AIがDefinitionを生成・修正できるが、検証・承認なしに公開しない。
- 定義だけで変更できる領域とコード実装が必要な領域を明確にする。
- UI/UXはWork Unitの作成・調整・実行結果の把握を優先し、Graph編集の高度さを目的化しない。

**本基盤は、作業単位の定義を人間が扱いやすくし、その定義をAIが作成・改善することも支援し、検証済みのWorkflowとして安全に実行できる開発基盤とする。**

---

## 参考資料

確認日：2026-12-22。実装時は採用するライブラリ・バージョンの最新ドキュメントでAPIと制約を再確認する。

### DBOS

1. [DBOS Python Workflows](https://docs.dbos.dev/python/tutorials/workflow-tutorial) — Python Workflow/Step、完了済みStepからの復旧、Workflowの基本構造。
2. [DBOS Python Steps](https://docs.dbos.dev/python/tutorials/step-tutorial) — 外部I/O・非決定的処理をStepにする考え方。
3. [DBOS Upgrading Workflow Code](https://docs.dbos.dev/python/tutorials/upgrading-workflows) — Workflowコード変更・Versioning・旧Runの復旧との関係。

### PydanticAI / pydantic-graph

4. [PydanticAI Durable Execution](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/) — DBOS等との連携、Durabilityと単なるStorageの違い。
5. [pydantic-graph Graphs](https://pydantic.dev/docs/ai/graph/graph/) — Graphの適用範囲、通常Pythonとの使い分け。
6. [pydantic-graph Graph Builder](https://pydantic.dev/docs/ai/graph/builder/) — GraphBuilder、Step、Decision、Spread、Join。
7. [pydantic-graph GraphBuilder API](https://pydantic.dev/docs/ai/api/pydantic_graph/graph_builder/) — Graph構築・検証・実行API。

### UI / Graph Editor

8. [Rete.js v2](https://retejs.org/docs/) — Node Editor、Plugin、Engine、Renderer等。
9. [Rete.js Angular Renderer](https://retejs.org/docs/guides/renderers/angular/) — Angular Renderer、Standalone対応、Angular 20/21/22の互換性説明、`@angular/elements`に関する注意。
10. [Rete.js Licensing](https://retejs.org/docs/licensing/) — Frameworkの大半はMIT。一部高度PluginにCC-BY-NC-SA-4.0の制約がある。
11. [Rete.js Engine](https://retejs.org/docs/concepts/engine/) — Dataflow/Control Flowの処理機構。
12. [Rete.js Control Flow Example](https://retejs.org/examples/processing/control-flow/) — Nodeが次のNodeを制御する例。
13. [React Flow / XYFlow](https://github.com/xyflow/xyflow) — React向けNode Editorの機能・ライセンス情報。
14. [LangSmith Studio](https://langchain-ai.github.io/langgraph/concepts/langgraph_studio/) — Graph表示、Run/Thread、Trace、Debug、Agent構築支援。

### 既存製品の参考

15. [Tencent LoopForge](https://github.com/Tencent/LoopForge) — 視覚的LOOP Designer、Role、Agent/Script/Human Gate、Run/Artifact/Approval、Sandbox構成。
16. [Archon Documentation](https://archon.diy/docs/) — YAML Workflow、Agent・Script・Human Decision、Self-hosted運用。
17. [Archon Workflow Language](https://archon.diy/reference/workflow-language/) — Workflow YAMLとNode/依存関係の定義。
18. [n8n](https://github.com/n8n-io/n8n) — Node-based Workflow UIと実行履歴の参考。

---

## 付記：この文書の扱い

本書は、実装をすべて停止して全面刷新する指示ではない。まず現行実装を本書の責務・契約・UI要件に照らして確認し、以下の順に差分を整理する。

1. **そのまま残す**：既に境界が明確で、Work Unit中心の構造と矛盾しない部分。
2. **設定化する**：コード内に埋め込まれたWork Unit/Workflowの値で、外部定義にできる部分。
3. **分離する**：UI、Definition Registry、Executor、Context Builder、Artifact/Handoffの責務が混在している部分。
4. **追加する**：Definition Versioning、UI上の編集・検証・公開、Run Console等の不足機能。
5. **後回しにする**：高度なGraph編集、並列実行、Plugin Marketplace、複数Runtime対応など。

最初に実装全体を作り直すのではなく、**Work Unit Definitionを正本として扱い、外部定義から実行できる境界を確立すること**を、見直しの最優先事項とする。
