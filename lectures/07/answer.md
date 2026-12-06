# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`

STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
+ resource "aws_lambda_function" "chat" {
    + filename                       = "./.build/chat_lambda.zip"
    + function_name                  = "simplechat-chat"
    + handler                        = "index.lambda_handler"
    + memory_size                    = 128
    + package_type                   = "Zip"
    + publish                        = false
    + region                         = "us-east-1"
    + reserved_concurrent_executions = -1
    + runtime                        = "python3.14"
    + timeout                        = 30

    + environment {
        + variables = {
            + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
            + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
          }
      }
  }
```

STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`

STEP 4 の `cloudfront_distribution_id`：`E1GXO9ZRJWKJ7Z`

STEP 5 のログイン前の API の結果（`curl` の1行目）：`HTTP/2 401`

STEP 5 の Lambda のログ（STEP 5 の手順7のコマンドで表示された行）：

```text
2026-12-03T09:54:30.252000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-03T09:54:32.824000+00:00 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<SHARED_ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-03T09:54:34.135000+00:00 Bedrock response: {"output":{"message":{"content":[{"text":"日本の首都は、東京です。"}],"role":"assistant"}},"stopReason":"end_turn","usage":{"inputTokens":11,"outputTokens":9,"totalTokens":20,"cacheReadInputTokenCount":0,"cacheWriteInputTokenCount":0}}
2026-12-03T09:54:34.154000+00:00 REPORT Duration: 5714.06 ms Billed Duration: 6015 ms Memory Size: 128 MB Max Memory Used: 92 MB Init Duration: 300.52 ms
```

気づき・疑問：Terraform の plan を確認することで、適用前に作成対象のリソース、変更件数、Lambda の実行環境や権限を確認できた。未認証で API を呼び出すと 401 が返り、Cognito による認証が機能していることも確認した。また、自分の AWS アカウントでは Bedrock の利用時に `ThrottlingException` が発生したが、アプリでは講義用の共有 Bedrock に自動的に切り替わり、正常に回答が生成された。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

どこまで進んだか：発展1

やったこと：演習でデプロイしたチャットアプリについて、動作ログ、未認証時のAPIの応答、Terraformのstateに記録されたリソース及び各サービスの料金を確認し、動作、公開範囲、構成及び月額費用を整理した。

基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2は下の欄に書きます）：

#### 動作

CloudFrontのURLからログインし、「日本の首都を一文で答えてください。」と質問したところ、「日本の首都は東京です。」との回答が返った。Lambdaのログで確認した結果は、次のとおりである。

```text
実行時刻（UTC）：2026-12-04 08:10
実行時刻（日本時間）：2026-12-04 17:10
使用モデル：us.amazon.nova-lite-v1:0
入力トークン数：11
出力トークン数：8
合計トークン数：19
終了理由：end_turn
実行時間：4967.83 ms
課金対象時間：5289 ms
メモリ：128 MB
最大メモリ使用量：92 MB
初期化時間：320.89 ms
```

自分のAWSアカウントではBedrockの利用時に `ThrottlingException` が発生したため、講義用の共有Bedrockへ自動的に切り替わった。その後、Amazon Nova Liteから正常に回答が返った。

#### 公開範囲

画面のURLはインターネットからアクセスできるが、チャット機能を利用できるのは、`allowed_emails` に設定され、Cognitoに登録された利用者のみである。画面からの自由なサインアップはできない。

API Gatewayの `POST /chat` はCognitoによる認証を必要とする。認証トークンを付けずにAPIを呼び出すと `401 Unauthorized` が返り、Lambdaは実行されないことを確認した。また、画面ファイルを保存するS3バケットはパブリックアクセスを禁止しており、CloudFrontのOrigin Access Controlを介して配信する構成である。

#### 構成

画面ファイルはS3に保存し、CloudFrontを通じて配信する。利用者認証にはCognitoを使用し、認証後に画面から送信した質問はAPI Gatewayの `POST /chat` を経由してLambdaに渡される。LambdaはAmazon BedrockのAmazon Nova Liteを呼び出して回答を生成し、実行ログをCloudWatch Logsに保存する。LambdaにはIAMロールを割り当て、Bedrockのモデル呼出し及びログ出力に必要な権限を付与している。

主なTerraformリソースと役割は、次のとおりである。

| 役割 | AWSサービス | 主なTerraformリソース |
|---|---|---|
| 画面の配信 | CloudFront | `aws_cloudfront_distribution.website` |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_object.frontend`、`aws_s3_object.index_html`、`aws_s3_object.config_js` |
| S3への安全なアクセス | CloudFront OAC、S3 | `aws_cloudfront_origin_access_control.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website` |
| 利用者認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| APIの入口と認証 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_resource.chat`、`aws_api_gateway_stage.prod` |
| アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway` |
| Bedrockの呼出権限 | IAM | `aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock` |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

#### 月額試算

利用者100人が1人当たり1日10回、月20日利用すると仮定し、月間質問数を次のとおり20,000回とした。

```text
100人 × 10回/日 × 20日/月 ＝ 20,000回/月
```

今回のログでは、1回の質問に対して入力11トークン、出力8トークンであった。Amazon Nova Liteのオンデマンド料金を、入力100万トークン当たり0.06米ドル、出力100万トークン当たり0.24米ドルとして計算した。

```text
入力料金：
20,000回 × 11トークン ÷ 1,000,000 × 0.06米ドル
＝ 0.0132米ドル

出力料金：
20,000回 × 8トークン ÷ 1,000,000 × 0.24米ドル
＝ 0.0384米ドル

推論料金の合計：
0.0132米ドル ＋ 0.0384米ドル
＝ 0.0516米ドル/月
```

したがって、Bedrockの推論料金は月額約0.052米ドルである。これは推論料金のみであり、Lambda、API Gateway、CloudFront、S3及びCloudWatch Logsにも利用量に応じた料金が発生する。

今回観測したLambdaの課金対象時間5.289秒、割当メモリ128 MBを用いて計算すると、無料利用枠適用前のLambda料金は、実行時間料金が約0.220米ドル、リクエスト料金が約0.004米ドル、合計約0.224米ドル/月である。API GatewayのREST API料金は、20,000回で約0.070米ドル/月となる。

ビルド済みの静的画面は合計1,101,008バイト、約1.05 MiBであるため、S3の保存料金はごく小さい。CloudFrontとCloudWatch Logsの料金は、画面の表示回数、利用者の地域、キャッシュの利用状況及びログ量によって変動する。

なお、今回の試算は短い一問一答を前提としている。会話を継続すると、それまでの会話履歴も入力に含まれるため、実運用では入力トークン数及び推論料金が今回の試算より増える可能性がある。また、料金は無料利用枠を適用する前の概算である。

AI ツールを使った箇所と、自分で確かめた範囲：Copilotを使用して、作業手順の確認、Terraformのstate一覧とログの整理、料金計算及び `answer.md` の記載案の作成を行った。AWSへのログイン、Terraformのplan、アプリへのログインと質問、未認証APIの呼出し、Lambdaログの取得、Terraformのstate確認及び各コマンドの実行結果の確認は自分で行った。

気づき・疑問：Terraformのstateから、画面配信、認証、API、処理及びログに対応するAWSリソースを確認できた。また、公開URLを知っていることと、チャット機能を利用できることは異なり、API GatewayとCognitoによって未認証のアクセスが拒否されることを確認した。今回のような短い一問一答ではBedrockの推論料金は小さい一方、会話履歴の増加、Lambdaの待ち時間、画面配信量及びログ量も含めて費用を見積もる必要があると理解した。

### 実装の記録

変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。モデルの変更がTerraformのplanにどのような差分として表示され、同じ質問への回答内容、トークン数及び実行時間にどのような違いが生じるかを確認するためである。

plan の差分（最後の行と、変わるリソース）：

```text
# aws_lambda_function.chat will be updated in-place
~ resource "aws_lambda_function" "chat" {
    ~ environment {
        ~ variables = {
            ~ "MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
          }
      }
  }

Plan: 0 to add, 1 to change, 0 to destroy.
```

変更対象は `aws_lambda_function.chat` の環境変数 `MODEL_ID` のみであり、Lambdaは置換されず、in-placeで更新された。リソースの追加及び削除はなかった。

変更の前後の結果（同じ質問での違い）：

「日本の首都を一文で答えてください。」という同じ質問を、変更前後に送信した。

| 項目 | Nova Lite（変更前） | Nova Micro（変更後） |
|---|---:|---:|
| 入力トークン数 | 11 | 11 |
| 出力トークン数 | 8 | 46 |
| 合計トークン数 | 19 | 57 |
| 実行時間 | 4,967.83 ms | 6,002.47 ms |
| 課金対象時間 | 5,289 ms | 6,341 ms |
| 最大メモリ使用量 | 92 MB | 92 MB |
| 初期化時間 | 320.89 ms | 337.92 ms |
| 終了理由 | `end_turn` | `end_turn` |

Nova Liteは「日本の首都は東京です。」と簡潔に回答した。一方、Nova Microは「日本は東京を首都としています。」と回答した後、東京の位置付けや観光スポットも補足した。この1回の試行では、Nova Microは「一文で」という指示に対して情報を多く追加し、Nova Liteより出力トークン数が38多く、実行時間も約1.03秒長かった。ただし、単一試行の結果であるため、モデル間の一般的な性能差を示すものではない。

戻し方と、戻した結果：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻し、`terraform plan -out=day7.tfplan` を実行した。planでは、`aws_lambda_function.chat` の環境変数 `MODEL_ID` のみがNova MicroからNova Liteへin-placeで更新され、`Plan: 0 to add, 1 to change, 0 to destroy.` となることを確認した。その後、保存したplanを適用し、画面から質問して、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻ったこと及び回答が正常に生成されたことを確認した。最後に `terraform plan` を実行し、`No changes. Your infrastructure matches the configuration.` と表示されることを確認した。

### 発展1の記録

接続先と、使ったモデル：接続先を Amazon Bedrock から Gemini API の generateContent エンドポイントへ変更し、モデルには gemini-3.5-flash-lite を使用した。

API の仕様（認証・リクエストとレスポンスの形）：Gemini APIへのリクエストはHTTPSのPOSTで送信し、APIキーを x-goog-api-key ヘッダーに設定した。リクエスト本文では、会話履歴を contents の配列として渡し、各発言の本文を parts[].text に格納した。画面側の会話履歴ではアシスタントの役割を assistant としているが、Gemini APIへ送信するときだけ model に変換した。生成条件は generationConfig に設定し、maxOutputTokens を512、temperature を0.7、topP を0.9とした。回答本文は candidates[0].content.parts[0].text、終了理由は candidates[0].finishReason、トークン数は usageMetadata から取得した。

~~~text
リクエストの概略：
POST /v1beta/models/gemini-3.5-flash-lite:generateContent
x-goog-api-key: <APIキー>
Content-Type: application/json

{
  "contents": [
    {
      "role": "user",
      "parts": [
        {
          "text": "桃太郎の話を3行で教えてください。"
        }
      ]
    }
  ],
  "generationConfig": {
    "maxOutputTokens": 512,
    "temperature": 0.7,
    "topP": 0.9
  }
}
~~~

API キーの渡し方：APIキーをコード、Terraform変数又はLambdaの環境変数へ直接記載せず、AWS Secrets Managerの simplechat/gemini-api-key にAWS CLIで保存した。Terraformではシークレット値を取得せず、data.aws_secretsmanager_secret.gemini_api_key からARNだけを参照した。Lambdaの環境変数には GEMINI_SECRET_ARN としてARNを渡し、Lambdaの実行ロールには当該シークレットだけを対象とする secretsmanager:GetSecretValue の権限を追加した。Lambdaは初回呼出し時にSecrets ManagerからAPIキーを取得し、同じ実行環境内ではグローバル変数に保持して再利用する構成とした。この方法により、APIキーの値はTerraformのstateに保存されない。

観測した失敗と、その原因・修正の根拠：大きなAPIエラーは発生せず、Codespacesからの最小リクエスト及びLambdaからのリクエストはいずれも成功した。一方、当初はGemini APIのレスポンス全体をCloudWatch Logsへ記録したため、回答やトークン数に加えて thoughtSignature と responseId もログへ出力された。これらは動作確認に不要であり、将来レスポンスへ追加される情報まで記録する可能性もあるため、ログ出力を answer、finishReason、usageMetadata、modelVersion のみに限定した。修正後は thoughtSignature と responseId がログへ出力されないことを確認した。また、APIキーの実値、CloudFrontのURL及びAPI GatewayのURLがGitの差分に含まれていないことも確認した。

動作の結果（Lambda のログなど）：CloudFrontの画面から「桃太郎の話を3行で教えてください。」と送信したところ、Gemini APIから回答が正常に返った。Lambdaのログでは、使用モデルが gemini-3.5-flash-lite であること、HTTPエラーが発生していないこと及び次の利用量を確認した。

~~~text
使用モデル：gemini-3.5-flash-lite
終了理由：STOP
入力トークン数：11
出力トークン数：38
合計トークン数：49
Lambda実行時間：3493.15 ms
Lambda課金対象時間：3790 ms
メモリ：128 MB
最大メモリ使用量：92 MB
HTTPエラー：なし
APIキーのログ出力：なし
~~~

Terraformの初回planでは、Secrets Managerの読取権限を追加し、Lambdaのコード、環境変数及びモデルIDを変更するため、次の結果となった。

~~~text
Plan: 1 to add, 1 to change, 0 to destroy.
Apply complete! Resources: 1 added, 1 changed, 0 destroyed.
~~~

ログ出力を必要最小限にする修正では、Lambdaのコードだけがin-placeで更新され、次の結果となった。

~~~text
Plan: 0 to add, 1 to change, 0 to destroy.
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
~~~

元に戻した結果（発展2に進む場合。planの最後の行と、ログのUsing model）：LambdaコードとTerraform定義を発展1開始前の状態へ戻し、terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に戻した。planでは、Gemini用IAMポリシーだけが削除され、Lambdaのコード、GEMINI_SECRET_ARN及びMODEL_IDがBedrock用へin-placeで更新されることを確認した。

~~~text
Plan: 0 to add, 1 to change, 1 to destroy.
Apply complete! Resources: 0 added, 1 changed, 1 destroyed.
~~~

適用後、画面から「日本の首都を一文で答えてください。」と送信し、「日本国の首都は、東京です。」との回答が返った。Lambdaのログでは、使用モデルが us.amazon.nova-lite-v1:0、終了理由が end_turn、入力11トークン、出力10トークンであることを確認した。最後に terraform plan を実行し、No changes. Your infrastructure matches the configuration. と表示されることを確認した。Secrets Managerのシークレット本体はTerraform管理外であるため残しており、AWSを使い終える際の片付けで削除する。

### 発展2の記録

<!-- 発展2まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

2-1 判断の基準（Green を出す前に決めたもの）：

2-1 Green の変更：

2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

2-1 切り替えたか、切り戻したか、その理由：

2-1 切り戻しにかかった時間：

2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：

2-2 使った AI と、指示（貼り付け）：

2-2 ① デプロイの報告と、自分の判断：

2-2 ② カナリアの状況の報告と、自分の判断：

2-2 ③ 切り替えの報告と、自分の判断：

2-2 AI の誤り・ルールに反した動き、自分で行った2-1との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

片付けの状況：済

`terraform destroy` の最後の行：Apply complete! Resources: 0 added, 0 changed, 36 destroyed.

state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。

発展1で作成したSecrets Managerのシークレット `simplechat/gemini-api-key` も削除し、`ResourceNotFoundException` により存在しないことを確認した。