# negaku-salon-app
専修大学 ネットワーク情報学部ネットワーク情報学科
コミュニケーションサロンラボのwebアプリケーション

## 環境構築手順 (cloneあと)

### 前提条件
- Docker と Docker Compose がインストールされていること

### 1.環境変数ファイルの作成

```bash
touch backend/.env.local frontend/.env.local
```

Docker Compose のローカル起動では、DB と API の接続設定は `docker-compose.yml` で指定しています。個別に設定が必要な場合だけ、手元の環境変数ファイルに追加してください。

### 2.イメージ作成,Docker起動

```bash
docker compose build
docker compose up
```
終了は control + cコマンドを入力します。

### 3.コンテナへのログイン
バックエンド
```bash
docker compose exec back bash
```
フロントエンド
```bash
docker compose exec front sh
```
ログアウト
```bash
exit
```

### 4.コンテナのコマンドプロンプトスタイル変更
バックエンドにログイン後
```bash
echo 'export PS1="\[\e[1;33m\]rails:\w \u\[\e[m\]# "' >> ~/.bashrc
source ~/.bashrc
```
フロントエンドにログイン後
```bash
echo 'export PS1="\[\e[1;34m\]react:\w \u\[\e[m\]# "' >> ~/.bashrc
source ~/.bashrc
```

### 5.アプリケーションの起動
- フロントエンド (React) はポート http://localhost:8000
- バックエンド (Rails API) はポート http://localhost:3500
- MySQLデータベースはポート 3306 で接続可能

### 6. 本番デプロイ
本番では、デプロイ先の環境変数に `DATABASE_URL`、`SECRET_KEY_BASE`、`JWT_SECRET` を設定してください。`SECRET_KEY_BASE` と `JWT_SECRET` にはそれぞれ独立した値を使用してください。
フロントエンドのビルド環境には、バックエンドのURLを `REACT_APP_API_URL` として設定してください。

## その他コマンド
- コンテナの停止（コンテナは残る）
Ctrl+C

- コンテナの削除（再度build/upが必要）
```bash
docker compose down
```
- 不要なキャッシュとボリュームの削除
```bash
docker compose down --volumes --remove-orphans
```