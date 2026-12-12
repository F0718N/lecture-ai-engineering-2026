# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3E3BW7TVFPAWF
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-12T11:57:42.556000+00:00 2026/12/12/[$LATEST]7555b788e76c4ff49e9784d1d2dff417 Using model: us.amazon.nova-lite-v1:0
2026-12-12T11:57:43.427000+00:00 2026/12/12/[$LATEST]7555b788e76c4ff49e9784d1d2dff417 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、インターネットを通じて共有リソース、ソフトウェア、データストレージなどを提供するサービスのことを指します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 30, "totalTokens": 43, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T11:57:43.437000+00:00 2026/12/12/[$LATEST]7555b788e76c4ff49e9784d1d2dff417 REPORT RequestId: e96bad18-ad74-4e87-a6ca-821680d5e47d        Duration: 2599.79 ms        Billed Duration: 2938 ms        Memory Size: 128 MBMax Memory Used: 90 MB   Init Duration: 338.15 ms
```

- 気づき・疑問：plan の段階で、作られるリソースが「作成 36・変更 0・削除 0」で、Lambda に許可される操作が Bedrock の呼び出しと共有ロールの引き受けだけであることを確かめてから apply した。ログインしないで API を呼ぶと、API Gateway が 401 を返し、Lambda は呼ばれなかった。1 回の質問は入力 13・出力 30 トークンで、実行時間は約 2.6 秒だった。そのうち約 0.34 秒は初回の起動（コールドスタート）の時間だった。CloudFront の作成に最も時間がかかった（数分）。

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 で、Terraform でチャットアプリを自分の AWS アカウントにデプロイした。公開 URL でログインし、質問への回答が返ることを確かめた。ログインしないで API を呼ぶと 401 になること、Lambda のログ、作られたリソースの一覧（`terraform state list`）も確かめ、推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**動作**
- 2026-12-12 11:57（UTC）に画面から「クラウドとは何か、一文で教えて」と質問し、回答が返った
- 使ったモデル：`us.amazon.nova-lite-v1:0`（自分のアカウントの Bedrock。共有の Bedrock への切り替えは起きなかった）
- トークン数：入力 13、出力 30（合計 43）。`stopReason` は `end_turn` で、回答は途中で切れていない
- 実行時間：Duration 2,599.79 ms（うち初回起動の Init Duration 338.15 ms）。メモリは 128 MB 中 90 MB を使用

**公開範囲**
- 画面の URL（CloudFront）：URL を知っていれば誰でも画面を開けるが、ログインしないとチャットは使えない
- API（API Gateway）：Cognito のトークンがない要求には、API Gateway が 401 を返す。Lambda は呼ばれないので、Bedrock の料金もかからない
- サインアップ：画面からはできない。`allowed_emails` に書いた 1 つのアドレスだけが、仮パスワードでログインできる
- Bedrock を呼ぶ権限は Lambda の実行ロールだけが持ち、ブラウザには鍵を渡していない。画面の URL は人に教えていない

**構成**（`terraform state list` で確かめた 36 個のリソース）

| 役割 | 主なリソース |
|---|---|
| 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`（公開ブロック・バケットポリシー・CORS）、`aws_s3_object.frontend[...]`、`aws_s3_object.index_html`、`aws_s3_object.config_js` |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_stage.prod` ほか |
| アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
| 回答の生成（Bedrock の権限） | `aws_iam_role_policy.chat_lambda_bedrock` |
| ログ | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |

**月額試算（推論）**
- 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。1 回あたりの入力・出力のトークン数は、今回のログと同じ 13・30 とする
- 単価（Amazon Nova Lite、100 万トークンあたり）：入力 $0.06、出力 $0.24（講義資料の値。Bedrock の料金ページでも確かめる）
- 入力：20,000 × 13 = 260,000 トークン → 0.26 × $0.06 = $0.0156
- 出力：20,000 × 30 = 600,000 トークン → 0.6 × $0.24 = $0.144
- 推論の月額：約 $0.16
- 会話を続けると、それまでの会話も入力に含まれるため、入力のトークン数は増える。講義の例（入力 2,000・出力 500 トークン／回）で計算すると約 $4.80／月で、今回の質問は短いので実際より小さく見積もっている可能性がある
- このほかに Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金がかかる（無料利用枠を引く前の金額で計算する必要がある。無料利用枠の条件は別に確かめる）

- AI ツールを使った箇所と、自分で確かめた範囲：手順の解説、plan から Lambda のブロックだけを取り出すコマンド（`awk`）、answer.md の文章の下書きに AI（Claude）を使った。コマンドはすべて自分で実行し、`aws sts get-caller-identity` のアカウント ID が配布されたものと一致すること、plan の件数（36 to add）と Bedrock の権限、画面でのログインと回答、`curl` の 401、ログの内容、`terraform state list` の一覧は、自分の目で確かめた。
- 気づき・疑問：画面（CloudFront）は誰でも開けるが、実際に機能を使える範囲は API Gateway の認証で絞られていた。「URL を知っていること」と「使ってよいこと」が別だと理解できた。推論の料金は思ったより小さかったが、会話の履歴が増えると入力のトークン数が増えていくので、利用量の上限や予算の通知が必要だと感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。より安く軽いモデルにしたとき、回答の質・長さ・応答時間・料金がどう変わるかを確かめるため。コードは変えず、設定値の 1 か所だけを変えた。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` だけで、`update in-place`（その場で更新）だった。環境変数の `MODEL_ID` だけが変わり、削除・置き換えはなかった。

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

- 変更の前後の結果（同じ質問での違い）：同じ質問「クラウドとは何か、一文で教えて」で比べた。

| | 変更前：Nova Lite | 変更後：Nova Micro |
|---|---|---|
| 回答 | 一文で簡潔（共有リソース・ソフトウェア・データストレージを提供するサービス） | 長めの一文（オンプレミスとの対比、データの保存・処理まで説明） |
| 入力トークン | 13 | 13 |
| 出力トークン | 30 | 53 |
| stopReason | end_turn | end_turn |
| 実行時間 | 2,599.79 ms（Init 338.15 ms を含む） | 2,621.21 ms（Init 347.12 ms を含む） |

  apply の結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` で、変更後のログに `Using model: us.amazon.nova-micro-v1:0` と出たことから、公開版に反映されたことを確かめた。応答時間はほぼ同じだった（どちらも設定の変更後の最初の呼び出しで、コールドスタートを含む）。Micro は単価の安いモデルだが、今回は回答が長くなって出力トークンが約 1.8 倍になった。Micro の単価が入力 $0.035・出力 $0.14（100 万トークンあたり、料金ページで要確認）だとすると、1 回あたりの推論の料金は Lite とほぼ同じになる。モデルの単価だけでなく、出力の長さも料金に影響することがわかった。1 回の比較なので、回答の長さの違いは偶然の可能性もある。

- 戻し方と、戻した結果：`terraform.tfvars` は Git で管理していないので、`git restore` は使えない。`model_id` の行を手で `us.amazon.nova-lite-v1:0` に書き直し、`terraform plan -out=day7.tfplan` で `MODEL_ID` が `nova-micro` から `nova-lite` に戻るだけ（`Plan: 0 to add, 1 to change, 0 to destroy.`）であることを確かめてから、`terraform apply day7.tfplan` で適用した。画面から質問し、ログの最後の行が `Using model: us.amazon.nova-lite-v1:0` になったことで、元に戻ったことを確かめた。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除した（最後の行は記録し忘れた。`aws s3 ls` でバケットが残っていないことを確かめた）