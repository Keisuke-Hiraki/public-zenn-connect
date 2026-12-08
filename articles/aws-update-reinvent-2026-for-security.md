---
title: "re:Invent 2026 の AWS セキュリティ・アイデンティティ・ガバナンス関連のアップデートをまとめてみた"
emoji: "🗓️"
type: "tech"
topics: ["aws", "security", "reinvent"]
published: false
publication_name: cscloud_blog
---

こんにちは、CSC の [CloudFastener](https://cloud-fastener.com/) というプロダクトで TAM のポジションで働いている平木です！

re:Invent 本番と、その前に始まる通称 pre:Invent の期間は、AWS のアップデートが一気に出てきます。この記事では 2026年 11月 1日から 12月 7日までに発表された、セキュリティ・アイデンティティ・ガバナンスに関するアップデートを 147件にまとめました。

各アップデートはタイトルを見出しにして「対象サービス」「公開日」「ステータス」「概要」を順に記載しています。気になるカテゴリから読んでください。

:::message
この記事の 5行まとめ

- 対象期間は 2026/11/01 から 12/07 で、147件を 7カテゴリに整理しました
- Security Hub が脆弱なソフトウェアの実行検知、SBOM インベントリ、Google Cloud 対応などを GA しています
- IAM / EKS のエージェント・ワークロード ID や AWS Sign-In の Enterprise-Managed Authorization など、AI エージェントの認証・認可まわりの発表が目立ちます
- AWS Continuum は GA と Gated Preview のものが混在しているので、ステータスを確認してください
- WAF による API・LLM・MCP エンドポイントの自動検出、耐量子暗号 (PQC) 対応の拡大も GA しています
:::

## ステータスの見方

各アップデートのステータスは次の基準で表記しています。Preview 系の区分は各発表の記載をもとに本記事で整理したものです。

| ステータス | 意味 | 本番利用 |
| --- | --- | --- |
| GA (General Availability) | 一般提供。誰でも利用できる正式版 | 可能 |
| Public Preview | 誰でも自分で試せるプレビュー。仕様変更や制限があり、正式版ではない | 非推奨 |
| Gated Preview | 申請や承認を経た人だけが使えるプレビュー。ウェイトリストや申込フォームがある | 非推奨 |
| Private Preview | 招待や選定された一部の顧客だけが使えるプレビュー | 非推奨 |
| アップデート | 既存機能の API 変更、リージョン拡大、料金変更など | 該当機能の GA 状況に従う |

:::message
読む前の注意点
- 「GA」は AWS What's New で一般提供として発表されたものを指します。新サービスだけでなく、既存サービスへの機能追加の GA も含みます
- 「アップデート (API変更)」は公式発表がなく AWS API Changes にだけ現れた変更です。細かい仕様変更が中心なので、利用前に API リファレンスで確認してください。公開日は API Changes に載った変更日です
- Preview と発表されていても、公開範囲の記載がないものは「Preview（公開範囲の記載なし）」としています
- 1つの発表の中で Public Preview と Gated Preview が混在するものは「Public Preview / Gated Preview」としています
:::

## 件数サマリ

ステータス別とカテゴリ別の件数です。

| ステータス | 件数 |
| --- | --- |
| GA | 108 |
| Public Preview | 4 |
| Public Preview / Gated Preview | 1 |
| Gated Preview | 4 |
| Private Preview | 1 |
| Preview（公開範囲の記載なし） | 3 |
| アップデート（API変更） | 22 |
| アップデート（リージョン拡大） | 1 |
| アップデート（料金） | 2 |
| 合計 | 147 |

| カテゴリ | 件数 |
| --- | --- |
| 脅威検知・脆弱性管理 | 22 |
| ネットワーク・アプリ防御 | 26 |
| アイデンティティ・アクセス管理 | 40 |
| データ保護・暗号化・鍵管理 | 23 |
| ガバナンス・コンプライアンス・ログ | 22 |
| AI/エージェントセキュリティ | 11 |
| インシデント対応・運用 | 3 |
| 合計 | 147 |

## 脅威検知・脆弱性管理

脅威検知・脆弱性管理に関するアップデートが 22件ありました。公開日の新しい順に並べています。

### AWS Continuum for software supply chain を発表

- 対象サービス: AWS Continuum
- 公開日: 2026年12月1日
- ステータス: Public Preview / Gated Preview

AWS Continuum の software supply chain 機能で、OSS パッケージや MCP サーバーをインストール前に検査し、悪意があると判定されたものをブロックします。開発者のワークステーション、ビルドパイプライン、AI コーディングエージェントに接続でき、振る舞い検知エンジンがブロックリストを更新し続けます。ブロック機能は米国東部バージニア北部、米国西部オレゴン、フランクフルトで提供され、パッケージ評価ごとの課金です。

https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/

### AWS Continuum web app を発表

- 対象サービス: AWS Continuum
- 公開日: 2026年12月1日
- ステータス: Gated Preview

AWS Continuum web app は、セキュリティの検出結果と Continuum のアクションを1か所にまとめたツールです。自然な言葉でセキュリティに関する質問ができ、検出結果を環境の情報や根拠とともに確認し、設定したガードレールの範囲内で修正案を実行できます。コード脆弱性、ペネトレーションテスト、ソフトウェアサプライチェーン、エージェント、脅威の各機能と Security Hub の結果を表示でき、利用にはアクセス申請が必要です。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-web-app-gated-preview/

### AWS Continuum for code vulnerabilities が OpenAI Daybreak と連携

- 対象サービス: AWS Continuum
- 公開日: 2026年12月1日
- ステータス: GA

AWS Continuum for code vulnerabilities が OpenAI Daybreak と連携し、Codex 上のコード脆弱性対応に AWS 環境の情報を取り込めるようになりました。Daybreak の検出結果をネットワーク経路やアクセスポリシーに照らして、実際に到達可能かどうかを確認し、ビジネスへの影響で優先度を付けます。Continuum が提案するパッチは Codex が対象コードに合わせ、ビルドと既存テストで修正を検証できます。

https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-integrates-openai-daybreak/

### AWS Continuum for threats を発表

- 対象サービス: AWS Continuum
- 公開日: 2026年12月1日
- ステータス: Gated Preview

AWS Continuum for threats は、AWS 環境の脅威を検知、調査し、対応まで行う AWS Continuum の機能です。Amazon GuardDuty、AWS CloudTrail、AWS Config のシグナルにインフラやビジネスの文脈を加え、優先度の高い脅威について調査レポートと推奨対応を提示し、ガードレールの範囲内で一部の対応を自動実行できます。利用にはアクセス申請が必要で、対応アクションは侵害された IAM 認証情報の隔離と EC2 インスタンスの隔離に限られ、利用リージョンも限定されています。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-threats-gated-preview/

### AWS Continuum for penetration testing の継続的ペネトレーションテストと脅威モデリングを提供開始

- 対象サービス: AWS Continuum
- 公開日: 2026年12月1日
- ステータス: GA

AWS Continuum for penetration testing は、継続的ペネトレーションテストと脅威モデリングの 2機能を提供します。前者は CI/CD パイプラインからデプロイ時に自動でセキュリティテストを実行して結果と修正ガイダンスをパイプライン出力に表示し、後者は設計文書やソースコードを STRIDE フレームワークで分析してリスクを洗い出します。利用できるのは 15のリージョンで、新しいコンソールは 米国東部バージニア北部と米国西部オレゴンのみです。

https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-continuous-pentest-ga/

### Amazon Inspector が ECR と EC2 の検出結果の実行時到達可能性分析を拡張

- 対象サービス: Amazon Inspector
- 公開日: 2026年11月23日
- ステータス: GA

Amazon Inspector が ECR のコンテナイメージと EC2 インスタンスの検出結果に実行時到達可能性分析を適用するようになりました。脆弱なパッケージが実際にアプリケーションのパスや実行中のプロセスに含まれるかを判定し、到達可能性のある脆弱性に絞って優先的に対処できます。EC2 の対象にするには Inspector VM Scanner によるエージェントベースのスキャンが必要で、追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/inspector-runtime-reachability/

### AWS Continuum for penetration testing がテスト実行前にタスク時間を見積もり可能に

- 対象サービス: AWS Continuum
- 公開日: 2026年11月20日
- ステータス: GA

AWS Continuum for Penetration Testing で、ペネトレーションテストを実行する前に課金対象のタスク時間を見積もれるようになりました。Pentest cost estimate タブから、アプリケーションの範囲を簡易分析した結果と過去のテスト実績に基づく時間の範囲を取得でき、最大タスク時間の上限を決める際の目安になります。見積もりの取得は無料ですが、あくまで目安であり、実際の時間は上下する場合があります。

https://aws.amazon.com/about-aws/whats-new/2026/11/continuum-pentest-cost-estimates/

### AWS Continuum for penetration testing が一時停止と再開に対応

- 対象サービス: AWS Continuum
- 公開日: 2026年11月19日
- ステータス: GA

AWS Continuum for Penetration Testing で、実行中のペネトレーションテストジョブを一時停止し、最後に保存されたチェックポイントから再開できるようになりました。デプロイやメンテナンスの時間帯に停止でき、失敗したジョブも結果や完了済みの作業を失わずに再開でき、再開前にタスク時間の上限引き上げ、期限切れ認証情報の差し替え、ネットワーク設定や VPC 設定の更新もできます。スコープは変更できず、再開できるのはジョブ作成から 7日以内で、Web アプリまたは StopPentestJob と ResumePentestJob の API で操作します。

https://aws.amazon.com/about-aws/whats-new/2026/11/continuum-pentest-pause-resume/

### Amazon VPC Flow Logs が Amazon EKS のメタデータに対応

- 対象サービス: Amazon VPC Flow Logs
- 公開日: 2026年11月19日
- ステータス: GA

Amazon VPC Flow Logs のレコードに、Amazon EKS のメタデータを付与できるようになりました。トラフィックの送受信元がどの Kubernetes Pod かをフローログから特定でき、IP のマッピング作業やノード上のエージェントなしに、セキュリティ調査やトラブルシューティングを進められます。VPC またはサブネットのフローログのフォーマットに EKS 用のフィールドを追加して使い、Pod は EC2 上で動作し Amazon VPC CNI plugin を使っている必要があります。EKS メタデータ自体に追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-flow-logs-amazon-eks-metadata/

### Amazon Inspector Code Security が GitHub Enterprise Server とプライベート接続に対応

- 対象サービス: Amazon Inspector
- 公開日: 2026年11月19日
- ステータス: GA

Amazon Inspector Code Security が GitHub Enterprise Server に対応し、GHES と GitLab Self-Managed へのプライベート接続もサポートしました。Amazon VPC 設定または AWS CodeConnections 経由で、ファイアウォールを AWS の IP 範囲全体に開放せずに、自社コード、サードパーティ依存関係、Infrastructure as Code をスキャンできます。あわせて、修正案をレビュー可能なプルリクエストにする自動修正の機能も追加され、対象は高信頼度の修正がある SAST の検出のうち、設定した重大度以上のものです。

https://aws.amazon.com/about-aws/whats-new/2026/11/inspector-code-ghes-private-network/

### AWS Security Hub が導入ソフトウェアと利用状況からリソースの重要度を推定

- 対象サービス: AWS Security Hub
- 公開日: 2026年11月17日
- ステータス: GA

AWS Security Hub がリソースにインストールされているソフトウェアや利用状況から、そのリソースの事業上の重要度を推定するようになりました。タグ付けが不十分で重要度が Unknown になっていたリソースにも評価が付き、エクスポージャー findings の優先順位付けに使えます。追加の設定やタグ付けは不要で、Security Hub Essentials プランに追加料金なしで含まれます。

https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-resource-criticality/

### Amazon Corretto 2026年 11月のクリティカルセキュリティパッチ

- 対象サービス: Amazon Corretto
- 公開日: 2026年11月17日
- ステータス: GA

Amazon Corretto の 2026年11月分のクリティカルセキュリティパッチ更新が公開されました。LTS と Feature Release が対象で、Corretto 27、25、21、17、11、8 の各更新版ビルドが提供されています。Corretto のホームページからダウンロードできるほか、Linux では Apt、Yum、Apk リポジトリを設定して入手できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-corretto-nov-2026-updates/

### AWS Security Hub が Google Cloud Platform に統合セキュリティ管理を拡張

- 対象サービス: AWS Security Hub
- 公開日: 2026年11月17日
- ステータス: GA

AWS Security Hub が Google Cloud Platform のリソースの監視に対応し、AWS、Azure、GCP を同じコンソールで管理できるようになりました。仮想マシン、Artifact Registry のコンテナイメージ、Cloud Run functions、ID などを自動で検出します。設定ミス、インターネット露出、ソフトウェア脆弱性の確認や、CIS Benchmarks for Google Cloud Platform Foundations に対する評価ができます。GCP 連携の作成時から 30日間の無料トライアルがあり、その後は同等の AWS リソースと同じ料金です。

https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-gcp/

### Amazon ECR に拡張スキャンの最大サイズを超えるイメージのスキャンステータスを追加

- 対象サービス: Amazon ECR
- 公開日: 2026年11月17日
- ステータス: アップデート（API変更）

Amazon ECR に、拡張スキャンの対象として大きすぎるイメージを示す IMAGE_SIZE_EXCEEDED というスキャンステータスが追加されました。DescribeImageScanFindings、DescribeImages、StartImageScan の3つのメソッドがこのステータスを返すようになり、スキャンできなかった理由を把握できます。

https://awsapichanges.com/archive/changes/a370bc-api.ecr.html

### AWS Security Hub が EC2 上で脆弱なソフトウェアが実行されていることを検出

- 対象サービス: AWS Security Hub
- 公開日: 2026年11月16日
- ステータス: GA

AWS Security Hub が、既知の脆弱性を持つソフトウェアが Amazon EC2 インスタンス上で実際に実行されていることを検出できるようになりました。露出に関する検出結果に新しい特性が追加され、実行されていないソフトウェアの同じ脆弱性より高く評価されるため、実行時の露出に基づいて優先的に対処できます。Amazon GuardDuty Runtime Monitoring と Amazon Inspector VM Scanner のデータを利用し、Security Hub Essentials プランに追加費用なしで含まれます。

https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-detects-vulnerable-software/

### AWS Security Hub の Network Scanning が Amazon RDS データベースインスタンスのスキャンに対応

- 対象サービス: AWS Security Hub
- 公開日: 2026年11月16日
- ステータス: GA

AWS Security Hub の Network Scanning が Amazon RDS の DB インスタンスのスキャンに対応しました。パブリックアクセスが設定された RDS インスタンスを実際にプローブし、インターネットから到達可能なポートごとに検出結果を出力します。すでに Network Scanning を使っている利用者は自動で有効になり、その他の既存利用者はアカウントとリージョンごと、または設定ポリシーで組織全体に対して有効化します。

https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-network-scanning-rds/

### Amazon GuardDuty Investigation に調査の手順記録を取得する ListInvestigationRecords を追加

- 対象サービス: Amazon GuardDuty
- 公開日: 2026年11月12日
- ステータス: アップデート（API変更）

Amazon GuardDuty の API 更新で、完了した調査の手順や推論過程を返す ListInvestigationRecords が追加されました。管理者は組織内の任意の調査の記録を参照でき、メンバーアカウントは自分の調査のみ参照できます。また GetInvestigation は調査範囲の詳細と構造化されたサマリーを返し、ListInvestigations はフィルター条件と調査タイプを指定できるようになりました。

https://awsapichanges.com/archive/changes/981bee-guardduty.html

### AWS Continuum のペネトレーションテストにクリーンアップ戦略を設定可能に

- 対象サービス: AWS Continuum
- 公開日: 2026年11月12日
- ステータス: アップデート（API変更）

AWS Continuum の API である CreatePentest と UpdatePentest に cleanUpStrategy パラメータが追加されました。ペネトレーションテストのジョブ完了後に、作成されたリソースをどう後始末するかを指定できます。選択肢は BEST_EFFORT_DELETE と RETAIN_ALL の 2つです。

https://awsapichanges.com/archive/changes/981bee-securityagent.html

### AWS Cloud WAN がフローログに対応

- 対象サービス: AWS Cloud WAN
- 公開日: 2026年11月11日
- ステータス: GA

AWS Cloud WAN が VPC Flow Logs に対応しました。VPC 間、リージョン間、Direct Connect や Site-to-Site VPN、SD-WAN で接続されたオンプレミスとの IP トラフィックを、複数アカウントのログを集めることなく一元的に確認でき、トラブルシューティングや容量計画、異常検知、監査記録に使えます。コアネットワーク全体、コアネットワークエッジ、個別アタッチメントのいずれの単位でも有効化でき、出力先は CloudWatch Logs、S3、Data Firehose です。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-cloud-wan-flow-logs/

### AWS Security Hub がコンピューティングリソースの SBOM インベントリを提供

- 対象サービス: AWS Security Hub
- 公開日: 2026年11月6日
- ステータス: GA

AWS Security Hub が組織全体のコンピュートリソースにインストールされたソフトウェアパッケージを一覧できる SBOM インベントリを提供するようになりました。Amazon Inspector が EC2、ECR コンテナイメージ、Lambda 関数向けに生成する SBOM から自動で構築され、パッケージのバージョンや種別、インストール先リソース数を絞り込みやグループ化して確認できます。Security Hub Essentials に含まれ追加料金はなく、Amazon Inspector が有効な環境で自動的に反映されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-sbom-inventory/

### Amazon EC2 が ImdsV1Enabled CloudWatch メトリクスを公開

- 対象サービス: Amazon EC2
- 公開日: 2026年11月5日
- ステータス: GA

Amazon EC2 が、IMDSv1 がまだ有効なインスタンスを示す ImdsV1Enabled という CloudWatch メトリクスを発行するようになりました。アカウントやリージョンをまたいだ IMDSv2 への移行状況を把握でき、CloudWatch のダッシュボードやアラームで移行漏れを検出できます。すべての AWS リージョンで追加料金なしで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/ec2-imdsv1enabled-cloudwatch-metric/

### EC2 の Amazon Machine Image を Amazon Inspector で脆弱性スキャン可能に

- 対象サービス: Amazon Inspector
- 公開日: 2026年11月2日
- ステータス: GA

Amazon Inspector が EC2 の AMI を、インスタンスを起動したり追加ソフトウェアを導入したりせずにスキャンし、ソフトウェアの脆弱性を検出できるようになりました。AMI カタログの継続的な監視、EC2 コンソールからの個別スキャン、アカウント単位や組織全体での有効化に対応し、結果は Security Hub にも連携されます。スキャン結果は Allowed AMIs の設定や EC2 Image Builder パイプラインにも活用でき、Amazon Inspector が提供されているすべての商用リージョンで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/ec2-amis-scanned-through-inspector/


## ネットワーク・アプリ防御

ネットワーク・アプリ防御に関するアップデートが 26件ありました。公開日の新しい順に並べています。

### AWS WAF の Web ACL を Amplify Gen 3 アプリに関連付け可能に

- 対象サービス: AWS WAF
- 公開日: 2026年12月1日
- ステータス: アップデート（API変更）

AWS WAFV2 で、Web ACL を AWS Amplify Gen 3 のアプリに関連付けて保護できるようになりました。AssociateWebACL と DisassociateWebACL で関連付けと解除を行い、GetWebACLForResource で保護している Web ACL を確認できます。ListResourcesForWebACL は AMPLIFY_GEN_3 というリソースタイプを受け付け、関連付け済みのアプリを一覧できます。

https://awsapichanges.com/archive/changes/3f9c5d-wafv2.html

### Amazon VPC SSE connect でネットワークアクセスを保護

- 対象サービス: Amazon VPC
- 公開日: 2026年11月29日
- ステータス: GA

Amazon VPC SSE connect は、サードパーティの Security Service Edge サービスを AWS のネットワークファブリック内に組み込むマネージド機能です。プロバイダーのクラウドを経由する遠回りや VPC ごとのコネクタ用アプライアンスが不要になり、プライベートアプリ、パブリックアプリ、SaaS への安全なアクセス、脅威の検査、情報漏えい対策を一元管理できます。AWS Transit Gateway か AWS Cloud WAN 上のネットワークが前提で、提供開始時のプロバイダーは Cisco、Netskope、Versa Networks、29のリージョンで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-sse-connect-ga/

### Amazon EFS にマウント接続情報を取得する CreateMountSession を追加

- 対象サービス: Amazon EFS
- 公開日: 2026年11月29日
- ステータス: アップデート（API変更）

Amazon EFS に CreateMountSession が追加され、ファイルシステムの接続エンドポイントとして、アドレス、ポート、接続時に提示するシークレットトークンを取得できます。ただし NetworkOrigin に関するドキュメント記述は VPC 外からのマウントと食い違っており、詳細は AWS の公式ドキュメントでの確認が必要です。あわせて CreateMountTarget と DescribeMountTargets が、マウントターゲットの状態の詳細を示す StatusMessage を返すようになりました。

https://awsapichanges.com/archive/changes/00b199-elasticfilesystem.html

### AWS WAF の Web ACL を Elastic Load Balancing for Envoy に関連付け可能に

- 対象サービス: AWS WAF
- 公開日: 2026年11月25日
- ステータス: アップデート（API変更）

AWS WAFV2 で、Web ACL を Elastic Load Balancing のプロキシに関連付けられるようになりました。AssociateWebACL、DisassociateWebACL、GetWebACLForResource、ListResourcesForWebACL で ELB_PROXY というリソースタイプを指定できます。更新されたメソッドは ListResourcesForWebACL で、ResourceType に ELB_PROXY が追加されています。

この関連付け先になる Elastic Load Balancing for Envoy は、オープンソースの Envoy を AWS がマネージドサービスとして提供するロードバランサーで、任意のエンドポイントへのリバースプロキシとして使えます。2026年11月25日に一般提供が発表されました。自前の Envoy や Nginx の維持管理が負担になっている場合の選択肢です。

https://awsapichanges.com/archive/changes/7567ad-wafv2.html

Elastic Load Balancing for Envoy の使い方は、次の記事も参考になります。

https://dev.classmethod.jp/articles/aws-elb-for-envoy-ga-create-proxy/

### Amazon API Gateway に API Portal を追加

- 対象サービス: Amazon API Gateway
- 公開日: 2026年11月23日
- ステータス: GA

Amazon API Gateway に API Portal が追加されました。API Gateway、Application Load Balancer、Amazon CloudFront の背後にある API や MCP、A2A、LLM といった AI エンドポイントを、トラフィックログや設定記録から自動で検出して一覧化します。公開か非公開かの分類や、セキュリティ状況の確認も可能です。単一アカウントだけでなく AWS Organizations 全体を対象にでき、検出された API は管理対象にするまでシャドウ API として扱われます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-api-gateway-announces-api-portal/

### AWS WAF の料金体系を簡素化

- 対象サービス: AWS WAF
- 公開日: 2026年11月23日
- ステータス: アップデート（料金）

AWS WAF の料金体系が保護対象のリソース、検査されるトラフィック、適用する保護レベルに基づく形へ簡素化されます。ルールを追加しても料金が変わらず、Web ACL あたり追加料金なしで使える WCU が2,500に増えます。この料金は2027年2月1日から適用され、プレミアムのリクエスト料金の対象は高度な保護で評価されたトラフィックのみです。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-waf-introduces-simplified-pricing/

### AWS WAF が LLM、MCP、A2A エンドポイントの自動検出と保護に対応

- 対象サービス: AWS WAF
- 公開日: 2026年11月23日
- ステータス: GA

AWS WAF が LLM、MCP、A2A といった AI エンドポイントを組織全体で自動検出し、保護できるようになりました。検出には API Gateway の API Portal を使い、保護には AWS WAF AI Security マネージドルールグループを使って、不正な MCP や A2A メッセージのブロックができます。コンテンツ検査を有効にすると Amazon Bedrock Guardrails によりプロンプトインジェクションや機密情報も検出でき、検査の呼び出しは Amazon Bedrock 側で別途課金されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/waf-ai-endpoint-discovery-protection/

### AWS WAF が API エンドポイントの自動検出と保護に対応

- 対象サービス: AWS WAF
- 公開日: 2026年11月23日
- ステータス: GA

AWS WAF が API Gateway、Application Load Balancer、CloudFront の背後にある API を組織全体で自動検出し、保護できるようになりました。API Portal で API の分類、ゾンビ API やシャドウ API の識別、WAF 保護の有無の確認ができ、API Security マネージドルールグループで BOLA、認証の不備、API の偵察行為などに対処できます。API Security は AWS GovCloud の各リージョンを除く、AWS WAF が利用可能なリージョンで使えます。

https://aws.amazon.com/about-aws/whats-new/2026/11/api-security-with-waf/

### AWS Network Firewall の自動インターネットファイアウォールを発表

- 対象サービス: AWS Network Firewall
- 公開日: 2026年11月20日
- ステータス: Public Preview

AWS Network Firewall に、VPC のインターネットゲートウェイに NAT 機能付きのファイアウォールルールを一元的に適用できる自動インターネットファイアウォールが追加されました。ルーティング変更や専用のファイアウォールサブネットが不要で、特定の VPC からアカウント、組織、OU 全体まで適用でき、新しい VPC やサブネットにもポリシーが自動で広がります。設定は Amazon VPC または Network Security Manager のコンソールから行い、MXP、AWS GovCloud、中国を除く全リージョンで試用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/network-firewall-automated-internet/

### Amazon VPC IPAM ポリシーが自動インターネットファイアウォールと AWS Lambda Web Functions、MicroVMs に対応

- 対象サービス: Amazon VPC IPAM
- 公開日: 2026年11月20日
- ステータス: GA

Amazon VPC IPAM のポリシーが、Network Firewall の自動インターネットファイアウォールと、AWS Lambda Web Functions および MicroVMs に対応しました。これらのリソースが使うパブリック IPv4 アドレスのプールを一元的に指定でき、BYOIP の範囲を使って許可リスト登録しやすい固定的なアドレスを確保できます。プールのアドレスが尽きた場合は Amazon 提供のアドレスにフォールバックし、IPAM の Free Tier と Advanced Tier の両方で利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/vpc-ipam-policies-firewall-lambda/

### AWS WAF にリアルタイム調査向けの Security Analytics Dashboard を追加

- 対象サービス: AWS WAF
- 公開日: 2026年11月19日
- ステータス: GA

AWS WAF に、アカウント内のすべての protection pack、つまり web ACL のトラフィックを 1つのコンソール画面で見られる Security Analytics Dashboard が追加されました。クライアント IP、国、ASN、user agent、JA4 フィンガープリント、パス、発動したルール、ラベルなどで絞り込みや集計ができ、ログ配信を設定せずに完全な HTTP リクエストを含む生ログも検索でき、ダッシュボードから IP や国を直接ブロックすることもできます。21日分のデータが含まれ、追加料金はなく、AWS GovCloud と中国リージョンでは利用できません。

https://aws.amazon.com/about-aws/whats-new/2026/02/aws-waf-security-analytics-dashboard/

### Network Load Balancer が相互 TLS 認証に対応

- 対象サービス: Network Load Balancer
- 公開日: 2026年11月19日
- ステータス: GA

Network Load Balancer の TLS リスナーで mutual TLS 認証が使えるようになり、クライアントに X.509 証明書の提示を求めて信頼できるクライアントだけをターゲットに到達させられます。自前の CA や AWS Private Certificate Authority の CA バンドルを trust store として設定でき、CRL による失効証明書のブロックや、Common Name などによるクライアントの絞り込みも可能です。利用には trust store を関連付けた TLS リスナーが必要です。

https://aws.amazon.com/about-aws/whats-new/2026/11/network-load-balancer-mtls/

### AWS Network Firewall に明示プロキシ機能と NAT Gateway との関連付けを追加

- 対象サービス: AWS Network Firewall
- 公開日: 2026年11月19日
- ステータス: GA

AWS Network Firewall を NAT Gateway に関連付けられるようになり、明示プロキシとしても、透過的なルーテッドファイアウォールとしても動作します。同じセキュリティポリシーで両方のフィルタリングを行え、VPC エンドポイント経由で CIDR が重複する VPC からも利用でき、フィルタ後のトラフィックの送信元は NAT Gateway の IP アドレスです。提供リージョンは 16 で、料金は Network Firewall の料金ページに別途記載されています。

https://aws.amazon.com/about-aws/whats-new/2026/11/network-firewall-proxy-nat-gateway/

### Amazon CloudFront がオリジン相互 TLS で WebSocket と gRPC に対応

- 対象サービス: Amazon CloudFront
- 公開日: 2026年11月18日
- ステータス: GA

Amazon CloudFront のオリジン mutual TLS が WebSocket と gRPC の通信にも対応しました。共有シークレットや IP 許可リストの代わりに TLS 証明書で CloudFront からのリクエストを認証でき、HTTP と WebSocket と gRPC を同じ mTLS 設定で扱えます。対象は AWS リージョン内のアプリケーションオリジンで、origin mTLS に追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudfront-origin-mtls-websockets-grpc/

### Amazon Route 53 Resolver DNS Firewall が Infoblox Threat Defense に対応

- 対象サービス: Route 53 Resolver DNS Firewall
- 公開日: 2026年11月17日
- ステータス: Public Preview

Amazon Route 53 Resolver DNS Firewall で、Infoblox Threat Defense の脅威インテリジェンスを使ったマネージドルールを利用できるようになりました。DNS Firewall のルールグループに Infoblox のルールを追加することで、悪意のあるドメインやリスクの高いドメインへの問い合わせを、VPC からのクエリや Resolver エンドポイント経由のハイブリッドトラフィックも含めてブロックできます。DNS Firewall が利用できる商用リージョンで使え、AWS Marketplace の Infoblox の提供は現在の提供期間中は無料です。

https://aws.amazon.com/about-aws/whats-new/2026/11/route53-dns-firewall-infoblox-preview/

### Amazon Route 53 Resolver DNS Firewall が許可リストの自動生成に対応

- 対象サービス: Route 53 Resolver DNS Firewall
- 公開日: 2026年11月17日
- ステータス: GA

Amazon Route 53 Resolver DNS Firewall が、VPC が実際に発生させている DNS クエリから、許可ドメインのリストを自動生成できるようになりました。1時間から7日の範囲で分析期間を選べ、作成後も新しく観測されたドメインにフラグが付くため、確認してから許可リストに追加できます。AWS Firewall Manager や Route 53 Profiles で複数の VPC とアカウントに適用でき、DNS Firewall Advanced の利用者に追加料金なしで提供されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-dns-firewall-auto-allowlists/

### AWS Transit Gateway がセグメンテーションポリシー向けにファイアウォールとリソースコンテキストを共有

- 対象サービス: AWS Transit Gateway
- 公開日: 2026年11月17日
- ステータス: GA

AWS Transit Gateway が、接続されたファイアウォールなどにリソースのコンテキストを共有できるようになりました。ファイアウォールポリシーで IP アドレスに加えて、VPC、サブネット、セキュリティグループ、transit gateway アタッチメントを参照でき、IP が変わってもルールを更新せずにセグメンテーションを実施できます。AWS Network Manager でコンテキストストアを作成して transit gateway を関連付ける必要があり、対応ファイアウォールは AWS Network Firewall と Palo Alto Networks Software Firewalls です。

https://aws.amazon.com/about-aws/whats-new/2026/11/transit-gateway-firewall-context-sharing/

### AWS Transit Gateway が Gateway Load Balancer とのネイティブ統合に対応

- 対象サービス: AWS Transit Gateway
- 公開日: 2026年11月17日
- ステータス: GA

AWS Transit Gateway が、タイプが Gateway Load Balancer のネットワークファンクションアタッチメントに対応しました。ファイアウォールなどのセキュリティアプライアンスの前段にあるエンドポイントサービスに transit gateway を接続できます。選択したアベイラビリティゾーンの Gateway Load Balancer エンドポイントは Transit Gateway が作成して管理するため、専用のサブネットやルートテーブルが不要です。別の AWS アカウントのエンドポイントサービスも使え、アタッチメント、VPC、サブネット、セキュリティグループなどのコンテキストもファイアウォールに渡されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/transit-gateway-gwlb-integration/

### AWS WAF の Bot Control ターゲット型保護のオンボーディングを簡素化

- 対象サービス: AWS WAF
- 公開日: 2026年11月17日
- ステータス: GA

AWS WAF の Bot Control のターゲット型保護について、コンソールで簡単に設定できるようになりました。Targeted bot control という1つの設定で推奨構成を有効にでき、リクエストごとに High、Medium、Low の bot confidence level が付き、レベルごとに1つのルールでアクションを変更できます。この設定は Amazon CloudFront で使う web ACL が対象で、CloudFront が AWS WAF JavaScript SDK を自動で追加し、設定と自動の SDK 統合に追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-waf-bot-control-onboarding/

### AWS Network Firewall が Transit Gateway 接続ファイアウォールのコンテキスト認識ルールに対応

- 対象サービス: AWS Network Firewall
- 公開日: 2026年11月16日
- ステータス: GA

AWS Transit Gateway に接続された AWS Network Firewall で、コンテキスト認識ルールを使えるようになりました。IP アドレスではなく VPC、サブネット、セキュリティグループ、Transit Gateway アタッチメント ID といった識別子でルールを書け、フローログやアラートログにも同じ識別子が含まれます。送信元は任意のプロトコルで指定でき、宛先は HTTP、TLS、SSH などの TCP ベースのプロトコルに限られます。追加料金はかかりません。

https://aws.amazon.com/about-aws/whats-new/2026/11/network-firewall-context-aware-rules/

### Amazon EKS 上の AWS Batch が Linux capabilities、seccomp、Pod レベル設定に対応

- 対象サービス: AWS Batch
- 公開日: 2026年11月13日
- ステータス: GA

Amazon EKS 上の AWS Batch で、ジョブ定義に Linux capabilities、seccomp プロファイル、Pod レベルの設定を指定できるようになりました。必要な capability だけをコンテナに付与し、システムコールを制限できるため、Pod Security Standards の restricted プロファイルを適用する EKS クラスターでもジョブを実行できます。設定は RegisterJobDefinition API の securityContext などで行い、コンテナレベルの設定は Pod レベルの既定値より優先されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-batch-eks-security-context/

### Amazon EKS Auto Mode が Pod 用セキュリティグループに対応

- 対象サービス: Amazon EKS Auto Mode
- 公開日: 2026年11月11日
- ステータス: GA

Amazon EKS Auto Mode で、Pod 単位に EC2 セキュリティグループを割り当てられるようになりました。同じノード上の Pod ごとに異なるセキュリティグループを適用でき、アプリケーションごとにノードプールを分ける必要がなく、RDS や ElastiCache のようにセキュリティグループで接続を許可するリソースへの接続にも使えます。対象の Pod は SecurityGroupPolicy リソースで選択し、Kubernetes 1.36 以降が必要です。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-eks-auto-mode-security-groups-for-pods/

### AWS Network Firewall に次世代ファイアウォールポリシーを追加

- 対象サービス: AWS Network Firewall
- 公開日: 2026年11月10日
- ステータス: GA

AWS Network Firewall に、ファイアウォールと IPS の保護を別レイヤーに分けて管理できる次世代ファイアウォールポリシーが追加されました。許可したドメインのみ通すデフォルト拒否のルールや、AWS やパートナー提供の IPS マネージドルールグループを利用でき、ファイアウォールと IPS それぞれに独立したルール容量が確保されます。既存のポリシーは変更なしで動作し続け、追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/network-firewall-launches-ngfw-policy/

### Amazon EKS、ECS、EC2 で AWS Nitro Sandboxes を提供

- 対象サービス: AWS Nitro Sandboxes
- 公開日: 2026年11月9日
- ステータス: GA

AWS Nitro Sandboxes は、各ワークロードを Nitro Hypervisor が管理する軽量でハードウェア分離された VM で実行する仕組みで、EKS の Pod、ECS のタスク、EC2 上の VM や AI エージェントに使えます。信頼できないコードやマルチテナントのワークロードを共有インスタンス上で分離でき、暗号学的なアテステーションにより、整合性を証明したサンドボックスにのみシークレットを渡せます。ほとんどの Nitro ベース EC2 インスタンスで、全商用リージョンにて追加料金なしで利用可能です。

https://aws.amazon.com/about-aws/whats-new/2026/11/nitro-sandboxes-eks-ecs-ec2/

### AWS WAF の AI トラフィック収益化が Stripe による法定通貨での支払いに対応

- 対象サービス: AWS WAF
- 公開日: 2026年11月5日
- ステータス: GA

AWS WAF の AI トラフィック収益化で、ステーブルコインに加えて Stripe 経由の法定通貨での支払いを受け取れるようになりました。コンソールから Stripe Connect で Stripe アカウントを接続すると、AI ボットやエージェントから得た収益を現地通貨で Stripe 残高に受け取れ、暗号資産ウォレットの管理は不要です。Amazon CloudFront を使う AWS WAF では Stripe 連携の追加料金はありませんが、通常の AWS WAF と Stripe の処理手数料がかかります。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-waf-stripe-fiat-payouts/


## アイデンティティ・アクセス管理

アイデンティティ・アクセス管理に関するアップデートが 40件ありました。公開日の新しい順に並べています。

### AWS IoT Core が IoT 認証情報プロバイダーのカスタムドメイン名に対応

- 対象サービス: AWS IoT Core
- 公開日: 2026年12月7日
- ステータス: GA

AWS IoT Core のクレデンシャルプロバイダーで、お客様所有のカスタムドメイン名を使えるようになりました。デバイスは X.509 証明書と引き換えに AWS STS の一時認証情報を取得できますが、そのリクエストを AWS 既定のエンドポイントではなく独自ドメイン経由で行えるため、ファームウェアへのエンドポイント名の埋め込みを避けられます。AWS IoT Core が提供されているすべてのリージョンで利用でき、クレデンシャルプロバイダーのエンドポイントに追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iot-custom-domain-credentials/

### Amazon EKS がエージェントとワークロードの ID に対応

- 対象サービス: Amazon EKS
- 公開日: 2026年12月1日
- ステータス: Preview（公開範囲の記載なし）

Amazon EKS Pod Identity で、Pod や AI エージェントごとに検証可能な独自の ID を付与できるようになりました。IAM ロールとは別に、ワークロードに紐づく ID を SPIFFE 標準に沿った短期の JWT や X.509 証明書として利用でき、保存したシークレットなしで AWS リソースや外部 API へのアクセス制御と認証を行えます。事前に IAM 側でエージェントとワークロードの ID を設定してから EKS Pod Identity で有効化する必要があります。

https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/

### AWS IAM がエージェントとワークロードの ID に対応

- 対象サービス: AWS IAM
- 公開日: 2026年12月1日
- ステータス: Preview（公開範囲の記載なし）

AWS IAM がアプリケーションやサービス、自動化ワークフローなどの非人間の呼び出し元に、それぞれ検証可能な固有のアイデンティティを付与できるようになりました。IAM ロールが権限を決め、アイデンティティがどのエージェントがリクエストしたかを示すため、IAM ポリシーでの参照や CloudTrail での監査が可能で、JWT や X.509 証明書の短期認証情報も自動更新されます。SPIFFE 標準に沿い、Amazon EKS と Amazon Bedrock AgentCore Runtime、Gateway で、商用リージョンのみで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/

### AWS Credential Daemon によるホスト上の認証情報管理を発表

- 対象サービス: AWS Credential Daemon
- 公開日: 2026年12月1日
- ステータス: Public Preview

AWS Credential Daemon、通称 credsd は AWS 認証情報やサードパーティのシークレットを、平文ファイルではなくマシンのキーストア内のハードウェア裏付けの鍵で保護して保管する、オープンソースのローカル認証情報マネージャーです。AWS CLI 経由で登録すると、セッションをバックグラウンドで更新し、アプリケーションのコードを変えずに一時認証情報を発行でき、スコープダウンポリシーや発行の監査ログも利用できます。macOS と Linux のみ対応で、ソースコードは Apache 2.0 ライセンスで GitHub に公開されています。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/

### AWS Lake Formation に実効権限を確認する AnalyzeAccess を追加

- 対象サービス: AWS Lake Formation
- 公開日: 2026年12月1日
- ステータス: アップデート（API変更）

AWS Lake Formation に新しい AnalyzeAccess が追加され、プリンシパルがリソースに対して持つ実効的なアクセス権を、許可された操作、列、行、セルの制限、根拠となる付与や行レベルセキュリティポリシーとあわせて確認できます。PutDataLakeSettings では、信頼する外部アカウント、組織、組織単位に関する ID プロバイダー設定が可能になりました。ページの内容は一部しか確認できていないため、更新された 17メソッドの全容は把握できていません。

https://awsapichanges.com/archive/changes/3f9c5d-lakeformation.html

### 信頼できる ID 伝播を簡素化し、分析・ストレージサービスの IAM フェデレーションに拡張

- 対象サービス: IAM
- 公開日: 2026年11月29日
- ステータス: GA

信頼できる ID の伝播、TIP が IAM Identity Center に加えて IAM フェデレーション経由でも、SageMaker、Lake Formation、Glue、EMR、Redshift、MWAA Serverless、S3 Access Grants で使えるようになりました。1つの IAM ロールを多数のユーザーが共有していても、個々のユーザーの権限でデータアクセスを認可し、CloudTrail でもユーザー単位で監査できます。Okta、Microsoft Entra ID、Ping Identity などの ID プロバイダーに対応し、追加費用はありませんが、提供状況はリージョンとサービスにより異なります。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-simplifies-tip-iam-analytics-and-storage/

### AWS IAM Credential Broker を発表

- 対象サービス: AWS IAM Credential Broker
- 公開日: 2026年11月29日
- ステータス: Public Preview

AWS IAM Credential Broker は、アプリケーションや AI エージェントが Snowflake、Databricks、Salesforce、Azure や GCP のサービスなどの外部システムへ接続する際の認証情報取得を仲介します。Okta、Microsoft Entra ID、Auth0 などの既存 ID プロバイダーを使い、OAuth のアクセストークンや API キーを単一の API 群で取得でき、アプリには短期トークンのみが渡ります。すべての商用リージョンで利用でき、提供期間中は追加費用がかかりません。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/

### AWS IAM が信頼できる ID 伝播を IAM フェデレーションと IAM Roles Anywhere に拡張

- 対象サービス: AWS IAM
- 公開日: 2026年11月25日
- ステータス: GA

AWS IAM が信頼できる ID の伝播、TIP を IAM フェデレーションと IAM Roles Anywhere に拡張し、IAM Identity Center での設定も簡素化しました。SAML アサーションや OIDC トークン、X.509 証明書から得た人やワークロードの ID と任意のランタイムクレームをロールセッションに引き継ぎ、IAM ポリシー条件や CloudTrail で利用できます。IAM outbound identity federation では、TIP セッションの情報を含む AWS 署名付き JWT を発行でき、商用リージョン、AWS GovCloud の US リージョン、AWS European Sovereign Cloud で利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam/

### AWS Sign-In のサインイン期間を最大 90日まで設定可能に

- 対象サービス: AWS Sign-In
- 公開日: 2026年11月23日
- ステータス: GA

AWS Sign-In で、OAuth によるサインインセッションの継続時間を最大90日まで設定できるようになりました。管理者が IAM ユーザーや IAM ロールごとに期間を指定でき、AWS CLI の aws login や AWS MCP Server などで再サインインの手間を減らせます。管理者が明示的に設定しない限り既存の上限は変わらず、AWS マネジメントコンソールのセッションには影響しません。

https://aws.amazon.com/about-aws/whats-new/2026/11/configurable-aws-sign-in-duration/

### AWS DevOps Agent に Access Profiles と AWS Organizations 対応を追加

- 対象サービス: AWS DevOps Agent
- 公開日: 2026年11月23日
- ステータス: GA

AWS DevOps Agent に Access Profiles と AWS Organizations 対応が追加されました。Access Profiles では Agent Space 内の IAM Identity Center ユーザーを特定の許可セットに紐付けられ、スキルやメモリを作成、更新できるユーザーを限定できます。AWS Organizations 対応により、組織内のアカウントを Agent Space に自動で合わせられ、アクセス可能なアカウントの設定が簡単になります。

https://aws.amazon.com/about-aws/whats-new/2026/11/devops-agent-access-profiles-orgs/

### Amazon Cognito のマルチリージョンレプリケーションが対応リージョンを拡大

- 対象サービス: Amazon Cognito
- 公開日: 2026年11月20日
- ステータス: アップデート（リージョン拡大）

Amazon Cognito のマルチリージョンレプリケーションが、アジアパシフィックの複数リージョン、カナダ西部、欧州のミラノ、スペイン、チューリッヒ、イスラエル、メキシコ、アフリカのケープタウンなど追加のリージョンで使えるようになりました。ユーザーの認証情報やユーザープール設定をスタンバイリージョンに複製し、障害時にトラフィックを切り替えて認証を継続できます。Essentials または Plus プランのユーザープール向けのアドオンで、マルチリージョンの AWS KMS カスタマーマネージドキーが必要です。

https://aws.amazon.com/about-aws/whats-new/2026/11/cognito-mrr-opt-in-regions/

### Amazon Cognito が client ID metadata documents に対応

- 対象サービス: Amazon Cognito
- 公開日: 2026年11月19日
- ステータス: GA

Amazon Cognito が OAuth の client ID metadata documents に対応しました。MCP クライアントや AI エージェントごとにアプリクライアントを作らなくても、HTTPS URL をクライアント ID として使い、その URL に置いた JSON メタデータを Cognito が取得、検証してサインインを進められます。URL パターンを既存のアプリクライアントに対応付ける CIMD ポリシーで受け入れるクライアントを制御でき、Essentials と Plus のフィーチャープランで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/cognito-client-id-metadata-documents/

### Amazon WorkSpaces Applications が WebAuthn リダイレクトに対応

- 対象サービス: Amazon WorkSpaces Applications
- 公開日: 2026年11月19日
- ステータス: GA

Amazon WorkSpaces Applications が WebAuthn redirection に対応しました。ストリーミングセッション内のサイトやアプリへのサインインで、ローカル端末のセキュリティキー、Windows Hello、Touch ID などの FIDO2 認証器を使え、秘密鍵は端末から出ません。管理者がスタックごとに有効化し、2026年10月20日以降のエージェントと、Windows 版 1.5.0 以降または macOS 版 1.6.0 以降のクライアントが必要で、追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-applications-webauthn-redirection/

### IAM Roles Anywhere がエイリアスに対応

- 対象サービス: IAM Roles Anywhere
- 公開日: 2026年11月19日
- ステータス: GA

IAM Roles Anywhere で、トラストアンカー、プロファイル、証明書失効リストに読みやすい名前である alias を付けられるようになりました。システム生成の ARN の代わりに alias ARN を使って一時認証情報を取得でき、アカウントやリージョンが違っても同じ alias で設定テンプレートを使い回せます。alias は作成、インポート、更新の際にコンソール、SDK、CLI から設定でき、追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/iam-roles-anywhere-alias/

### AWS STS に実行時に権限を絞り込む GetScopedCredentials を追加

- 対象サービス: AWS STS
- 公開日: 2026年11月19日
- ステータス: GA

AWS STS に、すでに持っている一時認証情報の権限を絞り込む GetScopedCredentials API が追加されました。元の認証情報より少ない権限や短いセッション期間、またはその両方を持つ新しい認証情報を作れるため、AI エージェントやサブエージェントなどに必要最小限のアクセスだけを実行時に渡せます。権限や期間は呼び出し元を超えて広げられず、元の ID は引き継がれ、API の利用は IAM ポリシーで制御され、すべての呼び出しが CloudTrail に記録されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/sts-getscopedcredentials/

### Amazon Bedrock AgentCore Identity がプライベート認証局に対応

- 対象サービス: Amazon Bedrock AgentCore Identity
- 公開日: 2026年11月19日
- ステータス: GA

Amazon Bedrock AgentCore Identity のカスタム OAuth 2.0 credential provider で、プライベート CA を信頼できるようになりました。VPC 内の IdP が AWS Private CA や企業内 CA、自己署名ルート CA の証明書を使っていても、エージェントから接続できます。CA 証明書は Secrets Manager または S3 に保存して参照する必要があり、IdP には Amazon VPC Lattice 経由で到達できることが条件です。

https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-agentcore-identity-private-ca/

### Amazon Cognito が動的クライアント登録に対応

- 対象サービス: Amazon Cognito
- 公開日: 2026年11月19日
- ステータス: GA

Amazon Cognito が RFC 7591 で定義された OAuth の dynamic client registration に対応し、クライアントが実行時に自分自身を登録できるようになりました。MCP クライアントや AI エージェントが事前に app client を作成しなくても client ID を取得してユーザーをサインインさせられ、登録できる対象はアクセストークンの要求か、オープン登録かで選べます。Essentials と Plus のフィーチャープランでのみ利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/cognito-dynamic-client-registration/

### IAM account access manager の導入と利用を簡素化

- 対象サービス: IAM account access manager
- 公開日: 2026年11月18日
- ステータス: GA

IAM Identity Center のユーザーやグループに IAM ロールを割り当てる IAM account access manager が、導入しやすくなりました。管理者、権限付与担当者、監査用の 3つの AWS マネージドポリシーが提供され、Terraform、Pulumi、CloudFormation でのコード管理や、Okta、SailPoint、Cisco Duo などとの割り当て情報の同期にも対応します。管理には IAM Identity Center、AWS Organizations、AWS KMS、IAM にまたがる権限が必要で、追加費用はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/iam-account-access-manager-easier/

### AWS Sign-In のセッションを一覧、参照、失効する API を追加

- 対象サービス: AWS Sign-In
- 公開日: 2026年11月18日
- ステータス: アップデート（API変更）

AWS Sign-In Service にセッション管理の API が追加され、サインインセッションの一覧表示、詳細確認、失効を AWS CLI や SDK から行えるようになりました。ListSessions と GetSession でセッションの状態やクライアント、有効期限などを確認でき、BatchRevokeSessions では最大 5件のセッションをまとめて失効できます。CreateOAuth2TokenWithTokenExchange も更新され、JWT bearer グラントタイプに対応しました。

https://awsapichanges.com/archive/changes/18a53d-signin.html

### Amazon WorkSpaces Applications がスマートカードリダイレクトに対応

- 対象サービス: Amazon WorkSpaces Applications
- 公開日: 2026年11月17日
- ステータス: GA

Amazon WorkSpaces Applications でスマートカードリダイレクトに対応し、ローカルデバイスに接続したスマートカードをストリーミングセッション内のアプリから使えるようになりました。シングルセッションとマルチセッションの両方のフリートで動作し、マルチセッションフリートでもスマートカードによるドメイン参加インスタンスへのサインインが可能です。スタックごとに設定を有効にする必要があり、最新の WorkSpaces Applications エージェントを入れた Windows イメージと Windows 用クライアントが条件です。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-applications-smart-card-redirection/

### AWS Sign-In が AI エージェント向けの Enterprise-Managed Authorization に対応

- 対象サービス: AWS Sign-In
- 公開日: 2026年11月17日
- ステータス: GA

AWS Sign-In に Enterprise-Managed Authorization が加わり、Okta などの既存の IdP を通じて、AI エージェントが AWS MCP Server にアクセスすることを組織が認可できるようになりました。Identity Assertion JWT Authorization Grant を使い、IdP が発行する短命の署名付きアサーションを、AWS Sign-In が IAM ロールに紐づく OAuth アクセストークンへ交換します。エージェントの権限は IdP のポリシーと、関連付けた IAM ロールの権限の範囲に収まります。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-sign-in-ema-idjag/

### Amazon ECR がプライベートレジストリのグローバル認証トークンに対応

- 対象サービス: Amazon ECR
- 公開日: 2026年11月17日
- ステータス: GA

Amazon ECR のプライベートレジストリで、リージョンごとではなく 1つのグローバル認証トークンを使えるようになりました。AWS Sign-In の CreateBearerToken API で取得したトークンを、同じ AWS パーティション内の複数リージョンのレジストリに使え、リージョンをまたぐ pull を中継するプロキシのトークン管理が簡単になります。トークンの有効期間は既定で 12時間、最短 5分まで設定でき、Docker CLI と Amazon ECR Docker Credential Helper で使えます。

https://aws.amazon.com/about-aws/whats-new/2026/11/global-authentication-amazon-ecr

### Amazon API Gateway の REST API が JWT オーソライザーに対応

- 対象サービス: Amazon API Gateway
- 公開日: 2026年11月17日
- ステータス: GA

Amazon API Gateway の REST API に、JWT を検証する組み込みのオーソライザーが追加されました。トークン発行者、受け入れる audience、許可する署名アルゴリズムなどを設定するだけで、署名、issuer、audience、有効期限、クレームを API Gateway が検証でき、Lambda オーソライザーのコードを書いて運用する必要がなくなります。Regional、edge-optimized、private の各 REST API で利用でき、すべての商用 AWS リージョンと AWS GovCloud US リージョンに対応しています。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-api-gateway-rest-authorizers-jwt/

### Amazon Cognito がトークンに認証レベルと認証方式のクレームを追加

- 対象サービス: Amazon Cognito
- 公開日: 2026年11月17日
- ステータス: GA

Amazon Cognito がアクセストークン、ID トークン、リフレッシュトークンに、認証レベルを示す ACR クレームと認証方式を示す AMR クレームを追加するようになりました。アプリケーションはユーザーの認証レベルに応じた認可判断や、完了した認証方式の監査、より高い認証レベルの要求ができます。ACR と AMR クレームはすべてのユーザープールに含まれ、目標レベルの要求やカスタム ACR URI の設定には Essentials または Plus プランが必要です。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cognito-acr-amr-token/

### AWS IAM に Access Denied エラーを調査する Access Troubleshooter を追加

- 対象サービス: AWS IAM
- 公開日: 2026年11月17日
- ステータス: GA

AWS IAM に Access Troubleshooter が追加され、アクセス拒否エラーの原因をより広い認可コンテキストから調べられるようになりました。エラーメッセージに一意の識別子が含まれ、それを使って評価されたポリシー、リクエストの認可コンテキスト、評価結果を取得できます。対象は IAM User Guide に記載された対応サービスと API に限られ、識別子は 2026年11月17日以降のエラーメッセージに表示されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/iam-access-troubleshooter/

### IAM Identity Center が VPC エンドポイントとネットワークアクセス制御に対応

- 対象サービス: AWS IAM Identity Center
- 公開日: 2026年11月16日
- ステータス: GA

IAM Identity Center が、AWS PrivateLink を利用したインターフェイス VPC エンドポイントとネットワークアクセス制御に対応しました。アクセスポータルとサービス API 向けにエンドポイントを作成でき、VPC エンドポイント経由のアクセスを必須にしたり、許可する IP 範囲や VPC を指定したり、SCIM プロビジョニングを既知の IP 範囲に限定したりできます。ネットワークアクセス制御は IAM Identity Center API で設定し、初期状態では無効です。

https://aws.amazon.com/about-aws/whats-new/2026/11/iam-identity-center-vpc-endpoints/

### IAM Identity Center が SAML リクエストの ForceAuthn に対応

- 対象サービス: AWS IAM Identity Center
- 公開日: 2026年11月16日
- ステータス: GA

IAM Identity Center が SAML リクエストでの ForceAuthn に対応し、対話型セッションが切れた際に外部 IdP での再認証を求めることができるようになりました。再認証の設定を Required にすると、IdP へのリクエストに SAML 2.0 の ForceAuthn 属性が付与されます。外部 IdP を ID ソースとする組織インスタンスまたはアカウントインスタンスが対象で、AWS アクセスポータル経由のサービスプロバイダー起点のサインインにのみ影響します。

https://aws.amazon.com/about-aws/whats-new/2026/11/iam-identity-center-reauth/

### Amazon Bedrock AgentCore Identity が OAuth 2.0 ディスカバリ URL に対応

- 対象サービス: Amazon Bedrock AgentCore Identity
- 公開日: 2026年11月13日
- ステータス: GA

Amazon Bedrock AgentCore Identity が、OpenID Connect に加えて OAuth 2.0 認可サーバーのディスカバリー URL に対応しました。OIDC を実装していない OAuth 2.0 サーバーでも、受信側の JWT オーソライザーや、送信アクセス用のカスタム OAuth 認証情報プロバイダーを設定できます。Amazon Bedrock AgentCore が提供されている全リージョンで、追加費用なしで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-agentcore-oauth2-discovery/

### Amazon Cognito が OAuth 2.0 トークン交換に対応

- 対象サービス: Amazon Cognito
- 公開日: 2026年11月12日
- ステータス: GA

Amazon Cognito が OAuth 2.0 トークン交換の RFC 8693 に対応しました。サービスや AI エージェントがユーザーに代わって動作する際、ユーザーのトークンを、スコープや audience を絞った下流サービス向けの新しいトークンに交換できます。アクタートークンを含めると act クレームで仲介者が識別され、トークンエンドポイントまたは GetDerivedToken API から利用でき、Essentials と Plus のフィーチャープランが条件です。

https://aws.amazon.com/about-aws/whats-new/2026/11/cognito-token-exchange/

### Amazon MWAA が IAM Identity Center による細粒度のアクセス制御とマルチチーム環境に対応

- 対象サービス: Amazon MWAA
- 公開日: 2026年11月12日
- ステータス: GA

Amazon MWAA で、IAM Identity Center 連携と複数チーム環境による細粒度のアクセス制御が使えるようになりました。Identity Center の権限セットの IAM ポリシーにより、DAG や接続、変数といったリソースの種類、アクション、リソース ID 単位で Airflow UI へのアクセスを制限できます。複数チームで一つの環境を共有する場合は、チームごとの S3 DAG フォルダを持ち、Identity Center のグループに応じて見える DAG が分かれます。

https://aws.amazon.com/about-aws/whats-new/2026/11/mwaa-fine-grained-access-control/

### Amazon Cognito がユーザープールのセッション管理に対応

- 対象サービス: Amazon Cognito
- 公開日: 2026年11月11日
- ステータス: GA

Amazon Cognito のユーザープールにセッション管理が追加され、ユーザーのサインインで作成されるセッションを可視化し制御できるようになりました。SSO セッションとトークンセッションを、デバイスの種類、アプリクライアント ID、最終アクティビティ、サインイン時刻などの情報つきで一覧でき、個別のセッションの失効やグローバルサインアウト、ユーザーごとのトークンセッション数の上限設定が可能です。SSO セッションの再利用期間もアプリクライアントごとに設定でき、Essentials または Plus のフィーチャープランが必要です。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cognito-session-management/

### Amazon S3 Access Grants が複数アカウントのグラント一覧表示に対応

- 対象サービス: Amazon S3 Access Grants
- 公開日: 2026年11月10日
- ステータス: GA

Amazon S3 Access Grants で、ListCallerAccessGrants を一度呼ぶだけで自分のインスタンスと共有された全インスタンスのグラントを一覧できるようになりました。GetDataAccess でも InstanceScope を ALL にすると、所有アカウントを自動で特定して該当グラントの認証情報を返します。対象は AWS RAM で共有されたインスタンスに限られ、追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-access-grants-list-across-regions/

### AWS Lake Formation が Glue のユーザー定義関数の権限制御に対応

- 対象サービス: AWS Lake Formation
- 公開日: 2026年11月10日
- ステータス: アップデート（API変更）

Lake Formation に、AWS Glue のユーザー定義関数を Lake Formation の権限で統制する機能が追加されました。新しい GetTemporaryGlueFunctionCredentials と GetGlueFunctionSessionContext に加え、既存の権限付与や取り消しの API が UserDefinedFunction リソースと EXECUTE 権限を扱えるようになっています。これにより、関数を実行できる人、成果物をダウンロードできる人、ジョブ内の関数がテーブルへのアクセスに与える影響を管理者が制御できます。

https://awsapichanges.com/archive/changes/465577-lakeformation.html

### AWS STS が AWS ID のクロスパーティションフェデレーションに対応

- 対象サービス: AWS STS
- 公開日: 2026年11月9日
- ステータス: GA

AWS STS がパーティションをまたぐフェデレーションに対応し、あるパーティションの IAM アイデンティティで別パーティションの IAM ロールの一時認証情報を取得できるようになりました。ワークロードは自パーティションで短期トークンを取得し、既存の GetWebIdentityToken と AssumeRoleWithWebIdentity を使って対象側の認証情報に交換するため、長期認証情報は不要です。商用リージョン、GovCloud、中国リージョン、European Sovereign Cloud で追加料金なしで利用でき、トークンの利用は両パーティションの CloudTrail で監査できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-sts-cross-partition

### AWS Resource Access Manager にマネージド権限テンプレートのパラメータなどを追加

- 対象サービス: AWS RAM
- 公開日: 2026年11月6日
- ステータス: アップデート（API変更）

AWS RAM の API が更新され、カスタマーマネージド権限の廃止管理、権限テンプレートのパラメータ、共有された権限の検出が可能になりました。UpdatePermission で権限を DEPRECATED にすると新規のリソース共有への関連付けを防げ、@{parameterName} 形式のパラメータには関連付け時に値を指定できます。List 系の API では resourceOwner で自アカウント所有の権限と他アカウントから共有された権限を区別できます。

https://awsapichanges.com/archive/changes/76ccee-ram.html

### Amazon Cognito Plus プランが 99.99% の SLA に対応

- 対象サービス: Amazon Cognito
- 公開日: 2026年11月5日
- ステータス: アップデート（料金）

Amazon Cognito の Plus フィーチャープランのユーザープールに対する SLA が、従来の 99.9% から 99.99% に引き上げられました。2026年 11月 1日から適用され、すでに Plus を使っているユーザープールは自動的に対象となり、他のプランからはコンソール、CLI、SDK で Plus に切り替えれば対象になります。Essentials と Lite のユーザープールは 99.9% のまま変わりません。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cognito-sla-update/

### IAM Roles Anywhere が証明書失効の自動確認に対応

- 対象サービス: IAM Roles Anywhere
- 公開日: 2026年11月5日
- ステータス: GA

IAM Roles Anywhere が証明書の失効を自動で確認できるようになりました。証明書に含まれる CRL 配布ポイントの URL から失効リストを取得して定期的に更新し、失効した証明書によるリクエストを拒否するため、リストを手動でインポートする必要がなくなります。トラストアンカーで有効化でき、証明書に公開アクセス可能な CDP URL が含まれていることが条件で、全商用リージョンで追加料金なしで使えます。

https://aws.amazon.com/about-aws/whats-new/2026/11/iam-roles-anywhere-cdp/

### Amazon RDS for Oracle が自己管理 Active Directory の Kerberos 認証に対応

- 対象サービス: Amazon RDS for Oracle
- 公開日: 2026年11月5日
- ステータス: GA

Amazon RDS for Oracle が、自己管理の Microsoft Active Directory を使った Kerberos 認証に対応しました。オンプレミス、EC2、他クラウド上の既存 AD ドメインに DB インスタンスを直接参加させ、ドメインユーザーが Kerberos で認証できます。これまで必要だった AWS Managed Microsoft AD とドメイン間の信頼関係は不要になり、追加料金もありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/rds-oracle-kerberos-self-managed-ad/

### Amazon SageMaker AI Studio が IAM Identity Center のマルチリージョンレプリケーションに対応

- 対象サービス: Amazon SageMaker AI Studio
- 公開日: 2026年11月5日
- ステータス: GA

Amazon SageMaker AI Studio が IAM Identity Center のマルチリージョンレプリケーションに対応しました。プライマリの Identity Center インスタンスを別のリージョンにレプリケートし、そのリージョンに Studio ドメインを作成できるため、従業員の所在地やデータ所在地の要件に合わせた配置が可能になります。従来は Identity Center と同じリージョンにしか Studio ドメインを置けませんでした。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-ai-studio-iam/

### AWS Sign-In が OAuth 2.0 トークン交換に対応

- 対象サービス: AWS Sign-In
- 公開日: 2026年11月4日
- ステータス: GA

AWS Sign-In が OAuth 2.0 Token Exchange、RFC 8693 に対応しました。アプリケーションはサードパーティの OIDC トークンを、特定の AWS サービス向けの短期間有効な OAuth アクセストークンに交換でき、AWS の認証情報を共有せずに連携できます。アクセスは引き続き IAM で制御され、AWS Sign-In の OAuth を使うサービスのみが対象です。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-signin-token-exchange/


## データ保護・暗号化・鍵管理

データ保護・暗号化・鍵管理に関するアップデートが 23件ありました。公開日の新しい順に並べています。

### AWS Storage Gateway の S3 File Gateway が Active Directory 接続で LDAPS に対応

- 対象サービス: AWS Storage Gateway
- 公開日: 2026年12月7日
- ステータス: アップデート（API変更）

AWS Storage Gateway の S3 File Gateway が、Active Directory との接続に LDAPS を使えるようになる API 変更です。新しい UpdateSMBLdapsSettings で LDAP と LDAPS を切り替え、ドメインコントローラーの検証用 CA 証明書バンドルも登録できます。ポート 389 がブロックされている環境でも、ディレクトリ通信を暗号化して接続できます。

https://awsapichanges.com/archive/changes/b9e156-storagegateway.html

### AWS Private CA の service-affiliated operating mode を提供開始

- 対象サービス: AWS Private CA
- 公開日: 2026年12月1日
- ステータス: GA

AWS Private CA に、1つの AWS サービス専用で動作する service-affiliated 動作モードが追加されました。CA はお客様のアカウント内に置かれたまま、紐づけられたサービスだけが対象リソース向けに証明書を要求でき、発行された証明書はすべて CloudTrail で確認できます。ルート CA としても、既存のルートの下位 CA としても構成でき、汎用の CA としては使えません。

https://aws.amazon.com/about-aws/whats-new/2026/12/private-ca-service-affiliated-mode/

### AWS Certificate Manager に Essentials プランと Pro プランを追加

- 対象サービス: AWS Certificate Manager
- 公開日: 2026年11月29日
- ステータス: GA

AWS Certificate Manager に Essentials と Pro のプランが追加され、AWS Organizations 内の複数アカウントとリージョンにある証明書を一か所で可視化し、操作できます。パブリック、プライベート、インポートの各証明書を一元的な一覧で確認でき、メンバーアカウントへサインインせずに管理できます。Pro プランでは AWS Private CA が発行した証明書の確認や操作も可能で、利用には AWS Organizations が必要です。プランの選択は管理アカウントの ACM コンソールで行います。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-certificate-manager-essentials-pro-plans/

### AWS Certificate Manager が mTLS 向けの Amazon N2 証明書に対応

- 対象サービス: AWS Certificate Manager
- 公開日: 2026年11月21日
- ステータス: GA

AWS Certificate Manager が、mTLS などブラウザ以外の認証に使える Amazon N2 証明書を発行できるようになりました。ACM の公開証明書にクライアント認証が含まれなくなったことを補うもので、自前の認証局を運用せずにパートナーとの相互認証ができ、AWS の統合サービスでの自動更新やエクスポートも可能です。証明書の有効期間は最大395日で、検証する側のパートナーは Amazon N2 のルート証明書を信頼ストアに追加する必要があります。

https://aws.amazon.com/about-aws/whats-new/2026/11/acm-amazon-n2-certificates/

### AWS Private CA が X.509 の IAM 条件キーに対応

- 対象サービス: AWS Private CA
- 公開日: 2026年11月20日
- ステータス: GA

AWS Private CA が X.509 の IAM 条件キーに対応し、証明書リクエストの内容に基づくポリシーを書けるようになりました。サブジェクト、サブジェクト代替名、公開鍵、署名アルゴリズム、有効期間、キー用途などで許可や拒否を判断でき、1つのプライベート CA を複数チームやアカウントで共有しつつ発行できる証明書を制限できます。署名の前に最終的な証明書に対してポリシーが評価され、追加料金なしで AWS Private CA が使えるすべてのリージョンで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-private-ca-x509-iam-keys/

### AWS Secrets Store CSI Driver Provider が AssumeRole によるクロスアカウントのシークレット参照に対応

- 対象サービス: Secrets Store CSI Driver Provider
- 公開日: 2026年11月20日
- ステータス: GA

AWS Secrets Store CSI Driver Provider が AssumeRole によるロールチェーンに対応しました。Kubernetes の Pod はシークレットやパラメータを持つアカウントの IAM ロールを引き受けることで、別アカウントのシークレットを取得できます。シークレットごとのリソースポリシーや customer managed key が不要になり、IRSA と EKS Pod Identity の両方で利用でき、対象ロールは SecretProviderClass で指定します。

https://aws.amazon.com/about-aws/whats-new/2026/11/secrets-store-csi-driver-assumerole/

### AWS Lambda MicroVMs が AWS KMS のカスタマーマネージドキーに対応

- 対象サービス: AWS Lambda MicroVMs
- 公開日: 2026年11月20日
- ステータス: GA

AWS Lambda MicroVMs が、保存データの暗号化に AWS KMS の customer managed key を使えるようになりました。MicroVM イメージ、その環境変数、run hook に渡すペイロードを自分の KMS キーで暗号化でき、キーのライフサイクルと利用を自分で管理できます。キーは KMS で作成して IAM 権限を設定し、MicroVM イメージの作成時や MicroVM の実行時にパラメータとして指定します。

https://aws.amazon.com/about-aws/whats-new/2026/11/lambda-microvms-customer-managed-keys/

### Application Load Balancer が CNSA 2.0 互換の TLS ポリシーに対応

- 対象サービス: Application Load Balancer
- 公開日: 2026年11月20日
- ステータス: GA

Application Load Balancer に、CNSA 2.0 互換の TLS セキュリティポリシーが 2種類追加されました。既存の RFC 9151 ポリシーに ML-KEM-1024 によるポスト量子鍵交換を加えたもので、対応クライアントには ML-KEM-1024 を使い、従来方式のみのクライアントは CNSA 1.0 の ECDHE にフォールバックします。まだ RFC 9151 ポリシーを使っていないリスナーは、接続失敗を避けるため先に RFC 9151 の interop ポリシーへ切り替えることが推奨されており、追加料金はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/alb-cnsa-2-0-tls-policies/

### Amazon Cognito がアプリクライアントシークレットの AWS Secrets Manager 管理に対応

- 対象サービス: Amazon Cognito
- 公開日: 2026年11月19日
- ステータス: GA

Amazon Cognito がユーザープールのアプリクライアントシークレットを AWS Secrets Manager で保存、管理できるようになりました。Secrets Manager によるローテーションと IAM ポリシーによるアクセス制御に加え、AWS managed key または KMS の customer managed key での暗号化ができ、シークレットを Cognito コンソールに表示させない運用も可能です。新規と既存のアプリクライアントのどちらでも有効化でき、いつでも無効にできますが、Secrets Manager の標準料金がかかります。

https://aws.amazon.com/about-aws/whats-new/2026/11/cognito-secrets-manager-integration/

### AWS Site-to-Site VPN が耐量子鍵交換に対応

- 対象サービス: AWS Site-to-Site VPN
- 公開日: 2026年11月19日
- ステータス: GA

AWS Site-to-Site VPN の IPsec トンネルで、ポスト量子の鍵交換方式が使えるようになりました。NIST のガイダンスに沿ったポスト量子暗号への移行を支援する機能で、CreateVpnConnection と ModifyVpnTunnelOptions の API でトンネルオプションとして設定します。追加料金はなく、提供リージョンでは AWS 商用リージョンと AWS GovCloud の US リージョンが対象です。

https://aws.amazon.com/about-aws/whats-new/2026/11/site-to-site-vpn-post-quantum/

### Application Load Balancer にクライアント TLS 接続の鍵交換グループを示すヘッダーを追加

- 対象サービス: Application Load Balancer
- 公開日: 2026年11月19日
- ステータス: GA

Application Load Balancer がクライアントとの TLS 接続で使われた鍵交換グループを示す x-amzn-tls-kx リクエストヘッダーを追加できるようになりました。クラシックな鍵交換かハイブリッドのポスト量子鍵交換かをアプリケーション側で読み取れるため、SIEM への連携やポスト量子 TLS の採用状況の把握に使えます。ロードバランサー属性 routing.http.x_amzn_tls_kx.enabled を true にする必要があり、追加費用はありません。

https://aws.amazon.com/about-aws/whats-new/2026/11/alb-adds-tls-key-exchange-header/

### Amazon Cognito がポイントインタイムリカバリに対応

- 対象サービス: Amazon Cognito
- 公開日: 2026年11月18日
- ステータス: GA

Amazon Cognito のユーザープールで、ポイントインタイムリカバリが使えるようになりました。復旧ポイントを選んで変更内容をプレビューしたうえで復旧でき、ユーザーの識別子やパスワード、MFA 設定、パスキーも維持されます。Essentials と Plus のユーザープールで自動的に有効になり、追加料金はなく、復旧可能な期間は Essentials で最大 1日、Plus で最大 14日です。

https://aws.amazon.com/about-aws/whats-new/2026/11/cognito-point-in-time-recovery/

### Amazon S3 が AWS CloudTrail で耐量子 TLS を可視化

- 対象サービス: Amazon S3
- 公開日: 2026年11月17日
- ステータス: GA

Amazon S3 へのリクエストで使われた TLS 鍵交換アルゴリズムが、AWS CloudTrail に記録されるようになりました。CloudTrail の管理イベントとデータイベントの tlsDetails にある keyExchange の値から、X25519MLKEM768 のようなポスト量子方式か、x25519 のような従来方式かを確認できます。従来方式を使い続けているアプリケーションや SDK、IAM principal も洗い出せます。全 AWS リージョンで利用でき、追加料金はありませんが、S3 データイベントは通常の CloudTrail 料金の対象です。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-post-quantum-tls-aws-cloudtrail/

### Amazon S3 が追加のエンドポイントで耐量子 TLS 鍵交換に対応

- 対象サービス: Amazon S3
- 公開日: 2026年11月17日
- ステータス: GA

Amazon S3 の S3 Vectors エンドポイントと、S3 向けの AWS PrivateLink インターフェイスエンドポイントで、ポスト量子 TLS 鍵交換が使えるようになりました。NIST が標準化した ML-KEM を使って接続でき、エンドポイントがクライアントの対応状況に応じて最も強い鍵交換を自動でネゴシエートするため、アプリケーションやエンドポイントの設定変更は不要です。クライアント側が ML-KEM に対応している必要があり、全 AWS リージョンで追加料金なしで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-post-quantum-tls-key-exchange-support/

### AWS Workload Credentials Provider が ACM 証明書のコンテナ配布に対応

- 対象サービス: AWS Workload Credentials Provider
- 公開日: 2026年11月17日
- ステータス: GA

オープンソースの AWS Workload Credentials Provider が、ACM 証明書をコンテナ上のアプリケーションへエクスポートできるようになりました。Amazon ECS、Fargate、Amazon EKS、EC2 上の Docker に対応し、サイドカーとして動かすことで証明書と秘密鍵を共有ボリュームに書き出し、ACM でのローテーションに合わせて更新します。自動でリロードしない TLS サーバーには、リロードコマンドを実行する watcher の設定が必要で、プロバイダー自体は無料ですが、エクスポートした証明書には通常の ACM 料金がかかります。

https://aws.amazon.com/about-aws/whats-new/2026/11/acm-certificates-container-support/

### Amazon EBS がスナップショットへの追加 KMS キーの関連付けに対応

- 対象サービス: Amazon EBS
- 公開日: 2026年11月16日
- ステータス: GA

Amazon EBS で、スナップショットに追加の AWS KMS キーを関連付けられるようになりました。たとえば AWS マネージドキーで暗号化されたスナップショットにカスタマーマネージドキーを追加することで、再暗号化の手順なしにアカウント間での共有やコピーができます。AWS Console、AWS CLI、AWS SDK から利用でき、商用、China、GovCloud などのリージョンで提供されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-snapshots-associate-kms-keys/

### AWS KMS が AWS RAM によるキー共有に対応

- 対象サービス: AWS KMS
- 公開日: 2026年11月16日
- ステータス: GA

AWS KMS が AWS Resource Access Manager と統合され、KMS キーをアカウント間、AWS Organizations、特定の IAM ロールやユーザーと共有できるようになりました。キーポリシーを手作業で編集せずに、マネージドアクセス許可またはカスタマーマネージドアクセス許可を選んでリソース共有を作成できます。KMS と RAM の両方が提供されているリージョンで利用できますが、Middle East の UAE と Bahrain は対象外です。

https://aws.amazon.com/about-aws/whats-new/2026/11/kms-key-sharing-resource-access-manager/

### AWS Secrets Manager が Auth0、Okta、Palo Alto Networks のマネージド外部シークレットに対応

- 対象サービス: AWS Secrets Manager
- 公開日: 2026年11月16日
- ステータス: GA

AWS Secrets Manager のマネージド外部シークレットが Auth0、Okta、Palo Alto Networks に対応しました。カスタムのローテーション Lambda 関数なしで、設定したスケジュールに沿ってこれらの認証情報をローテーションし、最新の値を保存します。Auth0 の管理者支援ローテーションには Management API 権限を持つ別アプリケーションが、Okta には別の管理者 JWT キーが必要です。

https://aws.amazon.com/about-aws/whats-new/2026/11/secrets-manager-managed-external-secrets-auth0-okta-palo-alto/

### AWS Backup が Amazon RDS の論理エアギャップボールトに対応

- 対象サービス: AWS Backup
- 公開日: 2026年11月16日
- ステータス: GA

AWS Backup の論理エアギャップボールトが Amazon RDS の DB インスタンスに対応しました。ボールトは AWS Backup Vault Lock のコンプライアンスモードで既定でロックされ、変更できないバックアップを分離して保持できます。AWS Resource Access Manager でアカウント間や組織間に共有して復旧やリストアのテストに使え、マルチパーティ承認でアクセスを保護することもできます。ボールトはバックアップコピー先と同じリージョンに置くことが必須です。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-backup-air-gapped-vault-rds/

### AWS Secrets Manager がクロスアカウントレプリケーションに対応

- 対象サービス: AWS Secrets Manager
- 公開日: 2026年11月13日
- ステータス: GA

AWS Secrets Manager のクロスアカウントレプリケーションは、シークレットの同期コピーを別の AWS アカウントに保持する機能です。レプリカは独立したシークレットとして扱われ、ローテーションを含む更新が自動的に反映されるため、所有とローテーションを一つのアカウントに集約しつつ、他のアカウントや復旧用アカウントでローカルなコピーを利用できます。レプリカにはレプリカ側アカウントが所有するカスタマーマネージド KMS キーが必要です。

https://aws.amazon.com/about-aws/whats-new/2026/11/secrets-manager-cross-account/

### AWS Backup が Amazon EBS スナップショットアーカイブの論理エアギャップボールトに対応

- 対象サービス: AWS Backup
- 公開日: 2026年11月12日
- ステータス: GA

AWS Backup で、論理エアギャップボールトに保存した Amazon EBS スナップショットを、低コストな EBS Snapshots Archive にアーカイブできるようになりました。長期保管やコンプライアンス用バックアップのストレージコストを下げられます。バックアッププランのルールが月次以下の頻度であること、論理エアギャップボールトがプライマリまたはコピー先であること、ライフサイクルでアーカイブを有効にして warm ストレージの期間を指定することが条件です。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-backup-lag-vault-ebs-archive/

### Amazon VPC Encryption Control が Global Accelerator と API Gateway V2 をリソース除外に指定可能に

- 対象サービス: Amazon VPC
- 公開日: 2026年11月12日
- ステータス: アップデート（API変更）

Amazon EC2 の API 更新で、VPC Encryption Control の暗号化強制から Global Accelerator と API Gateway V2 のトラフィックを除外できるようになりました。CreateVpc に GlobalAcceleratorExclusion と ApiGatewayV2Exclusion の設定が加わり、関連する操作で除外状態が返されます。あわせて、AMI 使用状況レポートが EC2 Image Builder のイメージレシピとコンテナレシピに対応し、Detailed Monitoring 向けの追加メトリクスカテゴリを管理する API も追加されています。

https://awsapichanges.com/archive/changes/981bee-ec2.html

### Amazon DocumentDB 8.0.3 が耐量子 TLS、ワイルドカードインデックス、$unionWith に対応

- 対象サービス: Amazon DocumentDB
- 公開日: 2026年11月10日
- ステータス: GA

Amazon DocumentDB 8.0.3 で、ML-KEM によるハイブリッド鍵交換を用いた耐量子 TLS、ワイルドカードインデックス、$unionWith などが使えるようになりました。TLS のハンドシェイク種別は TLSHandshakesClassical と TLSHandshakesPostQuantum の CloudWatch メトリクスで確認できます。耐量子の鍵交換は TLS 1.3 接続で、クライアントが ML-KEM に対応している場合に限られます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-documentdb-8-0-3/


## ガバナンス・コンプライアンス・ログ

ガバナンス・コンプライアンス・ログに関するアップデートが 22件ありました。公開日の新しい順に並べています。

### AWS Organizations の招待にワンタイムパスコード検証を追加

- 対象サービス: AWS Organizations
- 公開日: 2026年12月7日
- ステータス: アップデート（API変更）

AWS Organizations の組織への招待に、ワンタイムパスコードによる検証を加える API 変更です。新しい ResendOneTimePasscode でパスコードを再送でき、AcceptHandshake には OneTimePasscode パラメータが追加され、招待を受ける側のアカウントは主要メールアドレスに届くパスコードを入力して参加を承認します。パスコードの有効期間は15分で、再送は1つのリソースにつき最大3回までです。

https://awsapichanges.com/archive/changes/b9e156-organizations.html

### AI を活用したコンプライアンスサービス AWS Assurance を発表

- 対象サービス: AWS Assurance
- 公開日: 2026年12月1日
- ステータス: GA

AWS Assurance は AI を使ってエビデンス収集を自動化し、監査への備えを支援する新しいコンプライアンスサービスです。AWS 環境のリソースを検出して継続的にエビデンスを集め、SOC 2、PCI DSS、NIST 800-53、FedRAMP など15以上のフレームワークの4,000以上のコントロールに対応付けます。利用できるのは米国東部バージニア北部、米国西部オレゴン、シドニー、東京、アイルランドの5リージョンで、60日間の無料トライアルが用意されています。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/

### AWS CloudFormation と CDK にデータ保護と事業継続向けのマネージドプロアクティブコントロールを追加

- 対象サービス: AWS CloudFormation / CDK
- 公開日: 2026年11月30日
- ステータス: GA

AWS CloudFormation と CDK に、データ保護と事業継続を対象とした AWS マネージドのプロアクティブコントロールが 88件追加されました。デプロイ前にデータ削除や稼働中アプリケーションの中断につながる変更を検出し、コントロールごとに Warn か Fail を選べます。使用状況を確認するデータ保護コントロールは全アカウントで Warn モードが既定で有効となり、追加料金なしで、AWS China を除く CloudFormation 対応のリージョンで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/

### Amazon RDS for Db2 がオブジェクトレベルの監査ポリシーに対応

- 対象サービス: Amazon RDS for Db2
- 公開日: 2026年11月20日
- ステータス: GA

Amazon RDS for Db2 で、データベース全体ではなく特定のオブジェクトを対象にした監査ポリシーを作れるようになりました。テーブル、ユーザー、グループ、ロール、権限などにポリシーを関連付けられ、機密データのテーブルなど重要な対象だけを監査できます。ストアドプロシージャでポリシーを管理し、既存のデータベースレベルの監査と併用でき、監査レコードは Db2 の監査ログ用に設定済みの Amazon S3 バケットに保存されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-rds-db2-supports-object-level-audit-policies

### Amazon Route 53 に Advanced Hosted Zones を追加

- 対象サービス: Amazon Route 53
- 公開日: 2026年11月20日
- ステータス: GA

Amazon Route 53 に、標準のホストゾーンに安全性と変更の可視性を加えた Advanced Hosted Zones が追加されました。Change Guardrails を有効にすると、クエリを受けているレコードや同一ゾーン内のエイリアスの参照先、使用中の委任の削除などを事前に検知して変更全体を拒否でき、Change History ではレコード単位の変更履歴を 365日間確認できます。新規作成も既存ゾーンのアップグレードも可能で、料金は標準のホストゾーンとは別になります。

https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-offers-advanced-hosted-zones/

### CloudWatch Observability Admin のテレメトリールールが Network Firewall ログの収集に対応

- 対象サービス: CloudWatch Observability Admin
- 公開日: 2026年11月20日
- ステータス: アップデート（API変更）

CloudWatch Observability Admin の API に、テレメトリールールで AWS::NetworkFirewall::Firewall と AWS::CloudWatchOmni をリソースタイプとして指定できる変更が入りました。これらについて ALERT_LOGS、FLOW_LOGS、TLS_LOGS のログ配信を設定できます。あわせて、組織向けのログ集約ルールに CentralizeWithDataProtection が追加され、有効にすると logs:Unmask 権限を持たない利用者に見えるマスク済みのデータが集約されます。

https://awsapichanges.com/archive/changes/e9d2b3-observabilityadmin.html

### AWS Lambda がカスタマーマネージドランタイムに対応

- 対象サービス: AWS Lambda
- 公開日: 2026年11月18日
- ステータス: GA

AWS Lambda に、ランタイム管理と関数のデプロイを分離する customer-managed runtimes が加わりました。プラットフォームチームが ECR 上の OCI コンテナイメージとしてランタイムを作り、バージョンとエイリアスで管理することで、SDK や証明書、監視ツールなどの共有コンポーネントを関数ごとに再デプロイせず更新できます。アプリケーションチームはランタイムのエイリアスを指定するだけで、従来どおり .zip をデプロイでき、追加料金はありませんが ECR の標準料金は発生します。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-customer-managed-runtimes/

### Amazon Aurora DSQL が監査ログに対応

- 対象サービス: Amazon Aurora DSQL
- 公開日: 2026年11月18日
- ステータス: GA

Amazon Aurora DSQL に、クラスターに対して実行された SQL 文を記録する監査ログが追加されました。DDL、DML、DCL、SELECT 文のほか、実行した PostgreSQL ロールや IAM ID などを記録し、CloudWatch Vended Logs 経由で JSON 形式のログを S3 に配信できます。SQL の設定ひとつで有効化でき、Aurora DSQL の DPU、CloudWatch Logs の配信、S3 の保存に料金がかかります。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-aurora-dsql-audit-logging/

### AWS Control Tower がログ配信先に既存の Amazon S3 バケットを利用可能に

- 対象サービス: AWS Control Tower
- 公開日: 2026年11月18日
- ステータス: GA

AWS Control Tower のランディングゾーンで、AWS Config と AWS CloudTrail のログ保存先に既存の Amazon S3 バケットを使えるようになりました。バケットポリシーやライフサイクルルールを自分で管理でき、Control Tower 管理のバケットとの切り替えも随時可能です。ランディングゾーンのバージョン 4.0 以降が必要で、バケットは組織内アカウントが所有し、ホームリージョンに置き、Control Tower が求めるバケットポリシーを設定済みである必要があります。

https://aws.amazon.com/about-aws/whats-new/2026/11/control-tower-existing-s3-log-bucket/

### AWS Config にマネージドコンフォーマンスパックを追加

- 対象サービス: AWS Config
- 公開日: 2026年11月17日
- ステータス: GA

AWS Config に、AWS が保守するマネージドコンフォーマンスパックが追加されました。PCI DSS v4、SOC 2、NIST SP 800-53 Rev. 5、ISO/IEC 27001:2022 などのフレームワークを選んでデプロイでき、新しいマネージドルールの追加やフレームワークの改訂に合わせて AWS がパックを更新します。Middle East UAE と Bahrain を除くすべての商用リージョンで利用でき、評価は通常のコンフォーマンスパック評価料金で課金されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-config-managed-conformance-packs

### エージェント型コーディング環境からの AWS アカウント作成に対応

- 対象サービス: AWSアカウント作成
- 公開日: 2026年11月17日
- ステータス: GA

Claude Code、Codex、Cursor などのエージェント型コーディングツールから、AWS の新しいサインアップ体験を開き、AWS アカウントを作成できるようになりました。ブラウザが自動で開いてサインアップを完了すると、短期認証情報がコーディング環境に返され、ホームリージョンと IAM ロール管理が設定済みの最初のプロジェクトからすぐにデプロイを始められます。利用には AWS Agent Toolkit をコーディング環境に設定する必要があり、AWS CLI の aws signup や aws login からも開始できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/agentic-account-creation/

### AWS Control Tower がベースラインのソースドリフトを報告

- 対象サービス: AWS Control Tower
- 公開日: 2026年11月17日
- ステータス: アップデート（API変更）

AWS Control Tower が、有効化済みのベースラインがランディングゾーンの設定と一致しなくなるソースドリフトを報告できるようになりました。GetEnabledBaseline はベースラインごとのソースドリフトの状態を IN_SYNC か DRIFTED で返し、ListEnabledBaselines は sourceDriftStatuses フィルターでドリフト状態による絞り込みができます。

https://awsapichanges.com/archive/changes/a370bc-controltower.html

### AWS Security Hub CSPM が AWS Organizations の宣言型ポリシーによる一元設定に対応

- 対象サービス: AWS Security Hub CSPM
- 公開日: 2026年11月13日
- ステータス: GA

AWS Security Hub CSPM を AWS Organizations の宣言型ポリシーで一元的に設定できるようになりました。組織内の全アカウントとリージョンでの有効化、有効にする標準やコントロールの選択を行え、ポリシーを特定のアカウントとリージョンの組み合わせに限定して適用することもできます。既存の中央設定は引き続き動作し、コンソールの移行ツールで宣言型ポリシーに変換できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-cspm-org-policies/

### AWS Security Hub CSPM の中央設定に DISABLED ステータスを追加

- 対象サービス: AWS Security Hub
- 公開日: 2026年11月13日
- ステータス: アップデート（API変更）

Security Hub CSPM の中央設定に、関連付けや組織設定の状態として DISABLED が追加されました。BatchGetConfigurationPolicyAssociations、DescribeOrganizationConfiguration、ListConfigurationPolicyAssociations など 6つのメソッドが対象で、一覧取得には新しいフィルターも加わっています。DISABLED は、組織が AWS Organizations のポリシーで管理されているために中央設定が無効になっている状態を表します。

https://awsapichanges.com/archive/changes/b4312b-securityhub.html

### AWS Quick が構造化データソースの制限によるきめ細かなガバナンスに対応

- 対象サービス: AWS Quick
- 公開日: 2026年11月12日
- ステータス: GA

AWS Quick で、カスタム権限プロファイルにより、ユーザーが利用できる構造化データソースのコネクタ種別を制限できるようになりました。管理者はコネクタごとに作成、更新、共有のルールを個別に設定でき、たとえば Amazon Redshift は許可しつつファイルアップロードは禁止するといった制御が可能です。Enterprise エディションが対象で、Quick の UI、API、AWS CLI から設定できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-structured-data-source-restrictions/

### Amazon Route 53 がレコードセット保護に対応

- 対象サービス: Amazon Route 53
- 公開日: 2026年11月12日
- ステータス: GA

Amazon Route 53 のレコードセット保護は、ホストゾーン内の重要な DNS レコードを誤った変更から守る機能です。名前とタイプを指定して保護でき、ゾーン頂点、MX、本番エンドポイントのレコードなどが対象で、保護中のレコードへの変更は解除されるまでブロックされます。レコードが存在する前に保護を作成することもでき、保護の削除は DeleteResourceRecordSetProtections の IAM 権限で制御します。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-route-53-record-set-protection/

### AWS Control Tower AFT が Service Catalog なしのアカウント発行に対応

- 対象サービス: AWS Control Tower
- 公開日: 2026年11月11日
- ステータス: GA

AWS Control Tower Account Factory for Terraform が、アカウント作成において AWS Service Catalog への依存をなくしました。Control Tower のネイティブな自動登録と組織のアカウント発行を利用するため、Service Catalog が使えないリージョンでもアカウントを作成し、Terraform によるカスタマイズを適用できます。AFT がサポートされているリージョンが対象です。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-control-tower-aft/

### AWS Config が Google Cloud 向けコネクタに対応

- 対象サービス: AWS Config
- 公開日: 2026年11月11日
- ステータス: アップデート（API変更）

AWS Config が Google Cloud コネクタに対応し、サードパーティクラウドの記録対象が Azure に加えて Google Cloud にも広がりました。PutConnector、GetConnector、ListConnectors などで組織 ID、サービスアカウントのメールアドレス、workload identity pool provider を指定または取得でき、ListConfigurationRecorders でも GCP のレコーダーを扱えます。コネクタは作成後に更新できず、変更するにはレコーダーとコネクタを削除して作り直す必要があります。

https://awsapichanges.com/archive/changes/082701-config.html

### Amazon S3 Tables が S3 サーバーアクセスログに対応

- 対象サービス: Amazon S3 Tables
- 公開日: 2026年11月10日
- ステータス: GA

Amazon S3 Tables が S3 サーバーアクセスログに対応し、テーブルバケットへのリクエストを記録できるようになりました。テーブル操作、名前空間の管理、データアクセスを追跡でき、Athena や DuckDB で既存のログ分析手法をそのまま使えます。ログはテーブルバケット単位で設定し、同じアカウントとリージョンの汎用バケットに配信されます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-tables-server-access-logging/

### Amazon CloudWatch Logs がアカウントレベルの保持ポリシーに対応

- 対象サービス: Amazon CloudWatch Logs
- 公開日: 2026年11月9日
- ステータス: GA

Amazon CloudWatch Logs で、アカウント単位のログ保持ポリシーを設定できるようになりました。アカウント内の全ロググループ、または /aws/lambda のようなプレフィックスで絞ったロググループに、既存分と新規分のどちらにも対象を選んで一括適用できます。複数のポリシーが一致した場合は最も長い保持期間が適用され、ポリシーはアカウントとリージョンごとに最大 20件まで作成できます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-log-retention/

### Amazon Athena に可観測性、監査、利用状況分析向けのシステムテーブルを追加

- 対象サービス: Amazon Athena
- 公開日: 2026年11月9日
- ステータス: GA

Amazon Athena に、利用状況を自動で記録し SQL で分析できるシステムテーブルが追加されました。クエリの監視や監査、query_executions テーブルによるワークグループ、ユーザー、テーブル別のスキャン量のコスト分析が可能で、データは Apache Iceberg 形式のため DuckDB などからも読めます。利用するには Athena のコンソールまたは API で有効化が必要で、Athena と S3 Tables の両方がある Region で使えます。

https://aws.amazon.com/about-aws/whats-new/2026/11/athena-system-tables/

### AWS Systems Manager に Default Host Management Configuration の登録と解除 API を追加

- 対象サービス: AWS Systems Manager
- 公開日: 2026年11月6日
- ステータス: アップデート（API変更）

AWS Systems Manager に、Default Host Management Configuration を登録および解除する RegisterDefaultHostManagementConfiguration と DeregisterDefaultHostManagementConfiguration の 2つの API が追加されました。アカウントとリージョン単位で、EC2 インスタンスを追加設定なしで SSM のマネージドノードにする設定を切り替えられ、SSM に IAM ロールを管理させるか自分のロールを指定するかを選べます。CloudFormation リソースタイプの DefaultHostManagementConfiguration も加わり、この設定をコードで管理できます。

https://awsapichanges.com/archive/changes/76ccee-ssm.html

## AI/エージェントセキュリティ

AI/エージェントセキュリティに関するアップデートが 11件ありました。公開日の新しい順に並べています。

### AWS Agent Registry にエージェントを一元管理する fleet view を追加

- 対象サービス: AWS Agent Registry
- 公開日: 2026年12月1日
- ステータス: GA

AWS Agent Registry に fleet view が追加され、組織全体で稼働しているエージェントを1つの画面で把握し、リスク情報とガバナンス制御を扱えるようになりました。AgentCore の runtime や gateway のエージェントは自動で検出され、問題のある AgentCore Runtime のエージェントはワンクリックまたは API で隔離できます。EKS 上のエージェントはデプロイメントに予約ラベルを付けて宣言する必要があります。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/

### OpenAI の Daybreak Red と Daybreak Blue が Amazon Bedrock で利用可能に

- 対象サービス: Amazon Bedrock
- 公開日: 2026年12月1日
- ステータス: GA

OpenAI のサイバーセキュリティ向けモデルである Daybreak Red の GPT-6 Cyber と、Daybreak Blue の GPT-6 Sol および GPT-6 Luna が Amazon Bedrock で使えるようになりました。Blue は脆弱性の発見、コードレビュー、マルウェア分析、パッチ検証といった防御タスク向けで、Red は認可された脆弱性調査やエクスプロイト再現などの高度な作業向けです。利用には OpenAI の Daybreak アクセスへの登録が必要で、承認後に AWS 側でもアクセスをリクエストします。

https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/

### Amazon Bedrock AgentCore の AgentCore Policy がサードパーティのガードレールに対応

- 対象サービス: Amazon Bedrock AgentCore
- 公開日: 2026年12月1日
- ステータス: GA

Amazon Bedrock AgentCore の policy で、サードパーティのガードレールを利用できるようになりました。Check Point Lakera Guard、Netskope、Rubrik、SentinelOne Prompt Security、Zscaler の製品などで、プロンプトやモデル応答、ツール操作を検査し、AgentCore が許可か拒否かを判断します。お客様自身が各プロバイダーのライセンスと認証情報を用意する必要があり、AWS GovCloud では利用できません。

https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/

### AWS Continuum for agents を発表

- 対象サービス: AWS Continuum
- 公開日: 2026年12月1日
- ステータス: Gated Preview

AWS Continuum for agents は、AWS、Microsoft Azure、Google Cloud 上で動作する AI エージェントを検出し、本来の役割を超えたアクセスを指摘する機能です。タグ付けや登録、コード変更を開発者に求めずに、未登録のシャドーエージェントも含めた最新のインベントリを保てます。各エージェントの ID、権限、モデル、ツールを根拠とともに確認でき、利用にはサインアップが必要で、4つのリージョンに限られます。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/

### AWS Greenlight を発表

- 対象サービス: AWS Greenlight
- 公開日: 2026年12月1日
- ステータス: Preview（公開範囲の記載なし）

AWS Greenlight は自動推論を使って AI エージェントを定められた規則と手順の範囲内に保つ新しいサービスです。規制や手順書、専門知識から規則の案を作成し、規則の抜けや矛盾、危険なアクセスの組み合わせを検査したうえで、各アクションの実行前に決定的なチェックを行います。承認された規則はエージェントの外側で適用され、米国東部、米国西部、ヨーロッパ、シドニーなど一部のリージョンで利用できます。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview

### Amazon Bedrock Knowledge Bases がエンドユーザーの ID に基づく文書アクセス制御に対応

- 対象サービス: Amazon Bedrock
- 公開日: 2026年12月1日
- ステータス: アップデート（API変更）

Amazon Bedrock の Knowledge Base に、エンドユーザーのアイデンティティに基づいて、文書のアクセス制御で検索結果を絞り込む機能が追加されました。CreateKnowledgeBase と UpdateKnowledgeBase で userContextModeForRetrieval を指定し、信頼する ID ソースを最大 5つまで trustedIdentitySources に登録できます。ID ソースには IAM Identity Center の ID ストアや IAM ID プロバイダーを指定でき、他アカウントのものも利用できます。

https://awsapichanges.com/archive/changes/3f9c5d-bedrock-agent.html

### Amazon Bedrock Guardrails にステートフルガードレールを追加

- 対象サービス: Amazon Bedrock Guardrails
- 公開日: 2026年11月29日
- ステータス: Gated Preview

Amazon Bedrock Guardrails にステートフルガードレールが加わり、直近のメッセージだけでなく会話履歴を踏まえて、マルチターンのチャットやエージェントを評価できます。複数ターンにわたるプロンプト攻撃やツール結果に仕込まれた攻撃を検出し、悪意あるドメインや IP への接続、認証情報の露出、権限昇格を狙うコマンドなどを、ツール実行前にチェックしてブロックや確認、ログ記録ができます。許可リストに登録された利用者向けで、提供リージョンは 米国東部バージニア北部と米国西部オレゴンです。

https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/

### AWS Quick にエンタープライズガードレールを追加

- 対象サービス: AWS Quick
- 公開日: 2026年11月20日
- ステータス: Private Preview

AWS Quick に、ユーザーのプロンプトに対するコンテンツの安全性や機密情報を管理者が制御できるエンタープライズガードレールが追加されました。コンテンツフィルター、拒否トピック、禁止ワード、プロンプト攻撃の検出、個人情報の種類などでポリシーを作り、個別ユーザー、IdP のグループ、アカウント全体の既定に適用できます。まず検出のみのモードで影響を確認してから強制に切り替えられ、検出やブロックのイベントは Amazon CloudWatch Logs で確認できます。対象は Professional または Enterprise プランで、利用できるのは一部のお客様のみです。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-enterprise-guardrails-preview/

### AWS Agent Registry が WebBotAuth ボットの登録に対応

- 対象サービス: AWS Agent Registry
- 公開日: 2026年11月20日
- ステータス: GA

AWS Agent Registry で、WebBotAuth ボットを新しいレコードタイプとして登録できるようになりました。ボットが WebBotAuth でドメインの所有を証明することで検証され、その検証状態を AWS WAF Bot Control と組み合わせて、ボットの身元と検証状態に基づくルールを書けます。検証済みの検索エンジンのクローラーを許可し、未検証のトラフィックをブロックするといった使い方ができます。

https://aws.amazon.com/about-aws/whats-new/2026/11/agent-registry-webbotauth-support/

### Amazon Bedrock にプロジェクト管理と Trusted Access Programs などの API を追加

- 対象サービス: Amazon Bedrock
- 公開日: 2026年11月20日
- ステータス: アップデート（API変更）

Amazon Bedrock に、アカウント内のワークロード境界となるプロジェクトの作成、取得、一覧、更新、アーカイブを行う API が追加されました。Trusted Access Programs の参加状態の確認や、アカウント、組織、プロジェクト単位での参加設定、さらに Anthropic や OpenAI などモデルプロバイダーごとのデータ保持ストレージの設定、取得、削除ができます。保持先には KMS キー付きの customer managed な S3 バケットか Amazon managed ストレージを選べ、モデルや推論プロファイルの取得 API は projectIdentifier を受け付けます。

https://awsapichanges.com/archive/changes/e9d2b3-bedrock.html

### Amazon Bedrock AgentCore の Harness MCP コネクタツールが SigV4 署名に対応

- 対象サービス: Amazon Bedrock AgentCore
- 公開日: 2026年11月11日
- ステータス: アップデート（API変更）

Amazon Bedrock AgentCore Control の API 更新で、Harness の MCP コネクタツールが SigV4 によるリクエスト署名に対応しました。あわせて CreateAgentRuntime と CreateGateway の customJWTAuthorizer に certificateConfigurations が追加され、AgentCore Identity がプライベート認証局を信頼して ID プロバイダーのエンドポイントへ TLS 接続できます。この CA 証明書は S3 または Secrets Manager から参照し、privateEndpoint と併用する場合のみ利用できます。

https://awsapichanges.com/archive/changes/082701-bedrock-agentcore-control.html


## インシデント対応・運用

インシデント対応・運用に関するアップデートが 3件ありました。公開日の新しい順に並べています。

### AWS Ops Agent にチーム横断のインシデント対応を支援する constellations を追加

- 対象サービス: AWS Ops Agent
- 公開日: 2026年12月2日
- ステータス: GA

AWS Ops Agent に constellations 機能が追加され、複数チームにまたがるインシデント調査を連携して進められるようになりました。リード役の Agent Space がインシデントコマンダーとなり、各チームが管理する Agent Space を必要に応じて呼び込み、調査結果をリアルタイムに共有します。各チームは自分のエージェントのスキル、メモリ、権限を引き続き自分で管理できます。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-constellations/

### AWS Ops Agent に緩和策を案内する directed mitigation plans を追加

- 対象サービス: AWS Ops Agent
- 公開日: 2026年12月2日
- ステータス: GA

AWS Ops Agent に directed mitigation plans が追加され、根本原因の特定後の緩和策の実行までをエージェントが支援します。ユーザーはエージェントが実行できるアクションを事前に定義し、実行前に承認でき、エージェントは各アクションの安全性を確認したうえで実行し、完了後に問題が解消したかも確認します。エージェントは定義して承認されたアクションしか実行できないため、人による監督を保てます。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-directed-mitigation-plans/

### AWS Abuse Signal API を追加

- 対象サービス: AWS Abuse Signal API
- 公開日: 2026年11月18日
- ステータス: アップデート（API変更）

AWS Abuse Signal API は、AWS へのアビューズ報告をプログラムから送信し、状況を追跡できる新しい API です。CreateAbuseReport で XARF v4 形式のレポートを送信し、GetAbuseReportStatus と ListAbuseReportStatuses で処理状況を確認できます。テスト用の lifecycle:test タグも用意されており、連携の検証に使えます。

https://awsapichanges.com/archive/changes/18a53d-abuse.html

## まとめ

pre:Invent から re:Invent にかけての約 5週間で、セキュリティ関連のアップデートは 147件ありました。

この記事がどなたかの役に立つと嬉しいです。
