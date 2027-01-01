# Java・Angular向け静的コード解析の整理と導入提案

- **調査基準日:** 2027-01-01
- **対象:** Java 21 / Maven、Angular 21 / TypeScript 5.9 を中心とする既存Webシステム
- **方針:** OSS・無償利用可能なものを優先し、商用専用製品は標準候補から除外する。SonarQube Community Buildのように無償だが一部コンポーネントがSource-Available Licenseで配布される製品は、ライセンス上の注意を明示したうえで別枠に置く。
- **目的:** 人手によるチェックを増やすことではなく、LLMが生成・変更するコードを、再現可能な静的解析で継続的に検査し、どの品質領域を機械的に確認できるか、何が未対応かを明確にする。

---

## 1. 結論と推奨構成

### 1.1 推奨する基本構成

| 環境 | 基本採用 | 主な役割 |
|---|---|---|
| Java 21 / Maven | **Error Prone** | コンパイル時の誤りやすいコードパターンの検出 |
| Java 21 / Maven | **SpotBugs** | コンパイル済みバイトコードからのバグパターン検出 |
| Java 21 / Maven | **PMD / CPD** | ソースコードの品質、複雑度、コードスメル、重複コード |
| Angular 21 | **Angular Compiler + strict設定** | TypeScript・Angularテンプレート・DI型のコンパイル時検査 |
| Angular 21 | **ESLint + typescript-eslint + angular-eslint** | JavaScript/TypeScript/Angular固有のコード・テンプレートルール |
| Angular 21 | **Knip** | 未使用ファイル・Export・型・依存パッケージ・循環依存の検出 |

### 1.2 条件付き・追加採用候補

| ツール | 扱い | 理由 |
|---|---|---|
| **SonarQube Community Build** | 別枠・条件付き採用 | Java/TypeScriptをまとめた品質・セキュリティ分析、履歴・Web画面を提供するが、独立サーバーとDBが必要。AI連携は公式MCP経由を基本とする。 |
| **Semgrep CE** | セキュリティ系の追加候補 | Java/TypeScriptを横断するローカルSAST。全ファイルにルールを適用できるが、taint解析は単一関数内に限定される。 |
| **Fallow** | Knipとの比較対象・今回は不採用 | 未使用ファイル/Export/依存関係などの主要な検査範囲がKnipと重なる一方、Angular固有の未使用Input/Output、メンバー、重複・複雑度・境界分析など独自機能も持つ。今回必要な中心範囲はKnipで満たせるため、別ツールとしての追加管理を採用しない。 |
| **ArchUnit** | アーキテクチャ規則が固まった段階で採用 | パッケージ、レイヤー、循環依存をJUnit等から検証する。動作テストではなく、コンパイル済みクラス構造に対する規則検査。 |
| **NullAway** | Null許容性方針を整備した後に検討 | Error Proneに統合するNull安全性検査。既存コードに一括導入するとアノテーション整備・警告整理が必要。 |
| **Checkstyle** | 規約統一が必要になった場合に追加 | 命名、Javadoc、書式等に特化。PMD・フォーマッターと実際に同一となるルールは重複させない。 |
| **Stylelint** | CSS/SCSSの品質を細かく管理する場合に追加 | CSS専用のルール体系。AngularのTS解析とは別領域。 |
| **jQAssistant** | 複雑な構造分析が必要になった場合に検討 | Neo4j/Cypherによる高度なグラフ分析ができる一方、ルール・DB・運用の複雑さが増える。 |
| **Maven Dependency Plugin** | 依存整理の補助情報として使用 | bytecodeから利用有無を推定するため、反射・DI・SPI・設定による利用を完全には判定できない。削除判断には使わない。 |

### 1.3 標準構成の考え方

- **Java:** コンパイル時解析（Error Prone）＋バイトコード解析（SpotBugs）＋ソース構造・品質解析（PMD）を組み合わせる。
- **Angular:** Angular標準の型・テンプレート検査を土台に、ESLint一式で局所ルール、Knipでプロジェクト全体の未使用コード・依存関係を検査する。
- **共通セキュリティ:** Semgrep CEでJava/TypeScript共通の危険パターンを検査する。SonarQubeにもセキュリティルールがあるため、広いカテゴリが重なるだけで片方を除外せず、同じ具体的な検出条件・ルールだけを整理する。
- **統合分析:** SonarQube Community Buildは通常のCLIツールとは異なる独立環境として扱い、既存ツールの代替ではなく、横断的な品質集約・履歴管理として採用可否を判断する。

#### ツール間の重複に関する原則

解析領域が同じ、または方向性が近いことだけを理由に、どちらかのツール・機能を除外しない。例えば、SonarQubeとSemgrepはどちらもセキュリティ問題を検出するが、ルール、解析エンジン、データフローの範囲が異なるため、補完関係が成立する。

除外・統合の対象にするのは、原則として次の条件を満たす**実質的に同一のチェック**に限る。

- 対象コードと検査範囲が同じ。
- 検査条件・ルールの意味が同じ。
- 検出したときに示す問題と修正判断が同じ。
- 追加の検出根拠や独立した検証価値がない。

同一の問題を複数ツールが別々の根拠で検出する場合は、検出能力の補完・相互確認として残してよい。LLM向けの結果集約時には同一事象をグルーピングし、元の検出元・ルールID・根拠は保持する。

最初からすべてを導入する必要はない。各ツールの検出領域、実際に重複するルール、誤検知率・実行時間・LLMへの結果連携・既存ビルドへの影響を実プロジェクトで確認して段階導入する。

### 1.4 ライセンスの見方

本資料では、商用利用を含む社内開発で利用できることを前提にOSSを優先する。ただし「無償」と「OSI認定OSS」は同義ではない。主要候補の上流プロジェクトが公開しているライセンスは次のとおり。配布物には第三者ライブラリが含まれる場合があるため、実際に固定するバージョンのNOTICE・SBOM・同梱ライセンスも確認する。

| ツール | 上流プロジェクトの主なライセンス | 商用利用上の見方 |
|---|---|---|
| Error Prone | Apache-2.0 | 一般的な商用利用が可能。著作権・ライセンス表示等を維持 |
| SpotBugs | LGPL-2.1 | 商用利用可能。改変・再配布時はLGPL条件を確認 |
| PMD | BSD-style（部分的にApache-2.0の構成要素あり） | 商用利用可能。再配布時は表示条件を確認 |
| Checkstyle | LGPL-2.1 | 商用利用可能。再配布時はLGPL条件を確認 |
| NullAway | MIT | 商用利用可能。著作権・ライセンス表示を維持 |
| ArchUnit | Apache-2.0 | 商用利用可能。表示条件を維持 |
| Maven Dependency Plugin | Apache-2.0 | 商用利用可能。表示条件を維持 |
| Angular / ESLint / typescript-eslint / angular-eslint | MIT（各プロジェクト） | 商用利用可能。依存パッケージごとのライセンス確認は別途必要 |
| Knip | ISC | 商用利用可能。著作権・ライセンス表示を維持 |
| Fallow（比較対象） | MIT | 商用利用可能。表示条件を維持 |
| Stylelint | MIT | 商用利用可能。表示条件を維持 |
| Semgrep CEエンジン | LGPL-2.1-or-later（公式説明はLGPL 2.1） | 商用利用可能。ルールファイルのライセンスは別途確認 |
| Semgrep管理ルール | Semgrep Rules License v1.0 | 自社内の内部業務目的で利用可能。第三者への再配布・サービス提供は不可 |
| jQAssistant | GPL-3.0 | 商用利用自体は可能だが、配布・組込み形態によってGPL義務の検討が必要 |
| SonarQube Community Buildのアナライザー | SSAL v1.0.1 | 無償利用可能だが通常のOSI認定OSSではない。AI連携を含めSSALの利用条件を個別確認 |

ライセンスはツール単位の単純な合否ではなく、エンジン、プラグイン、ルール、第三者依存物、再配布物を分けて管理する。特にSemgrepはエンジンと各ルール、SonarQubeは本体とアナライザーで条件が異なる。

---

## 2. 静的コード解析の目的と対象範囲

静的解析は、プログラムを実行せず、ソースコード・構文木・型情報・コンパイル結果・依存グラフなどを調べて問題候補を検出する方法である。単一の手法ですべてを検出するものではなく、解析対象と情報量によって検出できる問題が異なる。

### 2.1 解析領域の分類

| ID | 解析領域 | 目的・具体的な検査内容 | 主な入力情報 | 主な限界 |
|---|---|---|---|---|
| A | 構文・コンパイル検査 | 構文エラー、参照解決、型不整合、コンパイル不能を検出 | ソース、コンパイラ設定、型定義 | 実行時の業務的な誤りや仕様漏れは分からない |
| B | 型・Null安全性 | 型の不整合、Null参照リスク、DIパラメータの型不明などを検出 | ソース、型情報、Nullアノテーション | 型やNull許容性の宣言が不十分だと検出範囲が狭い |
| C | 局所的なコード規則・AST解析 | 危険なAPI、誤りやすい構文、不要な処理、命名・規約違反などを検出 | AST、型情報、ルール定義 | ファイル間の意味的な関係を常に追えるわけではない |
| D | バイトコード解析 | コンパイル後のコードからバグパターン、API誤用、並行処理・リソース管理の問題を検出 | class/JAR | リフレクションや実行時設定など、静的に見えない動作がある |
| E | 未使用コード・到達可能性 | 未使用ファイル、Export、型、メンバー、依存パッケージなどを検出 | エントリーポイント、import/参照グラフ、設定 | 動的ロード、プラグイン、DI、リフレクション、設定経由の利用は誤判定し得る |
| F | 依存関係・アーキテクチャ | パッケージ間依存、循環、レイヤー違反、禁止依存、モジュール境界を検出 | import、バイトコード、モジュール/パッケージグラフ | 業務上正しい境界や例外は人または設計規則で定義する必要がある |
| G | 複雑度・重複・保守性 | 循環的複雑度、認知的複雑度、重複コード、巨大メソッド等を検出 | AST、コードブロック、メトリクス | 数値は品質の代理指標。高い値が直ちに不具合を意味しない |
| H | セキュリティSAST | SQL/コマンド/HTML等の危険な使い方、秘密情報、脆弱な実装パターンを検出 | ソース、ルール、限定的なデータフロー | Source-to-sinkの経路追跡範囲がエンジンごとに違う。未知の欠陥を網羅できない |
| I | 依存ライブラリの脆弱性・ライセンス（SCA） | 利用OSSの既知CVE、悪性パッケージ、ライセンス制約、到達可能性を調査 | lockfile、依存ツリー、SBOM、脆弱性DB | ソースコード自体の静的解析とは別領域。今回の基本構成では別管理とする |
| J | 秘密情報・設定・IaC | APIキー、パスワード、危険なDocker/Terraform/Kubernetes設定等を検出 | ソース、設定、IaC、Git履歴 | Java/Angularコード品質とは別の運用・セキュリティ領域 |

### 2.2 解析の深さの違い

静的解析ツールを比較するときは、「全ファイルをスキャンできるか」と「複数関数・複数ファイルにまたがる意味的な処理経路を解析できるか」を分ける必要がある。

| 解析方式 | 例 | 検出できること | 検出しにくいこと |
|---|---|---|---|
| 単一ファイル／AST | ESLint、PMD、Checkstyle | 構文、局所ルール、複雑度、危険API | 別ファイルでの入力生成・加工・利用の関係 |
| 型・コンパイラ | javac、TypeScript、Angular Compiler、Error Prone | 型、参照、コンパイル時の不整合 | 実行時データや業務仕様の正しさ |
| バイトコード | SpotBugs、ArchUnit | コンパイル後の実装パターン、クラス構造 | 動的なロード・外部設定で成立する振る舞い |
| プロジェクトグラフ | Knip、Fallow、jdeps、jQAssistant | import/参照、循環、モジュール境界、未使用候補 | 動的参照や外部コンテナによる結合 |
| 関数内データフロー | Semgrep CEのtaint解析 | 同じ関数内の入力から危険処理までの経路 | 関数をまたぐデータフロー |
| 関数・ファイル横断データフロー | 商用SAST等 | 複数関数・複数ファイルのSource-to-sink | それでも実行環境や未知の仕様漏れを完全には証明できない |

### 2.3 静的解析とテストの関係

静的解析はテストの代替ではない。両者は検査対象が異なる。

- 静的解析: コードの構造・型・実装パターン・依存・危険な記述を検査する。
- 単体・結合・画面・E2Eテスト: 入力と実行結果、業務フロー、画面動作などを検査する。
- Mutation Testing: テストが欠陥を検出できるかを評価する。静的解析ではない。

静的解析結果は、LLMがテストケースを生成する際の追加情報として利用できるが、仕様上の期待結果や業務ルールを自動的に補完するものではない。テスト生成の正しさは、別途、仕様・テスト設計・実行結果で評価する。

---

## 3. Java 21 / Maven向けツール

### 3.1 Error Prone

- **種別:** Javaコンパイラ統合型の静的解析
- **導入:** Maven/Gradleのコンパイル工程に統合可能。独立サーバー不要。
- **対応:** JDK 21以上で実行。Java 21環境に適合。
- **主な対象:** 誤りやすいJava API利用、不要な例外オブジェクト、危険な条件式、誤ったコレクション操作、バグにつながる実装パターン。
- **位置付け:** Javaの基本的な静的解析として推奨。

**採用理由**

- コンパイル時に問題を止められるため、LLMによる変更直後にフィードバックできる。
- 既存のMaven/Gradleコンパイルに組み込みやすい。
- ソースコード段階で検査するため、バイトコード解析に頼らないルールも多い。

**注意点**

- javacの実行環境・コンパイラ引数に統合する必要があり、単純なレポート専用CLIより導入調整が必要。
- すべての問題を検出するわけではなく、ルールに該当するコードパターンを検査する。
- 既存プロジェクトでは初期警告の整理、抑制ルール、ビルド失敗条件の段階導入が必要。

**判断:** 基本採用。最初は警告レポートを取得し、重要度と誤検知を確認してからビルド失敗条件を設定する。

公式: [Error Prone Installation](https://errorprone.info/docs/installation) / [Releases](https://github.com/google/error-prone/releases)

### 3.2 SpotBugs

- **種別:** Javaバイトコード静的解析
- **導入:** Maven/Gradleプラグイン。独立サーバー不要。
- **確認したリリース:** SpotBugs 4.10.5、Maven Plugin 4.10.5.0。
- **主な対象:** Null関連、equals/hashCode不整合、リソース解放漏れ、並行処理、API誤用、バグパターン。

**採用理由**

- コンパイル後のバイトコードを調べるため、ソースレベルのLintとは異なる問題を検出できる。
- Mavenに直接組み込み可能。
- Find Security Bugs等のプラグインを追加し、Java Webアプリケーションのセキュリティ検査を拡張できる。

**注意点**

- コンパイル済みclassが前提。
- リフレクション、DI、SPI、アノテーションスキャン、外部設定などの実行時結合は完全には把握できない。
- 警告は問題候補であり、実際の発生条件や影響を確認する必要がある。

**判断:** 基本採用。Error Proneと重複するルールを無制限に有効にせず、バイトコード解析ならではの検出領域を優先する。

公式: [SpotBugs Maven Plugin](https://spotbugs.readthedocs.io/en/stable/maven.html) / [SpotBugs Releases](https://github.com/spotbugs/spotbugs/releases) / [Find Security Bugs](https://github.com/find-sec-bugs/find-sec-bugs)

### 3.3 PMD / CPD

- **種別:** JavaソースコードAST解析、メトリクス、重複検出
- **導入:** Maven PluginまたはPMD CLI。独立サーバー不要。
- **確認したPMD:** 7.31.0（2026-12-28リリース）。
- **確認したMaven PMD Plugin:** 3.28.0。公式Maven統合資料では同プラグインがPMD 7.17.0を使用すると記載されているため、最新PMD機能を使う場合はプラグイン内のPMDバージョンを確認する。
- **主な対象:** 不要なコード、複雑な条件分岐、長大メソッド、コードスメル、設計上の問題、パフォーマンス上の問題、セキュリティルール、重複コード（CPD）。

**採用理由**

- Error ProneやSpotBugsが中心にしないコード品質・保守性を補完する。
- CPDによりJavaファイル間の重複コードを検出できる。
- 独自ルールを追加できる。
- CLI/Mavenから機械的に実行・レポート化できる。

**注意点**

- ルール数を増やしすぎると、LLMが機械的に修正してコードを不自然にする可能性がある。
- 複雑度は品質の代理指標であり、閾値超過を直ちに欠陥とみなさない。
- Maven PluginのPMD本体バージョンがPMD本体の最新より遅れる場合がある。

**判断:** 基本採用。最初はバグ・明らかなコードスメル・複雑度・CPDに絞り、規約チェックは必要なルールだけ有効化する。

公式: [PMD Java Support](https://pmd.github.io/pmd/pmd_languages_java.html) / [PMD 7.31.0 Release](https://pmd.github.io/2026/12/28/PMD-7.31.0/) / [Maven PMD Plugin](https://pmd.github.io/pmd/pmd_userdocs_tools_maven.html)

### 3.4 Checkstyle

- **種別:** Javaソースのスタイル・コーディング規約検査
- **導入:** Maven Plugin / Gradle / CLI。
- **確認したバージョン:** Checkstyle 14.6.0。14.xはJDK 21以上が必要。
- **主な対象:** 命名、import、Javadoc、インデント、行長、クラス・メソッドサイズ、一部の構造規約。

**採用を後回しにする理由**

- バグ検出よりもコード記法・規約の統一が中心。
- フォーマッターやPMDの一部ルールと重複しやすい。
- 既存コードに厳格な規約を一括導入すると、修正ノイズが大きくなる。

**判断:** Javaコードの規約を明文化・自動強制したい段階で追加。初期の必須ツールにはしない。

公式: [Checkstyle](https://checkstyle.org/) / [Maven導入](https://checkstyle.sourceforge.io/getting-started.html)

### 3.5 NullAway

- **種別:** Error Prone上で動作するNull安全性解析
- **導入:** javac/Error Proneに統合。独立サーバー不要。
- **確認したリリース:** 0.14.3。JDK 21以降ではError Prone 2.36.0以上と組み合わせ可能。
- **主な対象:** Null許容性の不整合、NullPointerExceptionにつながるコード。

**採用を後回しにする理由**

- Null許容性をアノテーションや型規則として継続的に表現する必要がある。
- 既存コードの境界・外部API・DBFlute DTO等のNull意味を整理せずに導入すると、警告が大量に出る。
- Error Prone本体を先に安定導入した方が段階的に進めやすい。

**判断:** Null安全性をコード規約として整備する段階で追加。最初から全パッケージを強制対象にしない。

公式: [NullAway Compatibility](https://github.com/uber/NullAway/wiki/Compatibility) / [Releases](https://github.com/uber/NullAway/releases)

### 3.6 ArchUnit

- **種別:** Javaのアーキテクチャ規則検査ライブラリ
- **導入:** JUnit 4/5/6等のテストフレームワークで実行。Maven/Gradle。
- **確認したバージョン:** 1.5.1。
- **主な対象:** パッケージ・クラス依存、レイヤー、スライス、循環依存、継承・アノテーション規則。

**重要な位置付け**

ArchUnitは業務機能の振る舞いを検証するテストではないが、JUnit等の実行枠を使ってコンパイル済みバイトコードの構造を検証する。したがって、一般的なLintとは異なり「アーキテクチャ規則をテストとして固定する」方式である。

**採用理由**

- Controller→Service→DAOのような依存ルールを自動検証できる。
- LLMが既存レイヤーを迂回したり、循環依存を作ることを防ぎやすい。
- 既存JUnit/Maven工程に乗せられる。

**導入を後回しにする理由**

- 何を禁止・許可するかというアーキテクチャ規則を先に定義する必要がある。
- 既存の例外的な構造を整理せずに導入すると、違反が多く出る。
- テストコード生成とは別の「設計制約の検証」として管理する方がよい。

**判断:** 重要なレイヤー制約が確定したら採用。最初は循環依存と明確なレイヤー違反に絞る。

公式: [ArchUnit User Guide](https://www.archunit.org/userguide/html/000_Index.html)

### 3.7 jdeps

- **種別:** JDK標準のクラス・パッケージ・JAR依存関係分析ツール
- **導入:** JDKに含まれるCLI。追加導入・サーバー不要。
- **主な対象:** クラス/JAR/パッケージ依存、JDK内部APIへの依存、モジュール依存。

**採用理由:** JDK標準で追加依存がなく、バイトコードの依存関係を一覧・可視化できる。

**限界:** 依存の存在を示すが、業務上の許容・禁止や実際の機能利用を完全には判断しない。アーキテクチャ規則の自動強制はArchUnit等の方が向く。

**判断:** 必要時に診断・依存調査に使う標準補助ツール。常時ビルドに組み込む必須ツールではない。

公式: [Oracle jdeps](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jdeps.html)

### 3.8 Maven Dependency Plugin：依存利用分析の扱い

- **確認したバージョン:** 3.11.0。
- **主なゴール:** `dependency:analyze`、`dependency:analyze-only`、`dependency:analyze-dep-mgt`、`dependency:analyze-duplicate`等。
- **主な判定:** `used and declared`、`used but undeclared`、`unused and declared`。

#### POMの宣言と実際の利用を区別する

- `<dependencyManagement>`はバージョン・スコープ等を管理する仕組みであり、それ自体で依存を追加するものではない。
- `<dependencies>`に直接宣言した依存は、ソースから直接参照していなくても依存として解決される。
- 他ライブラリから引き込まれる推移的依存も、解決された依存グラフに含まれる。
- Maven Repositoryにアーティファクトが存在することと、当該プロジェクトがそれを依存として使っていることは別。

#### 検出結果は参考情報に限定する

Maven Dependency Pluginの標準分析はバイトコードを基にするため、次のような利用を正しく判定できない場合がある。

- リフレクションでクラスをロードする。
- Guice等のDI、アノテーションスキャンで実装を登録・利用する。
- `ServiceLoader` / SPIで実装を発見する。
- XML、properties、独自設定、プラグイン定義からクラスを指定する。
- 実行モード・プロファイル・機能フラグで利用する依存が変わる。
- ソース保持アノテーションなど、コンパイル後のバイトコードだけでは見えない情報を使う。

| 検出 | 意味 | 推奨扱い |
|---|---|---|
| Declared but unused | 宣言はあるがバイトコード上の参照が見つからない | 削除候補。削除判断には利用経路の確認が必要 |
| Used but undeclared | 参照はあるが直接依存として宣言されていない | 推移的依存への偶然の依存を疑い、直接依存の宣言候補として確認 |
| Dependency Management mismatch | 解決バージョンと管理設定の不一致 | バージョン管理の確認候補 |
| Duplicate dependency | 重複宣言 | POM整理候補 |

**判断:** 依存整理の補助レポートとしては有用。ただし自動削除・自動POM修正の根拠にはしない。依存の正本はMavenのPOM・有効プロファイル・実行構成とする。

公式: [Maven Dependency Plugin analyze](https://maven.apache.org/plugins-archives/maven-dependency-plugin-3.11.0/analyze-mojo.html) / [Dependency analysis limitations](https://maven.apache.org/plugins/maven-dependency-plugin/examples/exclude-dependencies-from-dependency-analysis.html)

---

## 4. Angular 21 / TypeScript向けツール

### 4.1 Angular Compiler / TypeScript Compiler

- **種別:** コンパイル時の構文・型・テンプレート検査
- **導入:** Angular CLI / npm scripts。追加サーバー不要。
- **Angular 21の公式互換:** TypeScript `>=5.9.0 <6.0.0`、Node.js `^20.19.0 || ^22.12.0 || ^24.0.0`。
- **次期バージョン:** 2027-01-01時点でAngular 22もActive Support対象。Angular 22はTypeScript `>=6.0.0 <6.1.0`、Node.js `^22.22.3 || ^24.15.0 || ^26.0.0`が公式互換範囲。Angular 21を採用基準とする場合、無理にAngular 22向け依存へ先行更新しない。
- **主な対象:** TS型エラー、Angularテンプレート式、Input/Outputの型、Pipe、DIパラメータ、HostBinding/HostListenerなど。

**推奨設定・確認点**

- `angularCompilerOptions.strictTemplates: true`
- `strictInjectionParameters: true`
- `strictStandalone: true`（Standaloneを前提とするプロジェクトの場合）
- TypeScript `strict`系オプションを可能な範囲で有効化
- CI/解析工程では`ng build`または対応するAngular Compiler処理を実行

Angular Compilerの`strictTemplates`はテンプレートの厳密な型検査を有効にする。`strictInjectionParameters`はDIコンストラクタパラメータの型が決定できない場合にエラーを報告する。

**採用理由:** フレームワーク自身が持つ情報で検査するため、Angularテンプレートに対して最も基本的で重要な静的検査。ESLintだけでは置き換えられない。

公式: [Angular 21 Version Compatibility](https://v21.angular.dev/reference/versions) / [Angular Compiler Options](https://angular.dev/reference/configs/angular-compiler-options)

### 4.2 ESLint + typescript-eslint + angular-eslint

- **種別:** JavaScript/TypeScript/AngularのAST・型情報・テンプレートルール検査
- **導入:** npm/pnpm依存として導入。独立サーバー不要。
- **構成:** ESLint本体、typescript-eslint、angular-eslint。
- **Angularバージョン方針:** angular-eslintのメジャーバージョンをAngular/Angular CLIのメジャーバージョンに合わせる。Angular 21なら`angular-eslint@21`系を使用する。
- **typescript-eslint:** 2027-01-01時点の公式互換範囲はESLint 8.57/9/10、TypeScript `>=4.8.4 <6.1.0`。Angular 21のTypeScript 5.9は範囲内。

**主な対象**

- TypeScriptの誤りやすい記述、危険な型操作
- Promise/asyncの扱い、不要な条件・変数、禁止API
- Angularコンポーネント・ディレクティブ・Pipeの規則
- Angular HTMLテンプレートとインラインテンプレート
- AngularのSignals、ライフサイクル、アクセシビリティ関連などのルール
- `recommended-type-checked`等の型情報を利用するルール（実行時間とのトレードオフあり）

**採用理由:** 既存のフロントエンド開発に最も自然に組み込め、ファイル単位の実装品質やAngular固有規則を担う中心ツール。

**注意点**

- Type-aware lintingはTypeScript Program情報を必要とするため、通常の構文Lintより重い。全ルールを型情報必須にせず、必要なルール群だけ有効化する。
- Angularテンプレートの型検査そのものはAngular Compilerに任せる。angular-eslintのテンプレートルールと役割を分ける。
- フォーマット整形はPrettier等に任せる場合、ESLintで同じ書式ルールを重複管理しない。

**判断:** 基本採用。既存ESLint設定を維持し、Angular 21に対応するangular-eslint 21系と互換性のあるtypescript-eslintを固定する。

公式: [angular-eslint](https://github.com/angular-eslint/angular-eslint) / [typescript-eslint Dependency Versions](https://typescript-eslint.io/users/dependency-versions/) / [typescript-eslint](https://typescript-eslint.io/)

### 4.3 Knip

- **種別:** JavaScript/TypeScriptプロジェクトの未使用コード・依存関係分析
- **導入:** npm/pnpm等のプロジェクト開発依存として導入。独立サーバー不要。
- **確認したバージョン:** 6.59.0（2026-12-28公開）。ISC License。
- **実行環境:** Node.js 20.19.0以上、またはBun。
- **主な対象:** 未使用ファイル、未使用Export/型、未使用依存パッケージ、宣言漏れ依存、未使用Enum/Namespaceメンバー、重複Export、循環依存（オプション）。

#### 解析の仕組み

Knipはentry fileを起点にimport/exportをたどり、到達可能なファイルと依存関係のグラフを構築する。そのグラフから、どのentryからも到達しないファイル、他ファイルから参照されないExport、コードから参照されていない依存などを抽出する。

したがって、解析結果の正確性はentry fileの網羅性と、設定・プラグインが実際のプロジェクト構造をどの程度認識できるかに依存する。entryが不足すると、そこからしか到達しない実使用コードが未使用と誤判定される可能性がある。

#### Angularとの適合

- `@angular/cli`が`package.json`のdependenciesまたはdevDependenciesに存在するとAngularプラグインが有効になる。
- Angularプラグインは`angular.json`を設定ファイルとして自動追加し、標準Builderの構成からBuilderパッケージ、TypeScript設定、ブラウザー/サーバー等のEntry、Karmaのテストファイルなどを抽出する実装を持つ。
- そのため、Angular CLIの標準的な`build`/`serve`/`test`構成では初期設定を減らせる。
- ただし、独自Builder、独自プラグイン、コード生成、動的登録、実行モード別の起動経路まで完全に自動認識する保証はない。実プロジェクトの`angular.json`、ビルド構成、テスト・スクリプト・動的importを用いてPoCを行う。
- `knip.json`等でAngularプラグインの`config`または`entry`を独自指定する場合、既定値に追加されるのではなく置き換えになる設定があるため、上書き後のEntry網羅性を確認する。

#### 主な検出項目

| 検出項目 | 内容 |
|---|---|
| Unused files | どのEntryからも到達しないファイル |
| Unused exports | 他ファイルから参照されないExport |
| Unused exported types | 未使用のexported interface/type/enum等 |
| Unused dependencies | package.jsonに宣言されているがコード・設定から参照されない依存 |
| Unlisted dependencies | 参照しているがpackage.jsonに直接宣言されていない依存 |
| Unlisted binaries | 依存パッケージ由来のバイナリを直接宣言していないケース |
| Unused enum/namespace members | 未使用のメンバー |
| Circular dependencies | importの循環。`cycles`は明示的に有効化する |
| Duplicate exports | 重複して公開されているExport |

#### Knipで扱わない範囲

- ファイル内の未使用ローカル変数・importはKnipの主対象ではない。ESLintの`no-unused-vars`やTypeScript向けルールに任せる。
- 一般のinterface/type/objectの任意メンバーが未使用かどうかを網羅的に調べる機能はない。クラスやEnumの一部メンバー検査とは区別する。
- Angularの`@Input()` / `input()`や`@Output()` / `output()`がコンポーネント内部で利用・emitされないケースを、FallowのAngular固有ルールと同じ範囲で検出するものではない。
- リフレクション、DI、文字列参照、外部設定、プラグイン登録、動的ロードなどの実行時利用を完全には把握できない。
- SCA（既知CVE、悪性パッケージ、ライセンス義務、依存の実行時到達可能性）を代替しない。

#### 導入・実行例

```powershell
pnpm add -D knip
pnpm exec knip
```

`package.json`にスクリプトを追加してもよい。

```json
{
  "scripts": {
    "knip": "knip"
  }
}
```

初期段階では標準設定から開始し、entry/projectパターンの不足を確認してから`knip.json`等を追加する。循環依存は初期状態でエラー扱いではないため、必要なら`cycles`を有効化し、警告/エラーの扱いを決める。

JSON/SARIF等のReporterを使い、LLMには検出結果を渡せる。ただし結果だけで削除を決めず、Entryの不足、動的利用、実行構成を確認する。

**採用理由**

- 今回必要な未使用ファイル、Export、型、依存関係の分析がKnipの中心機能である。
- Angular CLI向けの公式プラグインがあり、`angular.json`を認識してEntry/設定情報を得られる。
- npm/pnpmに直接組み込める。Node.js 20.19以上で動作し、独立したサーバーや別言語ランタイムを追加しない。
- JSON/SARIFによるLLM連携が可能。
- GitHub上の利用者・周辺エコシステムがFallowより大きく、長期利用の採用基盤として相対的に有利。

**注意点**

- Knipは依存グラフの完全性に結果が左右される。最初のPoCではAngularのbuild/serve/test設定、polyfills、styles/scripts、lazy route、dynamic import、テスト、コード生成物、独自登録方式を確認する。
- 未使用依存はコード参照に基づく推定であり、CLI・設定ファイル・実行時プラグイン等の間接利用を見落とさないようにする。
- `production`/`strict`等のモードは検査対象を変える。全コードの健全性確認を目的とする最初の基準スキャンでは、意図せずdevDependenciesやテスト関連を除外しない。
- 自動削除・自動修正はベースライン確立後も対象を限定する。

**判断:** Angularのプロジェクト横断的な未使用コード・依存分析として採用する。初回は標準Angularプラグインを有効にした状態で全体スキャンを実行し、誤判定の原因となるEntryや動的利用を設定に反映する。

公式: [Knip GitHub](https://github.com/webpro-nl/knip) / [Getting Started](https://knip.dev/overview/getting-started) / [How Knip works](https://knip.dev/explanations/how-knip-works) / [Angular Plugin](https://knip.dev/reference/plugins/angular) / [Issue Types](https://knip.dev/reference/issue-types) / [Related Tooling](https://knip.dev/reference/related-tooling)

### 4.4 KnipとFallowの比較・選定理由

KnipとFallowは、いずれもTypeScript/JavaScriptプロジェクト全体の参照関係を解析し、未使用コードや依存関係を検出する。今回必要な未使用ファイル/Export/依存関係という中心領域では相当範囲が重なるため、両方を標準構成に入れる必要性は低い。一方、同じカテゴリに属することだけで同一検査とは限らず、FallowにはAngular Input/Outputやメンバー解析など、Knipにない個別ルールもある。

| 比較項目 | Knip 6.59.0 | Fallow 4.2.0 |
|---|---|---|
| 中心目的 | 未使用ファイル・Export・依存関係の検出 | Dead Codeを含むコードベース全体の広範な品質・構造分析 |
| 未使用ファイル/Export | ◎ | ◎ |
| 未使用依存/宣言漏れ | ◎ | ◎ |
| 未使用型/Enum | ◎ | ◎ |
| 未使用クラスメンバー | 一部対応 | 対応 |
| 一般のinterface/type/objectメンバー | 未対応（クラス/Enumの一部は対応） | 一部のオブジェクト引数・コンポーネント入力等を条件付きで検査。任意の型メンバー全般を網羅するものではない |
| Angular Input/Output | 専用ルールなし | Angular固有ルールあり |
| 循環依存 | `cycles`を有効化 | 対応 |
| アーキテクチャ境界 | 一般的な境界ルールの強制は中心機能ではない | 対応 |
| 重複・複雑度 | 主目的ではない | 対応 |
| CSSスタイル逸脱 | 対象外 | 対応 |
| Node要件 | Node.js 20.19以上、またはBun | npmランチャーはNode.js 22以上。Standalone実行方法もある |
| 管理方法 | npm/pnpm等 | npm/pnpm等、Standalone等 |
| ライセンス | ISC | MIT |
| 調査時点のGitHub Stars / Forks | 約12.9k / 661 | 約5.6k / 234 |
| 開発状況 | v6.59.0を公開。更新・利用者・プラグインエコシステムが比較的大きい | v4.2.0を公開。更新頻度は高く機能追加も活発 |
| 保守体制の確認 | 活発なリポジトリ・貢献窓口は確認できる。公式にmaintainer人数を保証する情報は確認できず | `GOVERNANCE.md`で現時点のMaintainerが1名と明記。リリース鍵・npm公開権限等も同Maintainerに集中 |

※GitHub Stars/Forksは調査時点の概数であり、品質や実利用社数を直接示すものではない。Knipのmaintainer人数も公開情報だけで断定せず、Fallowについては公式GOVERNANCE.mdに記載された単一Maintainer体制をリスク情報として扱う。

#### Fallowの優位点

- Angular Input/Outputの未使用を検出できる。
- 未使用クラスメンバーや、より広いDead Code解析を提供する。
- 循環依存に加え、アーキテクチャ境界、重複、複雑度などを同じCLIで検査できる。
- Rustベースの解析エンジンによる高速性を訴求している。
- `fallow dead-code`など、必要なサブコマンドに絞って利用することも可能であり、多機能であることが直ちに実行負荷になるわけではない。

#### Knipを選ぶ理由

- 今回の必須対象である未使用ファイル・Export・依存パッケージの分析に機能が集中している。
- Angular公式プラグインがあり、既存のnpm/pnpm・Angular CLI環境に自然に導入できる。
- Node.js 20.19以上で動作し、Fallowのnpmランチャーより実行要件が低い。
- GitHub Stars/Forksと組み込みプラグインのエコシステムで相対的に大きい。npmダウンロード数はCIやキャッシュ等の影響を受けるため、採用規模の単独指標にはしない。
- Fallowの独自機能（Input/Output、複雑度、重複、境界等）は有用だが、現時点で必須要件にしていない。
- Fallowは非常に活発だが、公式GOVERNANCE.mdで単一Maintainerへの権限集中を明示している。長期利用時の事業継続リスクを相対的に重く見る。

#### 選定の結論

**Knipを採用し、Fallowは採用しない。** これは「同じ方向性の機能が少しでもあるから片方を排除する」という判断ではない。今回必須とする未使用ファイル・Export・依存関係分析に対してKnipで必要範囲を満たせると判断し、Fallow固有の追加分析を現時点では必要要件としないためである。両方を常用すると、共通の未使用コード/依存チェックに対する設定・例外・ベースライン・結果整形を二重に維持することになる。独自ルールの追加検出価値が明確になっていない段階で、その管理負担を増やさない。

将来、Angular Input/Outputの未使用検出、任意オブジェクトメンバーの未使用検出、統合的な複雑度・重複・境界分析を追加ツールなしでまとめたいという要件が優先される場合は、Knipに機能を積み増すのではなく、Fallowへの置き換えを再評価する。両方を同時に常用する方針は採らない。

公式: [Knip](https://github.com/webpro-nl/knip) / [Knip Getting Started](https://knip.dev/overview/getting-started) / [Knip Angular Plugin](https://knip.dev/reference/plugins/angular) / [Fallow](https://github.com/fallow-rs/fallow) / [Fallow Changelog](https://fallow.tools/changelog) / [Fallow Governance](https://github.com/fallow-rs/fallow/blob/main/GOVERNANCE.md)

### 4.5 Stylelint

- **種別:** CSS/SCSS等のスタイルシート静的解析
- **確認したバージョン:** 18.3.0。
- **主な対象:** 不正なCSS、誤記、重複セレクター、危険・非推奨の値、CSS規約、SCSS等。
- **導入:** npm/pnpm。独立サーバー不要。

**判断:** CSS/SCSSを独自ルールで厳密に管理する場合に追加。今回の採用案であるKnipはCSSスタイル解析を担当しないため、Stylelintとは役割が異なる。将来Fallowを再評価する場合は、Fallowのスタイリングルールと同一条件になる部分だけを個別に整理する。

公式: [Stylelint](https://stylelint.io/) / [npm](https://www.npmjs.com/package/stylelint)

---

## 5. 言語横断・統合型の解析

### 5.1 SonarQube Community Build

- **種別:** 独立サーバー型の静的コード解析・品質管理
- **無償版:** SonarQube Community Build
- **調査時点の最新:** 26.12.0.136340（2026-12-08リリース）。
- **対象:** Java、JavaScript、TypeScript、CSS、HTML等を含む22言語・フレームワーク。
- **導入形態:** Docker/Helm等でサーバーを起動し、SonarScannerから解析結果を送る。長期利用では外部DBを利用する。

**主な役割**

- バグ、コードスメル、基本的な脆弱性、Security Hotspotsの検出
- 品質指標、技術的負債、重複コード、解析履歴の管理
- Web UIでのIssue検索・分類・品質ゲート
- SARIF等による外部解析結果との統合

**Java/Angularとの適合**

- Java 21を含むJava 25までが公式サポート対象。
- TypeScript 7まで、ECMAScript 2026までを公式サポート対象とする現行資料がある。Angular 21/TypeScript 5.9は範囲内。
- Javaは複数ファイルのプロジェクトでコンパイル済みclassが必要。
- Angular固有のテンプレート型検査はAngular Compiler/ angular-eslintを維持する。SonarQubeをAngular Compilerの代替にしない。

**導入理由**

- JavaとTypeScriptを一つの品質管理環境に集約できる。
- 問題の履歴、重要度、品質指標を継続管理しやすい。
- LLMがMCP経由で既存のIssueやルールを参照できる。
- 各CLIの出力を独自に集約するより、Web画面・履歴・品質ゲートが必要な場合に便利。

**導入を別枠にする理由**

- SpotBugs/PMD/ESLint/Semgrep等と検出領域が一部重なる。重複はツール単位でなく、具体的なルール・検査条件単位で判断する。
- SonarQubeサーバー、永続ストレージ、DB、アップグレード管理が必要。
- 単純なCLI追加で完結しない。
- Community Buildには有料版の全機能（高度なブランチ/PR分析、Advanced Security、依存リスク等）が含まれない。

**ライセンス上の注意**

Community Buildは無償で利用できるが、「すべてが通常のOSI認定OSS」という意味ではない。2024-11-29以降、Community Build本体のアナライザー以外の部分はLGPLv3、同梱アナライザーはSonar Source-Available License（SSAL）対象である。SSALはSource-Availableであり、通常のOSSライセンスとは異なる。

SSAL v1.0.1の定義では、Programが提供するデータを、Programに含まれないAI技術に取り込ませ、解釈・分析・学習・操作させること等をNon-competitive Purposeから除外する広い文言がある。そのため、Community Buildの解析結果を独自APIやログ取得で直接LLMへ渡す方式は、明示的な許可根拠が十分に確認できない。ここで問題にしているのはREST APIで取得する行為そのものではなく、その結果データをAI技術に取り込ませて解釈・分析させる利用である。

一方、SonarSource公式MCP ServerのREADMEは、同ドキュメントに従ったMCP利用をSSAL上のNon-Competitive Purposeとして許可すると明記している。Community Build 25.1以降に対応する。したがって、LLMに解析結果を参照させる場合は公式MCP Serverを使用する方針とする。なお、公開されているSonarSourceのSSALページはv1.0.1を掲載する一方、MCP ServerのREADMEはMCP Server自体をSSAL v1.0として表記している。配布物に含まれるLICENSEと利用時点の公式文書を保存し、異なるバージョン表記を勝手に同一視しない。

ただし、次の点は混同しない。

1. SonarSourceのPrimary Customer Agreementは、Community Build等の無償ダウンロードを同契約のProducts対象外としている。
2. AUPは同契約等に組み込まれる規約であり、Community Build単独利用に同じ条件が自動適用されるとは確認できない。
3. 公式MCP READMEはMCP利用のSSAL上の許可を示す一方、Results Dataの利用を社内ソフトウェア開発目的に限定するServer Terms等も参照している。無償版と有償Server契約の適用関係には公開文書上の説明不足が残る。
4. 公式AUPには一般的なAIコーディング支援ツールとAlertsを組み合わせた社内開発を認める記述があるが、Community BuildはPrimary Customer AgreementのProducts対象外と明記されているため、そのAUP例外をCommunity Build単独利用に当然適用できるとは扱わない。
5. LLMが作成した要約を別セッションに引き継ぐことを個別に禁止する条文は確認できていない。同じ社内開発目的の要約・修正支援は公式MCPの想定と整合する解釈が合理的だが、明示的な個別保証ではない。
6. LLM学習への転用、SonarQube競合サービスの開発、解析結果を利用したSonarQube代替サービス構築等は許可対象として扱わない。

**今回の採用判断:** 独立環境を許容し、Java/Angular双方の結果を一元管理したい場合は条件付きで採用候補。LLMとの連携は公式MCP Server・社内開発目的・読み取り専用を基本とする。契約上の確実性が必要な場合は、SonarSourceに「Community Build + 公式MCP + LLMによる要約 + 要約を別LLMセッションへ引継ぎ + 社内コード修正」の一連の利用を文書で確認する。

#### SonarScannerの導入方法

JavaプロジェクトではSonarScanner for Mavenが標準的。Mavenのコンパイル結果を利用し、`mvn ...:sonar`で解析する。

同一リポジトリのJava/Angular構成では、Maven Scannerの`sonar.maven.scanAll=true`で、Mavenが特定するJavaソースに加え、ルート・サブディレクトリ・モジュールにある対象の非JVMファイルを解析範囲に含められる。ただし、`sonar.sources`または`sonar.tests`を上書きすると`scanAll`が無効になる。フロントエンドが別リポジトリの場合はNPM Scanner/CLI等で別解析する。

例：

```xml
<properties>
    <sonar.maven.scanAll>true</sonar.maven.scanAll>
</properties>
```

```powershell
mvn clean verify
mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar
```

実際の対象ファイル、テストファイル、生成物、`node_modules`、`dist`等の除外は解析ログとSonarQube上で確認する。

#### サーバー構成

- 試用時はDockerと組み込みH2で動かせる。
- H2はテスト用。継続利用ではPostgreSQL等の外部DBを使う。
- ZIP方式は現行リリースで非推奨化が進んでいるため、Docker/コンテナを優先する。
- SonarQubeサーバーのメモリ・DB・データ永続化・アップグレードを管理する必要がある。

#### LLM連携

公式MCP ServerはSonarQubeのAPIを呼び出し、Issue、ルール、Quality Gate、Measures、重複等をLLMに提供するアダプターである。MCP自体は解析エンジンではなく、通常のScannerで解析・登録した結果をエージェントに参照させる。

最小の参照用途では、`issues`、`rules`、`measures`、`quality-gates`、`duplications`等に絞り、`SONARQUBE_READ_ONLY=true`を使用する。Community Build 26.8以降はSecurity HotspotsがIssuesに統合されているため、旧`security-hotspots`ツールセットを前提にしない。`projects`ツールセットは自動的に有効となる。

公式MCP ServerはJava 21以上で実行できる単独JARも提供しており、MCP用にDockerを追加する必要はない。SonarQube Server接続ではUSERタイプのトークンを使用する。Scanner用解析トークンとMCP用読み取りユーザートークンは分離する。匿名テレメトリーを停止する場合は`TELEMETRY_DISABLED=true`を設定する。

**判断:** SonarQubeを使う場合、最初からコード片直接解析や書き込み操作をLLMに開放せず、全コード解析後のIssue参照だけに限定する。

公式資料: [Community Build Download](https://www.sonarsource.com/products/sonarqube/downloads/) / [License](https://www.sonarsource.com/license/) / [SSAL](https://www.sonarsource.com/license/ssal/) / [Primary Customer Agreement](https://www.sonarsource.com/legal/primary-agreement/) / [Acceptable Use Policy](https://www.sonarsource.com/legal/aup/) / [Community Build Java](https://docs.sonarsource.com/sonarqube-community-build/analyzing-source-code/languages/java) / [JavaScript/TypeScript/CSS](https://docs.sonarsource.com/sonarqube-community-build/analyzing-source-code/languages/javascript-typescript-css) / [Maven Scanner](https://docs.sonarsource.com/sonarqube-community-build/analyzing-source-code/scanners/sonarscanner-for-maven) / [Database](https://docs.sonarsource.com/sonarqube-community-build/server-installation/installing-the-database) / [Official MCP Server](https://github.com/SonarSource/sonarqube-mcp-server) / [MCP Documentation](https://docs.sonarsource.com/sonarqube-mcp-server)

### 5.2 Semgrep Community Edition（CE）

- **種別:** 言語横断のパターンベースSAST
- **対象言語:** Java、JavaScript、TypeScript等を含む30以上の言語（言語ごとにサポート成熟度は異なる）。
- **導入:** Python CLI。`uv tool`、`pipx`、`pip`等で導入できる。独立サーバー・DB不要。
- **ライセンス:** CEエンジンはLGPL-2.1。Semgrep管理ルールはSemgrep Rules License v1.0、第三者ルールは元リポジトリのライセンスを引き継ぐ。

#### 「単一関数」の制約は何を意味するか

Semgrep CEが単一関数に限定されるという説明は、リポジトリの全ファイルをスキャンできないという意味ではない。

公式資料では、CEはリポジトリ規模を問わずSASTスキャンできる。一方、解析深度は次のように制限される。

| 解析 | CE | 商用Semgrep Code |
|---|---|---|
| プロジェクト全ファイルに対するルール適用 | 可能 | 可能 |
| コードパターン・ASTマッチ | 可能 | 可能 |
| 単一ファイル内の複数関数をまたぐ定数伝播 | 可能 | 可能 |
| Taint Analysis | 単一関数内 | 関数・ファイル横断 |
| 関数をまたぐSource-to-sink | 原則不可 | 対応 |
| ファイルをまたぐデータフロー | 不可 | 対応 |

つまり、`Runtime.exec`、`eval`、危険なAPI、禁止関数、特定のSQL構築パターンなどを全ソースから探す用途には十分使える。入力値をController→Service→DAOと複数メソッド・複数ファイルを経由させた後、危険なSinkに到達するかを追跡する高度なSASTには不足する。Semgrep自身も、セキュリティ用途ではCEが多くのtrue positiveを見逃し得ると注意している。したがって、CEを「脆弱性を網羅的に保証するSAST」とは扱わず、ルールで表現できるコードパターンの全体検査と位置付ける。

#### 今回の用途への適合性

- 全コードに同じルール群を適用し、決めたタイミングで一括検査する用途には適合する。
- 解析対象範囲は、ルールの適用対象・ignore設定・言語サポートで決まる。単一関数制約はスキャン対象ファイル数の制限ではない。
- CEはセキュリティ上のパターン検査であり、ESLint/PMD/Knipの一般コード品質・未使用コード分析を代替しない。
- CE単体には検出結果のトリアージ状態管理・ダッシュボード・期間レポート機能がない。JSON/SARIFを出力し、既存のLLM開発基盤や成果物管理側で履歴・重複・既存/新規を管理する必要がある。
- 複数関数をまたぐデータフローを必須要件にする場合、CEを単独のセキュリティ保証手段にしてはいけない。

**判断:** 全コード一括検査の追加候補として残す。主目的が危険なAPI・禁止パターン・実装規約の検査であれば採用可能。高度なSource-to-sink追跡が要件になるならCEだけでは不足する。

#### ルールのライセンス

| ルールの出所 | ライセンス/利用条件 | 社内製品開発での扱い |
|---|---|---|
| Semgrep CEエンジン | LGPL-2.1 | 商用製品の社内開発で利用可能 |
| Semgrep管理のCommunity/Pro Rules | Semgrep Rules License v1.0 | 自社内の内部業務目的で利用可能。ルールの再配布・サービス提供は不可 |
| Registry内の第三者ルール | 元リポジトリのライセンス | ルールごとに確認 |
| 自社作成ルール | 自社で定める | 自社管理可能 |

Semgrep公式のCE導入ガイドは、厳密にOSS構成とするにはOSSライセンスのルールまたは自作ルールを使い、各ルールの`metadata.license`を確認するよう案内している。一方、公式Licensingページは、Semgrepが管理する`semgrep-rules`リポジトリのCommunity/ProルールをSemgrep Rules License v1.0（社内業務利用限定）とし、第三者リポジトリのルールは元ライセンスを引き継ぐと説明している。CEの説明ページにはRegistryのルールを「open source licenses」とまとめる記述もあるため、名称がCommunityかどうかだけで判定しない。採用するルールファイル単位で`metadata.license`と上流のライセンスを確認し、ライセンス不明のルールは除外する。Semgrep管理ルールは社内利用を許すが、OSI認定OSSと同一ではない。製品にルールを同梱する、顧客向けSASTサービスとして再提供する等は別途ライセンス確認が必要。

#### 実行環境・オフライン利用

- Python 3.10以上が必要。
- `uv tool install semgrep`または`pipx install semgrep`でCLIを隔離して導入できる。
- Windowsは公式上ベータ扱い。Windows開発端末では実際のJava/TypeScriptコードを使ってPoCを行い、安定した定期CIが必要ならLinuxランナーも比較する。
- ローカルYAMLルールだけなら外部Registryへの接続は不要。
- Registryルールを取得するタイミングだけネット接続を許可し、ルールをGit等で固定管理する運用が可能。
- ローカルルールだけの場合はメトリクス送信されない。明示的に`--metrics=off`を付ける運用を推奨する。

例：

```powershell
uv tool install semgrep
semgrep --version

semgrep scan `
  --config .\semgrep-rules `
  --metrics=off `
  --json `
  --json-output .\artifacts\semgrep.json
```

**判断:** 標準の必須ツールではなく、共通セキュリティルールを全コードに適用する追加レイヤーとして採用検討。まずJava/TypeScriptのルールセットを小さく定義し、実際の検出価値と誤検知、関数間追跡の不足を評価する。

公式資料: [Semgrep CE in CI](https://docs.semgrep.dev/deployment/oss-deployment) / [Semgrep 1.190.0 on PyPI](https://pypi.org/project/semgrep/1.190.0/) / [CE vs AppSec Platform](https://docs.semgrep.dev/semgrep-pro-vs-oss) / [Prerequisites](https://docs.semgrep.dev/prerequisites) / [Customizing CE](https://docs.semgrep.dev/customize-semgrep-ce) / [Metrics](https://docs.semgrep.dev/metrics) / [Semgrep Licensing](https://docs.semgrep.dev/licensing) / [Rules License](https://semgrep.dev/legal/rules-license/)

### 5.3 jQAssistant

- **種別:** Javaプロジェクトの構造をグラフ化し、Cypherで独自ルールを検証するツール。
- **ライセンス:** GPLv3。
- **導入:** CLI配布物またはMaven Plugin。Neo4jベースのグラフストアを使う。外部DBサーバーを常時必要とする構成だけではなく、プロジェクト内ストアを使う実行方法もある。
- **主な対象:** モジュール・パッケージ依存、API/実装分離、循環依存、命名・レイヤー・アーキテクチャ規約、XML/Maven等の構造情報。

**導入を後回しにする理由**

- ArchUnit等の軽量な構造ルール検査よりも、グラフ分析基盤・Cypherルールの学習・運用負荷が大きい。
- Cypherとグラフモデルでルールを維持する必要がある。
- 現段階では明確な要件がなければ過剰になりやすい。

**判断:** ArchUnitで表現できない複雑な依存・構造ルールを横断分析する必要が出た場合に検討。

公式: [jQAssistant User Manual](https://jqassistant.github.io/jqassistant/current/) / [Releases](https://github.com/jqassistant/jqassistant/releases)

---

## 6. ツール間の相関・重複と役割分担

本節では、解析目的を分けてJava領域・Angular領域の主担当と補完関係を示す。ここでいう「主担当」は領域全体を独占する意味ではない。複数ツールが同じ大分類（例：セキュリティ、コード品質）を扱っても、検査するルール・解析方法・検出できる経路が異なるなら併用価値がある。

### 6.1 解析領域の整理

| ID | 解析目的 | 具体的な検査内容 | 主な位置付け |
|---|---|---|---|
| A | 一般品質・不具合 | 構文・型・Null、API誤用、危険な条件式、リソース管理、コードスメル | コンパイラ、Lint、バイトコード解析 |
| B | セキュリティ | 危険API、SQL/コマンド/HTML等の不適切な扱い、入力値処理、秘密情報、脆弱なコードパターン | SAST・セキュリティルール |
| C | 不要コード・依存最適化 | 未使用ファイル、Export、型、メンバー、依存パッケージ、宣言漏れ依存 | プロジェクト参照グラフ・依存解析 |
| D | 構造・アーキテクチャ | 循環依存、パッケージ/レイヤー境界、禁止依存、モジュール構造 | 依存グラフ・バイトコード構造・設計規則 |
| E | 複雑度・重複・保守性 | 複雑度、重複コード、長大メソッド、保守性指標 | AST・メトリクス・コードクローン |
| F | 統合管理 | 品質履歴、重要度、Issue管理、品質ゲート、横断ダッシュボード | 独立した品質管理環境 |

### 6.2 Java領域の役割分担（Java 21 / Maven）

| 解析目的 | 主に使うツール | 補完・追加ツール | 管理・実行方式 |
|---|---|---|---|
| A. 一般品質・コンパイル時不具合 | Error Prone、javac | SonarQubeのJavaルール | Maven Compiler Plugin / javac |
| A. バイトコードのバグパターン | SpotBugs | Find Security Bugs、SonarQubeの関連ルール | Maven Plugin |
| A/E. ソース品質・複雑度・重複 | PMD / CPD | SonarQubeの関連ルール | Maven Plugin / CLI |
| B. 危険な実装パターン | Semgrep CE | SpotBugs/Find Security Bugs、SonarQube | Python CLI（uv / pipx） |
| C. 未使用依存・宣言漏れ候補 | Maven Dependency Plugin | POM、dependency:tree、実行プロファイル確認 | Maven Plugin |
| D. クラス・JAR・パッケージ依存 | jdeps | ArchUnit / jQAssistant | JDK標準CLI |
| D. レイヤー・パッケージ規則 | ArchUnit | jQAssistant、SonarQubeの一部構造指標 | JUnit + Maven |
| F. 履歴・品質集約 | SonarQube Community Build | 各CLIのレポート | 独立Server + DB + SonarScanner + 公式MCP |

補足：

- Error Prone、SpotBugs、PMDは一般品質を異なる解析段階・情報から検査する。カテゴリが重なるだけでは除外しない。
- SpotBugsとFind Security Bugs、SonarQubeのセキュリティルールは検出内容が近い場合がある。実際に同じ脆弱性条件を同じ範囲で検出するルールのみを個別に整理する。
- Maven Dependency Pluginの未使用/宣言漏れ判定はバイトコード解析に基づく推定であり、Guice等のDI、リフレクション、SPI、設定ファイル、実行モード別の利用を確認する参考情報とする。
- ArchUnitは構造ルールをJUnitの実行枠で検査する。業務機能のテストではない。

### 6.3 Angular / TypeScript領域の役割分担（Angular 21）

| 解析目的 | 主に使うツール | 補完・追加ツール | 管理・実行方式 |
|---|---|---|---|
| A. 構文・型・テンプレート | Angular Compiler / TypeScript Compiler | SonarQubeの一般TS解析 | Angular CLI / npm・pnpm |
| A. 局所コード品質・Angular規則 | ESLint + typescript-eslint + angular-eslint | SonarQube、必要ならBiome/oxlint | npm / pnpm |
| B. 危険な実装パターン | Semgrep CE | ESLintセキュリティルール、SonarQube | Python CLI（uv / pipx） |
| C. 未使用ファイル・Export・型・依存 | Knip | ESLintの未使用ローカル変数ルール | npm / pnpm |
| C. 未使用ローカル変数・import | ESLint / typescript-eslint | Angular Compiler | npm / pnpm |
| D. 循環import | Knip（`cycles`を有効化） | ESLint import-cycleルール等 | npm / pnpm |
| D. 厳密なレイヤー・境界規則 | 将来評価（dependency-cruiser、Sheriff等） | SonarQubeの一部分析 | npm / pnpm |
| E. 重複・複雑度・保守性 | SonarQube Community Build | ESLint/専用ツールの個別ルール | 独立Server + Scanner |
| F. 履歴・品質集約 | SonarQube Community Build | 各CLIのレポート | 独立Server + DB + Scanner + 公式MCP |

補足：

- Angular Compilerはテンプレート式やDI等の型・コンパイル検査を担当し、ESLintで代替しない。
- ESLintはファイル内の未使用import/変数等を担当する。Knipは複数ファイルにまたがる未使用Export・ファイル・依存を担当する。
- Knipは循環依存も検出できるが、`cycles`はオプションとして有効化する。
- KnipはAngularプラグインで`angular.json`を認識するが、独自Builderや動的登録を完全に推定できるとは限らない。
- FallowはAngular Input/Outputなどの追加検査に強みがあるが、Knipとの比較の結果、現時点では採用しない。

### 6.4 言語横断ツールの性格と境界

| ツール | 主目的 | 検査範囲 | 他ツールとの関係 |
|---|---|---|---|
| SonarQube Community Build | 一般品質・不具合を中心にセキュリティ、重複、保守性等を統合分析 | Java/TypeScript等のプロジェクト全体 | SpotBugs、PMD、ESLint、Semgrep等と一部の検出カテゴリが重なる。統合履歴・品質ゲートは独自価値 |
| Semgrep CE | セキュリティを中心としたパターンベースSAST | Java/TypeScript等の全対象ファイルにルール適用。taint解析は単一関数内 | SonarQubeや言語別ルールとカテゴリは重なるが、独自ルール・パターンの追加検査として補完 |
| Knip | 未使用コード・依存関係の整理 | Angular/TypeScriptのEntryから参照グラフを構築 | ESLintのファイル内未使用変数検査とは異なる。Fallowとは未使用ファイル/Export/依存関係などの中心領域が重なる。今回はKnipで必要範囲を満たし、Fallow固有の追加機能を必要要件としないためKnipを選択 |
| Fallow | 未使用コードを含む広範なコードベース分析 | JS/TS全体、Angular固有ルール、重複、複雑度、境界等 | Knipより広いが、今回の必須範囲ではKnipで足りると判断 |

### 6.5 重複チェックを除外する基準

「同じ領域を扱う」ことと「同じ検査を行う」ことを分ける。

| 状況 | 方針 |
|---|---|
| 同じ大分類（例：セキュリティ）だが、ルールや検出条件が異なる | 両方を利用してよい |
| 同じコード箇所を検査するが、AST・バイトコード・型情報など根拠が異なる | 追加検出価値があれば残す |
| 同一の禁止API・同一条件・同一範囲を、実質同じルールで二重検査する | どちらかに寄せ、重複を除外 |
| 同一問題を異なるツールが検出した | 検出元を消さず、LLM向け結果で同一事象としてグルーピング |
| 一方のルールが他方の検出を包含する | 精度・誤検知・実行コストを比較し、価値の低い重複ルールを調整 |

「重複」はツール単位ではなく、**ルール・検査条件単位**で判断する。例えばSonarQubeとSemgrep CEはどちらもセキュリティを検査するが、全体をどちらかに統一する必要はない。実際のルールを比較し、同一のチェックだけを整理する。

LLMに渡す際は、重複を完全に消して証拠を失うのではなく、同一事象のグループに複数の検出元を記録する。これにより独立した検出根拠を残しつつ、LLMが同じ問題を何件も別々に修正しようとすることを防ぐ。

---

## 7. 導入するもの・後回しにするもの・対象外

### 7.1 初期導入するもの

| 対象 | 導入 | 理由 |
|---|---|---|
| Java Error Prone | 導入 | コンパイル工程に直結し、LLMの変更を早期に検査できる |
| Java SpotBugs | 導入 | バイトコード解析でソースLintを補完 |
| Java PMD/CPD | 導入 | コード品質・複雑度・重複の基礎検査 |
| Angular strictTemplates / strictInjectionParameters | 導入・設定確認 | Angular標準の型検査を最大限利用 |
| Angular ESLint一式 | 導入・既存設定整理 | ファイル単位・テンプレート固有の基本検査 |
| Angular Knip | PoC後に採用 | プロジェクト横断の未使用ファイル/Export/依存/循環を検出 |

### 7.2 後回し・条件付き

| 対象 | 後回しにする理由 | 導入条件 |
|---|---|---|
| SonarQube Community Build | サーバー・DBの運用が増える。専門CLIと一部検出カテゴリが重なる | 中央集約、履歴、品質ゲートが必要。ライセンスと公式MCP利用条件を確認 |
| Semgrep CE | CEでは複数関数・ファイル横断taintを行えない | 危険API・禁止パターン等の横断ルールを全ソースに適用する価値が実証された場合 |
| Fallow | Knipで今回の必須範囲を満たす。Fallow固有のAngular Input/Output等は現時点で必須でない | Angular固有のメンバー検査や、Dead Code以外の複雑度・重複・境界等を一つのCLIで扱う要件が優先された場合 |
| ArchUnit | アーキテクチャ規則の定義が必要 | レイヤー・パッケージ境界が合意済みになった場合 |
| NullAway | Null許容性の注釈・規約整備が必要 | Null安全性を継続的な品質ゲートにする場合 |
| Checkstyle | 書式・規約の重複が生じやすい | Java規約を明文化し機械的に統一したい場合 |
| Stylelint | CSS規約の管理が別途必要 | CSS/SCSSのルールを細かく管理する必要がある場合 |
| jQAssistant | グラフ分析基盤・Cypherルールの維持コスト | ArchUnit等では表現しにくい複雑な構造分析が必要な場合 |
| Maven Dependency Pluginの自動ゲート | Reflection/DI等で誤判定する | 警告を参考情報として集め、抑制・例外が整理できた場合 |

### 7.3 今回の標準構成では対象外

- **商用専用製品:** JArchitect等。無償OSS中心の採用条件から除外。
- **SonarQubeの有償エディション機能:** Advanced Security、商用SCA、上位エディションの高度な分析機能等は今回の無償版対象外。
- **Semgrep AppSec Platform / Semgrep Code / Supply Chainのプロプライエタリ機能:** Semgrep CEのみを対象とする。
- **Mutation Testing:** テストコードの検出能力を評価する別領域。Fallowにも機能があるが、今回の静的コード解析の採用評価から分離。
- **実行時テスト・画面テスト・負荷テスト:** 静的解析の対象外。別のテスト戦略で扱う。
- **SCA/OSS脆弱性・ライセンス管理の本格基盤:** ソースコードの静的解析と分けて別途検討。Maven Dependency PluginやKnipの依存利用解析をSCAと呼ばない。

---

## 8. LLM駆動開発への組み込み方

### 8.1 基本方針

LLMに解析ツールの結果を自由に解釈させるだけではなく、解析実行と判定ルールは静的に固定し、LLMには問題の分類・影響判断・修正方針・修正案を担当させる。

- 解析ツールは決められたバージョン・ルール・設定で実行する。
- 初期段階は全コードを対象に解析し、既存問題のベースラインを作る。
- 以降は新規問題・変更ファイル・対象機能を中心に差分評価する。
- LLMは検出結果を説明し、修正の必要性・優先順位を提案する。
- LLMによる修正後は、同じ解析条件で再実行する。
- 自動修正は機械的に安全なルールだけに限定し、構造・設計・業務判断を伴う修正はレビュー対象とする。

### 8.2 標準実行フロー

1. **実装前:** 既存の静的解析ベースラインと該当するアーキテクチャ規則を取得。
2. **LLM実装:** コード変更。
3. **ビルド・型検査:** Javaコンパイル/Error Prone、Angular Compiler/strictTemplates。
4. **一般静的解析:** SpotBugs、PMD、ESLint、Knip。
5. **必要な追加解析:** Semgrep CE、SonarQube等。
6. **結果の正規化:** ツール名、ルールID、重要度、ファイル、行番号、メッセージ、既存/新規を整理。
7. **LLM判定:** 誤検知候補、影響、修正要否、修正方針を整理。
8. **修正・再解析:** 解析結果が改善したか確認。
9. **成果物保存:** 解析設定、ツールバージョン、ルールセット、結果、抑制理由を保存。

### 8.3 LLMに渡す共通検出結果の推奨項目

各ツールの独自形式をそのまま全ての後続工程へ流すのではなく、必要最小限の共通項目に正規化する。

| 項目 | 意味 |
|---|---|
| `tool` | 解析ツール名・バージョン |
| `rule_id` | ルールID |
| `severity` | 重要度。元ツール値も保持 |
| `file` / `line` | 対象ファイル・行 |
| `message` | 検出理由 |
| `evidence` | 該当コード・最小限の証拠 |
| `scope` | 解析方式・対象範囲 |
| `baseline_status` | 既存問題か新規問題か |
| `suppression` | 抑制有無と理由 |
| `tool_fingerprint` | 同一問題を再識別するためのキー |

LLM向けの結果は、元の生レポートと共通形式の両方を保存する。正規化処理で元のルールIDや位置情報を失わない。

### 8.4 誤検知と既存問題の管理

- 既存コードの全警告を一度に修正対象にしない。
- 初回スキャンでベースラインを保存し、新規追加分を優先する。
- 誤検知はルール単位・パターン単位で理由を残して抑制する。
- LLMが「問題なし」と分類しただけで静的解析警告を消さない。
- 自動削除・自動抑制は原則行わず、根拠と変更を追跡可能にする。
- 重要度はツール間で単純比較せず、プロジェクト側の統一基準にマッピングする。

---

## 9. 依存関係管理と静的解析の境界

依存関係を扱う検査は、ソースコードの静的解析と近いが、目的を分ける。

| 領域 | 何を知るか | 主なツール | 注意 |
|---|---|---|---|
| 宣言依存 | POM/package.jsonに何を宣言したか | Maven、npm/pnpm | 宣言の有無だけでは実際のコード利用は分からない |
| 解決依存 | 実際にどのバージョン・推移依存が解決されたか | Maven dependency:tree、npm/pnpm lockfile | 実行モード・プロファイルにより変わる |
| コード参照 | import/bytecodeから参照しているか | Maven Dependency Plugin（Java）、Knip（Angular/TS） | 動的ロード・DI等に弱い。言語ごとに解析方式が異なる |
| 脆弱性・悪性パッケージ | 既知CVEや不正パッケージがあるか | SCA専用ツール | 静的コード解析とは別 |
| ライセンス | 依存OSSのライセンス義務 | SCA/SBOMツール | コード参照の有無とは別 |
| 実行時到達可能性 | 脆弱な依存機能が実行経路に入るか | 高度なSCA | 静的依存ツリーだけでは証明できない |

今回の基本構成では、JavaはMaven Dependency Plugin、Angular/TypeScriptはKnipによる「未使用依存候補」の抽出までを扱う。FallowはKnipとの比較対象であり、同時導入しない。本格的な脆弱性・ライセンス・SBOM管理は別の導入テーマとする。

---

## 10. 導入ロードマップ

### Phase 1：既存標準機能の確認・有効化

- Java: Java 21コンパイル、Mavenのビルド条件を固定。
- Angular: `strictTemplates`、`strictInjectionParameters`、TypeScript strict設定を確認。
- ESLint: ESLint/TypeScript/Angularテンプレートのルールと実行範囲を整理。
- 成果物: 現状の警告一覧、実行時間、誤検知、既存問題ベースライン。

### Phase 2：Javaの静的解析を追加

- Error Proneをコンパイルに組み込む。
- SpotBugsをMavenに追加。
- PMD/CPDを追加し、使用するルールを絞る。
- 既存警告はベースライン化し、新規問題を優先する。

### Phase 3：Angularのプロジェクト横断解析

- Knipをnpm/pnpmの開発依存として導入。
- Angularプラグインが有効になること、`angular.json`から実際のEntry/設定参照を把握できていることを確認。
- build/serve/test、lazy route、polyfills、styles/scripts、dynamic import、DI登録、プラグイン登録、設定参照を確認。
- 未使用ファイル/Export/型/依存、宣言漏れ、必要に応じて循環依存（`cycles`）の誤検知率を調べる。
- `cycles`は必要性を確認して有効化する。
- ESLintの未使用ローカル変数ルールとKnipの未使用Export/ファイル検査を区別する。
- FallowはKnipと同時採用せず、Angular固有のInput/Output検査などが必須になった場合に置き換え候補として再評価する。

### Phase 4：横断セキュリティ検査

- Semgrep CEのルールセットを小さく開始。
- Java/TypeScriptで共通化できる危険API・禁止パターンを定義。
- ルールライセンスを確認し、Registry取得は更新時に限定。
- 関数間・ファイル間のTaint Analysisが必須かを評価する。必須ならCEで満たせないと判断し、別の方法を検討する。

### Phase 5：統合分析の必要性を評価

- 解析履歴、Web画面、共通品質ゲート、チーム可視化が必要ならSonarQube Community BuildをPoC。
- ServerとDBの運用負荷を測定。
- Community BuildのSSALと公式MCP利用条件を確認。
- LLM連携は公式MCP、読み取り専用、社内開発目的に限定。

### Phase 6：設計規則・高度分析を追加

- ArchUnitでレイヤー/循環依存を固定。
- NullAwayをNull許容性ルールが整った範囲から導入。
- Checkstyle/Stylelintは明確な規約要件がある場合に追加。
- ArchUnitで不足する構造分析があればjQAssistantを検討。

---

## 11. 採用判断一覧

| 項目 | 初期判断 | 導入方式 | 主な判断根拠 |
|---|---|---|---|
| Error Prone | **採用** | Mavenコンパイル | Java 21対応、コンパイル時の問題検出 |
| SpotBugs | **採用** | Maven Plugin | バイトコード解析で補完 |
| PMD/CPD | **採用** | Maven Plugin/CLI | コード品質・複雑度・重複 |
| Angular Compiler strict | **必須化** | Angular CLI build | テンプレート型・DI型検査 |
| ESLint + typescript-eslint + angular-eslint | **採用** | npm/pnpm | Angular/TSの局所コード品質とテンプレート規則 |
| Knip | **PoC後採用** | npm/pnpm開発依存 | プロジェクト全体の未使用ファイル/Export/型/依存/循環 |
| Fallow | **不採用（比較対象）** | npm/pnpm / Standalone | Knipの必須領域で不足がなく、独自の追加領域は現時点で必須でない |
| SonarQube Community Build | **条件付き** | 独立サーバー + Scanner + 公式MCP | 横断的な品質履歴・集約が必要なら価値あり |
| Semgrep CE | **追加候補** | Python CLI/uv | Java/TS共通のルールベースSAST。全ファイル可、taintは単一関数 |
| ArchUnit | **後続導入** | JUnit/Maven | 設計規則が固まったら自動強制 |
| Maven Dependency Plugin | **参考情報** | Maven Plugin | 未使用・宣言漏れを推定するが誤判定がある |
| NullAway | **後続導入** | Error Prone統合 | Null許容性方針・注釈整備後 |
| Checkstyle | **必要時** | Maven Plugin | コーディング規約の統一 |
| Stylelint | **必要時** | npm/pnpm | CSS/SCSSの明示的品質基準 |
| jdeps | **補助利用** | JDK CLI | 依存構造調査 |
| jQAssistant | **後続評価** | CLI/Maven + graph store | 複雑なグラフ分析が必要な場合 |

---

## 12. 調査時点のバージョン・互換性メモ

以下は調査時点に公式・配布元で確認できた値であり、固定の推奨バージョンではない。実導入時には、対象JDK、Angular/TypeScript、Maven Plugin、Node.jsとの互換性をロックして再確認する。

| 対象 | 調査時点で確認した版・条件 | 補足 |
|---|---|---|
| SonarQube Community Build | 26.12.0.136340 | 2026-12-08リリース |
| SonarQube MCP Server | 1.35.0.6306（2026-12-21公開のGitHub Latest表示） | JDK 21以上。Community Build 25.1以上対応。JAR/Dockerの実際の配布タグを確認して固定する |
| SpotBugs | 4.10.5 | Maven Plugin 4.10.5.0 |
| Error Prone | 2.51.0 | JDK 21以上 |
| PMD | 7.31.0 | 2026-12-28リリース |
| Maven PMD Plugin | 3.28.0 | PMD本体7.17.0を使用する資料があるため注意 |
| Checkstyle | 14.6.0 | 14.xはJDK 21以上 |
| NullAway | 0.14.3 | JDK 21以降ではError Prone 2.36.0以上が互換条件 |
| ArchUnit | 1.5.1 | JUnit 4/5/6対応資料あり |
| Maven Dependency Plugin | 3.11.0 | bytecode分析の限界を考慮 |
| Angular | 21.x | LTS。TypeScript 5.9以降6.0未満、Node.js 20.19/22.12/24系 |
| angular-eslint | Angular 21には21.x系 | Angular/CLIメジャーに合わせる |
| typescript-eslint | 8.79.0（2026-12-28公開） | Angular 21のTS 5.9は公式互換範囲内。導入時にESLint/TypeScript互換表を再確認 |
| Knip | 6.59.0 | 2026-12-28公開、ISC、Node.js 20.19以上またはBun。Angularプラグインあり |
| Fallow（比較対象） | 4.2.0 | 2026-12-30リリース、MIT、npmランチャーはNode 22以上 |
| Stylelint | 18.3.0 | CSS/SCSS解析 |
| Semgrep CE | 1.190.0（2026-12-17 PyPI公開） | Python 3.10以上、Windowsはベータ。PyPIの配布メタデータはLGPL-2.1-or-later。導入時に安定版を固定 |
| jQAssistant | 2.9.1安定版、2.10.0-M4プレリリースあり | GPLv3、Maven Plugin/Neo4jベース |

Angular 20は2027-01-01時点のAngular公式サポート一覧ではサポート対象外。Angular 21はLTS、Angular 22はActive Support。現在のプロジェクトがAngular 20の場合は、静的解析ツールを導入するだけでなくAngular自体のサポート状態も別途管理する。

---

## 13. 最終提案

1. **静的解析の基礎は、言語標準のコンパイラ・型検査を最優先にする。** AngularではAngular Compilerのstrict設定、JavaではError Proneを土台にする。
2. **JavaはSpotBugsとPMDを追加し、検査対象の違いを維持する。** SpotBugsはバイトコードのバグパターン、PMDはAST・品質・重複を担う。
3. **AngularはESLint一式とKnipを組み合わせる。** ESLintはファイル内のローカル変数/import、型情報を使うルール、Angularテンプレート等を担当し、Knipはプロジェクト全体の未使用ファイル・Export・型・依存関係を担当する。Fallowは比較の結果、Knipで今回の必須範囲を満たせるため採用しない。
4. **Mavenの未使用依存分析は参考情報に限定する。** reflection、Guice等のDI、SPI、設定ファイル、モード別依存があるため、機械的削除は禁止する。
5. **Semgrep CEは全ファイルのルール検査には利用可能。** ただし単一関数内のtaint解析しかできず、複数メソッド・複数ファイルのデータフロー追跡は対象外。必要なセキュリティルールが明確な場合に追加する。
6. **SonarQube Community Buildは別環境として判断する。** Java/TypeScriptの一元分析・履歴が必要なら価値がある。無償版でもアナライザーのSSALを確認し、AI連携は公式MCP・読み取り専用を基本とする。
7. **解析結果はLLMに機械可読形式で渡し、LLMには説明・分類・修正判断を担当させる。** 解析ルールや合否条件をLLMの裁量に委ねない。
8. **重複はツール単位でなくルール・検査条件単位で扱う。** 同じ大分類の解析が複数ツールに存在しても、検査ロジック・データ範囲・検出根拠が異なるなら併用する。対象・条件・意味が実質同一のチェックだけを除外または統合し、同一事象を複数ツールが検出した場合は検出元を残してLLM向けにグルーピングする。
9. **未対応範囲を明示する。** 高度な複数ファイルtaint解析、実行時の業務仕様、動的DI/リフレクションの完全な依存把握、未知の脆弱性、実行時性能・画面動作は、標準の静的解析だけでは保証しない。

本構成により、静的解析の役割をテスト生成・テスト実行から分離しつつ、LLMが作成したコードを一定の機械的基準で継続検査できる。導入の成否はツール数ではなく、解析範囲、ルールの目的、誤検知の扱い、結果の追跡性を明確にできるかで判断する。

---

## 14. 主要参考資料

### SonarQube Community Build / MCP / License

- [SonarQube Community Build Download / 26.12](https://www.sonarsource.com/products/sonarqube/downloads/)
- [SonarQube License Information](https://www.sonarsource.com/license/)
- [SONAR Source-Available License v1.0.1](https://www.sonarsource.com/license/ssal/)
- [SonarSource Primary Customer Agreement](https://www.sonarsource.com/legal/primary-agreement/)
- [SonarSource Acceptable Use Policy](https://www.sonarsource.com/legal/aup/)
- [Official SonarQube MCP Server Repository](https://github.com/SonarSource/sonarqube-mcp-server)
- [SonarQube MCP Server Documentation](https://docs.sonarsource.com/sonarqube-mcp-server)
- [SonarScanner for Maven](https://docs.sonarsource.com/sonarqube-community-build/analyzing-source-code/scanners/sonarscanner-for-maven)
- [SonarQube Community Build - Java](https://docs.sonarsource.com/sonarqube-community-build/analyzing-source-code/languages/java)
- [SonarQube Community Build - JavaScript/TypeScript/CSS](https://docs.sonarsource.com/sonarqube-community-build/analyzing-source-code/languages/javascript-typescript-css)
- [SonarQube Community Build - Database Installation](https://docs.sonarsource.com/sonarqube-community-build/server-installation/installing-the-database)

### Java

- [Error Prone Installation](https://errorprone.info/docs/installation)
- [Error Prone Releases](https://github.com/google/error-prone/releases)
- [SpotBugs](https://spotbugs.readthedocs.io/)
- [SpotBugs Maven Plugin](https://spotbugs.readthedocs.io/en/stable/maven.html)
- [SpotBugs Releases](https://github.com/spotbugs/spotbugs/releases)
- [PMD Java Support](https://pmd.github.io/pmd/pmd_languages_java.html)
- [PMD Releases](https://pmd.github.io/)
- [Maven PMD Plugin](https://pmd.github.io/pmd/pmd_userdocs_tools_maven.html)
- [Checkstyle](https://checkstyle.org/)
- [NullAway Compatibility](https://github.com/uber/NullAway/wiki/Compatibility)
- [ArchUnit User Guide](https://www.archunit.org/userguide/html/000_Index.html)
- [Oracle jdeps Documentation](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jdeps.html)
- [Maven Dependency Plugin - analyze](https://maven.apache.org/plugins-archives/maven-dependency-plugin-3.11.0/analyze-mojo.html)
- [Maven Dependency Plugin - known analysis limitations](https://maven.apache.org/plugins/maven-dependency-plugin/examples/exclude-dependencies-from-dependency-analysis.html)
- [jQAssistant User Manual](https://jqassistant.github.io/jqassistant/current/)

### Angular / TypeScript

- [Angular Version Compatibility](https://angular.dev/reference/versions)
- [Angular Compiler Options](https://angular.dev/reference/configs/angular-compiler-options)
- [angular-eslint Repository](https://github.com/angular-eslint/angular-eslint)
- [typescript-eslint Dependency Versions](https://typescript-eslint.io/users/dependency-versions/)
- [Knip Repository](https://github.com/webpro-nl/knip)
- [Knip Getting Started](https://knip.dev/overview/getting-started)
- [Knip How it works / Entry graph](https://knip.dev/explanations/how-knip-works)
- [Knip Angular Plugin](https://knip.dev/reference/plugins/angular)
- [Knip Issue Types](https://knip.dev/reference/issue-types)
- [Knip Related Tooling / Detection scope](https://knip.dev/reference/related-tooling)
- [Knip FAQ / Known limitations and design decisions](https://knip.dev/reference/faq)
- [Knip plugins and Entry/Config handling](https://knip.dev/explanations/plugins)
- [Knip npm Package](https://www.npmjs.com/package/knip)
- [Fallow Repository / README](https://github.com/fallow-rs/fallow)
- [Fallow Changelog](https://fallow.tools/changelog)
- [Fallow Governance / Maintainer model](https://github.com/fallow-rs/fallow/blob/main/GOVERNANCE.md)
- [Fallow Dead Code Analysis](https://fallow.tools/docs/analysis/dead-code/)
- [Fallow Unused Class Member Rule](https://fallow.tools/docs/rules/unused-class-member/)
- [Fallow Angular Unused Component Inputs / Outputs](https://github.com/fallow-rs/docs/blob/main/explanations/dead-code.mdx)
- [Fallow Analysis Limitations](https://fallow.tools/docs/analysis/limitations/)
- [Stylelint](https://stylelint.io/)

### Semgrep CE

- [Semgrep Community Edition in CI](https://docs.semgrep.dev/deployment/oss-deployment)
- [Semgrep CE vs AppSec Platform](https://docs.semgrep.dev/semgrep-pro-vs-oss)
- [Semgrep Prerequisites](https://docs.semgrep.dev/prerequisites)
- [Customizing Semgrep CE](https://docs.semgrep.dev/customize-semgrep-ce)
- [Semgrep Metrics](https://docs.semgrep.dev/metrics)
- [Semgrep Licensing](https://docs.semgrep.dev/licensing)
- [Semgrep Rules License v1.0](https://semgrep.dev/legal/rules-license/)
