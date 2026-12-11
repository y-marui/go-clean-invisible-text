---
description: "このプロジェクト（clean-invisible-text、Go 製 CLI）の AI 向けコンテキスト。参照順、プロジェクト概要、適用している憲章の要点、ドキュメント同期ルール、プロジェクト固有ルール、禁止事項を扱う。タスク開始時に最初に読む。"
---
## Reference Order

AI reads the following in order at the start of a task:

1. `README.md` (overview, setup)
2. `DEVELOPING.md` (build, implementation conventions, naming)

Read as needed (any order):
- `CONTRIBUTING.md` (PR/Issue rules)
- `docs/architecture.md` (module/component structure)
- `docs/file-map.md` (file-level dependencies; explore and append if stale or missing)
- `docs/specification.md`, `docs/character-policy.md`, `docs/security-model.md`, `docs/cli.md` (behavior specification, the normative source)
- `docs/ui-design.md` (not applicable — this is a CLI tool)

## Project Overview

A cross-platform Go CLI that detects, explains, and safely cleans dangerous
invisible Unicode characters in UTF-8 plain text. Currently early v0.1: the
character-cleaning engine exists; the CLI commands do not yet.

### Technology Stack

- Go (see `go.mod` for the toolchain version)
- No external runtime dependencies beyond the Go standard library at this stage

### Main Directories

| Path | Role |
|---|---|
| `internal/cleaner/` | The single-pass cleaning engine (code-point tables, `Clean()`) |
| `docs/` | Normative specification, character policy, security model, ADRs |
| `docs/dev-charter/` | Shared dev-charter (`git subtree`, see below) |

## Applied Charter Principles

- Charter reference: use `docs/dev-charter/CHARTER_INDEX.md` to find the relevant topic, then read only that file
- YAGNI, minimal diff scope, reuse existing patterns before adding new ones — `docs/dev-charter/PRINCIPLES.md`
- Secrets and pre-commit security gates — `docs/dev-charter/SECURITY_POLICY.md`
- Public-facing text (README, CLI/error output, commit/PR text) is English; internal Japanese is fine — `docs/dev-charter/LANGUAGE_POLICY.md`
- Do not directly edit files under `docs/dev-charter/`; changes go through an Issue in the dev-charter repository and `git subtree pull`

### Charter Lookup

If a question relates to the charter, do **not** search every file; follow these steps:

1. Read `docs/dev-charter/CHARTER_INDEX.md` and identify the relevant topic file
2. Read only the identified file(s) (normally 1-2)
3. Propose or confirm with the user after consulting it

Do not guess; consult the charter before proposing or asking.

## Document Sync Rule

When a spec, rule, or structural change happens, update the related documentation
in the same piece of work. This includes files under `docs/` as well as root files
such as `AI_CONTEXT.md` and `README.md`.

## Project-Specific Rules

- The normative source for character handling is `docs/character-policy.md`. A
  change to `internal/cleaner/tables.go` that isn't already covered there requires
  updating that spec (or opening a decision Issue) in the same change — see
  `CONTRIBUTING.md`.
- A change that alters observable CLI/engine behavior must update the relevant
  specification file or add an ADR under `docs/decisions/`. Closed Issues are not
  the source of truth.
- Roadmap and task tracking live in GitHub Issues/Milestones under this repository
  (Issue #1 is the roadmap), not in Markdown files in this repo.
- `main` is kept in a state where a user could install and actually use the tool —
  not just internal scaffolding, docs, or an engine with no entry point. Do not open
  a PR to `main` until there is a working CLI (tracked by Issue #2:
  `check`/`fix`/`explain`/`clean` commands) that a user could realistically install
  and run (e.g. `go install .../cmd/clean-invisible-text@latest` producing a working
  binary). Until then, multiple feature/chore branches accumulating unmerged is
  normal, not a problem to fix. Work always happens on a branch first — never commit
  directly on `main`, even once a local merge+push (instead of a GitHub PR) is
  acceptable for the eventual integration.

### CI: `dev-charter-check.yml` deviates from the upstream template

`.github/workflows/dev-charter-check.yml` intentionally adds an extra `gate` job
(`name: Dev Charter / Required Checks`) not present in the plain dev-charter
template, and `ci.yml`'s pre-commit step has `check-charter-ci-template` added to
its `SKIP` list. This is temporary until
[y-marui/dev-charter#81](https://github.com/y-marui/dev-charter/issues/81) is
resolved upstream — the template's `check` job calls a reusable workflow that
GitHub never reports a status for when the calling job is skipped (as it is for
every `dependabot[bot]` PR), which left Dependabot PRs permanently blocked by
this repo's `main-protection` Ruleset. The `gate` job is a plain job so its name
is always reported; the Ruleset now requires `Dev Charter / Required Checks`
instead of `Check / check`. Once dev-charter#81 lands upstream and is pulled in
via `git subtree pull`, remove both the `SKIP` entry and this local `gate` job.

Separately: this repo's `main-protection` Ruleset has `bypass_actors: []` — nobody
gets an implicit merge bypass. And merging a PR that touches
`.github/workflows/*.yml` via an OAuth App/API token lacking the `workflow` scope
can 403; if that happens, merge directly from the GitHub web UI instead of
retrying via `gh`/MCP.

## AI Tool Assignments

- **Tools in use**: Claude Code, Codex, GitHub Copilot, local LLM (Ollama)
- **Canonical responsibilities**: `docs/dev-charter/AI_COLLABORATION_RULES.md`, "AI Tool Responsibilities" and "Rules for Multi-AI Usage"
- **Project-specific overrides**: none

## Prohibited Actions

- Adding telemetry or network transmission to the scanning/cleaning code paths (`docs/security-model.md`) — this tool is local-only
- Committing secrets or credentials
- Direct edits under `docs/dev-charter/`
