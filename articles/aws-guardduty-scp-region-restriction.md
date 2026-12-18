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

とはいえ、実際に有効化するとなると、リージョン制限の SCP が GuardDuty の動作や自動展開の邪魔をしないのか、検知結果を見るために SCP に例外を作る必要があるのか、といった疑問が出てきます。公式ドキュメントだけでは判断しきれない部分があったので、AWS サポートにも確認しました。

そこで今回は、制限対象リージョンで GuardDuty を有効化する理由と、SCP との付き合い方を整理します。

:::message
この記事の 4 行まとめ

- SCP は管理アカウントやサービスリンクロールに効かず、設定ミスや変更もあり得るので、制限対象リージョンでも GuardDuty を有効化して発見的統制を残したほうがよい
- リージョン制限 SCP が影響するのは GuardDuty の動作そのものではなく、委任管理者などの IAM ロールが制限リージョンへ直接行う API 操作。検知、Security Hub CSPM への連携、クロスリージョン集約、GuardDuty ポリシーなどによる自動有効化は影響を受けないと AWS サポートから回答があった
- 制限リージョンも有効化し、検知結果を Security Hub CSPM で東京に集約して東京から見る構成なら、SCP の `NotAction` に例外を足す必要はない
- 制限リージョンへ直接操作したい場合は、`NotAction` に API を足すのではなく、専用の IAM ロールを SCP の対象から除外する。ただしそのロールにはリージョン制限が効かなくなるので、IAM 権限と信頼ポリシーを絞る
:::

## 今回想定する構成

この記事では、次のような環境を想定します。

- 東京リージョンを利用許可リージョン、かつ Security Hub CSPM のホームリージョンにする
- それ以外のリージョンは SCP で利用を禁止する
- 制限対象リージョンも含めて、GuardDuty と Security Hub CSPM を Organizations のポリシー機能で自動有効化する
- 制限対象リージョンの検知結果は、クロスリージョン集約で東京に集める
- 検知結果の確認と監視は東京から行う

```mermaid
flowchart LR
  ORG["Organizations<br/>GuardDuty ポリシー<br/>Security Hub CSPM Central Configuration"]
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

なお、2025 年 12 月に新しい AWS Security Hub が一般提供され、従来の Security Hub は Security Hub CSPM という名前になりました。この記事で扱うのは Security Hub CSPM（ASFF 形式）のほうです。内容は 2026 年 12 月時点の公式ドキュメントをもとにしています。

## なぜ制限対象リージョンでも有効化するのか

### AWS は全リージョンでの有効化を推奨している

GuardDuty のドキュメントでは、リソースを置いていないリージョンも含めて、全リージョンで有効化することが推奨されています。

攻撃者は IAM や STS、CloudFront といったグローバルサービスを経由して、利用の少ないリージョンに不正なリソースを作ろうとする可能性があるためです。

また、GuardDuty はグローバルサービスの CloudTrail イベントを、有効化した各リージョンに複製して処理します。有効化していないリージョンがあると、グローバルサービスが絡む活動の検知能力が下がる、とも書かれています。

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html

Security Hub CSPM の GuardDuty.1 も、全リージョンでの有効化を確認するコントロールで、重要度は High です。

https://docs.aws.amazon.com/securityhub/latest/userguide/guardduty-controls.html

### SCP を設定していても残るリスク

SCP でリージョンを制限していても、制限対象リージョンでの操作を完全に防げるわけではありません。

- 管理アカウントは SCP の対象外。メンバーアカウントの root ユーザーを含む IAM ユーザーとロールには効く
- サービスリンクロールは SCP の対象外
- リージョン制限の SCP は、グローバルサービスを `NotAction` で除外している。Control Tower の既定の除外リストにも `iam:*`、`sts:*`、`kms:*`、`cloudfront:*` などが入っている
- `aws:RequestedRegion` が見るのは API の呼び出し先のリージョンで、操作の影響先までは制御しない。公式ドキュメントでも、S3 のレプリケーションのようにリージョンをまたいで影響するサービスがあると説明されている

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html

ここまでは公式ドキュメントに書かれている話ですが、運用面では次のリスクもあると考えています。

- SCP の設定ミスや変更、一時的な解除、OU の移動で、統制の効き方が変わる
- 認証情報が漏洩した場合、SCP で操作を拒否できても、認証情報が侵害された事実は残る

「SCP が正しく効いている限りは安全」という前提を置くと、その前提が崩れたときに気付く手段がありません。GuardDuty を有効化しておく意味は、この前提が崩れたときの保険にあると思います。

### 有効化していないオプトインリージョンは対象外でよい

オプトインリージョンのうち、アカウントで有効化していないリージョンまで、GuardDuty のためだけに有効化する必要はないと考えています。

オプトインリージョンは、有効化するまで IAM のデータや認証情報が使えず、サービスへのアクセスが妨げられます。認証情報が使えないリージョンでは、攻撃者もリソースを作れないので、リスクは低いと思います。

ただし、有効化したオプトインリージョンは、通常のリージョンと同じように GuardDuty の対象に含めたほうがよいです。

## SCP で拒否された操作は GuardDuty で検知されるのか

結論から言うと、「SCP で拒否された操作が GuardDuty の Finding になる」と明記した情報は、公式ドキュメントでも AWS サポートへの確認でも見つかりませんでした。

関連して確認できたのは次の内容です。

- SCP で明示的に拒否された API 呼び出しのエラーメッセージには `with an explicit deny in a service control policy` という文言が入る。ただし、この形式に対応していないサービスもある
- CloudTrail の `errorCode` と `errorMessage` には、認可エラーの内容が記録される
- GuardDuty の Finding には、失敗した API 呼び出しがきっかけの場合にエラーコードを表示する項目がある
- `AnomalousBehavior` の Finding は、異常と判断された API の一覧を、成功した呼び出しと失敗した呼び出し（`access denied`、`auth failure` など）に分けて表示する
- AWS Security Blog でも、アクセス拒否は認証情報の侵害や、攻撃者による権限の探索の兆候になり得ると説明されている

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings-summary.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html

失敗した API 呼び出しが GuardDuty の検知に関わることは分かります。ただ、`AnomalousBehavior` は機械学習モデルが異常と判断したときに出る Finding なので、拒否されただけで必ず Finding になるとは言えません。

個人的には、SCP で拒否された操作も GuardDuty の検知対象にはなり得るものの、それを前提に運用するのは危ないと思います。SCP の拒否イベントそのものを把握したいなら、CloudTrail を使ったルールベースの監視を別に用意するのが確実です。

たとえば Athena なら、次のようなクエリで SCP による拒否を抽出できるはずです（実際には試していません）。

```sql
SELECT eventtime, useridentity.arn, eventsource, eventname, awsregion, errormessage
FROM cloudtrail_logs
WHERE errormessage LIKE '%explicit deny in a service control policy%'
```

前述のとおり、このメッセージ形式に対応していないサービスもあるので、拒否の取りこぼしがないかは、使っているサービスごとに確認が必要です。

## リージョン制限 SCP は GuardDuty に影響するのか

先に結論を書くと、影響を受けるのは GuardDuty の動作そのものではなく、IAM ロールが制限リージョンへ直接行う API 操作です。

### 影響を受けないもの

GuardDuty の検知については、公式ドキュメントに根拠があります。

- GuardDuty は、CloudTrail の管理イベント、VPC フローログ、DNS クエリログを、お客様の設定とは独立した複製のデータストリームから直接取得する
- GuardDuty が使うサービスリンクロール（`AWSServiceRoleForAmazonGuardDuty` など）は、SCP の影響を受けない

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html#guardduty_controlplane

では、検知結果の連携や集約、自動有効化はどうでしょうか。こちらは公式ドキュメントに明記が見つからなかったので、AWS サポートに確認しました。回答は、一般的なリージョン制限 SCP（Control Tower の CT.MULTISERVICE.PV.1 相当）であれば、次の処理は SCP の影響を受けない、というものでした。

- GuardDuty による脅威検知
- GuardDuty から Security Hub CSPM への検知結果の連携
- Security Hub CSPM のクロスリージョン集約
- GuardDuty ポリシーによる自動有効化
- Security Hub CSPM の Central Configuration による自動有効化

根拠は、SCP がサービスリンクロールに影響しないことと、GuardDuty が独立したデータストリームから直接ログを取得していることだそうです。

:::message
この回答は AWS 側の検証環境での確認をもとにしたもので、私が自分の環境で試した結果ではありません。前提も Control Tower の CT.MULTISERVICE.PV.1 相当の SCP なので、あらゆる SCP や構成で同じ動きになることを保証するものではありません。採用前には、自分の環境でも確認してみてください。
:::

なお、GuardDuty のサービスリンクロールは、EC2 や S3 などのメタデータ取得や機能の管理に使われるものです。ログ分析は別の経路なので、「サービスリンクロールだから検知が止まらない」と覚えるより、「ログ分析は独立したストリームで、周辺の処理はサービスリンクロールで動く」と理解しておくほうが正確です。

### 影響を受けるもの

一方で、委任管理者を含むメンバーアカウントには SCP が適用されます。これは公式ドキュメントにも書かれています。

AWS サポートの検証環境では、委任管理者アカウントの IAM ロールから制限リージョンに対して次の操作を実行すると、SCP によって拒否されました。

- GuardDuty の `UpdateOrganizationConfiguration`
- GuardDuty の `CreateMembers`
- GuardDuty の `ListFindings`、`GetFindings`
- Security Hub CSPM の `GetFindings` など、検知結果の参照

SCP の対象から除外した IAM ロールでは、これらの操作を実行できたそうです。

検知自体は動いているのに、委任管理者が制限リージョンの Finding を直接取得できない、という状態になるわけです。

ちなみに、Control Tower のリージョン拒否コントロールの既定の除外リストには、`guardduty:*`、`events:*`、`securityhub:*` が含まれていません。Organizations のサンプル SCP も同様です。

https://docs.aws.amazon.com/controltower/latest/controlreference/ou-region-deny.html

### 従来の自動有効化は設定操作が拒否される

GuardDuty の従来の自動有効化は、委任管理者がリージョンごとに `UpdateOrganizationConfiguration` を実行して設定します。

この設定操作は、先ほどの検証のとおり SCP に拒否されます。

https://docs.aws.amazon.com/guardduty/latest/ug/set-guardduty-auto-enable-preferences.html

ここで区別しておきたいのは、「自動有効化の設定操作」と「設定済みの自動有効化が新規アカウントに適用される処理」です。AWS サポートから拒否が確認されたと聞いているのは前者までで、後者まで拒否されると確認されたわけではありません。設定済みの環境で新規アカウントへの適用が止まるかどうかは、今回は確認できませんでした。

一方、GuardDuty ポリシーを使えば、委任管理者が各リージョンで設定操作をする必要がありません。これも AWS サポートによれば SCP の影響を受けないとのことです。詳しくは後半の「新規アカウントへの自動展開」で触れます。

### 制限リージョンへ直接操作したい場合は専用ロールを除外する

後述する構成なら、日々の監視で制限リージョンに直接アクセスする必要はありません。ただ、調査やトラブルシューティングのために、制限リージョンの GuardDuty を直接見たい場面はあり得ます。

その場合、AWS サポートからは、`NotAction` に API を追加するよりも、操作する特定の IAM ロールを SCP の対象から除外する方法を提案されました。

`NotAction` に追加した API は、委任管理者以外の IAM ユーザーや IAM ロールも含めて、その SCP による拒否の対象外になってしまうためです。参照系の API だけだとしても、例外の影響範囲が意図より広がります。

ロールを除外する方法は次の 2 つです。

- Control Tower の CT.MULTISERVICE.PV.1 では、`ExemptedPrincipalARNs` パラメータで除外するプリンシパルを指定する
- 独自の SCP では、`aws:PrincipalArn` 条件キーと `ArnNotLike` で除外するロールを指定する

ドキュメントでは、このパラメータが `ExemptedPrincipalARNs` と `ExemptedPrincipalArns` の 2 通りで書かれていて、CLI の例は後者でした。使うときは最新の記載を確認してください。

https://docs.aws.amazon.com/controltower/latest/controlreference/ou-region-deny.html#configurable-region-deny

Control Tower で設定する場合の CLI の例です。公式の例をもとに、除外するロールだけ差し替えています。

```
--parameters '[{"key":"AllowedRegions","value":["ap-northeast-1"]},{"key":"ExemptedPrincipalArns","value":["arn:aws:iam::*:role/SecurityFindingsReader"]}]'
```

独自の SCP の場合は、リージョン制限の `Deny` ステートメントに `ArnNotLike` の条件を加えます。ランディングゾーン向けのコントロールのサンプル SCP と同じ構造です。

https://docs.aws.amazon.com/controltower/latest/controlreference/primary-region-deny-policy.html

`NotAction` は短くしているので、実際には Control Tower や公式サンプルの除外リストをベースにしてください。この SCP も試してはいません。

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
            "arn:aws:iam::*:role/SecurityFindingsReader"
          ]
        }
      }
    }
  ]
}
```

注意したいのは次の 2 点です。

まず、SCP の例外設定は、IAM 権限を付与するものではありません。SCP はあくまで許可できる範囲の上限を決める仕組みなので、除外したロールにも、IAM ポリシーで必要な権限を別途許可する必要があります。たとえば次のような最小限のポリシーです。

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

もう 1 つは、ロールを除外すると、そのロールにはリージョン制限そのものが効かなくなる点です。Control Tower のテンプレートでも、除外するプリンシパルはリージョン拒否の `Deny` ステートメントの `ArnNotLike` に入る構造になっています。そのロールに許可した操作は、すべてのリージョンで使えてしまいます。

そのため、次のような対策をあわせて取りたいところです。

- 用途ごとの専用ロールを作り、汎用的な管理ロールは除外しない
- IAM ポリシーで許可する操作を最小限にする。必要なら Permissions Boundary も併用する
- 信頼ポリシーで、誰がそのロールを引き受けられるかを絞る
- ロールの引き受けを CloudTrail で監視する

## 検知結果を Security Hub CSPM で東京に集約する

制限リージョンの検知結果を Security Hub CSPM のクロスリージョン集約で東京に集めると、制限リージョンへ直接アクセスせずに済みます。

### 集約の仕組み

仕組みは公式ドキュメントで次のように説明されています。

- 同じアカウント・同じリージョンで GuardDuty と Security Hub CSPM を有効化すると、連携が自動で始まる。GuardDuty が生成する全ての Finding タイプが、ASFF に変換されて送られる
- クロスリージョン集約を設定すると、リンクリージョンの Finding や Insight、コントロールのコンプライアンスステータスなどがホームリージョンに複製される。更新は双方向で、競合したら最新の更新が優先される
- ホームリージョンで `GetFindings` を実行すると、リンクリージョンの Finding も返ってくる
- ホームリージョンの EventBridge にも、リンクリージョンの Finding のイベントが near real time で流れる
- クロスリージョン集約に追加料金はかからない
- 集約されるのは Security Hub CSPM を有効化しているリージョンだけで、集約の設定をしても自動では有効化されない

https://docs.aws.amazon.com/securityhub/latest/userguide/finding-aggregation.html

https://docs.aws.amazon.com/guardduty/latest/ug/securityhub-integration.html

### SCP の例外が要らない理由

`aws:RequestedRegion` が評価するのは、API の呼び出し先のリージョンです。東京に複製された Finding の取得は、東京リージョンへの API 呼び出しになるので、制限リージョンへのアクセスを許可する必要はありません。EventBridge も東京のものを使えば済みます。

AWS サポートの回答でも、GuardDuty ポリシー、Security Hub CSPM の Central Configuration、クロスリージョン集約を使い、利用許可リージョンから検知結果を確認する構成であれば、SCP の `NotAction` への追加や例外設定は不要という判断でした。

これで、リージョン制限の強度を保ったまま、制限リージョンの検知結果を監視できます。

| | GuardDuty から直接取得 | Security Hub CSPM 経由で集約 |
| --- | --- | --- |
| API の呼び出し先 | 各制限リージョン | 東京リージョンのみ |
| SCP の例外 | 必要（専用ロールの除外など） | 不要 |
| EventBridge ルール | 各リージョンに必要 | 東京リージョンに作成 |
| Finding の形式 | GuardDuty 形式 | ASFF に変換されたもの |

### 運用で気をつけたいこと

この構成を使うときに、押さえておきたい点が 5 つあります。

1 つ目は、Finding の形式が変わることです。ASFF では Finding タイプの名前が GuardDuty とは異なります。たとえば `Backdoor:EC2/C&CActivity.B` は `TTPs/Command and Control/Backdoor:EC2-C&CActivity.B` になります。既存の検索条件や通知ルールを流用するときは、書き直しが必要です。

2 つ目は、アーカイブの扱いです。GuardDuty で Finding をアーカイブまたはアーカイブ解除しても、その Finding は Security Hub CSPM には送られません。Security Hub 側のステータス変更が GuardDuty 側にどう反映されるかは確認できなかったので、どちらを正にして運用するかは決めておいたほうがよいです。

3 つ目は、遅延です。GuardDuty から Security Hub CSPM へは、新しい Finding が通常 5 分以内に送られます。クロスリージョン集約の複製遅延については、EventBridge に near real time と書かれているだけで、具体的な値は見つかりませんでした。

4 つ目は、複製処理の認証主体です。AWS 内部の複製処理が、具体的にどの認証主体で動いているかは、公式ドキュメントにも AWS サポートの回答にもありませんでした。ただ、複製を含むクロスリージョン集約が SCP の影響を受けないことは、先述のとおり確認されています。

5 つ目は、Finding の Region の値です。グローバルサービスのイベントから生成された Finding は、Finding の Region が、GuardDuty が検知を生成したリージョンと違うことがあります。制限リージョンで検知されたからといって、そのリージョンで攻撃者が操作したとは限りません。

詳細な調査で GuardDuty を直接見たくなったら、先ほどの専用ロールを使います。普段の監視は東京、必要なときだけ専用ロールで直接調査、という使い分けがよいと思います。

## 新規アカウントへの自動展開

新規アカウントへの展開は、GuardDuty ポリシーと Security Hub CSPM の Central Configuration を使えば、SCP の影響を受けません。ただ、Central Configuration は設計との相性に注意が必要です。

### 通常の IAM ロールによる有効化は拒否される

新規アカウントには `AWSServiceRoleForOrganizations` が作成されます。このロールには、他の AWS サービスのサービスリンクロールを作成する権限があります。

また、信頼されたアクセスを有効化しておくと、信頼されたサービスはメンバーアカウントにサービスリンクロールを作成できます。サービスリンクロールは SCP の影響を受けません。

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services.html

つまり、Organizations の仕組みを使った自動有効化は、SCP の影響を受けにくい作りになっています。一方で、Lambda や Terraform から通常の IAM ロールを AssumeRole して制限リージョンで有効化する独自実装は、制限リージョンへの直接操作になるので、SCP に拒否されます。

### GuardDuty は GuardDuty ポリシーを使う

GuardDuty の自動展開は、GuardDuty ポリシーを使うのが適しています。

| 方式 | SCP の影響 |
| --- | --- |
| GuardDuty ポリシー | 受けない |
| 従来の自動有効化 | 設定操作は拒否される。設定済みの適用処理は未確認 |
| Terraform や Lambda などの独自実装 | 受ける |

GuardDuty ポリシーは、Organizations の宣言型ポリシー（`GUARDDUTY_POLICY`）の一種で、どの OU やアカウントで GuardDuty を自動有効化するかを管理します。ポリシーを有効化すると、リージョンごとの従来の自動有効化の設定は適用されなくなります。

`default` とリージョンごとの上書きを書けるので、「東京は基本検出に加えて保護プランも有効化、制限リージョンは基本検出のみ」という設計もポリシーで表現できます。

ただし、ポリシーが管理するのは有効化だけで、エンティティリストや抑制ルールのような検知のカスタマイズは対象外です。

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-organization-policies-considerations.html

### Security Hub CSPM は Central Configuration を使う

Security Hub CSPM は、Central Configuration と宣言型ポリシー（`SECURITYHUB_CSPM_POLICY`）の 2 つの方式があります。

注意してほしいのは、AWS サポートが SCP の影響を受けないと回答したのは Central Configuration で、宣言型ポリシーについては確認されていない点です。GuardDuty ポリシーも宣言型ポリシーの一種ですが、だから Security Hub CSPM の宣言型ポリシーも同じ動きをするとは言えません。

| | Central Configuration | 宣言型ポリシー |
| --- | --- | --- |
| 位置づけ | レガシー機能 | 置き換え先として推奨 |
| リージョンごとの設定差 | 不可 | 可 |
| ホームリージョン | 必要 | 概念がない |
| 集約の管理 | 同じ仕組みの中で設定 | 別途設定が必要 |
| SCP の影響 | 受けない | 未確認 |

Central Configuration のポリシーは、ホームリージョンと全てのリンクリージョンに同じ内容が適用されます。一部のリージョンだけに効くポリシーは作れません。

そのため、当初考えていた「東京ではセキュリティ基準を有効化して、制限リージョンでは集約だけ」という設計は、Central Configuration では表現できません。

API の `EnableSecurityHub` なら `EnableDefaultStandards=false` で標準なしの有効化ができますが、Central Configuration のポリシーで標準をゼロにできるかは、ドキュメントでは確認できませんでした。

選択肢としては次の 3 つがあります。

- Central Configuration で全リージョン同一の設定にする。標準を有効化するなら、制限リージョンでも同じ標準が有効になる
- 宣言型ポリシーでリージョンごとに設定する。ただし SCP の影響は未確認なので、新規アカウントで検証が必要
- 特定のアカウントを self-managed にして、リージョンごとに自分で設定させる。ただし、制限リージョンへの直接操作になるので、SCP に拒否されると思われる

個人的には、まず Central Configuration で成立させるのが現実的だと思います。AWS サポートの回答で裏付けられた構成で、SCP に例外を作らずに集約まで実現できるからです。制限リージョンで標準を有効化することのコストが気になるようなら、宣言型ポリシーを検証する、という順番がよいと考えています。

https://docs.aws.amazon.com/securityhub/latest/userguide/configuration-policies-overview.html

https://docs.aws.amazon.com/securityhub/latest/userguide/orgs-policies-how-they-work.html

## コスト面で考えておくこと

制限リージョンでも、GuardDuty の基本脅威検出は課金対象になり得ます。

GuardDuty の CloudTrail 管理イベントの分析は、100 万イベントあたりの従量課金です。リージョンごとに初めて有効化したときは 30 日間の無料トライアルがあり、組織ではアカウントごとに適用されます。

グローバルサービスのイベントは、有効化した全リージョンで処理されます。GuardDuty ポリシーのドキュメントにも、全リージョンを対象にすると追加のコストが発生する場合があると書かれています。

未使用リージョンで実際にいくらかかるのかは、公式の料金ページからは分かりませんでした。基本脅威検出は全対象リージョンで有効化し、保護プランは対象リソースの有無や費用を見て判断するのがよいと思います。無料トライアルの期間中に、実際のイベント量と見積もりを確認しておくと安心です。

https://aws.amazon.com/guardduty/pricing/

Security Hub CSPM のクロスリージョン集約自体は無料です。ただし、Finding の取り込みは月 1 万イベントまで無料で、超えると課金されます。GuardDuty の Finding もこの対象だと思いますが、GuardDuty を名指しした記述は見つけられませんでした。セキュリティチェックと AWS Config の料金も別にかかるので、制限リージョンで標準を有効化すると、その分が上乗せされます。

また、新しい AWS Security Hub では、Essentials プランを有効化しなければ追加料金なしで使えて、クロスリージョン集約も含まれています。Finding を集約するだけなら、GuardDuty の料金だけで済む可能性があります。

ただ、新しい Security Hub は今回の AWS サポートへの確認の対象外で、リージョン制限 SCP の下で同じ構成が動くか、集約時の `GetFindings` や EventBridge の挙動がどうなるかは確認できていません。料金ページの FAQ と有効化ドキュメントで、Essentials プランが自動で含まれるのか選択式なのか、記載が食い違って見える点もありました。この記事では Security Hub CSPM の構成で書いています。

https://aws.amazon.com/security-hub/pricing/

## 今回確認できなかったこと

最後に、確認できなかった点をまとめておきます。

- SCP で拒否された API 操作が、GuardDuty の Finding を直接起動するか
- クロスリージョン集約の複製処理が使う、具体的な認証主体
- 従来方式で設定済みの自動有効化が、新規アカウントへの適用時に SCP の影響を受けるか
- Security Hub CSPM の宣言型ポリシーが、リージョン制限 SCP の影響を受けるか
- Central Configuration のポリシーで、標準を有効化せずに Security Hub CSPM だけを有効化できるか
- 新しい Security Hub で、同様の構成が動作するか
- 集約の複製遅延の具体的な値
- 未使用リージョンで発生する GuardDuty の具体的な金額

AWS サポートの回答は、AWS 側の検証環境と一般的なリージョン制限 SCP を前提にしたものです。記事内の SCP、IAM ポリシー、Athena クエリのサンプルも、私自身は動作を試していません。

## まとめ

SCP でリージョン制限をかけていても、GuardDuty の基本脅威検出は制限対象リージョンで有効化しておく価値があると考えています。SCP の例外や設定変更で統制が崩れたときに、気付くための手段として残しておきたいからです。

実際に有効化するときは、リージョン制限 SCP が影響するのは GuardDuty の動作ではなく、IAM ロールが制限リージョンへ直接行う API 操作だと押さえておくと整理しやすいです。

今回の内容をもとに、私なりに設計の流れをまとめると次のようになります。

1. 全対象リージョンに、GuardDuty ポリシーで基本脅威検出を展開する。保護プランは、リージョンごとの上書きで利用リージョンに絞る
2. Security Hub CSPM は Central Configuration で展開し、東京をホームリージョン、制限リージョンをリンクリージョンにしてクロスリージョン集約を設定する
3. 検知結果は東京の `GetFindings` と EventBridge で監視する。この構成なら、SCP の `NotAction` への追加は不要
4. 制限リージョンへ直接操作したい場合は、専用ロールを SCP の対象から除外する。IAM 権限の最小化と信頼ポリシーの管理もあわせて行う
5. SCP の拒否イベントは、GuardDuty とは別に CloudTrail で監視する
6. 制限リージョンで標準を有効化するかはコストを見て判断する。リージョンごとに分けたいなら、宣言型ポリシーを新規アカウントで検証してから採用する

ここまで書いておいてなんですが、検知結果の集約から新規アカウントへの展開まで、AWS 側の仕様に依存する部分が多いです。採用前には、テスト用のアカウントとリージョンで、有効化から Finding の集約までを一通り試してみてください。

この記事がどなたかの役に立つと嬉しいです。
