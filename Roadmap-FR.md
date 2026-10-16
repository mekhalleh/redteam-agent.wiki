> 🇫🇷 Français — voir la [English version](Roadmap-EN) · [Accueil](Home)
> · Aucun secret ici : les valeurs vivent dans Vaultwarden, citées par leur nom d'item.

# Feuille de route

Construction par étapes du moteur redteam-agent. Chaque étape est découpée en
petites sous-étapes ; chacune se termine sur un point de contrôle propre (tests
au vert, commité, **poussé**) pour ne jamais perdre de travail et pouvoir
reprendre dans une session fraîche.

## Stage 0 — Fondation ✅ (fait)

Scaffold, `AGENTS.md` (directives 1–9), README, `docs/kb-contract.md`, les six
agents de phase, et le layout `engine/kb/sync/validation`. Socle de gouvernance
(pre-commit suivi, gitleaks + `.gitleaksignore`, `.kimi-code/{skills,agents}`, le
skill `precommit`). **Bus** Claude↔Kimi (`.mcp.json`). **Type** d'engagement
(whitebox/greybox/blackbox/redteam) + **mode** (scoped/blackhat) + le
`workspaces/` git-ignoré. Enregistré comme 5ᵉ dépôt orchestré par jarvis. Wiki
bilingue.

## Stage 1 — Transfert de connaissance (le contrat, pour de vrai)

- **1a (côté htb-autopwn) :** un générateur qui émet `handbook/kb-export.json` —
  un enregistrement référencé frameworks par item du handbook (id, titre,
  catégorie, références frameworks, tags de contexte, provenance avec
  `content_sha256`), **sans payload brut** (clean-room). Voir `docs/kb-contract.md`.
- **1b (côté redteam-agent) :** `sync/pull.py` — récupère et valide l'export dans
  `kb/` (content-addressed, idempotent, rejette tout ce qui ressemble à un
  payload ou un secret).

## Stage 2 — Boucle d'orchestration (squelette, sans offensive réelle)

`engine/` lit `workspaces/<name>/scope.md`, applique le **gate type / mode /
autorisation**, enchaîne les agents de phase (recon → …) avec des points de
contrôle human-in-the-loop, et journalise. Pas d'exécution offensive encore.

## Stage 3 — Harness de validation (régression)

`validation/` rejoue un vecteur documenté d'une version de KB donnée sur une
cible **autorisée** (ton lab / HTB) et vérifie qu'il se reproduit.

## Stage 4 — Feed Privateer

`sync/push_privateer.py` mappe les enregistrements `kb/` vers le schéma `kb_*` de
Privateer **via l'ingestion propre de Privateer** (jamais d'écriture DB directe),
provenance préservée, relu. Bloqué tant que l'ingestion Stage-10 de Privateer
n'est pas prête.

## Stage 5 — Moteur live (engagements autorisés)

Câbler les agents de phase + l'exécution (rig) + OPSEC + audit sur des runs
réels **autorisés**, human-in-the-loop de bout en bout. L'étape la plus grosse et
la plus sensible.

## Garde-fous (toutes étapes)

Cibles autorisées uniquement, en tout mode ; clean-room (références/métadonnées,
jamais de payloads) ; l'exécution rig est une action gatée par l'opérateur ; les
données d'engagement restent dans le `workspaces/` git-ignoré.
