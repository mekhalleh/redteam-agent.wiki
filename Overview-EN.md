> 🇬🇧 English — see the [version française](Overview-FR) · [Home](Home)
> · No secret here: secret values are in Vaultwarden, named by their item only.

# Overview

`redteam-agent` is the **autonomous red-team engine** of Pirates.RE. It is the
**successor to the `htb-autopwn` autopwn release** — the part of htb-autopwn that
used to *run* engagements. In the new division of responsibility the engine moves
here, while the intelligence it relies on stays where it is authored.

## Engine here, intelligence in htb-autopwn

- **The engine is here.** `redteam-agent` runs **authorized** red-team
  engagements end to end — reconnaissance → initial access → privilege
  escalation → post-exploitation, plus challenge solving — with a human in the
  loop at every consequential step.
- **The intelligence stays in `htb-autopwn`.** The knowledge base (the handbook
  and the `kb-*` bodies) is authored and kept in `htb-autopwn`. This engine never
  authors that knowledge and never writes back into `htb-autopwn`; it receives it
  read-only through a stable [export contract](Knowledge-Transfer-EN).
- **It shares with Privateer.** The transferred knowledge can be fed to the
  Privateer Stage-10 AI knowledge base (`kb_*` schema) through Privateer's own
  ingestion path — never a direct database write.

## Division of responsibility

| Project | Role going forward |
|---|---|
| `htb-autopwn` | Intelligence / knowledge base (handbook, `kb-*`), exposed as a postable KB export. No longer ships the autopwn engine. |
| `redteam-agent` | The engine — the autonomous red-team agent, consuming htb-autopwn's KB. |
| Privateer | The platform's AI knowledge base (Stage 10); receives the transferred knowledge. |

## Founding principles

- **Authorized engagements only.** Any target exercise runs strictly inside a
  written authorization (an HTB subscription on HTB targets, or the operator's
  own lab). OPSEC applies; no flag, target secret or engagement detail leaks into
  a doc, wiki or commit. See [Security](Security-EN) and [Engagements](Engagements-EN).
- **Human-in-the-loop, never autonomous offense.** The engine suggests, prepares
  and validates; it never fires an offensive action or pushes to Privateer on its
  own. The jarvis orchestrator re-verifies every claim; the operator approves
  every consequential action.
- **References & metadata, never raw payloads (clean-room).** The knowledge the
  repo carries or emits holds framework references (MITRE ATT&CK, OWASP
  WSTG/MASVS, PTES, CWE/CAPEC), context tags and provenance — never exploit
  payloads or secrets.
- **Decoupled and read-only toward the sources.** It consumes htb-autopwn's KB
  only through the export contract and feeds Privateer only through Privateer's
  own ingestion path.

## Orchestration

`redteam-agent` is one of the repositories orchestrated by the **jarvis** control
plane. jarvis rules add to this repository's `AGENTS.md` and never relax it — the
stricter rule always wins. All repository files are in English; product docs live
in this bilingual wiki.

## Where to go next

- [Architecture](Architecture-EN) — the engine / kb / sync / validation layout.
- [Engine](Engine-EN) — the phase agents and the orchestration loop.
- [Knowledge transfer](Knowledge-Transfer-EN) — the export contract.
- [Engagements](Engagements-EN) — engagement type and mode.
