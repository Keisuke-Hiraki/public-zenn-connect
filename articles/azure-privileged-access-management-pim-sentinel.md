---
title: "Azure の特権管理の考え方と Entra PIM・Sentinel の役割を整理してみた"
emoji: "🔐"
type: "tech"
topics: ["azure", "security", "entraid", "sentinel", "pim"]
published: false
publication_name: cscloud_blog
---

こんにちは、CSC の [CloudFastener](https://cloud-fastener.com/) というプロダクトで TAM のポジションで働いている平木です！

Azure で共通クラウド基盤を作るとき、管理者権限をどう管理するかは必ず話題になります。

今回はこれから特権管理を検討する方向けに、一般的な考え方と Azure での役割分担を整理します。取り上げる製品は、よく名前が挙がる Microsoft Entra Privileged Identity Management（以下 Entra PIM）と Microsoft Sentinel です。

:::message
**この記事の 4 行まとめ**

- 特権管理は単一の製品ではなく、複数の管理策を組み合わせて実現します
- Entra PIM は主に誰が、いつ、どのような条件で特権を使えるかを管理します
- Microsoft Sentinel は主に不審な操作の監視、分析、対応を担います
- Sentinel は必須ではなく、監視の要件によっては Azure Monitor などでも対応できます
:::

本記事は 2026 年 12 月 23 日時点の公式ドキュメントをもとにしています。実機での検証はしていないので、導入前にはご自身の環境で確認してください。

## はじめに

Azure の共通基盤では多くのシステムを 1 つの仕組みの上で管理します。上位の階層に付けた権限は配下のリソースにも引き継がれるため、扱いを誤ったときの影響が広がります。

特権管理が必要になる背景は、主に次の 4 つです。

| 起こり得ること | 例 |
|---|---|
| 管理者アカウントの侵害 | なりすました攻撃者が、設定の変更やデータの持ち出しを行う |
| 過剰な権限 | 参照できれば十分な人が、変更や削除もできる |
| 誤操作 | 検証環境のつもりで、本番のリソースを削除する |
| 内部不正 | 正規の権限を使って、データを持ち出す |

共通基盤には立場の異なる多くの人が関わります。全員に強い権限を配るのではなく、必要な人が必要な範囲で使える状態を作ることが大切です。

## そもそも特権管理とは

この章では特権とは何か、そして何を管理するのかを整理します。

### 特権の例

特権とは、悪用や誤操作をしたときの影響が大きい権限のことです。例えば次のようなものがあります。

- サーバーの `Administrator` や `root`
- クラウド環境の管理者権限
- 他のユーザーに権限を付与できる権限
- 顧客情報などの重要なデータを閲覧できる権限

設定を変更できる権限だけが特権ではありません。参照だけの権限でも、重要なデータを読めるなら注意が必要です。

### 押さえておきたい用語

特権管理でよく出てくる用語は次の 5 つです。

| 用語 | 意味 |
|---|---|
| IAM（Identity and Access Management） | ID を管理し、誰が何にアクセスできるかを制御する仕組み全般 |
| PAM（Privileged Access Management） | 特権を安全に使うための管理全般 |
| PIM（Privileged Identity Management） | 特権の割り当てや利用資格を管理する考え方。Microsoft では製品機能の名前 |
| JIT（Just-In-Time） | 必要なときだけ、期限を決めて権限を使えるようにする方式 |
| RBAC（Role-Based Access Control） | 権限をロール（役割）にまとめ、ロールを割り当てて制御する方式 |

PAM と PIM の範囲は業界で完全には統一されていません。本記事では全体を PAM と呼び、その一部を支える Microsoft の機能が Entra PIM という位置付けにします。

### 6 つの機能領域

特権管理は権限を絞るだけでは完結しません。[NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)、[CIS Controls](https://www.cisecurity.org/controls/cis-controls-list)、[Microsoft Cloud Security Benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/overview) などを参考に、本記事では 6 つに分けて整理します。

これは本記事独自の整理で、いずれかのフレームワークの公式分類ではありません。

```mermaid
flowchart TB
    GOV["ガバナンス・継続的な改善"]
    AUTH["認証・認証情報の保護"]
    subgraph MAIN["特権そのものの管理"]
        A["特権 ID・権限の管理"] --- B["特権の利用制御"] --- C["特権アクセス・セッションの管理"]
    end
    MON["監視・監査・インシデント対応"]
    GOV -->|全体に適用| MAIN
    AUTH -->|全体を保護| MAIN
    MAIN -->|記録を確認| MON
    MON -.見直し.-> GOV
```

| 機能領域 | 目的 | 代表的な対策 |
|---|---|---|
| 特権 ID・権限の管理 | 誰がどの特権を持つかを把握し、最小限にする | 棚卸し、管理者用アカウントの分離、ロール設計 |
| 特権の利用制御 | 使える時間と条件を絞る | JIT、申請と承認、期限による自動失効 |
| 認証・認証情報の保護 | なりすましを防ぐ | MFA（多要素認証）、パスワードや鍵の保管と更新 |
| 特権アクセス・セッションの管理 | 接続の経路と操作中の行動を管理する | 管理用端末、接続の中継、録画 |
| 監視・監査・インシデント対応 | 不正に気付き、後から追えるようにする | ログの保管、検知、調査 |
| ガバナンス・継続的な改善 | 管理策が効き続けるようにする | 定期的な見直し、職務分離、例外の管理 |

職務分離とは申請する人と承認する人を分けるなど、1 人で一連の操作を完結できないようにすることです。

## 特権管理にはどのような方法があるのか

次に、特権を実際にどう持たせるかを見ていきます。

### 権限を付与する 3 つの方式

権限の持たせ方は大きく次の 3 つに分けて考えられます。

| 方式 | 仕組み | メリット | 注意点 | 適用場面の例 |
|---|---|---|---|---|
| 常設権限 | 権限を有効なまま持ち続ける | すぐに使えて、運用が単純 | 侵害や誤操作の影響がいつでも出る | 影響が限定的で、日常的に使う権限 |
| JIT（自己有効化） | 利用資格を持つ人が、必要なときに自分で有効にする | 有効な時間が短く、承認待ちがない | 本人のアカウントが侵害されると、有効化される恐れがある | 操作範囲が限定され、第三者の承認を省略してもリスクを許容できる作業 |
| JIT（承認あり） | 第三者の承認を経て有効になる | 1 人の判断では使えない | 承認待ちや、形だけの承認が起こり得る | 影響が特に大きい高権限 |

### JIT と承認は別の考え方

JIT は「必要なときだけ有効にする」という考え方で、第三者の承認が必須という意味ではありません。

すべての利用に承認を求めると、作業が遅れたり、内容を確認せずに承認する運用になったりする可能性があります。権限のリスクに応じて、自己有効化と承認を使い分けることが考えられます。

### 常設権限を認めるかの判断

常設の特権を減らすことは重要ですが、すべての権限を一律に JIT にする必要はありません。私は次の観点で判断するのがよいと考えています。

- 権限の強さ：権限の付与や削除までできるか
- 対象範囲：一部のリソースか、基盤全体か
- 情報の機密性：機密データや重要な認証情報を取得できるか
- 事業影響：悪用されたとき、事業にどの程度の影響が出るか
- 利用頻度や業務上の制約：有効化の手間や待ち時間を、業務が許容できるか

最後の観点は運用方法を選ぶための材料です。よく使う権限や急いで使う権限だからといって、権限そのもののリスクが下がるわけではありません。

リスクが高いのに常設にせざるを得ない場合は、監視を厚くするなど別の対策を組み合わせます。

### 組み合わせて使う方法

付与の方式とは別の観点として、次のような方法もあります。

| 方法 | 概要 |
|---|---|
| 認証情報の貸し出し | 保管した管理者アカウントのパスワードなどを、必要なときに借りて使う |
| セッションの中継 | 中継点を経由して接続させ、経路の制限や記録を行う |
| 緊急アクセス | 通常の仕組みが使えないときのために、専用の手段を用意しておく |

例えば、JIT で権限を有効にして、接続はセッションの中継を通す、といった組み合わせができます。

緊急アクセスは、認証の仕組みの障害などで管理者が誰も入れなくなる事態への備えです。通常の JIT とは別の例外として扱い、保管と監視を厳しくします。

### 人間以外の ID

アプリケーションや自動化の処理も、サービスアカウントなどの ID で強い権限を使います。このような非人間 ID は都度申請して承認を待つ運用に向きません。

必要最小限の権限にする、長期間有効なパスワードや鍵を持たせない、利用状況と所有者を定期的に確認する、といった方法で管理します。

## Microsoft Entra PIM とは

[Entra PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) は Azure などの特権を「必要な人が、条件を満たして、期限付きで使う」ようにする機能です。先ほどの整理では主に利用制御を担います。

### 管理対象になる 2 種類のロール

Azure まわりの管理者権限は次の 2 つに分かれています。

| 種類 | 管理するもの | ロールの例 |
|---|---|---|
| Microsoft Entra ロール | ユーザー、グループ、アプリ、認証の設定など | `Global Administrator`、`User Administrator` |
| Azure RBAC ロール | 仮想マシンやストレージなどの Azure リソース | `Owner`、`Contributor`、`Reader` |

Microsoft Entra ID は Microsoft の ID 基盤です。Entra PIM は両方のロールを扱えます。

Azure RBAC ロールを例にすると、`Reader` はリソースの参照、`Contributor` はリソースの作成や変更、削除ができます。`Owner` はそれらに加えて[他のユーザーへのロールの割り当て](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)ができます。

同じロールでも、サブスクリプションやリソースグループなど、[割り当てる範囲（スコープ）](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)が広いほど、影響が及ぶリソースも増えます。

### 主な機能

Entra PIM でできる主なことは次の通りです。MFA や承認などの条件はロールごとの[設定](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-configure-role-settings)で決めます。

| 機能 | できること |
|---|---|
| JIT での有効化 | 平常時は利用資格だけを持たせ、作業の前に権限を有効にする |
| 申請と承認 | 指定した承認者の許可を必須にする |
| MFA | 有効化のときに多要素認証を求める |
| 利用理由の記録 | 何のために使うのかを入力させる |
| 利用時間の制限と自動失効 | 決めた時間が過ぎると権限を外す |
| アクセスレビュー | 利用資格や割り当てがまだ必要かを定期的に確認する |
| 監査履歴 | 割り当て、申請、承認、有効化を後から確認する |

Entra PIM にも、PIM を経由しないロールの割り当てなどを検出する[セキュリティアラート機能](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-configure-security-alerts)があります。複数のサービスのログを横断して不審な操作を分析する場合は、Sentinel などの監視基盤を活用します。

### Eligible と Active の違い

PIM で最初につまずきやすいのがこの 2 つの違いです。

- Eligible：権限を有効化できる資格がある状態。この時点では権限を使えない
- Active：権限が実際に使える状態

例えば担当者 A に、本番環境の `Contributor` を「3 か月間の Eligible」として割り当てたとします。3 か月は資格の有効期間で、その間ずっと権限が使えるわけではありません。

A が作業日に「2 時間」で有効化すると、その 2 時間だけ Active になります。2 時間が過ぎると Eligible に戻り、3 か月が過ぎると資格そのものがなくなります。

```mermaid
stateDiagram-v2
    [*] --> Eligible : 資格を割り当てる（例 3 か月）
    Eligible --> Active : 作業の前に有効化（例 2 時間）
    Active --> Eligible : 2 時間が過ぎると戻る
    Eligible --> [*] : 3 か月で資格が終了
```

Eligible を経由せず、最初から Active で割り当てることもできます。Active の割り当てには永続と期限付きがあるため、Active がすべて常設権限というわけではありません。常設権限にあたるのは、期限のない Active の割り当てです。期限付きの Active も期間中は有効なままなので、同じように注意が必要です。

前の章で紹介した 3 つの運用方式を Entra PIM に当てはめると、次のようになります。

| 運用方式 | Entra PIM での実現方法 |
|---|---|
| 常設権限 | 永続的な Active の割り当て |
| JIT（自己有効化） | Eligible の割り当てと、承認を必須としない有効化ポリシー |
| JIT（承認あり） | Eligible の割り当てと、承認を必須とする有効化ポリシー |

### 複数の権限をまとめて使う

[PIM for Groups](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/concept-pim-for-groups) を使うと、グループへの参加を一時的に有効化できます。グループに権限をまとめておけば、1 回の有効化で関連する複数の権限を使えます。

便利な一方で、1 回で得られる権限の範囲は広くなります。グループの役割は絞って設計してください。

### PIM を使うときの注意

導入前に、次の 4 点を押さえておく必要があります。

- **PIM を入れるだけでは常設特権はなくなりません。** 既存の常設の割り当ては、Eligible への切り替えが必要です
- **ロールや権限の設計は別途必要です。** 広すぎる権限は JIT にしても広すぎるままです
- **有効化の履歴と操作の履歴は別です。** 監査履歴で分かるのは主に「誰がいつ有効化したか」で、操作内容は各サービスのログで確認します
- **権限の失効は接続の切断ではありません。** 仮想マシンに接続中のセッションは失効後も[残る可能性があります](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-connect-virtual-machine-my-access)

## Microsoft Sentinel とは

[Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview) は、セキュリティ監視や脅威検知、インシデント対応を行うサービスです。特権管理の専用製品ではなく、SIEM と SOAR と呼ばれる種類の製品です。

- SIEM（Security Information and Event Management）：さまざまなログを集めて分析し、脅威の検知と調査を支える仕組み
- SOAR（Security Orchestration, Automation and Response）：検知後の通知や対処を連携させ、自動化する仕組み

### 特権管理での役割

特権管理では、特権が使われた前後に何が起きたかを監視するために Sentinel を使います。

| 機能 | 特権管理での使い方 |
|---|---|
| ログの集約 | 認証、有効化、リソース操作の記録を 1 か所に集める |
| 相関分析 | 複数のログを利用者や時刻でつなげて確認する |
| 不審な操作の検知 | ルールに合う動きがあれば知らせる |
| インシデントの管理と調査 | 担当者と対応状況を管理し、関連する記録を調べる |
| 通知や対応の自動化 | 担当者への通知や、定型の対処を自動で実行する |

インシデントの担当者の割り当てやステータスの変更は、Sentinel の[自動化ルール](https://learn.microsoft.com/en-us/azure/sentinel/automate-incident-handling-with-automation-rules)だけで行えます。外部サービスと連携した対処などには、Playbook（対応手順を自動実行する仕組み）を活用できます。Playbook の実行には、必要な権限の設定も行います。誤検知で正規の作業を止めないよう、アカウントの停止などは人の確認を挟むのがよいと思います。

### 代表的なログ

Sentinel は Azure の監視基盤 Azure Monitor の Log Analytics ワークスペース（ログを保管して検索する場所）に集めたログを分析します。

特権管理で使う代表的なログは次の 4 つです。

| ログ | 主に記録されること |
|---|---|
| Entra 監査ログ | ユーザーやロールの変更、PIM の割り当てや有効化 |
| Entra サインインログ | 誰が、いつ、どこからサインインしたか |
| Azure Activity Log | Azure リソースの作成、変更、削除などの管理操作 |
| Azure リソースログ | ストレージのデータへのアクセスなど、リソース内の操作 |

PIM の記録は Azure リソースのロールを有効化した場合も [Entra 監査ログに残ります](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-audit-activities)。

[Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log) は読み取りや仮想マシン内のコマンドを基本的に記録しません。また、リソースログは収集の設定をしないと残りません。

### 検知の例

特権に関しては、例えば次のような検知が考えられます。

| 検知の例 | 気にする理由 | 主に使うログ |
|---|---|---|
| 通常使わない時間帯の特権有効化 | 侵害や不正の兆候になり得る | Entra 監査ログ |
| 高権限ロールの新規割り当て | 影響範囲が広い | Entra 監査ログ、Activity Log |
| 不審なサインイン後の特権有効化 | 乗っ取られたアカウントの可能性がある | サインインログ、Entra 監査ログ |
| 緊急アクセスアカウントの利用 | 平常時は使わないはず | サインインログ、Entra 監査ログ |
| 特権有効化後の重要な設定変更 | 申請と違う作業の可能性がある | Entra 監査ログ、Activity Log |

必要なログがなければ検知はできません。Sentinel を有効にするだけではなく、ログの収集とルールの設定、環境に合わせた調整が必要です。公開されている検知ルールには対象が限られるものもあるので、内容を確認して使います。

## Entra PIM と Sentinel の役割分担

ここまでの内容を機能領域に当てはめて整理します。

### 機能ごとの担当

「◯」は主要機能として対応するもの、「△」は限定的な対応や他の仕組みとの連携が必要なもの、「✗」は対象外です。分類は私の整理で、プレビューの機能は含めていません。

| 機能領域 | 機能 | Entra PIM | Microsoft Sentinel |
|---|---|---|---|
| ID・権限 | 特権の割り当ての管理 | ◯ | △（変更を検知） |
| ID・権限 | ロールと最小権限の設計 | ✗ | ✗ |
| 利用制御 | JIT と自動失効 | ◯ | ✗ |
| 利用制御 | 申請と承認 | ◯ | ✗ |
| 認証 | MFA | △（有効化時に要求） | ✗ |
| セッション | 接続の中継と録画 | ✗ | ✗ |
| 監視・対応 | 複数ログを横断した分析と脅威検知 | ✗ | ◯ |
| 監視・対応 | 調査とインシデント対応 | ✗ | ◯ |
| ガバナンス | アクセスレビュー | ◯ | ✗ |

ロールの設計はどちらの製品も代わりにやってくれません。誰にどこまでの権限が必要かは、自分たちで決めることになります。

### 本番環境の設定を変更する例

担当者が本番環境のネットワーク設定を変更する場面を考えます。`Network Contributor` ロールを Eligible で割り当て、承認を必須にしている想定です。

PIM の記録と Activity Log は、事前にログの保管先（Log Analytics ワークスペース）へ送る設定をしておきます。

```mermaid
sequenceDiagram
    autonumber
    actor Op as 担当者
    participant PIM as Entra PIM
    actor Ap as 承認者
    participant Az as 本番リソース
    participant Log as ログの保管先
    participant Sen as Sentinel
    Note over Op,Az: 平常時は参照などの必要最低限の権限だけ
    Op->>PIM: 作業理由を添えて有効化を申請
    PIM->>Op: MFA を要求
    PIM->>Ap: 承認を依頼
    Ap->>PIM: 申請内容を確認して承認
    PIM->>Az: 2 時間だけ権限を有効化
    Op->>Az: ネットワーク設定を変更
    PIM-->>Log: 申請、承認、有効化の記録
    Az-->>Log: 変更操作の記録
    Sen->>Log: ルールに合う不審な操作がないか確認
    PIM->>Az: 手動の無効化か期限到来で失効
    Note over Op,Log: 必要に応じて申請内容と実際の操作を照合
```

承認者は申請の理由と対象が作業予定と合っているかを確認します。Sentinel は通常使わない時間帯の有効化など、設定したルールに合う動きを検知し、設定に応じてアラートやインシデントを作成します。セキュリティ担当者はそれを作業予定と照らして調べます。

ログ同士が一対一で自動的に紐付くとは限りません。照合では、実行者、時刻、対象リソースを手がかりにします。

また、ログの到着とルールの実行には時間差があります。Sentinel の検知は操作を事前に止める仕組みではありません。

### 利用後の 3 つの確認

次の 3 つの確認は似ていますが、目的が違います。

| 確認 | 目的 |
|---|---|
| 特権利用後の操作確認 | 申請した内容の通りに作業したかを確かめる |
| セキュリティ監視 | 不審な動きや攻撃の兆候を見つける |
| アクセスレビュー | その人に利用資格がまだ必要かを見直す |

大まかには、Entra PIM が「誰が、いつ、どのような条件で特権を使えるか」を管理し、Sentinel が「特権で何が行われたか、不審な点はないか」を監視する、という分担です。

## 両製品だけで特権管理は実現できるのか

最後に、製品を選ぶときに出やすい 2 つの疑問に答えます。

### Sentinel は特権管理に必須なのか

必須ではありません。監視の要件と運用体制に合わせて、例えば次の 3 つの構成から選びます。

| 構成 | できること | 適した利用シーン |
|---|---|---|
| Entra PIM と標準の監査機能 | 一時的な権限付与と承認を行い、監査履歴や Activity Log を人が確認する | 小規模で、定期的な確認で足りる |
| Entra PIM と Azure Monitor / Log Analytics | 上に加えて、ログの長期保管、分析、アラート通知を行う | ログを長く残したい、特定の操作を通知したい |
| Entra PIM と Microsoft Sentinel | 複数ログの相関分析、インシデント管理、自動対応まで行う | 多様なログを横断して監視し、対応する体制がある |

Azure Monitor でも[ログをもとにしたアラート](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-types)を作れます。Sentinel はそこに、セキュリティ運用向けの検知や調査の機能を加えるものです。

例えば、特定の管理者ロールが付与されたことをメールで通知するだけなら、Azure Monitor でも対応できます。

一方、不審なサインイン、特権の有効化、その後の重要な設定変更を関連付けて調査し、担当者の割り当てや対応状況の管理まで行いたい場合は、Sentinel の活用が選択肢になります。

1 つ目の構成では保持期間に注意してください。PIM の監査履歴を画面で参照できるのは[過去 30 日](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-use-audit-log)、Entra のログの保持は[ライセンスにより 7 日か 30 日](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention)です。また、Activity Log の保持期間は [90 日](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log)です。

すでに別の SIEM で監視しているなら、PIM を含むログをそちらに集約する方法もあります。

Microsoft の[特権アクセスに関する Zero Trust のガイダンス](https://learn.microsoft.com/en-us/security/zero-trust/security-concept-privileged-access)では、PIM などによる利用の制御と、Sentinel のような監視ツールへのログ送信がどちらも示されています。2 つの組み合わせは公式ガイダンスに沿った選択肢ですが、必須の構成や市場の標準というわけではありません。

費用面では、PIM には [Microsoft Entra ID P2 などの対象ライセンス](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals)が必要です。[Sentinel の費用](https://learn.microsoft.com/en-us/azure/sentinel/billing)は主に取り込むログの種類やデータ量、保持期間に応じて発生します。

### PIM と Sentinel だけでは不足する機能

この 2 つでは扱わない管理策もあります。関連する Azure のサービスで、一部を補えます。

| 不足する機能 | 補う手段の例 | 残る課題 |
|---|---|---|
| 特権アカウントのパスワード管理 | Azure Key Vault での保管 | 貸し出しや返却の管理 |
| パスワードの自動ローテーション | Key Vault と処理の[実装](https://learn.microsoft.com/en-us/azure/key-vault/general/autorotation) | 対象の機器やシステムごとの作り込み |
| セッションの中継と録画 | Azure Bastion（仮想マシンへの接続を中継。[録画](https://learn.microsoft.com/en-us/azure/bastion/session-recording)は上位の Premium SKU） | 仮想マシン以外への接続や操作 |
| OS 上のコマンド実行制御 | OS の `sudo` などの機能 | 一元的な管理と記録 |
| 非人間 ID の管理 | [Managed Identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)（Azure 上のアプリが認証情報を自分で持たずに済む） | 権限の絞り込みと棚卸し |

オンプレミスや複数のクラウドをまたいで共有アカウントを管理したい、接続の録画が幅広く必要、といった要件があれば、専用の PAM 製品も選択肢になります。

Microsoft の[特権アクセス戦略のガイダンス](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-identity-access-privileged-strategy)でも、PIM や PAM の製品は有用ですが、それだけでは十分でないとされています。

## まとめ

今回は特権管理の基本的な考え方と、Azure での Entra PIM と Microsoft Sentinel の役割を整理しました。

- まず、管理対象の特権と必要な管理策を整理する
- 権限のリスクと業務の要件に応じて、常設、自己有効化、承認を選ぶ
- Entra PIM は主に特権の利用制御を担う
- Sentinel は主に特権利用の監視、検知、対応を担う
- 監視の要件によっては、Azure Monitor などでも対応できる
- 特権管理全体を実現するには、必要に応じて他の管理策も組み合わせる

まずは、誰がどの特権を持っているのかを棚卸しするところから始めるのがおすすめです。

この記事がどなたかの役に立つと嬉しいです。
