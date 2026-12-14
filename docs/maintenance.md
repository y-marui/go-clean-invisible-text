---
description: "docs/ を更新するためのローカル LLM（読み取り専用）向けプロンプト集。architecture.md の更新手順を扱う。ドキュメントの定期更新をするときに読む。"
---
# Maintenance

Prompts for a local LLM (read-only) to draft updates to `docs/` files. The
primary AI must verify every claim against the real files before saving.

## Update docs/architecture.md

```
Survey this Go repository's top-level and internal/ package structure.

Steps:
1. List directories under the repository root and internal/, one level deep.
2. Read go.mod and any existing docs/architecture.md.
3. Produce an updated docs/architecture.md following this format, with every
   claim backed by a file path:

   # Architecture

   ## Overview
   <!-- 3 lines max -->

   ## Entry Points
   - `path/file` — description

   ## Directory Structure
   | Directory | Role |
   |---|---|

   ## Key Dependencies
   | Library / module | Purpose |
   |---|---|

Note: Overview must stay within 3 lines. Do not list every file.
List only genuinely key dependencies, not the full go.mod.
```
