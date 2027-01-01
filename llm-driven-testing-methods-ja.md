# LLM駆動開発における自動テスト手法の整理

**作成日:** 2027-01-01  
**対象:** Java 21 を中心とするバックエンド、Angular / TypeScript を中心とするフロントエンド  
**目的:** LLMに個別テストケースを大量に考えさせるのではなく、テスト手法・モデル・探索エンジンを組み合わせて、テストパターンの生成・実行・網羅・評価を仕組み化する。

---

## 1. 要旨

本資料は、テストコードの単純な自動生成、静的コード解析、通常の手書き単体テストの整理を目的としない。対象は、入力・条件・状態・操作順序・実行タイミング・障害などを、ツールやライブラリが生成・変化させることで、テストパターンの列挙を人やLLMの発想力に依存させない手法である。

### 1.1 現時点の結論

1. **Property-Based Testing（PBT）とMutation Testingは導入済みの基盤として維持する。** PBTは入力値・データの一般的な性質を検証し、Mutation Testingはテストの不具合検出能力を測る。役割は異なり、どちらも他の手法を置き換えない。
2. **Model-Based Testing（MBT）は、今後の重要な追加対象とする。** 業務フロー、状態遷移、API操作の依存関係などをモデル化し、状態・遷移・遷移ペア・要求などの網羅目標に従ってテスト経路を生成する。人が個別シナリオを列挙する負担を大きく減らせる。
3. **Combinatorial Interaction Testing（組合せテスト）も追加候補とする。** 権限・データ状態・処理モード・入力区分・環境条件などの組合せを、pairwise（2-way）やt-wayで圧縮して生成する。NIST ACTSはJava製のJARとして利用できる。
4. **Concurrency Testing（並行性テスト）は、実装着手の優先度を高くする。** JavaではLincheckとjcstressを使い分ける。前者は操作の並行実行順序と逐次仕様との整合性を検査し、後者はJVM・Java Memory Model・CPUを含む低レベルな並行動作を実測する。DBトランザクションの競合は別の統合テスト設計が必要。
5. **Coverage-Guided Fuzzing（カバレッジ誘導型ファジング）は、後続追加候補とする。** JavaではJazzerを第一候補とする。JUnit連携によりJAR依存として利用できるが、内部でOS別ネイティブドライバーをロードする。Jazzer.exeを手動導入する必要はない。
6. **Fault Injection（障害注入）は、並行性テスト等の後に段階導入する。** Java内部の失敗注入はByteman、ネットワーク障害はToxiproxy / Testcontainersが候補。ただし、後者はDockerや別プロセスを伴うため、JARだけで完結しない。
7. **Angular / TypeScriptではfast-checkを中心に、PBT、コマンド列ベースのモデルテスト、非同期スケジュール変更による競合検出を進められる。** 画面・業務フローのモデル経路生成にはXState v5の`xstate/graph`を候補とする。Jazzer.jsはNode.js向けで、ブラウザー上のAngular実行環境を直接ファズするものではない。
8. **JavaのMBTライブラリは「存在しない」わけではない。** OSMO TesterはJavaでモデルを記述でき、ステップ・状態・ペア・要求のカバレッジを備え、Maven Centralに公開されている。ただし、現在の開発・保守の活発さ、JUnit 5・Java 21との統合容易性は採用前に実機確認する。GraphWalker旧Java版は2026年10月にアーカイブされており、新規標準採用は避ける。GraphWalker Rust版は別プロセス型の選択肢である。

### 1.2 推奨する全体像

LLMにテスト実装のすべてを任せるのではなく、次の分担を基本とする。

- **LLM:** 仕様からテストモデル、入力制約、状態・操作、組合せ因子、期待条件を抽出・作成する。既存モデルとの差分や不足も提案する。
- **テストエンジン:** 入力、操作列、経路、組合せ、スケジュール、障害を機械的に生成・探索する。
- **実行対象:** 実際のJavaサービス、DB、REST API、Angularロジック・画面を実行する。
- **判定:** Property、モデル期待状態、API契約、DB不変条件、Mutation結果などに基づいて合否を判定する。
- **再利用:** 不具合入力・操作列・スケジュール・障害条件を再現用テストとして保存し、回帰テストに昇格する。

LLMの役割は、ケースの大量列挙ではなく、**探索エンジンに渡す定義（モデル・制約・オラクル）を作ること**に置く。

---

## 2. 前提と対象範囲

### 2.1 想定環境

| 領域 | 前提 |
|---|---|
| バックエンド | Java 21、Tomcat、RESTEasy、Guice、DBFlute等を含む既存業務システム |
| DB | MySQL等の実DBに接続する業務処理が多い。DBをMockに置き換えた単体テストだけでは不十分 |
| Javaテスト | JUnitを基本とする。jqwikは既存PBTとして旧バージョン固定で利用中 |
| フロントエンド | Angular 20/21系、TypeScript、standalone、zone.js、Karma/Jasmineを継続利用する構成を想定 |
| UI/E2E | ブラウザー操作を実際に検証する場合はPlaywright等を接続可能な前提。導入済みとは断定しない |
| 開発方針 | OSS・無料・低運用負担を優先。可能ならMaven Central / npm経由の依存追加で導入し、専用サーバーや手動exe配布を増やさない |
| AI利用 | LLMがテストモデル・テストコードを生成する。モデルの根拠・独立性・安全性を重視 |

### 2.2 今回の対象

対象は、以下のような「テストパターンの生成・探索・網羅を機械化する」手法である。

- 入力値・データ構造の自動生成
- コード実行経路を手掛かりにした入力の探索
- 状態・業務操作・API要求列の生成
- 条件値の組合せ生成
- スレッド実行順序・非同期完了順序の探索
- 障害・例外・遅延・通信断の注入
- テスト自体の検出能力の評価

### 2.3 今回は優先対象外とするもの

以下は有用な手法だが、今回の主軸からは外す。必要性が明確になった時点で別途評価する。

- **Metamorphic Testing:** 入出力間の関係から正しさを判定する。オラクル不足の緩和に有効だが、関係の定義が必要。
- **Differential Testing:** 旧新実装・複数実装などの結果を比較する。移行・置換には有効だが、比較対象が必要。
- **Symbolic / Concolic Execution:** 制約ソルバーで分岐条件を満たす入力を探索する。パス爆発やJava 21・既存ライブラリ適合性が課題。
- **Active Automata Learning:** 実システムへの問い合わせから状態機械を学習する。研究価値はあるが、入出力抽象化とリセット機構が必要。
- **人主体の探索的テスト、ユーザビリティ評価:** 自動化できる部分は別途あるが、人による判断・観察が本質の範囲は本資料の対象外。
- **静的コード解析、単なるテストコード生成:** 今回の問題設定から除外する。

---

## 3. テスト手法を評価する共通フレーム

手法を選ぶ際は「何をテストするか」だけでなく、何を生成し、何を判定し、どのカバレッジを保証・測定するかを分けて考える。

### 3.1 4つの構成要素

| 要素 | 問い | 例 |
|---|---|---|
| Stimulus Generator（刺激生成） | 何を変化させるか | 入力値、データ、操作列、条件組合せ、実行順序、障害 |
| System Under Test（対象） | 何を実行するか | Javaメソッド、サービス、DBトランザクション、REST API、Angularロジック、画面 |
| Test Oracle（判定） | 何をもって正しい／異常とするか | Property、期待状態、業務制約、契約、Assertion、許容結果集合 |
| Coverage / Feedback（網羅・探索評価） | 何を試したか／次に何を試すか | コードエッジ、状態、遷移、t-way組合せ、スケジュール、ミュータント検出数 |

自動生成だけあっても、Test Oracleがなければ業務上の誤りを検出できない。逆に正しいOracleがあっても、テスト刺激の種類が少なければ見逃しが残る。

### 3.2 伝統的なテスト設計技法との関係

同値分割、境界値分析、決定表、状態遷移テスト、ユースケース／シナリオテストなどもテスト設計の基本技法である。ただし、これらは必ずしも入力や経路を自動探索する実行エンジンではない。LLM駆動開発では、これらを次のような「モデル・因子・制約の定義」に変換し、生成エンジンに渡す位置付けがよい。

| 伝統的な設計技法 | LLMが構造化する成果物 | 接続する自動化手法 |
|---|---|---|
| 同値分割 | 入力のクラス・有効／無効区分 | PBT、Fuzzing、Combinatorial |
| 境界値分析 | 最小・最大・境界直前／直後の値 | PBT、Fuzzing、Combinatorial |
| 決定表 | 条件・条件値・期待アクション | Combinatorial、MBT |
| 状態遷移テスト | 状態・イベント・ガード・遷移 | MBT、Stateful Testing |
| ユースケース／業務シナリオ | 事前条件・操作・結果・要求ID | MBT、API Stateful Testing |

つまり、これらを別々の手書きテストケース群として増やすのではなく、機械的に処理できる定義へ変換する。境界値分析は入力値を選ぶ考え方であり、t-way組合せ生成やカバレッジ誘導型Fuzzingと同じ種類の「探索エンジン」ではない。

### 3.3 「カバレッジ」は一種類ではない

| カバレッジの軸 | 意味 | 主に使う手法 |
|---|---|---|
| コードカバレッジ | 文・分岐・エッジ等を実行したか | Fuzzing、通常テスト、カバレッジ計測 |
| 入力空間カバレッジ | 型、範囲、境界、構造、値クラスを試したか | PBT、Fuzzing、組合せテスト |
| 状態カバレッジ | モデル上の状態へ到達したか | MBT、Stateful Testing |
| 遷移カバレッジ | 状態間の遷移を実行したか | MBT |
| 遷移列カバレッジ | 連続する遷移・操作の組合せを試したか | MBT、Stateful Testing |
| パラメータ組合せカバレッジ | 任意のt個の因子値の組合せを試したか | Combinatorial Testing |
| スケジュールカバレッジ | 並行操作・非同期処理の順序を変えたか | Concurrency Testing、Scheduler Testing |
| 障害条件カバレッジ | 遅延・失敗・切断等の条件を試したか | Fault Injection |
| テスト検出力 | 意図的な不具合をテストが検出したか | Mutation Testing |

**コードカバレッジが高いことは、業務状態・パラメータ組合せ・競合順序を網羅したことを意味しない。** それぞれの軸を別の指標で管理する。

---

## 4. 手法の全体分類と相関関係

### 4.1 手法の一覧

| 手法 | 自動生成・探索するもの | 主な検出対象 | Oracleの主な形 | 現在の位置付け |
|---|---|---|---|---|
| Property-Based Testing (PBT) | 多数の入力値・データ構造 | 境界、一般則違反、データ不整合 | Property / 不変条件 | **導入済み** |
| Mutation Testing | 意図的に改変したプログラム | テストの検出力不足 | 既存テストの失敗有無 | **導入済み** |
| Coverage-Guided Fuzzing | カバレッジを増やす入力 | 到達しにくい経路の例外・不具合 | クラッシュ、sanitizer、Assertion | 後続候補 |
| Model-Based Testing (MBT) | モデルに沿った状態・遷移・操作経路 | 業務フロー・遷移・権限・状態不整合 | モデルの期待動作 | **重要な追加候補** |
| Stateful / Command-Sequence Testing | 状態に応じた操作列 | 想定外の順序、長い操作連鎖、状態破壊 | モデル状態・不変条件 | MBTの補完候補。jqwikに機能あり |
| Combinatorial Interaction Testing | 2-way / t-way等の条件組合せ | 条件間の相互作用 | 各テスト入力の期待値 | **重要な追加候補** |
| Concurrency Testing | スレッド実行順序・並行操作 | Race、lost update、線形化可能性違反、JMM問題 | 逐次仕様、許容結果集合 | **優先度高** |
| Fault Injection / Resilience Testing | 失敗・遅延・切断・例外 | 異常系、再試行、復旧、整合性 | 障害時の不変条件・復旧要件 | 後続候補 |
| API Schema / Stateful API Fuzzing | API入力・API呼出し列 | スキーマ違反、API間依存・状態依存不具合 | OpenAPI、レスポンス制約、API状態 | 必要なAPIから段階導入 |
| Contract Testing | Consumer / Provider間の契約 | API互換性、破壊的変更 | 契約ファイル | API連携の必要に応じて |

### 4.2 手法間の関係

- **PBTとFuzzing:** どちらも入力を生成する。PBTは定義したPropertyを多数の入力で検証する。Coverage-Guided Fuzzingは実行フィードバックを使って新しいコード経路へ到達する入力を優先する。Generatorを共有・連携できる場合がある。
- **PBTとStateful Testing:** PBTの生成対象を単一値から「操作列」に拡張した関係として実装できる。jqwikやfast-checkが代表例。
- **Stateful TestingとMBT:** 重複はあるが同義ではない。Stateful Testingは操作列を生成して状態依存の不具合を探す実行スタイル。MBTはモデルを基準に、状態・遷移・要求等の網羅目標を設定して経路を生成・測定する設計・テスト生成方式。
- **MBTと組合せテスト:** MBTは操作順序・状態遷移、組合せテストは複数因子の値の組合せを扱う。例えば「承認状態×ユーザー権限×処理モード」のt-way組合せを、MBTで生成した業務経路の特定状態に適用できる。
- **Mutation Testing:** 他の生成手法を置き換えない。PBT、MBT、組合せテスト、Fuzzingが作ったテストのOracle・Assertionが不具合を検出できるかを測る補助指標。
- **Concurrency TestingとFault Injection:** 別の失敗軸。前者は処理順序・同時実行、後者は依存先の故障・遅延・失敗を発生させる。DBのデッドロックやタイムアウトの再現では組み合わせることがある。
- **API FuzzingとMBT:** API仕様から入力を生成するだけでなく、API間のリソース依存を使った呼び出し列を探索するものはMBT / Stateful Testing / Fuzzingの重なる領域に位置する。

```mermaid
flowchart TD
    S[仕様・業務ルール・API定義] --> L[LLM: テストモデル・制約・Property・Oracleの生成]
    L --> P[PBT / 入力Generator]
    L --> M[MBT: 状態・遷移・要求モデル]
    L --> C[組合せ: 因子・値・制約]
    L --> R[Concurrency: 操作・許容結果]
    P --> E[テスト実行]
    M --> E
    C --> E
    R --> E
    F[Fuzzing: 実行カバレッジのフィードバック] --> E
    I[Fault Injection: 障害条件] --> E
    E --> O[Oracle: Property / Model / DB / Contract]
    O --> Q[失敗入力・経路・実行順序を保存]
    Q --> T[回帰テストへ昇格]
    T --> U[Mutation Testingで検出力を確認]
```

---

## 5. 各テスト手法の目的・範囲・導入判断

## 5.1 Property-Based Testing（PBT）—導入済み

### 目的

入力の具体例を列挙する代わりに、成立すべき一般的な性質（Property）を定義し、ライブラリが入力値を生成して検証する。

### 生成・検証対象

- プリミティブ値・文字列・日付・金額
- 配列・List・Map・DTO等の複合データ
- 境界値、空値、特殊文字、極端なサイズ
- シリアライズ／デシリアライズ、変換、計算、コレクション操作
- 業務処理の不変条件（例：明細合計とヘッダ合計の整合性）

### 得意な範囲・限界

PBTは入力空間を大量に探索できるが、コード経路を直接フィードバックにして入力を進化させることが必須ではない。業務上の正解を自動的に知るわけではなく、Propertyが必要。状態変更を伴うオブジェクトやDB操作をテストする場合、初期状態・終了状態・副作用の再現性を用意する必要がある。

### Java / Angular

| 環境 | 候補 | 評価 |
|---|---|---|
| Java | jqwik | **導入済み。現在の固定バージョンを維持。** Stateful Testingの新API（`ActionChain`）は1.7.0で導入されたが、現行1.10.2の公式ガイドでもExperimental扱い。採用中の旧バージョンにAPIがあるか、利用する場合は実際の固定バージョンで確認する。1.10以降にはAnti-AI Usage Clauseもあるため、LLM主体の開発環境では利用条件を確認せず更新しない。 |
| Java | QuickTheories / jetCheck | 別Generatorが必要な場合の候補。既存jqwikと機能重複が大きいため、PBTライブラリをむやみに増やさない。 |
| Angular / TypeScript | fast-check | PBT、モデルベースのコマンド生成、非同期Schedulerを一つのライブラリで扱えるため有力。Karma/Jasmine等のテスト内から`fc.assert`を呼ぶ構成が可能。 |

参考: [jqwik User Guide](https://jqwik.net/docs/current/user-guide)、[fast-check](https://fast-check.dev/docs/introduction/)。

### 導入方針

新規にPBT基盤を追加するのではなく、既存のjqwikを維持し、Propertyの不足領域をMBT・組合せ・Concurrency・Fuzzingで補う。

## 5.2 Mutation Testing —導入済み

### 目的

本来のコードを意図的に改変（ミューテーション）し、テストがその誤りを検出できるか調べる。テストが通るだけで十分か、Assertionや入力パターンに不足がないかを測る。

### 検証対象

- 条件分岐の反転
- 演算子の変更
- 戻り値の変更
- 境界条件の変更
- 例外・戻り値処理の変更

### 得意な範囲・限界

テストの検出力を評価できるが、テスト入力自体を広範に生成する手法ではない。ミュータントが生き残った理由が、入力不足、Oracle不足、到達不能、同等ミュータントのどれかを分類する必要がある。Mutation Scoreだけを品質の絶対値として扱わない。

### Java / Angular

- Java: PIT（PIT Maven Plugin等）が代表的な候補。既に利用しているMutation Testingの実装がPITかどうかは本資料では仮定しない。
- TypeScript / Angular: StrykerJSがTypeScript・Angularをサポートし、Angular CLIとKarma構成の案内を公開している。Angular側のMutation Testingが未導入なら候補とする。

参考: [PIT](https://pitest.org/)、[StrykerJS Angular](https://stryker-mutator.io/docs/stryker-js/guides/angular/)。

### 導入方針

導入済み。追加手法で生成したテストもMutation Testingで検出能力を確認する。特にMBTモデルのAssertionや業務Propertyの弱さを補助的に評価する。

## 5.3 Coverage-Guided Fuzzing（カバレッジ誘導型ファジング）—後続候補

### 目的

入力を自動生成・変異し、実行時に得られるコードカバレッジや比較情報をフィードバックとして、未到達・新規到達の経路を通る入力を優先的に探索する。

### 何を網羅するのか

主にコード実行経路・分岐・エッジ等の探索であり、業務仕様上の全状態や、権限×ステータス×処理モードの全組合せを網羅する手法ではない。カバレッジは探索を誘導する指標で、全経路・全組合せを保証しない。

### 検出できるもの

- 想定外例外・クラッシュ
- パーサー・変換処理の異常
- 境界条件や特殊入力での不具合
- Sanitizerや独自Hookが観測する特定の問題
- Fuzz target内でAssertした不変条件違反

### 検出できない／保証しないもの

- Assertionなしで正常な戻り値を返す業務計算の誤り
- すべての業務状態・権限・処理モードの組合せ
- 外部システム・DB状態に依存する不具合（テストハーネス側で環境を作れば対象化は可能）

### Java候補

| ツール | 方式・強み | 導入形態 | 評価 |
|---|---|---|---|
| [Jazzer](https://github.com/CodeIntelligenceTesting/jazzer) | libFuzzer系。JVMバイトコード計測、coverage-guided mutation、比較情報を使った誘導、Java向けMutator / Sanitizer | `jazzer-junit`をJUnit 5依存に追加。Maven CentralからJARで導入可能。`@FuzzTest`をJUnit経由で実行。ファジングモードは`JAZZER_FUZZ=1`。 | **第一候補。** exeの手動導入は不要。ただし内部でOS別ネイティブドライバーをロードするため、純Javaのみではない。Windows x86_64対応が明記されるのはこのネイティブ部分のため。 |
| [JQF + Zest](https://github.com/vlsi/jqf) | Generatorが構造化オブジェクトを生成し、Zestがコードカバレッジと入力妥当性のフィードバックで探索 | Java/JUnit 5対応のメンテナンスフォークあり。Maven公開物・プラグインの安定版状況は導入時に確認。 | **特殊な構造化入力の追加候補。** Generatorと`assume`による妥当性を明示しやすい。一方、Jazzerより採用規模・保守の確実性が低い。 |

#### JazzerのJUnit実行と配布形態

JazzerのJUnit統合は、Maven Surefireを必須とする実行方式ではない。`jazzer-junit`とその推移的依存JARをテストクラスパスに置けば、JUnit Platform対応のIDEランナーや別のJUnit実行環境から起動できる。`JAZZER_FUZZ=1`はJUnit実行プロセスに渡す環境変数である。Maven CentralはJARの取得元として使えるが、実行時にMavenコマンドを呼ぶ必要はない。手動でJARを集める場合は、`jazzer-junit`単体ではなく依存JAR一式を揃える必要がある。

公式READMEがWindows x86_64をサポート対象として列挙するのは、JazzerがJVM上で動く一方、内部にJNI経由でロードするネイティブドライバーがあるためである。これは「Jazzerをexeとしてしか実行できない」という意味ではない。JUnit統合では`jazzer.exe`を手動配布せずに利用できるが、ネイティブDLLのロード自体は発生する。

#### JazzerとJQF + Zestの差

- Jazzerは一般的なlibFuzzer系のカバレッジ誘導に、JVM向けMutator・比較フィードバック・検出機構を組み合わせる。
- JQF + ZestはQuickCheck-style Generatorを入力生成の中心に置き、入力の妥当性（JUnit assumptionを通過するか）も探索フィードバックに利用する。
- したがって、Zestは「構造的・意味的に妥当な入力を維持しながら深い経路を探索したい」ケースに設計上の利点がある。ただし、業務データの整合性を自動推論するわけではなく、Generator・妥当性条件は必要。
- JazzerもRecord、Bean、Builder、Collection等に対応するMutatorを備え、構造化入力が扱える。JQF + Zestだけが構造化入力に対応するわけではない。

### DB依存処理への適用

DB依存であること自体は対象外の理由にならない。ただし、無制限に繰り返し実行するとテストDBが汚染され、再現性が失われる。

適用の基本条件:

1. 1試行ごとのDB初期状態・データセットを再現可能にする。
2. 1試行をトランザクションで囲める場合はロールバックする。ただし`REQUIRES_NEW`、別接続、非同期コミット、外部副作用は別途隔離する。
3. テスト専用DB・スキーマ・テナント・ID範囲等で本番データと完全に分離する。
4. 外部通知・メッセージ送信などはFake / Stub / Outbox検査等で制御する。
5. DB依存の長い業務フローは、単一入力FuzzingよりMBT / Stateful APIテストの方が適する場合がある。

### 導入方針

後続候補。最初は副作用のないJavaロジック・パーサー・DTO変換で評価し、次にDB状態を固定できるサービスへ拡張する。JazzerをJUnit経由で使えること、手動exe配置が不要であることを確認済み。ただし、native driverロードを許容できることが条件。

参考: [Jazzer公式README](https://github.com/CodeIntelligenceTesting/jazzer)、[Jazzer Mutation Framework](https://codeintelligencetesting.github.io/jazzer/)、[JQF](https://github.com/vlsi/jqf)。

## 5.4 Model-Based Testing（MBT）—重要な追加候補

### 目的

仕様・業務ルールを実行可能なモデルとして定義し、そのモデルからテスト経路・操作列を生成する。モデル上の状態・遷移・遷移ペア・要求など、明示したカバレッジ基準を達成することを目指す。

### モデルの対象

- 有限状態機械（FSM）／拡張有限状態機械（EFSM）
- 状態、イベント、遷移、ガード条件、アクション
- ユーザー権限・処理モード・データ状態などの条件
- API間のリソース依存・前提関係
- 要求IDや業務ルールと、モデル要素の対応

### 典型的なカバレッジ基準

| 基準 | 内容 | 注意 |
|---|---|---|
| State / Vertex Coverage | すべての状態へ到達 | 遷移をすべて実行したことにはならない |
| Transition / Edge Coverage | すべての遷移を実行 | 連続する遷移の組合せは別 |
| Transition-Pair Coverage | 連続する2遷移を網羅 | 3つ以上の長い依存関係は別 |
| k-transition / bounded path | 指定長までの遷移列を網羅 | kや探索制約に応じて件数が増える |
| Requirement Coverage | 要求IDに紐づけたモデル要素を実行 | 要求とモデル要素の対応付けが必要 |
| Guard / Condition Coverage | ガード条件の真偽・境界を実行 | 条件値の組合せはCombinatorial Testing等と併用 |

ループを含む全Path Coverageは一般に有限にならないため、単純経路・遷移ペア・k長制限・時間／件数上限など現実的な基準を使う。

### Stateful Testingとの違い

両者は重なるが同じではない。なお、Stateful Testingは「状態・ステータス列をテストする」という理解で大筋合っている。ここでいう状態は、単一のステータス値だけではなく、オブジェクトやシステムの現在状態（複数フィールド、DB上のデータ、セッション、在庫量など）を含む。生成対象は、状態を変える操作列である。

両者の違いは「状態を扱うかどうか」ではない。MBTも状態を扱う。違いは、**何を主たる探索・網羅の基準にするか**にある。Stateful Testingは操作列を変化させ、想定外の順序や長い連鎖で破綻しないかを探す。MBTは仕様モデルの状態・遷移・要求などをカバレッジ基準として、どの経路を通したかを管理する。

- **Stateful Testing:** 現在状態に応じて実行可能なCommandを選び、操作列を生成して、実システムと簡略モデルの不一致・不変条件違反を探す。ランダム生成・Shrinkingが中心になりやすく、モデル状態・遷移をすべて網羅したとは限らない。
- **MBT:** 仕様のモデルをテスト生成の基準にし、State/Transition/Requirement等のカバレッジ基準を設定・測定する。ランダム経路生成も可能だが、網羅目標が明示される。
- **Stateful TestingはMBTの一実装形態・重複領域として扱われることもある。** 用語はツールごとに揺れるため、名称ではなく「モデルの有無」「網羅基準」「操作列生成」「実システムとの比較」を確認する。

今回の目的では、MBTを主軸にする判断が妥当。Stateful PBTは、MBTで指定した業務経路以外の長い・予想外の操作列をランダム探索する補完機能とする。

### Java候補

| ツール | 概要 | 配布・統合 | 評価 |
|---|---|---|---|
| [OSMO Tester](https://github.com/osmo-tool/osmo) | Javaプログラムでモデルを記述。Step、Step Pair、State Value、State Pair、Requirement等のカバレッジに対応 | Maven Central: `net.kanstren.osmo:osmotester:3.7.1`。JAR依存・直接取得可能とプロジェクトREADMEが案内 | **Javaでの有力な評価候補。** MBTの機能要件に比較的よく合う。ただし、リリース・メンテナンス頻度、Java 21、JUnit 5との統合・レポート生成をPoCで確認する。 |
| [GraphWalker Java 4.3.3](https://github.com/GraphWalker/graphwalker-project) | グラフモデルからテスト経路を生成 | Maven Centralに4.3.3のJARあり | **新規採用は非推奨。** 旧Javaリポジトリは2026-10-17にアーカイブされ、READMEでもdeprecatedと明記。Mavenに残っていることと保守継続は別。 |
| [GraphWalker Rust](https://github.com/GraphWalker/graphwalker-rs) | GraphWalkerの後継。モデルから経路生成。CLI / REST / WebSocket / Studio | Rust製の外部ツール。JAR組み込みではない | Javaライブラリを増やしたくない場合の外部経路生成サービス候補。ただし別プロセス・API接続を許容する場合に限る。 |
| [OSMO以外の旧MBT候補](https://github.com/cyrille-artho/modbat) | Modbatは状態付きAPI向けモデルベーステスト。Scalaベース | Scalaランタイム・配布物を伴う | 既存Java/JUnitへJAR一つで簡単に導入する条件には合いにくく、優先度低。 |

### Angular / TypeScript候補

| ツール | 概要 | 評価 |
|---|---|---|
| [XState v5 `xstate/graph`](https://stately.ai/docs/xstate/v5/graph) | State MachineからShortest Paths / Simple Paths等を生成し、イベント列・状態Assertionと結びつける | **MBT候補。** `@xstate/graph`はdeprecatedで、XState v5では`xstate/graph`からimportする。テスト専用モデルとして利用でき、本番アプリをXStateに全面移行する必要はない。 |
| [fast-check Model-Based Testing](https://fast-check.dev/docs/guides/model-based-testing/) | Commandの`check`・`run`で、モデル状態と実システムを同時に更新・比較。操作列を生成し失敗列を縮小 | **Angular/TypeScriptでの第一候補。** MBTとStateful PBTの重複領域。業務状態の網羅基準・Requirements Coverageを別途管理する必要がある。 |

### 導入方針

**MBTを今後の主要な追加対象として採用評価する。** LLMには仕様から「状態・イベント・ガード・期待状態・要求ID」を生成させる。ただし、モデルは実装コードから機械的にコピーしたものではなく、仕様・業務ルールから独立して作る。実装とモデルが同じ誤りを持つと、比較テストが誤りを検出できない。

JavaはOSMO Testerを小規模PoCし、保守・Java 21・JUnit実行・レポートの要件を満たさない場合は、最小限のモデル実行層を自作するかGraphWalker Rust等を比較する。AngularはXState graph + fast-check + Playwright（画面経路が対象の場合）の組合せを評価する。

## 5.5 Stateful / Command-Sequence Testing — MBTの補完候補

### 目的

状態を変化させる操作を複数回、順序を変えて実行し、個々の操作単体では現れない不具合を探索する。

### 生成するもの

- 登録→更新→削除などのCommand列
- 同じ操作の重複、順番の逆転、境界状態での操作
- 操作のPrecondition / Postcondition
- 実システムと簡略モデルの状態比較
- 失敗した操作列の縮小・再現

### MBTとの使い分け

| 観点 | Stateful / Command-Sequence | MBT |
|---|---|---|
| 主目的 | 操作列を変化させて予期しない不具合を探索 | 仕様モデルの状態・遷移・要求を網羅 |
| 主な生成 | ランダムなCommand列 | 網羅基準に従う経路・シーケンス |
| 主な判定 | Invariant、実状態と簡略モデルの比較 | モデル上の期待動作・到達状態 |
| 得意な範囲 | 長い操作連鎖、異常順序、状態破壊 | 業務フロー、遷移の漏れ、要求トレーサビリティ |
| 限界 | ランダム試行だけでは状態・遷移の網羅を保証しない | モデルにない状態・操作は通常探索しない |

### Java / Angularのライブラリ

- Java: jqwikのStateful Testing（`ActionChain`を使う新APIは1.7以降）。ただし現行1.10.2の公式ガイドでもExperimental扱い。既存の固定バージョンで機能が使えるかを確認し、バージョン更新を前提としない。
- TypeScript: fast-checkの`commands`が強力。操作列生成、Precondition、実システム・モデル状態の比較、失敗列の縮小・再現に対応する。

### 導入方針

独立したStateful Testing製品の追加は後回し。まずMBTのモデル・Commandを共通化できるかを検討する。MBTで指定した網羅基準では探索しきれない長い操作連鎖を見つける用途にjqwik / fast-checkを使う。

## 5.6 Combinatorial Interaction Testing（組合せテスト）—重要な追加候補

### 目的

複数因子のすべての値を総当たりする代わりに、すべての2因子・3因子などの値の組合せを所定の強度（t-way）で網羅する。

例:

- ユーザー権限: 一般 / 承認者 / 管理者
- データ状態: 新規 / 更新済 / 削除済
- 処理モード: 参照 / 登録 / 更新
- 入力区分: 正常 / 空 / 境界 / 不正
- 実行環境: Chrome / Edge、言語、タイムゾーン等

総当たりは `3 × 3 × 3 × 4 × 2 = 216` 通り。pairwiseなら、各因子ペアの値の組合せをカバーする少数のテスト集合を生成できる。

### 強度と限界

- 2-wayは二因子相互作用を中心に効率よくカバーする。
- 3-way以上はより複雑な相互作用を対象とするが、ケース数は増える。
- 因子間制約（例：削除済みデータでは更新モードが選べない）を必ず表現する。
- 2-wayは全バグの検出を保証しない。業務上重要な組合せは3-way・4-way、または混合強度を設定する。
- 因子の値定義、制約、テスト実行関数・Oracleは必要。ACTSが業務ロジックの正解を生成するわけではない。

### Java / Angular候補

| ツール | 概要 | 評価 |
|---|---|---|
| [NIST ACTS](https://csrc.nist.gov/projects/automated-combinatorial-testing-for-software/downloadable-tools) | t-way covering array生成、制約、variable/mixed strength。Java製。GUI、CLI、JAR/APIを用意 | **第一候補。** Java実行環境で動くJARとしてWindowsでも利用しやすい。NISTはpublic domain・無償・再配布制限なしと説明。テスト実行自体はJUnit/Karma等へ接続する。 |
| [CAgen](https://csrc.nist.gov/projects/automated-combinatorial-testing-for-software/downloadable-tools) | 高速t-way生成、CLI / Web GUI | ACTSと比較する追加候補。 |
| fast-check | 任意値Generatorを組み合わせることは可能 | ランダムな組合せ生成はできるが、t-way網羅を保証する専用covering-array生成とは区別する。 |

### 適用先

- Java: 権限×ステータス×処理モード×入力境界の組合せ、DB初期条件、設定値の組合せ。
- Angular: フォーム状態×権限×入力値×画面モード、ブラウザ条件、レスポンシブ幅等。
- MBTとの併用: モデル経路上の重要状態において、権限・入力・モードの因子をt-wayで生成する。

### 導入方針

**追加優先度は高い。** ACTSを独立したJAR生成器として評価し、LLMに因子・値・制約の定義を生成させる。ACTSの出力をJava / TypeScript双方のテストランナーで利用できる中間形式（CSV/JSON等）へ変換する薄いアダプターを設ける。

参考: [NIST ACTS Downloadable Tools](https://csrc.nist.gov/Projects/automated-combinatorial-testing-for-software/downloadable-tools)、[NIST FAQ](https://csrc.nist.gov/projects/automated-combinatorial-testing-for-software/faqs)。

## 5.7 Concurrency Testing（並行性テスト）—優先度高

### 目的

複数スレッド・非同期処理の実行順序、タイミング、同時アクセスを変化させ、単独実行では発見しにくい競合・可視性・整合性の不具合を検出する。

### 主な対象

- Race Condition、lost update、二重実行、二重登録
- 同時更新・在庫引当・残高更新
- キャッシュ・共有オブジェクト・ロック・排他制御
- デッドロック、飢餓、可視性、命令並べ替え
- Angular / TypeScriptの非同期応答順序、Promise完了順序、画面更新競合

### Java候補

| ツール | 何を検証するか | 導入形態・適用限界 | 評価 |
|---|---|---|---|
| [Lincheck](https://github.com/JetBrains/lincheck) | 操作を宣言し、並行実行シナリオを生成。Stress TestingまたはBounded Model Checkingで実行し、線形化可能性等を検証 | Maven Central: `org.jetbrains.lincheck:lincheck:4.0`（2027-01-01時点の公式README例）。JUnitテストとして利用可能。ただし公式Quick StartはKotlin DSL中心。Javaテストコードからの記述容易性・Kotlinテストソース追加の要否をPoCで確認 | **有力な評価候補。** 決定的なスケジュール探索・再現トレースが魅力。JVM上のJavaコードも対象にできるが、Java-onlyプロジェクトでのテスト記述の容易さは未確定。DBトランザクションの競合全体を自動検証するものではない。 |
| [jcstress](https://openjdk.org/projects/code-tools/jcstress) | JVM、Java Memory Model、クラスライブラリ、CPU/ハードウェア上の許容・禁止結果を実測 | `org.openjdk.jcstress:jcstress-core`。専用ハーネスであり通常のJUnit実行と同一ではない。テストをビルドしてharness JARとして実行する構成が基本 | JMM・低レベル並行性の検証に有力。業務サービス全体やDBトランザクションの第一選択ではない。 |

### DB依存業務処理に必要な別対応

Lincheck / jcstressだけでDBトランザクションの競合パターン全体を検証できるわけではない。DBを含む業務処理では、実DB・別接続・同期Barrierを用いた統合テストを設ける。

例:

1. 同じ在庫・同じ注文行を2トランザクションから同時更新する。
2. 両トランザクションの読込後、Barrierで同期して更新を開始する。
3. ロック・分離レベル・楽観ロック・一意制約等の結果を検証する。
4. 最終DB状態が業務不変条件を満たすか確認する。
5. 実行順序・再試行・タイムアウトの異常パターンを固定Seed等で再現する。

ここはテストハーネス／専用Fixtureの実装が必要で、既存ライブラリが業務仕様を自動生成するわけではない。

### Angular / TypeScript候補

- **fast-check Scheduler:** Promiseの実行順・完了タイミングを意図的に変えるための`scheduled`系APIと`scheduler` Arbitraryを提供。API応答の前後逆転、古い応答による画面上書き、非同期キャッシュ更新競合等に有効。
- **限界:** JavaScriptのイベントループ／Promiseスケジュールを対象とするもので、Javaスレッド・ブラウザ全機能・Web Worker・Angular Zone.js/RxJS Schedulerのすべてを無条件に制御するものではない。必要な非同期境界をラップする。

参考: [Lincheck](https://github.com/JetBrains/lincheck)、[jcstress](https://openjdk.org/projects/code-tools/jcstress)、[fast-check Race Conditions](https://fast-check.dev/docs/guides/race-conditions/)。

### 導入方針

**JavaのLincheckを小規模PoCし、DB競合は実DB統合テストとして別に設計する。** 低レベルJMM問題まで対象にする必要がある箇所のみjcstressを追加する。Angularではfast-check Schedulerを使い、HTTPレスポンス順序・非同期更新の競合をテストする。

## 5.8 Fault Injection / Resilience Testing（障害注入）—後続候補

### 目的

正常系だけでなく、DB・HTTP・メッセージング等の依存先を意図的に遅延・切断・例外化し、再試行・タイムアウト・ロールバック・補償処理・復旧後の整合性を検証する。

### 代表的な障害条件

- 接続拒否・切断・半切断
- 応答遅延・タイムアウト
- 5xx・一時エラー・不正応答
- DB接続断、commit失敗、deadlock、pool枯渇
- 処理途中の例外・プロセス停止
- メッセージ重複・遅延・順序逆転

### Java候補

| ツール | 対象 | 導入形態・制約 | 評価 |
|---|---|---|---|
| [Byteman / BMUnit](https://byteman.jboss.org/) | Javaメソッド・JDK内部等へのEvent-Condition-Actionルール注入。例外・値変更・遅延・トレース等 | Maven CentralにJARあり。Java Agent / BMUnitを利用。JUnit / TestNG統合可能。JVM起動・Agent attach等の構成を確認 | Java内部の特定ポイントに障害を入れる場合の第一候補。強力なため、テスト専用・対象限定で運用する。 |
| [Toxiproxy](https://github.com/Shopify/toxiproxy) + [Testcontainers](https://java.testcontainers.org/modules/toxiproxy/) | TCPネットワークの遅延・切断・帯域制限等 | Proxyプロセス／コンテナを必要とする。Testcontainers経由ではDockerが必要 | HTTP/DB通信経路の障害再現に有効。ただしJARのみでは完結しない。 |
| WireMock | HTTP依存先の遅延・エラー・異常応答をStub | Javaライブラリとしてテストに組み込める | HTTPクライアント側の再試行・タイムアウトをテストする用途。実ネットワーク障害の再現とは別。 |

### 注意点

障害を入れるだけではテストにならない。障害発生時の期待条件（データ整合性、二重実行防止、最終的な復旧状態、再試行回数、外部副作用）をProperty / MBTモデルで判定する。障害注入は本番環境ではなく隔離したテスト環境で行う。

### 導入方針

Concurrency Testingの後に導入する。HTTP依存先はWireMock、TCP経路はToxiproxy、Java内部の特定メソッドやDB例外ポイントはBytemanを使い分け、単一の障害注入基盤に統一しようとしない。既存のローカル／テストMySQLを利用する場合、DB自体の障害や接続プール枯渇を再現するためにDockerを必須とする必要はない。ただし、接続遮断・遅延をネットワーク経由で注入する場合はProxy等が必要になる。

参考: [Byteman](https://byteman.jboss.org/)、[Testcontainers Toxiproxy](https://java.testcontainers.org/modules/toxiproxy/)。

## 5.9 API Schema / Stateful API Fuzzing

### 目的

OpenAPI等のAPI定義を入力源として、正常値・境界値・不正値を生成する。さらにAPI間のリソース依存関係（作成したIDを次の取得・更新で使う等）を利用して、複数APIを連続実行する。

### 代表候補

| ツール | 特徴 | Java / Angularからの利用 |
|---|---|---|
| [Schemathesis](https://schemathesis.readthedocs.io/) | OpenAPI / GraphQLを基にProperty-based API Testing。状態付きテストではレスポンス値を後続要求へ引き継ぐ | Python / pytest系の独立実行ツール。Java JARではない。RESTEasy APIを外部から検証するには有効 |
| [RESTler](https://github.com/microsoft/restler-fuzzer) | OpenAPIからproducer-consumer依存を推定し、API要求列を生成・実行。応答フィードバックで深い状態を探索 | Python / CLIベースの独立ツール。専用環境で実行。 |
| [Pact JVM / Pact JS](https://docs.pact.io/) | Consumer-Driven Contract Testing。Consumerが必要とするHTTP/メッセージ契約をProviderで検証 | Java/JUnit 5、JavaScript/TypeScriptの双方に実装あり。入力空間探索の代わりではない。 |

### 位置付け

API Schema FuzzingはPBT・Fuzzing・MBTの重なる領域。RESTlerは特にStateful API Fuzzingに近い。PactはAPI入力を大量生成するのではなく、ConsumerとProviderの契約互換性を保証する。

### 導入方針

OpenAPI仕様が信頼できる範囲でSchemathesisを評価する。複数APIの依存関係を深く探索する必要がある場合にRESTlerを追加検討。既存API仕様の品質・完全性が不足する場合は、ツール導入より先に仕様整備が必要。

---


## 5.10 UI・画面テストの自動探索と補完

画面テストは、単なる「画面表示テスト」「操作テスト」「レスポンシブテスト」という分類だけでは、自動化の方式を決められない。探索・網羅の観点では、次のように分ける。

| UIテストの目的 | 機械化の主な方法 | Java / Angular候補 | 注意点 |
|---|---|---|---|
| 画面・操作フロー | MBTで画面状態とイベントをモデル化し、経路を生成 | XState v5 graph + Playwright | 状態・イベント・期待表示をモデル化する。全ユーザー操作を無制限に列挙するのではなく、state/transition/requirements基準を設定 |
| 入力・フォーム条件 | PBT + Combinatorial | fast-check + ACTS | 入力値の単体生成と、権限・状態・入力区分の組合せを分ける |
| 非同期表示競合 | SchedulerによるPromise順序変更 | fast-check Scheduler + Angular test harness | API応答の前後逆転、古い応答による画面上書き等。Angular Zone/RxJSとの接続は必要に応じてアダプターを用意 |
| ブラウザー・Viewport組合せ | Combinatorial | ACTSの生成結果 + Playwright project / viewport | 全ブラウザー×全幅×全権限の総当たりを避け、t-wayや重要な混合強度を使う |
| 見た目の差分 | Visual Regression | Playwright screenshot assertions等 | 基準画像（baseline）と差分閾値が必要。テスト経路・業務仕様の網羅そのものではない |
| アクセシビリティ規則 | ブラウザー上でのルール検査 | axe-core / Playwright等 | 自動検査可能なルールを検出する。スクリーンリーダー利用感やユーザビリティ全般を保証しない |

### 方針

UIもMBTと組合せテストの適用先であり、別の網羅エンジンを大量に増やす必要はない。画面状態・イベント・期待表示のモデルを生成し、実行アダプターからPlaywright等を操作する。レスポンシブ幅、権限、データ状態、ブラウザーは因子としてACTSに渡す。

Visual RegressionとAccessibilityは、探索手法というより特定の品質特性に対する補助的な判定器である。UIテスト基盤に必要なら追加するが、MBTや組合せテストの代用とはしない。

参考: [XState v5 Graph & Paths](https://stately.ai/docs/xstate/v5/graph)、[Playwright Visual Comparisons](https://playwright.dev/docs/test-snapshots)、[axe-core](https://github.com/dequelabs/axe-core)。

## 6. Java / Angular環境におけるライブラリ・ツールの採用整理

### 6.1 Java 21

| 手法 | 第一候補 | JAR / Maven中心で導入できるか | 判断 |
|---|---|---|---|
| PBT | jqwik（既存） | ○ | 維持。現行固定バージョンを不用意に更新しない |
| Mutation | 現在の既存実装を維持 | 実装による | 維持。Javaの代表候補はPIT、Angular/TypeScriptの代表候補はStrykerJSだが、既存導入製品は未確認 |
| MBT | OSMO Tester PoC | ○ | 機能面は有力。保守・Java 21・JUnit統合をPoCで判定 |
| MBTの旧有力候補 | GraphWalker Java 4.3.3 | ○ | Mavenに存在するが、旧Javaリポジトリはアーカイブ済み。新規標準採用はしない |
| Stateful PBT | jqwik既存API | ○ | 既存バージョンのAPIを確認。MBTを代替するものとは見なさない |
| 組合せ | NIST ACTS | JAR単体で可能。Maven依存ではなく生成ツール | 採用評価。JUnit向けの変換アダプターを用意 |
| Coverage-Guided Fuzzing | Jazzer JUnit | ○（JAR依存） | 後続候補。内部native driverを許容すること |
| Semantic Fuzzing | JQF + Zest | Maven artifactsあり。ただしフォーク・公開バージョンを要確認 | 特殊な構造化入力に限定して比較 |
| 並行性 | Lincheck | ○（Maven Central。公式README例は4.0） | 優先PoC。ただしKotlin DSL中心のため、Java-onlyでの記述性を確認。必要ならjcstressまたはJava/JUnitでの独自Barrierテストと比較 |
| JVM/JMM並行性 | jcstress | 特別なテストハーネス構成 | 限定採用。通常JUnitテストのような運用ではない |
| 障害注入 | Byteman / BMUnit | JARあり。Java Agent設定が必要 | 後続候補。内部メソッドへのピンポイント注入 |
| ネットワーク障害 | Toxiproxy | Java client + proxy/container | Dockerまたは独立proxyが必要。JARのみ希望とは不一致 |
| APIファジング | Schemathesis / RESTler | 不可（Python等の外部ツール） | REST APIを外側から検査する独立工程として評価 |

### 6.2 Angular / TypeScript

| 手法 | 第一候補 | 導入形態 | 判断 |
|---|---|---|---|
| PBT | fast-check | npm devDependency | 有力。既存テストランナーから実行 |
| Mutation | StrykerJS | npm devDependency / CLI | Angular CLI + Karma構成をサポート。Angular側で未導入なら評価 |
| MBT（状態遷移・画面フロー） | XState v5 `xstate/graph` | npm package | テスト専用モデルとして利用可能。イベント経路をPlaywright等に接続 |
| Stateful / Command sequence | fast-check `commands` | npm devDependency | PBTと共存。長い操作列・モデル比較を生成 |
| 組合せ | NIST ACTSの生成結果 + fast-check等 | ACTS JAR + JSON/CSV変換 | Java/TS共通の生成物として利用 |
| 非同期Race | fast-check Scheduler | npm devDependency | Promise応答順序の変化に有効。Angular Zone/RxJSの全スケジューラを自動制御するものではない |
| Coverage-guided Fuzz | Jazzer.js | npm devDependency + native Node addon | Node.js上のロジックには利用可能。ブラウザー／Angularランタイムは対象外 |
| UIのモデル実行 | XState graph + Playwright | npm package + browser runner | 画面の状態・操作経路をモデルから生成する選択肢 |
| Fault injection | Stub / WireMock相当 / Playwright API route | テストコード・テストサーバー | ネットワーク失敗・遅延を再現。サーバー内部Fault Injectionとは分ける |

### 6.3 JavaとAngularで共通利用するテスト定義

LLMが生成するモデルを言語別コードだけに閉じず、以下のような概念を共通化できる。

- `states`: 状態名・状態属性
- `events` / `commands`: 操作名・引数
- `guards`: 操作可能条件
- `effects`: 実行するサービス/API/画面操作
- `assertions`: 事後条件・不変条件
- `coverage`: state / transition / transition-pair / requirement
- `factors`: 組合せ因子・値・禁止組合せ
- `seed` / `replay`: 再現用Seed・操作列

ただし、JavaとAngularの実行アダプターはそれぞれ必要。モデルの抽象概念を共有しても、Javaサービス実行・DB接続とAngular画面操作を同じ実行コードに無理に統一しない。

---

## 7. LLM駆動テスト生成の責務分担

### 7.1 LLMに作成させる成果物

| 成果物 | 含める情報 | 利用手法 |
|---|---|---|
| Property Definition | 事前条件、事後条件、不変条件、値域 | PBT / Fuzzing |
| Fuzz Target | 対象メソッド、入力型、Generator制約、タイムアウト、Assertion | Coverage-Guided Fuzzing |
| State Model | 状態、イベント、ガード、遷移、初期状態、終了条件 | MBT |
| Command Model | 操作、Precondition、実行処理、Postcondition、モデル状態更新 | Stateful Testing |
| Requirement Map | 要求IDと状態・遷移・Assertionの対応 | MBT / Requirement Coverage |
| Factor Model | 因子、値、因子間制約、強度 | Combinatorial Testing |
| Concurrency Scenario | 並行操作、共有資源、許容結果、禁止結果 | Lincheck / jcstress / DB concurrency test |
| Fault Scenario | 故障点、故障種別、発生条件、復旧期待 | Fault Injection |

### 7.2 LLMに任せない／自動合格させないこと

- 業務仕様が不明な部分をLLMの推測で正解にしない。
- 実装コードをそのままモデルに複製しない（同じ欠陥をモデルと実装が共有するため）。
- 実DBの状態・業務上の不変条件を曖昧なままにしない。
- MBTの状態・遷移が漏れていないことを、モデルの自己評価だけで合格にしない。
- 高いコードカバレッジ、Mutation Score、試行回数だけで品質を断定しない。

### 7.3 テスト失敗の資産化

自動探索で不具合を発見したら、以下を保存する。

- 入力データ／Generator seed
- 操作列・遷移列
- API要求・応答とIDの連鎖
- スレッド／非同期実行トレース
- 障害条件・障害注入位置
- DB初期状態またはFixture ID
- 失敗時のAssertion・例外・ログ

再現可能な形へ縮小・固定して通常JUnit等の回帰テストへ昇格させる。Fuzzing・Stateful Testingの探索を毎回無限に実行するのではなく、発見した不具合を永続化して再発を防ぐ。

---

## 8. 採用・保留・対象外の最終判断

### 8.1 現時点の判断表

| 手法 | 状態 | 理由 |
|---|---|---|
| PBT | **導入済み・維持** | 入力空間と一般的な性質を検証する基盤 |
| Mutation Testing | **導入済み・維持** | 各テスト手法が作るテストの検出力を確認する |
| MBT | **追加対象・優先検討** | 業務状態・遷移・要求の経路網羅ができ、LLM生成モデルと相性がよい |
| Combinatorial Testing | **追加対象・優先検討** | 条件値の組合せ列挙を機械化でき、UI・API・業務処理の広い範囲に適用可能 |
| Concurrency Testing | **追加対象・実装評価優先度高** | 人手では再現しにくいスレッド／非同期順序を機械探索できる。DB競合は別ハーネスが必要 |
| Coverage-Guided Fuzzing | **後続追加対象** | 入力・コード経路探索を機械化。Jazzerを第一候補とするが業務状態網羅とは別 |
| Fault Injection | **後続追加対象** | 障害時の復旧・整合性を検証。対象ごとにByteman / WireMock / Toxiproxyを選ぶ |
| API Schema / Stateful API Fuzzing | **必要なAPIから評価** | OpenAPIの品質が十分なら効率的。外部Pythonツールの運用を許容するか判断 |
| Metamorphic / Differential | **今回は対象外** | 有用だが、別の期待関係・比較対象が必要。今回の主な検討優先度ではない |
| Symbolic / Concolic | **今回は対象外・研究枠** | パス爆発・互換性・導入負担 |
| Active Automata Learning | **今回は対象外・研究枠** | 仕様抽出・リセット・抽象化のコストが高い |
| 人による探索的・ユーザビリティ評価 | **本資料の自動化対象外** | 人の判断が必要な範囲を無理に自動化しない |

### 8.2 実装の推奨順序

1. **Concurrency Testingの小規模PoC:** LincheckでJVM内の共有状態・操作競合を検証。並行してDBの同時更新テスト用Fixture・Barrier・初期状態再現を設計。
2. **MBTの技術評価:** OSMO TesterをJavaでPoCし、Java 21 / JUnit / Maven Central / レポート・カバレッジ / 実サービス・DB呼び出しの統合可否を確認。AngularはXState v5 graph + fast-checkを比較。
3. **Combinatorial Testing:** ACTSのJARを評価し、LLM生成の因子・値・制約からテストデータを出力する流れを作る。
4. **Coverage-Guided Fuzzing:** Jazzer JUnitを導入評価。初期は純粋関数・DTO変換・パーサー、次にDB Fixtureを再現できるサービスへ拡張。
5. **Fault Injection:** Bytemanで内部の失敗点、WireMockでHTTP依存、ToxiproxyでTCP障害を段階追加。

順番は全手法の価値の序列ではない。既存jqwik/PBT・Mutationを維持したうえで、まず再現困難な競合、次に業務フロー網羅、条件組合せを機械化する方針である。

---

## 9. 既知の限界と注意事項

1. **モデルの正しさは別問題:** LLMが不完全な仕様からMBTモデルを生成すれば、網羅率100%でも間違ったモデルを完全にテストするだけになる。要求ID、仕様根拠、モデルレビュー、実装との独立性を管理する。
2. **Oracle Problem:** FuzzingやPBTが大量の入力を試しても、誤った結果が正常に返るだけなら検出できない。Property・モデル・契約・不変条件を必ず持つ。
3. **コードカバレッジ≠仕様網羅:** Jazzerの新規エッジ到達とACTSのt-way網羅、MBTのtransition coverage、Mutation Scoreは異なる尺度であり、単純に足し合わせない。
4. **DB状態の再現性:** DB依存処理はファジング・Stateful Testing・Concurrency Testingに適用できるが、Rollbackだけでは独立トランザクションや外部副作用を消せない。テストデータの隔離が必須。
5. **実行コスト:** Fuzzing・Mutation・Concurrency・Fault InjectionはCPU・時間・DB資源を消費する。Pull Request時の短時間モードとNightly等の長時間探索を分け、Seed・時間・試行回数を記録する。
6. **テストが非決定的にならないようにする:** Seed、操作列、DB Fixture、障害注入条件、実行環境を保存し、失敗を再現できることを重視する。
7. **依存ライブラリの安全性・利用条件:** LLMが出力を読み取ることを前提に、ライブラリ更新・テストログ・生成Corpus・Agentの権限を分離する。jqwikは1.10以降にAnti-AI Usage Clauseが追加されたことを公式に明記している。これは単純なテスト機能の互換性ではなく、LLMを利用する開発フローとの利用条件の問題である。現在の固定バージョンを維持し、更新時は利用条件・配布物・実装変更を確認する。

---

## 10. 主要な参考情報

### 基本手法・各ライブラリ

- [jqwik User Guide - Stateful Testing（ActionChain APIはExperimental）](https://jqwik.net/docs/current/user-guide)
- [fast-check - Model-Based Testing](https://fast-check.dev/docs/guides/model-based-testing/)
- [fast-check - Race Conditions / Scheduler](https://fast-check.dev/docs/guides/race-conditions/)
- [Jazzer - JVM Coverage-Guided Fuzzing / JUnit Integration](https://github.com/CodeIntelligenceTesting/jazzer)
- [Maven Central - jazzer-junit](https://central.sonatype.com/artifact/com.code-intelligence/jazzer-junit)
- [Jazzer.js Architecture（ブラウザーは対象外）](https://github.com/CodeIntelligenceTesting/jazzer.js/blob/main/docs/architecture.md)
- [JQF + Zest - Maintained Fork](https://github.com/vlsi/jqf)
- [NIST ACTS - Downloadable Tools](https://csrc.nist.gov/projects/automated-combinatorial-testing-for-software/downloadable-tools)
- [NIST ACTS - FAQ](https://csrc.nist.gov/projects/automated-combinatorial-testing-for-software/faqs)
- [OSMO Tester](https://github.com/osmo-tool/osmo)
- [GraphWalker Java - Archived Project](https://github.com/GraphWalker/graphwalker-project)
- [GraphWalker Rust](https://github.com/GraphWalker/graphwalker-rs)
- [XState v5 - Graph and Paths](https://stately.ai/docs/xstate/v5/graph)
- [JetBrains Lincheck（公式README。2027-01-01時点のQuick Startは4.0、Kotlin DSL中心）](https://github.com/JetBrains/lincheck)
- [OpenJDK jcstress](https://openjdk.org/projects/code-tools/jcstress)
- [Byteman](https://byteman.jboss.org/)
- [Testcontainers - Toxiproxy Module](https://java.testcontainers.org/modules/toxiproxy/)
- [Schemathesis - Stateful Testing](https://schemathesis.github.io/schemathesis/explanations/stateful/)
- [Microsoft RESTler](https://github.com/microsoft/restler-fuzzer)
- [PIT Mutation Testing](https://pitest.org/)
- [StrykerJS - Angular](https://stryker-mutator.io/docs/stryker-js/guides/angular/)
- [Pact](https://docs.pact.io/)
- [Playwright Visual Comparisons](https://playwright.dev/docs/test-snapshots)
- [axe-core](https://github.com/dequelabs/axe-core)

### 採用時に再確認する項目

本資料は2027-01-01時点で参照可能な公式ドキュメント・リポジトリ・Maven Central情報を基に整理した。jqwikのStateful Testing新APIは現行ガイドでもExperimental扱いである。Lincheck 4.0の公式Quick StartはKotlin DSLを中心に説明しており、Java-onlyプロジェクトとの統合性は別途確認が必要。OSMO Tester、JQFメンテナンスフォーク、GraphWalker後継、Bytemanも、採用直前に最新版・Java 21・JUnit 5・ライセンス・依存関係・保守状況を再確認する。ツールがMaven Centralに存在することだけを、活発な保守や長期採用の保証とはみなさない。

---

## 11. 最終まとめ

LLM駆動開発におけるテスト基盤は、テストケースをLLMに大量生成させるのではなく、少数の機械可読な定義を用意し、専用エンジンが探索する構成を基本とする。

- **PBT:** 入力と一般的な性質を検証する。
- **Mutation:** テストの検出力を測る。
- **MBT:** 業務フロー・状態・遷移・要求をモデルから網羅する。
- **Combinatorial:** 条件値の相互作用をt-wayで網羅する。
- **Concurrency:** 実行順序・競合状態を機械的に探索する。
- **Coverage-Guided Fuzzing:** コード実行フィードバックを使って入力と経路を探索する。
- **Fault Injection:** 障害条件を注入して復旧・整合性を検証する。

優先して追加検討するのは **MBT、Combinatorial、Concurrency**。並行性テストは実装評価を先行させる。続いて **Jazzerによるファジング、障害注入** を段階導入する。

LLMが担当するのは仕様からのモデル・制約・Oracle作成であり、パターンの大量生成・実行・再現・網羅率計測はライブラリに委ねる。これにより、人間やLLMの個別ケース列挙に依存しない、継続的に拡張できるテスト基盤を目指す。
