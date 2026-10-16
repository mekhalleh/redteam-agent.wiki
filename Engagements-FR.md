> 🇫🇷 Français — voir la [English version](Engagements-EN) · [Accueil](Home)
> · Aucun secret ici : les valeurs vivent dans Vaultwarden, citées par leur nom d'item.

# Engagements

Chaque engagement déclare son **type** et son **mode**, et reste **autorisé**.
Avant toute action de recon ou offensive, le moteur demande toujours ces deux
choses à l'opérateur et les consigne dans le `workspaces/<name>/scope.md` de
l'engagement. C'est le skill `engagement` et la directive 9 de l'`AGENTS.md`.

## Type — comment l'engagement est mené / ce que le testeur sait

- **whitebox** — connaissance complète : source, identifiants, architecture
  fournis.
- **greybox** — connaissance partielle : quelques identifiants/comptes ou docs.
- **blackbox** — aucune connaissance préalable : perspective externe uniquement.
- **redteam** — orienté objectif, furtif, chaîne d'attaque complète (pas seulement
  trouver des vulnérabilités), avec la détection/réponse en jeu.

## Mode — posture de périmètre

- **scoped** — un engagement défini avec un **périmètre explicite et une
  autorisation écrite** : cibles dans / hors périmètre, règles d'engagement,
  fenêtre, contacts. Le défaut pour toute cible client ou tierce.
- **blackhat** — **aucun document de périmètre formel** : recherche, laboratoire
  propre de l'opérateur, CTF/HTB.

> `blackhat` signifie *pas de document de périmètre* — jamais *pas d'autorisation*.
> Dans tous les modes, le moteur n'opère que sur des cibles que l'opérateur possède
> ou est explicitement autorisé à tester.

## L'autorisation tient dans tous les modes

Quels que soient le type ou le mode, le moteur n'opère **que sur des cibles que
l'opérateur possède ou est explicitement autorisé à tester** — le laboratoire/
l'infra propre de l'opérateur, ou des cibles HTB/CTF sous les conditions
d'utilisation de la plateforme. Il ne touche **jamais** un système tiers sans
autorisation. Si l'autorisation d'une cible n'est pas claire, le moteur
**s'arrête et demande** ; il ne procède pas par supposition. Cela renforce la
règle « autorisé uniquement » de [Sécurité](Security-FR).

## L'espace de travail git-ignoré

Chaque engagement est un répertoire sous **`workspaces/<name>/`**, qui est
**git-ignoré** et jamais commité — données de cible, loot et flags restent en
local. L'agencement suggéré :

```
workspaces/<name>/
  scope.md         # type, mode, cibles dans/hors, réf. d'autorisation, fenêtre, contacts, dates
  recon/           # sortie d'énumération
  loot/            # identifiants, artefacts (local uniquement)
  notes/           # notes de travail, le récit d'attaque
  flags/           # flags CTF/HTB (local uniquement)
```

`scope.md` est créé dès la toute première étape avec le **type** et le **mode**
déclarés. Les agents de phase (`recon`, `web`, `access`, `privesc`,
`post-exploit`, `challenge`) le lisent pour rester dans le périmètre. Rien dans un
espace de travail n'est jamais publié vers le dépôt, un doc ou ce wiki — c'est
pourquoi aucun détail d'engagement, spoiler de cible ou flag n'apparaît où que ce
soit dans le wiki.

## Liens connexes

- [Sécurité](Security-FR) · [Moteur](Engine-FR) · [Vue d'ensemble](Overview-FR)
- [Dépannage](Troubleshooting-FR)
