---
title: "IAM Identity Center ユーザーのログイン失敗を検知して 5 回失敗すると無効化する仕組みを作ってみた"
emoji: "🔒"
type: "tech"
topics: ["aws", "iam", "security"]
published: false
publication_name: cscloud_blog
---

こんにちは、CSC の [CloudFastener](https://cloud-fastener.com/) というプロダクトで TAM のポジションで働いている平木です！

2026 年 12 月のアップデートで、Identity Center ディレクトリのユーザーを Identity Store の `UpdateUser` API で無効化・再有効化できるようになりました。

https://aws.amazon.com/jp/about-aws/whats-new/2026/12/iam-identity-store-disable-enable-users/

以前、IAM ユーザーを対象に、ログインに複数回失敗すると全操作を拒否するインラインポリシーを付ける仕組みを作ってみました。

https://dev.classmethod.jp/articles/detect-iam-user-login-failures-revoke-permissions/

今回はこのアップデートを使って、IAM Identity Center でも同じような仕組みを作ってみます。

:::message
**この記事の 4 行まとめ**

- 直近 1 時間で累計 5 回パスワード認証に失敗したユーザーを、`UpdateUser` API で無効化する仕組みを作りました
- 失敗の検知には `UserAuthentication` ではなく `CredentialVerification` イベントを使います
- 模擬イベントと実際のログインの両方で、5 回目にユーザーが `DISABLED` になることを確認しました
- 発行済みの AWS セッションの失効と、時間経過による自動解除は実装していません
:::

## 作るもの

![](/images/identity-center-lockout.png)

各サービスの役割は以下の通りです。

* CloudTrail（サインインイベントの記録）
  * 既存の証跡で IAM Identity Center のサインインイベントを記録します
* EventBridge ルール（各リージョンの収集用）
  * パスワード認証の失敗を検知して、東京に送ります
* EventBridge カスタムイベントバス（東京）
  * 2 つのリージョンのイベントを 1 か所に集めます
* EventBridge ルール（東京の Lambda 起動用）
  * カスタムイベントバスに届いた失敗イベントで Lambda を起動します
* Lambda
  * 直近 1 時間の失敗回数を数え、5 回に達したらユーザーを無効化します
* DynamoDB
  * 失敗したイベントと回数、処理の状態を保存します
* Identity Store
  * `UpdateUser` API でユーザーの状態を変更します

Lambda の実行ログは CloudWatch Logs に 7 日間保存します。

## どのイベントでログイン失敗を検知するか

`UserAuthentication` はサインインが完了したときに記録されるので、これだけを探してもパスワードを間違えた場面は見つけられません。

https://docs.aws.amazon.com/singlesignon/latest/userguide/understanding-sign-in-events.html

そこで着目したのが、個別の認証結果を示す `CredentialVerification` です。

東京の CloudTrail で既存のイベントを確認すると、`additionalEventData.CredentialType` で `PASSWORD` と `TOTP` の失敗を区別できました。

対象ユーザーを特定する `userIdentity.onBehalfOf` も確認しました。

イベントパターンの要点は以下の通りです。

```json
{
  "source": ["aws.signin"],
  "detail-type": ["AWS Service Event via CloudTrail"],
  "detail": {
    "eventSource": ["signin.amazonaws.com"],
    "eventName": ["CredentialVerification"],
    "additionalEventData": { "CredentialType": ["PASSWORD"] },
    "serviceEventDetails": { "CredentialVerification": ["Failure"] }
  }
}
```

実装ではこれに加えて、AWS アカウント、`userIdentity.type` が `IdentityCenterUser` であること、`userIdentity.onBehalfOf` の `identityStoreArn`（ストア）と `userId`（ユーザー ID）も照合しています。

対象は Identity Center の組み込みディレクトリに新規作成した `idc-lockout-demo` だけです。

ユーザーを特定できないイベントや、MFA、メール OTP、外部 IdP 側の失敗は集計しません。

なお、公式ドキュメントにあるパスワード失敗のイベント例は、`userIdentity.type` が `Unknown` で `onBehalfOf` がありません。

https://docs.aws.amazon.com/singlesignon/latest/userguide/sign-in-events-examples.html

今回の実際のログインでは、`userIdentity.type` が `IdentityCenterUser` で、`onBehalfOf` も記録されていました。

今回のインスタンスは、東京（ap-northeast-1）がプライマリ、バージニア北部（us-east-1）が追加リージョンです。

両方に収集ルールを置き、東京で 1 つのカウンターにまとめました。

## 実装

Terraform で検証用に 16 リソースを作成しました。IAM Identity Center のインスタンスと CloudTrail 証跡は既存のものです。

検証ユーザーには AWS アカウントやアプリケーションを割り当てていません。

今回使用した Terraform と Lambda のコードはこちらです。

https://github.com/Keisuke-Hiraki/detect-iam-identity-center-login-failures-disable-user

Lambda は処理時点から直近 3,600 秒に発生した失敗を CloudTrail の `eventTime` で抽出して数えます。

同じ `eventID` のイベントが再配信されても、回数は増えません。

途中でサインインに成功しても、回数はリセットされません。

DynamoDB の TTL は不要データの削除用で、集計範囲はコードで判定します。

失敗が 5 回に達すると、以下の処理を実行します。

```python
store.update_user(
    IdentityStoreId=env["STORE_ARN"].split("/")[-1],
    UserId=env["TARGET_USER_ID"],
    Operations=[{"AttributePath": "userStatus", "AttributeValue": "DISABLED"}],
)
```

今回のアップデートで使えるようになった `userStatus` 属性に `DISABLED` を指定します。

https://docs.aws.amazon.com/singlesignon/latest/IdentityStoreAPIReference/API_UpdateUser.html

## 動作確認

### 模擬イベントでの確認

次の 3 つを別々に確認しました。

1 つ目はイベントパターンです。AWS の TestEventPattern で、両リージョンの収集ルールと東京の起動ルールが `PASSWORD` の失敗に一致し、`TOTP` の失敗には一致しないことを確認しました。

2 つ目は転送経路です。3 件のルールを一時的に疎通用の条件に変え、各リージョンから独自のテストイベントを 1 件ずつ送りました。

どちらも東京のカスタムイベントバス経由で Lambda に届きました。認証イベントではないので、判定は `ignored` です。ルールは元に戻しています。

3 つ目はカウントと無効化です。`python3 scripts/demo.py demo` を実行し、模擬イベントを AWS 上の Lambda に直接送りました。

DynamoDB への記録と Identity Store の状態変更は実際に行い、ユーザーの状態は `DescribeUser` で確認しました。

| 入力 | 確認結果 |
| --- | --- |
| 開始時 | FailureCount は 0、UserStatus は ENABLED |
| TOTP 失敗 | ignored。カウント対象外 |
| パスワード失敗 1 回目と同じ eventID の再送 | 最初は counted で 1、再送は duplicate で 1 のまま。再送後は ENABLED |
| 2 回目と 3 回目 | FailureCount は 2、3。UserStatus はこの 2 時点では未確認 |
| 4 回目 | FailureCount は 4、ENABLED |
| 5 回目 | FailureCount は 5、Lambda は disabled、UserStatus は DISABLED |
| 管理者が `python3 scripts/demo.py reset` を実行 | FailureCount は 0、State は RESET、UserStatus は ENABLED |

### 実際に AWS アクセスポータルで確認してみる

試行前に、検証ユーザーの現在の状態を見ておきます。

![](/images/Screenshot_2026-12-22_at_13-40-26.png)

まずは 1 回、パスワードを間違えたときの動きを見てみます。

![](/images/Screenshot_2026-12-22_at_10-36-40.png)

続いて、パスワードの失敗が CloudTrail にどう記録されたかを確認します。

![](/images/Screenshot_2026-12-22_at_13-45-14.png)

DynamoDB のテーブルも見てみます。

![](/images/Screenshot_2026-12-22_at_10-37-35.png)

2、3 回目に続けて 4 回目も間違えて、状態を確認します。

![](/images/Screenshot_2026-12-22_at_10-41-27.png)

![](/images/Screenshot_2026-12-22_at_10-41-33.png)

では、5 回目はどうなるでしょうか。DynamoDB のレコードも合わせて見てみます。

![](/images/Screenshot_2026-12-22_at_10-42-48.png)

![](/images/Screenshot_2026-12-22_at_10-42-54.png)

続いて、IAM Identity Center 側のユーザー状態も確認します。

![](/images/Screenshot_2026-12-22_at_10-43-55.png)

ユーザーの無効化を無事確認できました。

## まとめ

今回は IAM Identity Center ユーザーのログイン失敗を検知して、そのユーザーを無効化する仕組みを作ってみました。

前回のポリシー付与と違い、今回は `UpdateUser` API でユーザーの状態そのものを変更しています。

無効化すると、AWS アクセスポータルへの新しいサインインを防げます。

https://docs.aws.amazon.com/singlesignon/latest/userguide/disableuser.html

一方で、発行済みの AWS セッションを一括で失効させる機能や、1 時間後の自動解除は今回の実装に含んでいません。

再有効化するには、管理者が `userStatus` を `ENABLED` に戻す必要があります。

:::message alert
第三者が故意に認証失敗を起こすと、利用者を締め出せてしまいます。そのため、今回は検証ユーザーだけを対象にしました。

また、CloudTrail 経由の配信には遅延や欠落の可能性があります。5 回目に必ず即時遮断できる、あるいは PCI DSS の要件を満たせるとまでは言えないので、ご注意ください。
:::

この記事がどなたかの役に立つと嬉しいです。
