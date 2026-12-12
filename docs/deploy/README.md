# AWS へのデプロイ — 地図

TaskManagement を AWS 上で動かすための手順書。**マネジメントコンソール（ブラウザの管理画面）を手で触るのではなく、AWS CLI と Terraform を Claude が実行する形**で進める。条件は**無料の範囲**。

| 版 | 日付 | 内容 |
|---|---|---|
| 1.0 | 2026-12-13 | 初版（手順書のみ。デプロイは未実施） |

## まずこれ1つ

[account-setup.md の「ステップ0」](./account-setup.md#ステップ0-道具を2つ入れる)で、**AWS CLI と Terraform をインストールする**。コマンドは2行で、それ以外の手順はまだ読まなくてよい。

## 全体の段階と、今どこか

| 段階 | やること | 手を動かす人 | 手順の場所 | 状態 |
|---|---|---|---|---|
| 0 | AWS CLI と Terraform を入れる | **本人** | [account-setup.md ステップ0](./account-setup.md#ステップ0-道具を2つ入れる) | ⬜ |
| 1 | ブラウザでしかできない設定（MFA・作業用ユーザー） | **本人** | [ステップ1](./account-setup.md#ステップ1-ブラウザでしかできない3つ) | ⬜ |
| 2 | `aws login` で CLI にログインする | **本人**（ブラウザでの承認が要る） | [ステップ2](./account-setup.md#ステップ2-aws-login-で-cli-にログインする) | ⬜ |
| 3 | **アカウントの種類を確かめる**（請求が来るかどうかがここで分かる） | 本人（コマンド1行） | [ステップ3](./account-setup.md#ステップ3-アカウントの種類を確かめる) | ⬜ |
| 4 | 予算アラートを作る（使いすぎたらメールが来る） | Claude | [ステップ4](./account-setup.md#ステップ4-予算アラートを作るclaude-が行う) | ⬜ |
| 5 | Dockerfile と Terraform のコードを書く | Claude | [deploy-plan.md 2・5章](./deploy-plan.md#2-構成) | ⬜ |
| 6 | `terraform plan` を一緒に読み、`terraform apply` で作り、ブラウザで開く | Claude（**本人は plan の1行と画面を見て判断**） | [7章](./deploy-plan.md#7-実行の順番と本人が読む1行) | ⬜ |
| 7 | 片付け（`terraform destroy`）を一度やってみる | Claude | [8章](./deploy-plan.md#8-片付け) | ⬜ |

**段階0〜3は本人にしかできない。** パスワード・MFA（スマホの認証アプリ）・ブラウザでの承認は、Claude が代わりに操作できない。ここを越えれば、残りはほぼ Claude が CLI で進める。

## 文書の分け方

| ファイル | 読むタイミング | 中身 |
|---|---|---|
| [concepts.md](./concepts.md) | いつでも（先に読まなくても進められる） | AWS・IaC・Terraform とは何か。**このアプリの手元の何に当たるか**で説明する |
| [account-setup.md](./account-setup.md) | 段階0〜4 | インストール・認証・アカウントの種類の確認・予算アラート |
| [deploy-plan.md](./deploy-plan.md) | 段階5〜7 | AWS 上の構成・料金の目安・Terraform で作るもの・片付け方。**次のセッションで実物に合わせて確定する下書き** |

## 決めたこと（2026-12-13）

| 項目 | 決定 | 理由 |
|---|---|---|
| 操作の方法 | AWS CLI ＋ Terraform（コンソールは最初の設定だけ） | 何を作ったかが文字で残り、同じものを作り直せて、消し忘れない（[concepts.md 3章](./concepts.md#3-iacinfrastructure-as-code)） |
| 公開範囲 | **自宅の IP アドレスからだけ**開く | このアプリにはログインが無く、URL を知った人なら誰でもタスクを消せる。誰でも見られる形にするのは後回し（[deploy-plan.md 4章](./deploy-plan.md#4-公開範囲自宅の-ip-だけ)） |
| 構成 | EC2 1台に nginx・Spring Boot・PostgreSQL を並べる | 無料の範囲（クレジット）に収まる最小の形（[deploy-plan.md 2章](./deploy-plan.md#2-構成)） |
| 今回の範囲 | 手順書まで | 本人にしかできない手順が先頭に固まっているため |
