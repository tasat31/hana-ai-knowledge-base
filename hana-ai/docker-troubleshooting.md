# Hermes Agent & WebUI Dockerサンドボックス接続トラブルシューティングまとめ

## 1. 発生していた問題
- `execute_code` などのツールを実行する際、以下のエラーが発生して処理がブロックされていた。
  1. `EnvironmentConnectionError: Docker executable not found in PATH or known install locations`
  2. `EnvironmentConnectionError: Docker command is available but 'docker version' failed.`

## 2. 根本原因
- **Docker クライアントの欠如/不整合:** Hermes Agent のバックエンドプロセスが動作するコンテナ内に `docker` CLI クライアントのバイナリが存在しない、あるいはホストのバイナリをマウントした際にライブラリ（libc等）の依存関係で `docker version` の通信に失敗していた。
- **パス（PATH）の不一致:** Hermes 内部のツールランタイムが想定するパス（`/usr/bin/docker`, `/usr/local/bin/docker` など）に有効な Docker クライアントが通っていなかった。

## 3. 解決策（実施した手順）

### ① 静的リンク版 Docker クライアントの導入 (Dockerfile)
OSのライブラリ依存関係を回避するため、静的リンク版（Static Binary）の Docker クライアントをコンテナのビルド時にダウンロードし、標準的なパスに配置するように `Dockerfile` を修正した。

```dockerfile
RUN curl -fsSL https://download.docker.com/linux/static/stable/x86_64/docker-24.0.7.tgz -o docker.tgz &&     tar xzvf docker.tgz --strip 1 -C /usr/bin docker/docker &&     cp /usr/bin/docker /usr/local/bin/docker &&     rm docker.tgz
```

### ② Docker ソケットの権限確認・調整
ホストの Docker デーモン（`/var/run/docker.sock`）に対する適切なアクセス権限（グループ所属やパーミッション）を確保した。

### ③ ボリューム・環境変数の調整
`docker-compose.yml` において、ワークスペース（`/workspace`）や必要なソケット・設定が正しく共有されるように構成を整理し、コンテナを `--force-recreate` で再構築した。

## 4. 今後の運用上の注意
- `hermes-agent` だけでなく、必要に応じて `hermes-webui` 側も同様のサンドボックス連携やボリューム共有が必要になる場合があるため、コンテナ間の役割とマウント設定に注意する。


---

## 5. セキュリティを考慮したソケット権限（660）と `group_add` による解決

### 背景・課題
- `/var/run/docker.sock` の権限を `666` に設定するとセキュリティ上のリスク（全ユーザー/プロセスからの無制限な Docker アクセス）があるため、安全な `660`（所有者 `root`、グループ `docker`）に戻す必要があった。
- しかし、単に `660` に戻すと、Hermes Agent コンテナ内のプロセスが Docker デーモンにアクセスできなくなり、再び `EnvironmentConnectionError` が発生した。

### 解決手順
1. **ソケットの権限を安全な `660` に設定:**
   ```bash
   sudo chmod 660 /var/run/docker.sock
   ```
2. **`docker-compose.yml` で `group_add` を設定:**
   コンテナを実行する際、メインのユーザー設定だけでなく、ホスト側の `docker` グループのグループID（GID、通常は `999` など）を `group_add` で明示的に追加する。
   ```yaml
   services:
     hermes-agent:
       # ...
       group_add:
         - "999"  # ホスト側の docker グループの GID
       volumes:
         - /var/run/docker.sock:/var/run/docker.sock
   ```
   これにより、コンテナ内のプロセスがグループ権限（`rw-`）を通じて安全に Docker デーモンと通信できるようになり、`660` のセキュリティを保ったまますべてのツールが正常に動作するようになる。


### 6. Hermes WebUI と Hermes Agent の役割および Docker 設定
- **Hermes WebUI:** ユーザーからのプロンプトを受け取り、チャット上のツール実行（`execute_code` などによるサンドボックスでのコード実行）を直接行うメインのインターフェース・ランタイム。そのため、**WebUI 側コンテナにも Docker クライアントおよび `/var/run/docker.sock` のマウント/権限設定が必要**となる。
- **Hermes Agent:** スケジュール処理（cron等）やバックグラウンドでの自律実行タスクを担当するコンテナ。こちらも同様にバックエンドでサンドボックスやコマンド実行を伴うため、同じく Docker 設定が必要。
- 今回の一連のトラブルシューティングにおいては、WebUI から直接コードを実行するサンドボックス環境を正常に稼働させるため、`hermes-agent` だけでなく `hermes-webui` 側のコンテナ構成（Dockerfile / docker-compose.yml）においても同様に Docker バイナリおよびソケット・グループ権限の調整を行った。
