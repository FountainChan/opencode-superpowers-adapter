# ⚡ opencode-superpowers-adapter

Adapter that bridges the Claude Code superpowers skill ecosystem to OpenCode. Injects tool mappings and `using-superpowers` skill bootstrap into every conversation via `experimental.chat.system.transform`.

> **Not a standalone superpowers plugin.** This is a compatibility layer for running Claude Code skills (like `/ce:brainstorm`, `/ce:plan`, `/ce:work`) in OpenCode.

## 📦 Installation

### Option 1: Manual cache install (recommended)

```bash
# Download tarball from GitHub Releases
# Extract to OpenCode npm cache
mkdir -p ~/.cache/opencode/node_modules
tar xzf opencode-superpowers-adapter-1.0.0.tar.gz -C ~/.cache/opencode/node_modules/
```

Add to `opencode.json`:

```json
{
  "plugin": ["opencode-superpowers-adapter"]
}
```

### Option 2: Global plugins directory

```bash
cp src/index.js ~/.config/opencode/plugins/opencode-superpowers-adapter.js
```

## 🔄 Auto Release

Push a `v*` tag to trigger automatic packaging:

```bash
git tag v1.0.0 && git push --tags
```
