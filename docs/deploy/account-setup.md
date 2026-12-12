# 認証と費用の守り（段階0〜4）

**この文書の手順はほとんど本人が行う。** パスワード・MFA・ブラウザでの承認は Claude が代わりに操作できないため。

コマンドはすべて **PowerShell 7** で打つ前提。コードブロックの中身だけをコピーする（`PS C:\...>` の部分は含めていない）。

## ステップ0 道具を2つ入れる

```powershell
winget install --id Amazon.AWSCLI -e
winget install --id Hashicorp.Terraform -e
```

**入れたあと、Cursor を丸ごと終了して起動し直す。** ターミナルのタブを開き直すだけでは足りない。新しく入れたコマンドの場所（PATH）は、Cursor が起動した時点のものを使い続けるため（Java・Docker・Node を入れたときと同じ）。

- 第17回の講義でも、AI の「ターミナルを再起動して」という案内では `aws` が見つからず、エディタ本体の再起動で解決している
- Claude Code も Cursor から PATH を受け継ぐ。**再起動しないと Claude の側でも `aws` が使えない**

起動し直したら、次の2行で確認する。

```powershell
aws --version
terraform version
```

| 読む場所 | 合っている | 合っていない |
|---|---|---|
| `aws-cli/2.xx.x` の数字 | **2.32 以上**（2026-12-13 時点で winget の最新は 2.43.7） | 2.31 以下なら `aws login` が無い。`winget upgrade --id Amazon.AWSCLI` |
| `Terraform v1.xx.x` | 数字が出ればよい（同時点の最新は 1.17.3） | 「認識されません」なら、Cursor を丸ごと起動し直したか確認 |

## ステップ1 ブラウザでしかできない3つ

**なぜブラウザなのか**：CLI を使うには「自分が誰か」を証明する鍵が要る。その鍵を作る作業そのものは、鍵が無い状態で行うしかない（鶏と卵）。だからここだけはコンソールを使う。**ここが終われば、以降はコンソールに戻らない。**

### 1-1. ルートユーザーに MFA を付ける

1. https://console.aws.amazon.com/ に、アカウントを作ったメールアドレスで**ルートユーザーとして**サインインする
2. 右上のアカウント名 → **セキュリティ認証情報**
3. **多要素認証（MFA）** → **MFA デバイスの割り当て** → 「認証アプリケーション」を選び、スマホの認証アプリ（Google Authenticator、Microsoft Authenticator など）で QR コードを読む

**判断基準**：同じ画面の MFA 欄にデバイスが1つ表示されていれば完了。

### 1-2. 作業用の IAM ユーザーを作る

1. 上の検索欄に `IAM` と入れて開く → **ユーザー** → **ユーザーの作成**
2. ユーザー名：`taskmanagement-admin`
3. **「AWS マネジメントコンソールへのユーザーアクセスを提供する」にチェック**（`aws login` はブラウザのログインを使うので、コンソールに入れるユーザーである必要がある）。パスワードは自分で決める
4. 許可の設定 → **ポリシーを直接アタッチする** → 次の2つにチェック
   - `AdministratorAccess` — AWS のほぼすべての操作ができる
   - `SignInLocalDevelopmentAccess` — **`aws login` を使うために必要**（公式ドキュメントの指定）
5. 作成後に表示される**コンソールサインイン URL**（`https://<12桁の数字>.signin.aws.amazon.com/console` の形）を控える

**`AdministratorAccess` を付ける理由と、その代償**：Terraform が作るもの（ネットワーク・EC2・IAM ロール・予算）は種類が多く、必要な権限だけを付けるとかなり長い一覧になる。学習用・利用者1名のアカウントなので、ここは単純さを取る。代償は、このユーザーが漏れたときの被害がルートとほぼ同じになること。だから次の 1-3 で MFA を付ける。

### 1-3. 作業用ユーザーにも MFA を付ける

1. 一度サインアウトし、1-2 で控えた URL から **`taskmanagement-admin` でサインイン**する
2. 1-1 と同じ手順（右上 → セキュリティ認証情報 → MFA）

**判断基準**：右上に `taskmanagement-admin @ <12桁>` と出ていて、MFA 欄にデバイスが1つあれば完了。

## ステップ2 aws login で CLI にログインする

```powershell
aws login --profile taskmanagement --region ap-northeast-1
```

- ブラウザが開く。**`taskmanagement-admin` でサインインした状態**を選ぶ（ルートを選ばない）
- ターミナルに戻ると、`%USERPROFILE%\.aws\config` に次のような記録が残る。**鍵そのものではなく、「どのログインを使うか」の記録**

```ini
[profile taskmanagement]
login_session = arn:aws:iam::123456789012:user/taskmanagement-admin
region = ap-northeast-1
```

`--profile taskmanagement` は**名前をつけた設定の束**（プロファイル）。今後のコマンドに `--profile taskmanagement` を付けるのが面倒なら、そのターミナルの中だけ次の1行で省略できる。

```powershell
$env:AWS_PROFILE = "taskmanagement"
```

### 誰としてログインしたかを確かめる

```powershell
aws sts get-caller-identity --profile taskmanagement
```

| `Arn` の末尾 | 意味 | 次の一手 |
|---|---|---|
| `:user/taskmanagement-admin` | **正しい** | ステップ3へ |
| `:root` | ルートユーザーで入っている | `aws logout --profile taskmanagement` してから、ブラウザで作業用ユーザーに入り直して `aws login` をやり直す |

`Account` の12桁がアカウント番号。ステップ3以降で使う。

### 期限と、ログアウト

- 鍵は15分ごとに自動で取り替えられ、**最長12時間**で切れる。切れたら `aws login --profile taskmanagement` をもう一度
- 終わるときは `aws logout --profile taskmanagement`
- 出典：[Login for AWS local development using console credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)

### Terraform が aws login の鍵を読めなかったとき

**ここは「たぶん読める」まで。公式では未確認。** Terraform の AWS プロバイダ（Terraform を AWS につなぐ部品）が `aws login` を直接読めるのは 6.23.0 以降、という情報がある。出どころは第三者の記事2本（どちらも Classmethod）。

- [aws login と credential_process の記事](https://dev.classmethod.jp/articles/aws-login-default-profile-credential-process-error/)：6.23.0 以降で直接読める、と書いている
- [S3 Backend の検証記事（2026-05）](https://dev.classmethod.jp/articles/terraform-s3-backend-aws-login/)：Terraform 1.15.4・プロバイダ 6.23.0 以上・AWS CLI 2.32 系で、init・plan・apply が通ったと報告している。state を S3 に置く場合は **Terraform 本体も 1.15.0 以上が要る**（今回は state を手元に置くので関係しない）

Terraform 公式の変更履歴（changelog）ではまだ確かめていない。段階6で実際に試して確定する。

読めなかった場合は、AWS 公式が案内している回避策を使う。`%USERPROFILE%\.aws\config` にプロファイルをもう1つ足し、Terraform にはそちらを使わせる。

```ini
[profile taskmanagement-tf]
credential_process = aws configure export-credentials --profile taskmanagement --format process
region = ap-northeast-1
```

**`login_session` と `credential_process` は同じプロファイルに書かない**（書くとログインできなくなる、と上の記事にある）。

## ステップ3 アカウントの種類を確かめる

**ここで手順が分かれる。** 2025年7月15日に AWS の無料の仕組みが変わり、アカウントを作った日によって、請求が来るかどうかが違う。

```powershell
aws freetier get-account-plan-state --profile taskmanagement
```

エラーになったら、末尾に `--region us-east-1` を付けて打ち直す（料金系のサービスは米国リージョンで受け付けるものがあるため。**未確認**）。

返ってくる項目（[公式リファレンス](https://docs.aws.amazon.com/cli/latest/reference/freetier/get-account-plan-state.html)）：

| 項目 | 意味 |
|---|---|
| `accountPlanType` | `FREE` か `PAID` |
| `accountPlanStatus` | `NOT_STARTED` / `ACTIVE` / `EXPIRED` |
| `accountPlanRemainingCredits` | 残りのクレジット（USD） |
| `accountPlanExpirationDate` | Free プランが終わる日 |

### 結果ごとの読み方

| 結果 | どういうアカウントか | 請求 | 守り方 |
|---|---|---|---|
| `FREE` / `ACTIVE` | 2025-07-15 以降に作った **Free プラン** | **来ない。** クレジット（最大 $200）が尽きるか6か月経つと、アカウントが止まる | 残りクレジットと終了日をときどきこのコマンドで見る。**Paid へのアップグレードはしない** |
| `PAID` / `ACTIVE` | 2025-07-15 以降に作り、**Paid プラン**を選んだ（または移った） | **来る。** クレジットが尽きたあとは課金される | ステップ4の予算アラートが必須 |
| エラー、または `PAID` で作成日が 2025-07-15 より前 | 旧来の「12か月無料枠」のアカウント | **来る。** 作成から12か月を過ぎていれば、EC2 は最初から有料 | ステップ4の予算アラートが必須。作成日はコンソールの「アカウント」画面で確かめる |

旧アカウントで何が返るかは、**公式ドキュメントに記述が無く未確認**。実際に打った結果で判断する。

Free プランについての出典：[Choosing an AWS Free Tier plan（AWS 公式）](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)／[AWS Free Tier FAQs](https://aws.amazon.com/free/faqs/)／[AWS News Blog（2025-07）](https://aws.amazon.com/blogs/aws/aws-free-tier-update-new-customers-can-get-started-and-explore-aws-with-up-to-200-in-credits)

### Free プランで「やってはいけない」2つ

| 操作 | 何が起きるか |
|---|---|
| **Paid プランへのアップグレード**（`aws freetier upgrade-account-plan` も同じ） | その瞬間から請求が発生しうる。**戻せない** |
| **AWS Organizations に入る** | 残っているクレジットがすぐ消える（[FAQ](https://aws.amazon.com/free/faqs/)） |

この2つは、段階5で Claude Code の deny（禁止リスト）に入れる（[deploy-plan.md 6章](./deploy-plan.md#6-claude-code-側の安全策)）。

## ステップ4 予算アラートを作る（Claude が行う）

**使った金額が決めた額を超えたら、メールが届く**ようにする。ステップ3が `PAID` か旧アカウントだった場合は必須。

Claude が実行する（本人は**受け取るメールアドレスを伝えるだけ**）。形は次のとおり。

```powershell
aws budgets create-budget --profile taskmanagement `
  --account-id <ステップ2の12桁> `
  --budget file://budget.json `
  --notifications-with-subscribers file://notifications.json
```

`budget.json`（月 $1 を上限とする）

```json
{
  "BudgetName": "taskmanagement-monthly",
  "BudgetLimit": { "Amount": "1", "Unit": "USD" },
  "BudgetType": "COST",
  "TimeUnit": "MONTHLY"
}
```

`notifications.json`（実際の金額が上限の 100% を超えたらメール）

```json
[
  {
    "Notification": {
      "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 100,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [
      { "SubscriptionType": "EMAIL", "Address": "<受け取るメールアドレス>" }
    ]
  }
]
```

出典：[aws budgets create-budget（公式リファレンス）](https://docs.aws.amazon.com/cli/latest/reference/budgets/create-budget.html)。JSON の形はリファレンスの例から、絞り込み条件（タグ）を外したもの。

**分かっていないこと（実行時に確かめる）**
- **Free プランでこの予算が鳴るか。** 予算は既定で「クレジットを差し引いた後の金額」を数えるとされ、Free プランでは請求額が0のままなので、鳴らない可能性が高い。Free プランの守りは、ステップ3の**残りクレジットを見ること**の方になる
- 予算そのものに料金がかかるか。料金ページが取得できなかった（2026-12-13）。作る前に確かめる

**判断基準**：作成後に AWS から「確認」のメールが届くことがある。届いたら、そのリンクを押すまで通知は来ない。

## 長期のアクセスキーを作らない理由

検索すると「IAM ユーザーのアクセスキーを作って `aws configure` に貼る」手順が多く出てくる。**この手順書では使わない。**

| | アクセスキー | `aws login` |
|---|---|---|
| 期限 | **無い**（自分で無効にするまで使える） | 最長12時間 |
| 保存場所 | `%USERPROFILE%\.aws\credentials` に秘密の文字列がそのまま | 期限つきの鍵が自動で入れ替わる |
| 漏れたとき | 気づくまで使われ続ける | 時間で切れる |

AWS 自身が、手元での開発には `aws login`（コンソールの認証情報）を推奨している（[AWS SDKs and Tools リファレンス](https://docs.aws.amazon.com/sdkref/latest/guide/access-login.html)）。

### 第17回の講義との関係

講義はアクセスキーを作って `aws configure` に貼る方法で進める。講義の中でアクセスキーの作成画面に「推奨された代替案」と出て、講師はそれを飛ばしている。**その代替案が `aws login` のこと。** この手順書は代替案の側を選んでいる。

講義で Claude に渡す指示文をそのまま使うときは、**プロファイル名に注意する。** 講義は `aws configure` の既定（名前の無い default プロファイル）を前提にしている。この手順書は `taskmanagement` という名前付きのプロファイルを使う。次のどちらかをする。

- 指示文に「プロファイルは `taskmanagement` を使って」と書き足す
- Claude に `$env:AWS_PROFILE = "taskmanagement"` を設定させてから進める

**例外**：GitHub Actions のような「人がいない場所」から自動で動かす場合は `aws login` が使えない。今回はやらないので扱わない。
