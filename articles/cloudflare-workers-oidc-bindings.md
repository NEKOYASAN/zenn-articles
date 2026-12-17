---
title: "Cloudflare Workers の OIDC Bindings を試してみる"
emoji: "🔑"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["cloudflare", "cloudflareworkers", "oidc", "security", "aws"]
published: true
publication_name: "mierune"
---

Cloudflare から Workers 向けの OIDC Bindings（`federated_credentials` / `oidc_tokens`）が発表されました。

公式ブログのタイトルが「You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers」となっていて、要するに「Worker 自身が見ることのないトークンは漏洩させようがない」というコンセプトの機能です。

https://blog.cloudflare.com/oidc-workers-bindings

Workers から AWS や GCP、Anthropic、OpenAI などの外部サービスを叩くとき、これまでは API キーやシークレットを環境変数に入れて使うのが普通だったと思いますが、それを GitHub Actionsのように OIDC ベースで置き換えられるようになります。

## なにが嬉しいのか

これまで Workers から外部のクラウドや AI の API を呼ぶときは、AWS のアクセスキーID・シークレットや `sk-ant-...` のような長期有効な API キーを `wrangler secret` などで登録して、`env.API_KEY` 経由で取り出して使う構成が一般的でした。

ただ、長期のシークレットを環境変数に持つやり方はどうしても管理がつらくなっていきます。ローテーションも面倒ですし、もしアプリケーションのバグでログに出してしまったり、依存している npm パッケージに悪意あるコードが紛れ込んだり、SSRF を踏んだりすると、そのままキーを抜かれてしまいます。

GitHub Actions などのように OIDC で短命なトークンを発行すればいいとなるところですが、普通の OIDC 連携だと Worker のコード内で JWT を受け取ってメモリ上に持つことになります。短命とはいえ、コードからトークンに触れる以上、同じようにログや依存ライブラリ経由で外に抜かれる余地自体は残ってしまいます。

今回の Cloudflare のアプローチが面白いのは、外部サービスとのトークン交換やリクエストの署名を Cloudflare の Workers Binding側（すなわちプラットフォーム側）で全部やってしまうところでしょう。

Worker のコードは `env.<BINDING>.fetch()` を呼ぶだけで、生の OIDC トークンもプロバイダーから返ってくる一時認証情報も、Worker には一切入ってきません。まさに「Worker 自身が見ることのないトークンは漏洩させようがない」というタイトル通りの仕組みですね。

## 2つの Binding の使い分け

今回用意されている Binding は、用途に応じて次の2種類に分かれています。

| Binding | 対象サービス | 使い方 | トークンを Worker コードが見るか |
| --- | --- | --- | --- |
| `federated_credentials` | AWS / GCP / Anthropic / OpenAI | `env.<BINDING>.fetch(...)` | 見ない（ランタイム側で交換・付与） |
| `oidc_tokens` | 独自バックエンド / Azure / Vault / Kubernetes など | `await env.<BINDING>.getToken()` | 見る（取得した JWT を自分で渡す） |

対応しているメジャーなプロバイダー（AWS・GCP・Anthropic・OpenAI）を使う場合は、トークンがコードに触れない `federated_credentials` を使うのが推奨されています。

それ以外の独自 API や、まだ組み込み対応していないサービスにつなぎたいときに `oidc_tokens` を使う、という棲み分けですね。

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

### 勝手に別のホストへ送られないためのガードレール

`env.<BINDING>.fetch()` に任意の URL を渡せるとなると、「攻撃者が自分のサーバーの URL を渡して認証ヘッダ付きの通信を受け取ればトークン抜けるのでは？」と一瞬思いますが、そこはちゃんと Binding 側で塞がれています。

たとえば AWS の Binding だと、以下のような制限が入ります。

- 送信先が HTTPS の `*.amazonaws.com`、`*.api.aws`、`*.on.aws` に限定される
- `sts` や `sts-fips` のホストへのリクエストはブロックされる（Worker のコードから別ロールを引き受け直したり、生の認証情報を発行したりできないようにするため）
- 呼び出し元のコードが付けた認証・署名ヘッダは無視され、Binding 側で取得した一時認証情報を使って SigV4 で署名し直される

GCP で `targetUrl` を指定した場合も、その対象 URL へのリクエストに限定されます。

このあたりがプラットフォーム側で強制されているおかげで、Worker のコードが多少危うくても認証情報そのものを抜かれたり、想定外のホストへ署名付きリクエストを送られたりしにくくなっているわけですね。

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

せっかくなので、Cloudflare Workers から `AWS_IAM` 認証を付けた AWS Lambda を、静的なアクセスキーなしで実際に叩いてみました。

今回使った CloudFormation テンプレートと Workers 側のコードは以下のリポジトリに置いてありますので、全体のコードを見たいかたはこちらからどうぞ！

https://github.com/NEKOYASAN/oidc-workers-aws-lambda-example

Workers 側は `cf` CLI と `cloudflare.config.ts` を使って構成しています。試した構成はざっくり以下のような感じです。

- Cloudflare Workers 側：`bindings.federatedCredential`（`provider: "aws"`）を設定した Worker
- AWS 側：Cloudflare 用の OIDC Provider、IAM Role、`AWS_IAM` 認証の Lambda Function URL、Node.js 22 の Lambda 関数（CloudFormation でデプロイ）

比較しやすいように、Worker には以下の3つのエンドポイントを用意しました。

- `GET /function-url`：`env.AWS.fetch()` で Lambda Function URL（`*.on.aws`）を叩く
- `GET /invoke-api`：`env.AWS.fetch()` で Lambda Invoke API（`lambda.<region>.amazonaws.com`）を叩く
- `GET /unauthenticated`：普通の `fetch()` で Function URL を叩く（IAM 認証が効いていれば 403 になるはず）

### 1. 先に Worker を仮デプロイして Worker ID を確認する

AWS 側の IAM Role の Trust Policy に `worker:<WORKER_ID>` を書く必要があるのですが、Worker ID は初回デプロイ時に採番されます。なので、最初は `AWS` Binding をまだ付けない状態で1回だけ `cf deploy` しておきます。

デプロイ後、`cf workers get` と `cf accounts list` で Worker ID と Cloudflare の Account ID を確認できます。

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

`oidc_tokens` 用とは別で末尾に `/federated` が付く点と、`Bool` 条件に `sts:RoleAuthorizedByIdp: "true"` を入れるのがポイントですね。

権限ポリシーには対象の Lambda ARN に対して `lambda:InvokeFunctionUrl` と `lambda:InvokeFunction` を付与し、Lambda 側では Function URL 経由で来たときに `event.requestContext.authorizer.iam` をそのまま JSON で返すようにしておきました。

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

### 4. 実際にリクエストを投げて確認する

デプロイされた Worker に対してそれぞれのエンドポイントを `curl` で叩いてみます。

まず、Binding 経由で Lambda Function URL を叩く `/function-url` です。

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

ちゃんと通りました！

返ってきた `iamAuthorizer` を見ると、`accessKey` が `ASIA...` 始まり（STS の一時認証情報）になっていて、`userArn` のセッション名も自動で `worker-<WORKER_ID>` になっています。CloudTrail などの監査ログ上でも「どの Worker から引き受けられたのか」がそのまま追えそうでいいですね。

続いて、Function URL ではなく Lambda Invoke API（`https://lambda.ap-northeast-1.amazonaws.com/2015-03-31/functions/cf-oidc-demo-lambda/invocations`）を叩く `/invoke-api` も試してみます。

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

こちらも問題なく通りました。

最後に比較用として、普通の `fetch()` で同じ Lambda Function URL を叩く `/unauthenticated` です。

```shell:Terminal
$ curl -s "https://oidc-aws-lambda-demo.nekoyasan.workers.dev/unauthenticated" | jq
{
  "note": "Called Lambda Function URL with plain fetch() (no SigV4). 403 is expected.",
  "status": 403,
  "body": "{\"Message\":\"Forbidden\"}"
}
```

認証なしだとしっかり `403 Forbidden` で弾かれます。静的なキーを1つも持たずに、`env.AWS.fetch()` を呼ぶだけで IAM 認証付きの Lambda を叩けるのはかなり体験がいいですね...

## 現時点で気をつけておきたいところ

便利そうな機能ですが、まだ Beta ということもあっていくつか気になるところもあります。

一番大きいのは、現時点では `federated_credentials` が `cf dev` や Wrangler のローカル開発環境でまだ使えない点です。動作確認をするときは Preview 環境へデプロイするか、ローカルではモックに差し替えておく必要がありそうです。ここがネックになるケースは割と多そうなので、ローカル対応には期待したいですね...

なお、料金については OIDC / Federated Credentials の Binding 利用自体に追加課金はなく、通常の Workers の利用料金（リクエスト数や CPU 時間など）の範囲で使えるとのことです。

## おわりに

Cloudflare Workers の OIDC Bindings について調べて、実際に AWS Lambda とつないで動かしてみました。

Workers は KV や D1、R2 など Cloudflare 内のサービスなら Binding だけでキーレスに完結するのが楽なところでしたが、外部の AWS や AI プロバイダーを叩くところだけはどうしても API キー管理が残ってしまっていました。

そこを `federated_credentials` で同じ Binding の仕組みに寄せて、しかも Worker のコード側にトークンを見せない設計にしてきているのは、かなり Cloudflare らしくていいなと感じます。シークレットのローテーションや管理の手間が減るだけでもありがたいですしね。

特に Container だとちょっとやりづらく、 Lambda / Cloud Run を使いたいケースなんかではとても嬉しい感じですね。

ローカル開発まわりの体験がどう整っていくかは少し気になりますが、Workers から AWS や Google Cloud などを叩く構成を組むときは使ってみようかなと思っています！

## 参考

https://blog.cloudflare.com/oidc-workers-bindings

https://developers.cloudflare.com/workers/configuration/federated-credentials-oidc/

https://developers.cloudflare.com/workers/runtime-apis/bindings/federated-credentials/

https://developers.cloudflare.com/workers/runtime-apis/bindings/oidc-tokens/
