---
title: "Azureの特権管理（PAM）を理解する ― Microsoft Entra PIMとSentinelの役割と使い分け"
emoji: "🔐"
type: "tech"
topics: ["azure", "security", "entraid", "sentinel", "pim"]
published: false
publication_name: cscloud_blog
---

こんにちは、CSC の [CloudFastener](https://cloud-fastener.com/) というプロダクトで TAM のポジションで働いている平木です！

Azure で共通クラウド基盤を作るとき、管理者権限をどう管理するかは必ず話題になります。そこでよく名前が挙がるのが Microsoft Entra Privileged Identity Management（以下 Entra PIM）と Microsoft Sentinel です。

ただ、この 2 つを導入すれば特権管理が完成するわけではないと考えています。先に必要な管理策を整理してから、それぞれに合う製品や機能を選ぶという順番が大切です。

今回は製品に依存しない特権管理の考え方を整理したうえで、Azure では Entra PIM と Sentinel がどこまで担えるのかを見ていきます。

:::message
**この記事の 5 行まとめ**

- 特権管理は単一の製品ではなく、複数の管理策を組み合わせて実現するものです
- Entra PIM は主に、特権の割り当て、利用条件、利用期間、申請と承認、失効を管理します
- Microsoft Sentinel は主に、特権に関連するログの監視、相関分析、脅威検知、調査、対応を担います
- 2 つは補完関係にありますが必須の組み合わせではなく、要件次第では Azure Monitor で足ります
- 認証情報、セッション、端末、非人間 ID の管理は、別の対策も検討する必要があります
:::

先に 2 つの製品の違いを並べると、次のようになります。

| 観点 | Entra PIM | Microsoft Sentinel |
|---|---|---|
| 主な問い | 誰が、いつ、どの条件で特権を使えるか | 特権まわりで何が起きたか、怪しくないか |
| 主な役割 | 利用の制御 | 監視、検知、調査、対応 |
| 単体では担わないこと | 特権で実行した操作の全体的な監視 | 特権の払い出しや承認の直接管理 |

本記事は 2026 年 12 月 23 日時点の公式ドキュメントをもとにしています。実機での検証はしていないので、導入前にはご自身の環境で確認してください。

## はじめに

Azure の共通基盤では、特権の扱いを誤ったときの影響が多くのシステムに広がります。管理グループやサブスクリプションに付けた権限は、配下のリソースに継承されるためです。

特権に関する主なリスクは次の通りです。

| リスク | 例 |
|---|---|
| 管理者アカウントの侵害 | フィッシングやトークン窃取で管理者になりすまされる |
| 過剰な権限の付与 | 参照だけでよい担当者に `Contributor` が付いている |
| 常設の高権限 | 使わない時間も `Owner` が有効なまま残る |
| 内部不正 | 正規の権限を使ってデータを持ち出す |
| 誤操作 | 検証環境のつもりで本番リソースを削除する |
| 不正な権限昇格 | ロール割り当ての権限を使い、自分に上位ロールを付ける |
| 監査証跡の不足 | 共有アカウントやログの欠落で、操作した人を特定できない |

共通基盤には、プラットフォーム管理者、各システムの運用担当者、セキュリティ担当者など、立場の異なる人が関わります。必要な権限もそれぞれ違うので、全員に強い権限を配る運用は避けたいところです。

## そもそも特権管理とは何か

この章では混同しやすい用語をそろえます。

### 用語の整理

| 用語 | 意味 |
|---|---|
| IAM（Identity and Access Management） | ID を管理し、誰が何にアクセスできるかを制御する仕組み全般 |
| PAM（Privileged Access Management） | 影響の大きい権限による操作を守るための管理全般 |
| PIM（Privileged Identity Management） | 特権の割り当てや利用資格を管理する考え方。Microsoft では製品機能の名前 |
| JIT（Just-In-Time Access） | 必要なときだけ、期限付きで権限を与える方式 |
| JEA（Just-Enough Administration / Access） | 作業に必要な分だけの権限を与える考え方。[PowerShell の機能名](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/jea/overview)でもある |
| RBAC（Role-Based Access Control） | 権限をロールにまとめ、ロールを割り当てて制御する方式 |
| Standing Privilege / Standing Access | 常に有効なまま持っている特権 |
| Zero Standing Privilege | 常設の特権を持たず、必要なときだけ付与する状態を目指す考え方 |

PAM と PIM の定義や機能範囲は、業界で完全には統一されていません。PIM を PAM の一部とする説明もあれば、製品ごとに線引きが違う場合もあります。

本記事では、次の 3 つを分けて扱います。

1. 特権 ID と権限の管理（誰にどの特権を持たせるか）
2. 特権を利用するときのアクセス管理（いつ、どの条件で使えるか）
3. 利用後を含む監視（何が行われたか、不審な点はないか）

この整理では全体を PAM と呼び、1 と 2 の一部を支える Microsoft の機能が Entra PIM、という位置付けにします。JIT は 2 を実現する方式の 1 つです。

### 特権を持つ主体

特権を持つ主体には、次のようなものがあります。

- クラウド管理者
- OS の `root` や `Administrator`
- データベース管理者
- ネットワーク管理者
- サービスアカウント
- サービスプリンシパル（アプリケーションが Microsoft Entra ID 上で使う ID）
- マネージド ID（Azure が認証情報を管理してくれるアプリ用の ID）
- CI/CD パイプライン

本記事の中心は Microsoft Entra ロールと Azure RBAC ロールを使う人間の管理者です。それ以外は関連する領域として後半で触れます。

## 一般的な特権管理に必要な機能

ここでは製品を離れて、特権管理で検討する機能を 6 つの領域に分けます。

根拠にするのは [NIST SP 800-53 Rev.5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)、[CIS Controls v8.1](https://www.cisecurity.org/controls/cis-controls-list)、[Microsoft Cloud Security Benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/overview)（以下 MCSB）です。

この 6 分類は本記事独自の整理で、いずれかのフレームワークの公式分類ではありません。また、すべての環境ですべてが必須という意味でもありません。

```mermaid
flowchart LR
    A["1. 特権ID・権限の管理<br/>誰に何を持たせるか"] --> B["2. 利用制御<br/>いつ使えるか"]
    B --> C["3. 認証・認証情報の保護<br/>本人か"]
    C --> D["4. アクセス・セッション管理<br/>どこから、どう使うか"]
    D --> E["5. 監視・監査・対応<br/>何が起きたか"]
    E --> F["6. ガバナンス・改善<br/>今も適切か"]
    F -.見直し.-> A
```

| 領域 | 目的 | 代表的な管理策 | 具体的な対策 |
|---|---|---|---|
| 特権 ID・権限の管理 | 特権の所在を把握し、最小限にする | NIST AC-2、AC-6 / CIS 5、6.8 / MCSB PA-1、PA-3、PA-7 | 棚卸し、管理用アカウントの分離、ロール設計、過剰権限の削減、入社・異動・退職への追従 |
| 特権の利用制御 | 使える時間と条件を絞る | NIST AC-2、AC-6 / CIS 6 / MCSB PA-2 | 常設特権の削減、JIT、申請と承認、理由の記録、チケット連携、期間制限、自動失効 |
| 認証・認証情報の保護 | なりすましと認証情報の漏えいを防ぐ | NIST IA-2、IA-5 / CIS 6.5 | MFA、フィッシング耐性のある認証、条件付きアクセス、シークレット保管、ローテーション、長期認証情報の削減 |
| アクセス・セッションの管理 | 接続経路と操作中の振る舞いを管理する | NIST AC-17 / CIS 12.8 / MCSB PA-6 | 経路の制限、管理者専用端末、アクセスの中継、録画と監視、コマンド制御、セッションの終了 |
| 監視・監査・インシデント対応 | 不正に気付き、後から追えるようにする | NIST AU-2、AU-6、AU-9、IR-4 / CIS 8 / MCSB LT-1〜LT-6 | 割り当てと昇格の履歴、操作ログ、ログ保管と保護、検知、相関分析、調査、対応 |
| ガバナンス・継続的な改善 | 管理策が効き続けるようにする | NIST AC-5、CA-7 / CIS 6.1、6.2 / MCSB PA-4、PA-5 | アクセスレビュー、職務分離、承認者の管理、緊急アクセス、例外管理、継続評価 |

表の対応付けは、検討の手がかりを示すためのものです。対応付けができても、規格への準拠を満たしたことにはなりません。

MCSB は v1 が正式版で、後継の [v2 はプレビュー](https://learn.microsoft.com/en-us/security/benchmark/azure/overview)です。表の PA と LT の番号は両方で共通するものを使っています。

### 特権 ID・権限の管理

最初に必要なのは棚卸しです。どのアカウントが、どの範囲に、どのロールを持つのかが分からないと、削減も監視も始められません。

日常業務用のアカウントと管理者用のアカウントは分けます。メールや Web を使うアカウントが特権も持っていると、フィッシングの影響がそのまま管理操作に及びます。

### 特権の利用制御

必要な権限を持つ人でも、常に有効である必要はありません。作業するときだけ有効にすれば、アカウントが侵害されたときに悪用できる時間を短くできます。

### 認証・認証情報の保護

特権を持つ人の認証はフィッシング耐性のある方式（パスキーや証明書ベース認証など）を優先したいところです。アプリケーションや自動化では、長期間有効なパスワードやキーを持たない構成を目指します。

### 特権アクセス・セッションの管理

権限が正しくても、マルウェアに感染した端末から管理操作をすれば危険です。どの端末から、どの経路で接続し、接続中に何をできるようにするかを管理します。

### 監視・監査・インシデント対応

「特権が有効になった記録」と「その特権で何をしたかの記録」は別のものです。両方を集めて初めて、利用の妥当性を確認できます。

### ガバナンス・継続的な改善

異動や体制変更で、必要な権限は変わります。定期的に見直し、申請する人、承認する人、監査する人が同一にならないようにします。

## Azure における特権管理の対象

Azure には主に 2 つの権限体系があります。この違いを押さえると、後の PIM の説明が分かりやすくなります。

```mermaid
flowchart TB
    subgraph Entra["Microsoft Entraロール（ディレクトリの管理）"]
        T["テナント<br/>ユーザー、グループ、アプリ、認証設定"]
    end
    subgraph Azure["Azure RBACロール（Azureリソースの管理）"]
        MG["管理グループ"] --> SUB["サブスクリプション"]
        SUB --> RG["リソースグループ"]
        RG --> R["リソース"]
    end
    T -."アクセス昇格の操作をした場合のみ".-> MG
```

### Microsoft Entra ロール

Microsoft Entra ID（Microsoft の ID 基盤）や関連サービスを管理するためのロールです。

| ロール | 主にできること |
|---|---|
| `Global Administrator` | テナントのほぼすべての管理 |
| `Privileged Role Administrator` | ロールの割り当てと PIM の管理 |
| `Security Administrator` | セキュリティ関連の設定の管理 |
| `User Administrator` | ユーザーやグループの管理 |

### Azure RBAC ロール

仮想マシンやストレージなど、Azure リソースへのアクセスを管理するためのロールです。

| ロール | 主にできること |
|---|---|
| `Owner` | リソースの管理と、ロールの割り当て |
| `Contributor` | リソースの管理（ロールは割り当てられない） |
| `User Access Administrator` | アクセス権の管理 |
| `Reader` | 参照 |
| サービス固有のロール | `Virtual Machine Contributor` など、対象を絞った操作 |
| カスタムロール | 自分で操作を定義 |

割り当ては管理グループ、サブスクリプション、リソースグループ、リソースの 4 階層に対して行い、[下位の階層に継承されます](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)。

### 2 つの権限体系の違い

`Global Administrator` であっても、[既定では Azure リソースへのアクセス権を持ちません](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles)。すべてのリソースの `Owner` に自動でなるわけではないということです。

ただし `Global Administrator` は[アクセス昇格の操作](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin)で、ルートスコープの `User Access Administrator` を自分に付与できます。そこから Azure のロールを割り当てられるので、この操作は監視の対象にしてください。

また、PIM で `Global Administrator` を無効化しても、この昇格は自動では解除されません。使い終わったら明示的に外す必要があります。

### 管理プレーンとデータプレーン

Azure ではリソースの設定を変える権限（管理プレーン）と、中のデータを扱う権限（データプレーン）が[分かれている場合があります](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions)。

Blob Storage が分かりやすい例です。`Owner` は、Microsoft Entra 認証では既定で Blob を読めません。読むには `Storage Blob Data Reader` などのデータ用ロールが必要です。

ただし `Owner` はストレージアカウントキーを取得できるため、キーによるアクセスを許可していればデータに到達できます。「データ用ロールがないから読めない」とは言い切れないので、共有キーの無効化もあわせて検討します。

Key Vault でもアクセスポリシー方式では `Contributor` などが[自分にデータへのアクセスを付与できます](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-access-policy)。Azure RBAC 方式を使うと、この経路を避けやすくなります。

## Microsoft Entra PIM とは

[Entra PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) は特権ロールなどを「必要なときに、条件を満たした人が、期限付きで使う」ようにするサービスです。常設の特権を減らすことが目的です。

利用の流れは次の通りです。管理者があらかじめ利用資格を割り当て、利用者が必要なときに有効化（アクティベーション）します。有効化の条件はロールごとのポリシーで決め、期限が来ると権限は自動で外れます。

### 管理できる対象

正式提供（GA）されている主な対象は次の 3 つです。

| 種類 | 管理対象 | 利用シーン | 相違点 |
|---|---|---|---|
| PIM for Microsoft Entra roles | Entra ロール | ユーザー管理やセキュリティ設定の作業 | テナント内のロールが対象 |
| PIM for Azure resources | Azure RBAC ロール | 本番リソースの変更作業 | スコープごとに設定する |
| PIM for Groups | グループのメンバーシップと所有権 | 複数の権限をまとめて有効化する | グループを経由して権限が付く |

このほかに[アプリロールを対象にする機能](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/concept-pim-for-app-roles)や、エージェント ID への対応がプレビューとして公開されています。機能の説明ページでは、プレビューの利用に Microsoft 365 E7 が必要とされています。ページによって記載に違いがあるため、試す場合は確認してください。

### Eligible と Active

PIM で最初につまずきやすいのがこの違いです。

| 用語 | 意味 |
|---|---|
| Eligible assignment | ロールを有効化できる資格がある状態。まだ権限は使えない |
| Active assignment | 権限が実際に有効な状態 |
| Activation | Eligible の人が、一時的に Active になる操作 |
| Permanent assignment | 期限を設けない割り当て |
| Time-bound assignment | 開始と終了の期限がある割り当て |

```mermaid
stateDiagram-v2
    [*] --> Eligible : 資格を割り当てる
    Eligible --> Active : 有効化（条件を満たす）
    Active --> Eligible : 有効化の期限切れ、または手動で無効化
    Eligible --> [*] : 資格の期限切れ、または削除
```

混同しやすいのは 2 種類の期限です。

例えば担当者 A に、本番サブスクリプションの `Contributor` を「3 か月間の Eligible」として割り当てたとします。この 3 か月は資格の有効期間で、その間ずっと権限が使えるわけではありません。

A が作業日に「2 時間」で有効化すると、その 2 時間だけ Active になります。2 時間が過ぎると Eligible に戻り、3 か月が過ぎると資格そのものがなくなります。

有効化の最大時間はロールのポリシーで [1 〜 24 時間](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)の範囲で設定します。

### 主要機能

有効化の条件はロールごとのポリシーで[設定します](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-configure-role-settings)。MFA や承認は設定した場合の条件で、すべての構成で必ず行われるわけではありません。

表に出てくる条件付きアクセスは、ユーザーや端末、場所などの条件に応じてサインインを制御する Entra ID の機能です。認証コンテキストは、条件付きアクセスのポリシーを特定の操作に結び付ける仕組みで、PIM ではロールの有効化に適用できます。

| 機能 | 運用でできること | 低減するリスク |
|---|---|---|
| JIT アクセスと Eligible の付与 | 平常時は権限を持たせず、資格だけを渡す | 常設特権の悪用、誤操作 |
| 特権の有効化 | 作業の直前に本人が有効化する | 不要な時間の権限保持 |
| 申請と承認 | 指定した承認者の許可を必須にする | 単独判断での高権限の利用 |
| MFA | 有効化時に多要素認証を求める | パスワード漏えいによる悪用 |
| 条件付きアクセスの認証コンテキスト | 有効化時だけ、認証強度や端末などの条件を追加する | 弱い認証や管理外の端末からの有効化 |
| 利用理由の必須化 | 有効化の目的を記録する | 目的の分からない利用 |
| チケット番号の入力 | 作業の根拠となる番号を記録する | 監査時に根拠を追えない |
| 最大時間と自動失効 | 作業に合わせた時間で自動的に外す | 権限の外し忘れ |
| メール通知 | 割り当てや有効化を関係者に知らせる | 変化の見落とし |
| アクセスレビュー | 資格や割り当てが必要かを定期的に確認する | 不要な権限の残存 |
| 監査ログ | 割り当て、申請、承認、有効化を追跡する | 証跡の不足 |
| セキュリティアラート | 管理上の問題を検出して表示する | 設定不備や PIM 外の割り当て |

注意したい点を 3 つ補足します。

1 つ目は MFA です。セッション内で既に強い認証や MFA を済ませていると、[追加の操作が出ないことがあります](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)。毎回の再認証が必要なら、認証コンテキストと条件付きアクセスのサインイン頻度「毎回」を組み合わせます。その場合も、直後の有効化には 10 分間の猶予があります。

2 つ目は認証コンテキストの適用範囲です。条件が確認されるのは有効化のときなので、有効化後の利用端末も制限するなら、別の条件付きアクセスポリシーが必要です。

3 つ目は承認者です。Entra ロールは承認者を指定しないと `Privileged Role Administrator` と `Global Administrator` が既定の承認者になります。Azure リソースと Groups は指定が必須です。承認の依頼は 24 時間で期限切れになり、自分の申請は自分で承認できません。

[セキュリティアラート](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-configure-security-alerts)には、PIM の外で割り当てられたロール、使われていない特権、多すぎる `Global Administrator` などがあります。

Azure リソース側にも、所有者が多すぎるといった[アラート](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-configure-alerts)があります。ただし PIM 外の割り当てのアラートは、管理グループ、リソースグループ、リソースのスコープへの割り当てでは発生しません。

### PIM for Groups の利用

[PIM for Groups](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/concept-pim-for-groups) を使うと、ネットワーク管理者、サブスクリプション管理者、本番環境運用といった役割ごとのグループで特権を扱えます。

方法は大きく 2 つあります。

| 方法 | ロールの割り当て | 利用者が有効化するもの | 向いている場面 |
|---|---|---|---|
| ロールを Eligible にする | グループ（またはユーザー）にロールを Eligible で割り当てる | ロール | ロールごとに承認や時間を変えたい |
| メンバーシップを Eligible にする | グループにロールを Active で割り当てる | グループへの参加 | 関連する複数の権限を一度に使いたい |

後者は 1 回の有効化で複数の権限がそろうので便利です。その分、グループに権限を足すほど 1 回で得られる範囲が広がります。役割と環境でグループを分け、割り当てを定期的に見直してください。

利用時の主な条件も挙げておきます。

- 動的メンバーシップのグループと、オンプレミスから同期したグループは対象外です
- グループに Entra ロールを割り当てる場合は、ロール割り当て可能なグループとして作成します
- Azure ロールだけを付ける場合でも、高権限ならロール割り当て可能なグループを検討します。通常のグループは `Groups Administrator` などの Entra ロールでメンバーを変更できるため、昇格の経路になり得ます
- SharePoint、Exchange、Purview 系のロールは、反映に時間がかかる場合があるためロール側の有効化が案内されています
- Entra ロールにつながるグループでは、承認の必須化が推奨されています

Azure SQL などではグループに権限を与えておけば、PIM for Groups で間接的に JIT を実現できます。ただし PIM が管理するのはグループへの参加で、DB 固有のアカウントやパスワードではありません。

### 実現できないことと注意点

PIM を入れる前に、次の点を押さえておく必要があります。

- **ロール設計は別途必要です。** 広すぎるロールは JIT にしても広すぎるままです
- **常設の Active は自動ではなくなりません。** 既存の割り当てを Eligible に切り替える作業が必要です
- **PIM 外の経路も管理が必要です。** 直接の割り当て、グループ経由、アプリの権限なども確認します
- **操作の全記録ではありません。** PIM の監査ログに残るのは、主に割り当てや有効化の記録です。Azure リソースロールでは[有効化していた期間のリソース操作](https://learn.microsoft.com/en-us/azure/active-directory/privileged-identity-management/azure-pim-resource-rbac)も参照できますが、VM 内やデータの操作までは網羅せず、ログの保管や検知の代わりにもなりません
- **汎用のパスワード Vault ではありません。** OS のローカル管理者や DB 管理者の認証情報は直接管理しません
- **期限切れは接続の切断と同じではありません。** VM への接続中セッションは[そのまま残る可能性があります](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-connect-virtual-machine-my-access)
- **反映と失効には遅れがあります。** アプリのキャッシュや発行済みトークンの影響を受けます。Azure RBAC の変更は[反映に最大 10 分](https://learn.microsoft.com/en-us/azure/role-based-access-control/troubleshooting)かかる場合があります
- **ポリシーは継承されません。** Azure リソースのロール設定はロールとリソースの組み合わせごとで、[下位のスコープには引き継がれません](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-configure-role-settings)

チケット番号の欄は情報を記録するだけで、ITSM（IT サービス管理ツール）側の承認状況との整合は確認されません。

厳密に確認したい場合は、有効化の前に独自の REST API を呼ぶ [custom extensions](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/privileged-identity-management-custom-extensions) が使えます。2026 年 11 月に GA した機能で、ID Governance か Entra Suite のライセンスが必要です。ライセンスの一覧ページには、本記事の執筆時点でプレビュー表記が残っていました。

非人間 ID の扱いも人とは異なります。サービスプリンシパルとマネージド ID は有効化の操作ができないため、[Eligible な割り当てを作れません](https://learn.microsoft.com/en-us/azure/role-based-access-control/pim-integration)。期限付きの Active 割り当ては可能です。

エージェント ID には Azure ロールを API で自己有効化できる[プレビュー機能](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-activate-your-roles)があります。非人間 ID の対応は変化が速いので、設計時点の仕様を確認してください。

### セッション関連の新機能

PIM と Azure Bastion（VM への RDP / SSH 接続を中継するサービス）を組み合わせた機能が追加されています。いずれも執筆時点では[プレビュー](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)です。

- セッションの分析と、録画を参照する画面
- Bastion の RDP / SSH セッションの確認と切断
- My Access からのロール有効化と VM への接続

このうちセッションの分析は、ロールのライフサイクルと接続を対象にするもので、VM 内で実行したコマンドは対象外です。

一方、Bastion 自体の[セッション録画](https://learn.microsoft.com/en-us/azure/bastion/session-recording)は Premium SKU で利用できます。ネイティブクライアントや Microsoft Entra ID 認証の RDP は録画できません。GA の PIM 単体で汎用的な録画やコマンド制御ができるわけではありません。

## Microsoft Sentinel とは

[Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview) は、Microsoft のクラウドネイティブな SIEM で、SOAR の機能も備えています。

Azure ポータルでの Sentinel の利用は [2027 年 3 月 31 日で終了し、以降は Microsoft Defender ポータルのみ](https://learn.microsoft.com/en-us/azure/sentinel/overview)になります。これから設計する場合は、Defender ポータルでの運用を前提にするのがよいです。

### SIEM と SOAR

| 用語 | 意味 |
|---|---|
| SIEM（Security Information and Event Management） | ログを集めて分析し、脅威を検知して調査を支える仕組み |
| SOAR（Security Orchestration, Automation and Response） | 検知後の通知や対処を連携させて自動化する仕組み |
| ログ収集 | 各システムのログを 1 か所に取り込むこと |
| 相関分析 | 複数のログを、ユーザーや時刻などでつなげて見ること |
| 検知ルール | どの条件を満たしたら知らせるかの定義 |
| インシデント | 調査が必要な事象をまとめた管理単位 |
| Playbook | 対応手順を自動実行するワークフロー |

ログを保管して検索できるだけの仕組みでは、何かを調べたい人が自分で探しにいくことになります。SIEM は検知ルールで能動的に異常を見つけ、担当者を割り当てて対応の状態まで管理する点が違います。

### 特権管理で使う主な機能

| 機能 | 概要 | 特権管理での活用 |
|---|---|---|
| Data Connector | ログの取り込み口 | Entra や Azure のログを集める |
| ログの収集・検索と KQL | クエリ言語でログを検索、集計する | 特定ユーザーの有効化と操作を調べる |
| Analytics Rules | 定期実行などで条件を評価する検知ルール | PIM 外の割り当てを検知する |
| アラート・インシデント管理 | 検知結果をまとめて管理する | 担当、重要度、対応状況を記録する |
| Workbooks | ダッシュボード | 有効化の件数や傾向を可視化する |
| Hunting | 仮説を立てて能動的に調べる | 時間外の有効化を定期的に確認する |
| UEBA | ユーザーなどの普段の行動との違いを分析する | 管理者の普段と違う動きを見つける |
| Threat Intelligence | 脅威情報を取り込み照合する | 管理操作の送信元が既知の悪性 IP かを調べる |
| Automation Rules | インシデントの作成時などに処理を実行する | 担当の割り当て、重要度の変更、Playbook の起動 |
| Playbooks | Azure Logic Apps で作る自動化 | 通知、チケット作成、アカウントの無効化 |

公式ドキュメントでは新しい検知ルールの作成先として Defender ポータルの Custom detections も案内されています。Custom detections は、KQL のクエリをもとに検知ルールを作る Defender ポータルの機能です。

Playbook のテンプレートは[プレビュー](https://learn.microsoft.com/en-us/azure/sentinel/automation/automate-responses-with-playbooks)です。また、Defender ポータルでは Fusion など一部のルール種別が使えないため、[利用できる検知の種類](https://learn.microsoft.com/en-us/azure/sentinel/threat-detection)は事前に確認してください。

### 特権管理で利用するログ

Azure のログは Azure Monitor という監視基盤の Log Analytics ワークスペースに集めて分析できます。Sentinel もこのワークスペースを利用します。

| ログの種類 | 記録される情報 | 用途 | 取り込み方法 | 注意点 |
|---|---|---|---|---|
| Microsoft Entra Audit Logs（`AuditLogs`） | ディレクトリの変更、PIM の割り当てや有効化 | 特権の付与と昇格の追跡 | Entra ID コネクタ | Azure リソースの操作内容は含まない |
| Microsoft Entra Sign-in Logs（`SigninLogs` など） | サインインの結果、場所、端末、リスク | 有効化前後の認証の確認 | Entra ID コネクタ | 出力には Entra ID P1 か P2 が必要。非対話型などは別テーブル |
| Azure Activity Log（`AzureActivity`） | Azure の管理プレーンの操作 | リソース変更やロール割り当ての確認 | 診断設定（Azure Policy で構成） | 読み取りやデータプレーンは基本的に対象外 |
| Azure Resource Logs（`StorageBlobLogs` など） | リソース内の操作 | データへのアクセスの確認 | リソースごとの診断設定 | 既定では収集されない。量に注意 |
| Entra ID Protection（`AADUserRiskEvents`、`SecurityAlert` など） | リスクの検出 | 侵害が疑われる管理者の特定 | Entra ID コネクタ、各アラートのコネクタ | リスクの詳細には上位ライセンスが必要な場合がある |
| OS・アプリ・DB の監査ログ（`SecurityEvent`、`Syslog` など） | OS や DB 内の操作 | 特権で何をしたかの確認 | Azure Monitor Agent、診断設定など | 監査の有効化を別途設計する |
| Defender 製品のアラート（`SecurityAlert`） | 各製品の検知結果 | 端末やワークロードの侵害との関連付け | Defender XDR コネクタなど | 製品ごとのライセンスが必要 |

サービスプリンシパルとマネージド ID のサインインは、それぞれ `AADServicePrincipalSignInLogs` と `AADManagedIdentitySignInLogs` に[分かれます](https://learn.microsoft.com/en-us/azure/sentinel/connect-azure-active-directory)。

[Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log) には特に注意が必要です。

- 主に管理プレーンの操作を記録し、読み取り操作は基本的に記録しません
- Azure Resource Manager が認証や認可の段階で拒否した要求は、記録されません
- データプレーンの操作や OS 内のコマンドは含まれません
- Azure 側の保持期間は 90 日です

PIM のイベントは、Entra ロールと Azure リソースロールの両方が `AuditLogs` に[記録されます](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-audit-activities)。例えば有効化の完了は `Add member to role completed (PIM activation)` です。

一方で、PIM による Azure ロールの有効化が Activity Log にどう現れるかは、今回調べた範囲の公式ドキュメントでは確認できませんでした。検知ルールを作る前に、実際のログで確認してください。

### 特権管理における検知例

検知の設計例を整理すると次の通りです。

| 検知内容 | 必要な理由 | 必要なログ | 判定の考え方 | 検知後の確認 |
|---|---|---|---|---|
| 通常使わない時間帯の有効化 | 侵害や不正の兆候になり得る | `AuditLogs` | 有効化の時刻を業務時間と比較する | 作業予定、チケット、本人への確認 |
| 高権限ロールの新規割り当て | 影響範囲が広い | `AuditLogs`、`AzureActivity` | 対象ロールの一覧に一致する割り当て | 実行者、付与先、承認の有無 |
| PIM を経由しない直接付与 | 利用制御を迂回される | `AuditLogs`、`AzureActivity` | 実行元が PIM でない割り当て | 意図した例外か、割り当ての取り消し要否 |
| PIM のポリシー設定変更 | 承認や MFA の条件が弱まる | `AuditLogs` | `Update role setting in PIM` などを抽出する | 変更前後の値、変更申請 |
| 不審なサインイン後の有効化 | 侵害されたアカウントの昇格の可能性 | `SigninLogs`、`AuditLogs` | リスクのあるサインインから一定時間内の有効化 | 端末、IP、MFA の状況、以降の操作 |
| 緊急アクセスアカウントの利用 | 平常時は使わない | `SigninLogs`、`AuditLogs` | 該当アカウントのサインインや操作すべて | 緊急事態の有無、利用者、実施内容 |
| 有効化後の重要なリソース変更 | 昇格を使った破壊や持ち出し | `AuditLogs`、`AzureActivity` | 有効化した人が期間内に行った重要操作 | 申請理由と操作内容の一致 |
| 監査ログやセキュリティ設定の変更 | 検知を妨害される | `AzureActivity`、`AuditLogs` | 診断設定や検知ルールの削除、無効化 | 変更の根拠、欠落した期間のログ |

次に、公開されているコンテンツを確認します。Microsoft が運営する GitHub の [Azure-Sentinel リポジトリ](https://github.com/Azure/Azure-Sentinel)を調べました。コミュニティサポートのものも含まれ、置かれている場所によって扱いが違います。

- Content hub のソリューション：Sentinel からインストールして使う分析ルール
- ハンティングクエリ：人が調査に使うもので、そのままではアラートを出さない
- `Detections` フォルダのみ：リポジトリで公開されているが、ソリューションには含まれていないもの

| 検知内容 | 見つかったコンテンツ | 区分 |
|---|---|---|
| 時間外の有効化 | `Privileged Identity Management role activation outside business hours` | ハンティングクエリ |
| 高権限ロールの新規割り当て | `User Assigned New Privileged Role`、`New User Assigned to Privileged Role`（Entra）、`Suspicious granting of permissions to an account`（Azure） | ソリューション |
| PIM を経由しない付与 | `Privileged Role Assigned Outside PIM`、`NRT Privileged Role Assigned Outside PIM`（Entra ロール向け） | ソリューション |
| PIM の設定変更 | `Changes to PIM Settings`、`Detect PIM Alert Disabling activity` | `Detections` のみ |
| 不審なサインイン後の有効化 | この流れに一致するものは確認できませんでした | カスタムルールで作成 |
| 緊急アクセスアカウントの利用 | `Break-glass account sign-in detected` | ハンティングクエリ |
| 有効化後のリソース変更 | 確認できませんでした | カスタムルールで作成 |
| ログ設定の変更 | `Azure Diagnostic settings removed from a resource` | `Detections` のみ |

名前が合っていても、対象範囲は想定より狭い場合があります。

- `User Assigned New Privileged Role` と `New User Assigned to Privileged Role` の対象は Entra ロールです。さらに、ロール名に `Admin` を含むものに限られます
- `Privileged Role Assigned Outside PIM` は付与先がユーザーの場合が対象で、グループやサービスプリンシパルは別途考慮が必要です
- `Suspicious granting of permissions to an account` は、普段と違う送信元からのまとまった権限付与（既定では 5 件以上）を見るものです。単発の `Owner` 付与は検知しません
- 時間外の有効化と `Changes to PIM Settings` は `RoleManagement` カテゴリに絞っています。Azure リソースロール（`ResourceManagement`）のイベントは対象外です
- `Break-glass account sign-in detected` は、`BreakGlassAccounts` というウォッチリスト（照合用の一覧）の作成が前提です

つまり、本番の Azure ロールを対象にした検知は、カスタムルールで作る部分が多くなります。Sentinel とは別に、PIM のセキュリティアラートも PIM 外の割り当てなどを標準で検出するので、あわせて使えます。

このほか、`Global Administrator` のアクセス昇格を検知する `Azure RBAC (Elevate Access)` がソリューションにあります。もとになる Entra 監査ログの記録は[プレビュー](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin)です。

コネクタを有効にしただけでは、これらの検知はそろいません。ルールの有効化、対象ロールや時間帯の調整、テストが必要です。

時間外のハンティングクエリは時刻が UTC 固定で、抽出する操作名も現在の一覧とは表記が異なります。利用前に、JST への調整と実際のログとの一致を確認してください。

不審なサインイン後の有効化をカスタムルールにする場合、例えば次のような KQL が出発点になります。実環境では未検証のサンプルです。

```kql
let riskySignins =
    SigninLogs
    | where TimeGenerated > ago(1d)
    | where RiskLevelDuringSignIn in ("medium", "high")
    | project SigninTime = TimeGenerated, UserId, IPAddress, RiskLevelDuringSignIn;
AuditLogs
| where TimeGenerated > ago(1d)
| where LoggedByService == "PIM"
| where OperationName == "Add member to role completed (PIM activation)"
| extend UserId = tostring(InitiatedBy.user.id)
| join kind=inner riskySignins on UserId
| where TimeGenerated between (SigninTime .. (SigninTime + 8h))
| project SigninTime, ActivationTime = TimeGenerated, UserId,
    IPAddress, RiskLevelDuringSignIn, TargetResources
```

`RiskLevelDuringSignIn` の値を使うには、Entra ID Protection を利用できるライセンスが必要です。また `SigninLogs` は対話型サインインのログなので、非対話型を含める場合は別のテーブルも参照します。

### Sentinel による対応

検知した後は、次のような対応ができます。

1. セキュリティ担当者に Teams やメールで通知する
2. インシデントを作成し、担当者と重要度を設定する
3. 利用者のサインインや、対象リソースの操作を追加で調査する
4. ITSM にチケットを作成する
5. Playbook で封じ込めを行う

封じ込めとしては、アカウントの無効化、セッションの失効、ロール割り当ての削除などが考えられます。これらは Sentinel を導入するだけで自動実行されるものではありません。

実現には Playbook の作成、呼び出す API への権限、Playbook を起動するための[ロール設定](https://learn.microsoft.com/en-us/azure/sentinel/automation/automate-responses-with-playbooks)が必要です。外部サービスを使う場合は、その接続も用意します。

また、セッションを失効させても、発行済みのアクセストークンがすぐに使えなくなるとは限りません。

自動対応には誤検知で正規の作業を止めるリスクもあります。通知やチケット作成は自動にして、アカウント停止などは人の承認を挟む、という分け方から始めるのがよいと思います。自動化に使う ID 自体が強い権限を持つ点にも注意してください。

## 特権管理の機能と Entra PIM・Sentinel の対応

先ほどの 6 領域を軸に、2 つの製品の対応範囲を整理します。評価は私の整理で、次の 4 段階です。

- 直接：主要機能として直接対応する
- 連携：追加の設定や連携で対応する
- 限定：限定的、間接的に対応する
- 対象外：基本的に対象外

| 領域 | 機能 | PIM | Sentinel | その他の関連サービス | 補足・制約 |
|---|---|---|---|---|---|
| ID・権限 | 特権の棚卸し | 直接 | 限定 | Entra ID、Azure RBAC | PIM で確認できる範囲外の権限もある |
| ID・権限 | ロール設計と最小権限 | 限定 | 限定 | Azure RBAC | 設計そのものは人の作業 |
| ID・権限 | 過剰権限の削減 | 連携 | 限定 | アクセスレビュー | Sentinel は検知できても付与は防げない |
| ID・権限 | ライフサイクル管理 | 限定 | 対象外 | Entra ID Governance | 人事情報との連携は別に設計する |
| 利用制御 | JIT と自動失効 | 直接 | 対象外 | Defender for Servers の JIT VM アクセス | JIT VM アクセスはポート開放の制御で、ロールの昇格ではない |
| 利用制御 | 申請、承認、理由の記録 | 直接 | 対象外 | Entra ID Governance | ポリシー設定が必要 |
| 利用制御 | チケット連携 | 連携 | 連携 | ITSM、Logic Apps | 有効化前の検証は PIM の custom extensions |
| 認証 | MFA と条件付きアクセス | 連携 | 対象外 | Conditional Access | 実際の強制は Entra ID 側 |
| 認証 | フィッシング耐性認証 | 連携 | 対象外 | Entra ID、Intune | 認証方法の展開が必要 |
| 認証 | 認証情報の保管と更新 | 対象外 | 限定 | Key Vault、Managed Identities | Sentinel はアクセスの監視まで |
| セッション | 経路の制限と中継 | 限定 | 対象外 | Azure Bastion、Intune | ネットワーク設計も必要 |
| セッション | 録画と監視 | 限定 | 限定 | Azure Bastion Premium | PIM からの参照はプレビュー |
| セッション | コマンド実行制御 | 対象外 | 対象外 | OS の機能、専用 PAM 製品 | Sentinel は収集できたログの検知まで |
| 監視・対応 | 割り当てと昇格の履歴 | 直接 | 連携 | Azure Monitor、Log Analytics | PIM の監査履歴の参照は過去 30 日 |
| 監視・対応 | 操作ログの収集と保管 | 限定 | 連携 | Azure Monitor、Log Analytics | ログがない操作は分析できない |
| 監視・対応 | 脅威検知と相関分析 | 限定 | 直接 | Entra ID Protection、Defender | PIM のアラートは管理上の問題が中心 |
| 監視・対応 | 調査とインシデント対応 | 限定 | 直接 | Logic Apps | 自動対応には設定と権限が必要 |
| ガバナンス | アクセスレビュー | 直接 | 対象外 | Entra ID Governance | 対象によりライセンスが異なる |
| ガバナンス | 職務分離 | 限定 | 限定 | Azure RBAC | 組織の役割分担が前提 |
| ガバナンス | 緊急アクセスと例外管理 | 限定 | 連携 | Entra ID、Azure Monitor | 緊急アクセスは PIM の有効化に依存させない |

役割分担を図にすると、次のようになります。

```mermaid
flowchart LR
    U["管理者"] -->|有効化を申請| PIM["Entra PIM<br/>利用制御"]
    PIM -->|期限付きでロールを付与| RES["Entra ID / Azureリソース"]
    U -->|操作| RES
    PIM -->|監査ログ| LOG["Log Analytics<br/>ワークスペース"]
    RES -->|操作ログ| LOG
    LOG --> SEN["Sentinel<br/>検知・調査・対応"]
    SEN -->|通知・インシデント| SOC["セキュリティ担当者"]
```

## Entra PIM と Sentinel を組み合わせた運用例

本番の Azure リソースを管理する場面を例に、時系列で見ていきます。

```mermaid
sequenceDiagram
    actor Op as 運用担当者
    participant PIM as Entra PIM
    actor Ap as 承認者
    participant Az as 本番リソース
    participant Log as Log Analytics
    participant Sen as Sentinel
    Note over Op,Az: 平常時は参照などの最小限の権限のみ
    Op->>PIM: ロールの有効化を申請（理由、チケット番号）
    PIM->>Op: 設定に応じてMFAを要求
    PIM->>Ap: 設定に応じて承認を依頼
    Ap->>PIM: 承認
    PIM->>Az: 期限付きでロールを有効化
    Op->>Az: 設定を変更
    PIM-->>Log: 申請・承認・有効化の監査ログ
    Az-->>Log: Activity Log、リソースログ
    Sen->>Log: 検知ルールで分析
    opt ルールに合致した場合
        Sen->>Sen: アラート、インシデントを作成
    end
    PIM->>Az: 期限が来たらロールを失効
    Note over PIM,Sen: 必要に応じて監査、調査、アクセスレビュー
```

担当は次のように分かれます。申請から失効までは PIM、ログの出力は各サービス、収集は診断設定やコネクタ、分析と対応は Sentinel です。

なお、ログの到着と検知ルールの実行には時間差があります。Sentinel の検知は操作を事前に止める仕組みではありません。

### 不審なサインイン後の有効化

異常系の例として、普段と違う場所からのサインインにリスクが検出され、その 20 分後に同じユーザーが本番の `Contributor` を有効化したとします。

1. Sentinel のカスタムルールがこの順序を検知し、インシデントを作成する
2. 担当者がサインインの詳細と、PIM の申請理由やチケット番号を確認する
3. 本人に、別の連絡手段で作業の有無を確認する
4. 身に覚えがなければ、アカウントの無効化、セッションの失効、ロールの無効化を行う
5. 有効化されていた期間の `AzureActivity` とリソースログを確認する

そもそも有効化させないために、条件付きアクセスでリスクの高いサインインを制限することも大切です。検知はその次の備えです。

### ログを関連付けるときの注意

調査では、ユーザーのオブジェクト ID、ロール、対象スコープ、時刻の範囲が手掛かりになります。PIM 内のイベントをつなぐ際は、申請の ID も使えます。

ただし、複数のログで同じ `CorrelationId` が使える保証はありません。同じ人が同じ期間に複数の権限を持つ場合もあるため、すべての操作を特定の有効化に一意に紐付けられるとも限りません。

「この時間帯に、この権限を持つ人が行った操作」として確認し、申請理由と照らし合わせる形が現実的だと思います。

## Sentinel は特権管理に必須なのか

必須ではありません。監視の要件によって選びます。

### 比較する 3 つの構成

- 構成 A（Entra PIM と基本的なログ・監査機能）：PIM で一時的な権限付与と申請・承認を行い、PIM の監査履歴や Activity Log を人が確認する
- 構成 B（Entra PIM と Azure Monitor / Log Analytics）：A に加えてログを集約し、長期保管、KQL での分析、アラート通知を行う
- 構成 C（Entra PIM と Microsoft Sentinel）：B の基盤の上で、セキュリティ運用向けの検知、インシデント管理、自動対応を行う

| 観点 | 構成 A | 構成 B | 構成 C |
|---|---|---|---|
| 特権の統制 | PIM | PIM | PIM |
| ログの保管 | 各サービスの保持期間内 | 要件に合わせて長期保管 | 要件に合わせて長期保管 |
| ログ分析 | ポータルでの確認が中心 | KQL で横断的に分析 | KQL に加え調査用の機能 |
| セキュリティ監視 | 定期的な目視と通知メール | 自分で作るアラートが中心 | 検知コンテンツを活用 |
| 高度な脅威検知 | PIM のアラート程度 | ルールを自作すれば一部可能 | UEBA や脅威情報を活用 |
| インシデント管理 | 別の仕組みが必要 | 別の仕組みが必要 | 備わっている |
| 対応の自動化 | 別の仕組みが必要 | アクショングループと Logic Apps など | Automation Rules と Playbooks |
| 運用の複雑さ | 低い | 中程度 | 高くなりやすい |
| 費用上の考慮 | PIM のライセンス | 取り込み、保持、アラートの評価 | 取り込み、保持、Logic Apps、運用人員 |
| 適した場面 | 小規模で、定期確認で足りる | 特定の操作の通知と証跡の保管が目的 | SOC（監視を担うチーム）で多様なログを統合監視する |

構成 A で注意したいのは保持期間です。PIM の監査履歴の参照は[過去 30 日](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-use-audit-log)、Entra のログの保持は[ライセンスにより 7 日か 30 日](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention)です。

Azure Monitor にも KQL による[ログ検索アラート](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-types)や、[アクショングループ](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)を使った自動処理の連携があります。違いは「ログを検索できるか」ではありません。

Sentinel はその基盤を活かしながら、検知コンテンツ、インシデント管理、調査、SOAR といったセキュリティ運用向けの機能を加えるものです。選ぶときは、これを使う体制があるかどうかが判断の基準になります。

Microsoft の緊急アクセスの[ガイダンス](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)でも、監視には Azure Monitor、Sentinel、その他のツールを使えるとされています。

一方で、[MCSB](https://learn.microsoft.com/en-us/security/benchmark/azure/mcsb-logging-threat-detection) ではログの集約と分析の手段の 1 つとして、[Zero Trust のガイダンス](https://learn.microsoft.com/en-us/security/zero-trust/security-concept-privileged-access)では特権の監視ツールの例として、Sentinel が挙げられています。PIM と Sentinel の併用は公式ガイダンスに沿った構成ですが、それは広く普及していることを意味するわけではありません。

既に別の SIEM を運用している企業では、PIM を含むログをそちらに集約する方法もあります。Entra の診断設定で Event Hubs に出力すれば、外部の製品に連携できます。

## ライセンスと料金

正確な見積もりではなく、どこで費用が発生するかを整理します。

### Entra PIM

PIM、PIM for Groups、PIM の認証コンテキスト連携には、[Entra ID P2、Entra ID Governance、Entra Suite のいずれか](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals)が必要です。条件付きアクセス自体は P1 から利用でき、リスクベースのポリシーは P2 が必要です。Microsoft 365 E5 には P2 が含まれます。ID Governance は P1 か P2 を前提とする追加ライセンスです。

ライセンスを考慮する対象は、管理者だけではありません。

- Eligible や期限付きの割り当てを持つユーザー
- 承認者
- アクセスレビューのレビュアー
- アクセスレビューの対象ユーザー

custom extensions や、セッション関連のプレビュー機能などは、P2 だけでは利用できません。

ライセンスが失効したときの挙動にも注意が必要です。Eligible な割り当ては削除され、期限付きの Active な割り当ては[無期限の Active に変わります](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals)。一時的だったはずの特権が残り続けるので、ライセンスの更新管理も特権管理の一部になります。

### Microsoft Sentinel

[Sentinel の費用](https://learn.microsoft.com/en-us/azure/sentinel/billing)は主に次の要素で決まります。

- データの取り込み量（従量課金か、一定量を約束するコミットメントレベル）
- データの保管先（検知に使う分析層と、長期保管向けのデータレイク層）
- 保持期間と、データレイクでの検索などの処理
- Logic Apps などの追加サービス

Azure Activity Log などは、取り込みが無料のデータです。一方、Entra ID の監査ログやサインインログの生データは課金対象です。分析層のデータは、90 日までの保持が無料です。

Microsoft 365 E5 などを対象の契約で利用していると、Entra のログなどに使える[データ量の特典](https://azure.microsoft.com/en-us/pricing/offers/sentinel-microsoft-365-offer)があります。

2 種類のライセンス要件は混同しないでください。PIM を使うための条件と、サインインログを出力するための条件（Entra ID P1 か P2）は別のものです。監査ログの出力はどの Entra ID のエディションでも可能です。

Sentinel を使うと必ず高額になるわけではありません。どのログを、どれだけの量、どの期間保管し、どう運用するかで変わります。単価はリージョンや契約で異なるため、[料金ページ](https://www.microsoft.com/en-us/security/pricing/microsoft-sentinel/)で確認してください。

## Entra PIM と Sentinel だけでは不足する領域

専用の PAM 製品が扱う機能と比べると、次の領域は別の対策が必要です。

| 不足しやすい領域 | Azure で補える範囲 | 残りやすい課題 |
|---|---|---|
| 共有特権アカウントの認証情報 | 個人アカウントへの置き換え、Key Vault での保管 | 貸し出しや返却の管理 |
| パスワード Vault | Key Vault でシークレットを保管 | 利用者向けの払い出し画面や、接続への自動入力 |
| パスワードの自動ローテーション | Key Vault と Azure Functions、Windows のローカル管理者は [Windows LAPS](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) | 機器や DB ごとの実装 |
| セッションの中継と録画 | Azure Bastion（録画は Premium） | ネイティブクライアントや他のプロトコル、SaaS の操作 |
| OS 内のコマンド実行制御 | OS の `sudo` や PowerShell JEA など | 一元的な管理と記録 |
| 異種プラットフォームの横断管理 | Azure Arc などで一部を統合 | 他クラウド、ネットワーク機器、レガシーシステム |
| 非人間 ID の特権管理 | マネージド ID、ワークロード ID フェデレーション | 棚卸し、過剰権限の削減、所有者の管理 |
| ITSM との申請・承認連携 | custom extensions、Logic Apps | 作り込みと保守 |

Key Vault には、キーと証明書を自動ローテーションする組み込みの仕組みがあります。シークレットを自動ローテーションするには、[Azure Functions などを使った実装](https://learn.microsoft.com/en-us/azure/key-vault/general/autorotation)が必要です。Key Vault は専用 PAM 製品のパスワード Vault やセッション管理をすべて代替するものではありません。

非人間 ID では、そもそも長期の認証情報を持たないことが有効です。Azure 上のアプリは[マネージド ID](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)、GitHub Actions などの外部からは[ワークロード ID フェデレーション](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)を検討します。認証情報がなくても、付与した権限が過剰であればリスクは残ります。

Azure が中心で、管理対象が Azure のリソースと Microsoft のサービスに収まる環境なら、標準機能の組み合わせで多くをカバーできると思います。

オンプレミス、マルチクラウド、レガシーシステムをまたいで共有アカウントや録画の要件がある場合は、CyberArk や BeyondTrust などの専用 PAM 製品も選択肢になります。

Microsoft の[特権アクセス戦略のガイダンス](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-identity-access-privileged-strategy)でも、PIM や PAM のソリューションは有用ですが、それだけでは十分でないとされています。

## Azure 共通基盤における設計と運用の考慮事項

[Cloud Adoption Framework の ID とアクセス管理の設計ガイダンス](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/identity-access-landing-zones)を参考に整理します。承認の分け方や段階的な導入の例は、私の提案です。

構成のイメージは次の通りです。ランディングゾーンとはワークロードを載せるために整えた Azure 環境のことです。

```mermaid
flowchart TB
    subgraph ID["Microsoft Entra ID"]
        G["役割ごとのグループ<br/>PIM / 条件付きアクセス"]
    end
    subgraph MG["管理グループ配下"]
        PF["プラットフォーム<br/>サブスクリプション"]
        WL["ワークロード<br/>サブスクリプション"]
    end
    subgraph MON["監視（管理担当を分離）"]
        LAW["Log Analytics<br/>ワークスペース"]
        SEN["Sentinel（必要な場合）"]
        IMM["不変ストレージ（要件に応じて）"]
    end
    G -->|プラットフォーム管理者| PF
    G -->|ワークロード管理者| WL
    ID -->|監査・サインインログ| LAW
    PF -->|Activity Log・リソースログ| LAW
    WL -->|Activity Log・リソースログ| LAW
    LAW --> SEN
    LAW -.データエクスポート.-> IMM
```

### 権限・ロール設計

- プラットフォーム管理者と、ワークロード管理者の役割を分ける
- 割り当てはユーザーではなくグループに行い、ランディングゾーンと環境ごとに分ける
- ワークロードの割り当ては、サブスクリプションやリソースグループのスコープを基本にする
- `Owner` と `User Access Administrator` は最小限にし、PIM で管理する
- `Global Administrator` は 5 人を超えないようにする
- 組み込みロールを優先し、足りない場合にカスタムロールを使う
- ロールの割り当てを委任する場合は、条件を付けて付与できる範囲を絞る

常設にするのは参照系の権限までにして、変更系は一時的な権限にする、という分け方が分かりやすいと思います。

### 利用申請と承認の設計

すべての作業に承認を求めると、承認待ちで作業が止まり、承認も形式的になりがちです。リスクに応じて分ける例は次の通りです。

| 区分 | 例 | 付与の方式 | 利用条件の例 |
|---|---|---|---|
| 通常権限 | リソースの参照、監視の確認 | 常設（Active） | サインイン時の条件付きアクセス |
| 自己有効化できる権限 | 担当システムの `Virtual Machine Contributor` | Eligible | MFA、理由、最大 4 時間 |
| 承認が必要な高権限 | 本番の `Owner`、`Global Administrator` | Eligible | MFA、理由、チケット番号、承認、最大 2 時間 |

時間の値は一例です。あわせて次の点を決めておきます。

- 承認者は誰か（不在時に備えて複数人にする）
- 申請の単位（ロール単位か、グループ単位か）
- 夜間や休日の緊急作業をどう承認するか
- ITSM のチケットとどう突き合わせるか
- 承認にかかる時間と運用負荷が許容できるか

### 監視と監査の設計

- 収集するログを、検知と調査の目的から選ぶ
- 法令や社内規程に合わせて保持期間を決める
- 監視対象のロール、スコープ、アカウントを定義する
- 検知ルールごとに、対応者と対応手順を決める
- 誤検知の除外には理由と期限を付ける
- 基盤の管理者が監査ログを単独で削除できないようにする

ログの保護には注意が必要です。Log Analytics は追記型ですが、削除の機能もあり、ワークスペースのロックは解除できます。改ざん耐性が強く求められる場合は、[不変ストレージへのエクスポート](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/best-practices-security)を検討します。

### 緊急アクセスの設計

PIM、MFA、条件付きアクセスの障害や設定ミスで、管理者が誰も入れなくなる事態に備えます。[緊急アクセスアカウント](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)は通常の JIT 対象とは扱いを変えます。

- クラウド専用の `*.onmicrosoft.com` のアカウントを 2 つ以上用意する
- `Global Administrator` を Eligible ではなく、永続の Active で割り当てる
- パスキー（FIDO2）か証明書ベースの認証を使う
- サインインを制限する条件付きアクセスのポリシーから除外する
- すべてのサインインと操作をアラートにする
- 少なくとも 90 日ごとに、利用できることを確認する

条件付きアクセスから除外しても、[Azure の管理操作への必須 MFA](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication) は適用されます。認証手段を用意していないと、いざというときに使えないので注意してください。

### 段階的な導入

次の順序は Microsoft の公式な成熟度モデルではなく、本記事での導入例です。

| 段階 | 内容 |
|---|---|
| Phase 1 | 特権アカウントと権限の棚卸し、緊急アクセスの整備 |
| Phase 2 | Entra PIM による常設特権の削減と利用制御 |
| Phase 3 | 監査ログの集約と、必要なログの監視 |
| Phase 4 | Sentinel などによる脅威検知とインシデント対応の高度化 |
| Phase 5 | アクセス経路、認証情報、セッション、非人間 ID への追加対策 |

緊急アクセスを Phase 1 に入れているのは、PIM へ切り替える前に、管理者が入れなくなった場合の手段を確保するためです。監査ログの保持は Phase 2 と並行して始めると、切り替え時の記録も残せます。

## まとめ

今回は Azure の特権管理を Entra PIM と Microsoft Sentinel の役割から整理しました。

まず、どの特権を、誰に、どの条件で使わせ、何を監視するのかという要件を明確にすることが大切だと考えています。

Entra PIM は特権の利用制御を担う有力な選択肢です。Sentinel は利用状況の監視、脅威検知、調査、対応を補完します。監視の要件によっては、Azure Monitor などで足りる場合もあります。

認証情報やセッションまで含めた包括的な PAM には、他の管理策や製品が必要になることがあります。そして共通基盤では製品の導入だけでなく、運用の設計と職務分離が欠かせません。

この記事がどなたかの役に立つと嬉しいです。
