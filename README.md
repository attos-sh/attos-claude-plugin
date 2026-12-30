# Attos Claude Code Plugin & Agent Skill

Official Claude Code plugin and portable agent skill for [Attos](https://attos.sh) — deterministic usage-based billing, real-time metering, atomic AI credit holds (`reserve` / `finalize`), entitlements, and margin analytics.

- **Docs:** https://docs.attos.sh
- **Agent Index:** https://attos.sh/llms.txt · https://docs.attos.sh/llms.txt
- **Hosted MCP (`sh.attos/mcp`):** `https://api.attos.sh/mcp`
- **Support:** `support@attos.sh`

## Install in Claude Code

```text
/plugin marketplace add attos-sh/attos-claude-plugin
/plugin install attos@attos
```

## Install the Skill (`skills.sh`)

```sh
npx skills add attos-sh/attos-claude-plugin
```

## What's Included

- **`skills/attos/SKILL.md`**: Canonical Attos onboarding, migration, exact `10^9` decimal string precision, two-phase credit hold, and SDK integration rules.
- **`.mcp.json`**: Pre-configured hosted HTTP MCP server (`https://api.attos.sh/mcp`, 59 tools and 6 prompts including 8-competitor migration compilation). Without credentials, `bootstrap_workspace` provisions an isolated sandbox on apply; supply `Authorization: Bearer <api_key>` via your client's secret settings to connect to an existing workspace.
- **Attos CLI (`v0.2.0`)**: Install or upgrade prebuilt macOS/Linux binaries via `brew install attos-sh/tap/attos` or `brew update && brew upgrade attos`.
- **`.claude-plugin/marketplace.json` & `plugin.json`**: Claude Code plugin marketplace manifest.

## Agent Rules

Drop `AGENTS.md`, `CLAUDE.md`, and `.cursor/rules/attos.mdc` into any repository with `attos init --agent-rules`.
