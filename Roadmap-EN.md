> 🇬🇧 English — see the [version française](Roadmap-FR) · [Home](Home)
> · No secret here: secret values are in Vaultwarden, named by their item only.

# Roadmap

Staged build of the redteam-agent engine. Each stage is split into small
sub-stages; every sub-stage ends at a clean checkpoint (tests green, committed,
**pushed**) so work is never lost and can resume in a fresh session.

## Stage 0 — Foundation ✅ (done)

Scaffold, `AGENTS.md` (directives 1–9), README, `docs/kb-contract.md`, the six
phase agents, and the `engine/kb/sync/validation` layout. Baseline onboarded
(tracked pre-commit, gitleaks + `.gitleaksignore`, `.kimi-code/{skills,agents}`,
the `precommit` skill). Claude↔Kimi **bus** (`.mcp.json`). Engagement **type**
(whitebox/greybox/blackbox/redteam) + **mode** (scoped/blackhat) + the
git-ignored `workspaces/`. Registered as the 5th jarvis-orchestrated repository.
Bilingual wiki.

## Stage 1 — Knowledge transfer ✅ (done)

- **1a (htb-autopwn side) — done:** `tools/kb_export.py` emits
  `handbook/kb-export.json` — one framework-referenced record per handbook item
  (id, bilingual title, category, framework references, context tags, provenance
  with `content_sha256`), **no raw payloads** (clean-room). Wired as a late
  `consolidate.sh` phase-2 step (runs after `handbook_build`, which it reads).
  182 records. See `docs/kb-contract.md`.
- **1b (redteam-agent side) — done:** `sync/pull.py` fetches the export (via
  `--from`, `$HTB_KB_EXPORT_URL` or the sibling clone) and validates it against
  the `kb-export/1` schema and the clean-room rule — it refuses any forbidden
  key, secret pattern or long base64/hex blob — then writes it deterministically
  to `kb/kb-export.json` + `kb/SOURCE.json`. Content-addressed and idempotent (an
  unchanged export is a git no-op); `--check` gates staleness. Read-only toward
  the source.

## Stage 2 — Orchestration loop (skeleton, no real offense)

`engine/` reads `workspaces/<name>/scope.md`, enforces the **type / mode /
authorization gate**, chains the phase agents (recon → …) with human-in-the-loop
checkpoints, and logs. No offensive execution yet.

## Stage 3 — Validation harness (regression)

`validation/` replays a documented vector of a given knowledge version against an
**authorized** target (own lab / HTB) and checks it still reproduces.

## Stage 4 — Privateer feed

`sync/push_privateer.py` maps `kb/` records to Privateer's `kb_*` schema **through
Privateer's own ingestion path** (never a direct DB write), provenance preserved,
human-reviewed. Blocked until Privateer's Stage-10 ingestion is ready.

## Stage 5 — Live engine (authorized engagements)

Wire the phase agents + rig execution + OPSEC + audit into real **authorized**
runs, human-in-the-loop throughout. The largest and most sensitive stage.

## Guardrails (all stages)

Authorized targets only in every mode; clean-room (references/metadata, never
payloads); rig execution is an operator-gated action; engagement data stays in
the git-ignored `workspaces/`.
