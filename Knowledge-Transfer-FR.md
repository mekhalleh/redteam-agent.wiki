> 🇫🇷 Français — voir la [English version](Knowledge-Transfer-EN) · [Accueil](Home)
> · Aucun secret ici : les valeurs vivent dans Vaultwarden, citées par leur nom d'item.

# Transfert de connaissances

Le moteur vit ici, mais l'intelligence reste dans `htb-autopwn`. Cette page décrit
le **contrat d'export KB** qui permet à `redteam-agent` de synchroniser cette
connaissance en lecture seule, et comment elle peut alimenter la KB Privateer
Stage-10. Le contrat complet est `docs/kb-contract.md`.

La règle d'or, de bout en bout : **références et métadonnées uniquement — jamais de
payload d'exploitation brut** (clean-room, aligné sur la discipline KB de
Privateer).

## Côté producteur — htb-autopwn

À côté des `handbook/index.json` et `meta.json` par item existants, htb-autopwn
émet un export KB versionné, `handbook/kb-export.json`, gardé par le même mécanisme
`content_sha256` que le handbook. Il y a un enregistrement par item de handbook,
portant :

- `id` (le chemin de handbook stable), `title` (`en`/`fr`), `category`
  (`services`, `privesc`, `vulns`, `web`, `techniques`, `playbooks`,
  `methodology`, `intel`, `metasploit`).
- `frameworks` — références à MITRE ATT&CK, OWASP WSTG/MASVS, PTES, CWE, CAPEC.
- `context_tags` (os / service / tech), `preconditions`, `observable_signals`,
  `remediation` en prose courte.
- `references` (URL publiques), `maturity`, `confidence`.
- `provenance` — source, version du handbook, `content_sha256`, date de mise à
  jour.
- `relationships` — p. ex. `chains-to`, `methodology`.

L'enregistrement est dérivé de `meta.json` plus le front matter structuré de la
note — **aucun corps de payload** n'est exporté, seulement les métadonnées de
catalogue et les références publiques. L'export est produit par un petit
générateur partagé avec le moteur de publication du handbook et il est
**postable** de la même façon que le handbook (dry-run par défaut, `--send`
écrit), de sorte qu'une synchro est un tirage d'artefact stable.

## Côté consommateur — redteam-agent

- `sync pull` tire `kb-export.json` pour une release/version htb donnée dans
  `kb/`, adressé par contenu via `content_sha256` — no-op quand inchangé, donc la
  synchro est peu coûteuse.
- Il valide chaque enregistrement face au schéma et à la **règle clean-room** :
  tout ce qui ressemble à un payload ou un secret est rejeté.
- Les agents de phase référencent cette KB transférée par sa **catégorie** `kb-*` ;
  ils ne lisent jamais directement les skills `kb-*` propres à htb et n'écrivent
  jamais en retour dans htb-autopwn.

## Mapping vers Privateer Stage-10 (`kb_*`)

La KB de Privateer est référencée par référentiels avec provenance.
L'enregistrement se mappe 1:1 :

| Cet enregistrement | Table Privateer |
|---|---|
| `id`, `title`, `category`, `maturity`, `confidence` | `kb_technique` |
| `frameworks.*`, `references` | `kb_reference` |
| `relationships[]` | `kb_relationship` |
| `provenance` | `kb_source` |
| `context_tags.*` | `kb_tag` |

`sync push --privateer` transforme les enregistrements et les ingère via le
**propre chemin d'ingestion de Privateer** — jamais une écriture directe en base
depuis ici — en préservant provenance et périmètre, et est **revu par un humain**
avant d'atterrir. Les descriptions bilingues (`en`/`fr`) sont reportées.

## Garanties

- **`id` stables** (le chemin de handbook) → les mises à jour sont idempotentes.
- **Provenance `content_sha256`** sur chaque enregistrement → vérifiable,
  versionné, auditable.
- **Références / métadonnées uniquement** → clean-room préservé de bout en bout.

## Liens connexes

- [Vue d'ensemble](Overview-FR) · [Architecture](Architecture-FR) · [Sécurité](Security-FR)
- [Dépannage](Troubleshooting-FR)
