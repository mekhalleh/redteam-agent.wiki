> 🇬🇧 English — see the [version française](Rebuild-FR) · [Home](Home)
> · No secret here: secret values are in Vaultwarden, named by their item only.

# Rebuild from scratch

Total-loss runbook: rebuild `redteam-agent` from source, re-sync the knowledge
base from htb-autopwn, and re-wire the Claude↔Kimi bus — using only GitHub
(source) and the orchestrator's **Vaultwarden base** for secrets. This repo stores
no secret value in git; every secret below is fetched from Vaultwarden by its item
name, never from this page. The git-ignored `workspaces/` is engagement data and
is **not** part of a rebuild — it is never committed and never restored here.

## What you need

- GitHub access to the `redteam-agent` repository (and read access to the source
  `htb-autopwn` for the KB export, and Privateer for the push path).
- The orchestrator **Vaultwarden base** reachable (vault-api), for the managed
  secrets named by item below.
- The jarvis control plane checkout, since `redteam-agent` is orchestrated from
  there.

## Steps

1. **Clone and branch.** Clone the repository and work on a `feature/`/`fix/`/
   `chore/` branch off `develop`, in a worktree — never directly on `develop` or
   `main`.
2. **Activate the hook.** `core.hooksPath` is local and not committable, so set it
   in the clone and each worktree:
   `git config core.hooksPath .githooks` (verify it points to `.githooks` and the
   hook is executable). See [Troubleshooting](Troubleshooting-EN).
3. **Re-wire the Claude↔Kimi bus.** Ensure `.kimi-code/skills` → `../.claude/skills`
   and `.kimi-code/agents` → `../.claude/agents` are the only entries in
   `.kimi-code/`, both relative symlinks (the consolidated precommit axis enforces
   this).
4. **Restore the environment file.** Recreate the local git-ignored `.env` from the
   tracked, value-free `template.env`; fill each value from the Vaultwarden base by
   item name (for example the KB-sync/publish credentials and any Privateer
   ingestion credential). The wiki names the item, never the value — confirm the
   exact item names with the RSSI inventory.
5. **Re-sync the knowledge base.** Run `sync pull` against the target htb-autopwn
   release/version to fetch `handbook/kb-export.json` into `kb/` (content-addressed
   by `content_sha256`; a no-op when unchanged). The engine never writes back into
   htb-autopwn. See [Knowledge transfer](Knowledge-Transfer-EN).
6. **Verify the clean-room gate.** Confirm the sync validation rejects any record
   that looks like a payload or a secret, and that `kb/` holds references/metadata
   only.
7. **(Optional) Re-wire the Privateer push.** If the knowledge share is in scope,
   confirm `sync push --privateer` targets Privateer's own ingestion path (never a
   direct DB write) and that the push stays human-reviewed before it lands.

## Verify

- The pre-commit hook runs and its hard secret gate blocks a forbidden file.
- `sync pull` populates `kb/` and a re-run is a no-op.
- A phase agent dispatched by the orchestrator returns a KB-cited proposal and
  makes no go/no-go.
- An engagement start asks for type and mode and writes `workspaces/<name>/scope.md`
  (git-ignored). See [Engagements](Engagements-EN).

## Related

- [Architecture](Architecture-EN) · [Knowledge transfer](Knowledge-Transfer-EN)
- [Security](Security-EN) · [Troubleshooting](Troubleshooting-EN)
