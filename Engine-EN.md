> 🇬🇧 English — see the [version française](Engine-FR) · [Home](Home)
> · No secret here: secret values are in Vaultwarden, named by their item only.

# Engine

The engine is the autonomous red-team core: the six phase agents and the
orchestration loop that drives them. It is strictly **human-in-the-loop** and
**rig-first**.

## The phase agents

Six Sonnet sub-agents live in `.claude/agents/`, one per phase of an engagement.
Every one of them is **analysis / preparation only**: it enumerates, parses,
triages, maps to the knowledge base and proposes — it **never makes the go/no-go**
and **never fires an offensive action on its own**. All of them disallow `Edit` /
`Write` / `NotebookEdit`.

- **`recon`** — reconnaissance & service enumeration. Discovers ports/services,
  enumerates each to depth, parses the raw tool output into a compact structured
  summary, and ranks candidate attack surfaces with their KB reference.
- **`web`** — web-application testing. Fingerprints the web surface, triages
  candidate vulnerabilities (injection, auth bypass, upload, SSRF, IDOR,
  deserialization…), each mapped to **OWASP WSTG** and its KB entry and ranked by
  likelihood/impact.
- **`access`** — initial access / exploitation prep. Matches a service+version to
  the relevant CVE and KB entry, prepares the exploit (inputs, preconditions,
  expected signal, blast-radius and `MAY-CRASH`/lockout warnings, a clean
  rollback) as a KB-cited proposal. The rig runs it, never the agent.
- **`privesc`** — privilege escalation. Parses the local enumeration dumps,
  maps each candidate (sudo, SUID, capabilities, cron, services, tokens, kernel,
  creds, AD) to its KB entry, ranks by reliability and blast radius.
- **`post-exploit`** — post-exploitation. Harvests credentials/keys/config,
  identifies pivot candidates, plans persistence (only if the engagement calls
  for it, lab-scoped) and the **trace / cleanup**. Harvested secrets stay in the
  engagement artifacts.
- **`challenge`** — HTB challenge solving (web, crypto, reversing, pwn, forensics,
  misc). Triages the artifact, maps it to known techniques, and prepares or adapts
  a solver.

## The orchestration loop

The flat jarvis orchestration drives the engine:

1. The orchestrator defines the engagement (**type** and **mode** — see
   [Engagements](Engagements-EN)) and writes `workspaces/<name>/scope.md`.
2. It dispatches the relevant phase agent(s) with the target and scope. Each agent
   does the token-heavy parsing/triage it owns and returns a structured report:
   the findings, the ranked candidates with KB citations, and the open questions —
   never a decision to exploit.
3. The orchestrator **re-verifies every claim** against the target, and presents
   the prepared action to the operator.
4. The operator approves the specific action (go/no-go).
5. On a go, **the rig executes** — never a phase agent. The result feeds the next
   phase (recon → access → privesc → post-exploit, or challenge solving).

## Human-in-the-loop

No step of the loop lets an agent decide on its own to run an offensive action.
The engine's role is suggestion, preparation and validation. The orchestrator
re-verifies each sub-agent claim; the operator approves every consequential
action. There is no autonomous push to Privateer either — the knowledge share is
human-reviewed before it lands (see [Knowledge transfer](Knowledge-Transfer-EN)).

## Rig-first

Heavy and offensive work (scans, fuzzing, enumeration dumps, PoC adaptation,
solver execution, any execution against the target) runs on the **rig**, after the
operator's go. The phase agents prepare and parse; they do not execute against the
target. This keeps the token-heavy analysis with the agents and the execution
under explicit control.

## Related

- [Architecture](Architecture-EN) · [Engagements](Engagements-EN) · [Security](Security-EN)
- [Knowledge transfer](Knowledge-Transfer-EN) · [Troubleshooting](Troubleshooting-EN)
