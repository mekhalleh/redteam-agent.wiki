> 🇫🇷 Français — voir la [English version](Rebuild-EN) · [Accueil](Home)
> · Aucun secret ici : les valeurs vivent dans Vaultwarden, citées par leur nom d'item.

# Reconstruction depuis zéro

Runbook de perte totale : reconstruire `redteam-agent` depuis la source,
re-synchroniser la base de connaissances depuis htb-autopwn, et recâbler le bus
Claude↔Kimi — en n'utilisant que GitHub (source) et la **base Vaultwarden** de
l'orchestrateur pour les secrets. Ce dépôt ne stocke aucune valeur de secret dans
git ; chaque secret ci-dessous est récupéré depuis Vaultwarden par son nom d'item,
jamais depuis cette page. Le `workspaces/` git-ignoré est de la donnée
d'engagement et ne fait **pas** partie d'une reconstruction — il n'est jamais
commité ni restauré ici.

## Ce qu'il vous faut

- L'accès GitHub au dépôt `redteam-agent` (et l'accès en lecture à la source
  `htb-autopwn` pour l'export KB, et à Privateer pour le chemin de push).
- La **base Vaultwarden** de l'orchestrateur joignable (vault-api), pour les
  secrets gérés nommés par item ci-dessous.
- Le checkout du plan de contrôle jarvis, puisque `redteam-agent` est orchestré
  depuis là.

## Étapes

1. **Cloner et brancher.** Cloner le dépôt et travailler sur une branche
   `feature/`/`fix/`/`chore/` depuis `develop`, dans un worktree — jamais
   directement sur `develop` ou `main`.
2. **Activer le hook.** `core.hooksPath` est local et non commitable, le
   positionner donc dans le clone et chaque worktree :
   `git config core.hooksPath .githooks` (vérifier qu'il pointe vers `.githooks` et
   que le hook est exécutable). Voir [Dépannage](Troubleshooting-FR).
3. **Recâbler le bus Claude↔Kimi.** S'assurer que `.kimi-code/skills` →
   `../.claude/skills` et `.kimi-code/agents` → `../.claude/agents` sont les seules
   entrées de `.kimi-code/`, les deux des liens symboliques relatifs (l'axe
   consolidé du précommit l'impose).
4. **Restaurer le fichier d'environnement.** Recréer le `.env` local git-ignoré à
   partir du `template.env` tracé et sans valeur ; remplir chaque valeur depuis la
   base Vaultwarden par nom d'item (par exemple les identifiants de
   synchro/publication KB et tout identifiant d'ingestion Privateer). Le wiki nomme
   l'item, jamais la valeur — confirmer les noms d'item exacts avec l'inventaire
   RSSI.
5. **Re-synchroniser la base de connaissances.** Lancer `sync pull` contre la
   release/version htb-autopwn cible pour tirer `handbook/kb-export.json` dans
   `kb/` (adressé par contenu via `content_sha256` ; no-op quand inchangé). Le
   moteur n'écrit jamais en retour dans htb-autopwn. Voir
   [Transfert de connaissances](Knowledge-Transfer-FR).
6. **Vérifier la barrière clean-room.** Confirmer que la validation de synchro
   rejette tout enregistrement qui ressemble à un payload ou un secret, et que
   `kb/` ne contient que des références/métadonnées.
7. **(Optionnel) Recâbler le push Privateer.** Si le partage de connaissance est
   dans le périmètre, confirmer que `sync push --privateer` cible le propre chemin
   d'ingestion de Privateer (jamais une écriture directe en base) et que le push
   reste revu par un humain avant d'atterrir.

## Vérifier

- Le hook de pre-commit s'exécute et sa barrière dure de secrets bloque un fichier
  interdit.
- `sync pull` peuple `kb/` et une relance est un no-op.
- Un agent de phase dépêché par l'orchestrateur renvoie une proposition citée dans
  la KB et ne prend aucune décision go/no-go.
- Un démarrage d'engagement demande type et mode et écrit
  `workspaces/<name>/scope.md` (git-ignoré). Voir [Engagements](Engagements-FR).

## Liens connexes

- [Architecture](Architecture-FR) · [Transfert de connaissances](Knowledge-Transfer-FR)
- [Sécurité](Security-FR) · [Dépannage](Troubleshooting-FR)
