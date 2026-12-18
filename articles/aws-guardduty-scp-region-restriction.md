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

とはいえ、有効化するとなると、リージョン制限の SCP が GuardDuty 、検知結果を見るために SCP に例外を作る必要があるのか、といった疑問が出てきます。公式ドキュメントだけでは判断できない部分があったので、そこも調べました。

そこで今回は、制限対象リージョンで GuardDuty を有効化する理由と、SCP に例外を設けずに検知結果を監視する方法を整理します。

この記事では、東京リージョンだけを利用許可リージョンにして、それ以外を SCP で禁止している組織を想定します。制限対象リージョンも含めて、Organizations のポリシー機能で GuardDuty と Security Hub CSPM を自動で有効化し、検知結果は東京から確認する構成です。

なお、この記事で扱うのは Security Hub CSPM（ASFF 形式）です。2025 年 12 月に一般提供が始まった新しい AWS Security Hub は対象にしていません。

## 先に結論

:::message
- SCP でリージョン制限をしていても、制限対象リージョンで GuardDuty の基本脅威検出を有効化しておく価値がある
- 今回調べた範囲では、リージョン制限 SCP は GuardDuty の検知や、検知結果の連携・集約、自動有効化に影響しない
- Security Hub CSPM で検知結果を東京に集約すれば、日常的な監視のために SCP へ例外を設ける必要はない
:::

## なぜ SCP で制限しているリージョンでも GuardDuty が必要なのか

### AWS が全リージョンでの有効化を推奨している理由

GuardDuty のドキュメントでは、使っていないリージョンも含めて、サポートされる全リージョンで有効化することが推奨されています。GuardDuty は、有効化したリージョンごとに、そのリージョンの CloudTrail の管理イベント、VPC フローログ、DNS クエリログを分析します。使っていないリージョンでも、不正な活動や普段と違う活動があれば、Finding を生成できるためです。

もう 1 つ見ておきたいのが、グローバルサービスのイベントです。IAM や STS などのグローバルサービスの CloudTrail イベントは、GuardDuty が有効化した各リージョンに複製して処理します。有効化していないリージョンでは、この処理が行われません。

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html

### SCP を設定していても残るリスク

SCP と GuardDuty は、そもそも役割が違います。SCP は、許可する操作の範囲を決めて、範囲外の操作を拒否する予防的統制です。一方 GuardDuty は、実際に起きた活動を分析して、疑わしいものに気付く発見的統制です。

SCP が想定どおりに効いていれば、GuardDuty の出番は少ないはずです。ただ、SCP でリージョンを制限しても、制限対象リージョンでの操作を完全に防げるわけではありません。公式ドキュメントから分かるのは次の 2 点です。

- 管理アカウントは SCP の対象外で、サービスリンクロールにも SCP は効かない
- `aws:RequestedRegion` が見るのは API の呼び出し先のリージョンで、操作の影響先までは制御しない。S3 のレプリケーションのように、リージョンをまたいで影響するサービスもある

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html

運用面では、SCP の設定ミスや変更、一時的な解除、OU の移動で、統制の効き方が変わるリスクもあると考えています。「SCP が正しく効いている限りは安全」という前提を置くと、その前提が成り立たなくなったときに気付く手段がありません。また、認証情報が漏洩した場合、SCP で操作を拒否できても、侵害された事実は残ります。そうした兆候に気付くためにも、GuardDuty を有効化しておく意味はあると思います。

有効化するのは基本脅威検出を基本に考えています。S3 や EKS などの追加の保護プランは、対象リソースの有無や費用を見て、別に判断するのがよいと思います。

### オプトインリージョンはどうするか

有効化していないオプトインリージョンまで、GuardDuty のためだけに有効化する必要はないと考えています。有効化するまで IAM のデータや認証情報が使えず、攻撃者もリソースを作れないので、リスクは低いと思うからです。ただし、有効化したオプトインリージョンは、通常のリージョンと同じように GuardDuty の対象に含めたほうがよいです。

## SCP で拒否された操作も GuardDuty で検知されるのか

「SCP で拒否された操作が GuardDuty の Finding になる」と明記した情報は、公式ドキュメントにも、今回調べた範囲にもありませんでした。

分かっているのは、GuardDuty が失敗した API 呼び出しも扱うことです。Finding には失敗した呼び出しのエラーコードが表示され、`AnomalousBehavior` では、成功した呼び出しと `access denied` などの失敗した呼び出しが分けて表示されます。ただ、`AnomalousBehavior` は機械学習モデルが異常と判断したときに出る Finding なので、拒否されただけで必ず Finding になるとは言えません。

なので、「SCP の拒否を GuardDuty で検知できるから有効化する」という話ではありません。SCP の拒否イベントそのものを把握したいなら、CloudTrail を使ったルールベースの監視を別に検討するのがよいと思います。SCP による拒否は CloudTrail のエラーメッセージに記録されますが、記録の形式はサービスによって違います。

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings-summary.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html

## リージョン制限 SCP は GuardDuty の動作に影響するのか

### 検知・連携・集約・自動有効化への影響

公式ドキュメントには、GuardDuty が CloudTrail の管理イベント、VPC フローログ、DNS クエリログを独立したデータストリームから直接取得することが書かれています。サービスリンクロールに SCP が効かないことも書かれています。ただ、Security Hub CSPM への連携、クロスリージョン集約、自動有効化まで SCP の影響を受けないのかは、ドキュメントだけでは判断できませんでした。

そこで、一般的なリージョン制限 SCP（Control Tower の CT.MULTISERVICE.PV.1 相当）を前提に調べたところ、次の整理になりました。

| 処理 | リージョン制限 SCP の影響 |
| --- | --- |
| GuardDuty による脅威検知 | なし |
| GuardDuty から Security Hub CSPM への検知結果の連携 | なし |
| Security Hub CSPM のクロスリージョン集約 | なし |
| GuardDuty ポリシーによる自動有効化 | なし |
| Security Hub CSPM の中央設定による自動有効化 | なし |
| 委任管理者の IAM ロールによる、制限対象リージョンへの直接的な API 操作 | あり |

:::message
この内容は CT.MULTISERVICE.PV.1 相当の SCP を前提にした調査結果で、私が自分の環境で試した結果ではありません。あらゆる SCP や構成で同じ動きになることを保証するものでもないので、採用前には自分の環境で確認してください。
:::

https://docs.aws.amazon.com/controltower/latest/controlreference/ou-region-deny.html

なお、GuardDuty のサービスリンクロールは、EC2 や S3 のメタデータ取得や機能の管理に使われるもので、ログ分析は別の経路です。「サービスリンクロールだから止まらない」と覚えるより、「ログ分析は独立したストリームで、周辺の処理はサービスリンクロールで動く」と理解するほうが正確だと思います。

### SCP の影響を受ける処理と受けない処理

今回調べた範囲で影響を受けるのは、委任管理者などのメンバーアカウントの IAM ロールが、制限対象リージョンに直接行う API 操作です。委任管理者アカウントのロールから制限対象リージョンへ、GuardDuty の `UpdateOrganizationConfiguration`、`CreateMembers`、`ListFindings`、`GetFindings` や、Security Hub CSPM の `GetFindings` を実行すると、SCP に拒否されます。SCP の対象から除外したロールであれば、実行できます。

つまり、検知は動いているのに、委任管理者が制限対象リージョンの Finding を直接取得できない、という状態になります。Control Tower のリージョン拒否コントロールの既定の除外リストにも、`guardduty:*`、`events:*`、`securityhub:*` は入っていません。

この結果から、制限対象リージョンの GuardDuty を運用するうえでは、直接操作の経路をどう扱うかが論点になります。次の章で書く、東京に集約して見る方法なら、この経路を使わずに済みます。

### 新規アカウントへの自動有効化はどうなるか

新規アカウントへの自動有効化は、方式によって SCP の影響が違います。

| 方式 | リージョン制限 SCP の影響 |
| --- | --- |
| GuardDuty ポリシー | なし |
| 従来の GuardDuty 自動有効化 | 設定操作は拒否される。設定済みの適用処理が止まるかは未確認 |
| Security Hub CSPM の中央設定 | なし |
| Terraform や Lambda が通常の IAM ロールで制限対象リージョンの API を直接実行 | あり。直接の API 操作なので拒否される |

Security Hub CSPM で今回調べたのは、中央設定を使う構成です。中央設定はレガシー機能で、現在 AWS は新規導入では宣言型ポリシー（`SECURITYHUB_CSPM_POLICY`）を推奨しています。宣言型ポリシーとリージョン制限 SCP の組み合わせは確認していないので、新しく始めるなら先に検証したほうがよいと思います。

GuardDuty ポリシーを使うときは、監視漏れにつながる次の 2 点に注意してください。

- `GUARDDUTY_POLICY` のポリシータイプを有効化すると、ポリシーをアタッチしていなくても、従来のリージョンごとの自動有効化の設定は適用されなくなる。従来の設定に頼っている環境では、先にポリシーを用意しないと、新規アカウントで GuardDuty が有効にならない
- 組織の管理アカウントでは、GuardDuty のサービスリンクロールがすでに存在していないと、ポリシーで有効化されない

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-organization-policies-considerations.html

https://docs.aws.amazon.com/securityhub/latest/userguide/central-configuration-intro.html

## SCP に例外を設けずに検知結果を監視する方法

### Security Hub CSPM によるクロスリージョン集約

制限対象リージョンの検知結果は、Security Hub CSPM のクロスリージョン集約で東京に集めます。

```mermaid
flowchart LR
  subgraph restricted["制限対象リージョン（SCP で利用禁止）"]
    GD1["GuardDuty"] --> SH1["Security Hub CSPM"]
  end
  subgraph tokyo["東京リージョン（ホームリージョン）"]
    GD0["GuardDuty"] --> SH0["Security Hub CSPM"]
    SH0 --> MON["GetFindings / EventBridge"]
  end
  SH1 -- "クロスリージョン集約" --> SH0
```

- 制限対象リージョンでも、GuardDuty と Security Hub CSPM を有効化する
- 東京をホームリージョン、制限対象リージョンをリンクリージョンにして、クロスリージョン集約を設定する
- 検知結果の確認と監視は、東京の `GetFindings` と EventBridge で行う

集約されるのは Finding のほか、Insight、コントロールのコンプライアンスステータス、セキュリティスコアなどです。更新は双方向で、東京側で Finding のステータスを変えると、リンクリージョン側にも反映されます。

同じアカウント・同じリージョンで GuardDuty と Security Hub CSPM を有効化すれば、GuardDuty から Security Hub CSPM への連携は自動で始まります。一方、集約の設定だけでは Security Hub CSPM は有効化されないので、制限対象リージョンでの有効化は中央設定などで別に行います。

https://docs.aws.amazon.com/guardduty/latest/ug/securityhub-integration.html

https://docs.aws.amazon.com/securityhub/latest/userguide/finding-aggregation.html

### 東京リージョンから監視できる理由

ホームリージョンでは、リンクリージョンの Finding も `GetFindings` で取得できます。EventBridge にも、リンクリージョンの Finding のイベントが near real time で流れます。

`aws:RequestedRegion` が評価するのは、API の呼び出し先のリージョンです。東京に複製された Finding の取得は東京リージョンへの API 呼び出しで、EventBridge のルールも東京に作れば済みます。制限対象リージョンにアクセスしないので、今回想定した構成では、日常的な監視のために SCP へ例外を足す必要はありません。GuardDuty から直接 Finding を取得する場合は、制限対象リージョンごとに API を呼び、EventBridge のルールも各リージョンに作る必要があります。集約すれば、API の呼び出し先もルールも東京だけで済みます。

### 制限対象リージョンへの直接操作が必要な場合

日常の監視は東京で済みますが、詳細な調査などで、制限対象リージョンの GuardDuty を直接見たい場面はあり得ます。その場合は、`NotAction` に API を足すのではなく、操作する特定の IAM ロールを SCP の対象から除外する方法が使えます。`NotAction` に足した API は、すべてのプリンシパルについてリージョン制限の対象外になってしまうためです。Control Tower のリージョン拒否コントロールにも、除外するプリンシパルを指定するパラメータがあります。

ただし、ロールを除外すると、そのロールにはリージョン制限が効かなくなります。除外するロールの ARN にはアカウント ID を明示し（`*` だと、メンバーアカウントで作った同名のロールまで除外される）、IAM 権限と信頼ポリシーを必要最小限に絞ってください。SCP の例外は IAM 権限を付与するものではないので、必要な権限は IAM ポリシーで別に許可します。ロールの引き受けを CloudTrail で監視しておくと、さらに安心です。

日常の監視と直接操作を分けておけば、SCP の例外は、必要なときだけ使う専用ロールに限定できます。

## 未使用リージョンのコストはどう考えるか

制限対象リージョンでも、GuardDuty の基本脅威検出は課金対象になり得ます。CloudTrail 管理イベントの分析は 100 万イベントあたりの従量課金で、グローバルサービスのイベントは有効化した全リージョンで処理されます。GuardDuty ポリシーのドキュメントにも、全リージョンを対象にすると追加のコストが発生する場合がある、と書かれています。未使用リージョンで実際にいくらかかるかは、公式の料金ページからは分かりませんでした。リージョンごとに初めて有効化したときは 30 日間の無料トライアルがあるので、その間の使用状況から、実際の費用を確認できます。個人的には、利用していないリージョンはイベント量が少なく、有効化する価値のほうが大きいと思っています。

基本脅威検出と追加の保護プランは、分けて考えるのがよいと思います。初回の有効化では保護プランの一部が自動で有効になるので、意図しない課金を避けるために、ポリシーなどで保護プランの状態を明示しておくと安心です。リージョンごとに設定を分ける場合の書き方は、公式ドキュメントを確認してください。

Security Hub CSPM のクロスリージョン集約自体は無料です。ただ、Finding の取り込みやセキュリティチェック、AWS Config などの料金は、それぞれ別にかかります。

https://aws.amazon.com/guardduty/pricing/

https://aws.amazon.com/security-hub/cspm/pricing/

https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-organization-policies-how-it-works.html

## 今回確認できていないこと

- SCP で拒否された API 操作が、GuardDuty の Finding の起点になるか
- 従来方式で設定済みの自動有効化が、新規アカウントへの適用時に SCP の影響を受けるか
- Security Hub CSPM の宣言型ポリシーや、新しい Security Hub での動作
- クロスリージョン集約の複製にかかる時間

## まとめ

SCP でリージョン制限をかけていても、GuardDuty の基本脅威検出は制限対象リージョンで有効化しておく価値があると考えています。SCP は使わせないための予防的統制で、設定ミスや変更で効かなくなったときに気付く手段が、GuardDuty のような発見的統制だからです。

今回確認した範囲では、リージョン制限 SCP は GuardDuty の検知や検知結果の集約を妨げません。Security Hub CSPM のクロスリージョン集約で東京に集めれば、日常的な監視のために SCP へ例外を設ける必要もありません。予防的統制を保ったまま、発見的統制も持てるというのが、今回の整理です。

採用前には、テスト用のアカウントとリージョンで、有効化から Finding の集約までを一通り試してみてください。

この記事がどなたかの役に立つと嬉しいです。
