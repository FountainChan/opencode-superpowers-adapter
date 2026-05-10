# ⚠️ Deprecated — This repository has been merged

This adapter has been merged into **[opencode-cc-adapter](https://github.com/FountainChan/opencode-cc-adapter)**, a unified plugin that combines:

- 🔗 `opencode-cc-commands-adapter` — `.claude/commands/` bridge
- ⚡ `opencode-superpowers-adapter` (this repo) — Superpowers skill bootstrap

## Migration

```bash
cd ~/.config/opencode

# Remove old plugin references
npm uninstall cc-commands-adapter superpowers-adapter

# Install the unified plugin (local path or GitHub)
npm install /path/to/opencode-cc-adapter
# or: npm install FountainChan/opencode-cc-adapter
```

Update `opencode.json`:

```json
{
  "plugin": ["cc-adapter"]
}
```

👉 **New repo: [FountainChan/opencode-cc-adapter](https://github.com/FountainChan/opencode-cc-adapter)**
