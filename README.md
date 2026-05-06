# ⚡ opencode-superpowers

Kickstart every OpenCode session with full superpowers context. Automatically injects tool mappings, skill locations, and using-superpowers bootstrap into every conversation via `experimental.chat.system.transform`.

## 📦 Installation

### Option 1: Manual cache install (recommended)

```bash
# Download tarball from GitHub Releases
# Extract to OpenCode npm cache
mkdir -p ~/.cache/opencode/node_modules
tar xzf superpowers-1.0.0.tar.gz -C ~/.cache/opencode/node_modules/
```

Add to `opencode.json`:

```json
{
  "plugin": ["superpowers"]
}
```

### Option 2: Global plugins directory

```bash
cp src/index.js ~/.config/opencode/plugins/superpowers.js
```

## 🔄 Auto Release

Push a `v*` tag to trigger automatic packaging:

```bash
git tag v1.0.0 && git push --tags
```
