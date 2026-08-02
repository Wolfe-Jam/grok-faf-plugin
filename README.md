# faf — Foundational Context Layer for Grok Build

Auto-discovers `project.faf`, scores it with ZEPH, and makes it the single source of truth inside Grok Build sessions.

## Path first

Scoring is **cwd-relative**. Always give the user (and yourself) an **absolute path** before trusting a score.

| Intent | Path / command |
|--------|----------------|
| **This plugin (dogfood)** | `cd /Users/wolfejam/FAF/grok-build-plugin-faf` then `/faf:faf-score` |
| **Any real project** | `cd` into that repo, or pass the full path to `project.faf` |
| **Home stub** | `~/project.faf` is often **not** a product — honest low scores are expected |

Every skill report and SessionStart line should **lead with the absolute `project.faf` path**.

## Install

```bash
# From this directory (or pass the absolute path)
grok plugin install /Users/wolfejam/FAF/grok-build-plugin-faf --trust
```

Or via marketplace once published:

```bash
grok plugin marketplace add <your-repo>
grok plugin install faf --trust
```

## What it does

- **SessionStart:** discovers nearest `project.faf`, prints **absolute path**, writes a receipt
- **Skills:** `faf-context`, `faf-score` — always report path before score/tier
- **MCP:** full surface from the live grok-faf-mcp (ZEPH default)
- **Philosophy:** `.faf` is the Foundational Context Layer. Everything else is derived.

## Dogfood

This repo carries its own `project.faf` (target: ✪ TROPHY).

```bash
cd /Users/wolfejam/FAF/grok-build-plugin-faf
# in Grok Build:
# /faf:faf-score
```
