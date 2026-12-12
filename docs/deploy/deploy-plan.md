# デプロイの段取り（段階5〜7）

**この文書は下書き。** コードはまだ1行も書いていない。段階5（Dockerfile と Terraform を書く）で実物に合わせて書き直す。ここに書いてあるのは**方針と、そう決めた理由**。

## 1. 前提（コードベースから分かっていること）

| 事実 | 出どころ | AWS に持っていくと何が起きるか |
|---|---|---|
| フロントは `/api/tasks` を**相対パス**で呼び、開発中は Vite の proxy が 8080 へ中継している | `frontend/src/api.ts`、`frontend/vite.config.ts` | 本番でも「画面と API を同じ入口から配る」形にすれば、**CORS の設定を足さずに済む** |
| バックエンドに CORS 設定は無い（意図的に却下） | [tech-stack.md 8章](../tech-stack.md) | 同上。却下の理由（要件「API は同一オリジンからのリクエストのみ」）はそのまま守れる |
| DB のパスワードは `application.properties` と `compose.yaml` に平文 | [tech-stack.md 6章](../tech-stack.md) 「外部に公開する段階になったら、この判断は無効になる」 | **今回がその段階。** 環境変数に移す。Spring Boot は `SPRING_DATASOURCE_PASSWORD` などの環境変数で設定を上書きできるので、**Java のコードは変えなくてよい** |
| `ddl-auto=update` | tech-stack.md 6章「この設定は本番環境では使わない」 | **今回は直さない**（10章の既知のズレ） |
| ログイン機能が無い | [requirements.md 6章](../requirements.md) | 4章の公開範囲を決める理由になった |

## 2. 構成

**EC2 1台（東京リージョン、`t3.micro`）の中で、Docker Compose を使って3つ並べる。**

```
自宅のブラウザ
    │  HTTP（ポート 80）  ※自宅の IP 以外はセキュリティグループで弾く
    ▼
┌─────────── EC2 t3.micro（Amazon Linux 2023） ───────────┐
│  nginx    … 画面（npm run build の出力 dist/）を配る。     │
│             /api で始まる要求だけ backend へ中継する        │
│      │                                                    │
│      ▼                                                    │
│  backend  … Spring Boot（bootJar で作った jar）            │
│      │                                                    │
│      ▼                                                    │
│  db       … PostgreSQL 18（今の compose.yaml と同じイメージ）│
└──────────────────────────────────────────────────────────┘
```

### なぜこの形か

| 決めたこと | 理由 |
|---|---|
| **1台にまとめる** | 無料の範囲（Free プランなら最低 $100 のクレジット）で6か月もたせるため。3章の目安で月 $15 前後 |
| **nginx で中継する** | 第11回に決めた「CORS は足さず、同じ入口で中継する」を本番に持ち込める。**nginx は Vite の proxy の本番版**。開発中は Vite が `/api` を 8080 へ渡し、本番では nginx が同じことをする |
| **DB は EC2 の中の Docker**（RDS を使わない） | RDS（AWS が管理してくれるデータベース）を足すと月の料金がおよそ倍になり、$100 を超える。手元と同じ `postgres:18` なので、第09回の知見（マウント先は `/var/lib/postgresql`）がそのまま使える |
| **SSH を開けない**。中に入るときは SSM Session Manager | 鍵ファイル（`.pem`）の管理が要らず、ポート22を開けなくてよい。開けるのは80だけ |
| **コードは EC2 が GitHub から取ってくる** | リポジトリは Public なので、EC2 の起動時スクリプト（user_data）で `git clone` → `docker compose up --build` できる。手元からファイルを送る仕組みが要らない |
| **スワップ（メモリの不足分をディスクで補う領域）を 2GB 作る** | t3.micro のメモリは 1GB。EC2 の上で Gradle のビルドを走らせると足りなくなる可能性が高い |
| **DB のパスワードは Terraform に作らせる** | `random_password` でランダムな文字列を作り、EC2 上の `.env` に書く。人が考えなくてよく、Git にも載らない |

### 段階5で新しく作るファイル（予定）

| ファイル | 中身 |
|---|---|
| `backend/Dockerfile` | Java 25 で `bootJar` を作り、実行用の小さいイメージに入れる |
| `frontend/Dockerfile` | `npm run build` して、出てきた `dist/` を nginx に入れる |
| `frontend/nginx.conf` | `/api` だけ backend へ中継する設定 |
| 本番用の compose ファイル | nginx・backend・db の3つ。名前は実装時に決める |
| `infra/*.tf` | Terraform（5章） |
| `.gitignore` に追記 | `.terraform/`、`*.tfstate*`、`*.tfvars`、`.env` |

**今の `compose.yaml` と `gradlew bootRun` / `npm run dev` の開発手順は変えない。** 本番用は別に足す。

## 3. 料金の目安

**金額は目安。** AWS の料金ページは表がブラウザで組み立てられる作りで、2026-12-13 に数字を取り出せなかった。**段階6の前に、Claude が `aws pricing get-products` で東京の実際の単価を確かめてから apply する。**

| もの | 単価 | 1か月（約730時間） | 出どころ |
|---|---|---|---|
| EC2 `t3.micro`（東京） | 約 $0.014／時 | 約 $10 | 目安（要確認） |
| パブリック IPv4 アドレス 1個 | $0.005／時 | 約 $3.6 | [AWS 公式（2024-02 の発表）](https://aws.amazon.com/about-aws/whats-new/2024/02/aws-free-tier-750-hours-free-public-ipv4-addresses/) |
| ディスク（EBS gp3、8〜20GB） | 1GB あたり月 $0.1 前後 | $1〜2 | 目安（要確認） |
| VPC・セキュリティグループ・IAM | 無料 | $0 | |
| **合計** | | **約 $15／月 → 6か月で約 $90** | |

アカウントの種類（[account-setup.md ステップ3](./account-setup.md#ステップ3-アカウントの種類を確かめる)）で意味が変わる。

| 種類 | この金額はどこから払われるか |
|---|---|
| Free プラン | **クレジットから引かれる。カードには請求されない。** $100 なら6か月ぎりぎり、$200 なら余裕がある |
| Paid プラン／旧アカウント | クレジットが残っていればそこから、無ければ**カードに請求される** |

**料金を止める方法は `terraform destroy`（8章）。** 見ないあいだは消しておき、見たいときに作り直す運用もできる（作り直しは5〜10分程度の見込み、要確認）。ただし**消すと登録したタスクも消える。**

## 4. 公開範囲：自宅の IP だけ

**このアプリにはログイン機能が無い。** URL を知った人なら誰でも、全部のタスクを見て、書き換えて、消せる。だから最初は、**セキュリティグループで自宅の IP アドレス1つからの接続だけを通す。**

- 自宅の IP アドレスを調べるコマンド

  ```powershell
  curl.exe https://checkip.amazonaws.com
  ```

- Terraform では `allowed_ip = "203.0.113.5/32"` のような**変数1つ**にする。末尾の `/32` は「この1つのアドレスだけ」という意味
- **家庭の回線は、IP アドレスが変わることがある。** 画面が急に開かなくなったら、まず上のコマンドで IP を調べ直し、変わっていたら変数を書き換えて `terraform apply` し直す
- **外出先のスマホからは見られない。** 承知の上の制約

### 要件定義書との関係

[requirements.md 6章](../requirements.md)には「認証を持たないため、ローカル環境でのみ動作させ、インターネットには公開しない」とある。自宅の IP だけに絞るのは「インターネットには公開しない」の趣旨の範囲内だが、「ローカル環境でのみ動作」の文言とはずれる。**文言を合わせるかどうかは、段階5の最初に本人が決める。**

### 将来：誰でも見られる形にするなら（今回はやらない）

- **ログイン機能が先に要る**（requirements.md の拡張候補「ユーザー登録・ログイン」）。無いまま開けると、ボット（インターネット上の IP アドレスを自動で巡回するプログラム）にも見つかる
- 要件定義書 6章の書き換えが要る
- HTTPS も欲しくなる（11章）

## 5. Terraform で作るもの

| # | もの | 役割 |
|---|---|---|
| 1 | VPC | 自分専用のネットワーク |
| 2 | サブネット（パブリック、1つ） | VPC の中の区画。EC2 を置く |
| 3 | インターネットゲートウェイ | VPC とインターネットの出入口 |
| 4 | ルートテーブルと関連付け | 「外向きの通信はゲートウェイへ」という道案内 |
| 5 | セキュリティグループ | 入ってよいのは「自宅 IP から 80 番」だけ。出ていくのは全部可（GitHub と Docker イメージを取りに行くため） |
| 6 | IAM ロールとインスタンスプロファイル | EC2 に「SSM で中に入られてよい」という権限を持たせる |
| 7 | `random_password` | DB のパスワード（AWS 上のものではなく Terraform の中だけで作られる） |
| 8 | EC2 インスタンス | user_data で Docker を入れ、スワップを作り、`git clone` して起動する |

`plan` で出る数は、これらの細かい部品を合わせた数になる（8〜12個の見込み）。

**出力（outputs）**として、apply の最後に**画面の URL**（`http://<パブリック IP>/`）とインスタンス ID を表示させる。

## 6. Claude Code 側の安全策

いまの Claude Code は Bypass permissions（確認なしで実行するモード）で動いている。AWS の操作も確認なしで走る。そこで、**押した瞬間に取り返しのつかないお金の変化が起きる操作だけ**を deny（禁止リスト）に足す。

| deny に足すもの | 理由 |
|---|---|
| `aws freetier upgrade-account-plan *` | Free → Paid の切り替え。**請求が発生しうる状態になり、戻せない** |
| `aws organizations *` | AWS Organizations に入るとクレジットがすぐ消える |

`terraform destroy` は**禁止しない。** 料金を止める手段そのものなので、塞ぐと逆に危ない。

足す場所は `~/.claude/settings.json` と `.claude/settings.json` の両方（Bypass 中は前者が効く。後者はリポジトリ上の記録）。段階5で、本人の了承を取ってから足す。

## 7. 実行の順番と、本人が読む1行

| 順 | Claude が打つコマンド | 本人が読む場所 | 止まる条件 |
|---|---|---|---|
| 1 | `aws sts get-caller-identity` | `Arn` の末尾が `:user/taskmanagement-admin` | `:root` なら止まる |
| 2 | `aws freetier get-account-plan-state` | `accountPlanType` と残りクレジット | クレジットが $90 を下回っていたら、運用（常時起動か、見るときだけか）を先に決める |
| 3 | `terraform init` | `Terraform has been successfully initialized!` | ― |
| 4 | `terraform plan` | `Plan: N to add, 0 to change, 0 to destroy.` | **destroy が0でない**なら止まる |
| 5 | `terraform apply` | 最後に出る URL | ― |
| 6 | （5〜10分待つ。EC2 の中でビルドが走る） | ― | 15分たっても開かなければ、SSM で中に入ってログを見る |
| 7 | 本人がブラウザで URL を開く | サンプル6件のカードが出る | 出なければ一緒に原因を切り分ける |

## 8. 片付け

```powershell
terraform destroy
```

- `Plan: 0 to add, 0 to change, N to destroy.` を確かめてから `yes`
- 消えたことを CLI で確かめる（**Terraform の報告だけを信用しない**。第11回の「Successfully stopped と言ったのに止まっていなかった」と同じ理由）

  ```powershell
  aws ec2 describe-instances --profile taskmanagement --filters "Name=tag:Project,Values=TaskManagement" --query "Reservations[].Instances[].State.Name"
  ```

  `terminated` だけ、または空（`[]`）なら消えている

- **登録したタスクも一緒に消える。** DB は EC2 のディスクの中にあるため

## 9. 捨てた案

| 案 | 捨てた理由 |
|---|---|
| EC2 ＋ RDS（データベースを AWS 管理にする） | 月の料金がおよそ倍。Free プランの $100 で6か月もたない |
| ECS Fargate ＋ ALB（コンテナを AWS に動かしてもらう） | ALB（ロードバランサー）だけで月 $20 前後かかる（目安） |
| S3 ＋ CloudFront ＋ Lambda（サーバーを持たない形） | 画面は載るが、Spring Boot をそのまま載せられない。バックエンドの書き直しになる |
| Lightsail | 月額固定で分かりやすいが、Terraform での扱いが EC2 より情報が少なく、講義で扱う可能性も低い（推測） |
| SSH（ポート22）で入る | 鍵ファイルの管理が増え、門番に穴が1つ増える。SSM で足りる |
| 手元でビルドしてイメージを送る（ECR を使う） | 置き場所（ECR）が1つ増える。1台構成なら EC2 の上でビルドすれば足りる。ビルドがメモリ不足で落ちたら、この案に切り替える |

## 10. 既知のズレ（承知の上で残すもの）

| ズレ | なぜ今回直さないか |
|---|---|
| `ddl-auto=update` を本番でも使う | 直すには Flyway（テーブル定義の変更履歴を管理する道具）が要り、デプロイとは別の話になる。利用者は本人1名 |
| HTTP のまま（HTTPS ではない） | ドメインを持っていない。自宅 IP だけに絞っているので、通信を盗み見られる経路は限られる |
| DB のパスワードが `terraform.tfstate` に残る | Terraform の仕組み上避けられない。state は手元にだけ置き、Git に上げない |
| `destroy` でデータが消える | 消さない運用にすると、DB のバックアップの仕組みが要る。今回は「見るときだけ作る」運用を許す |

## 11. この先の一手（今回はやらない）

- **HTTPS**：CloudFront（AWS の配信サービス）を前に置くと、`https://xxxx.cloudfront.net` の形の URL が無料で手に入る（CloudFront には毎月の無料枠がある）
- **ログイン機能**：誰でも見られる形にするための前提（4章）
- **GitHub Actions からのデプロイ**：今回は手元から Claude が実行する。自動化するなら `aws login` ではなく、GitHub と AWS を直接つなぐ仕組み（OIDC）を使う
