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
- STEP 4 の `cloudfront_distribution_id`："E2XOOBVPOIY32I"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
 Using model: us.amazon.nova-lite-v1:0
2026-12-04T14:05:57.216000+00:00 2026/12/04/[$LATEST]34ebc8746d1a42aaae6b95a5fcde9509 Bedrock response: {"output": {"message": {"content": [{"text": "\"あたま\" (atama) is the Japanese word for \"head.\" It can refer to the physical head on a person's body, but it can also be used in various idiomatic expressions. For example:\n\n- 頭が痛い (atama ga itai): \"My head hurts\" (literally \"head is painful\").\n- 頭がいい (atama ga ii): \"To be smart\" (literally \"head is good\").\n- 頭を使う (atama o tsukau): \"To use one's head\" (i.e., to think hard or use intelligence).\n\nIf you have any specific questions or need further information about the word or its usage, feel free to ask!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 127, "outputTokens": 148, "totalTokens": 275, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T14:05:57.218000+00:00 2026/12/04/[$LATEST]34ebc8746d1a42aaae6b95a5fcde9509 REPORT RequestId: 52107427-6b68-44cc-94fb-255da8c416d6Duration: 1502.13 ms     Billed Duration: 1503 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：「質問内容：あたま」では inputTokens: 127、outputTokens: 148 だったが、質問や回答のボリュームが変わると usage や REPORT の Duration も変化する。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 
- やったこと：実装ではtempartureを変更して出力の内容の変化を確認した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：使用モデル us.amazon.nova-lite-v1:0。ログで確認した例として、「あたま」送信時は inputTokens: 127、outputTokens: 148（totalTokens: 275）、Lambda Duration 約3267.84 ms、Billed Duration 約3537 ms、Max Memory Used 90 MB（メモリ割当 128 MB）。会話履歴が重なると入力トークンが増える。

公開範囲：フロントエンドは CloudFront URL経由で配信され、API（API Gateway）は Cognito 認証なしでは HTTP/2 401 を返す。画面に Create Account（サインアップ）はなく、allowed_emails に登録された許可ユーザーのみログイン可能。

構成：フロントエンド配信（S3・CloudFront）、認証（Cognito User Pool / Client / User）、チャット API（API Gateway HTTP API + Lambda chat + IAM ロール/ポリシー）、ログ（CloudWatch Logs）などのリソースで構成。terraform state list で一覧を確認できる。

月額試算：モデル us.amazon.nova-lite-v1:0（米国東部バージニア北部基準で入力 $0.06 / 1Mトークン、出力 $0.24 / 1Mトークン） を前提に、月間質問数と1回あたり入出力トークン数から算出（例は下の計算を参照）。

- AI ツールを使った箇所と、自分で確かめた範囲：実装は自分で確かめた。基礎はAIツールに頼った
- 気づき・疑問：AIの温度感は数値で管理しているのだとわかった。淡白な返しや事務的な回答にも設定の所以があるのだと気づいた

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：index.py　  "temperature": 1.0,
理由：変更前は淡白な回答に見えたので
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.`aws_lambda_function.chat`（`source_code_hash`・`environment` など）
- 変更の前後の結果（同じ質問での違い）：
変更前（temperature: 0.7）：比較的コンパクトで要点中心の解説（例：単語の意味と代表的な表現を数点挙げる形）。
変更後（temperature: 1.0）：見出し（### 頭の基本的な意味、### 比喩的表現、### その他の用途）や例文を丁寧に展開した構成になり、出力が増えています。
- 戻し方と、戻した結果：手修正し、git diffで差分を確認した後デプロイ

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-XXXX-east-1 を削除しました。
