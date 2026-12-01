# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2RGU7IC4FK34I`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：


```text
2026-12-01T01:59:20.065000+00:00 2026/12/01/[$LATEST]6766d2b5f35745238c25d90597a09ed3 Using model: us.amazon.nova-lite-v1:0
2026-12-01T01:59:20.929000+00:00 2026/12/01/[$LATEST]6766d2b5f35745238c25d90597a09ed3 Bedrock response: {"output": {"message": {"content": [{"text": "AWS（Amazon Web Services）は、Amazonが提供するクラウドコンピューティングサービスの総称です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 26, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T01:59:20.946000+00:00 2026/12/01/[$LATEST]6766d2b5f35745238c25d90597a09ed3 REPORT RequestId: 7cb1fb90-8b11-400b-922b-df101ee9334e Duration: 2816.19 ms Billed Duration: 3174 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 357.78 ms
```

- 気づき・疑問：
     Terraform の plan を確認してから apply することで、AWS 上に作成されるリソースと削除の有無を事前に確認できた。今回は `36 to add, 0 to change, 0 to destroy` であることを確認してから適用した。実際のチャットでは Amazon Nova Lite が使用され、CloudWatch Logs から input 11 tokens、output 26 tokens、total 37 tokens、Lambda の実行時間 2816.19 ms を実測できた。また、未ログイン状態で API を直接呼ぶと HTTP 401 となり、認証されていないアクセスが拒否されることも確認できた。
## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2-2
- やったこと：
  - 基礎：AWS上へSimple Chatをデプロイし、Cognito認証後のチャット、未認証APIへのアクセス制御、Lambdaログを確認した。
  - 実装：モデルをNova LiteからNova Microへ1か所だけ変更し、plan確認、再デプロイ、同一質問による比較、Nova Liteへの復元まで行った。
  - 発展1：LLM接続先をAmazon BedrockからGemini APIへ変更し、AWS Secrets Manager経由でAPIキーを渡してLambdaからの呼び出しを確認した。その後Bedrock版へ戻した。
  - 発展2-1：Lambda Versionと`live`エイリアスを使用してBlue/Green構成を作成し、90%/10%のカナリア、Greenへの全面切替、Blueへの切り戻しまで実施した。
  - 発展2-2：VS CodeのGitHub Copilot Agentに、maxTokensを512から16へ変更したGreenの作成、カナリア評価、切り戻しを実行させた。①デプロイ前、②カナリア評価後、③切り戻しplan適用前にAgentを停止させ、plan・ログ・実測結果を自分で確認して承認した。GreenはError 0件でBlueより高速だったが、stopReason = max_tokensとなり回答も途中で切れていたため、全面切替せずBlue Version 1へ切り戻した。切り戻し後は30回すべてVersion 1であることを確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：CloudFrontの公開画面からCognito認証後に質問を送信し、Amazon Nova Liteから回答が返ることを確認した。CloudWatch Logsでは`us.amazon.nova-lite-v1:0`、input 11 tokens、output 26 tokens、total 37 tokens、Lambda Duration 2816.19 ms、Max Memory Used 90 MBを実測した。
  - **公開範囲**：画面はCloudFront経由で配信され、チャットAPIはCognito認証が必要だった。未ログイン状態でAPIを直接呼び出した結果は`HTTP/2 401`であり、認証されていないアクセスが拒否されることを確認した。ログイン対象は`allowed_emails`で指定したアドレスに限定した。
  - **構成**：`terraform state list`から、画面配信はS3＋CloudFront、認証はCognito、APIはAPI Gateway、チャット処理はLambda、ログはCloudWatch Logsで構成されていることを確認した。LambdaからAmazon BedrockのNova Liteを呼び出すこともログで確認した。
  - **月額試算**：100人×10質問/日×20日＝20,000質問/月と仮定した。今回の1質問あたり実測値はinput 11 tokens、output 26 tokens。確認したNova Liteの単価（input $0.06/1M tokens、output $0.24/1M tokens）を用いると、inputは220,000 tokens/月で$0.0132、outputは520,000 tokens/月で$0.1248となり、推論部分は合計約**$0.138/月（約$0.14/月）**と試算した。これは今回の短い1往復と同程度の利用を仮定した値であり、会話履歴が増えれば入力トークン数も増える。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs等の料金は別途発生する。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - Microsoft Copilotを手順確認、Terraform差分の整理、実測結果の比較、`answer.md`の整理に使用した。
  - AWS CLI、Terraform、curl、CloudWatch Logsの各コマンドは自分でCodespaces上で実行し、plan/applyの件数、モデル名、トークン数、応答時間、Blue/Greenの実行回数、切り戻し時間を実際の出力で確認した。
  - 発展2-2ではVS CodeのGitHub Copilot Agentを使用し、Greenの変更、plan作成、カナリア試験、CloudWatch Logsの解析、切り戻しplan作成、適用後の確認を行わせた。Agentがコマンド実行を求めるたびに内容を確認し、Allow Onceで個別に許可した。特にterraform applyの前ではAgentを停止させ、planの件数、変更対象、destroy／replaceの有無、カナリアの実測結果、stopReason、回答内容を自分でも確認してから承認した。


- 気づき・疑問：
  Terraformではapply前のplan確認によって、意図しない削除や置き換えを防げることを実感した。特にBlue/GreenではLambda VersionとAliasを使うことで、古いVersionを残したまま一部の通信だけをGreenへ流し、問題時には短時間でBlueへ戻せた。一方、AIにインフラ操作を任せる場合はAI自身の利用可否やエラーも作業成立の条件になるため、AIの報告だけでなくplan・ログ・実際の実行結果を人が確認する必要があると感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  `terraform.tfvars`の`model_id`を`us.amazon.nova-lite-v1:0`から`us.amazon.nova-micro-v1:0`へ変更した。1か所だけの設定変更で影響範囲をplanから確認しやすく、同一質問によるモデル間比較が可能なため選択した。
- plan の差分（最後の行と、変わるリソース）：
  `Plan: 0 to add, 1 to change, 0 to destroy.`  
  `aws_lambda_function.chat`がupdate in-placeとなり、環境変数`MODEL_ID`のみが`us.amazon.nova-lite-v1:0`から`us.amazon.nova-micro-v1:0`へ変更された。
- 変更の前後の結果（同じ質問での違い）：
 「AWSとは何ですか？1文で説明してください。」を同じ条件で質問した。
  
  **Nova Lite**
  - inputTokens：11
  - outputTokens：26
  - totalTokens：37
  - Duration：2816.19 ms
  - Max Memory Used：90 MB
  
  **Nova Micro**
  - inputTokens：11
  - outputTokens：62
  - totalTokens：73
  - Duration：2861.31 ms
  - Max Memory Used：90 MB
  
  今回の1回の実測では入力トークン数は同じ11だったが、Nova Microはoutputが26から62 tokensへ増え、回答が長くなった。Durationは2816.19 msから2861.31 msとなり、今回の測定ではMicroが45.12 ms長かった。ただし、各モデル1回の測定結果であり、一般的な性能差とは判断していない。

- 戻し方と、戻した結果：
  `terraform.tfvars`の`model_id`を`us.amazon.nova-lite-v1:0`へ戻した。戻し用planは`Plan: 0 to add, 1 to change, 0 to destroy.`で、`MODEL_ID`のみMicroからLiteへ戻ることを確認してapplyした。
  
  `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  
  その後`terraform plan`で`No changes. Your infrastructure matches the configuration.`を確認し、再度質問してCloudWatch Logsで`Using model: us.amazon.nova-lite-v1:0`を確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  Gemini API、`gemini-3.5-flash-lite`を使用した。
- API の仕様（認証・リクエストとレスポンスの形）：
  HTTPSの`generateContent` APIを使用し、`x-goog-api-key`ヘッダーで認証した。リクエストは`contents`配列と`parts[].text`で発言を渡し、会話履歴では画面側の`assistant`をGeminiへ送るときだけ`model`へ変換した。回答は`candidates[0].content.parts[0].text`、トークン数は`usageMetadata`から取得した。
- API キーの渡し方：
  APIキーをコード、`terraform.tfvars`、Terraform stateへ平文で保存しないよう、AWS CLIからAWS Secrets Managerの`simplechat/gemini-api-key`へ保存した。TerraformではSecretのARNだけをLambda環境変数`GEMINI_SECRET_ARN`へ渡し、Lambda実行時に`secretsmanager:GetSecretValue`で取得した。
- 観測した失敗と、その原因・修正の根拠：
  Gemini APIへの接続については、Codespacesからの最小API呼び出し、およびLambda経由の呼び出しはいずれも成功し、今回の実測では400、401、403、404、429等のAPIエラーは観測しなかった。APIキーについては、コードやTerraform stateへ平文で残ることを避けるため、AWS Secrets Managerに保存し、LambdaにはSecretのARNのみを環境変数として渡す構成とした。
- 動作の結果（Lambda のログなど）：
  Codespacesからの直接APIテストでは、prompt 9 tokens、candidates 37 tokens、total 46 tokensだった。
    
  Lambda経由では、
  - `Using model: gemini-3.5-flash-lite`
  - promptTokenCount：12
  - candidatesTokenCount：41
  - totalTokenCount：53
  - Duration：3120.86 ms
  - Billed Duration：3477 ms
  - Max Memory Used：92 MB
  - finishReason：`STOP`
  
  を確認し、WebアプリからGeminiの回答が返ることも確認した。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  Gemini対応した`simplechat/lambda/index.py`と`simplechat/terraform/lambda.tf`を`git restore`で元へ戻し、`terraform.tfvars`の`model_id`も`us.amazon.nova-lite-v1:0`へ戻した。
  
  戻し用planは、
  `Plan: 0 to add, 1 to change, 1 to destroy.`
  
  であり、Gemini用IAMポリシーの削除、LambdaのBedrock版への更新、`GEMINI_SECRET_ARN`の削除を確認してから適用した。
  
  `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`
  
  その後`terraform plan`で`No changes. Your infrastructure matches the configuration.`を確認し、CloudWatch Logsで`Using model: us.amazon.nova-lite-v1:0`を確認した。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  1. GreenのErrorが0件であること。
  2. Greenの通常時DurationがBlueの2倍を超えないこと。
  3. Greenの回答が入力質問に沿っていること。
  4. Greenの実行が3件未満なら追加で30回呼び出すこと。
  5. `Init Duration`があるコールドスタートは通常時Duration比較から除外すること。
- 2-1 Green の変更：
  BlueをVersion 1／`us.amazon.nova-lite-v1:0`、GreenをVersion 2／`us.amazon.nova-micro-v1:0`とした。`live`エイリアスを使用し、最初はBlue 90%、Green 10%のカナリアとした。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - Version 2への全面切替：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - Version 1への切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  `live`エイリアスを30回呼び出した結果、
  - Version 1（Blue）：27回
  - Version 2（Green）：3回
  
  となり、実測でも90%／10%だった。
  
  ログでは、
  - Version 1：`us.amazon.nova-lite-v1:0`
  - Version 2：`us.amazon.nova-micro-v1:0`
  
  であることを確認した。GreenではErrorを観測せず、`stopReason`は`end_turn`だった。Greenのコールドスタートを除いたDurationは489.53 ms、431.02 msで、平均460.28 msだった。回答も`Hello`という入力に対して成立していた。
- 2-1 切り替えたか、切り戻したか、その理由：
  Greenは事前に定めた「Error 0件」「通常時DurationがBlueの2倍以内」「回答が入力に沿う」という基準を満たしたため、Version 2へ全面切替した。切替後に30回呼び出し、30回すべてVersion 2であることを確認した。その後、切り戻しの動作と所要時間を確認するためVersion 1へ切り戻し、再度30回呼び出して30回すべてVersion 1であることを確認した。
- 2-1 切り戻しにかかった時間：
  `time terraform apply day7.tfplan`で測定した`real`は**12.561秒**だった。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  今回はTerraformで管理されたplan/applyによる切り戻しまでを実施した。Terraformを通さない`aws lambda update-alias`による切り戻しと、その後のdrift確認は実施していない。
- 2-2 使った AI と、指示（貼り付け）：
  VS Code の GitHub Copilot Agent を使用した。

  Green の変更として、`simplechat/lambda/index.py` の `inferenceConfig.maxTokens` を `512` から `16` へ変更するよう指示した。

  判断基準は、
  1. Green の Error が 0 件
  2. Green の通常時 Duration が Blue の 2 倍を超えない
  3. Green の回答が途中で切れない
  4. Green の `stopReason` が `max_tokens` ではない
  5. Green の実行が 3 件未満なら追加で 30 回呼び出す
  6. `Init Duration` があるコールドスタートは通常時 Duration の比較から除外する

  とした。

  また、① Green のデプロイ前、② カナリア確認後、③ 切り替えまたは切り戻しの plan 適用前で必ず停止し、人が報告、plan、ログを確認して「承認」と入力するまで先へ進まないよう指示した。

  `terraform apply` には承認済みの `day7.tfplan` だけを使用し、`-auto-approve`、`terraform destroy`、`terraform state`、`force-unlock`、AWS設定変更などは禁止した。
- 2-2 ① デプロイの報告と、自分の判断：
  AI は AWS の実行先が Terraform で許可したアカウントと一致することを、アカウント ID を表示せずに確認した。リージョンも `us-east-1` であることを確認した。

  変更したファイルは `simplechat/lambda/index.py` のみで、`inferenceConfig.maxTokens` を `512` から `16` へ変更した。他のアプリコードは変更されていないことを確認した。

  Python 構文チェック、Terraform の format check・validate、差分確認はいずれも成功した。

  plan は、

  `Plan: 0 to add, 1 to change, 0 to destroy.`

  で、変更対象は `aws_lambda_function.chat` の in-place 更新のみだった。destroy／replace はなく、`stable_version = "1"`、`canary_weight = 0` であることも確認した。

  意図した 1 か所だけの変更であり、想定外の削除・置き換えもなかったため、保存済み `day7.tfplan` の適用を承認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：
  AI は新しい Green を Version 3 として発行し、`live` エイリアスを使って Blue／Green のカナリア配信を実施した。

  実測結果は、
  - Blue Version 1：51 回
  - Green Version 3：9 回
  - Blue Error：0 件
  - Green Error：0 件

  だった。

  コールドスタートを除いた平均 Duration は、
  - Blue：682.21 ms
  - Green：360.15 ms

  だった。

  Green は Error 0 件で、Duration も Blue の 2 倍以内だった。一方、ログを確認すると、
  - Blue の `stopReason`：`end_turn`
  - Green の `stopReason`：`max_tokens`

  だった。

  Green の実際の回答も、例として `"If you have any questions or need"` の途中で終了しており、回答の途中切れを確認した。

  このため、
  - 「Green の回答が途中で切れない」
  - 「Green の `stopReason` が `max_tokens` ではない」

  の 2 つの事前判断基準を満たしていないと判断した。

  Green は Error 0 件で Blue より高速だったが、回答品質の基準を満たさないため、Version 3 への全面切替は承認せず、AI が提案した Blue Version 1 への切り戻しを選択した。
- 2-2 ③ 切り替えの報告と、自分の判断：
  今回は Green への全面切替ではなく、Blue Version 1 への切り戻しを選択した。

  AI が作成した切り戻し plan は、

  `Plan: 0 to add, 1 to change, 0 to destroy.`

  で、変更対象は `aws_lambda_alias.live` のみだった。destroy／replace はなかった。

  設定は、
  - `stable_version = "1"`
  - `canary_weight = 0`

  で、カナリア重みを削除し、適用後はトラフィックを Version 1 へ 100% 戻す計画であることを確認した。

  内容が意図どおりであることを確認したため、保存済み `day7.tfplan` の適用を承認した。

  適用後に `live` エイリアスを 30 回呼び出した結果、
  - Version 1：30 件
  - その他の Version：0 件

  となり、カナリア重みも削除されていることを確認した。

  以上から、トラフィックが Blue Version 1 へ 100% 切り戻されたことを確認した。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  AI は指定した承認ポイントで作業を停止し、plan 適用前に人へ確認を求めた。`terraform destroy`、`terraform state`、`-auto-approve` など、禁止した操作は実行しなかった。

  Agent の開始時には、「申し訳ございません。問題が発生しました。」や `Execution failed: 400 The requested model is not supported.` というエラーが発生した。また、AWS の実行先確認では認証状態を取得できず一度停止したが、既存の AWS Profile `lec07` を指定することで処理を再開できた。

  2-1 では、自分で各段階の plan、`ExecutedVersion`、CloudWatch Logs、Duration、`stopReason`、切り戻し時間を直接確認して判断した。

  2-2 では AI が実行回数や Duration を集計しただけでなく、`stopReason` と実際の回答本文まで確認した。その結果、Green は Error 0 件かつ Blue より高速であっても、`max_tokens` により回答が途中で切れるため切り戻すべきだと提案した。

  AI の提案だけで判断せず、事前に設定した判断基準と実際の plan・ログを自分でも確認し、各段階で適用を承認した。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- 発展1で作成したSecrets Managerのsimplechat/gemini-api-key：削除済み
