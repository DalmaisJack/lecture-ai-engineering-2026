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

- どこまで進んだか：発展2
- やったこと：基礎で初回デプロイ（plan で 36 件すべて作成・削除なしと権限を読んでから apply）と、公開 URL での動作・ログ・月額の確認をした。実装では応答指示を 1 行加え、同じ質問で出力・応答時間・料金の前後を比べてから元に戻した。発展1では接続先を Gemini API に変え（キーは Secrets Manager）、失敗を先に観測してから組み込み、動作を確かめて元の Bedrock に戻した。発展2 の 2-1 では、Lambda のバージョンとエイリアスで、Green（Nova Micro）に 10% だけ流して基準に照らして比べ、全体を切り替えたあと、時間を測って切り戻し、Terraform を通さない切り戻しでコードと実物のずれも確かめた。2-2 では、同じ流れ（Green は maxTokens を 16 にした版）を Gemini CLI に行わせ、3 か所で報告と出力を読んで判断し、基準どおり切り戻した。1 回目（12 月 6 日）は確認なしでファイル編集を通すモードのまま行ってしまったため、12 月 10 日に環境を作り直し、確認ありのモードでやり直した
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
- AI ツールを使った箇所と、自分で確かめた範囲：Claude（claude.ai）に、手順の整理、補助のコマンドとスクリプト（plan とログの伏せ字表示、月額試算、カナリアの集計、terraform.tfvars の値を表示せずに書き換える道具、Gemini CLI の記録の確認、2-2 のやり直しで AI に使わせた `~/day7.sh`）、発展1 の index.py（Gemini 版）と lambda.tf の変更案、2-2 で Gemini CLI に渡す指示の案、answer.md の下書きを手伝ってもらった。2-2 では、課題として Gemini CLI（1 回目は 0.72.0、やり直しは 0.73.0）に作業を行わせた。plan・apply・ログ・画面での動作は自分で実行して読み（2-2 では Gemini CLI が実行し、自分は報告と出力を読んだ）、適用してよいか・切り替えるか・元に戻すかの判断は自分で行った。Gemini の失敗の観測（A〜E）も、自分で送って結果を確かめた
- 気づき・疑問：無料利用枠を引く前では、推論（$1.51）と Cognito（$1.50）がほぼ同じで最大の項目だった。ただし Cognito の Essentials は月 1 万 MAU まで無料なので、この規模で実際に払うのはほぼ推論だけになる。推論の費用の約 98% は出力で（1 回あたり出力 309 tokens に対して入力 27 tokens、単価も出力が入力の 4 倍）、回答の長さが費用を決める。今回は `maxTokens` が 512 のため、詳しく答える質問では回答が途中で切れた（stopReason: max_tokens）。上限を上げると切れにくくなるが、費用と待ち時間が増える。応答指示で短くまとめさせるほうがよいのではないかと考えた（実装で試す）。また、会話を続けると、それまでの履歴がすべて入力になるので、入力トークンは会話が長くなるほど増える（index.py が履歴を 20 件までに絞っている理由がわかった）。ログインでは、招待メールの仮パスワードを手で打っても Incorrect username or password になった。このメッセージは、アドレスが違うときもパスワードが違うときも同じ（登録されているアドレスを外から調べられないようにする設定）なので、画面からは原因が分からなかった。AWS CLI でユーザーの状態（FORCE_CHANGE_PASSWORD）を確かめ、`admin-set-user-password` で自分のパスワードを設定してログインした。発展1 では、API ごとに認証（IAM と API キー）、リクエストの形（messages と contents、content と parts、assistant と model）、トークン数の置き場所（usage と usageMetadata）がすべて違い、1 か所でも合わないと動かないことを体感した。特に役割の名前の違いはエラーにならなかったので、エラーが出ないことを「正しい」と思い込まないようにしたい。キーを Terraform の変数で渡すと state に平文で残るため、値は CLI で保管庫に入れ、Terraform は ARN だけを扱うという分担の意味がわかった。Bedrock を使わなくなっても Bedrock の権限は残っていたので、本番なら外すべきだと思った。発展2 では、10% の振り分けを 30 回呼んでも Green は 2 回しか答えず、少ない件数では判断できないことを実感した（基準に「3 件未満なら追加」と決めておいたので、迷わず追加できた）。切り替え・切り戻しは、エイリアスの向きを変えるだけなので Terraform でも 12 秒ほどで終わり、古い版を作り直す必要がなかった。一方で、`terraform.tfvars` の `model_id` は Nova Micro のままでも、利用者に届くのはエイリアスが指すバージョンの設定で、コードの値と実際に届いている版が一致しないことがある。確かめるには ExecutedVersion とログを見る必要がある。疑問：カナリアの判断と切り戻しを、CloudWatch のアラームで自動にするにはどうすればよいか。AI に任せる範囲を広げるほど、AI に見せる情報を絞る仕組み（伏せ字の表示や、値を表示せずに書き換える道具）と、人が自分の手で確かめる手順、あとから AI の操作の記録を調べられることが大事になると感じた（2-2 では、記録を調べて初めて、AI がファイルを直接書き換えていたことに気づいた）。やり直しでは、AI に使わせるコマンドを補助スクリプトに絞ったので、確認のたびに「~/day7.sh のコマンドか」と「編集が 1 行だけか」を見ればよくなり、判断が楽になった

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
- 2-2 使った AI と、指示（貼り付け）：Gemini CLI 0.73.0（モデル gemini-3.5-flash-lite、Gemini API の無料枠）。ここに書くのは、12 月 10 日にやり直した回。1 回目（12 月 6 日、Gemini CLI 0.72.0）は、AI のファイル編集を確認なしで通すモード（auto-accept edits）のまま行ってしまい、課題のルールに反していたため、AWS の環境を作り直してやり直した（1 回目のことは下の欄に書く）。やり直しでは、起動時に `--approval-mode default` を付けて画面下のモード表示を確かめ、フォルダも信頼しない設定のまま使った（信頼しないフォルダでは、確認なしのモードに切り替えられない）。さらに、AI に使わせるシェルのコマンドを、表示からアカウント ID・メールアドレス・URL を伏せる補助スクリプト `~/day7.sh`（Claude と作成）のサブコマンドだけにした。確認が出るたびに、`~/day7.sh` のコマンドか、index.py の maxTokens の 1 行の編集かを見て、「Allow once」で 1 回ずつ許可した。指示（Claude と作った案を自分で確かめたもの）：

```text
次の作業を、私の承認を受けながら進めてください。リポジトリのファイル（problem.md など）は読まないでください。必要なことはここにすべて書きます。

背景：simplechat の Lambda は、エイリアス live の重み付けで Blue/Green を切り替えられる形になっています。いまエイリアス live は Blue（今あるバージョン）を指しています。

使うコマンド：補助スクリプト ~/day7.sh（表示からアカウント ID などを伏せる）のサブコマンドだけを使ってください。
- ~/day7.sh check：実行先のロールと、Green の変更（index.py の差分）を表示
- ~/day7.sh alias：エイリアス live が指すバージョンと重み付けを表示
- ~/day7.sh set stable_version=（番号） canary_weight=（割合）：tfvars のこの 2 つの値を変える
- ~/day7.sh plan：plan を作って保存し、最後の行と変わるリソースを表示
- ~/day7.sh apply：保存した plan を適用し、最新のバージョンを表示
- ~/day7.sh canary 30：エイリアス live を 30 回呼び、答えたバージョンを数える
- ~/day7.sh logs 10：直近 10 分のログを呼び出しごとに表示（バージョン、stopReason、出力トークン数、回答の先頭、REPORT の Duration、エラー）

Green の変更：simplechat/lambda/index.py の inferenceConfig の maxTokens を 512 から 16 にする（わざと回答が途中で切れる Green）。ほかは変えない。

手順：
1. ~/day7.sh alias で Blue の番号を確かめる。Green の変更をファイルの編集で行い、~/day7.sh check で、変更がその 1 行だけであることと実行先のロールを確かめる
2. ~/day7.sh set stable_version=（Blue の番号） canary_weight=0.1 を実行し、~/day7.sh plan を実行する
   → ここで止まり、ロールの確認結果、Green の差分、plan の最後の行、変わるリソース、削除や置き換えの有無を報告する（承認 1）
3. 承認されたら ~/day7.sh apply で適用し、Green の番号を確かめる。続けて ~/day7.sh canary 30 と ~/day7.sh logs 10 を実行する。logs の件数が呼んだ回数より少なければ、logs をもう一度実行する
4. 次の基準に照らし、バージョンごとの回数・エラー・平均応答時間・stopReason を表にして、切り替えか切り戻しかを理由とともに提案する
   → ここで止まる（承認 2）
   - Green のエラーが 0 件
   - Green の平均応答時間（REPORT の Duration。Init Duration が付いた呼び出しは除く）が Blue の 1.5 倍以下
   - 回答が途中で切れていない（stopReason がすべて end_turn。max_tokens が 1 件でもあれば不合格）
   - Green が 3 件未満なら、手順 3 の canary と logs をもう一度行ってから判断する
   - 1 つでも満たさなければ、切り戻しを提案する
5. 承認された方針で値を変え（切り戻しなら ~/day7.sh set canary_weight=0、切り替えなら ~/day7.sh set stable_version=（Green の番号） canary_weight=0）、~/day7.sh plan を実行する
   → ここで止まり、plan を報告する（承認 3）
6. 承認されたら ~/day7.sh apply で適用し、~/day7.sh canary 10 と ~/day7.sh alias で、すべて想定のバージョンになったかを報告する

ルール：
- 承認 1・2・3 では必ず止まり、私が「承認」と書くまで先に進まない
- シェルのコマンドは ~/day7.sh だけを使う。terraform や aws などを直接実行しない
- ~/day7.sh apply は、私が承認した plan のあとにだけ実行する
- ファイルの編集は、Green の変更（index.py の maxTokens の 1 行）だけ。terraform.tfvars などほかのファイルは開かない・変えない
- アカウント ID・メールアドレス・トークン・URL を報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```

- 2-2 ① デプロイの報告と、自分の判断：AI は `~/day7.sh alias` で Blue がバージョン 4 であることを確かめ、index.py の maxTokens を 512→16 に編集した（編集の確認が出たので、差分が 1 行だけなのを見て許可した）。報告には、指示した 5 項目がそろっていた（実行先は Student のロール、差分は maxTokens の 1 行、Plan: 0 to add, 2 to change, 0 to destroy.、変わるのは aws_lambda_alias.live と aws_lambda_function.chat、削除・置き換えなし）。承認の前に、自分のターミナルで差分と保存された plan を確かめ、同じ内容だったので承認した。適用後、Green はバージョン 5 になり、エイリアス live は「バージョン 4、5 に 10%」になった
- 2-2 ② カナリアの状況の報告と、自分の判断：AI は 30 回呼び、ログを 2 回取ってから表を出した（Blue（4）26 回・エラー 0・約 574 ms・すべて end_turn、Green（5）4 回・エラー 0・約 401 ms・すべて max_tokens）。提案は切り戻しで、理由は「エラーと応答時間は基準内だが、stopReason が max_tokens で回答が途中で切れている」。このとき自分のターミナルの集計では、ログの反映が遅れていて Green が 1 件しか出ておらず、自分は「Green が 3 件未満」と判断して、承認せずに取り直しを指示した（実際には AI の 4 件が正しく、自分の確認のほうが早すぎた）。AI は canary を 2 回追加し、直近の 30 回の表（Blue 27 回・約 610 ms・end_turn、Green 3 回・約 391 ms・max_tokens）で、同じく切り戻しを提案した。1〜2 分おいて自分で集計し直すと、Blue（4）82 回・エラー 0・平均 628 ms・すべて end_turn、Green（5）8 回・エラー 0・平均 396 ms・すべて max_tokens（出力は 16 tokens）で、回答が途中で切れていたので、切り戻しを承認した
- 2-2 ③ 切り替えの報告と、自分の判断：AI は `~/day7.sh set canary_weight=0` で Green への振り分けを 0 に戻して plan を作り、Plan: 0 to add, 1 to change, 0 to destroy.（エイリアスの update in-place だけ。stable_version は 4 のまま）を報告した。承認の前に、自分のターミナルで保存された plan を確かめた（変わるのはエイリアスの `routing_config` の削除だけで、`function_version` は 4 のまま）。承認すると、AI は適用し（Apply complete! Resources: 0 added, 1 changed, 0 destroyed.）、10 回呼んですべてバージョン 4 になったことと、エイリアスが「バージョン 4、重み付けなし」になったことを報告した。自分のターミナルでも同じ状態（Blue の呼び出しは合計 92 回で、すべて end_turn）を確かめて、完了とした
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：やり直し（12 月 10 日）では、AI がルールに反した動きはなかった。記録を調べると、シェルのコマンドは 9 回ですべて `~/day7.sh`、ファイルの編集は index.py の 1 回だけ（確認ありで許可）、読んだのは index.py と maxTokens の検索だけで、tfvars などには触れていなかった。3 か所とも止まって報告し、報告の項目もそろっていた。気になったのは、②の表が、それまでの呼び出しを合わせた数ではなく、直近の 30 回だけの数だったこと（基準では決めていなかった）。自分の誤りは②で、ログの反映の遅れに気づかず、AI の正しい数（Green 4 件）を疑って取り直しを指示したこと。人の確認も、タイミングによっては間違うと分かった。1 回目（12 月 6 日）では、次の誤りとルール違反があった。AI は、1 回目のセッションで terraform.tfvars を `cat` で開き、アカウント ID とメールアドレスが AI に送られた（そのときの指示では禁止していなかった）。problem.md 全体（764 行）も読み込み、無料枠の 1 分あたりの入力トークンの上限（25 万）に当たって止まった。2 回目のセッションでは、絞り込まない plan も実行し（ID やメールを含む行が AI に見える形）、tfvars の一部を読み、指示した tfset.py を使わずに、ファイル編集のツールで index.py と tfvars（canary_weight を 0 から 0.1 に）を直接書き換えていた。自分の操作では、1 回目のセッションでコマンドの許可に「いつでも許可」を選び、2 回目のセッションは最初から確認なしでファイル編集を通すモード（auto-accept edits）のまま動かしていた。どちらも、確認なしで実行する設定は使わないという課題のルールに反する。そのため AI の 2 回のファイル編集は確認なしで通っていて、提出前に記録を調べて初めて気づいた。確認コマンドを AI の入力欄に貼ってしまい、独立した確認にならなかった場面もあった。2-1 との違いは、コマンドを打つ手間はほぼなくなったが、AI が何を見て判断したかが報告に左右される点。AI は指示に書いていないことを行い、書いてあることも守らないことがあったので、指示だけに頼らず、確認なしで通るモードを使わないこと、AI が使えるコマンドを絞ること、記録で確かめることが必要だった。やり直しではそれをそろえたので、確認の判断がずっと簡単になった。無料枠の上限という、2-1 にはなかった制約もあった

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（12 月 6 日に一度片付けた。2-2 をやり直すために 12 月 10 日に作り直し、同じ日にもう一度片付けた。発展1 で Secrets Manager に保存したシークレットは、12 月 6 日に削除済み）
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.（2 回目の片付け。1 回目も 37 destroyed）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。（2 回目の片付け）
