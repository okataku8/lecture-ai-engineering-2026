# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：EKEHPUCVQ3Y3J

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T06:25:07.148000+00:00 2026/12/06/[$LATEST]9c02864d326a4a85afcd5dfac10dde86 Using model: us.amazon.nova-lite-v1:0
2026-12-06T06:25:08.791000+00:00 2026/12/06/[$LATEST]9c02864d326a4a85afcd5dfac10dde86 Bedrock response: {"output": {"message": {"content": [{"text": "Beckrockは、おそらく誤植や誤解を招く表記の可能性があります。正しくは「Backrock」や「Back Rock」かもしれません。\n\n「Backrock」は、しばしば「バックロック」と読まれ、音楽やエンターテインメント業界においてバンド名やアーティスト名として使われるケースがあります。例えば、日本のインディーズバンド「Back-On」や「BACK-DROPS」など、音楽分野でよく見られる名前です。\n\nもし、特定の分野や文脈についてお尋ねでしたら、もう少し詳しい情報を提供していただければ、より具体的な回答を提供できるかもしれません。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 141, "totalTokens": 145, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T06:25:08.809000+00:00 2026/12/06/[$LATEST]9c02864d326a4a85afcd5dfac10dde86 REPORT RequestId: 799f9b6e-d37a-4f28-96d2-7d733d04656b    Duration: 3433.85 ms        Billed Duration: 3758 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 323.47 ms
2026-12-06T06:25:49.923000+00:00 2026/12/06/[$LATEST]9c02864d326a4a85afcd5dfac10dde86 Using model: us.amazon.nova-lite-v1:0
2026-12-06T06:25:52.314000+00:00 2026/12/06/[$LATEST]9c02864d326a4a85afcd5dfac10dde86 Bedrock response: {"output": {"message": {"content": [{"text": "Amazon Web Services (AWS) のBedrockは、機械学習と人工知能のサービスを提供するプラットフォームであり、特に自然言語処理や画像認識などの分野で注目されています。Bedrockが他のクラウドベンダーのモデルと比較して優位性を示す点はいくつかあります：\n\n1. **幅広いモデルのサポート**：\n   - Bedrockは多様な機械学習モデルとツールをサポートしており、ユーザーがプロジェクトに最適なモデルを選択しやすくなっています。これにより、特定のタスクに最適なモデルを利用し、柔軟性と効率性を向上させることができます。\n\n2. **AWSの生態系との統合**：\n   - BedrockはAWSの広範なサービスとシームレスに統合されています。これにより、ユーザーはデータ処理、ストレージ、コンピューティングリソースなどの他のAWSサービスと容易に連携し、より効率的なワークフローを実現できます。\n\n3. **容易なデプロイメントとスケーリング**：\n   - Bedrockは自動スケーリング機能を提供し、ユーザーがモデルのデプロイメントとスケーリングを簡単に行えるようになっています。これにより、大規模なアプリケーションやサービスの運用が容易になります。\n\n4. **高度なセキュリティとコンプライアンス**：\n   - AWSはセキュリティとコンプライアンスを重視しており、Bedrockもその考え方を継承しています。高度なセキュリティ機能とデータ保護ポリシーを提供し、企業がデータを安全に扱えるようにサポートしています。\n\n5. **開発者向けの強力なツールセット**：\n   - AWSは開発者向けの強力なツールセットを提供しており、これにより開発者が効率的にモデルを構築、トレーニング、デプロイできるようサポートしています。これにはJupyter Notebooks、SageMaker Studioなどのツールが含まれます。\n\n6. **オンデマンドの柔軟性**：\n   - Bedrockは従量課金モデルを採用しており、ユーザーは使用した分だけを支払うことができます。これにより、コスト管理が容易になり、予算内で柔軟にサービスを利用できます。\n\n7. **継続的な更新とサポート**：\n   - AWSは常にサービスを更新し、新しい機能やモデルを追加しています。これにより、ユーザーは最新の技術や機能"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 173, "outputTokens": 512, "totalTokens": 685, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T06:25:52.328000+00:00 2026/12/06/[$LATEST]9c02864d326a4a85afcd5dfac10dde86 REPORT RequestId: 65b78da1-b2de-481b-98eb-d17a2038106b    Duration: 2405.07 ms        Billed Duration: 2406 ms        Memory Size: 128 MB     Max Memory Used: 90 MB

```

- 気づき・疑問：
  - 現在、業務でIaCを利用し、構築もしていますが、今回のような基盤構築においては再現性において絶大な信頼性がありますね。


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：
  - 実装： Functions の index.py の maxTokenを変更
  - 発展1： modelをGeminiに変更更
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - 時刻: 2026-12-06T06:25:52.314000+00:00 （日本時間だと 15:25）
    - モデル: us.amazon.nova-lite-v1:0
    - トークン数: "usage": {"inputTokens": 173, "outputTokens": 512, "totalTokens": 685, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}
  - 公開範囲: 未ログインの場合は、401(not authorized)。メールアドレスとパスワードでログイン（初期パスワードはメールで送付）
  - 構成

  | 構成要素 | Terraform リソース |
  | --- | --- |
  | 画面の配信（CloudFront） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
  | 画面ファイルの保存（S3） | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend` |
  | 利用者の認証（Cognito） | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed` |
  | API の入口（API Gateway） | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_stage.prod` |
  | アプリの処理（Lambda） | `aws_lambda_function.chat` |
  | Lambda の実行権限 | `aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`、`aws_iam_role_policy.chat_lambda_bedrock` |
  | ログ（CloudWatch Logs） | `aws_cloudwatch_log_group.chat_lambda` |

  - 月額試算
    - LLM
      - 前提:
        - 利用量: 100人x1日10回x20日
        - トークン: 入力 173、出力 512
        - 単価: 入力 0.21$、出力 2.46$
      - 試算: (173 * 100 * 10 * 20 * 0.21) + ( 512 * 100 * 10 * 20 * 2.46) ≒ 2.67$
    - API Gateway
      - 前提:
        - 実行回数: 20,000回
        - 単価: $0.0000035/リクエスト
        - 無料枠: 100万回まで無料
      - 試算: 0
    - Lambda
      - 前提:
        - 実行回数: 20,000回
        - 実行時間: 3秒
        - 単価: $0.00000020/回+0.00001667／GB秒
        - 無料枠: 100万実行・400,000GB秒
      - 試算: 0
    - CloudFront
      - 前提
        - ファイルサイズ: 1.1MB
        - 単価: $0.114／GB、HTTPS $0.009／10,000リクエスト
        - 無料枠: 1TB、1000万リクエスト
      - 試算: 0
    - S3
      - 前提
        - ファイルサイズ: 1.1MB
        - 表示回数: 20,000回
        - 単価: $0.023／GB月、GET $0.0004／1,000回
      - 試算: $0.0080
    CloudWatch
      - 前提
        - ログ量: 100MB
        - 保持期間: 7日
        - 単価: 取り込み約$0.50／GB、保存約$0.03／GB月
      - 試算: $0.051

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AIツール: コード修正の方針と修正案
  - 自分: コードの修正とterraform plan&apply
- 気づき・疑問：
  - コード修正自体は、AIツールを利用すれば可能であるが、明確に指示しない場合は、意図しない修正が発生するケースがある


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由： maxTokens を 16 に変更。小さくすることによって、Tokenが超えたところの動きが確認できると判断したため。
- plan の差分（最後の行と、変わるリソース）：
  ```text
  Plan: 0 to add, 1 to change, 0 to destroy.

  Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
    ~ update in-place

  Terraform will perform the following actions:

    # aws_lambda_function.chat will be updated in-place
    ~ resource "aws_lambda_function" "chat" {
          id                             = "simplechat-chat"
        ~ last_modified                  = "2026-12-06T06:13:12.832+0000" -> (known after apply)
        ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "virzddo5bRixi07h6+NH2EoYHTcRriJ6XOfHnjIX7KI="
          tags                           = {}
          # (30 unchanged attributes hidden)

          # (4 unchanged blocks hidden)
      }
  ```
- 変更の前後の結果（同じ質問での違い）：
  - 質問した内容：Bedrockは、他クラウドベンダーのモデルと比較して優位性はどういったところですか？
  - 回答前後：もともとのmaxTokensの値でも実は途切れていたが、16に変更することによって、一言だけの出力となった。生成結果としては使い物にならないが、予算管理という意味では勘所として重要であることがわかった
- 戻し方と、戻した結果：
  - maxTokensの値を戻した上で、terraform plan && terraform apply
  - 再度同じ質問をして、以前程度の出力を得ることができた

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - 接続先： https://generativelanguage.googleapis.com/v1beta/models/{MODEL_ID}:generateContent
  - モデル： gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：API Key
  - リクエスト: 
    ```json
      {
      "contents": [
        {
          "role": "user",
          "parts": [{"text": "XXXXXXX"}]
        },
      ]
    }
    ```
  - レスポンス:
    ```json
      {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [{"text": "XXXXXXXX"}]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 20,
        "candidatesTokenCount": 12,
        "totalTokenCount": 32
      }
    }
    ``` 
- API キーの渡し方： Secret Manager経由
- 観測した失敗と、その原因・修正の根拠： 特になし
- 動作の結果（Lambda のログなど）： Bedrock から Geminiにきりかわったことを確認
  ```text
  2026-12-06T07:03:18.856000+00:00 2026/12/06/[$LATEST]c5e6437d16be4e0db0dd89209990c6f4 Using model: us.amazon.nova-lite-v1:0
  2026-12-06T07:03:21.378000+00:00 2026/12/06/[$LATEST]c5e6437d16be4e0db0dd89209990c6f4 Bedrock response: {"output": {"message": {"content": [{"text": "AWSのBedrockは、他クラウドベンダーの機械学習プラットフォームと比較して、以下のような優位性を持っています：\n\n1. **幅広いサービスと統合**：\n   - BedrockはAWSの広範なエコシステムと統合されています。これにより、データ処理、ストレージ、コンピューティングなどの他のAWSサービスとシームレスに連携できます。これにより、ユーザーは効率的なワークフローを構築し、データサイエンスプロジェクトを容易に管理できます。\n\n2. **多様なモデルのサポート**：\n   - Bedrockは多様な機械学習モデルとツールをサポートしており、ユーザーがプロジェクトに最適なモデルを選択しやすくなっています。これにより、特定のタスクに最適なモデルを利用し、柔軟性と効率性を向上させることができます。\n\n3. **高度なセキュリティとコンプライアンス**：\n   - AWSはセキュリティとコンプライアンスを重視しており、Bedrockもその考え方を継承しています。高度なセキュリティ機能とデータ保護ポリシーを提供し、企業がデータを安全に扱えるようにサポートしています。\n\n4. **開発者向けの強力なツールセット**：\n   - AWSは開発者向けの強力なツールセットを提供しており、これにより開発者が効率的にモデルを構築、トレーニング、デプロイできるようサポートしています。これにはJupyter Notebooks、SageMaker Studioなどのツールが含まれます。\n\n5. **オンデマンドの柔軟性**：\n   - Bedrockは従量課金モデルを採用しており、ユーザーは使用した分だけを支払うことができます。これにより、コスト管理が容易になり、予算内で柔軟にサービスを利用できます。\n\n6. **継続的な更新とサポート**：\n   - AWSは常にサービスを更新し、新しい機能やモデルを追加しています。これにより、ユーザーは最新の技術や機能にアクセスでき、常に最先端の開発環境を利用できます。\n\n7. **グローバルなインフラストラクチャ**：\n   - AWSは世界中に広がるインフラストラクチャを提供しており、これによりBedrockもグローバルにサービスを提供できます。これにより、ユーザーは地域に依存せず、グローバルなプロジェクトをサポートできます。\n\nこれらの優位性により、AWSのBedrockは他クラウ"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 759, "outputTokens": 512, "totalTokens": 1271, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-06T07:03:21.397000+00:00 2026/12/06/[$LATEST]c5e6437d16be4e0db0dd89209990c6f4 REPORT RequestId: 008607fe-7aa3-4a46-b7e7-3d68c8a2062f    Duration: 4284.11 ms    Billed Duration: 4610 ms    Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 325.42 ms
  2026-12-06T07:46:57.780000+00:00 2026/12/06/[$LATEST]79ce4d82a232467b954cb0a5f9779684 Using model: gemini-3.5-flash-lite
  2026-12-06T07:46:59.537000+00:00 2026/12/06/[$LATEST]79ce4d82a232467b954cb0a5f9779684 REPORT RequestId: 7af90451-13b4-4557-98e3-c429e03077c2    Duration: 3437.40 ms    Billed Duration: 3773 ms    Memory Size: 128 MB      Max Memory Used: 93 MB  Init Duration: 335.33 ms
  2026-12-06T07:47:17.939000+00:00 2026/12/06/[$LATEST]79ce4d82a232467b954cb0a5f9779684 Using model: gemini-3.5-flash-lite
  2026-12-06T07:47:18.610000+00:00 2026/12/06/[$LATEST]79ce4d82a232467b954cb0a5f9779684 REPORT RequestId: 4c18680e-ac77-4e4e-ba7c-650e069df325    Duration: 671.88 ms     Billed Duration: 672 ms Memory Size: 128 MB  Max Memory Used: 93 MB
  2026-12-06T07:47:57.468000+00:00 2026/12/06/[$LATEST]79ce4d82a232467b954cb0a5f9779684 Using model: gemini-3.5-flash-lite
  2026-12-06T07:47:59.978000+00:00 2026/12/06/[$LATEST]79ce4d82a232467b954cb0a5f9779684 REPORT RequestId: c5c16f2e-c9b6-4e8b-a32f-12c3576cd16e    Duration: 2509.54 ms    Billed Duration: 2510 ms    Memory Size: 128 MB      Max Memory Used: 93 MB
  ```
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）： N/A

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
