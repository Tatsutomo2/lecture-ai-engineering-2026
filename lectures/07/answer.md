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
- STEP 4 の `cloudfront_distribution_id`：E29TW30XT6G7EI
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-06T03:24:34.612000+00:00 2026/12/06/[$LATEST]e149111ca6d545f3a1a061f4c7ae1d0e Using model: us.amazon.nova-lite-v1:0
2026-12-06T03:24:36.878000+00:00 2026/12/06/[$LATEST]e149111ca6d545f3a1a061f4c7ae1d0e Bedrock response: {"output": {"message": {"content": [{"text": "「クラウド」は、主に「クラウドコンピューティング」を指します。クラウドコンピューティングとは、インターネットを通じて、リモートにあるサーバーやデータセンターで提供される様々なサービスを利用できるシステムや技術のことを指します。\n\nクラウドコンピューティングは、以下の主要なサービスタイプに分類されます：\n\n1. **IaaS（Infrastructure as a Service）**:\n    - 仮想化されたコンピューティングリソース（サーバー、ストレージ、ネットワークなど）を提供。\n    - ユーザーはオペレーティングシステムやアプリケーションをインストール・管理できる。\n\n2. **PaaS（Platform as a Service）**:\n    - 開発プラットフォームや開発環境を提供。\n    - 開発者はプラットフォーム上でアプリケーションを開発・デプロイできる。\n\n3. **SaaS（Software as a Service）**:\n    - アプリケーションソフトウェアをインターネット上で提供。\n    - ユーザーはアプリケーションにアクセスし、使用することができる。\n\nクラウドコンピューティングの主な利点には以下が含まれます：\n\n- **柔軟性と拡張性**: 必要に応じてリソースを増減できる。\n- **コスト削減**: ハードウェアやソフトウェアの初期投資が不要な場合が多い。\n- **高可用性**: データとアプリケーションがクラウド上で利用可能で、ダウンタイムが少なくなる。\n- **自動更新**: 多くのクラウドサービスプロバイダーは、ソフトウェアの更新を自動で行う。\n\nクラウドは、個人ユーザーから大企業まで幅広く利用されており、その用途はデータストレージ、アプリケーションホスティング、バックアップ、開発環境など多岐にわたります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 371, "totalTokens": 379, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:24:36.893000+00:00 2026/12/06/[$LATEST]e149111ca6d545f3a1a061f4c7ae1d0e REPORT RequestId: 0a555005-063c-4eb3-9f4b-610c36e3c06c    Duration: 4064.67 ms    Billed Duration: 4401 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 335.88 ms


```

- 気づき・疑問：AWSを利用することで、簡単に安全にWebアプリを構築できると感じた。生成AIの登場で、さらにそれが身近になったと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装 
- やったこと：
・基礎：デプロイ済みアプリの動作ログ・公開範囲・AWS構成（terraform state list）の確認と、Bedrock 推論の月額試算を実施した。
・実装：simplechat/terraform/terraform.tfvars の model_id を us.amazon.nova-micro-v1:0 に変更して再デプロイし、同じ質問で各モデル 3 回ずつ比較したのち、us.amazon.nova-lite-v1:0 に元に戻して再デプロイ・動作確認を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：2026-12-06T03:24:34Z〜03:24:36Z に us.amazon.nova-lite-v1:0 で応答を確認。入力 8 tokens / 出力 371 tokens（合計 379 tokens）、実行時間 Duration: 4064.67 ms（Init Duration: 335.88 ms 込み、Billed Duration: 4401 ms）、最大メモリ使用量 90 MB（割り当て 128 MB）。公開範囲：画面（CloudFront + S3）：URL を知っていればアクセス自体は可能だが、新規登録（Create Account）機能はなくログイン画面のみ表示される。ログイン・API（Cognito + API Gateway）：allowed_emails に登録した招待ユーザーのみログイン可能。未ログインで API を直接呼ぶと HTTP/2 401 で遮断され、Lambda は実行されない。構成：画面配信：S3（aws_s3_bucket.website、index.html / config.js / ビルド済み JS・CSS）＋ CloudFront（aws_cloudfront_distribution.website、OAC 経由で S3 へ接続）認証：Cognito User Pool（aws_cognito_user_pool.chatbot、aws_cognito_user.allowed[0]）API・バックエンド：API Gateway（aws_api_gateway_rest_api.chatbot、Cognito Authorizer）→ Lambda（aws_lambda_function.chat、python3.14）→ Amazon Bedrock（us.amazon.nova-lite-v1:0）ログ・権限：CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）、IAM Role / Policy（aws_iam_role.chat_lambda）月額試算（推論・無料利用枠を引く前）：仮定：1か月の質問数 20,000 回、1回あたり 入力 8 tokens / 出力 371 tokens（STEP 5 実測値）単価（us.amazon.nova-lite-v1:0、us-east-1 オンデマンド）：入力 $0.06 / 100万 tokens、出力 $0.24 / 100万 tokens計算：$20{,}000 \times (8 \times \$0.00000006 + 371 \times \$0.00000024) = 20{,}000 \times \$0.00008952 = \$1.7904$（約 $1.79 / 月）

- AI ツールを使った箇所と、自分で確かめた範囲：
AI ツールを使った箇所：月額試算の計算補助、実測ログの比較整理。
自分で確かめた範囲：Terraform の plan / apply の実行、ブラウザからのログインと質問応答、未ログイン時の HTTP/2 401 確認、CloudWatch Logs の実測値、モデル変更および切り戻しの結果。

- 気づき・疑問：上位モデルの nova-lite の方が IaaS / PaaS / SaaS の分類が安定しており、日本語表現のブレも少なかった。一方、応答速度については、ウォームスタート時（3回目）のモデル間の差は約 0.3 秒（nova-micro 約 1.8 秒、nova-lite 約 2.1 秒）だったのに対し、コールドスタートが起きた 1・2 回目はどちらも約 3.7〜4.5 秒かかった。応答速度に効いていたのはモデル差よりも Lambda のコールドスタートの影響が大きく、連続実行か間隔が空いたかで体感が大きく変わる点が分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/terraform/terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変更した。モデル変更による応答・トークン数・処理時間の違いを確認するため。

- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.（変わるリソース：aws_lambda_function.chat の環境変数 MODEL_ID のみ更新）

- 変更の前後の結果（同じ質問での違い）：同じ質問（「クラウドとは何ですか？」）を毎回リロードして各モデル 3 回ずつ実行した
| モデル | 回数 | 出力 tokens | Duration | Init Duration（コールドスタート） |
| --- | --- | --- | --- | --- |
| `us.amazon.nova-lite-v1:0` | 1回目（演習） | 371 | 4064.67 ms | 335.88 ms |
| `us.amazon.nova-lite-v1:0` | 2回目（戻し後） | 441 | 4468.60 ms | 371.92 ms |
| `us.amazon.nova-lite-v1:0` | 3回目（戻し後） | 318 | 2131.13 ms | なし（ウォーム） |
| `us.amazon.nova-micro-v1:0` | 1回目 | 355 | 3657.20 ms | 266.42 ms |
| `us.amazon.nova-micro-v1:0` | 2回目 | 359 | 4160.72 ms | 392.50 ms |
| `us.amazon.nova-micro-v1:0` | 3回目 | 404 | 1847.23 ms | なし（ウォーム） |

- 戻し方と、戻した結果：
`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻し、`terraform plan -out=day7.tfplan` → `terraform apply day7.tfplan` を実行した。`Plan: 0 to add, 1 to change, 0 to destroy.` → `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` で元に戻り、`us.amazon.nova-lite-v1:0` での応答とログも再確認した。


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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。