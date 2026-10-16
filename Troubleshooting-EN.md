> 🇬🇧 English — see the [version française](Troubleshooting-FR) · [Home](Home)
> · No secret here: secret values are in Vaultwarden, named by their item only.

# Troubleshooting

Common problems when working in `redteam-agent` and how to resolve them. None of
the fixes below involves a secret value or an engagement detail.

## The pre-commit hook does not run

`core.hooksPath` is local git config and is not committable, so it must be set per
clone and per worktree:

```
git config core.hooksPath .githooks
git config --get core.hooksPath      # -> .githooks
ls -l .githooks/pre-commit           # -> executable
```

Never commit with `--no-verify` — fix the cause instead (AGENTS.md directive 5).

## The hook blocks the commit

Read the `pre-commit:` lines on stderr; they name the cause. The usual ones:

- **Forbidden file staged** — a `.env`/`.env.*` (except `template.env`),
  `SECRETS.md`, `*.local.md`, `.claude/settings.local.json`, or key material
  (`*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`). These are git-ignored by design;
  unstage it (`git restore --staged <file>`).
- **gitleaks / offline pattern gate** — a token, key or webhook was detected in
  the staged diff. Remove the secret; if it is a documented false positive, add it
  to `.gitleaksignore` (and explain why). Never silence the gate.
- **Conformant axis** — a syntax error in a staged `*.sh`/`*.py`/`*.js`/`*.mjs`/
  `*.rb`, invalid JSON/TOML, or bad agent/skill frontmatter. Fix the syntax,
  re-stage, commit again.
- **Consolidated axis** — `.kimi-code/` contains something other than the two
  relative symlinks `skills` → `../.claude/skills` and `agents` →
  `../.claude/agents`. Restore exactly those two symlinks.

## The KB sync pulls nothing / is a no-op

`sync pull` is content-addressed by `content_sha256`: when the htb export has not
changed, it is intentionally a no-op. To force a re-check, confirm the target
htb-autopwn release/version and that `handbook/kb-export.json` exists and is
current on the producer side. The engine never writes back into htb-autopwn, so a
missing export is fixed on the htb side, not here.

## A KB record is rejected on sync

The consumer validates each record against the schema and the clean-room rule. A
record that looks like a payload or a secret is rejected by design. Check the
record on the producer side: it must carry references and metadata only — no
payload body. See [Knowledge transfer](Knowledge-Transfer-EN).

## Kimi does not see a skill or an agent

Kimi reads `.kimi-code/skills` and `.kimi-code/agents`, which are relative symlinks
to `.claude/skills` and `.claude/agents`. If a skill/agent is missing in Kimi,
verify the symlinks resolve and that the agent frontmatter uses only the fields
both tools read (`name` = file name, `description`, `tools`/`disallowedTools` as a
comma list).

## A phase agent tries to decide or execute

By design the phase agents are analysis/prepare only and disallow `Edit`/`Write`/
`NotebookEdit`; they never make the go/no-go and never fire an offensive action.
If an agent appears to propose a decision as if final, the orchestrator must
re-verify the claim and present it to the operator — the agent's output is a
proposal, not an action. See [Engine](Engine-EN).

## Authorization is unclear for a target

Stop. The engine never proceeds on assumption. Confirm with the operator that the
target is owned or explicitly authorized, record the type and mode in
`workspaces/<name>/scope.md`, and only then continue. See
[Engagements](Engagements-EN).

## Related

- [Security](Security-EN) · [Engine](Engine-EN) · [Engagements](Engagements-EN)
- [Rebuild from scratch](Rebuild-EN)
