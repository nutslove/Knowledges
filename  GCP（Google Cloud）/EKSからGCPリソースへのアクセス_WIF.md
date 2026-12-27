# AWS（EKS）から GCP リソースを操作する: Workload Identity Federation

## 1. 概要

EKS 上の Pod が、**GCP のサービスアカウントキー（JSON鍵）を持たずに** BigQuery を操作するための構成。
Kubernetes のサービスアカウントトークン（以下 K8s SA トークン）を GCP の有効期間の短いアクセストークンに交換し、GCP サービスアカウント（GCP SA）を借用（impersonate）する。

> [!NOTE]
> Google は、SA を借用せず federated ID に直接ロールを付与する方式（direct resource access）を推奨している。借用方式は、直接アクセスに制限がある API を使う場合などの代替。本ドキュメントは借用方式が対象（直接アクセスは「6. 注意点」を参照）。

### 用語

| 用語 | 意味 |
|---|---|
| WIF (Workload Identity Federation) | 外部の認証情報（OIDC トークンなど）を有効期間の短いアクセストークンに交換し、有効期間の長い鍵を持たずにアクセスする一般的な仕組み。本書では GCP の同名の機能を指す |
| WIP (Workload Identity Pool) | WIF を構成する GCP のリソース。外部で認証される主体（本構成では EKS の Kubernetes サービスアカウント）を IAM の principal にマッピングする単位。マッピングのルールは Provider の attribute mapping で設定する |
| Provider | プール内に作る、外部 IdP との信頼設定（issuer、属性マッピング、属性条件） |
| STS (Security Token Service) | 外部トークンを GCP の federated アクセストークンに交換するサービス |
| SA impersonation | federated ID が GCP SA になりすまして、その SA のトークンを取得すること |
| credential config | クライアントライブラリに交換手順を伝える JSON。秘密情報は含まない |

### 本構成の外部 IdP

外部 IdP は **EKS クラスタの OIDC issuer**。

| 役割 | 本構成での実体 |
|---|---|
| 外部 IdP（トークンの発行元） | EKS クラスタの OIDC issuer（`https://oidc.eks.<region>.amazonaws.com/id/...`） |
| 認証される主体 | Kubernetes サービスアカウント（`system:serviceaccount:<NAMESPACE>:<K8S_SA>`） |
| 信頼する側の設定 | WIP の Provider（`--issuer-uri` に上記の URL を指定） |

- **AWS IAM は使わない。** IAM ロールや AWS STS は経由せず、EKS が発行したトークンを GCP が直接検証する。Provider には AWS 用の種類もあるが、本構成は OIDC 用（`create-oidc`）。
- **issuer はクラスタごとに異なる。** クラスタを追加・再作成した場合は、Provider 側の設定が必要。

### プレースホルダー

| 表記 | 内容 |
|---|---|
| `<NAMESPACE>` / `<K8S_SA>` | Pod の namespace / Kubernetes サービスアカウント名 |
| `<POOL_PROJECT>` / `<POOL_PROJECT_NUMBER>` | Workload Identity Pool（WIP）を置くプロジェクトの ID / 番号 |
| `<POOL_ID>` / `<PROVIDER_ID>` | プール ID / プロバイダ ID |
| `<PROJECT>` | BigQuery のあるプロジェクト ID |
| `<GCP_SA>` | 借用する GCP SA のメールアドレス |
| `<DATASET_A>` / `<DATASET_B>` | 読み取り専用 / 読み書きするデータセット |

### プロジェクト構成

WIP を置くプロジェクト（`<POOL_PROJECT>`）と、操作対象のリソースがあるプロジェクト（`<PROJECT>`）は、別にできる。Google は、プールとプロバイダを専用の 1 プロジェクトで管理することを推奨している。

```
<POOL_PROJECT>                     <PROJECT>
  WIP + Provider  ── 借用を許可 ──>  GCP SA ── 権限 ──> BigQuery
```

| 項目 | 指定・設定する場所 |
|---|---|
| principal、`aud`、credential config の `audience` | `<POOL_PROJECT>` の番号 |
| IAM、Resource Manager、Service Account Credentials、STS の API | `<POOL_PROJECT>` で有効化 |
| GCP SA、`roles/iam.workloadIdentityUser` の付与 | `<PROJECT>` の GCP SA に対して付与 |
| BigQuery API、BigQuery の権限 | `<PROJECT>` |
| `GOOGLE_CLOUD_PROJECT` | `<PROJECT>` |

1 つのプールを複数プロジェクトのリソースに使うこともできる。その場合は、アクセス先ごとに GCP SA と権限を用意する。

## 2. 認証・認可フロー

```mermaid
sequenceDiagram
    autonumber
    participant Pod as Pod<br/>(EKS, ns: #lt;NAMESPACE#gt;<br/>K8s SA: #lt;K8S_SA#gt;)
    participant Lib as Google client library<br/>(credential config)
    participant STS as Google STS<br/>(sts.googleapis.com)
    participant Pool as WIF pool + provider<br/>(pool project)
    participant EKS as EKS OIDC issuer<br/>(公開エンドポイント)
    participant IAMC as IAM Credentials API
    participant BQ as BigQuery<br/>(#lt;PROJECT#gt;)

    Note over Pod: ① podにKubernetes SAトークン(JWT)がマウントされる<br/>iss=EKS issuer / sub=system:serviceaccount:#lt;NAMESPACE#gt;:#lt;K8S_SA#gt;<br/>aud=providerの完全なリソース名

    Pod->>Lib: BigQueryクライアント作成<br/>(GOOGLE_APPLICATION_CREDENTIALS)
    Lib->>Lib: ② credential configを読む<br/>audience / トークンファイルのパス /<br/>service_account_impersonation_url

    Lib->>STS: ③ トークン交換<br/>subject_token=JWT, audience=providerのリソース名
    STS->>Pool: ④ audienceからproviderを特定し設定を取得<br/>(issuer_uri / attribute_mapping / attribute_condition)
    Pool-->>STS: provider設定
    STS->>EKS: ⑤ issuerからJWKSを取得
    EKS-->>STS: 公開鍵
    Note over STS: ⑥ 署名・iss・aud・有効期限を検証<br/>attribute_mappingを適用 (google.subject = assertion.sub)<br/>attribute_conditionを評価<br/>namespace == #lt;NAMESPACE#gt; かつ<br/>service_account_name in [#lt;K8S_SA#gt;]
    STS-->>Lib: federatedアクセストークン<br/>(principal://.../subject/system:serviceaccount:#lt;NAMESPACE#gt;:#lt;K8S_SA#gt;)

    Lib->>IAMC: ⑦ generateAccessToken<br/>対象: #lt;GCP_SA#gt;<br/>(federatedトークンで呼ぶ)
    Note over IAMC: #lt;GCP_SA#gt; に対する roles/iam.workloadIdentityUser を<br/>上記principalが持つか確認
    IAMC-->>Lib: #lt;GCP_SA#gt; のアクセストークン

    Lib->>BQ: ⑧ BigQuery API呼び出し<br/>(#lt;GCP_SA#gt;のトークン)
    Note over BQ: 権限チェック<br/>・ジョブ作成: プロジェクトの bigquery.jobUser<br/>・#lt;DATASET_A#gt; 読み取り: dataViewer<br/>・#lt;DATASET_B#gt; 読み書き: dataEditor
    BQ-->>Pod: クエリ結果 / 書き込み結果
```

※ 図中の丸数字は処理の区切りで、矢印の自動採番とは一致しない。以降の説明は丸数字に対応。

## 3. 各ステップの解説

| # | 内容 | 補足 |
|---|---|---|
| ① | Pod に K8s SA トークン（JWT）をマウント | **projected volume** で `audience` を指定する。デフォルトの SA トークンは `aud` が異なるため使えない |
| ② | ライブラリが credential config を読む | `GOOGLE_APPLICATION_CREDENTIALS` で場所を指定する |
| ③ | STS にトークン交換を要求 | JWT を `subject_token` として送る |
| ④ | `audience` から provider を特定 | |
| ⑤ | EKS issuer の公開鍵（JWKS）を取得 | OIDC discovery を利用。Google 側は定期的に取得するため、毎回アクセスするとは限らない |
| ⑥ | トークンの検証、属性マッピング、属性条件の評価 | 条件を満たさなければここで拒否される |
| ⑦ | federated トークンで GCP SA のトークンを取得 | `roles/iam.workloadIdentityUser` が必要 |
| ⑧ | GCP SA のトークンで BigQuery API を呼ぶ | 権限は GCP SA に付与されたもので判定される |

### アクセス制御の関門

1. **属性条件（provider）**: どの namespace / K8s SA のトークンを受け付けるか
2. **workloadIdentityUser（GCP SA）**: どの principal が GCP SA を借用できるか
3. **BigQuery の IAM**: GCP SA が何をできるか

## 4. 設定手順

前提: GCP SA は `<PROJECT>` に作成済みとする。EKS 側の設定変更は不要（クラスタの OIDC issuer を参照するだけ）。

### 4.1 変数

```bash
export POOL_PROJECT="<POOL_PROJECT>"
export POOL_PROJECT_NUMBER="<POOL_PROJECT_NUMBER>"
export POOL_ID="<POOL_ID>"
export PROVIDER_ID="<PROVIDER_ID>"
export NAMESPACE="<NAMESPACE>"
export K8S_SA="<K8S_SA>"
export PROJECT="<PROJECT>"
export GCP_SA="<GCP_SA>"

export EKS_ISSUER=$(aws eks describe-cluster --name "<CLUSTER_NAME>" \
  --query "cluster.identity.oidc.issuer" --output text)
```

### 4.2 API の有効化

```bash
gcloud services enable \
  iam.googleapis.com \
  cloudresourcemanager.googleapis.com \
  iamcredentials.googleapis.com \
  sts.googleapis.com \
  --project="$POOL_PROJECT"

gcloud services enable bigquery.googleapis.com --project="$PROJECT"
```

### 4.3 プールとプロバイダの作成

```bash
gcloud iam workload-identity-pools create "$POOL_ID" \
  --project="$POOL_PROJECT" \
  --location="global"

gcloud iam workload-identity-pools providers create-oidc "$PROVIDER_ID" \
  --project="$POOL_PROJECT" \
  --location="global" \
  --workload-identity-pool="$POOL_ID" \
  --issuer-uri="$EKS_ISSUER" \
  --attribute-mapping="google.subject=assertion.sub" \
  --attribute-condition="assertion['kubernetes.io']['namespace'] == '${NAMESPACE}' && assertion['kubernetes.io']['serviceaccount']['name'] in ['${K8S_SA}']"
```

`--allowed-audiences` を省略すると、provider の完全なリソース名（`https:` の有無はどちらでも可）が `aud` として受け付けられる。

### 4.4 GCP SA の借用を許可

```bash
gcloud iam service-accounts add-iam-policy-binding "$GCP_SA" \
  --project="$PROJECT" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principal://iam.googleapis.com/projects/${POOL_PROJECT_NUMBER}/locations/global/workloadIdentityPools/${POOL_ID}/subject/system:serviceaccount:${NAMESPACE}:${K8S_SA}"
```

principal にはプロジェクト **ID ではなく番号** を使う。

### 4.5 BigQuery の権限付与

```bash
# ジョブ作成（プロジェクト単位）
gcloud projects add-iam-policy-binding "$PROJECT" \
  --member="serviceAccount:${GCP_SA}" \
  --role="roles/bigquery.jobUser"
```

```sql
-- データセット単位（BigQuery で実行）
GRANT `roles/bigquery.dataViewer`
ON SCHEMA `<PROJECT>.<DATASET_A>`
TO "serviceAccount:<GCP_SA>";

GRANT `roles/bigquery.dataEditor`
ON SCHEMA `<PROJECT>.<DATASET_B>`
TO "serviceAccount:<GCP_SA>";
```

BigQuery Storage Read API を使う場合は、`roles/bigquery.readSessionUser` も必要（`google-cloud-bigquery-storage` を入れた環境では `to_dataframe()` が利用することがある）。このロールはデータセット単位では付与できないため、プロジェクト単位で付与する。

```bash
gcloud projects add-iam-policy-binding "$PROJECT" \
  --member="serviceAccount:${GCP_SA}" \
  --role="roles/bigquery.readSessionUser"
```

### 4.6 credential config の生成

```bash
gcloud iam workload-identity-pools create-cred-config \
  "projects/${POOL_PROJECT_NUMBER}/locations/global/workloadIdentityPools/${POOL_ID}/providers/${PROVIDER_ID}" \
  --service-account="$GCP_SA" \
  --credential-source-file=/var/run/service-account/token \
  --credential-source-type=text \
  --output-file=credential-configuration.json

kubectl create configmap gcp-wif-config \
  --namespace "$NAMESPACE" \
  --from-file=credential-configuration.json
```

生成される JSON の主な内容:

```json
{
  "universe_domain": "googleapis.com",
  "type": "external_account",
  "audience": "//iam.googleapis.com/projects/<POOL_PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/providers/<PROVIDER_ID>",
  "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "token_url": "https://sts.googleapis.com/v1/token",
  "credential_source": {
    "file": "/var/run/service-account/token",
    "format": { "type": "text" }
  },
  "service_account_impersonation_url": "https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/<GCP_SA>:generateAccessToken"
}
```

### 4.7 Kubernetes マニフェスト

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: <K8S_SA>
  namespace: <NAMESPACE>
---
apiVersion: v1
kind: Pod
metadata:
  name: bq-client
  namespace: <NAMESPACE>
spec:
  serviceAccountName: <K8S_SA>
  containers:
    - name: app
      image: <IMAGE>
      env:
        - name: GOOGLE_APPLICATION_CREDENTIALS
          value: /etc/gcp/credential-configuration.json
        - name: GOOGLE_CLOUD_PROJECT
          value: <PROJECT>
      volumeMounts:
        - name: gcp-token
          mountPath: /var/run/service-account
          readOnly: true
        - name: gcp-wif-config
          mountPath: /etc/gcp
          readOnly: true
  volumes:
    - name: gcp-token
      projected:
        sources:
          - serviceAccountToken:
              path: token
              expirationSeconds: 3600
              audience: https://iam.googleapis.com/projects/<POOL_PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/providers/<PROVIDER_ID>
    - name: gcp-wif-config
      configMap:
        name: gcp-wif-config
```

アプリのコードに認証処理を書く必要はない。

```python
from google.cloud import bigquery

client = bigquery.Client(project="<PROJECT>")
rows = client.query("SELECT 1 AS ok").result()
print(list(rows))
```

## 5. 動作確認

認証と BigQuery の権限を切り分けて確認する（Pod 内で実行）。

```python
import google.auth
from google.auth.transport.requests import Request

creds, _ = google.auth.default(
    scopes=["https://www.googleapis.com/auth/cloud-platform"]
)
creds.refresh(Request())  # ③〜⑦ が成功すれば例外は出ない
print("OK", creds.expiry)
```

JWT の `iss` / `sub` / `aud` は次で確認できる（トークン本体はログに出さないこと）。

```bash
python3 -c 'import base64,json; p=open("/var/run/service-account/token").read().split(".")[1]; print(json.dumps(json.loads(base64.urlsafe_b64decode(p+"="*(-len(p)%4))),indent=2))'
```

## 6. 注意点

- **プールの分け方**: 同じプールに複数クラスタの provider を置くと、同名の namespace / K8s SA が **同じ principal** になる。クラスタ（環境）ごとにプールを分け、1プール1プロバイダにするのが安全。
- **クラスタの再作成**: EKS の issuer URL が変わるため、provider の `issuer-uri` の更新が必要。
- **subject の長さ**: `google.subject` は 127 バイトまで。`system:serviceaccount:<NAMESPACE>:<K8S_SA>` が超えないようにする。
- **プロジェクト ID の明示**: `GOOGLE_CLOUD_PROJECT` かコードで `<PROJECT>` を指定する。指定しないと、認証ライブラリ（Python の `google-auth`）は **プール側のプロジェクト** の ID を取得しようとするため、意図しないプロジェクトでジョブを作ろうとしたり、特定できずにエラーになったりする。
- **ネットワーク**: Pod から `sts.googleapis.com`、`iamcredentials.googleapis.com`、`bigquery.googleapis.com` への通信が必要。
- **非公開の issuer**: Google から issuer に到達できない環境では、`--jwk-json-path` で JWKS をアップロードする方法もある（鍵のローテーション時は更新が必要）。EKS の issuer は公開エンドポイントのため不要。EKS は署名鍵を 7 日ごとにローテーションするので、EKS でのアップロード方式は避ける。
- **SA 借用なしの方式（direct resource access）**: federated principal に BigQuery の IAM ロールを直接付与する。4.4 と `--service-account` が不要になり、4.5 のプロジェクト単位の `--member` には 4.4 の `principal://...` を指定する。SQL の `GRANT` は公式の指定形式に `principal://` がないため、データセットへの付与方法は別途確認が必要。
- **GCP SA の作り方**: 借用方式では、アプリごとに専用の SA を、対象リソースと同じプロジェクトに作る（Google の推奨）。

## 7. トラブルシューティング

| 症状 | 主な確認点 |
|---|---|
| audience が一致しないエラー | projected volume の `audience` と provider のリソース名（プロジェクト番号、プール ID、プロバイダ ID） |
| attribute condition で拒否される | namespace / K8s SA 名、属性条件の記述 |
| `Error connecting to the given credential's issuer` | `issuer-uri` が現在のクラスタの値と一致するか |
| `google.subject exceeds the 127 bytes limit` | namespace / K8s SA 名の長さ |
| provider を作成できない | 組織ポリシー（`constraints/iam.workloadIdentityPoolProviders`）で issuer が制限されていないか |
| `iam.serviceAccounts.getAccessToken` の 403 | 4.4 の principal の文字列。設定直後は反映に時間がかかる（通常 2 分、7 分以上の場合もある） |
| `bigquery.jobs.create` の 403 | `<PROJECT>` の `roles/bigquery.jobUser` |
| テーブルの読み書きで 403 | データセットの `dataViewer` / `dataEditor` |
| プロジェクトが特定できない、またはプール側のプロジェクトで 403 | `GOOGLE_CLOUD_PROJECT` またはクライアントの `project` 引数 |

## 参考

- [Configure Workload Identity Federation with Kubernetes](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-kubernetes)
- [Best practices for using Workload Identity Federation](https://docs.cloud.google.com/iam/docs/best-practices-for-using-workload-identity-federation)
- [Troubleshoot Workload Identity Federation](https://docs.cloud.google.com/iam/docs/troubleshooting-workload-identity-federation)
- [Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation)
- [BigQuery IAM roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control)
- [Fetch signing keys to validate OIDC tokens (Amazon EKS)](https://docs.aws.amazon.com/eks/latest/userguide/irsa-fetch-keys.html)