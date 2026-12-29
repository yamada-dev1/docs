# データ連携・AI活用基盤 最終設計案

- **版**：1.0（最終整理案）
- **整理日**：2026-12-29
- **位置付け**：既存AI実行基盤を前提とした、データ連携・保管・検索・活用機能の拡張方針
- **基本方針**：オンプレミスで成立するOSS構成を標準とし、必要に応じてAWS・Microsoft Azure・Google Cloudのマネージドサービスへ置き換える。

---

## 1. 目的と前提

本構想は、新しいBI基盤やデータ分析専用基盤を独立して構築することが目的ではない。既存のAI実行基盤にデータ連携・アクセス機能を追加し、LLMが利用者の要求に応じてデータを調査・加工・表示する機能を構築できるようにする。

最終的には、次の流れを実現する。

1. 利用者が自然言語で処理・調査・表示を依頼する。
2. LLMが利用可能なDataset、データの意味・構造・権限・鮮度を確認する。
3. LLMが許可された手段でデータ取得を依頼し、必要なPython処理や表示定義を構築する。
4. 本番環境内の試用実行で、結果・性能・妥当性を確認する。
5. 利用者が業務上の価値を判断し、承認する。
6. Pythonコード、入出力契約、データ依存関係、テスト、表示定義を固定バージョンの機能資産として登録する。
7. 次回以降はLLMを介さず、登録済み機能を通常のプログラムとして実行する。

既存構想の「動的処理の静的機能化」「Input / Output / Dataset」「機能資産」「Python実行環境」「動的UI」を維持する。今回の追加範囲は、主にデータ連携・Dataset管理・安全なデータアクセスである。

### 設計上の優先順位

1. **顧客間のデータ分離・認可を最優先する。** 運用負担は自動化・管理ツールで軽減する。
2. **LLMには判断・構築の自由度を与え、データアクセスと実行権限は基盤が強制する。**
3. **Windows／Linuxの双方で成立する設計にする。** 開発環境はWindowsを前提とし、本番OSは固定しない。
4. **オンプレミスOSSを基本構成とする。** クラウド固有機能はアダプターで利用する。
5. **製品・サービスの数を増やしすぎない。** まず基本構成で成立させ、実測で課題が確認された領域だけを拡張する。

## 2. 全体アーキテクチャ

```mermaid
flowchart TB
    U[利用者]
    UI[既存 React UI<br/>標準コンポーネント・動的UI]
    API[既存 AI基盤 API]
    AGENT[Pydantic AI / LLM]
    MCP[MCP Data Tools]
    EXEC[Execution Controller]
    ASSET[機能資産管理<br/>コード・契約・テスト・View]

    subgraph TRUSTED[信頼領域：AI実行基盤・Worker]
        CORE[Data Access Core]
        BROKER[Data Access Broker]
        SPI[Data Provider Interface]
        PROVIDERS[PostgreSQL / Object Storage / Logs / Metrics Providers]
    end

    subgraph RUN[隔離されたPython実行領域]
        PY[Data Access Python Client]
        CODE[生成コード・登録済み機能]
    end

    subgraph DATA[データ保管・検索]
        PG[(PostgreSQL)]
        OBJ[(Object Storage)]
        LOG[(Loki等)]
        MET[(Prometheus系)]
    end

    SRC[DB・API・ファイル・ログ・メトリクス提供元]
    ING[Data Ingestion<br/>Source Connector・取得制御]

    U --> UI --> API --> AGENT
    AGENT --> MCP --> CORE
    API --> EXEC --> CODE
    CODE --> PY
    PY <-->|OS依存IPC| BROKER
    BROKER --> CORE --> SPI --> PROVIDERS
    PROVIDERS --> PG
    PROVIDERS --> OBJ
    PROVIDERS --> LOG
    PROVIDERS --> MET
    EXEC <--> ASSET
    AGENT --> UI
    SRC --> ING
    ING --> PG
    ING --> OBJ
    ING --> LOG
    ING --> MET
```

### 責務の分離

- **AI実行基盤**：要求解釈、データ探索、処理構築、試用、承認、機能資産管理。
- **Data Access Core**：認証コンテキスト、認可、Dataset解決、問い合わせ検証、実行制御、結果管理。
- **Data Provider Interface / Provider**：データソース固有の違いを吸収する内部抽象と実装。
- **Data Access Broker**：隔離されたPython実行環境からの要求を受け、Coreへ渡す信頼領域側のIPC窓口。
- **Data Access Python Client**：PythonコードからBrokerを呼び出す自作ライブラリ。認可・セキュリティの責任主体ではない。
- **MCP Data Tools**：LLMに許可された探索・問い合わせ操作を公開するアダプター。
- **Data Ingestion**：提供元からデータを取得し、適切な保管先へ反映する。Data Accessとは別の責務。

Data Access Core、Broker、Providerは、最初から独立サービスに分割する必要はない。信頼領域内の同一プロセス・モジュールとして開始できる。

内部の要求・応答形式は **Data Access Contract** として定義する。Python実行環境からのアクセスはローカルIPCを基本とし、RESTを必須にしない。REST等はフロントエンドとの接続や、外部システムとの連携が必要な場所だけで利用する。

## 3. Datasetを中心にしたデータ管理

Datasetは、単なるテーブル名やファイル名ではなく、LLM・Python機能が利用するデータ資産の共通単位とする。既存のDataset契約を拡張し、データの意味と利用可能な操作を明示する。

| 管理項目 | 内容 |
|---|---|
| 識別 | Dataset ID、名称、説明、データ種別、テナント |
| 意味 | 業務上の意味、項目説明、単位、コード体系、集計定義 |
| 構造 | スキーマ、型、キー、関連項目、バージョン |
| 取得・格納 | Source、Provider、保存先、取得方式 |
| 操作能力 | SQL検索、期間検索、ログ検索、時系列検索、ファイル参照等 |
| 権限 | 利用可能テナント・組織・利用者・操作・項目 |
| 鮮度 | 原本更新時刻、取込時刻、最終成功時刻、許容遅延 |
| 品質 | 欠損・重複・異常値・検証状態 |
| ライフサイクル | Raw有無、保持期間、削除方針、永続／一時 |
| 由来 | 生成元、変換処理、依存Dataset、処理バージョン |

最初は既存の管理用PostgreSQLにDataset Registryを実装する。OpenMetadataやDataHubなどの別カタログ製品は、Dataset数・Lineage・組織横断管理が増え、独自管理では不足した場合に追加する。

LLMが見るメタデータは、利用者・実行主体の認可範囲内に限定する。全DBのテーブル一覧や全カラムを無条件に公開しない。

## 4. Raw / Normalized / Mart

Raw / Normalized / Martは採用する。ただし、**3つの独立システムではなく、データの状態・用途を示す論理的な区分**とする。すべてのDatasetに3段階を強制しない。

| 領域 | 目的 | 内容 | 方針 |
|---|---|---|---|
| **Raw** | 原本保全・再処理 | 提供元から取得した元データ、必要なスナップショット・変更履歴 | 再処理・監査・復旧等に価値があるものだけ保存 |
| **Normalized** | 共通化・再利用 | 型、名称、日時、単位、コード体系等を整えたDataset | 基本となる利用領域。LLM・Python機能の主な参照先 |
| **Mart** | 利用最適化 | 結合済み・集計済み・検索用途別のデータ | 頻繁な集計や性能問題が確認されたものだけ作成 |

### データ種別ごとの適用

- **DB業務データ**：必要ならRawスナップショット／変更履歴を保存。Normalizedは主にPostgreSQL。Martも必要なものだけPostgreSQLに作る。
- **ファイル**：元ファイルをObject Storageに保存。構造化して繰り返し使うものだけParquet等に変換する。単発の分析はDuckDB等で直接処理してよい。
- **ログ**：Loki等のログ基盤自体を保管・検索先とする。全量を別のRaw領域に二重保存しない。共通化はイベント時刻・テナント・サービス・レベル等の属性とDataset定義で行う。
- **メトリクス**：Prometheus互換TSDBを保管・検索先とする。単位・名称・OS間の対応をメタデータで整え、全サンプルを別途Normalizedテーブルへ複製しない。

ログとメトリクスは、どちらも時間軸を持つが同じデータではない。ログは発生したイベントの記録であり、`event_time`（発生時刻）と`observed_time`（収集側の観測時刻）を区別する。メトリクスは時刻ごとの数値測定であり、指標名・単位・ラベル・集計方法を管理する。

Rawを省略しても、Normalizedや専用ストアで取得済みデータを利用できる。原本を再取得できるか、再処理価値、保存費用、機密性、保持義務をDataset単位で判断する。

## 5. データ収集方式

取得方法、取得タイミング、通信方向を分けて選択する。リアルタイムだから必ずPush、要求時だから必ずPullという固定ルールにはしない。

| 対象・条件 | 方式 | 注意点 |
|---|---|---|
| DB、行単位認可不要 | 読み取り専用SQL抽出 | 対象ビュー・テーブル・列、実行量を制限 |
| DB、提供元の行単位認可が必要 | 提供元API | 認証主体・テナント・業務権限を提供元で判定 |
| 大量DB同期・低遅延 | CDC | 変更ログ権限、初回Snapshot、Offset、重複、削除、スキーマ変更を検証 |
| ログファイル | 追記位置を保持する継続収集 | ローテーション、再起動、重複・欠損、バッファ上限 |
| 一般ファイル | 新規・変更検知＋定期再走査＋転送 | 書込中ファイル、ハッシュ、名前変更、削除を扱う |
| メトリクス | Exporter／APIを定期取得 | 間隔、ラベル数、時系列数、欠損を管理 |
| クラウド監視データ | 各社の監視サービスから取得・配信 | クラウド固有の属性・意味は保持 |

定期取得、差分取得、全量取得、要求時取得、イベント取得をDatasetごとに選択する。前日分を確定扱いする場合も、過去日付の訂正・遅延到着・削除の反映方法を定義する。

収集の共通要件は、チェックポイント、冪等性、再送、重複排除、失敗隔離、鮮度記録、取得元負荷制御、削除・権限変更の伝播とする。

### 初期の収集ツール方針

- ログファイル：Fluent Bit等のログ収集エージェントを候補とする。ログ収集製品を複数併設しない。
- メトリクス：Prometheus ExporterとPrometheus Scrapeを基本とする。特定入力元の対応が必要な場合だけTelegraf等を検討する。
- OpenTelemetry Collector：アプリケーションがOTLPを出す場合や、テレメトリ転送の共通化が必要な場合に採用。全ホストへの一律導入はしない。
- 一般ファイル：既存の転送機能を優先し、不足する場合はrclone等を部品として利用する。ファイル管理の正本はDataset RegistryとObject Storage側で持つ。
- CDC：初期からKafka等を必須にしない。Debezium等の限定PoCでOffset・Schema History・Sink・再起動・重複・DDL変更を検証する。

## 6. 格納先・検索基盤の最小構成

オンプレミスOSS構成を標準とし、初期のサービス数を抑える。

| データ領域 | 初期標準 | 用途 |
|---|---|---|
| 管理・構造化業務データ | PostgreSQL | Dataset Registry、権限、収集状態、Normalized、必要なMart |
| ファイル・原本・成果物 | Object Storage | 元ファイル、必要なRaw、Parquet、機能資産・実行成果物 |
| ログ | Grafana Loki | 時刻・ラベル・本文によるログ検索・集計 |
| メトリクス | Prometheus | Exporterから収集、PromQL検索・Recording Rules |
| ファイル分析 | DuckDB | Python実行内でCSV／JSON／Parquet等を分析 |

Object Storageは、既存の機能資産・成果物用ストレージがあるならまず共用し、バケット／コンテナ、プレフィックス、権限、保持ポリシーで分離する。別のストレージ製品を重複導入しない。

### 最初から導入しないもの

| 技術 | 追加する条件 |
|---|---|
| OpenSearch | Lokiのラベル＋本文検索では不足する任意全文検索が頻繁に必要 |
| MimirまたはVictoriaMetrics | Prometheus単体の保持・スケール・可用性が不足。両方を同時導入しない |
| Iceberg | 大量履歴をオブジェクトストレージ上でテーブル管理し、スナップショット・更新・カタログが必要 |
| Trino | 複数の大規模データセットを分散SQLで横断分析する必要 |
| ClickHouse | 大量ログ／イベントの集計が頻繁で、現行方式の性能が不足 |
| Redis／Valkey | 測定した結果、再利用可能な検索・集計結果のキャッシュが必要 |
| Superset／Cube | 既存の簡易BI・Dataset定義で不足し、専用製品の導入価値が明確 |
| Kafka | 複数Consumer、長期再配信、高スループット等が必要 |
| OpenMetadata／DataHub | 既存Dataset RegistryではLineage・横断カタログ管理が不足 |

DuckDBはPythonから利用するライブラリ／組込み分析エンジンであり、初期段階で独立サービスとして運用するものではない。Polarsも必要なDataFrame処理が確認された場合に追加し、最初からDuckDBと必ず併用しない。

### ログ・メトリクスの注意

- Lokiはログ本文全体を通常の全文インデックスとして保持しない。低カーディナリティのラベルを選び、高カーディナリティ属性はStructured Metadataや本文側に置く。
- `tenant_id`、環境、サービス等のラベル設計は検索性能・ストリーム数・テナント分離を考慮する。ユーザーID、リクエストID、トレースIDなどを安易にラベル化しない。
- Lokiの認証は外部ゲートウェイで実装し、`X-Scope-OrgID`等のテナント識別情報は信頼された側で設定する。利用者・LLMに任意指定させない。
- Prometheusも、ラベルの高カーディナリティを避ける。リクエストID等を時系列ラベルにしない。
- OS・製品ごとに異なるメトリクス名・単位は、共通指標の定義と元メトリクスの対応表で吸収する。意味が異なる指標を無理に同一化しない。
- メトリクスの事前集計はRecording Rules等を必要な指標に限定して使う。

## 7. PostgreSQLのスキーマ・権限・パーティション

### スキーマ構成

顧客間の分離を優先し、**共通管理スキーマ＋テナント別スキーマ**を標準候補とする。

```text
PostgreSQL
  ├─ platform
  │   ├─ tenant_master
  │   ├─ dataset_registry
  │   ├─ source_master
  │   ├─ collection_definition / status
  │   ├─ access_policy
  │   └─ execution / audit metadata
  │
  ├─ t_<opaque_tenant_id>
  │   ├─ norm_<dataset>       # Normalized（中心）
  │   ├─ raw_<dataset>        # DB内Rawが必要な場合のみ
  │   ├─ mart_<dataset>       # 必要な場合のみ
  │   └─ history_<dataset>    # 履歴・イベント
  │
  └─ t_<another_tenant_id>
      └─ ...
```

Raw / Normalized / Martは原則としてスキーマを増やすのではなく、Datasetメタデータ上のLayer属性とテーブル名等で表す。テナントごとに同じ構造のスキーマを大量に作るため、さらにLayer別スキーマを重ねない。

### 顧客間の分離

- テナントごとにスキーマ、必要なテーブル・インデックスを分ける。
- テナント別のDB実行ロールを用意し、原則として自テナントのスキーマだけに権限を付与する。
- アプリケーション実行ロールをテーブル所有者、SUPERUSER、BYPASSRLSにしない。
- `search_path`を利用者・SQLが自由に変更できる状態にせず、接続先・スキーマを基盤側で固定する。
- 接続プールはテナント／認可コンテキストの混在を防ぎ、トランザクション終了時にセッション状態を確実にリセットする。
- 共通の`platform`データにテナント固有情報を複数顧客分格納する場合は、RLS等で別途保護する。
- テナント別スキーマは同一クラスタ内の論理分離であり、CPU、メモリ、WAL、I/O、クラスタ障害等の物理分離ではない。特別な分離・性能要求には別DB／別クラスタを選択できるようにする。

スキーマ分離は、テーブル・インデックス・統計情報・保守単位をテナントごとに分けられる点で有効。ただし、常に共通テーブル方式より高速になるわけではない。適切な複合インデックスとRLSを使う共通テーブルも高速に動作し得る。テナント別スキーマを採用する主な理由は、顧客間の論理分離、インデックス・統計・保守の独立性、顧客単位の移行・削除の容易さである。

### RLSの位置付け

RLSはテナント別スキーマの代替ではなく、主にテナント内部の組織・部門・利用者単位の行制御や、共通管理テーブルの行制御に使用する。

重要：`current_setting('app.tenant_id')`等の一般的なカスタム設定変数は、同じDBセッションでSQLを実行できるユーザー自身が変更できる。これを唯一のテナント認可根拠にしない。RLSの識別情報は、SQL実行主体が偽装・変更できないDBロール等の信頼されたコンテキストで確立する。具体方式は負のテストで確認する。

### パーティション

パーティションは顧客分離のためではなく、大容量テーブルの検索・保持・削除・保守に使う。

| テーブル | 方針 |
|---|---|
| マスタ・現在状態 | 原則パーティションなし |
| 通常の業務データ | 原則パーティションなし |
| 大量の業務履歴・イベント | 必要に応じて時間RANGE分割 |
| 収集イベント履歴 | データ量・保持期間に応じて検討 |
| ログ・メトリクス | PostgreSQLで分割せず、専用ストアを利用 |

- 月単位を候補とし、日単位はデータ量・削除要件が大きい場合に限定する。
- テナント別スキーマとパーティションを全テナント・全テーブルに適用すると、テナント数×テーブル数×期間数でオブジェクトが増える。小規模テナントは非パーティション、大容量テナントだけ月次等を適用する。
- 時間条件でパーティションプルーニングできるSQLにする。対象期間が絞れないSQLでは効果が下がる。
- パーティション数が多いと、計画時間、メモリ、各セッションのメタデータ負担が増える。プルーニング後に残るパーティション数と、同時接続数・アクセス対象を考慮する。
- パーティションテーブルのPRIMARY KEY／UNIQUE制約にはパーティションキーを含める必要がある。データモデル設計時に考慮する。
- 古いデータの削除にはパーティションのDETACH／DROPを活用できるが、ロック・運用手順を検証する。
- 一律の件数閾値で導入せず、テーブルサイズ、増加率、検索期間、インデックスサイズ、保持期間、削除頻度を測定して決める。

## 8. Data Access CoreとSQL実行

LLMがデータの意味を理解することと、自由にデータを探索・実行できることは分ける。

**LLMに許可すること**：権限内Datasetの選択、メタデータ参照、検索条件・集計条件の構築、必要なSQLやLogQL／PromQL相当の問い合わせ式の作成、結果の分析。

**基盤が担うこと**：認証主体・テナントの確定、Dataset・操作・項目権限の確認、構文検査、認可条件、DB権限、リソース制限、結果制限、監査。

### SQLの実行方針

1. 通常の問い合わせは、Dataset ID・項目・条件・集計方法を指定する構造化Queryを基本とする。
2. 複雑な問い合わせには、制限付きSQLを許可する。
3. LLMはSQLを作成できるが、直接DB接続・直接実行はできない。
4. Data Access CoreがAST等でSELECT専用、参照Dataset・テーブル・カラム、JOIN、関数、複数文、制限条件を検査する。
5. SQL文字列へのWHERE句の単純追加をセキュリティ境界にしない。CTE、JOIN、UNION、サブクエリ等を考慮する。
6. DB側もテナント別ロール、スキーマGRANT、RLS、READ ONLY、statement_timeout等で制御する。
7. 最大実行時間、同時実行数、走査量・結果行数・結果サイズ、メモリ等を制限する。

SQLGlot等のAST解析ライブラリは検査の補助として利用できるが、それだけで認可を保証しない。DB権限とData Access Coreの検証を併用する。

### ログ・メトリクス検索

LLMに任意の低レベルクエリを無制限に生成させず、まずは共通の検索条件を受け付ける。

- ログ：期間、テナント、サービス、レベル、エラーコード、検索語、グルーピング等。
- メトリクス：指標、対象、期間、集約、閾値、継続時間、サンプリング間隔等。

Providerが各バックエンドのクエリ言語へ変換する。高度な調査向けに生クエリを許可する場合も、別の検証・実行制限を設ける。

### Data Accessの内部部品

| 名称 | 定義 |
|---|---|
| Data Access Core | 認可・検証・実行・結果制御の信頼された本体 |
| Data Access Contract | Coreが受け付ける要求・応答・操作の共通契約。RESTを意味しない |
| Data Access Broker | Python実行領域からのIPC要求を受ける信頼領域側の窓口 |
| Data Access Python Client | PythonコードからBrokerを利用する自作クライアントライブラリ |
| Data Provider Interface | Core内部のデータソース共通インターフェース |
| Data Provider | PostgreSQL、Object Storage、Loki、Prometheus等の具体実装 |
| MCP Data Tools | LLM向けにData Access機能を公開するアダプター |

Python Clientは接続を簡単にするライブラリであり、認可や安全性の保証主体ではない。PythonコードからDB・ログ・メトリクスへ直接接続させず、Broker／Coreを経由させる。

## 9. Python実行・セキュリティ

### 実行区分

「開発・テスト・本番」は基盤のデプロイ環境を表す。「試用実行・通常実行」は本番環境内での機能ライフサイクル上の区分であり、混同しない。

LLM生成コードは、試用・承認後ともに**別プロセス実行を必須**とする。同一プロセス実行は基盤自身の信頼済み固定コードに限定する。開発・テストでも本番との実行差を減らすため、生成コードは別プロセスを標準とする。

承認は業務利用の許可であり、コードの信頼性や安全性を自動的に高めるものではない。試用時と昇格後で基本のセキュリティ制約を緩和しない。

### 多層防御

| 層 | 対策 | 位置付け |
|---|---|---|
| 指示チェック | 指示専用LLMで不正要求・攻撃的指示を検査 | 補助的な検出。最終防御ではない |
| コードチェック | コード専用LLMで不審な処理・要求との不整合を検査 | 補助的な検出。見逃しを前提とする |
| 決定的検査 | AST、依存関係、許可ライブラリ、禁止操作等 | 自動ゲート |
| OS制御 | 専用ユーザー／制限トークン、ACL、ネットワーク、リソース制限 | 実行時の強制境界 |
| コンテナ／強化隔離 | Namespace、cgroups、Capabilities、seccomp等 | OSだけで要件を満たせない場合の強化 |

ログ・ファイル・DBデータに含まれる指示文は信頼できないデータとして扱い、ツール権限やシステム指示を変更させない。LLMチェッカーの合格だけで実行を許可しない。

### Process Backendを基本とする

別プロセス化だけで強いセキュリティ隔離が得られるわけではない。生成コードには、基盤本体と異なる実行ID、専用作業領域、必要最小限のファイル権限、ネットワーク制限、プロセス群管理、CPU・メモリ・実行時間・子プロセス数の上限を適用する。

| OS | 主な実装候補 |
|---|---|
| Windows | 専用実行アカウントまたは制限付きアクセストークン、NTFS ACL、Job Objects。CreateProcessWithLogonW／CreateProcessAsUserW等で別セキュリティコンテキストから起動 |
| Linux | 専用UID、systemd transient service／DynamicUser、cgroups、ファイル・ネットワークNamespace、NoNewPrivileges等 |

Windowsでは別ユーザー起動に必要な資格情報・ログオン権限・API権限を検討する。権限の強い起動処理をAI Worker本体に持たせず、必要なら限定された操作だけを受け付ける実行起動サービスに分離する。Windowsで実行ごとにローカルユーザーを作成・削除する方式は管理負担が大きいため、専用実行アカウント＋実行単位の作業領域ACL・制限付きトークン等をまず検証し、テナント別アカウントやAppContainer等は必要な分離強度に応じて評価する。

Linuxのsystemd DynamicUserは実行単位のUID分離に有力。ただし、一時UIDの再利用や実行後ファイルの所有権・削除を考慮する。

OS固有の実行・通信処理はExecution Backendに閉じ込める。共通の実行契約はInput、Output、標準出力・標準エラー、Exit Status、リソース情報、成果物参照とする。

### Container Backendを必須にする条件

コンテナを全実行の必須条件にはしない。Process Backendで必要な分離を証明できない場合にContainer Backendを使う。

- ファイルシステム・マウント・ネットワーク空間を独立させる必要がある。
- 依存ライブラリ・OS環境を実行単位で分離しなければならない。
- OSユーザー・ACL・Firewall等だけでは必要な制御を確実に維持できない。
- 複数テナントの任意コードを同一ホスト上で扱い、より強い隔離境界が必要。
- 本番環境の実行ポリシー・監査要件がコンテナを要求する。

コンテナ利用時は非root、不要Capability削除、seccomp等、Read Only FS、必要最小限のマウント、ネットワーク制限、CPU／メモリ／PID制限を行う。Dockerソケットやホストの広範なディレクトリを渡さない。

コンテナもホストカーネルを共有する。強い敵対性やホスト侵害まで脅威に含める場合、通常のコンテナだけで十分と決めつけず、gVisorやVM等を別途評価する。

## 10. 動的UI・機能資産

汎用BI製品を中心にしない。既存Reactと登録済みUIコンポーネントを活用し、LLMが利用者の目的に合わせて画面構成とデータバインディングを作る簡易BIを実現する。

| 部品 | 用途 |
|---|---|
| KPIカード | 数値、達成率、比較 |
| AG Grid Community | 明細、集計、ランキング |
| Apache ECharts | 折れ線、棒、円、散布図、ヒートマップ等 |
| Grid／Panel／Tabs | レイアウト |
| Filter | 期間、分類、条件指定 |
| Text／Alert | 説明、診断、警告 |

LLMに任意HTML／JavaScriptを実行させず、許可されたコンポーネントカタログから選ばせる。A2UI等はUI定義とRendererの接続に利用できるが、業務データ契約や機能資産そのものにはしない。既存のAG-UI等は実装済み範囲を尊重し、必要な通信機能に限定して使う。

### 機能資産の構成

- **Processing Asset**：Pythonコード、依存関係、Input／Output Schema、Dataset依存、テスト、実行ポリシー。
- **Presentation Asset**：View Definition、コンポーネント構成、レイアウト、データバインディング。
- **Published Release**：Processing AssetとPresentation Assetの固定バージョンを組み合わせた公開単位。

処理と表示定義は独立して版管理し、リリース時に組み合わせる。同じPython機能に複数の表示を用意できるようにする。

承認済み機能の実行時も、呼び出し利用者の現在の認証・認可を適用する。機能作成者の権限や作成時のデータアクセス権を固定的に引き継がせない。

## 11. 性能・集計・キャッシュ

初期から大量の事前集計やキャッシュを作らない。

1. まずSQL・LogQL・PromQL等の検索条件、インデックス、ラベル、取得範囲を最適化する。
2. 繰り返し発生する高負荷集計だけをMart、PostgreSQL Materialized View、Prometheus Recording Rules等で事前計算する。
3. 同一問い合わせ結果の再利用が確認された場合にキャッシュを追加する。
4. 大量ファイル分析はDuckDBで処理し、必要ならParquetへ変換する。
5. 性能不足が確認された場合にのみClickHouse、Trino、Mimir等を追加する。

キャッシュを導入する場合は、テナント、認可スコープ、Dataset・定義バージョン、検索条件、対象期間、データ更新時点をキャッシュキー・無効化条件に含める。異なる利用者間で認可結果が異なるデータを共有しない。

データの`source_updated_at`、`collected_at`、`data_as_of`を区別し、LLMの回答や画面にデータ鮮度を示す。更新遅延・訂正・削除はDataset単位で反映する。

## 12. オンプレミスとクラウドの対応

オンプレミスOSSを基準とし、クラウドではProviderを切り替える。各クラウドの機能・クエリ言語・認可モデルは完全に同じではないため、共通化はデータ契約と操作の意味に限定し、固有機能は能力として残す。

| 領域 | オンプレミス標準 | AWS | Microsoft Azure | Google Cloud |
|---|---|---|---|---|
| RDB | PostgreSQL | RDS / Aurora PostgreSQL | Azure Database for PostgreSQL | Cloud SQL for PostgreSQL |
| Object Storage | 既存S3互換ストレージ、Ceph RGW等 | S3 | Blob Storage / ADLS Gen2 | Cloud Storage |
| ログ | Loki | CloudWatch Logs | Azure Monitor Logs | Cloud Logging |
| メトリクス | Prometheus / 必要時Mimir等 | Amazon Managed Service for Prometheus | Azure Monitor managed Prometheus | Google Cloud Managed Service for Prometheus |
| ファイル分析 | DuckDB | DuckDB自前運用、必要時Athena | DuckDB／必要時クラウド分析 | DuckDB／必要時BigQuery等 |
| 実行 | Process Backend／Docker・Podman | 同じ実行契約で配置先を選択 | 同左 | 同左 |

クラウド固有のメトリクス名・単位・ログクエリ言語は保持し、Providerで共通操作へ変換する。クラウドマネージドサービスを利用する場合も、LLMやPython機能が各社固有APIに直接依存しないようにする。

Object StorageはS3互換だけで全機能が同じとは限らない。バージョニング、ライフサイクル、オブジェクトロック、マルチパート、整合性等の能力をProviderで確認し、各実装の適合試験を行う。

## 13. 実装・拡張の順序

既存のAI実行基盤は大枠が実装済みであるため、全面再構築ではなく、既存契約との整合を確認しながらデータ連携部分を段階的に拡張する。

| 順序 | 実施内容 | 完了イメージ |
|---:|---|---|
| 1 | 既存Dataset契約の棚卸し・拡張 | 種別、意味、権限、操作、鮮度、格納先を表現できる |
| 2 | Data Access Core／Provider Interface | データソース差異を内部で吸収できる |
| 3 | Broker／Python Client／MCP Tools | LLMとPython機能が同じデータアクセス制御を利用できる |
| 4 | PostgreSQL連携・テナント権限 | Dataset単位の安全なSQL検索ができる |
| 5 | ファイル・ログ・メトリクス連携 | 検索・取得・鮮度確認ができる |
| 6 | 動的UIとPresentation Asset | 表・グラフ等をLLMが構成し、機能資産に登録できる |
| 7 | 性能・保管最適化 | 実測に基づいてMart・キャッシュ・パーティションを導入 |
| 8 | 必要な大規模化 | Mimir、OpenSearch、Iceberg、Trino、ClickHouse等を必要な領域だけ追加 |

## 14. 必須の検証項目

| 分野 | 検証内容 |
|---|---|
| テナント分離 | 別テナントのスキーマ・ファイル・ログ・メトリクス・キャッシュへアクセスできないこと |
| PostgreSQL認可 | RLSの識別情報をSQLから偽装できないこと、所有者・特権ロールの回避経路がないこと |
| SQL安全性 | DDL／DML、複数文、未許可テーブル・列、危険関数、過大クエリを拒否できること |
| IPC | Windows Named Pipe／Linux Unix Domain Socketの認証・ACL・切断・異常終了を確認 |
| 実行分離 | 専用ユーザー、ACL、子プロセス終了、CPU・メモリ・時間上限を確認 |
| コンテナ | 非root、マウント、ネットワーク、Capability、seccomp、リソース制限を確認 |
| データ収集 | チェックポイント、重複、再送、停止・再開、遅延到着、削除・訂正の反映 |
| ログ | ラベルカーディナリティ、期間検索、本文検索、テナントヘッダーの偽装防止 |
| メトリクス | 時系列数、ラベル設計、単位・OS差、欠損・閾値判定 |
| パーティション | 想定SQLによるPruning、計画時間、同時接続時メモリ、DDL保守、ユニーク制約 |
| 機能資産 | 試用時と昇格後の実行ポリシー一致、固定版の再現性、実行時権限の再評価 |
| 動的UI | 未許可コンポーネント・任意JSを実行できないこと、Output Schemaとの整合 |
| クラウド互換 | Object Storage API、ログ・メトリクスProviderの差異と機能能力を確認 |

## 15. 最終的に採用するもの／後から追加するもの

### 基本構成

- 既存AI実行基盤（React、FastAPI、Pydantic AI、機能資産管理、Python実行管理）
- PostgreSQL（管理情報、テナント別スキーマ、Normalized、必要なMart）
- 既存Object Storage（Raw、原本、機能資産・大容量成果物）
- Data Access Core／Provider Interface／Broker／Python Client／MCP Data Tools
- Process Backend（生成コードは別プロセス実行）
- Loki（ログ用途）
- Prometheus（メトリクス用途）
- DuckDB（Python内のファイル分析）
- 既存React部品を利用した動的UI

### 必要性を確認してから追加

- コンテナBackend（Process Backendで必要な分離を証明できない場合、または依存環境分離が必要な場合）
- MimirまたはVictoriaMetrics（Prometheusの規模・可用性が不足した場合）
- OpenSearch（全文検索要件がLokiで不足する場合）
- Iceberg／Trino（大規模な長期データレイク分析が必要な場合）
- ClickHouse（大量集計の性能不足が明確な場合）
- Redis／Valkey（測定によりキャッシュが必要な場合）
- Kafka（複数Consumer・再配信・高スループットが必要な場合）
- OpenMetadata／DataHub（Dataset Registryの管理能力が不足した場合）

---

## 参考：公式ドキュメント

- [PostgreSQL: Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html) — パーティションプルーニング、計画時間・メモリ、パーティション数、制約事項。
- [PostgreSQL: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) — RLS、テーブル所有者、BYPASSRLS、FORCE ROW LEVEL SECURITY。
- [Grafana Loki: Labels](https://grafana.com/docs/loki/latest/get-started/labels/) — 低カーディナリティラベルの設計。
- [Grafana Loki: Structured Metadata](https://grafana.com/docs/loki/latest/get-started/labels/structured-metadata/) — 高カーディナリティ属性の扱い。
- [Grafana Loki: Multi-tenancy](https://grafana.com/docs/loki/latest/operations/multi-tenancy/) — テナント識別。
- [Grafana Loki: Authentication](https://grafana.com/docs/loki/latest/operations/authentication/) — 外部認証プロキシの必要性。
- [Prometheus: HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/) — 時系列検索API。
- [Prometheus: Recording Rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) — 頻繁な集計の事前計算。
- [Microsoft: CreateProcessWithLogonW](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-createprocesswithlogonw) — 別資格情報でのプロセス起動。
- [Microsoft: CreateProcessAsUserW](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessasuserw) — トークンを指定したプロセス起動。
- [Microsoft: Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects) — プロセス群の管理・制限。
- [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — DynamicUser、ファイル・プロセス環境の制限。
- [systemd.resource-control](https://freedesktop.org/software/systemd/man/latest/systemd.resource-control.html) — CPU・メモリ・タスク数等の制御。
- [Docker: Rootless mode](https://docs.docker.com/engine/security/rootless/) — 非rootでのDocker実行。
- [Docker: Seccomp](https://docs.docker.com/engine/security/seccomp/) — システムコール制限。

> 製品のバージョン、対応OS、各クラウドのマネージドサービスとの機能差、実行方式のセキュリティ強度は、採用時点の公式情報と実機PoCで確認する。本文は製品の機能保証ではなく、構成選択の基準を示す。
