# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
- STEP 4 の `cloudfront_distribution_id`：E3BMZVKJNOZ4UR
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-07T04:25:13.556000+00:00 2026/12/07/[$LATEST]b8c661ae625c47f19e47afd533c6703d Using model: us.amazon.nova-lite-v1:0
2026-12-07T04:25:14.884000+00:00 2026/12/07/[$LATEST]b8c661ae625c47f19e47afd533c6703d Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎は、ある日お年寄りの夫婦に拾われ、桃太郎と名付けられて育てられた。大人になった桃太郎は、悪い鬼たちが村を襲っていることを聞き、一人で鬼ヶ島に鬼退治に行くことを決意した。桃太郎は、犬・猿・雉の助けを借りて鬼たちを退治し、宝物とともに村に戻った。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 100, "totalTokens": 111, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T04:25:14.896000+00:00 2026/12/07/[$LATEST]b8c661ae625c47f19e47afd533c6703d REPORT RequestId: 8ae7d9a4-fe68-436d-87b3-a731390c8a56    Duration: 3274.41 ms    Billed Duration: 3658 msMemory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 383.23 ms

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：Terraform でチャットアプリを AWS にデプロイし、ログインと回答生成を確認した。未認証の API 呼び出しが HTTP/2 401 で拒否されることと、CloudWatch Logs に処理結果が記録されることを確認した。
- 基礎の記録：
  - 動作：ログイン後に質問を送り、回答が返ることを確認した。2026年12月7日13時25分（日本時間）頃のログでは、モデルは us.amazon.nova-lite-v1:0、入力は11トークン、出力は100トークンだった。Lambda の実行時間は3274.41ms、設定メモリは128MB、最大使用量は90MBだった。Init Duration は383.23msで、コールドスタートを含む。
  - 公開範囲：CloudFront が画面を配信し、allowed_emails に登録した利用者が Cognito でログインして利用する。自己サインアップは無効である。未認証で API を呼び出すと HTTP/2 401 が返ることを確認した。
  - 構成：CloudFront が画面配信、S3 が画面ファイル保存、Cognito が認証、API Gateway が API の入口と認証トークンの検証、Lambda がアプリ処理、Bedrock が回答生成、CloudWatch Logs がログ記録を担当する。Terraform の state は別の S3 バケットに保存する。
  - 月額試算：月の質問数を100人×1日10回×20日＝20,000回と仮定する。今回の入力11トークン・出力100トークンを各回の使用量と仮定し、入力100万トークン当たり0.06 USD、出力100万トークン当たり0.24 USDで計算すると、20,000×（11×0.06＋100×0.24）÷1,000,000＝0.4932 USD/月となる。これは推論のみの概算で、無料利用枠適用前の金額である。その他の AWS サービスの料金は別途必要となる。会話履歴や回答の長さが増えると、トークン数と料金も増える。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPT を手順の確認、エラーの原因整理、回答文の整理、費用計算に使用した。コマンドの実行、ログイン、回答の確認、未認証 API の401、ログの取得は自分で行った。
- 気づき・疑問：画面が開くことだけでなく、認証、API、回答、ログを分けて確認することが重要だと学んだ。また、Codespaces を停止しても AWS のリソースは残るため、作業後の片付けも必要だと理解した。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：terraform.tfvars の model_id を Nova Lite から Nova Micro に変更した。同じ質問に対する回答内容と実行時間の違いを確認するためである。
- plan の差分（最後の行と、変わるリソース）：
     Plan: 0 to add, 1 to change, 0 to destroy.

     Changes to Outputs:
     ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
- 変更の前後の結果（同じ質問での違い）：入力は両方11トークンだった。出力は100から54トークンに減り、実行時間は3274.41msから2997.03msになった。一方、Micro の回答には仲間の動物の重複・欠落があり、内容の正確性に問題が見られた。各1回の測定で両方ともコールドスタートを含むため、速度の一般的な優劣は判断できない。
- 戻し方と、戻した結果：terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に戻し、plan を確認して apply した。再度質問し、ログの Using model が Nova Lite に戻ったことと、回答が返ることを確認した。入力は11トークン、出力は53トークン、実行時間は2771.01msだった。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-305120534861-us-east-1 を削除しました。
