> 🇬🇧 English — see the [version française](Security-FR) · [Home](Home)
> · No secret here: secret values are in Vaultwarden, named by their item only.

# Security

`redteam-agent` is an offensive-capable engine, so its guardrails are
non-negotiable. They hold identically in Claude Code and Kimi, because they live
in `AGENTS.md`, the git hook and the scripts — never only in one tool's settings.

## Authorized engagements only

Any exercise of a target runs strictly inside a **written authorization** — an HTB
subscription on HTB targets, or the operator's own lab. No scanning or exploitation
happens outside that scope. When authorization is unclear, the engine stops and
asks. Every engagement declares its type and mode in a git-ignored scope file; see
[Engagements](Engagements-EN).

## Human-in-the-loop, never autonomous offense

The engine suggests, prepares and validates — it **never fires an offensive
action, and never pushes to Privateer, on its own**. The jarvis orchestrator
re-verifies every claim; the operator approves every consequential action. The
phase agents are analysis/prepare only and the rig executes only after the go.

## Clean-room — references & metadata, never raw payloads

The knowledge this repo carries or emits holds framework references (MITRE ATT&CK,
OWASP WSTG/MASVS, PTES, CWE/CAPEC), context tags and provenance — **never exploit
payloads or secrets**. The KB sync rejects anything that looks like a payload or a
secret. This matches Privateer's clean-room discipline end to end. See
[Knowledge transfer](Knowledge-Transfer-EN).

## OPSEC — no leakage

A flag, target secret or engagement detail **never leaves the engagement
artifacts** and never enters a doc, wiki or commit. Engagement data — including
loot and flags — lives only in the git-ignored `workspaces/`. That is why nothing
in this wiki names a real target, a flag or a solution.

## Secrets — in `.env` / Vaultwarden, never in git

Operational secrets live only in:

- the local **git-ignored `.env`** — the tracked `template.env` is the value-free
  placeholder;
- the **orchestrator Vaultwarden base**, fetched by item name;
- or the **platform secret store**.

No secret value is ever written into a shared or published document. This wiki
names an item, never a value.

## The precommit hard gate

The tracked `.githooks/pre-commit` judges the **staged index only** and cannot be
bypassed (`--no-verify` is forbidden). Its hard secret gate runs first and blocks:

- **Forbidden files** — a staged `.env`/`.env.*` (except `template.env`),
  `SECRETS.md`, `*.local.md`, `.claude/settings.local.json`, and key material
  (`*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`).
- **gitleaks** on the staged diff (the default ruleset + the Discord-webhook
  rule), honouring a documented `.gitleaksignore`, from `PATH` or a vendored
  binary — never downloaded.
- an **offline pattern gate** backstop that always runs and always blocks
  (GitHub/CF tokens, private keys, OpenRouter keys, Discord webhooks).

The four precommit axes — conformant / consolidated / stable / versioned — follow
the gate. See [Troubleshooting](Troubleshooting-EN) for what to do when it blocks.

## Decoupled toward the sources

The engine consumes htb-autopwn's KB only through the export contract and **never
writes** into htb-autopwn. It feeds Privateer only through Privateer's own
ingestion path — never a direct database write — preserving provenance, scope and
audit.

## Related

- [Engagements](Engagements-EN) · [Engine](Engine-EN) · [Knowledge transfer](Knowledge-Transfer-EN)
- [Troubleshooting](Troubleshooting-EN) · [Rebuild from scratch](Rebuild-EN)
