> 🇬🇧 English — see the [version française](Architecture-FR) · [Home](Home)
> · No secret here: secret values are in Vaultwarden, named by their item only.

# Architecture

How `redteam-agent` is laid out: the four code layers, the red-team phase agents,
the jarvis orchestration, and the Claude↔Kimi bus.

## Repository layout

| Directory | Role |
|---|---|
| `AGENTS.md` | Governance for any AI agent working in this repository. |
| `docs/kb-contract.md` | The htb-autopwn → postable → Privateer KB export contract and the Privateer mapping. |
| `engine/` | The autonomous red-team engine — orchestration loop and execution. |
| `kb/` | Local mirror of htb-autopwn's transferred KB (synced, not authored here). |
| `sync/` | Pull the htb KB export → normalize → optional push to Privateer. |
| `validation/` | Regression facet: check that a knowledge version still reproduces its documented vectors on an authorized target. |
| `.claude/` | The red-team phase agents and skills, shared with Kimi via `.kimi-code/`. |
| `workspaces/` | Git-ignored engagement workspaces (target data, loot, flags — local only). |

> Status: the repository is a scaffold / design under review. Baseline onboarding
> (develop branch, tracked hooks, gitleaks, this bilingual wiki, `.env`/
> `template.env`) follows once the design is validated.

## The four layers in flow

```
htb-autopwn KB  --(export contract)-->  sync/  -->  kb/  -->  engine/  -->  authorized target
                                          |                      |
                                          v                      v
                                   Privateer (kb_*)         validation/ (regression)
```

- **`kb/`** is the engine's read-only intelligence: the transferred knowledge,
  content-addressed, a no-op to re-sync when unchanged.
- **`sync/`** owns the pull from htb and the optional, human-reviewed push to
  Privateer. It never writes back into htb-autopwn.
- **`engine/`** consumes `kb/` to run the engagement loop through the phase
  agents. See [Engine](Engine-EN).
- **`validation/`** is the regression facet — one facet of the engine, not its
  only job: confirming a knowledge version still reproduces its documented
  vectors on an authorized target.

## The phase agents

The engagement is split across six phase agents in `.claude/agents/`, each a
Sonnet sub-agent that is **analysis/prepare only** and **never makes the
go/no-go**:

| Agent | Phase |
|---|---|
| `recon` | Reconnaissance & service enumeration; ranks candidate attack surfaces. |
| `web` | Web-application testing; maps findings to OWASP WSTG and the KB. |
| `access` | Initial access / exploitation prep; prepares a KB-cited exploit proposal. |
| `privesc` | Privilege escalation; enumerates and ranks local vectors. |
| `post-exploit` | Post-exploitation; loot, pivot, persistence (lab-scoped) and cleanup planning. |
| `challenge` | HTB challenge solving (web/crypto/reversing/pwn/forensics/misc). |

Each agent references the knowledge by its `kb-*` **category**; in this repo that
knowledge is the transferred KB synced into `kb/`, not htb's own `kb-*` skills.
They read the engagement's `workspaces/<name>/scope.md` to stay in scope, and they
write their working output in English back to the orchestrator.

## jarvis orchestration

`redteam-agent` is orchestrated by the **jarvis** control plane. The main session
(Claude or Kimi) is the only orchestrator: it splits the work, dispatches the
phase agents, re-verifies what they return, and asks the operator for every
confirmation. Sub-agents never dispatch other sub-agents and never ask the
operator directly (flat orchestration). A sub-agent finding is re-checked by the
orchestrator before it reaches the operator.

## Claude ↔ Kimi bus

The project works identically with Claude Code and Kimi. A single body of content
in `.claude/skills/` and `.claude/agents/` is exposed to Kimi through the relative
symlinks `.kimi-code/skills` and `.kimi-code/agents`. The precommit hook refuses
anything in `.kimi-code/` other than those two symlinks. Agent frontmatter is
limited to what both tools read (`name` = file name, `description`,
`tools`/`disallowedTools` as a comma list). Guardrails that must hold in both
tools live in the git hook, the scripts and `AGENTS.md` — never only in one tool's
settings.

## Related

- [Overview](Overview-EN) · [Engine](Engine-EN) · [Knowledge transfer](Knowledge-Transfer-EN)
- [Security](Security-EN) · [Rebuild from scratch](Rebuild-EN)
