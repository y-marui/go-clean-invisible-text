---
description: "ファイル単位の依存関係マップ。cleaner、allowlist、pre-commit 連携の各ファイルの役割と依存を扱う。変更の影響範囲を調べるとき、コードの場所を探すときに読む。"
---
# File Map

_Last updated: 2026-08-31_

## cleaner

| File | Role | Key dependencies |
|---|---|---|
| `internal/cleaner/cleaner.go` | `Clean()`: single-pass scan, ZWJ/ZWNJ context resolution, output assembly | `internal/cleaner/tables.go` |
| `internal/cleaner/tables.go` | Versioned code-point classification tables and `classify()` | — |
| `internal/cleaner/cleaner_test.go` | Table-driven, context-matrix, and idempotency tests | `internal/cleaner` |

## allowlist

| File | Role | Key dependencies |
|---|---|---|
| `internal/allowlist/allowlist.go` | `ParseFlag()`/`LoadFile()`: parse `--allow`/config-file rules; `Resolve()`: path-filter and union rules into `internal/cleaner.Options.AllowRules` for one file | `internal/cleaner` |
| `internal/allowlist/allowlist_test.go` | Rule parsing, path scoping, and overlapping-rule union tests | `internal/allowlist` |

## pre-commit integration

| File | Role | Key dependencies |
|---|---|---|
| `.pre-commit-hooks.yaml` | Shipped hook manifest: `clean-invisible-text-check`, `clean-invisible-text-fix` | `cmd/clean-invisible-text` |
| `test/precommit/precommit_test.go` | End-to-end fixture: builds the binary, runs both hooks via `pre-commit` in a scratch git repo, asserts exit codes and file content | `pre-commit` CLI (self-skips if absent), `cmd/clean-invisible-text` |

Note: this file does not yet cover `internal/cli/`, `internal/mutate/`, or
`cmd/clean-invisible-text/` — out of scope for this change; worth a follow-up
pass.
