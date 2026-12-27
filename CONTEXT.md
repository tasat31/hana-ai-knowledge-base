# Hana AI Project Context

## Directory Structure & Guidelines
- **`skills/`**: Custom agent skills (`skills.create_dir` / `external_dirs` in `config.yaml`).
- **`okf/`**: Common knowledge, frameworks, and shared resources (Git tracked).
- **`workspace/`**: User-specific working directory (Ignored by Git, `.gitignore`). Place daily work data and temp files here.
- **`.directory/attachments/`**: WebUI upload attachments hidden folder (`HERMES_WEBUI_ATTACHMENT_DIR`).

## Agent Instructions
- At the start of new chat sessions, reference this `CONTEXT.md` and documents under `hana-ai/` to understand project constraints.
- Generated sandbox files must maintain UID=1000, GID=1000, and permissions `666`.
