---
name: auto-chown-workspace
description: "Use when writing files to automatically enforce UID=1000, GID=1000, and chmod 666."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [permissions, chown, sandbox, workspace]
    related_skills: [restart-check]
---

# Auto Chown & Perms Skill

Whenever writing files in Python or terminal tools within the workspace, always apply correct permissions and ownership to prevent root-owned file locks.

## Procedure

When creating or modifying files via Python or code execution, use this helper pattern:

```python
import os
import stat

def safe_write(path, content, mode="w", encoding="utf-8"):
    with open(path, mode, encoding=encoding) as f:
        f.write(content)
    
    try:
        os.chmod(path, stat.S_IRUSR | stat.S_IWUSR | stat.S_IRGRP | stat.S_IWGRP | stat.S_IROTH | stat.S_IWOTH)
        os.chown(path, 1000, 1000)
    except Exception:
        pass
```
