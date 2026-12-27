# Hana AI - Hermes 移植・デプロイ設定ガイド

本書は、別のパソコン（新しい環境）へ Hermes Agent および WebUI 環境を移植・構築する際に、これまでのトラブルシューティング（Docker サンドボックス、スキル管理、アタッチメント管理など）の知見を踏まえて設定すべき内容をまとめたデプロイガイドです。

---

## 1. `~/.hermes/config.yaml` の設定

新しい環境の `~/.hermes/config.yaml`（またはアクティブなプロファイルの `config.yaml`）に以下の内容を記述・配置する。

```yaml
# ==========================================
# Hermes Agent 移植用設定テンプレート
# ==========================================

# 1. ターミナル・サンドボックス実行バックエンドの設定
terminal:
  backend: "docker"
  docker_image: "nousresearch/hermes-sandbox:desktop"
  docker_mount_cwd_to_workspace: true

# 2. スキル管理の保存先・読み込み元変更（読み取り専用 /root/.hermes/skills 対策）
skills:
  creation_nudge_interval: 15
  create_dir: /workspace/skills
  external_dirs:
    - /workspace/skills

# 3. ブラウザ設定
browser:
  headless: true
```

---

## 2. `docker-compose.yml` の主要設定

2コンテナ構成（`hermes-agent` + `hermes-webui`）において、セキュリティ、アタッチメントの隠しフォルダ化、および権限管理を行うための設定要件。

### ① WebUI アタッチメントのワークスペース内非表示化
WebUI からアップロードされたファイルがワークスペース一覧に露出するのを防ぎ、かつサンドボックスから読み込めるようにするため、`hermes-webui` サービスの環境変数に指定する。

```yaml
environment:
  - HERMES_WEBUI_ATTACHMENT_DIR=/workspace/.directory/attachments
```

### ② Docker ソケットの安全な権限管理（`660` + `group_add`）
ホスト側の `/var/run/docker.sock` の権限を `660`（所有者 `root`、グループ `docker`）に保ったままコンテナから安全に操作させるため、サービスブロックに `group_add` を指定する。

```yaml
services:
  hermes-agent:
    # ...
    group_add:
      - "999"  # ホスト側の docker グループ GID（`getent group docker` で確認）
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

---

## 3. 移植時のチェックリスト

1. **Workspace のマウント確認:**
   - ホスト側の作業ディレクトリがコンテナ内の `/workspace` に正しくマウントされていること。
2. **静的 Docker クライアントの導入:**
   - コンテナ内から `docker version` が正常に応答するように、必要に応じて `Dockerfile` に静的リンク版 Docker クライアントのビルド手順が含まれていること。
3. **ファイル生成時のパーミッション制御:**
   - サンドボックス内でプログラムがファイルを生成する際、ホスト側から扱いやすいよう `os.chmod(path, 0o666)` や `os.chown(path, 1000, 1000)` が考慮されていること。
