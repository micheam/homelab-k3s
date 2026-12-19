# need2buy

夫婦で使う買い物リストの PWA、need2buy（[micheam/need2buy](https://github.com/micheam/need2buy)）を動かす。
Cloudflare Tunnel で https://need2buy.app に公開する。

イメージのビルドとレジストリへの登録、マイグレーションは need2buy のリポジトリが受け持つ（`make push`、サーバーが起動時に当てる）。
最初のアカウントの作り方と実機での確認は、need2buy の `docs/deploy.md` にある。

## 含まれるリソース

- `namespace.yaml`：namespace `need2buy`
- `deployment.yaml`：サーバー本体。レプリカは 1 つ
- `service.yaml`：ClusterIP `8080`。外へは Cloudflare Tunnel で出す
- `secrets.enc.env`：SOPS で暗号化した `DATABASE_URL`

マニフェストの要点:

- need2buy は環境変数を読まず、設定を flag だけで受け取る。`DATABASE_URL` は Secret をファイル `/secrets/database-url` としてマウントし、`--database-url-file` で読ませる。`--public-url=https://need2buy.app` は `deployment.yaml` の args に書いてある
- レプリカは 1 つ。ログインの途中経過と、同期の変更の知らせはプロセスのメモリにある
- root 以外のユーザー（65532）で、ルートファイルシステムを読み取り専用にして動かす
- 起動時に DB を待ち、マイグレーションを当ててから listen する。その間に liveness で再起動されないよう、startupProbe で起動の完了を最大 2 分待つ

## 初期構築

### 1. イメージを確かめる

need2buy のリポジトリで、main のコミットのイメージを `make push` で登録しておく。
登録したタグを確かめ、`kustomization.yaml` の `newTag` に書く。

```bash
curl http://registry.home.lan:30500/v2/need2buy/tags/list
```

### 2. Secret を作る

DB のパスワードを作り、`secrets.env` に書いて暗号化する。
パスワードは 16 進なので、URL に書いてもそのまま使える。

```bash
printf 'DATABASE_URL=postgres://need2buy:%s@postgres.postgres.svc.cluster.local:5432/need2buy?sslmode=disable\n' \
    "$(openssl rand -hex 24)" > apps/need2buy/secrets.env
sops encrypt apps/need2buy/secrets.env > apps/need2buy/secrets.enc.env
```

暗号化した `secrets.enc.env` はコミットする。
平文の `secrets.env` は `.gitignore` で除外されている。

### 3. DB を払い出す

```bash
./scripts/postgres/provision.sh need2buy need2buy
```

ロール `need2buy`、データベース `need2buy`（所有者は postgres）、ロールが持つスキーマ `need2buy` を作る。
アプリのロールには、データベースへの CREATE 権限を持たせない。表は need2buy が起動時にスキーマの中に作る。

### 4. 適用する

```bash
kubectl kustomize apps/need2buy/ | ssh "${K3S_NODE:?}" 'KUBECONFIG=$HOME/.kube/config kubectl apply -f -'
kubectl -n need2buy rollout status deployment/need2buy
kubectl -n need2buy logs deployment/need2buy
```

ログに `Database is ready.` と `Starting HTTP server` が出ればよい。
ユーザーがまだいないので、最初のアカウント用の招待リンク（`url=https://need2buy.app/join/...`）も出る。

### 5. ルートを足す

トンネル `homelab-k3s` の **Routes** で **Add route** > **Published application** を選び、`docs/cloudflared.md` のルート一覧のとおりに入力する。

- Subdomain：空（apex）
- Domain：`need2buy.app`
- Service URL：`http://need2buy.need2buy.svc.cluster.local:8080`

ゾーン `need2buy.app` は、トンネルと同じ Cloudflare アカウントに置く。

### 6. 外から確かめる

```bash
curl -s -o /dev/null -w '%{http_code} %{content_type}\n' https://need2buy.app/join/TEST
curl -i -X POST https://need2buy.app/need2buy.v1.AuthService/GetMe -H 'Content-Type: application/json' -d '{}'
```

1 つ目は `200 text/html`（画面の index.html）、2 つ目は `401` と JSON（`"code":"unauthenticated"`）が返ればよい。
どこで止まっているかの見分け方は、`docs/cloudflared.md` の「外から確かめる」の表を見る。

続きの、最初のアカウントの作り方と実機での確認は、need2buy の `docs/deploy.md` に従う。

## 更新

1. need2buy のリポジトリで、新しいコミットのイメージを `make push` で登録する
2. `kustomization.yaml` の `newTag` を書き換え、「4. 適用する」を行う

ロールバックは `newTag` を戻して適用する。
ただし、マイグレーションは前にしか進まない。表を変えた版から戻すときは、戻す先の版がいまの表で動くかを先に確かめる。

レプリカが 1 つなので、ロールアウトの間は新旧の Pod が短く並ぶ。
その間に始めたログインはやり直しになることがある。画面の同期はつなぎ直す。
