> 🇬🇧 English — see the [version française](Knowledge-Transfer-FR) · [Home](Home)
> · No secret here: secret values are in Vaultwarden, named by their item only.

# Knowledge transfer

The engine lives here, but the intelligence stays in `htb-autopwn`. This page
describes the **KB export contract** that lets `redteam-agent` sync that
knowledge read-only, and how it can feed the Privateer Stage-10 KB. The full
contract is `docs/kb-contract.md`.

The golden rule, end to end: **references and metadata only — never raw exploit
payloads** (clean-room, aligned with Privateer's KB discipline).

## Producer side — htb-autopwn

Alongside the existing `handbook/index.json` and per-item `meta.json`,
htb-autopwn emits a versioned KB export, `handbook/kb-export.json`, guarded by the
same `content_sha256` mechanism as the handbook. There is one record per handbook
item, carrying:

- `id` (the stable handbook path), `title` (`en`/`fr`), `category`
  (`services`, `privesc`, `vulns`, `web`, `techniques`, `playbooks`,
  `methodology`, `intel`, `metasploit`).
- `frameworks` — references to MITRE ATT&CK, OWASP WSTG/MASVS, PTES, CWE, CAPEC.
- `context_tags` (os / service / tech), `preconditions`, `observable_signals`,
  `remediation` as short prose.
- `references` (public URLs), `maturity`, `confidence`.
- `provenance` — source, handbook version, `content_sha256`, update date.
- `relationships` — e.g. `chains-to`, `methodology`.

The record is derived from `meta.json` plus the note's structured front matter —
**no payload body** is exported, only catalogue metadata and public references.
The export is produced by a small generator shared with the handbook publish
engine and is **postable** the same way the handbook is (dry-run by default,
`--send` writes), so a sync is a pull of a stable artifact.

## Consumer side — redteam-agent

- `sync pull` fetches `kb-export.json` for a given htb release/version into
  `kb/`, content-addressed by `content_sha256` — a no-op when unchanged, so the
  sync is cheap.
- It validates each record against the schema and the **clean-room rule**:
  anything that looks like a payload or a secret is rejected.
- The phase agents reference this transferred KB by its `kb-*` **category**; they
  never read htb's own `kb-*` skills directly and never write back into
  htb-autopwn.

## Mapping to Privateer Stage-10 (`kb_*`)

Privateer's KB is framework-referenced with provenance. The record maps 1:1:

| This record | Privateer table |
|---|---|
| `id`, `title`, `category`, `maturity`, `confidence` | `kb_technique` |
| `frameworks.*`, `references` | `kb_reference` |
| `relationships[]` | `kb_relationship` |
| `provenance` | `kb_source` |
| `context_tags.*` | `kb_tag` |

`sync push --privateer` transforms the records and ingests them through
**Privateer's own ingestion path** — never a direct DB write from here —
preserving provenance and scope, and is **human-reviewed** before it lands.
Bilingual (`en`/`fr`) descriptions carry over.

## Guarantees

- **Stable `id`s** (the handbook path) → updates are idempotent.
- **`content_sha256` provenance** on every record → verifiable, versioned,
  auditable.
- **References / metadata only** → clean-room preserved end to end.

## Related

- [Overview](Overview-EN) · [Architecture](Architecture-EN) · [Security](Security-EN)
- [Troubleshooting](Troubleshooting-EN)
