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

## Stage 2 — Orchestration loop ✅ (done)

`engine/run.py` reads the git-ignored `workspaces/<name>/scope.md`, enforces the
**type / mode / authorization gate** (authorization mandatory in every mode; a
`scoped` engagement needs its RoE; any `<placeholder>` fails — stop and ask),
lays out the ordered phase chain (`recon → web → access → privesc → post-exploit`,
or `challenge`) with the KB categories each phase draws from the synced
`kb/kb-export.json`, and advances **one human-in-the-loop checkpoint at a time**
with per-engagement logging. Commands: `init` / `gate` / `plan` / `advance` /
`status`. **No offensive execution** (that is Stage 5).

## Stage 3 — Validation harness (regression) ✅ (done)

`validation/check.py` is a **knowledge-regression** harness: a documented
*vector* records the KB records a validated path relied on (by id +
`content_sha256`) and the knowledge version; the harness re-checks each vector
against the synced `kb/kb-export.json` and reports **PASS** (present, unchanged),
**DRIFTED** (present, digest moved → re-validate) or **MISSING** (gone →
regression, non-zero exit). It checks the transferred knowledge, not a live
target — **nothing is executed**; vectors are references only, no payload. Live
replay of a vector on an authorized target is Stage 5.

## Stage 4 — Privateer feed (parked)

`sync/push_privateer.py` will map `kb/` records to Privateer's `kb_*` schema
**through Privateer's own ingestion path** (never a direct DB write), provenance
preserved, human-reviewed. **Deliberately not started** — it waits on Privateer's
Stage-10 ingestion, and Privateer is out of scope for now (operator decision,
2026-10-16).

## Stage 5 — Live engine (authorized engagements)

Wire the phase agents + rig execution + OPSEC + audit into real **authorized**
runs, human-in-the-loop throughout. The largest and most sensitive stage — it is
not a desk build: it belongs to real authorized engagements, not this
foundation work.

## Guardrails (all stages)

Authorized targets only in every mode; clean-room (references/metadata, never
payloads); rig execution is an operator-gated action; engagement data stays in
the git-ignored `workspaces/`.
