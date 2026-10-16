> 🇫🇷 Français — voir la [English version](Troubleshooting-EN) · [Accueil](Home)
> · Aucun secret ici : les valeurs vivent dans Vaultwarden, citées par leur nom d'item.

# Dépannage

Problèmes courants quand on travaille dans `redteam-agent` et comment les
résoudre. Aucun des correctifs ci-dessous n'implique une valeur de secret ou un
détail d'engagement.

## Le hook de pre-commit ne s'exécute pas

`core.hooksPath` est une config git locale et n'est pas commitable, il doit donc
être positionné par clone et par worktree :

```
git config core.hooksPath .githooks
git config --get core.hooksPath      # -> .githooks
ls -l .githooks/pre-commit           # -> exécutable
```

Ne jamais commiter avec `--no-verify` — corriger la cause à la place (directive 5
de l'AGENTS.md).

## Le hook bloque le commit

Lire les lignes `pre-commit:` sur stderr ; elles nomment la cause. Les plus
fréquentes :

- **Fichier interdit indexé** — un `.env`/`.env.*` (sauf `template.env`),
  `SECRETS.md`, `*.local.md`, `.claude/settings.local.json`, ou du matériel de clé
  (`*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`). Ils sont git-ignorés par
  conception ; désindexer (`git restore --staged <fichier>`).
- **gitleaks / barrière de motifs hors-ligne** — un token, une clé ou un webhook a
  été détecté dans le diff indexé. Retirer le secret ; s'il s'agit d'un faux
  positif documenté, l'ajouter au `.gitleaksignore` (et expliquer pourquoi). Ne
  jamais museler la barrière.
- **Axe conforme** — une erreur de syntaxe dans un `*.sh`/`*.py`/`*.js`/`*.mjs`/
  `*.rb` indexé, un JSON/TOML invalide, ou un frontmatter d'agent/skill incorrect.
  Corriger la syntaxe, ré-indexer, recommiter.
- **Axe consolidé** — `.kimi-code/` contient autre chose que les deux liens
  symboliques relatifs `skills` → `../.claude/skills` et `agents` →
  `../.claude/agents`. Restaurer exactement ces deux liens.

## La synchro KB ne tire rien / est un no-op

`sync pull` est adressé par contenu via `content_sha256` : quand l'export htb n'a
pas changé, c'est intentionnellement un no-op. Pour forcer une revérification,
confirmer la release/version htb-autopwn cible et que `handbook/kb-export.json`
existe et est à jour côté producteur. Le moteur n'écrit jamais en retour dans
htb-autopwn, donc un export manquant se corrige côté htb, pas ici.

## Un enregistrement KB est rejeté à la synchro

Le consommateur valide chaque enregistrement face au schéma et à la règle
clean-room. Un enregistrement qui ressemble à un payload ou un secret est rejeté
par conception. Vérifier l'enregistrement côté producteur : il ne doit porter que
des références et des métadonnées — pas de corps de payload. Voir
[Transfert de connaissances](Knowledge-Transfer-FR).

## Kimi ne voit pas un skill ou un agent

Kimi lit `.kimi-code/skills` et `.kimi-code/agents`, qui sont des liens symboliques
relatifs vers `.claude/skills` et `.claude/agents`. Si un skill/agent manque dans
Kimi, vérifier que les liens se résolvent et que le frontmatter de l'agent
n'utilise que les champs lus par les deux outils (`name` = nom du fichier,
`description`, `tools`/`disallowedTools` en liste séparée par des virgules).

## Un agent de phase tente de décider ou d'exécuter

Par conception, les agents de phase font de l'analyse/préparation uniquement et
interdisent `Edit`/`Write`/`NotebookEdit` ; ils ne prennent jamais la décision
go/no-go et ne déclenchent jamais une action offensive. Si un agent semble proposer
une décision comme définitive, l'orchestrateur doit revérifier l'affirmation et la
présenter à l'opérateur — la production de l'agent est une proposition, pas une
action. Voir [Moteur](Engine-FR).

## L'autorisation n'est pas claire pour une cible

S'arrêter. Le moteur ne procède jamais par supposition. Confirmer avec l'opérateur
que la cible est possédée ou explicitement autorisée, consigner le type et le mode
dans `workspaces/<name>/scope.md`, et seulement alors continuer. Voir
[Engagements](Engagements-FR).

## Liens connexes

- [Sécurité](Security-FR) · [Moteur](Engine-FR) · [Engagements](Engagements-FR)
- [Reconstruction depuis zéro](Rebuild-FR)
