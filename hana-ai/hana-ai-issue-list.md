# Hana AI Issue List

## Issues / Tasks

| No. | Status | Category | Description | Countermeasure (解決策) |
| - | - | - | - | - |
| 1 | TODO | Environment / Docker | Docker sandbox 環境における WeasyPrint 等の外部依存ライブラリ（`libgobject`, `libpango`, `libharfbuzz` 等）の不足解消および、専用 Dockerfile の作成・ビルド対応。 | - |
| 2 | TODO | Gateway / Cron | **GatewayUnavailableError (profile_mismatch):** 2コンテナ構成での手動実行/Cron実行時のエラー。コンテナ間の `HERMES_HOME` パス不一致や Loopback 接続不可が原因。公式修正（PR #9618）待ち。 | CLI 手動実行（`hermes cron run`）で運用、詳細は `hermes-manual-cron-issue.md` 参照。 |
| 3 | SOLVED | WebUI / UX | **フォルダアイコンのドラッグ＆ドロップ（D&D）移動の未サポート（仕様）:** Hermes WebUI のファイルブラウザにおいて D&D による階層移動は未サポート（仕様として確認済み）。 | チャット指示によるツール実行やホスト側操作で対応。 |
| 4 | SOLVED | Skills / Storage | **スキル管理（`skill_manage`）による `~/.hermes/skills` への書き込み不整合:** コンテナ環境（Docker）において、デフォルトの `~/.hermes/skills` が読み取り専用（`ro`）ボリュームとしてマウントされているため、スキル作成・書き込みが失敗する問題。 | `config.yaml` に `skills.create_dir: /workspace/skills` および `skills.external_dirs: [/workspace/skills]` を設定し、書き込み可能なワークスペース配下にスキル保存先を変更。 |
| 5 | SOLVED | WebUI / Storage | **アタッチメントのワークスペース内非表示化とサンドボックス共有:** WebUI のアップロードファイルがワークスペース一覧に露出する課題。 | 環境変数 `HERMES_WEBUI_ATTACHMENT_DIR=/workspace/.directory/attachments` を設定し、ドット（`.`）付き隠しフォルダを活用して非表示化とサンドボックス共有を両立。また、コンテナ側の実行オーナー権限については `WANTED_UID` と `WANTED_GID` を用いて適切にオーナー・グループ（1000:1000等）が維持されるように設定・対応。 |
| 6 | TODO | WebUI / UI Customization | **WebUI のメッセージ背景（または画面背景）への画像・カスタムスタイルの適用:** Hermes WebUI のチャットメッセージ背景やメインエリアに対して、カスタム画像やガラスモーフィズム（すりガラス効果）などの背景画像を設定・カスタマイズする機能の調査・実装。 | 拡張機能（Theme Creator）の導入、またはカスタム CSS 変数（`--bg` / `--main-bg` など）を用いたテーマ定義の検討。 |
| 7 | TODO | WebUI / Workspace | **WORKSPACE 名の変更機能:** WebUI 上または設定ファイルにおいて、現在表示されているワークスペース名（例: `/workspace` やデフォルト名）を任意の名称に変更・リネームする機能の調査・実装。 | 設定ファイル（`settings.json` や環境変数等）でのワークスペース名変更オプションの確認。 |
| 8 | TODO | WebUI / Workspace | **WebUI の初期表示ワークスペースを `workspace/`（利用者固有データ置き場）に設定:** 利用者固有のデータ（biz-analysis, promotion等）が `/workspace/workspace/` に集約されているため、WebUI の初期表示をそこに合わせる対応。 | 環境変数 `HERMES_WEBUI_DEFAULT_WORKSPACE=/workspace/workspace` を `hermes-webui` サービスに設定。 |
| 9 | SOLVED | File Permissions / WebUI | **ファイル削除時の `Permission denied` エラー (`[Errno 13]`):** エージェント（root等）が作成したファイルのオーナーが root になり、WebUI から削除しようとした際に拒否される問題。 | ファイル生成時に `os.chmod(path, 0o666)` および `os.chown(path, 1000, 1000)` を強制適用するカスタムスキル（`auto-chown-workspace`）を導入して解決。 |
| 10 | TODO | Architecture / Security | **システム管理ファイル（`skills/`, `CONTEXT.md`, `hana-ai/` 等）のサンドボックス外（コンテナ外）への分離:** 一般ユーザーへの提供を見据え、利用者から見えない・触れないよう、システム管理ファイルをサンドボックス環境（`/workspace`）から完全に切り離すアーキテクチャの設計・実装。 | システム管理領域をエージェントの内部ストレージ（`~/.hermes/` 配下など）や専用ボリュームに移動し、ユーザーワークスペースには利用者固有データのみを残す構成への改修。 |
| 11 | TODO | Performance / Sandbox | **サンドボックス（`nousresearch/hermes-sandbox:desktop`）の多重起動によるシステム高負荷（緩慢化）の対策:** `config.yaml` の `terminal.container_persistent: true` によりサンドボックスコンテナが複数立ちっぱなしになり、システム全体の動作が重くなる問題。 | `terminal.container_persistent: false` に変更し、使い捨て（エフェメラル）コンテナとして動かすことでリソース消費を抑制（現在様子見中）。 |
