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
- STEP 4 の `cloudfront_distribution_id`：E2Y7ZXCJL1011B
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T14:47:34.368000+00:00 2026/12/05/[$LATEST]a7cae0f9ef7e450bbcf38893e745ec50 Using model: us.amazon.nova-lite-v1:0
2026-12-05T14:47:38.159000+00:00 2026/12/05/[$LATEST]a7cae0f9ef7e450bbcf38893e745ec50 Bedrock response: {"output": {"message": {"content": [{"text": "ログインできてよかったです！何かお手伝いできることはありますか？設定の変更、アカウント情報の確認、アプリの使い方について質問がある場合など、何でもお気軽にお尋ねください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 50, "totalTokens": 56, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T14:47:38.168000+00:00 2026/12/05/[$LATEST]a7cae0f9ef7e450bbcf38893e745ec50 REPORT RequestId: 23c85767-a4f1-44e4-a201-2751c5809508       Duration: 5741.74 ms     Billed Duration: 6102 ms        Memory Size: 128 MB      Max Memory Used: 92 MB   Init Duration: 359.46 ms
2026-12-05T14:49:02.367000+00:00 2026/12/05/[$LATEST]a7cae0f9ef7e450bbcf38893e745ec50 Using model: us.amazon.nova-lite-v1:0
2026-12-05T14:49:04.820000+00:00 2026/12/05/[$LATEST]a7cae0f9ef7e450bbcf38893e745ec50 Bedrock response: {"output": {"message": {"content": [{"text": "「クラウド」とは、インターネットを通じて、遠隔地にあるサーバー上でリソースやサービスを提供する技術やサービスのことを指します。クラウドコンピューティングは、従来のオンプレミスのコンピューターやサーバーに代わる方法として、柔軟でスケーラブルなITリソースの利用を可能にします。\n\nクラウドの主な特徴には以下が含まれます：\n\n1. **オンデマンドのセルフサービス**：ユーザーは必要なサービスを、ITリソース（例：ネットワーク、ストレージ、サーバーなど）を必要とする際に、自分の判断で利用できます。\n\n2. **ブロードネットワークアクセス**：クラウドサービスは、様々なクライアントデバイス（例：スマートフォン、タブレット、ラップトップ、デスクトップ）を通じて、ネットワークからアクセスできます。\n\n3. **リソースのプーリング**：プロバイダーのインフラストラクチャーは、複数の顧客の要求に対して、動的に割り当てられます。これにより、効率的な資源の利用が促進されます。\n\n4. **迅速な弾力性と拡張性**：リソースは、必要に応じて即座に提供され、必要がなくなったら解放されます。ユーザーは、より多くのリソースを必要とする際には簡単に拡張し、不要な場合は縮小できます。\n\n5. **メトリクスとモニタリング**：クラウドシステムは、透明性を高めるために、リソースの使用状況、パフォーマンス、利用状況をメトリクスとして監視します。これにより、ユーザーはリソースの使用状況を追跡し、コストを最適化できます。\n\nクラウドは、大きく分けて3つのサービスモデルと2つのデプロイメントモデルに分類されます：\n\n**サービスモデル：**\n\n- **IaaS (Infrastructure as a Service)**：仮想化されたコンピューティングリソース（例：仮想マシン、ストレージ、ネットワーク）を提供するサービス。\n- **PaaS (Platform as a Service)**：開発者がアプリケーションを開発・テスト・デプロイするためのプラットフォームやサービスを提供するサービス。\n- **SaaS (Software as a Service)**：アプリケーションソフトウェアをクラウド上で提供し、ユーザーはインターネットを通じてアクセスするサービス。\n\n**デプロイメントモデル：**\n\n- **パブリッククラウド**"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 68, "outputTokens": 512, "totalTokens": 580, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T14:49:04.828000+00:00 2026/12/05/[$LATEST]a7cae0f9ef7e450bbcf38893e745ec50 REPORT RequestId: 37c7ad87-bdfd-42ad-b44b-7acd832f3100       Duration: 2468.63 ms     Billed Duration: 2469 ms        Memory Size: 128 MB      Max Memory Used: 92 MB
```

- 気づき・疑問：ログイン前の 401 は API Gateway の Cognito オーソライザーが返すので、Lambda のログに出ず、Bedrock も呼ばれない。認証を入口で止めると、料金もログも増えない。このアカウントは Bedrock の 1 日のトークン数の枠がまだ 0 で（STEP 1 の converse が ThrottlingException: Too many tokens per day）、Lambda のログには共有の Bedrock への切り替え（Switching to the shared Bedrock role）が 1 回出た。最初の呼び出しは Duration 5,741.74 ms と、2 回目以降（約 2.4 秒）より遅かった。コールドスタート（Init Duration 359.46 ms）に加えて、切り替える前に自分のアカウントへの呼び出しが失敗して再試行するためだと考えられる。一度切り替えると、その Lambda が動いている間は共有のほうを直接呼ぶ。plan で見た Bedrock の権限は、操作は呼び出しの 2 つに絞られているが `Resource = "*"` で、権限の上ではどのモデルも呼べる。指定外の高いモデルを誤って呼ぶ事故を防ぐには、使うモデル（推論プロファイル）の ARN に絞るべきではないかが疑問。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイで、plan で作られるもの（36 件、すべて作成で削除・置き換えなし）と権限を読んでから apply した。公開 URL でログインから回答まで通し、ログイン前の API が 401 になることと、Lambda のログで使ったモデル・トークン数・実行時間を確かめ、ログの実測値から月額を試算した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-05 23:49:02（日本時間）に、画面から「クラウドとは何ですか？」を送った。`Using model` は us.amazon.nova-lite-v1:0、usage は入力 68・出力 512 tokens で、stopReason が max_tokens だった（回答が「パブリッククラウド」の途中で切れた）。REPORT の Duration は 2,468.63 ms。入力が 68 tokens と多いのは、直前のやりとり（質問と 50 tokens の回答）が会話の履歴として一緒に送られたため。同じ質問を履歴なしで Lambda に直接送ると（23:49:49）、入力 8・出力 364 tokens、stopReason は end_turn、Duration は 2,375.00 ms だった。最初の呼び出し（23:47:34）はコールドスタートで、Init Duration 359.46 ms、Duration 5,741.74 ms、Billed Duration 6,102 ms。Billed Duration は Duration に Init Duration を足した値で、起動の時間も課金の対象になっていた。メモリは 128 MB のうち最大 92 MB を使った
  - 公開範囲：画面（CloudFront の URL）は、URL を知っていれば誰でも開ける。画面ファイルを置いた S3 は一般公開を禁止し、この CloudFront からの読み取りだけを許可している（HTTP は HTTPS に転送）。ログインできるのは `allowed_emails` の 1 アドレスだけで、画面からのサインアップはできない（管理者だけがユーザーを作れる。ログインに失敗しても、ユーザーがいるかどうかは答えない）。API（POST /chat）は Cognito のトークンがないと API Gateway が 401 を返し、Lambda は呼ばれない（ログインせずに `curl` で呼んで HTTP/2 401 になり、Lambda のログにも出ないことを確かめた）。認証がないのは CORS の確認（OPTIONS）だけ。Lambda と Bedrock は直接公開しておらず、Lambda を呼べるのは API Gateway の POST /chat だけ。ログインしないとできないのは質問の送信で、画面の HTML・JS と config.js（API の URL と Cognito の ID）は見えるが、これはブラウザ用の公開情報で秘密ではない
  - 構成（`terraform state list` で確かめた対応。リソースは 36 個）：画面の配信は `aws_cloudfront_distribution.website` と `aws_cloudfront_origin_access_control.website`。画面ファイルの保存は `aws_s3_bucket.website`（と `aws_s3_bucket_public_access_block.website`・`aws_s3_bucket_policy.website`・`aws_s3_bucket_cors_configuration.website`）、`aws_s3_object.frontend[...]`・`aws_s3_object.index_html`・`aws_s3_object.config_js`。利用者の認証は `aws_cognito_user_pool.chatbot`・`aws_cognito_user_pool_client.chatbot`・`aws_cognito_user.allowed[0]`。API の入口は `aws_api_gateway_rest_api.chatbot`・`aws_api_gateway_resource.chat`・`aws_api_gateway_authorizer.cognito`・`aws_api_gateway_method.chat_post`・`aws_api_gateway_integration.chat_post`・`aws_api_gateway_deployment.chatbot`・`aws_api_gateway_stage.prod`、CORS 用の `aws_api_gateway_method.options[...]` などと `aws_api_gateway_gateway_response.cors[...]`、呼び出しの許可の `aws_lambda_permission.api_gateway`。アプリの処理は `aws_lambda_function.chat`・`aws_iam_role.chat_lambda`・`aws_iam_role_policy_attachment.chat_lambda_basic`。回答の生成は、Bedrock を呼ぶ権限 `aws_iam_role_policy.chat_lambda_bedrock` と Lambda の環境変数 `MODEL_ID`（Bedrock 自体は Terraform のリソースではなく、API で呼ぶマネージドサービス）。ログは `aws_cloudwatch_log_group.chat_lambda`（保持 7 日）
  - 月額試算：前提は、利用者 100 人 × 1 日 10 回 × 20 日 ＝ 20,000 回／月、Cognito は 100 MAU、画面を開くのは 1 人 1 日 1 回（圧縮後 0.25 MB）。1 回あたりの値は、ログの 3 回の実測の平均（入力 27・出力 309 tokens、実行 3.65 秒、ログ 2.7 KB）。単価は米国東部（CloudFront は日本の配信）、オンデマンド、無料利用枠を引く前。

| 項目 | 計算 | 月額（USD） |
|---|---|---|
| 推論（Bedrock・Nova Lite） | 20,000 回 ×（入力 27 × $0.06 ＋ 出力 309 × $0.24）÷ 100 万 | 1.51 |
| Lambda | 20,000 回 × $0.20/100 万 ＋ 20,000 回 × 3.65 秒 × 0.125 GB × $0.0000166667 | 0.16 |
| API Gateway（REST） | 20,000 回 × $3.50/100 万 | 0.07 |
| CloudWatch Logs | 1 回 2.7 KB × 20,000 回 ＝ 0.051 GB × $0.50 | 0.03 |
| CloudFront（日本） | 2,000 回 × 0.25 MB ＝ 0.49 GB × $0.114 ＋ 8,000 リクエスト × $0.0120/1 万 | 0.07 |
| Cognito（ESSENTIALS） | 100 MAU × $0.0150 | 1.50 |
| S3 | 画面ファイル約 1 MB の保存と、キャッシュ切れのときの取得だけ | 0.00 |
| 合計 | 無料利用枠を引く前 | 3.33 |

  - 会話が続いて 1 回あたり入力 2,000・出力 500 tokens になると、推論は $4.80／月（講義 p.95 の仮定）。利用者が 10 倍（200,000 回／月）になると、推論は $15.14／月
  - 無料利用枠の条件：Lambda（毎月 100 万リクエスト・40 万 GB 秒）、CloudFront（毎月 1 TB・1,000 万リクエスト）、Cognito の Lite と Essentials（毎月 1 万 MAU）には期限のない枠があり、この規模なら収まる。API Gateway の 12 か月の枠や、新しいアカウントのクレジットはアカウントの条件しだいなので、料金ページで確かめる。Bedrock の推論には無料利用枠がない
- AI ツールを使った箇所と、自分で確かめた範囲：Claude（claude.ai）に、手順の整理、補助のコマンドとスクリプト（plan とログの伏せ字表示、月額試算）、answer.md の下書きを手伝ってもらった。plan・apply・ログ・画面での動作は自分で実行して読み、適用などの判断は自分で行った
- 気づき・疑問：無料利用枠を引く前では、推論（$1.51）と Cognito（$1.50）がほぼ同じで最大の項目だった。ただし Cognito の Essentials は月 1 万 MAU まで無料なので、この規模で実際に払うのはほぼ推論だけになる。推論の費用の約 98% は出力で（1 回あたり出力 309 tokens に対して入力 27 tokens、単価も出力が入力の 4 倍）、回答の長さが費用を決める。今回は `maxTokens` が 512 のため、詳しく答える質問では回答が途中で切れた（stopReason: max_tokens）。上限を上げると切れにくくなるが、費用と待ち時間が増える。応答指示で短くまとめさせるほうがよいのではないかと考えた（実装で試す）。また、会話を続けると、それまでの履歴がすべて入力になるので、入力トークンは会話が長くなるほど増える（index.py が履歴を 20 件までに絞っている理由がわかった）。ログインでは、招待メールの仮パスワードを手で打っても Incorrect username or password になった。このメッセージは、アドレスが違うときもパスワードが違うときも同じ（登録されているアドレスを外から調べられないようにする設定）なので、画面からは原因が分からなかった。AWS CLI でユーザーの状態（FORCE_CHANGE_PASSWORD）を確かめ、`admin-set-user-password` で自分のパスワードを設定してログインした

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

- 片付けの状況：後で行う（予定の時期：発展2 まで書き終えたあと）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
