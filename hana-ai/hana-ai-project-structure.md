# Hana AI プロジェクト・ワークスペース設計

本書は、マルチコンテナ（`hermes-agent` + `hermes-webui`）および Docker サンドボックス環境における、Hana AI プロジェクトの標準的なディレクトリ構成、Git 管理方針、および新規チャット開始時の `CONTEXT.md` 自動ロード設定についてまとめた設計書です。

---

## 1. 標準ディレクトリ構成案

リポジトリ直下（`/workspace`）およびその周辺の標準フォルダ構成を以下のように定義する。

```text
/workspace/
├── .directory/
│   └── attachments/       # [Git管理対象] WebUI アタッチメントの隠し保存先（HERMES_WEBUI_ATTACHMENT_DIR）
├── skills/                # [Git管理対象] カスタムエージェントスキル（skills.create_dir / external_dirs）
├── okf/                   # [Git管理対象] 共通ルール、フレームワーク定義、ナレッジ・リソース等
├── workspace/             # [Git管理外 .gitignore] 利用者固有の作業場所・一時データ置き場
└── CONTEXT.md             # [Git管理対象] 新規チャットやエージェント起動時に読み込むプロジェクト仕様・文脈
```

---

## 2. Git 管理方針

* **Git 管理対象 (`git add` するもの)**
  - `.directory/attachments/` （必要に応じたアセット類）
  - `skills/` （共通スキル定義）
  - `okf/` （オープンナレッジ・フレームワーク等）
  - `CONTEXT.md` （プロジェクト仕様書のベース）
* **Git 管理外 (`.gitignore` 対象)**
  - `workspace/` （利用者固有の作業データ、テスト出力、一時ファイルなど）

---

## 3. `.gitignore` の設定例

`/workspace/.gitignore` に以下を記述して、利用者固有の作業場所をリポジトリから除外する。

```text
# 利用者固有の作業領域を除外
workspace/

# OS・一時ファイル等の除外
.DS_Store
Thumbs.db
__pycache__/
*.pyc
```

---

## 4. `CONTEXT.md` による新規チャット時の文脈ロード設定

新規チャットやセッション開始のタイミングでプロジェクトのディレクトリ構成やルールをエージェントに自動認識させるため、`/workspace/CONTEXT.md` を配置する。

### `/workspace/CONTEXT.md` のテンプレート例

```markdown
# Hana AI Project Context

## ディレクトリ構造と方針
- **`skills/`**: カスタムスキルの配置場所（`config.yaml` の `skills.create_dir` / `external_dirs` で指定）。
- **`okf/`**: 共通ナレッジおよびフレームワーク定義。
- **`workspace/`**: 利用者固有の作業場所（Git管理外）。日々の作業データや一時ファイルはここに配置する。
- **`.directory/attachments/`**: WebUI のアップロードファイル保存先（隠しフォルダ）。

## エージェントへの指示
- 新規チャットセッション開始時は、本ファイル（`CONTEXT.md`）および `hana-ai/` 配下の Issue リスト、デプロイガイドを参照してプロジェクトの前提条件を把握すること。
- ファイル生成時は UID=1000, GID=1000、パーミッション `666` を維持すること。
```

### 自動ロードの設定
Hermes Agent の仕様上、ワークスペース直下に置かれた `CONTEXT.md` はエージェントのセッション初期化時に自動的にコンテキストとして読み込まれるため、追加の複雑な設定なしで常に最新のプロジェクト構成を全セッションで共有できます。
