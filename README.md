# Traefik リバースプロキシ

Traefik v3 を使ったリバースプロキシ構成です。Let's Encrypt による TLS 自動取得・更新に対応しています。

## 構成

```
compose.yml
traefik/
  traefik.yml       # Traefik 静的設定
  users.list        # Basic 認証ユーザーリスト（自動生成）
letsencrypt/        # TLS 証明書保存先（自動生成）
.env                # 環境変数（要作成）
```

## セットアップ

### 1. 環境変数ファイルを作成

```bash
cp .env.example .env
```

`.env` を編集して各値を設定します。

| 変数 | 説明 |
|---|---|
| `HOST_NAME` | Traefik Dashboard のドメイン |
| `ACME_EMAIL` | Let's Encrypt 登録メールアドレス |
| `ACME_CA_SERVER` | ACME サーバー URL（本番 or ステージング） |
| `DASHBOARD_USER` | Dashboard ログインユーザー名 |
| `DASHBOARD_PASSWORD` | Dashboard ログインパスワード（平文で記載、起動時に自動ハッシュ化） |

### 2. 起動

```bash
docker compose up -d
```

起動時に `traefik-auth-init` コンテナが `DASHBOARD_PASSWORD` を自動でハッシュ化し `traefik/users.list` を生成します。

## Dashboard へのアクセス

`https://<HOST_NAME>/dashboard/`

Basic 認証のユーザー名・パスワードは `.env` の `DASHBOARD_USER` / `DASHBOARD_PASSWORD` です。

## 他サービスとの連携

他の Docker Compose サービスから Traefik 経由で公開するには、`traefik-web` ネットワークに参加してラベルを付与します。

```yaml
networks:
  traefik-web:
    external: true

services:
  your-app:
    networks:
      - traefik-web
    labels:
      - traefik.enable=true
      - traefik.http.routers.your-app.rule=Host(`app.example.com`)
      - traefik.http.routers.your-app.entrypoints=websecure
      - traefik.http.routers.your-app.tls.certresolver=letsencrypt
```

## ACME サーバーの切り替え

Let's Encrypt には**レート制限**があります。動作確認はステージングサーバーで行ってください。

| 用途 | `ACME_CA_SERVER` |
|---|---|
| 本番 | `https://acme-v02.api.letsencrypt.org/directory` |
| ステージング（試験） | `https://acme-staging-v02.api.letsencrypt.org/directory` |

本番に切り替える際は `letsencrypt/acme.json` を削除して再起動すると証明書が再取得されます。

```bash
rm letsencrypt/acme.json
docker compose up -d
```
