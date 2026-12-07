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
- STEP 4 の `cloudfront_distribution_id`：E1KCZU29HCCIQQ
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T05:36:01.746000+00:00 2026/12/07/[$LATEST]b53d5f8f9f9e4d56b820864f751f396b Using model: us.amazon.nova-lite-v1:0
2026-12-07T05:36:02.466000+00:00 2026/12/07/[$LATEST]b53d5f8f9f9e4d56b820864f751f396b Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがあれば、遠慮なく教えてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 29, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T05:36:02.486000+00:00 2026/12/07/[$LATEST]b53d5f8f9f9e4d56b820864f751f396b REPORT RequestId: b18a511e-db59-49ea-8569-238c6f535d68 Duration: 2515.02 ms    Billed Duration: 2863 ms     Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 346.98 ms
```

- 気づき・疑問：planの"36 to add"とapplyの"36 added"が一致しており、変更や削除がないことを適用前に確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  - 演習のSTEP 1〜5を行い、plan を読んでから apply して初回デプロイを完了した。
  - ブラウザからログインして実際にチャットボットを使用し、Lambdaのログで使ったモデル・トークン数・実行時間を確かめた。
  - 実装以降には進まず、片付けを行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：
    - 時刻：2026-12-07T05:36:01Z（UTC）
    - 使ったモデル：us.amazon.nova-lite-v1:0
    - トークン数：入力 2、出力 29
    - 実行時間：Duration 2515.02 ms、Billed Duration 2863 ms、Init Duration 346.98 ms
  - 公開範囲：
    - 画面のURL：URLを知っていれば誰でも開けるが、表示されるのはログイン画面だけであり、ログインしないとチャットは使えない。
    - API：Cognitoでログインした利用者のトークンがあるときだけ使える。トークンなしではAPI Gatewayのオーソライザーが"401"を返し、Lambdaは呼ばれない。
    - サインアップ：Terraform で登録した`allowed_emails`のアドレスだけが使える。
  - 構成（`terraform state list`で確認）：
    - 画面の配信（CDN）：aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website
    - 画面ファイルの保存：aws_s3_bucket.website、aws_s3_bucket_policy.website、aws_s3_bucket_public_access_block.website、aws_s3_bucket_cors_configuration.website、aws_s3_object.index_html、aws_s3_object.config_js、aws_s3_object.frontend
    - 利用者の認証：aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]
    - API の入口：aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_authorizer.cognito、aws_api_gateway_method、aws_api_gateway_integration、aws_api_gateway_method_response・integration_response、aws_api_gateway_gateway_response.cors、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod
    - アプリの処理：aws_lambda_function.chat、aws_lambda_permission.api_gateway、aws_iam_role.chat_lambda、aws_iam_role_policy_attachment.chat_lambda_basic
    - 回答の生成：aws_iam_role_policy.chat_lambda_bedrock、Lambdaの環境変数 MODEL_ID
    - ログ：aws_cloudwatch_log_group.chat_lambda
  - 月額試算：
    - 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回
    - トークン数（ログの実測値）：入力 2、出力 29
    - 単価：Nova Liteは入力 $0.06、出力 $0.24（100 万トークンあたり）
    - ログの実測値をもとにした場合の月額：20,000 ×（2 × 0.06 ＋ 29 × 0.24）÷ 1,000,000 ≈ $0.14／月
    - 実際の利用に近い仮定（会話履歴を含めて入力 500、出力 200）の場合の月額：20,000 ×（500 × 0.06 ＋ 200 × 0.24）÷ 1,000,000 = $1.56／月
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AIツールを使った箇所：コマンドの出力の読み方の確認
  - 自分で確かめた範囲：すべてのコマンドを自分で実行し、ブラウザでのログインと質問も自分で行った。単価はBedrockの料金ページで確認した。
- 気づき・疑問：「こんにちは」だけの質問では入力が2トークンしかなく、推論の料金はほぼ0だった。費用を左右するのは質問数よりも、会話履歴で増える入力トークンの方ではないかと考えた。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
