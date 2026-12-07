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

    - `terraform state list` で、`data.` を除いたリソースが 36 個あり、apply の `36 added` と一致することを確認した。
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1DCIF9WU0Y4BN
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T08:15:38.051000+00:00 2026/12/07/[$LATEST]f645c07b8bca4b2c950a35a3ab55ed86 Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:15:38.989000+00:00 2026/12/07/[$LATEST]f645c07b8bca4b2c950a35a3ab55ed86 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！おっしゃる通り、今日は雨ですね。雨は涼しくて落ち着いた雰囲気を醸し出しますね。傘を差して外出する時は気をつけてください。何かお手伝いできることはありますか？例えば、おすすめの雨の日の過ごし方などについて話すのも良いかもしれませんよ。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 79, "totalTokens": 85, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:15:38.992000+00:00 2026/12/07/[$LATEST]f645c07b8bca4b2c950a35a3ab55ed86 REPORT RequestId: e542ffbc-4193-485f-bdbe-dd6bb91cdbd5    Duration: 2784.25 ms    Billed Duration: 3150 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 365.10 ms
```

- 気づき・疑問：
  - 途中で SSO のログインの期限が切れ、apply で `No valid credential sources found` が出た。`aws sso login` でログインし直すと、保存した計画（day7.tfplan）のまま apply できた。計画とログインは別のもので、計画を作り直す必要はなかった。
  - plan で `sts:AssumeRole` が 2 回出た。1 つは Lambda がロールを使うための許可、もう 1 つは共有の Bedrock のロールを借りるための許可で、役割が違う。
  - ブラウザでログインしたままでも、`curl` はトークンを持たないので 401 になった。認証は API Gateway（Cognito）で止まり、Lambda は呼ばれない。
  - STEP 1 で自分のアカウントの Bedrock が応答したので、共有の Bedrock への切り替えは必要なかったと考えられる。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い、基礎の 4 項目（動作・公開範囲・構成・月額試算）を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-07 08:15:38（UTC。日本時間 17:15:38）に「こんにちは、今日は雨ですね」と質問した。使ったモデルは `us.amazon.nova-lite-v1:0`。トークン数は入力 6・出力 79（合計 85）、`stopReason` は `end_turn`。Lambda の実行時間は 2784.25 ms（課金は 3150 ms）、メモリは 128 MB 中 90 MB を使用。最初の呼び出しなので、起動の時間（Init Duration 365.10 ms）がかかっている。
  - **公開範囲**：画面の URL（CloudFront）は、URL を知っていれば誰でも開ける。ただし、ログインできるのは `allowed_emails` に書いたアドレスだけ。画面に Create Account のタブはなく、ほかの人はサインアップできない。API は Cognito のトークンが必要で、ログインせずに呼ぶと 401 になる。ログインしないと、質問を送ること（Lambda と Bedrock の呼び出し）はできない。
  - **構成**：

    | 役割 | リソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`（と、その `_policy`・`_public_access_block`・`_cors_configuration`）、`aws_s3_object.frontend`・`index_html`・`config_js` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`_resource.chat`、`_method.chat_post`、`_authorizer.cognito`、`_integration.chat_post`、`_deployment.chatbot`、`_stage.prod`（ほかに CORS 用の `options` 系と `_gateway_response.cors`） |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（呼び出す権限）と、Lambda の環境変数 `MODEL_ID`。Bedrock 自体はリソースとしては作らず、すでにあるサービスを呼び出している |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - **月額試算**：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 1 か月 20,000 回。1 回あたりのトークン数は、STEP 5 のログの値（入力 6・出力 79）を使う。
    - 単価：Nova Lite は入力 100 万トークンあたり 0.06 ドル、出力 100 万トークンあたり 0.24 ドル（Amazon Bedrock の料金ページで確認）。

    - 単価：Nova Lite は入力 100 万トークンあたり 0.06 ドル、出力 100 万トークンあたり 0.24 ドル（Amazon Bedrock の料金ページの「地理的クロスリージョン推論およびリージョン内」、米国東部（バージニア北部）、Standard Tier で確認。
    - 1 回あたりの単価：6 × 0.06 / 1,000,000 ＋ 79 × 0.24 / 1,000,000 = 0.00000036 ＋ 0.00001896 = 0.00001932 ドル

    - 推論の月額：20,000 × 0.00001932 = 約 0.39 ドル
    - 推論以外（Lambda・API Gateway・CloudFront・S3・CloudWatch Logs）にも利用量に応じた料金がかかる。無料利用枠の条件は別に確かめる必要がある。

- AI ツールを使った箇所と、自分で確かめた範囲：Claude に、手順の意味、エラーの原因（SSO の期限切れ）、plan の読み方、構成の対応表と月額試算の計算を聞いた。コマンドの実行と、plan・apply・画面での回答・401・ログ・料金ページの単価の確認は、自分で行った。

- 気づき・疑問：
  - 月額試算では、短い 1 回の質問の値を使ったので、入力が 6 トークンしかない。会話を続けると、それまでの会話も毎回入力に含まれるので、実際には入力が増えていくはず。だが仮に 1 回あたり入力 500・出力 300 トークンとしても、月額は約 2 ドルで、推論の費用は小さい。それよりも、ほかのサービスの料金と無料利用枠の条件を確かめるほうが大事だと感じた。
  - 「回答の生成」は Bedrock の役割だが、Terraform で作るのは呼び出す権限とモデル ID だけで、Bedrock そのものは作らない。自分で作るリソースと、すでにあるサービスを使う部分の境目が、plan を読むとよく分かった。

  - 料金ページは、うっかり東京リージョンの料金を表示してしまったところ、Nova Lite は入力 0.072 ドル・出力 0.288 ドルだった。アプリを作ったのは米国東部（バージニア北部）で、そちらで表示すると入力 0.06 ドル・出力 0.24 ドルとなり、東京は約 1.2 倍だった。料金を調べるときは、リージョンを合わせて確認する必要がある。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました