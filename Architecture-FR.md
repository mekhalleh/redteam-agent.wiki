> 🇫🇷 Français — voir la [English version](Architecture-EN) · [Accueil](Home)
> · Aucun secret ici : les valeurs vivent dans Vaultwarden, citées par leur nom d'item.

# Architecture

Comment `redteam-agent` est agencé : les quatre couches de code, les agents de
phase red-team, l'orchestration jarvis et le bus Claude↔Kimi.

## Agencement du dépôt

| Répertoire | Rôle |
|---|---|
| `AGENTS.md` | Gouvernance pour tout agent IA travaillant dans ce dépôt. |
| `docs/kb-contract.md` | Le contrat d'export KB htb-autopwn → postable → Privateer et le mapping Privateer. |
| `engine/` | Le moteur red-team autonome — boucle d'orchestration et exécution. |
| `kb/` | Miroir local de la KB transférée de htb-autopwn (synchronisée, non rédigée ici). |
| `sync/` | Tirer l'export KB htb → normaliser → push optionnel vers Privateer. |
| `validation/` | Facette de régression : vérifier qu'une version de connaissance reproduit toujours ses vecteurs documentés sur une cible autorisée. |
| `.claude/` | Les agents de phase red-team et les skills, partagés avec Kimi via `.kimi-code/`. |
| `workspaces/` | Espaces d'engagement git-ignorés (données de cible, loot, flags — en local uniquement). |

> Statut : le dépôt est un squelette / une conception en revue. L'onboarding de la
> baseline (branche develop, hooks tracés, gitleaks, ce wiki bilingue, `.env`/
> `template.env`) suit une fois la conception validée.

## Les quatre couches dans le flux

```
KB htb-autopwn  --(contrat d'export)-->  sync/  -->  kb/  -->  engine/  -->  cible autorisée
                                          |                      |
                                          v                      v
                                   Privateer (kb_*)         validation/ (régression)
```

- **`kb/`** est l'intelligence en lecture seule du moteur : la connaissance
  transférée, adressée par contenu, no-op à re-synchroniser quand elle n'a pas
  changé.
- **`sync/`** porte le tirage depuis htb et le push optionnel, revu par un humain,
  vers Privateer. Il n'écrit jamais en retour dans htb-autopwn.
- **`engine/`** consomme `kb/` pour conduire la boucle d'engagement via les agents
  de phase. Voir [Moteur](Engine-FR).
- **`validation/`** est la facette de régression — une facette du moteur, pas son
  unique rôle : confirmer qu'une version de connaissance reproduit toujours ses
  vecteurs documentés sur une cible autorisée.

## Les agents de phase

L'engagement est réparti entre six agents de phase dans `.claude/agents/`, chacun
un sous-agent Sonnet qui fait **de l'analyse/préparation uniquement** et ne prend
**jamais la décision go/no-go** :

| Agent | Phase |
|---|---|
| `recon` | Reconnaissance & énumération de services ; classe les surfaces d'attaque candidates. |
| `web` | Test d'application web ; mappe les constats sur l'OWASP WSTG et la KB. |
| `access` | Accès initial / préparation d'exploitation ; prépare une proposition d'exploit citée dans la KB. |
| `privesc` | Élévation de privilèges ; énumère et classe les vecteurs locaux. |
| `post-exploit` | Post-exploitation ; loot, pivot, persistance (cantonnée au labo) et planification du nettoyage. |
| `challenge` | Résolution de challenges HTB (web/crypto/reversing/pwn/forensics/misc). |

Chaque agent référence la connaissance par sa **catégorie** `kb-*` ; dans ce dépôt
cette connaissance est la KB transférée synchronisée dans `kb/`, pas les skills
`kb-*` propres à htb. Ils lisent le `workspaces/<name>/scope.md` de l'engagement
pour rester dans le périmètre, et écrivent leur production de travail en anglais en
retour vers l'orchestrateur.

## Orchestration jarvis

`redteam-agent` est orchestré par le plan de contrôle **jarvis**. La session
principale (Claude ou Kimi) est le seul orchestrateur : elle découpe le travail,
dépêche les agents de phase, revérifie ce qu'ils renvoient et demande à
l'opérateur chaque confirmation. Les sous-agents ne dépêchent jamais d'autres
sous-agents et ne s'adressent jamais directement à l'opérateur (orchestration
plate). Un constat de sous-agent est revérifié par l'orchestrateur avant d'atteindre
l'opérateur.

## Bus Claude ↔ Kimi

Le projet fonctionne à l'identique avec Claude Code et Kimi. Un contenu unique dans
`.claude/skills/` et `.claude/agents/` est exposé à Kimi via les liens symboliques
relatifs `.kimi-code/skills` et `.kimi-code/agents`. Le hook de précommit refuse
tout ce qui se trouve dans `.kimi-code/` autre que ces deux liens. Le frontmatter
des agents est limité à ce que lisent les deux outils (`name` = nom du fichier,
`description`, `tools`/`disallowedTools` en liste séparée par des virgules). Les
garde-fous qui doivent tenir dans les deux outils vivent dans le hook git, les
scripts et `AGENTS.md` — jamais uniquement dans les réglages d'un seul outil.

## Liens connexes

- [Vue d'ensemble](Overview-FR) · [Moteur](Engine-FR) · [Transfert de connaissances](Knowledge-Transfer-FR)
- [Sécurité](Security-FR) · [Reconstruction depuis zéro](Rebuild-FR)
