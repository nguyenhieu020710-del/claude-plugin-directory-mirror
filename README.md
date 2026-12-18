# Claude Plugin Directory — Local Mirror

A local mirror of the **Anthropic Plugin Directory** marketplace (5,873 plugins), rebuilt from your local cache so it works without signing in to claude.ai.

## What this is

The Anthropic Directory is normally hosted on claude.ai and requires authentication. Since you can't (or don't want to) sign in, this repo provides the same plugin catalog as a GitHub-hosted marketplace that you can add to Claude Code:

```bash
claude plugin marketplace add nguyenhieu020710-del/claude-plugin-directory-mirror
claude plugin install <plugin-name>@claude-plugin-directory-mirror
```

## Contents

- `.claude-plugin/marketplace.json` — the full marketplace manifest with 5,873 plugin entries (name, description, source repo, reviewed commit)

## Caveats

- This is a **snapshot** from your local cache, not the live directory. It won't auto-update with new plugins added to the Anthropic Directory.
- Plugin names were normalized where needed (e.g., "Superpowers", "Design", "Engineering") — install using the `pluginId` shown by `claude plugin list --available --json`.

## Add to Claude Code

```bash
claude plugin marketplace add nguyenhieu020710-del/claude-plugin-directory-mirror
```

Then browse and install:

```bash
claude plugin list --available --json
claude plugin install Superpowers@claude-plugin-directory-mirror
```
