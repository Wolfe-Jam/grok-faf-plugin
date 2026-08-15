# faf — Foundational Context Layer for Grok Build

Auto-discovers `project.faf`, scores it with ZEPH, and makes it the single source of truth inside Grok Build sessions.

**Plugin name:** `faf` · **Version:** 1.0.0 · **Layer:** context (`.faf`)

Part of the FAF family: **faf** (context) · **faf-memory** (`.fafm`) · **faf-agent** (`.fafa`, later).

## Install

```bash
grok plugin install Wolfe-Jam/grok-faf-plugin --trust
```

Or from a local clone:

```bash
grok plugin install /path/to/grok-faf-plugin --trust
```

Enable if needed (`[plugins] enabled = ["faf"]` or Plugins tab → Space). Reload with **`r`** in the Plugins tab or start a new session.

## Path first

Scoring is **cwd-relative**. Always give the user an **absolute path** before trusting a score.

| Intent | What to do |
|--------|------------|
| **This plugin (dogfood)** | `cd` into this repo, then `/faf:faf-score` |
| **Any real project** | `cd` into that repo, or pass the full path to `project.faf` |
| **Home stub** | `~/project.faf` is often **not** a product — honest low scores are expected |

Every skill report and SessionStart line should **lead with the absolute `project.faf` path**.

## What it does

- **SessionStart:** discovers nearest `project.faf`, prints **absolute path**, writes a receipt
- **Skills:** `faf-context`, `faf-score` — always report path before score/tier
- **MCP:** live [grok-faf-mcp](https://github.com/Wolfe-Jam/grok-faf-mcp) at `https://mcpaas.live/grok/mcp/v1` (ZEPH default)
- **Philosophy:** `.faf` is the Foundational Context Layer. Everything else is derived.

## Dogfood

This repo carries its own `project.faf` (✪ Trophy target).

```bash
cd /path/to/grok-faf-plugin
# in Grok Build:
# /faf:faf-score
```

## Citation

> Wolfe, J. (2025). *Format-Driven AI Context Architecture: The .faf Standard for Persistent Project Understanding*. Zenodo. https://doi.org/10.5281/zenodo.18251362

> Wolfe, J. (2026). *Why Agents Need a Passport: .fafa — Portable Identity for the Agentic Era*. Zenodo. https://doi.org/10.5281/zenodo.21951641

## License

MIT — FAF Foundation
