# Hermes 2コンテナ構成における Cron 手動実行エラー（`profile_mismatch`）調査レポート

## 1. 事象の概要

`hermes-agent`（Gateway / Cron デーモン）と `hermes-webui`（ブラウザ UI）を分離した 2 コンテナ構成において、以下の事象が発生する。

* **スケジュール定時実行**: 正常に実行・完了する。
* **WebUI からの手動実行（Run now）**: ジョブ本体が実行される前に以下のエラーで失敗し、`last_status: error` が記録される。

```text
GatewayUnavailableError: Gateway inaccessible: profile_mismatch
```

---

## 2. ジョブ登録状態の確認結果

`default` プロファイル上で確認したところ、失敗したジョブ（例: `513f353afbc7`「気象データ取得」）自体は別プロファイルではなく **`default` プロファイルに正しく登録されている**。

* `schedule`: `10 23 * * *`
* `deliver`: `local`
* `gateway_running`: `true`

論理プロファイル名は両方とも `default` であるにもかかわらず、手動実行時のみ `profile_mismatch` と判定される。

---

## 3. 根本原因（2段階の構造的要因）

### 3.1 第1の壁：コンテナ間の `HERMES_HOME` パス文字列の不一致（`profile_mismatch` の直接原因）

`hermes-agent` の Gateway エンドポイント検出処理（`hermes_cli/gateway_runtime.py` の `_endpoint()`）は、プロファイルの一致を `'default'` という論理名ではなく、**コンテナ内で解決された `HERMES_HOME` の絶対パス文字列（`Path(home).expanduser().resolve()`）** で厳密比較している。

2 コンテナ構成では、ホスト上の同じ `$HOME/.hermes`（または共有ボリューム）をマウントしていても、各コンテナ内のマウント先パスが異なる：

| コンテナ | コンテナ内の `HERMES_HOME` | 役割 |
| --- | --- | --- |
| `hermes-agent` | `/home/hermes/.hermes` | Gateway 起動時に制御ソケット上で `served_profiles: [{"home": "/home/hermes/.hermes", ...}]` を公開 |
| `hermes-webui` | `/home/hermeswebui/.hermes` | WebUI 起動時の `HERMES_HOME` |

そのため実行経路によって結果が分かれる：

1. **定時実行（成功）**:
   `hermes-agent` コンテナ内のスケジューラ（ticker）が自プロセス内で実行するため、`HERMES_HOME` が `/home/hermes/.hermes` で一致し正常に動作する。
2. **WebUI からの手動実行（失敗）**:
   WebUI の「Run now」はポート `8642` の Gateway HTTP API を呼ぶのではなく、**`hermes-webui` コンテナ内で子プロセスを起動して `cron.scheduler.run_job()` を直接呼び出す**（`api/routes.py` の `_run_cron_job_in_profile_subprocess`）。
   子プロセスが共有ボリューム上の制御ソケットへ問い合わせる際、呼び出し元の `wanted = "/home/hermeswebui/.hermes"` と Gateway 側の `served_profiles`（`"/home/hermes/.hermes"`）が文字列不一致となり、`_endpoint()` が `inaccessible / profile_mismatch` を返して即座に中断する。

### 3.2 第2の壁：2コンテナ構成における Loopback WebSocket 到達不可（上流の既知不具合）

仮に両コンテナの `HERMES_HOME` マウントパスを `/home/hermes/.hermes` に統一して `profile_mismatch` を解消しても、現行の実装では次の通信段階で失敗する。

* Gateway プロセス外から呼ばれた `cron.scheduler.run_job()` は `run_canonical_job()` にルーティングされ、Gateway の内部 WebSocket（**`127.0.0.1:<動的エフェメラルポート>` の Loopback 限定**）へ接続しようとする（`gateway_runtime.py` でも `api_origin` が Loopback IP であることを強制検証している）。
* `hermes-webui` と `hermes-agent` は別コンテナ（別ネットワーク名前空間）であるため、`hermes-webui` から `127.0.0.1:<ポート>` へ接続しても `hermes-agent` には到達できず、`GatewayClientError: Gateway connection failed; no local fallback` となる。

この問題は `hermes-webui` 公式リポジトリでも Critical Bug として認識されている：

* **Issue**: [nesquena/hermes-webui #9652 — Manual cron 'Run now' fails with GatewayClientError in two-container deployments](https://github.com/nesquena/hermes-webui/issues/9652)
* **修正 PR（進行中）**: [nesquena/hermes-webui #9618 — fix(cron): queue manual runs via trigger when a ticker serves the profile](https://github.com/nesquena/hermes-webui/pull/9618)
  * WebUI 側で子プロセス実行するのではなく、共有 `jobs.json` に手動実行トリガー（`trigger_job`）を書き込み、`hermes-agent` 側の ticker にプロセス内実行させる方式への改修。

---

## 4. 運用上の回避策（推奨）

定時実行自体は `hermes-agent` コンテナ内で正常に機能するため、構成を変更する必要はない。
Cron ジョブを今すぐ手動でテスト実行したい場合は、WebUI の「Run now」ボタンを使わず、**ホスト側から `hermes-agent` コンテナ内で CLI を実行**する。

```bash
# 1. ジョブ一覧と Job ID の確認
docker compose exec -u hermes hermes-agent hermes cron list

# 2. 指定した Job ID を hermes-agent 側で手動実行
docker compose exec -u hermes hermes-agent hermes cron run <JOB_ID>
# 例:
# docker compose exec -u hermes hermes-agent hermes cron run 513f353afbc7
```

`hermes-agent` コンテナ内で実行すれば、`HERMES_HOME`（`/home/hermes/.hermes`）も `127.0.0.1` のネットワーク名前空間も Gateway 本来と完全に一致するためエラーなく実行される。

---

## 5. 今後の恒久対応

1. **公式修正の取り込み（推奨）**:
   `nesquena/hermes-webui` の [Issue #9652](https://github.com/nesquena/hermes-webui/issues/9652) / [PR #9618](https://github.com/nesquena/hermes-webui/pull/9618) がマージ・リリースされた後に `hermes-webui` イメージを更新する。
   （※ トリガーキュー方式でもプロファイル判定の整合性が関わる場合は、必要に応じてマウントパス設定を確認する。）
2. **（参考）構成変更で WebUI ボタンを無理やり通す場合の条件**:
   どうしても現行バージョンで WebUI からの直接実行を通すには、「両コンテナの `HERMES_HOME` パスを `/home/hermes/.hermes` に統一」した上で、「`hermes-webui` に `network_mode: "service:hermes-agent"` を設定して Loopback（`127.0.0.1`）を共有（ポート公開設定も `hermes-agent` 側へ集約）」する必要があるが、影響範囲が大きいため 4 章の CLI 手動実行での運用を推奨する。
