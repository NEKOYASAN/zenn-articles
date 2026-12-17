---
title: "Cloudflare Workers の OIDC Bindings を試してみる"
emoji: "🔑"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["cloudflare", "cloudflareworkers", "oidc", "security", "aws"]
published: true
publication_name: "mierune"
---

Cloudflare から Workers 向けの OIDC Bindings（`federated_credentials` / `oidc_tokens`）が発表されました。

公式ブログのタイトルが「You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers」で、そのままなんですが「Worker 自身が見ないトークンなら漏洩させようがないよね」という話です。

https://blog.cloudflare.com/oidc-workers-bindings

Workers から AWS や GCP、Anthropic、OpenAI などの外部サービスを叩くとき、これまでは API キーやシークレットを環境変数に入れて使うのが普通だったと思いますが、それを GitHub Actions のように OIDC ベースで置き換えられるようになります。

## なにが嬉しいのか

これまで Workers から外部のクラウドや AI の API を呼ぶときは、AWS のアクセスキーID・シークレットや `sk-ant-...` のような長期有効な API キーを `wrangler secret` などで登録して、`env.API_KEY` 経由で取り出して使う構成が一般的でした。

ただ、長期のシークレットを環境変数に持つやり方はどうしても管理がつらくなっていきます。ローテーションも面倒ですし、アプリのバグでログに出してしまったり、依存している npm パッケージに悪意あるコードが紛れ込んだり、SSRF を踏んだりすると、そのままキーを抜かれてしまいます。

GitHub Actions のように OIDC で短命なトークンを発行すればいいのでは、となるところですが、普通の OIDC 連携だと Worker のコード内で JWT を受け取ってメモリ上に持つことになります。短命とはいえコードからトークンに触れる以上、ログや依存ライブラリ経由で抜かれる余地自体は残ってしまいます。

今回の Cloudflare のやり方が面白いのは、外部サービスとのトークン交換やリクエストの署名を Workers Binding 側（つまりプラットフォーム側）で全部やってしまうところです。

Worker のコードは `env.<BINDING>.fetch()` を呼ぶだけで、生の OIDC トークンもプロバイダーから返ってくる一時認証情報も Worker 側には一切入ってきません。

## 2つの Binding の使い分け

今回用意されている Binding は次の2種類です。

| Binding | 対象サービス | 使い方 | トークンを Worker コードが見るか |
| --- | --- | --- | --- |
| `federated_credentials` | AWS / GCP / Anthropic / OpenAI | `env.<BINDING>.fetch(...)` | 見ない（ランタイム側で交換・付与） |
| `oidc_tokens` | 独自バックエンド / Azure / Vault / Kubernetes など | `await env.<BINDING>.getToken()` | 見る（取得した JWT を自分で渡す） |

AWS・GCP・Anthropic・OpenAI といった対応プロバイダーを使う場合は、トークンがコードに触れない `federated_credentials` を使うのが推奨されています。

それ以外の独自 API や未対応のサービスにつなぎたいときは `oidc_tokens` を使う形になります。

## `federated_credentials` で外部サービスを叩く

まずは本命の `federated_credentials` から見ていきます。

対応しているプロバイダーは現時点で以下の4つです。

- AWS（`provider: "aws"`）
- Google Cloud（`provider: "gcp"`）
- Anthropic（`provider: "anthropic"`）
- OpenAI（`provider: "openai"`）

今回は AWS と Google Cloud だけ取り上げます

### AWS

AWS の場合は、引き受ける IAM Role の ARN とリージョンを指定します。

```ts:cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "my-worker",
    entrypoint,
    compatibilityDate: "2026-12-16",
    env: {
      ORDERS_AWS: bindings.federatedCredential({
        provider: "aws",
        roleArn: "arn:aws:iam::123456789012:role/orders-worker",
        region: "eu-west-1",
      }),
    },
  },
});
```

```json:wrangler.jsonc
{
  "name": "my-worker",
  "main": "src/index.ts",
  "compatibility_date": "2026-12-16",
  "federated_credentials": [
    {
      "binding": "ORDERS_AWS",
      "provider": "aws",
      "role_arn": "arn:aws:iam::123456789012:role/orders-worker",
      "region": "eu-west-1"
    }
  ]
}
```

Worker 側からは、この Binding に対してそのまま `fetch` するだけです。

```ts:src/index.ts
export default {
  async fetch(request, env, ctx): Promise<Response> {
    const url = "https://my-bucket.s3.eu-west-1.amazonaws.com/my-object.txt";
    return env.ORDERS_AWS.fetch(new Request(url, { method: "GET" }));
  },
} satisfies ExportedHandler<Env>;
```

裏側では、Worker の OIDC アイデンティティを15分間有効な AWS STS のセッショントークンに交換し、さらに送信リクエストを AWS SigV4 で自動署名してくれます。

Workers から S3 や Bedrock 、 Lambda などを叩くときに、アクセスキーを持たずに済むだけでなく SigV4 の署名処理までランタイムに任せられるのはかなり楽ですね。

ちなみに、S3 以外のサービス（Lambda Function URL や Lambda Invoke API など）に対して `POST` のように body 付きのリクエストを `fetch()` で直接送る場合は、body の SHA-256 ハッシュ（hex）を `X-Amz-Content-Sha256` ヘッダに付けておく必要があるので注意です。AWS SDK v3 を使って `requestHandler` に `env.<BINDING>.handle()` を渡す形であれば、そのあたりは SDK 側で計算してくれます。

https://developers.cloudflare.com/workers/configuration/federated-credentials-oidc/aws/

### Google Cloud

Google Cloud（`provider: "gcp"`）も Workload Identity Federation に対応していて、`serviceAccount` と `targetUrl` を指定することで、プライベートな Cloud Run サービスにサービスアカウントの ID トークンで認証してリクエストを送る、といった構成も組めます。

```ts:cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "my-worker",
    entrypoint,
    compatibilityDate: "2026-12-16",
    env: {
      ORDERS_GCP: bindings.federatedCredential({
        provider: "gcp",
        serviceAccount: "my-service-account@my-project.iam.gserviceaccount.com",
        targetUrl: "https://my-cloud-run-service-xyz.a.run.app",
      }),
    },
  },
});
```

```json:wrangler.jsonc
{
  "name": "my-worker",
  "main": "src/index.ts",
  "compatibility_date": "2026-12-16",
  "federated_credentials": [
    {
      "binding": "ORDERS_GCP",
      "provider": "gcp",
      "service_account": "my-service-account@my-project.iam.gserviceaccount.com",
      "target_url": "https://my-cloud-run-service-xyz.a.run.app"
    }
  ]
}
```

### 別のホストに送られない仕組み

`env.<BINDING>.fetch()` に好きな URL を渡せるなら「攻撃者が自分のサーバーの URL を渡せば認証ヘッダ付きのリクエストを受け取ってトークンを抜けるのでは？」と一瞬思いますが、そこはちゃんと Binding 側で制限がかかっています。

たとえば AWS の Binding だと、次のような制限があります。

- 送信先は HTTPS の `*.amazonaws.com`、`*.api.aws`、`*.on.aws` のみ
- `sts` や `sts-fips` へのリクエストはブロックされる（別のロールを引き受け直したり、生の認証情報を発行したりできないようにするため）
- コード側で付けた認証・署名ヘッダは無視され、Binding 側で取得した一時認証情報で SigV4 に署名し直される

GCP で `targetUrl` を指定した場合も、その URL へのリクエストしか送れません。

この辺りがプラットフォーム側で止めてくれるので、仮に SSRF っぽい挙動を踏んでも認証情報自体は抜けにくくなっています。

## 独自バックエンドや未対応サービス向けの `oidc_tokens`

自前の API サーバーや、Microsoft Azure・HashiCorp Vault・Kubernetes のように `federated_credentials` の組み込みプロバイダーに入っていないサービスへ接続したい場合は、`oidc_tokens` を使います。

```ts:cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "my-worker",
    entrypoint,
    compatibilityDate: "2026-12-16",
    env: {
      API_TOKEN: bindings.oidcToken({
        audience: "https://api.example.com",
      }),
    },
  },
});
```

```json:wrangler.jsonc
{
  "name": "my-worker",
  "main": "src/index.ts",
  "compatibility_date": "2026-12-16",
  "oidc_tokens": [
    {
      "binding": "API_TOKEN",
      "audience": "https://api.example.com"
    }
  ]
}
```

コード内では `getToken()` を呼んで短命の JWT を受け取り、自分でヘッダに付けて送信します。

```ts:src/index.ts
export default {
  async fetch(request, env, ctx): Promise<Response> {
    const token = await env.API_TOKEN.getToken();

    return fetch("https://api.example.com/v1/data", {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    });
  },
} satisfies ExportedHandler<Env>;
```

### バックエンド側で検証するときの注意点

発行される JWT は Cloudflare がアカウント単位の Issuer で署名しています。検証側は JWKS エンドポイントから公開鍵を取ってきて検証する流れです。

- Issuer (`iss`)：`https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>`
- JWKS URL：`https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>/.well-known/jwks.json`
- Subject (`sub`)：
  - 本番デプロイ：`worker:<WORKER_ID>`
  - Preview デプロイ：`worker:<WORKER_ID>:preview:<PREVIEW_ID>`

正しく検証するためにもドキュメントでいくつか注意が書かれています。実際に使うときはドキュメントを確認しておきましょう！

https://developers.cloudflare.com/workers/runtime-apis/bindings/oidc-tokens/

## 実際に AWS Lambda と連携して試してみる

Cloudflare Workers から `AWS_IAM` 認証を付けた AWS Lambda を、アクセスキーなしで実際に叩いてみました。

今回使った CloudFormation テンプレートと Workers 側のコードは以下のリポジトリに置いてありますので、全体のコードを見たいかたはこちらからどうぞ！

https://github.com/NEKOYASAN/oidc-workers-aws-lambda-example

Workers 側は `cf` CLI と `cloudflare.config.ts` で組んで、AWS 側は CloudFormation で Cloudflare 用の OIDC Provider・IAM Role・`AWS_IAM` 認証の Lambda Function URL・Node.js 22 の Lambda 関数を作っています。

比較しやすいように、Worker には次の3つのパスを生やしました。

- `/function-url` (`env.AWS.fetch()` で Lambda Function URL の `*.on.aws` を叩く)
- `/invoke-api` (`env.AWS.fetch()` で Lambda Invoke API の `lambda.<region>.amazonaws.com` を叩く)
- `/unauthenticated` (普通の `fetch()` で Function URL を叩く。403 になるはず)

### 1. 先に Worker を仮デプロイして Worker ID を取る

AWS 側の IAM Role の Trust Policy に `worker:<WORKER_ID>` を書く必要があるんですが、Worker ID は初回デプロイ時に決まります。なので最初は `AWS` Binding なしの状態で1回だけ `cf deploy` しておきます。

デプロイできたら、`cf workers get` と `cf accounts list` で Worker ID と Cloudflare の Account ID を確認します。

```shell:Terminal
$ pnpm run deploy
$ pnpm exec cf workers get oidc-aws-lambda-demo
{
  "id": "0123456789abcdef0123456789abcdef",
  "name": "oidc-aws-lambda-demo",
  ...
}

$ pnpm exec cf accounts list
[
  {
    "id": "fedcba9876543210fedcba9876543210",
    "name": "nekoyasan",
    ...
  }
]
```

### 2. AWS 側に OIDC Provider・IAM Role・Lambda をデプロイする

AWS 側ではまず、Issuer URL を `https://oidc.cloudflare.com/accounts/<CLOUDFLARE_ACCOUNT_ID>/federated`、Audience（`ClientIdList`）を `sts.amazonaws.com` として IAM OIDC Provider を登録します。

IAM Role の Trust Policy はこんな感じです。

```json:trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.cloudflare.com/accounts/<CLOUDFLARE_ACCOUNT_ID>/federated"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.cloudflare.com/accounts/<CLOUDFLARE_ACCOUNT_ID>/federated:aud": "sts.amazonaws.com",
          "oidc.cloudflare.com/accounts/<CLOUDFLARE_ACCOUNT_ID>/federated:sub": "worker:<WORKER_ID>"
        },
        "Bool": {
          "sts:RoleAuthorizedByIdp": "true"
        }
      }
    }
  ]
}
```

`oidc_tokens` 用の Issuer とは別で末尾に `/federated` が付くのと、`Bool` 条件に `sts:RoleAuthorizedByIdp: "true"` を入れるのがハマりやすいところですかね。

権限ポリシーには対象の Lambda ARN に対して `lambda:InvokeFunctionUrl` と `lambda:InvokeFunction` を付けてあります。Lambda 側では、Function URL 経由で来たときに `event.requestContext.authorizer.iam` をそのまま JSON で返すようにして、どの IAM Role として認証されたか見えるようにしました。

### 3. `cloudflare.config.ts` に Binding を足して再デプロイする

AWS 側のデプロイで出てきた IAM Role の ARN と Lambda Function URL を `cloudflare.config.ts` に設定します。

```ts:cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "oidc-aws-lambda-demo",
    entrypoint,
    compatibilityDate: "2026-12-16",
    env: {
      AWS_REGION: bindings.text("ap-northeast-1"),
      LAMBDA_FUNCTION_NAME: bindings.text("cf-oidc-demo-lambda"),
      LAMBDA_FUNCTION_URL: bindings.text("https://<id>.lambda-url.ap-northeast-1.on.aws/"),
      AWS: bindings.federatedCredential({
        provider: "aws",
        roleArn: "arn:aws:iam::123456789012:role/cf-oidc-demo-lambda-worker-role",
        region: "ap-northeast-1",
      }),
    },
  },
});
```

Worker 側から Lambda Function URL を POST で叩く部分はこんな感じです。上で触れたとおり、`POST` で body を送るので `x-amz-content-sha256` ヘッダを付けています。

```ts:src/index.ts
async function sha256Hex(payload: string): Promise<string> {
  const bytes = new TextEncoder().encode(payload);
  const digest = await crypto.subtle.digest("SHA-256", bytes);
  return Array.from(new Uint8Array(digest), (b) => b.toString(16).padStart(2, "0")).join("");
}

// /function-url のハンドラ部分
const payload = JSON.stringify({
  message: "Hello from Cloudflare Workers via OIDC federated_credentials!",
  calledAt: new Date().toISOString(),
  callerPath: url.pathname,
});

const res = await env.AWS.fetch(new URL(env.LAMBDA_FUNCTION_URL), {
  method: "POST",
  headers: {
    "content-type": "application/json",
    "x-amz-content-sha256": await sha256Hex(payload),
  },
  body: payload,
});
```

この状態で `cf deploy` すると、Binding の一覧に `Federated Credential` としてちゃんと表示されました。

```shell:Terminal
$ cf deploy
🍊☁️  cf · v1.1.0
─────────────────
...
├  Deploy
│  Total Upload: 3.44 KiB / gzip: 1.17 KiB
│  Your Worker has access to the following bindings:
│  Binding                     Resource
│  env.AWS                     Federated Credential
│    aws, arn:aws:iam::123456789012:role/cf-oidc-demo-lambda-worker-role
│  env.AWS_REGION              Environment Variable
│    "ap-northeast-1"
│  env.LAMBDA_FUNCTION_NAME    Environment Variable
│    "cf-oidc-demo-lambda"
│  env.LAMBDA_FUNCTION_URL     Environment Variable
│    "https://<id>.lambda-url.ap-northeast-1..."
│
│  Uploaded oidc-aws-lambda-demo (2.60 sec)
│  Deployed oidc-aws-lambda-demo triggers (0.58 sec)
│    https://oidc-aws-lambda-demo.nekoyasan.workers.dev
◆  Deploy complete
```

### 4. 叩いてみる

デプロイできたので、それぞれのパスを `curl` で叩いて確認します。

`/function-url` を叩くとこんな感じで返ってきました。

```shell:Terminal
$ curl -s "https://oidc-aws-lambda-demo.nekoyasan.workers.dev/function-url" | jq
{
  "ok": true,
  "invokedVia": "function-url",
  "timestamp": "2026-12-17T16:14:54.925Z",
  "functionName": "cf-oidc-demo-lambda",
  "awsRequestId": "71395b4e-42db-4744-8dfc-5a7da1afb486",
  "iamAuthorizer": {
    "accessKey": "ASIAXXXXXXXXXXXXXXXX",
    "accountId": "123456789012",
    "callerId": "AROAXXXXXXXXXXXXXXXXX:worker-0123456789abcdef0123456789abcdef",
    "cognitoIdentity": null,
    "principalOrgId": "o-xxxxxxxxxx",
    "userArn": "arn:aws:sts::123456789012:assumed-role/cf-oidc-demo-lambda-worker-role/worker-0123456789abcdef0123456789abcdef",
    "userId": "AROAXXXXXXXXXXXXXXXXX:worker-0123456789abcdef0123456789abcdef"
  },
  "http": {
    "method": "POST",
    "path": "/"
  },
  "receivedBody": {
    "message": "Hello from Cloudflare Workers via OIDC federated_credentials!",
    "calledAt": "2026-12-17T16:14:54.162Z",
    "callerPath": "/function-url"
  }
}
```

ちゃんと通ってますね！

`iamAuthorizer` を見ると `accessKey` が `ASIA...`（STS の一時認証情報）になっていて、`userArn` のセッション名も自動で `worker-<WORKER_ID>` が付いていました。CloudTrail とかで見てもどの Worker から叩かれたか分かりやすそうですね。

Function URL を使わずに Lambda Invoke API（`https://lambda.ap-northeast-1.amazonaws.com/2015-03-31/functions/cf-oidc-demo-lambda/invocations`）を叩く `/invoke-api` も試してみます。

```shell:Terminal
$ curl -s "https://oidc-aws-lambda-demo.nekoyasan.workers.dev/invoke-api" | jq
{
  "ok": true,
  "invokedVia": "invoke-api",
  "timestamp": "2026-12-17T16:14:55.762Z",
  "functionName": "cf-oidc-demo-lambda",
  "awsRequestId": "df90377d-29a8-4bb3-b397-22119f69f5c5",
  "receivedEvent": {
    "message": "Hello via Lambda Invoke API!",
    "calledAt": "2026-12-17T16:14:55.136Z"
  }
}
```

こちらも普通に通りますね。

一応比較用に、普通の `fetch()` で同じ Function URL を叩く `/unauthenticated` も確認しておきます。

```shell:Terminal
$ curl -s "https://oidc-aws-lambda-demo.nekoyasan.workers.dev/unauthenticated" | jq
{
  "note": "Called Lambda Function URL with plain fetch() (no SigV4). 403 is expected.",
  "status": 403,
  "body": "{\"Message\":\"Forbidden\"}"
}
```

認証なしだとちゃんと `403 Forbidden` で弾かれました。アクセスキーを1個も入れずに IAM 認証の Lambda が叩けるの、普通にかなり楽ですね...

## 気になるところ・制限など

まだ Beta ということもあって、`federated_credentials` は今のところ `cf dev` や Wrangler のローカル開発では動かないようです。動作確認をしたいときは Preview 環境にデプロイするか、ローカルではモックに差し替える形になりそうですね。ここが開発時に面倒なケースは割とありそうなので、ローカル対応には期待したいところですね...

料金については OIDC / Federated Credentials の Binding 利用自体に追加課金はなく、通常の Workers の利用料金（リクエスト数や CPU 時間など）の中で使えるようです。

## おわりに

Cloudflare Workers の OIDC Bindings について調べて、実際に AWS Lambda とつないで動かしてみました。

Workers は KV や D1、R2 など Cloudflare 内のサービスなら Binding だけで完結するのが楽だったんですが、AWS や Google Cloud を叩くところだけはどうしても API キー管理が残ってしまっていました。

そこも同じ Binding の仕組みに寄せて、しかも Worker のコード側にトークンを見せない作りになっているのはすごくいいですね。特に Container だとちょっとやりづらく、 Lambda / Cloud Run を使いたいケースなんかではとても嬉しい感じですね。

ローカル開発の対応はもう少し待ちたいところですが、Workers から AWS や Google Cloud を叩く構成を組むときは使ってみようかなと思っています！

## 参考

https://blog.cloudflare.com/oidc-workers-bindings

https://developers.cloudflare.com/workers/configuration/federated-credentials-oidc/

https://developers.cloudflare.com/workers/runtime-apis/bindings/federated-credentials/

https://developers.cloudflare.com/workers/runtime-apis/bindings/oidc-tokens/
