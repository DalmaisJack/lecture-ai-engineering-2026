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

- どこまで進んだか：発展2（2-1 まで。2-2 は下の欄）
- やったこと：基礎で初回デプロイ（plan で 36 件すべて作成・削除なしと権限を読んでから apply）と、公開 URL での動作・ログ・月額の確認をした。実装では応答指示を 1 行加え、同じ質問で出力・応答時間・料金の前後を比べてから元に戻した。発展1では接続先を Gemini API に変え（キーは Secrets Manager）、失敗を先に観測してから組み込み、動作を確かめて元の Bedrock に戻した。発展2 の 2-1 では、Lambda のバージョンとエイリアスで、Green（Nova Micro）に 10% だけ流して基準に照らして比べ、全体を切り替えたあと、時間を測って切り戻し、Terraform を通さない切り戻しでコードと実物のずれも確かめた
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
- AI ツールを使った箇所と、自分で確かめた範囲：Claude（claude.ai）に、手順の整理、補助のコマンドとスクリプト（plan とログの伏せ字表示、月額試算）、発展1 の index.py（Gemini 版）と lambda.tf の変更案、answer.md の下書きを手伝ってもらった。plan・apply・ログ・画面での動作は自分で実行して読み、適用してよいか・元に戻すかの判断は自分で行った。Gemini の失敗の観測（A〜E）も、自分で送って結果を確かめた
- 気づき・疑問：無料利用枠を引く前では、推論（$1.51）と Cognito（$1.50）がほぼ同じで最大の項目だった。ただし Cognito の Essentials は月 1 万 MAU まで無料なので、この規模で実際に払うのはほぼ推論だけになる。推論の費用の約 98% は出力で（1 回あたり出力 309 tokens に対して入力 27 tokens、単価も出力が入力の 4 倍）、回答の長さが費用を決める。今回は `maxTokens` が 512 のため、詳しく答える質問では回答が途中で切れた（stopReason: max_tokens）。上限を上げると切れにくくなるが、費用と待ち時間が増える。応答指示で短くまとめさせるほうがよいのではないかと考えた（実装で試す）。また、会話を続けると、それまでの履歴がすべて入力になるので、入力トークンは会話が長くなるほど増える（index.py が履歴を 20 件までに絞っている理由がわかった）。ログインでは、招待メールの仮パスワードを手で打っても Incorrect username or password になった。このメッセージは、アドレスが違うときもパスワードが違うときも同じ（登録されているアドレスを外から調べられないようにする設定）なので、画面からは原因が分からなかった。AWS CLI でユーザーの状態（FORCE_CHANGE_PASSWORD）を確かめ、`admin-set-user-password` で自分のパスワードを設定してログインした。発展1 では、API ごとに認証（IAM と API キー）、リクエストの形（messages と contents、content と parts、assistant と model）、トークン数の置き場所（usage と usageMetadata）がすべて違い、1 か所でも合わないと動かないことを体感した。特に役割の名前の違いはエラーにならなかったので、エラーが出ないことを「正しい」と思い込まないようにしたい。キーを Terraform の変数で渡すと state に平文で残るため、値は CLI で保管庫に入れ、Terraform は ARN だけを扱うという分担の意味がわかった。Bedrock を使わなくなっても Bedrock の権限は残っていたので、本番なら外すべきだと思った。発展2 では、10% の振り分けを 30 回呼んでも Green は 2 回しか答えず、少ない件数では判断できないことを実感した（基準に「3 件未満なら追加」と決めておいたので、迷わず追加できた）。切り替え・切り戻しは、エイリアスの向きを変えるだけなので Terraform でも 12 秒ほどで終わり、古い版を作り直す必要がなかった。一方で、`terraform.tfvars` の `model_id` は Nova Micro のままでも、利用者に届くのはエイリアスが指すバージョンの設定で、コードの値と実際に届いている版が一致しないことがある。確かめるには ExecutedVersion とログを見る必要がある。疑問：カナリアの判断と切り戻しを、CloudWatch のアラームで自動にするにはどうすればよいか

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `request_payload` に、応答指示 `"system": [{"text": "日本語で、3文以内で簡潔に答えてください。"}]` を 1 行加えた。基礎の月額試算で、推論の費用の約 98% が出力（単価も入力の 4 倍）だと分かったことと、`maxTokens` 512 で回答が途中で切れた（stopReason: max_tokens）ことから、回答を短くまとめさせれば、費用・待ち時間・途中で切れる問題をまとめて減らせると考えた
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.（`aws_lambda_function.chat` の update in-place だけで、削除・置き換えはない）

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-05T14:25:00.806+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "UqcuuywDOzruDG6sAoz3COEplNVdHyoeqidjwM+TIpc="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }
```

- 変更の前後の結果（同じ質問での違い）：「クラウドとは何ですか？」を、履歴なしで Lambda に直接送って比べた（apply は Apply complete! Resources: 0 added, 1 changed, 0 destroyed.）。変更前は入力 8・出力 364 tokens、stopReason end_turn、Duration 2,375.00 ms で、IaaS・PaaS・SaaS と利点を箇条書きにした長い回答だった。変更後（2 回目）は入力 25・出力 42 tokens、end_turn、Duration 561.35 ms で、3 文の短い回答になった。出力は約 9 分の 1、応答時間は約 4 分の 1。入力は応答指示の分だけ 17 tokens 増えたが、1 回あたりの推論の料金は $0.0000878 から $0.0000116 へ約 87% 下がった（この質問を月 20,000 回なら $1.76 → $0.23）。変更直後の 1 回目は Duration 4,494.52 ms と遅かった。新しいコードでの起動（Init Duration 348.29 ms）と、共有の Bedrock への切り替え（ログに Switching の行が出た）が重なったため。短くなったぶん、サービスモデルの説明などの詳しさは失われるので、用途に合わせて指示を選ぶ必要がある
- 戻し方と、戻した結果：`git restore simplechat/lambda/index.py` で戻し、plan（Plan: 0 to add, 1 to change, 0 to destroy.）を読んでから apply した（Apply complete! Resources: 0 added, 1 changed, 0 destroyed.）。同じ質問で、出力 397 tokens（end_turn）の長い回答に戻り、ログの `Using model:` も us.amazon.nova-lite-v1:0 であることを確かめた

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（Google AI Studio の無料枠）、`gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：`POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`。認証はヘッダー `x-goog-api-key`（Bedrock は Lambda の実行ロールの IAM 権限で、キーは要らない）。リクエストは、`contents` の各要素が `role`（`user`／`model`）と `parts: [{"text": ...}]` で、生成の設定は `generationConfig`（`maxOutputTokens`・`temperature`・`topP`）。回答は `candidates[0].content.parts` の `text`、終わり方は `finishReason`、トークン数は `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`）。parts には `thoughtSignature` が付くことがあり、考えた過程の部分（`thought`）は回答から除いた。画面とやりとりする履歴の役割は `assistant` のままにし、Gemini に送るときだけ `model` に変えた
- API キーの渡し方：AWS CLI で Secrets Manager に保存した（名前 `simplechat/gemini-api-key`。Terraform の変数で渡すと state に平文で残るため）。Terraform では `data "aws_secretsmanager_secret"` で名前から ARN を探すだけにして（キーの値は state に入らない）、このシークレットだけを対象にした `secretsmanager:GetSecretValue` を実行ロールに付け、ARN を環境変数 `GEMINI_SECRET_ARN` で渡した。Lambda は最初の呼び出しでだけキーを読み、グローバル変数に入れて使い回す。plan は Plan: 1 to add, 1 to change, 0 to destroy.（権限の追加と Lambda の更新）、apply は Apply complete! Resources: 1 added, 1 changed, 0 destroyed.
- 観測した失敗と、その原因・修正の根拠：組み込む前に、Codespaces から `curl` で 1 リクエストずつ、わざと Bedrock の形のまま崩して送った

| | 送り方 | 結果 | 合っていなかったもの |
|---|---|---|---|
| A | 正しい形 | HTTP 200（入力 9・出力 37 tokens） | （成功） |
| B | キーを付けない | HTTP 403 PERMISSION_DENIED: Permission denied on the service. | 認証 |
| C | 役割が `assistant` のまま | HTTP 200（エラーにならない） | 入力（役割の名前） |
| D | 本文が `content` のまま | HTTP 400 INVALID_ARGUMENT: Unknown name "content" at 'contents[0]' | 入力（JSON の形） |
| E | モデル名が Bedrock の ID のまま | HTTP 404 NOT_FOUND: models/us.amazon.nova-lite-v1:0 is not found | 接続先（パス） |

B は認証の不一致なので、ヘッダー `x-goog-api-key` を付け、キーは Secrets Manager から読むようにした。D は入力の形の不一致なので、本文を `parts` の形に変えた。E は呼び出し先（モデル名）の不一致なので、`model_id` を Gemini のモデル名にした。C は 400 になると予想したが、200 で返ってきた。仕様では役割は `user` と `model` なので、エラーにならないぶん、役割が正しく伝わっているかを応答だけでは確かめられない「気づきにくい不一致」だと考え、送るときに `model` に変える処理を入れた。組み込んだあとは失敗なく動いた

- 動作の結果（Lambda のログなど）：

```text
2026-12-05T15:07:16.702000+00:00 2026/12/05/[$LATEST]0ca7f3c38a3d4f8590b3f8185dd23532 Using model: gemini-3.5-flash-lite
2026-12-05T15:07:22.371000+00:00 2026/12/05/[$LATEST]0ca7f3c38a3d4f8590b3f8185dd23532 REPORT RequestId: 680afcca-a084-462d-a777-f8f8d3220e67       Duration: 5668.16 ms     Billed Duration: 6026 ms        Memory Size: 128 MB      Max Memory Used: 91 MB   Init Duration: 356.99 ms
```

`Gemini response:` の行（長いので要点だけ）：`finishReason` は STOP、`usageMetadata` は promptTokenCount 6・candidatesTokenCount 411・totalTokenCount 417、`modelVersion` は gemini-3.5-flash-lite。「クラウドとは何ですか？」に、オンプレミスとの違いや身近な例を交えた回答が返った

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` で戻し、`terraform.tfvars` の `model_id` を us.amazon.nova-lite-v1:0 に書き直した。plan は Plan: 0 to add, 1 to change, 1 to destroy.（発展1 で足した権限 `aws_iam_role_policy.chat_lambda_gemini_secret` の削除と、`aws_lambda_function.chat` の更新）、apply は Apply complete! Resources: 0 added, 1 changed, 1 destroyed.。ログは `Using model: us.amazon.nova-lite-v1:0`。シークレットは残してあり、片付けで削除する

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：Green のエラー（ログの `Error:` の行）が 0 件、Green の平均応答時間（REPORT の Duration。Init Duration がある行＝コールドスタートは除く）が Blue の 2 倍以下、Green の回答が質問に沿っていて途中で切れていない（`Bedrock response` の本文を読み、stopReason が end_turn）。Green の呼び出しが 3 件未満なら、30 回を追加してから判断する。1 つでも満たさなければ切り戻す
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた（1 か所）。単価の低いモデルで、品質と速さを保てるかを、一部の利用だけで確かめる想定。Blue はバージョン 1（Nova Lite）、Green はバージョン 2（Nova Micro）
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化 Plan: 3 to add, 3 to change, 2 to destroy.（エイリアスの作成、呼び出しの許可と API のデプロイの置き換え、API の呼び出し先・ステージ・Lambda の更新）／カナリア Plan: 0 to add, 2 to change, 0 to destroy.／切り替え Plan: 0 to add, 1 to change, 0 to destroy.（`function_version` が "1" -> "2"、`routing_config` の削除）／切り戻し Plan: 0 to add, 1 to change, 0 to destroy.（`function_version` が "2" -> "1"）
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：エイリアス live を 30 回ずつ 3 回呼んだ（1 回目に Green が 2 回だけだったので、基準どおり追加した）。答えたバージョンの回数は、1 回目 28／2、2 回目 28／2、3 回目 24／6（Blue／Green）で、合計で Green は 90 回中 10 回（約 11%）と、10% の重みどおりだった。ログの `Using model:` は、バージョン 1 が us.amazon.nova-lite-v1:0、バージョン 2 が us.amazon.nova-micro-v1:0 で、版ごとに設定が固定されていた。Green の回答は「Hello! How can I assist you today? …」という自然なあいさつだった。直近 10 分の集計（Blue の 81 回には、エイリアス化の確認の 1 回を含む）：

| バージョン | 呼び出し | エラー | 平均応答時間 ms（コールドスタート除く） | コールドスタート | stopReason | 平均出力トークン | モデル |
|---|---|---|---|---|---|---|---|
| 1（Blue） | 81 | 0 | 643（80 件） | 1 | end_turn 80、max_tokens 1 | 82 | us.amazon.nova-lite-v1:0 |
| 2（Green） | 10 | 0 | 469（9 件） | 1 | end_turn 10 | 38 | us.amazon.nova-micro-v1:0 |

- 2-1 切り替えたか、切り戻したか、その理由：切り替えた。基準をすべて満たしたため（Green のエラー 0、応答時間は Blue の約 0.73 倍、stopReason はすべて end_turn で、回答も質問に沿っていた。件数も 10 件で 3 件以上）。切り替えの plan を読んでから適用し（Apply complete! Resources: 0 added, 1 changed, 0 destroyed.）、10 回呼んですべてバージョン 2 になったことを確かめた。そのあと手順 6 として切り戻しの手順と時間を確かめ、10 回すべてがバージョン 1 に戻ったことも確かめた。なお Blue でも、「Hello」への回答が 81 回中 1 回だけ 512 トークンで途中で切れていた
- 2-1 切り戻しにかかった時間：Terraform の apply は real 11.851 秒（plan を作って読む時間は別）。古いバージョンが消えずに残っているので、作り直さずにエイリアスの向きを変えるだけで戻せた。Terraform を通さない AWS CLI の `update-alias` は real 1.509 秒
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：手順 6 のあと（エイリアスはバージョン 1）、AWS CLI で `aws lambda update-alias --function-version 2` を実行した（1.5 秒）。直後の plan は Plan: 0 to add, 1 to change, 0 to destroy. で、`function_version = "2" -> "1"` と、実物（2）をコード（1）に戻そうとするずれが出た。放置すると、次に別の変更を apply したときに、CLI での変更が黙って元に戻される。今回は CLI の操作を緊急の判断とみなし、カナリアの基準で決めた結論（バージョン 2 を出す）とも合っていたので、`terraform.tfvars` の `stable_version` を "2" にしてコードを実物にそろえ、plan が `No changes.` になることを確かめた。CLI の操作が誤りだった場合は、逆に apply で実物をコードに戻す。どちらの場合も、最後はコードを正として残す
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
