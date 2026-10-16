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

## Stage 1 — Transfert de connaissance ✅ (fait)

- **1a (côté htb-autopwn) — fait :** `tools/kb_export.py` émet
  `handbook/kb-export.json` — un enregistrement référencé frameworks par item du
  handbook (id, titre bilingue, catégorie, références frameworks, tags de
  contexte, provenance avec `content_sha256`), **sans payload brut** (clean-room).
  Branché comme une étape tardive de la phase 2 de `consolidate.sh` (après
  `handbook_build`, dont il lit la sortie). 182 enregistrements. Voir
  `docs/kb-contract.md`.
- **1b (côté redteam-agent) — fait :** `sync/pull.py` récupère l'export (via
  `--from`, `$HTB_KB_EXPORT_URL` ou le clone voisin) et le valide contre le schéma
  `kb-export/1` et la règle clean-room — il refuse toute clé interdite, motif de
  secret ou long bloc base64/hex — puis l'écrit de façon déterministe dans
  `kb/kb-export.json` + `kb/SOURCE.json`. Content-addressed et idempotent (un
  export inchangé ne touche pas le dépôt) ; `--check` garde contre l'obsolescence.
  Lecture seule vis-à-vis de la source.

## Stage 2 — Boucle d'orchestration ✅ (fait)

`engine/run.py` lit le `workspaces/<name>/scope.md` git-ignoré, applique le
**gate type / mode / autorisation** (autorisation obligatoire en tout mode ; un
engagement `scoped` exige son RoE ; tout `<placeholder>` échoue — stop and ask),
déroule la chaîne de phases ordonnée (`recon → web → access → privesc →
post-exploit`, ou `challenge`) avec les catégories KB que chaque phase tire du
`kb/kb-export.json` synchronisé, et avance **un point de contrôle
human-in-the-loop à la fois** avec un journal par engagement. Commandes : `init`
/ `gate` / `plan` / `advance` / `status`. **Aucune exécution offensive** (c'est
le Stage 5).

## Stage 3 — Harness de validation (régression) ✅ (fait)

`validation/check.py` est un harnais de **régression de connaissance** : un
*vecteur* documenté note les records KB dont dépendait un chemin validé (par id +
`content_sha256`) et la version de connaissance ; le harnais re-vérifie chaque
vecteur contre le `kb/kb-export.json` synchronisé et rapporte **PASS** (présent,
inchangé), **DRIFTED** (présent, digest modifié → revalider) ou **MISSING**
(disparu → régression, sortie non nulle). Il vérifie la connaissance transférée,
pas une cible live — **rien n'est exécuté** ; les vecteurs sont des références
seules, sans payload. Le rejeu d'un vecteur sur une cible autorisée est le
Stage 5.

## Stage 4 — Feed Privateer (en pause)

`sync/push_privateer.py` mappera les enregistrements `kb/` vers le schéma `kb_*`
de Privateer **via l'ingestion propre de Privateer** (jamais d'écriture DB
directe), provenance préservée, relu. **Volontairement non démarré** — il attend
l'ingestion Stage-10 de Privateer, et Privateer est hors périmètre pour l'instant
(décision opérateur, 2026-10-16).

## Stage 5 — Moteur live (engagements autorisés)

Câbler les agents de phase + l'exécution (rig) + OPSEC + audit sur des runs
réels **autorisés**, human-in-the-loop de bout en bout. L'étape la plus grosse et
la plus sensible — ce n'est pas un travail de bureau : elle relève d'engagements
réels autorisés, pas de cette phase de fondation.

## Garde-fous (toutes étapes)

Cibles autorisées uniquement, en tout mode ; clean-room (références/métadonnées,
jamais de payloads) ; l'exécution rig est une action gatée par l'opérateur ; les
données d'engagement restent dans le `workspaces/` git-ignoré.
