# Hermes 運用・点検・トラブルシューティング完全ガイド

本書は、これまで `hermes-agent` および `hermes-webui` の運用・環境構築（共有ホーム `$HOME/.hermes`、`terminal.backend: docker`、`GatewayUnavailableError: profile_mismatch`、Docker ソケット権限、SSRF/ブラウザ、ペイロード制限など）を通じて得られた、トラブルシューティングの記録および目的別の切り分け・点検コマンド集です。

---

## 1. 遭遇した主な課題と根本原因・解決策のまとめ

### ① Docker サンドボックス接続エラー (`EnvironmentConnectionError`)
* **原因:**
  - コンテナ内に `docker` CLI クライアントのバイナリが存在しない、またはホストのバイナリをマウントした際にライブラリ（libc等）の依存関係で `docker version` の通信に失敗していた。
  - Hermes 内部のツールランタイムが想定するパスに有効な Docker クライアントが通っていなかった。
* **解決策:**
  - `Dockerfile` に静的リンク版（Static Binary）の Docker クライアントをダウンロードして配置する処理を追加。
    ```dockerfile
    RUN curl -fsSL https://download.docker.com/linux/static/stable/x86_64/docker-24.0.7.tgz -o docker.tgz && \
        tar xzvf docker.tgz --strip 1 -C /usr/bin docker/docker && \
        cp /usr/bin/docker /usr/local/bin/docker && \
        rm docker.tgz
    ```

### ② セキュリティを考慮したソケット権限（`660`）と `group_add`
* **課題:**
  - `/var/run/docker.sock` を `666` にするとセキュリティリスクがあるため、安全な `660`（所有者 `root`、グループ `docker`）に戻す必要があった。
* **解決策:**
  - ソケット権限を `660` に設定した上で、`docker-compose.yml` に `group_add` を指定し、コンテナ内プロセスにホストの `docker` グループ（GID `999` 等）を付与する。
    ```yaml
    services:
      hermes-agent:
        group_add:
          - "999"
        volumes:
          - /var/run/docker.sock:/var/run/docker.sock
    ```

### ③ Cron ジョブの `profile_mismatch` (`GatewayUnavailableError`)
* **原因:**
  - バックエンドの API サーバー（ポート `8642` のゲートウェイ）が認識しているプロファイル（例: `default`）と、Cron ジョブや WebUI のリクエスト側での不一致。
* **解決策:**
  - `HERMES_PROFILE` 環境変数を `default` に統一し、Cron ディレクトリのリセットや WebUI 側でのタスク再登録を行う。配信先は `local` に設定することで外部プラットフォームのミスマッチを防ぐ。

### ④ Hermes WebUI と Hermes Agent の役割分担
* **Hermes WebUI:** ユーザーからのプロンプトを受け取り、チャット上のツール実行（`execute_code` などによるサンドボックスでのコード実行）を直接行うため、WebUI 側コンテナにも Docker クライアントおよびソケットのマウント・権限設定が必要。
* **Hermes Agent:** スケジュール処理（cron等）やバックグラウンドの自律実行タスクを担当。

---

## 2. 目的別・点検・切り分けコマンド集

### 2.1 Compose 構文・マウント・環境変数（最優先）
```bash
# 構文検証（使っている compose ファイルに合わせて -f を指定）
docker compose config > /dev/null

# 共有マウントの実体一致確認（$HOME/.hermes に揃っているか）
docker inspect -f '{{.Name}}: {{range .Mounts}}{{if or (eq .Destination "/home/hermes/.hermes") (eq .Destination "/home/hermeswebui/.hermes")}}{{.Source}} -> {{.Destination}} {{end}}{{end}}' hermes-agent hermes-webui

# agent 側の HERMES_HOME / SAFE_ROOT / API キー関連と config.yaml の backend 設定
docker compose exec hermes-agent sh -c '
  env | grep -iE "HERMES_|DOCKER_HOST|API_SERVER|PROFILE" | sort
  grep -n -A 10 "^terminal:" "$HERMES_HOME/config.yaml"
'
```

### 2.2 UID / GID・Docker ソケット・サンドボックスイメージ
```bash
# ホスト側ソケットの GID と hermes ユーザーの所属グループ・docker ps 確認
stat -c 'sock_gid=%g %n' /var/run/docker.sock
docker compose exec -u hermes hermes-agent sh -c 'id; docker ps >/dev/null && echo "docker ps OK" || echo "docker ps NG"'

# webui 側の UID/GID 設定と実行ユーザー指定確認
grep -E '^(UID|GID|WANTED_UID|WANTED_GID|DOCKER_GID)=' .env 2>/dev/null || true
docker inspect -f '{{.Name}} User={{.Config.User}}' hermes-agent hermes-webui

# サンドボックス用イメージと残存コンテナの確認
docker images | grep -iE "hermes|sandbox" || true
docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
```

### 2.3 Cron / `profile_mismatch` 点検
```bash
# ホスト側 cron ディレクトリの残存確認
ls -la $HOME/.hermes/cron 2>/dev/null || true

# cron 定義・プロファイル参照の棚卸し
docker compose exec hermes-agent sh -c '
  grep -rnE "profile|hermes_home|HOME" "$HERMES_HOME/cron" 2>/dev/null | head -n 40 || true
'

# webui 側の Gateway 連携・認証系環境変数
docker compose exec hermes-webui env | grep -iE "HERMES_API_URL|GATEWAY_API_KEY|STATE_DIR|PROFILE|HERMES_HOME" | sort
```

### 2.4 Browser SSRF（`127.0.0.1` / 内部宛）と長文ペイロード制限
```bash
# config.yaml の browser 設定とコード内の allow_private_urls 参照箇所
docker compose exec hermes-agent sh -c '
  grep -n -A 20 "^browser:" "$HERMES_HOME/config.yaml" || true
  grep -rn "allow_private_urls" /opt/hermes "$HERMES_HOME" 2>/dev/null | head -n 30 || true
'

# サイズ・ボディ上限関連の環境変数
docker compose exec hermes-webui env | grep -iE "MAX_|LIMIT|SIZE|BODY|UPLOAD|PASTE|CHAR" | sort || true
```

### 2.5 ログ抽出（起動後ベースライン・エラー・リアルタイム監視）
```bash
# 起動時刻を基準に agent / webui の主要エラーを抽出
SINCE=$(docker inspect -f '{{.State.StartedAt}}' hermes-agent)
docker compose logs --no-color --since "$SINCE" hermes-agent hermes-webui \
  | grep -iE "profile_mismatch|GatewayUnavailable|EnvironmentConnectionError|backend is .local.|413|too large|traceback|error" \
  | tail -n 50 || echo "OK: no matching errors"

# s6-log（gateway-default）側の直近ログ
docker compose exec hermes-agent sh -c '
  grep -iE "backend|docker|profile_mismatch|error" /home/hermes/.hermes/logs/gateways/default/current 2>/dev/null | tail -n 30 || true
'

# 手動テスト時のリアルタイム監視
docker compose logs -f --no-color hermes-agent hermes-webui
```

### 2.6 詳細診断・バックエンド判定の検証
```bash
# 1. コメントを除いた実効 config.yaml の terminal セクション確認（YAML パーサ経由）
docker compose exec hermes-agent sh -c '
  HOME_DIR="${HERMES_HOME:-/home/hermes/.hermes}"
  echo "HERMES_HOME=$HERMES_HOME  RESOLVED=$HOME_DIR"
  python3 -c "
import yaml, pathlib
p = pathlib.Path(\"$HOME_DIR/config.yaml\")
data = yaml.safe_load(p.read_text()) if p.exists() else {}
term = (data or {}).get(\"terminal\", {})
print(\"backend:\", term.get(\"backend\"))
print(\"docker_image:\", term.get(\"docker_image\") or term.get(\"image\"))
print(\"container_persistent:\", term.get(\"container_persistent\"))
print(\"docker_mount_cwd_to_workspace:\", term.get(\"docker_mount_cwd_to_workspace\"))
"
'

# 2. TERMINAL_* / DOCKER_* 系環境変数による上書き確認
docker compose exec hermes-agent env | grep -iE "TERMINAL|DOCKER_HOST|DOCKER_GID|SANDBOX" | sort || true

# 3. 起動ログに残った backend 判定（local 警告・EnvironmentConnectionError）の照合
SINCE=$(docker inspect -f '{{.State.StartedAt}}' hermes-agent)
docker compose logs --no-color --since "$SINCE" hermes-agent \
  | grep -iE "backend is .local.|EnvironmentConnectionError|hermes-sandbox|docker" | tail -n 30 || echo "OK: no backend mismatch logs"

# 4. hermes ユーザーでのサンドボックス用 Docker 到達・イメージ存在確認
docker compose exec -u hermes hermes-agent sh -c '
  id
  docker info --format "ServerVersion={{.ServerVersion}} Driver={{.Driver}}" 2>&1 || true
  docker images --format "{{.Repository}}:{{.Tag}}" | grep -iE "hermes|sandbox" || echo "no local sandbox image"
'
```

---

## 3. まとめ（点検の順番）

1. **基本確認 (2.1 & 2.2):** `HERMES_HOME` の一致、`backend: docker`、`docker ps OK`、ソケット権限（`660` + `group_add`）を固定。
2. **Cron 不具合 (2.3):** `profile_mismatch` や Gateway 連携・プロファイルの棚卸し。
3. **ブラウザ・長文制限 (2.4):** SSRF やペイロード制限の確認。
4. **詳細診断 (2.6):** 設定ファイルの実効値および Docker 到達性の検証。
5. **裏取りログ (2.5):** `--since "$SINCE"` を用いて過去ノイズを混ぜずに判定。

---

## 5. Docker サンドボックスでのファイル生成権限制御（UID=1000, GID=1000, chmod 666）

### 概要
Docker サンドボックスやエージェントのコード実行ツールを通じてファイルを生成・作成する際、ファイルが `root` 所有になってしまったり、パーミッションが厳しすぎてホスト側から扱いづらくなる課題がある。

### 解決・実現方法
1. **オーナーの指定（UID=1000, GID=1000）:**
   - スクリプト内（Python等）で明示的に `os.chown(path, 1000, 1000)` を実行する（実行プロセスが権限を持っている場合）。
   - または、Docker Compose 側で `user: "1000:1000"` や `group_add` を適切に設定する。
2. **パーミッションの指定（chmod 666）:**
   - ファイル書き込み直後に `os.chmod(path, 0o666)` を実行し、環境の `umask` に依存せず確実に誰でも読み書き可能な状態にする。

**実装例（Python）：**
```python
import os
import stat

path = "/workspace/empty.md"
# 空ファイル作成または書き込み
with open(path, "w", encoding="utf-8") as f:
    f.write("")

# パーミッションを 666 に設定
os.chmod(path, stat.S_IRUSR | stat.S_IWUSR | stat.S_IRGRP | stat.S_IWGRP | stat.S_IROTH | stat.S_IWOTH)

# オーナーを UID=1000, GID=1000 に設定
try:
    os.chown(path, 1000, 1000)
except Exception:
    pass
```

---

## 7. 動作の緩慢さ・一時的な遅延に関する知見

### 概要
コンテナの再作成・再ビルド直後や、Gateway デーモンの再起動直後において、プロンプト入力やツール実行の応答が一時的に緩慢（もたつく）になる現象が発生することがある。

### 主な原因
1. **コンテナ・ランタイムのウォームアップ:**
   - 再起動直後は Python のバイトコード生成、キャッシュ再構築、データベース接続の確立がバックグラウンドで行われるため、一時的に CPU/IO が高負荷になる。
2. **Docker サンドボックスの初期化オーバーヘッド:**
   - 初回やコンテナ再接続時の `execute_code` 呼び出しなどで、サンドボックス用イメージ（`nousresearch/hermes-sandbox:desktop` 等）の立ち上げやボリュームマウント確立にウェイトが発生する。
3. **Gateway デーモンの同期とリカバリ:**
   - 前回のプロセスが非正常終了（UNCLEANLY）した後の起動時、バックグラウンドでのヘルスプローブやタスク・Cron の同期処理、ロック解放待ちが走ることで初期応答にわずかな遅延が生じる。
- 一時的なものであれば時間経過とともに正常に復旧するため、基本的に追加の対応は不要。

---

## 8. Citations (参考リンク)

- [Configure Docker Terminal Backend - Hermes Agent How-to](https://hermes-agent.ai/how-to/configure-docker-terminal-backend#steps)
- [Configuration Guide: Docker Backend - Hermes Agent](https://hermesagent.com/docs/user-guide/configuration#docker-backend)
- [GitHub Issue #92238 - NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent/issues/92238)






