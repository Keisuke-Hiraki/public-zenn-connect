---
title: "SCP でリージョン制限した環境でも、制限対象リージョンで GuardDuty を有効化すべき理由"
emoji: "🛡️"
type: "idea"
topics: ["aws", "guardduty", "securityhub", "organizations", "scp"]
published: false
publication_name: cscloud_blog
---

こんにちは、CSC の [CloudFastener](https://cloud-fastener.com/) というプロダクトで TAM のポジションで働いている平木です！

AWS は GuardDuty を全リージョンで有効化することを推奨しています。ただ、SCP で東京リージョンしか使えないようにしている環境だと、「使えないリージョンで GuardDuty を有効化する意味はあるのか」と思うことがあります。

個人的には、制限対象リージョンでも GuardDuty の基本脅威検出は有効化しておくべきだと考えています。SCP は予防的統制、GuardDuty は発見的統制で、役割が違うからです。

とはいえ、実際に有効化するとなると、リージョン制限の SCP が GuardDuty の動作や自動展開の邪魔をしないか、検知結果を見るのに SCP の例外が要るのか、といった疑問が出てきます。公式ドキュメントだけでは判断しきれない部分があったので、そこも調べました。

そこで今回は制限対象リージョンで GuardDuty を有効化する理由と、SCP との付き合い方を整理します。

:::message
この記事の 4 行まとめ

- SCP は管理アカウントやサービスリンクロールに効かず、設定ミスや変更もあり得るので、制限対象リージョンでも GuardDuty を有効化して発見的統制を残したほうがよい
- リージョン制限 SCP が影響するのは GuardDuty の動作そのものではなく、委任管理者などの IAM ロールが制限対象リージョンへ直接行う API 操作。検知、Security Hub CSPM への連携、クロスリージョン集約、GuardDuty ポリシーなどによる自動有効化は影響を受けないことが調査で分かった
- 制限対象リージョンも有効化し、検知結果を Security Hub CSPM で東京に集約して東京から見る構成なら、調査した範囲では SCP の `NotAction` に例外を足す必要はない
- 制限対象リージョンへ直接操作したい場合は、`NotAction` に API を足すのではなく、専用の IAM ロールを SCP の対象から除外する。ただしそのロールにはリージョン制限が効かなくなるので、IAM 権限と信頼ポリシーを絞る
:::

## 今回想定する構成

この記事では次のような環境を想定します。

- 東京リージョンを利用許可リージョン、かつ Security Hub CSPM のホームリージョンにする
- それ以外のリージョンは SCP で利用を禁止する
- 制限対象リージョンも含めて、GuardDuty と Security Hub CSPM を Organizations のポリシー機能で自動有効化する
- 制限対象リージョンの検知結果はクロスリージョン集約で東京に集める
- 検知結果の確認と監視は東京から行う

```mermaid
flowchart LR
  ORG["Organizations<br/>GuardDuty ポリシー<br/>Security Hub CSPM 中央設定"]
  subgraph restricted["制限対象リージョン（SCP で利用禁止）"]
    GD1["GuardDuty"] --> SH1["Security Hub CSPM"]
  end
  subgraph tokyo["東京リージョン（ホームリージョン）"]
    GD0["GuardDuty"] --> SH0["Security Hub CSPM"]
    SH0 --> MON["GetFindings / EventBridge"]
    MON --> NOTIFY["通知・チケット連携"]
  end
  ORG -. "自動有効化" .-> GD1
  ORG -. "自動有効化" .-> SH1
  ORG -. "自動有効化" .-> GD0
  SH1 -- "クロスリージョン集約" --> SH0
```

この記事の調査結果が当てはまるのは、Security Hub CSPM を中央設定で展開する構成です。宣言型ポリシーについては後半で触れます。

なお、2025 年 12 月に新しい AWS Security Hub が一般提供され、従来の Security Hub は Security Hub CSPM という名前になりました。この記事で扱うのは Security Hub CSPM（ASFF 形式）のほうです。内容は 2026 年 12 月時点の公式ドキュメントをもとにしています。

## なぜ制限対象リージョンでも有効化するのか

### 全リージョンでの有効化の推奨

GuardDuty のドキュメントでは、リソースを置いていないリージョンも含めて、全リージョンで有効化することが推奨されています。

攻撃者は IAM や STS、CloudFront といったグローバルサービスを経由して、利用の少ないリージョンに不正なリソースを作ろうとする可能性があるためです。

また、GuardDuty はグローバルサービスの CloudTrail イベントを、有効化した各リージョンに複製して処理します。有効化していないリージョンがあると、グローバルサービスが絡む活動の検知能力が下がる、とも書かれています。

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html

Security Hub CSPM の GuardDuty.1 は、対象のアカウントとリージョンで GuardDuty が有効かどうかを確認するコントロールで、重要度は High です。ドキュメントには全リージョンでの有効化を強く推奨する記載もありますが、コントロール自体は全リージョンを横断して評価するものではありません。

https://docs.aws.amazon.com/securityhub/latest/userguide/guardduty-controls.html

### SCP を設定していても残るリスク

SCP でリージョンを制限していても、制限対象リージョンでの操作を完全に防げるわけではありません。

- 管理アカウントは SCP の対象外。メンバーアカウントの root ユーザーを含む IAM ユーザーとロールには効く
- サービスリンクロールは SCP の対象外
- リージョン制限の SCP は、グローバルサービスなどを `NotAction` で除外している。Control Tower の既定の除外リストにも `iam:*`、`sts:*`、`cloudfront:*` などが入っている。`kms:*` も入っているが、KMS はキーをリージョンごとに作るサービスなので、除外リストの項目がすべてグローバルサービスというわけではない
- `aws:RequestedRegion` が見るのは API の呼び出し先のリージョンで、操作の影響先までは制御しない。公式ドキュメントでも、S3 のレプリケーションのようにリージョンをまたいで影響するサービスがあると説明されている

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html

ここまでは公式ドキュメントに書かれている話ですが、運用面では次のリスクもあると考えています。

- SCP の設定ミスや変更、一時的な解除、OU の移動で、統制の効き方が変わる
- 認証情報が漏洩した場合、SCP で操作を拒否できても、認証情報が侵害された事実は残る

「SCP が正しく効いている限りは安全」という前提を置くと、その前提が成り立たなくなったときに気付く手段がありません。GuardDuty を有効化しておく意味は、この前提が成り立たなくなったときの保険にあると思います。

### 有効化していないオプトインリージョン

オプトインリージョンのうち、アカウントで有効化していないリージョンまで、GuardDuty のためだけに有効化する必要はないと考えています。

オプトインリージョンは、有効化するまで IAM のデータや認証情報が使えず、サービスへのアクセスが妨げられます。認証情報が使えないリージョンでは、攻撃者もリソースを作れないので、リスクは低いと思います。

ただし、リージョンを有効化する権限（`account:EnableRegion`）を持つ主体は、無効なオプトインリージョンを有効化できます。この権限は `account:TargetRegion` 条件キーで対象のリージョンを絞れるので、リージョン制限とあわせて見直しておくと安心です。

https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsaccountmanagement.html

ただし、有効化したオプトインリージョンは、通常のリージョンと同じように GuardDuty の対象に含めたほうがよいです。

## SCP で拒否された操作は GuardDuty で検知されるのか

「SCP で拒否された操作が GuardDuty の Finding になる」と明記した情報は、公式ドキュメントでも、今回の調査でも見つかりませんでした。

関連して確認できたのは次の内容です。

- SCP で明示的に拒否された API 呼び出しのエラーメッセージには `with an explicit deny in a service control policy` という文言が入る。ただし、この形式に対応していないサービスもある
- CloudTrail の `errorCode` と `errorMessage` には、認可エラーの内容が記録される
- GuardDuty の Finding には、失敗した API 呼び出しがきっかけの場合にエラーコードを表示する項目がある
- `AnomalousBehavior` の Finding は異常と判断された API の一覧を、成功した呼び出しと失敗した呼び出し（`access denied`、`auth failure` など）に分けて表示する
- AWS Security Blog でも、アクセス拒否は認証情報の侵害や、攻撃者による権限の探索の兆候になり得ると説明されている

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings-summary.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html

失敗した API 呼び出しが GuardDuty の検知に関わることは分かります。ただ、`AnomalousBehavior` は機械学習モデルが異常と判断したときに出る Finding なので、拒否されただけで必ず Finding になるとは言えません。

個人的には、SCP で拒否された操作も GuardDuty の検知対象にはなり得るものの、それを前提に運用するのは危ないと思います。SCP の拒否イベントそのものを把握したいなら、CloudTrail を使ったルールベースの監視を別に用意するのが有効だと思います。ただし、取りこぼしはあり得ます。

たとえば Athena なら、次のようなクエリで、SCP の明示的な拒否を示すメッセージを含むイベントを抽出できるはずです（実際には試していません）。

```sql
SELECT eventtime, useridentity.arn, eventsource, eventname, awsregion, errormessage
FROM cloudtrail_logs
WHERE errormessage LIKE '%explicit deny in a service control policy%'
```

このクエリで拾えるのは、SCP の明示的な拒否を示す文言が `errorMessage` に入っているイベントだけです。次のようなものは拾えません。

- SCP に `Allow` がないことによる暗黙的な拒否（`no service control policy allows` の形式のメッセージ）
- 詳細な拒否メッセージの形式に対応していないサービスでの拒否
- エラー情報が `errorMessage` ではなく `responseElements` に記録されるサービス
- CloudTrail に記録されないイベント

今回のリージョン制限 SCP は明示的な `Deny` を前提にしているので、クエリは単純なままにしています。拒否がどう記録されるかは、使っているサービスごとに確認が必要です。

https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html

## リージョン制限 SCP は GuardDuty に影響するのか

リージョン制限 SCP が影響するのは、GuardDuty の動作そのものではなく、IAM ロールが制限対象リージョンへ直接行う API 操作です。

### 影響を受けないもの

まず、公式ドキュメントで確認できる仕様です。

- SCP は管理アカウントとサービスリンクロールには効かず、委任管理者を含むメンバーアカウントの IAM ユーザーとロールには効く
- GuardDuty は CloudTrail の管理イベント、VPC フローログ、DNS クエリログを、利用者の設定とは独立した複製のデータストリームから直接取得する
- GuardDuty が使うサービスリンクロール（`AWSServiceRoleForAmazonGuardDuty` など）は、SCP の影響を受けない
- クロスリージョン集約は、リンクリージョンの Finding などをホームリージョンに複製する仕組みで、Security Hub CSPM を有効化しているリージョンだけが対象になる

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html#guardduty_controlplane

ただ、サービスリンクロールが関わらない処理もあるので、これだけでは検知結果の連携や集約、自動有効化まで SCP の影響を受けないとは言い切れません。こちらは公式ドキュメントに明記が見つからなかったので、別途調べました。その結果、一般的なリージョン制限 SCP（Control Tower の CT.MULTISERVICE.PV.1 相当）であれば、次の処理は SCP の影響を受けないことが分かりました。

- GuardDuty による脅威検知
- GuardDuty から Security Hub CSPM への検知結果の連携
- Security Hub CSPM のクロスリージョン集約
- GuardDuty ポリシーによる自動有効化
- Security Hub CSPM の中央設定による自動有効化

このうち、脅威検知は上の公式ドキュメントの内容と整合します。連携、集約、自動有効化は公式ドキュメントに明記がなく、今回の調査で分かった内容です。

:::message
この内容は私が自分の環境で試した結果ではありません。前提も Control Tower の CT.MULTISERVICE.PV.1 相当の SCP なので、あらゆる SCP や構成で同じ動きになることを保証するものではありません。また、確認できたのは Security Hub CSPM の中央設定までで、宣言型ポリシーや新しい Security Hub には当てはめられません。採用前には自分の環境でも確認してみてください。
:::

なお、GuardDuty のサービスリンクロールは、EC2 や S3 などのメタデータ取得や機能の管理に使われるものです。ログ分析は別の経路なので、「サービスリンクロールだから検知が止まらない」と覚えるより、「ログ分析は独立したストリームで、周辺の処理はサービスリンクロールで動く」と理解しておくほうが正確です。

### 影響を受けるもの

一方で、委任管理者を含むメンバーアカウントには SCP が適用されます。これは公式ドキュメントにも書かれています。

調査では、委任管理者アカウントの IAM ロールから制限対象リージョンに対して次の操作を実行すると、SCP によって拒否されることが分かりました。

- GuardDuty の `UpdateOrganizationConfiguration`
- GuardDuty の `CreateMembers`
- GuardDuty の `ListFindings`、`GetFindings`
- Security Hub CSPM の `GetFindings` など、検知結果の参照

SCP の対象から除外した IAM ロールでは、これらの操作を実行できることも分かりました。

検知自体は動いているのに、委任管理者が制限対象リージョンの Finding を直接取得できない、という状態になるわけです。

ちなみに、Control Tower のリージョン拒否コントロールの既定の除外リストには、`guardduty:*`、`events:*`、`securityhub:*` が含まれていません。Organizations のサンプル SCP も同様です。

https://docs.aws.amazon.com/controltower/latest/controlreference/ou-region-deny.html

### 従来の自動有効化の設定操作

GuardDuty の従来の自動有効化は、委任管理者がリージョンごとに `UpdateOrganizationConfiguration` を実行して設定します。

この設定操作は、先ほど書いたとおり SCP に拒否されます。

https://docs.aws.amazon.com/guardduty/latest/ug/set-guardduty-auto-enable-preferences.html

ここで区別しておきたいのは、「自動有効化の設定操作」と「設定済みの自動有効化が新規アカウントに適用される処理」です。今回の調査で拒否が確認できたのは前者までです。後者まで拒否されると確認できたわけではなく、設定済みの環境で新規アカウントへの適用が止まるかどうかは、今回は確認できませんでした。

一方、GuardDuty ポリシーを使えば、委任管理者が各リージョンで設定操作をする必要がありません。これも SCP の影響を受けないことが分かっています。詳しくは後半の「新規アカウントへの自動展開」で触れます。

### 直接操作が必要な場合の専用ロール

後述する構成なら、日々の監視で制限対象リージョンに直接アクセスする必要はありません。ただ、調査やトラブルシューティングのために、制限対象リージョンの GuardDuty を直接見たい場面はあり得ます。

その場合は、`NotAction` に API を追加するよりも、操作する特定の IAM ロールを SCP の対象から除外する方法が使いやすいと考えています。

`NotAction` に追加した API は委任管理者以外の IAM ユーザーや IAM ロールも含めて、その SCP による拒否の対象外になってしまうためです。参照系の API だけだとしても、例外の影響範囲が意図より広がります。

2 つの方法は、例外になる範囲が違います。`NotAction` への追加は、すべてのプリンシパルについて、その API がリージョン制限の対象外になります。`aws:PrincipalArn` による除外は、そのロールについて、すべての API がリージョン制限の対象外になります。

ロールを除外する方法は次の 2 つです。

- Control Tower の CT.MULTISERVICE.PV.1 では `ExemptedPrincipalARNs` パラメータで除外するプリンシパルを指定する
- 独自の SCP では `aws:PrincipalArn` 条件キーと `ArnNotLike` で除外するロールを指定する

ドキュメントでは、このパラメータが `ExemptedPrincipalARNs` と `ExemptedPrincipalArns` の 2 通りで書かれていて、CLI の例は後者でした。使うときは最新の記載を確認してください。

https://docs.aws.amazon.com/controltower/latest/controlreference/ou-region-deny.html#configurable-region-deny

除外するロールの ARN には、委任管理者アカウントのアカウント ID を明示します。アカウント ID を `*` にすると、すべてのアカウントで同名のロールが除外されます。メンバーアカウントで同名のロールを作れる状態だと、そのロールでリージョン制限を回避されるおそれがあります。また、`aws:PrincipalArn` に指定するのは、引き受けたロールのセッションの ARN ではなく、IAM ロールの ARN です。

Control Tower で設定する場合の CLI の例です。公式の例をもとに、除外するロールだけ差し替えています。`123456789012` は例示用のアカウント ID で、実際には委任管理者アカウントの ID に置き換えます。

```
--parameters '[{"key":"AllowedRegions","value":["ap-northeast-1"]},{"key":"ExemptedPrincipalArns","value":["arn:aws:iam::123456789012:role/SecurityFindingsReader"]}]'
```

独自の SCP の場合は、リージョン制限の `Deny` ステートメントに `ArnNotLike` の条件を加えます。ランディングゾーン向けのコントロールのサンプル SCP と同じ構造です。

https://docs.aws.amazon.com/controltower/latest/controlreference/primary-region-deny-policy.html

:::message alert
下の SCP は `NotAction` を短く省略しています。そのまま適用すると、除外していないグローバルサービスまで拒否されます。実際には Control Tower や公式サンプルの除外リストをベースにしてください。この SCP も試してはいません。
:::

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideAllowedRegionsExceptFindingsReader",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "sts:*",
        "route53:*",
        "cloudfront:*",
        "support:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["ap-northeast-1"]
        },
        "ArnNotLike": {
          "aws:PrincipalArn": [
            "arn:aws:iam::123456789012:role/SecurityFindingsReader"
          ]
        }
      }
    }
  ]
}
```

注意したいのは次の点です。

まず、SCP の例外設定は IAM 権限を付与するものではありません。SCP はあくまで許可できる範囲の上限を決める仕組みなので、除外したロールにも IAM ポリシーで必要な権限を別途許可する必要があります。たとえば次のような最小限のポリシーです。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "guardduty:ListDetectors",
        "guardduty:GetDetector",
        "guardduty:ListFindings",
        "guardduty:GetFindings"
      ],
      "Resource": "*"
    }
  ]
}
```

次に、ロールを除外すると、そのロールにはリージョン制限そのものが効かなくなる点です。Control Tower のテンプレートでも、除外するプリンシパルはリージョン拒否の `Deny` ステートメントの `ArnNotLike` に入る構造になっています。そのロールに許可した操作は、すべてのリージョンで使えてしまいます。ただし、除外されるのはこの `Deny` ステートメントだけで、ほかの SCP による拒否は引き続き適用されます。

そのため、次のような対策をあわせて取りたいところです。

- 用途ごとの専用ロールを作り、汎用的な管理ロールは除外しない
- IAM ポリシーで許可する操作を最小限にする。必要なら Permissions Boundary も併用する
- 信頼ポリシーで、誰がそのロールを引き受けられるかを絞る
- ロールの作成、削除、権限の変更、信頼ポリシーの変更を、別の SCP や IAM 権限で制限する
- ロールの引き受けを CloudTrail で監視する

専用ロールの除外が、常に最善とは限りません。たとえば `Deny` ステートメントを 2 つに分け、一方は専用ロール以外に（`ArnNotLike`）、もう一方は専用ロールに（`ArnLike`）適用します。後者の `NotAction` にだけ `guardduty:List*` や `guardduty:Get*` のような特定の API を足せば、そのロールの特定の API だけをリージョン制限の対象外にする設計もできるはずです。この設計も試していません。

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html

## 検知結果を Security Hub CSPM で東京に集約する

制限対象リージョンの検知結果を Security Hub CSPM のクロスリージョン集約で東京に集めると、制限対象リージョンへ直接アクセスせずに済みます。

### 集約の仕組み

仕組みは公式ドキュメントで次のように説明されています。

- 同じアカウント・同じリージョンで GuardDuty と Security Hub CSPM を有効化すると、連携が自動で始まる。GuardDuty の Finding は ASFF に変換されて送られる
- クロスリージョン集約を設定すると、リンクリージョンの Finding や Insight、コントロールのコンプライアンスステータスなどがホームリージョンに複製される。更新は双方向で、競合したら最新の更新が優先される
- ホームリージョンで `GetFindings` を実行すると、リンクリージョンの Finding も返ってくる
- ホームリージョンの EventBridge にも、リンクリージョンの Finding のイベントが near real time で流れる
- クロスリージョン集約に追加料金はかからない
- 集約されるのは Security Hub CSPM を有効化しているリージョンだけで、集約の設定をしても自動では有効化されない

https://docs.aws.amazon.com/securityhub/latest/userguide/finding-aggregation.html

https://docs.aws.amazon.com/guardduty/latest/ug/securityhub-integration.html

### SCP の例外が要らない理由

`aws:RequestedRegion` が評価するのは、API の呼び出し先のリージョンです。東京に複製された Finding の取得は、東京リージョンへの API 呼び出しになるので、制限対象リージョンへのアクセスを許可する必要はありません。EventBridge も東京のものを使えば済みます。

今回調べた構成は、GuardDuty ポリシー、Security Hub CSPM の中央設定、クロスリージョン集約を使い、利用許可リージョンから検知結果を確認するものです。この構成であれば、SCP の `NotAction` への追加や例外設定は不要と判断できました。

この構成なら、リージョン制限の強度を保ったまま、制限対象リージョンの検知結果を監視できると考えています。

| | GuardDuty から直接取得 | Security Hub CSPM 経由で集約 |
| --- | --- | --- |
| API の呼び出し先 | 各制限対象リージョン | 東京リージョンのみ |
| SCP の例外 | 必要（専用ロールの除外など） | 不要 |
| EventBridge ルール | 各リージョンに必要 | 東京リージョンに作成 |
| Finding の形式 | GuardDuty 形式 | ASFF に変換されたもの |

### 運用で気をつけたいこと

この構成を使うときに、押さえておきたい点が 5 つあります。

1 つ目は Finding の形式が変わることです。ASFF では Finding タイプの名前が GuardDuty とは異なります。たとえば `Backdoor:EC2/C&CActivity.B` は `TTPs/Command and Control/Backdoor:EC2-C&CActivity.B` になります。既存の検索条件や通知ルールを流用するときは、書き直しが必要です。

2 つ目はアーカイブの扱いです。GuardDuty で Finding をアーカイブまたはアーカイブ解除しても、その Finding は Security Hub CSPM には送られません。Security Hub 側のステータス変更が GuardDuty 側にどう反映されるかは確認できなかったので、どちらを正にして運用するかは決めておいたほうがよいです。

3 つ目は遅延です。GuardDuty から Security Hub CSPM へは、新しい Finding が通常 5 分以内に送られます。クロスリージョン集約の複製遅延については、EventBridge に near real time と書かれているだけで、具体的な値は見つかりませんでした。

4 つ目は複製処理の認証主体です。AWS 内部の複製処理が具体的にどの認証主体で動いているかは、公式ドキュメントにも、今回の調査でも分かりませんでした。ただ、複製を含むクロスリージョン集約が SCP の影響を受けないことは、先述のとおり、今回の調査で確認できています。

5 つ目は Finding の Region の値です。グローバルサービスのイベントから生成された Finding は、Region の値が、GuardDuty が検知を生成したリージョンと違うことがあります。制限対象リージョンで検知されたからといって、そのリージョンで攻撃者が操作したとは限りません。

詳細な調査で GuardDuty を直接見たくなったら、先ほどの専用ロールを使います。普段の監視は東京、必要なときだけ専用ロールで直接調査、という使い分けがよいと思います。

## 新規アカウントへの自動展開

新規アカウントへの展開は GuardDuty ポリシーと Security Hub CSPM の中央設定を使えば、調査では SCP の影響を受けないことが分かりました。ただ、どちらにも設計時に押さえておきたい制約があります。

### 通常の IAM ロールによる有効化

新規アカウントには `AWSServiceRoleForOrganizations` が作成されます。このロールには、他の AWS サービスのサービスリンクロールを作成する権限があります。

また、信頼されたアクセスを有効化しておくと、信頼されたサービスは、メンバーアカウントへのサービスリンクロールの作成を Organizations に依頼できます。サービスリンクロールは SCP の影響を受けません。

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services.html

つまり、Organizations の仕組みを使った自動有効化は、SCP の影響を受けにくい作りになっています。一方で、Lambda や Terraform から通常の IAM ロールを AssumeRole して制限対象リージョンで有効化する独自実装は、直接操作になるので SCP に拒否されます。

### 宣言型ポリシーと SCP の違い

GuardDuty ポリシーのような宣言型ポリシーは、SCP とは適用の仕組みが違います。公式ドキュメントでは、次のように説明されています。

| | SCP | 宣言型ポリシー |
| --- | --- | --- |
| 仕組み | プリンシパルが持てる最大の権限を、API レベルで制御する | API 操作を使わず、サービスの望ましい設定を維持する |
| 適用される場所 | 認可ポリシーとして評価される | サービスのコントロールプレーン |
| サービスリンクロールへの適用 | なし | あり |

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative.html

SCP は、IAM ロールなどが API を呼び出すときに評価されます。そのため、Terraform や Lambda が IAM ロールで制限対象リージョンの API を直接呼ぶ方式は、SCP の拒否の対象になります。一方、GuardDuty ポリシーは、サービス側が設定を適用する仕組みです。IAM ロールによる API 呼び出しを経由しないので、ここまでの調査結果とも整合すると考えています。

ただし、これは一般的な仕組みの説明です。この仕組みだけを根拠に、Security Hub CSPM の宣言型ポリシーも SCP の影響を受けないとは言えません。公式ドキュメントには、宣言型ポリシーが API を呼ぶ側の IAM 権限と無関係に適用される、とまでは書かれていないためです。

### GuardDuty ポリシー

GuardDuty の自動展開は、GuardDuty ポリシーを使うのが適していると考えています。

| 方式 | SCP の影響 |
| --- | --- |
| GuardDuty ポリシー | 調査では受けなかった |
| 従来の自動有効化 | 設定操作は拒否される。設定済みの適用処理は未確認 |
| Terraform や Lambda などの独自実装 | 受ける |

GuardDuty ポリシーは Organizations の宣言型ポリシー（`GUARDDUTY_POLICY`）の一種で、どの OU やアカウントで GuardDuty を自動有効化するかを管理します。

`default` とリージョンごとの上書きを書けますが、上書きの仕様には注意が必要です。リージョンごとのブロックは `default` を完全に置き換えるもので、差分がマージされることはありません。上書きで指定しなかった保護プランは、`default` で管理していても、そのリージョンでは管理対象外になります。管理対象外は無効化とは違うので、指定しなかった保護プランが無効になることは、ドキュメントからは保証されません。

そのため、「東京は基本検出に加えて保護プランも有効化、制限対象リージョンは基本検出のみ」にしたい場合は、制限対象リージョンのブロックを省略せずに書く必要があります。`foundational` を有効にし、不要な保護プランは `disabled` と明示するのが安全だと考えています。書かなければ無効になる、という記載はありません。

また、GuardDuty を初めて有効化したときは、Runtime Monitoring 以外の保護プランが自動で有効になり、30 日間の無料トライアルの対象になります。この初回の動作がポリシー経由でも同じかは、ドキュメントでは確認できませんでした。意図せず保護プランが有効になると、トライアルの終了後に課金されます。

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-organization-policies-how-it-works.html

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_guardduty_syntax.html

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-pricing.html

ポリシーが管理するのは有効化だけで、エンティティリストや抑制ルールのような検知のカスタマイズは対象外です。

GuardDuty ポリシーによる自動展開には、ほかにも次の制約があります。

- 組織の管理アカウントでは、GuardDuty のサービスリンクロールがすでに存在していないと、ポリシーで GuardDuty が有効化されない
- GuardDuty の委任管理者は、リージョンごとに指定する
- 委任管理者に指定していないリージョンでも、ポリシーで有効化はできる。ただし、そのリージョンのメンバーアカウントの状態や Finding を GuardDuty から直接見るには、そのリージョンでも委任管理者に指定する必要がある
- 委任管理者がポリシーを管理するには、GuardDuty の委任管理者の指定に加えて、Organizations の委任ポリシーで `GUARDDUTY_POLICY` の管理を許可する必要がある

:::message alert
`GUARDDUTY_POLICY` のポリシータイプを有効化すると、ポリシーをアタッチしていなくても、従来のリージョンごとの自動有効化の設定は適用されなくなります。従来の設定に頼っている既存の環境では、ポリシーを用意してから有効化しないと、新規アカウントで GuardDuty が有効にならず、監視漏れになるおそれがあります。ポリシータイプを無効化すれば、従来の設定が再び適用されます。
:::

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-organization-policies-considerations.html

### Security Hub CSPM の展開方式

Security Hub CSPM には中央設定と宣言型ポリシー（`SECURITYHUB_CSPM_POLICY`）の 2 つの方式があります。中央設定はレガシー機能で、公式ドキュメントでは、新しく複数アカウントの管理を始める場合は宣言型ポリシーが推奨されています。

2 つの方式は、同じ Organizations で併用できません。宣言型ポリシーを組織内のどこかにアタッチすると、中央設定は組織全体で無効になります。アカウントを含まない OU にアタッチした場合は、中央設定が有効なままです。

今回調べた SCP の影響は、中央設定についての結果です。宣言型ポリシーとリージョン制限 SCP の組み合わせは確認できていません。GuardDuty ポリシーも宣言型ポリシーの一種ですが、だから Security Hub CSPM の宣言型ポリシーも同じ動きをするとは言えません。

| | 中央設定 | 宣言型ポリシー |
| --- | --- | --- |
| 位置づけ | レガシー機能 | 新規導入で推奨 |
| 併用 | 宣言型ポリシーとは不可 | 中央設定とは不可 |
| リージョン別の設定 | 全リージョン共通。一部のリージョンだけに効くポリシーは作れない | リージョン別の上書きが可能 |
| ホームリージョン | 必要 | 概念がない |
| 集約の管理 | 同じ仕組みの中で設定 | 管理しない。集約は独立した別の設定 |
| SCP の影響 | 調査では受けなかった | 未確認 |

中央設定のポリシーは、ホームリージョンと全てのリンクリージョンに同じ内容が適用されます。ただし例外があり、グローバルリソースを評価するコントロールは、ホームリージョン以外で自動的に無効化されます。リージョンで使えないコントロールは、そのリージョンでは設定がスキップされます。また、中央設定のポリシーには AWS Config のレコーダー設定が含まれないので、コントロールの Finding を出すには、AWS Config の有効化と記録を別に設定する必要があります。

そのため、当初考えていた「東京ではセキュリティ基準を有効化して、制限対象リージョンでは集約だけ」という設計は、中央設定では表現できません。リージョンごとにセキュリティ基準やコントロールを変えたい場合は、宣言型ポリシーのリージョン別の上書きが適しています。この上書きも `default` を完全に置き換えるので、GuardDuty ポリシーと同じく、必要な設定をすべて書く必要があります。

API の `EnableSecurityHub` なら `EnableDefaultStandards=false` で標準なしの有効化ができますが、中央設定のポリシーで標準をゼロにできるかは、ドキュメントでは確認できませんでした。

選択肢としては次の 3 つがあります。

- 中央設定で全リージョン同一の設定にする。標準を有効化するなら、制限対象リージョンでも同じ標準が有効になる。すでに中央設定を使っている環境なら、この記事の調査結果を活用できる
- 宣言型ポリシーでリージョンごとに設定する。AWS が新規導入で推奨している方式だが、SCP の影響は未確認なので、新規アカウントで検証が必要
- 特定のアカウントを self-managed にして、リージョンごとに自分で設定させる。ただし、制限対象リージョンへの直接操作になるので、SCP に拒否されると思われる

AWS の推奨は、新規導入なら宣言型ポリシーです。そのため、これから始める場合は、宣言型ポリシーを第一候補にして、リージョン制限 SCP の下で動くかを検証するのがよいと考えています。今回の調査で SCP の影響を受けないと確認できたのは中央設定なので、すでに中央設定を使っている環境では、その結果を活用できます。

https://docs.aws.amazon.com/securityhub/latest/userguide/configuration-policies-overview.html

https://docs.aws.amazon.com/securityhub/latest/userguide/orgs-policies-how-they-work.html

https://docs.aws.amazon.com/securityhub/latest/userguide/central-configuration-intro.html

https://docs.aws.amazon.com/securityhub/latest/userguide/orgs-policies-and-central-config.html

## コスト面で考えておくこと

制限対象リージョンでも、GuardDuty の基本脅威検出は課金対象になり得ます。

GuardDuty の CloudTrail 管理イベントの分析は、100 万イベントあたりの従量課金です。リージョンごとに初めて有効化したときは 30 日間の無料トライアルがあり、組織ではアカウントごとに適用されます。

グローバルサービスのイベントは有効化した全リージョンで処理されます。GuardDuty ポリシーのドキュメントにも、全リージョンを対象にすると追加のコストが発生する場合があると書かれています。ただ、処理されることと実際の請求額は別の話で、料金ページには、リージョン数に応じて何倍になるといった記載は見つかりませんでした。

未使用リージョンで実際にいくらかかるのかは、公式の料金ページからは分かりませんでした。基本脅威検出は全対象リージョンで有効化し、保護プランは対象リソースの有無や費用を見て判断するのがよいと思います。無料トライアルの期間中に、実際のイベント量と見積もりを確認しておくと安心です。

https://aws.amazon.com/guardduty/pricing/

Security Hub CSPM の料金は、セキュリティチェック、Finding の取り込みイベント、オートメーションルールの評価で決まります。AWS Config の設定項目の記録は、別料金です。

Finding の取り込みには、AWS のサービスなどから取り込む新規の Finding だけでなく、既存の Finding の更新も含まれます。一方、Security Hub CSPM 自身のセキュリティチェックに伴う Finding の取り込みは無料です。クロスリージョン集約による複製も無料です。GuardDuty の Finding も取り込みの対象だと思いますが、GuardDuty を名指しした記述は見つけられませんでした。

月 1 万イベントの無料枠は、料金ページの本文に、適用される単位（アカウント、リージョン、組織）の説明がありません。計算例では、複数アカウントの合計に対して、リージョンごとに 1 回差し引いているように読めますが、断定はしません。

制限対象リージョンで標準を有効化すると、セキュリティチェックと AWS Config の設定項目の記録の分が上乗せされます。

https://aws.amazon.com/security-hub/cspm/pricing/

また、新しい AWS Security Hub は、2026 年 12 月 11 日の更新で、Essentials プランなしでも追加料金なしで使えるようになりました。Essentials は、露出に関する Finding などを追加する任意の有料プランです。追加料金なしの機能には、アカウントやリージョンをまたぐ Finding の集約も含まれます。Essentials プランなしの場合、GuardDuty、Inspector、Security Hub CSPM は、それぞれのサービスの料金で課金されます。

ただ、新しい Security Hub は今回の調査の対象外です。リージョン制限 SCP の下で同じ構成が動くか、集約時の API や EventBridge の挙動がどうなるかは確認できていません。Finding の形式は CSPM の ASFF ではなく OCSF で、EventBridge の detail-type も `Security Hub Findings - Imported` ではなく `Findings Imported V2` です。Finding を取得する API の名前と EventBridge の source は、今回は公式ドキュメントで確認できませんでした。

Essentials プランについても、更新履歴では任意のプランとされていますが、料金ページには有効化したときの既定のプランと読める記載もあり、食い違って見えます。この記事では Security Hub CSPM の構成で書いています。

https://aws.amazon.com/security-hub/pricing/

https://aws.amazon.com/security-hub/faqs/

https://docs.aws.amazon.com/securityhub/latest/userguide/doc-history.html

## 今回確認できなかったこと

最後に、確認できなかった点をまとめておきます。

- SCP で拒否された API 操作が GuardDuty の Finding を直接起動するか
- クロスリージョン集約の複製処理が使う、具体的な認証主体
- 従来方式で設定済みの自動有効化が新規アカウントへの適用時に SCP の影響を受けるか
- Security Hub CSPM の宣言型ポリシーが、リージョン制限 SCP の影響を受けるか
- 中央設定のポリシーで、標準を有効化せずに Security Hub CSPM だけを有効化できるか
- GuardDuty ポリシーのリージョン別の上書きで、指定しなかった保護プランが実際にどうなるか
- GuardDuty を初めて有効化したときの保護プランの既定の動作が、ポリシー経由でも同じか
- 新しい Security Hub で、同様の構成が動作するか。Finding を取得する API の名前と EventBridge の source
- 集約の複製遅延の具体的な値
- Security Hub CSPM の月 1 万イベントの無料枠の適用単位
- 未使用リージョンで発生する GuardDuty の具体的な金額

SCP の影響に関する調査結果は、一般的なリージョン制限 SCP（CT.MULTISERVICE.PV.1 相当）を前提にしたもので、私が自分の環境で試したものではありません。記事内の SCP、IAM ポリシー、Athena クエリのサンプルも、私自身は動作を試していません。

## まとめ

SCP でリージョン制限をかけていても、GuardDuty の基本脅威検出は制限対象リージョンで有効化しておく価値があると考えています。SCP の例外や設定変更で統制が効かなくなったときに、気付くための手段として残しておきたいからです。

実際に有効化するときは、リージョン制限 SCP が影響するのは GuardDuty の動作ではなく、IAM ロールが制限対象リージョンへ直接行う API 操作だと押さえておくと整理しやすいです。

今回の内容をもとに、私なりに設計の流れをまとめると次のようになります。

1. 全対象リージョンに GuardDuty ポリシーで基本脅威検出を展開する。リージョンごとの上書きは `default` を完全に置き換えるので、制限対象リージョンのブロックでは、不要な保護プランを `disabled` と明示する。従来の自動有効化を使っている環境では、ポリシータイプを有効化すると従来の設定が止まる点に注意する
2. Security Hub CSPM は、調査結果が当てはまる中央設定で展開し、東京をホームリージョン、制限対象リージョンをリンクリージョンにしてクロスリージョン集約を設定する。新規導入なら、AWS が推奨する宣言型ポリシーを第一候補にして、リージョン制限 SCP の下で動くかを検証する
3. 検知結果は東京の `GetFindings` と EventBridge で監視する。この構成なら、調査した範囲では SCP の `NotAction` への追加は不要
4. 制限対象リージョンへ直接操作したい場合は、専用ロールを SCP の対象から除外する。IAM 権限の最小化と信頼ポリシーの管理もあわせて行う
5. SCP の拒否イベントは GuardDuty とは別に CloudTrail で監視する。ただし取りこぼしはあり得る
6. 制限対象リージョンで標準を有効化するかはコストを見て判断する。リージョンごとに分けたいなら、宣言型ポリシーを新規アカウントで検証してから採用する

ここまで書いておいてなんですが、検知結果の集約から新規アカウントへの展開まで、AWS 側の仕様に依存する部分が多いです。採用前にはテスト用のアカウントとリージョンで、有効化から Finding の集約までを一通り試してみてください。

この記事がどなたかの役に立つと嬉しいです。
