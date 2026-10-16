> 🇫🇷 Français — voir la [English version](Security-EN) · [Accueil](Home)
> · Aucun secret ici : les valeurs vivent dans Vaultwarden, citées par leur nom d'item.

# Sécurité

`redteam-agent` est un moteur à capacité offensive, donc ses garde-fous sont non
négociables. Ils tiennent à l'identique dans Claude Code et Kimi, car ils vivent
dans `AGENTS.md`, le hook git et les scripts — jamais uniquement dans les réglages
d'un seul outil.

## Engagements autorisés uniquement

Tout exercice sur une cible se déroule strictement dans le cadre d'une
**autorisation écrite** — un abonnement HTB sur des cibles HTB, ou le laboratoire
propre de l'opérateur. Aucun scan ni exploitation hors de ce périmètre. Quand
l'autorisation n'est pas claire, le moteur s'arrête et demande. Chaque engagement
déclare son type et son mode dans un fichier de périmètre git-ignoré ; voir
[Engagements](Engagements-FR).

## Humain dans la boucle, jamais d'offensive autonome

Le moteur suggère, prépare et valide — il **ne déclenche jamais une action
offensive, ni ne pousse vers Privateer, de lui-même**. L'orchestrateur jarvis
revérifie chaque affirmation ; l'opérateur approuve chaque action conséquente. Les
agents de phase font de l'analyse/préparation uniquement et le rig n'exécute
qu'après le go.

## Clean-room — références & métadonnées, jamais de payload brut

La connaissance que ce dépôt porte ou émet contient des références de référentiels
(MITRE ATT&CK, OWASP WSTG/MASVS, PTES, CWE/CAPEC), des tags de contexte et la
provenance — **jamais de payloads d'exploitation ni de secrets**. La synchro KB
rejette tout ce qui ressemble à un payload ou un secret. Cela correspond à la
discipline clean-room de Privateer de bout en bout. Voir
[Transfert de connaissances](Knowledge-Transfer-FR).

## OPSEC — aucune fuite

Un flag, un secret de cible ou un détail d'engagement **ne quitte jamais les
artefacts de l'engagement** et n'entre jamais dans un doc, un wiki ou un commit.
Les données d'engagement — loot et flags compris — vivent uniquement dans le
`workspaces/` git-ignoré. C'est pourquoi rien dans ce wiki ne nomme une cible
réelle, un flag ou une solution.

## Secrets — dans `.env` / Vaultwarden, jamais dans git

Les secrets opérationnels vivent uniquement dans :

- le **`.env` local git-ignoré** — le `template.env` tracé est le gabarit sans
  valeur ;
- la **base Vaultwarden de l'orchestrateur**, récupérés par nom d'item ;
- ou le **magasin de secrets de la plateforme**.

Aucune valeur de secret n'est jamais écrite dans un document partagé ou publié. Ce
wiki nomme un item, jamais une valeur.

## La barrière dure du précommit

Le `.githooks/pre-commit` tracé juge l'**index indexé uniquement** et ne peut être
contourné (`--no-verify` est interdit). Sa barrière dure de secrets s'exécute en
premier et bloque :

- **Fichiers interdits** — un `.env`/`.env.*` indexé (sauf `template.env`),
  `SECRETS.md`, `*.local.md`, `.claude/settings.local.json`, et du matériel de clé
  (`*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`).
- **gitleaks** sur le diff indexé (le ruleset par défaut + la règle de
  webhook Discord), en honorant un `.gitleaksignore` documenté, depuis le `PATH`
  ou un binaire vendorisé — jamais téléchargé.
- une barrière **de motifs hors-ligne** de secours qui s'exécute toujours et bloque
  toujours (tokens GitHub/CF, clés privées, clés OpenRouter, webhooks Discord).

Les quatre axes du précommit — conforme / consolidé / stable / versionné — suivent
la barrière. Voir [Dépannage](Troubleshooting-FR) pour savoir quoi faire quand elle
bloque.

## Découplé vis-à-vis des sources

Le moteur consomme la KB de htb-autopwn uniquement via le contrat d'export et
**n'écrit jamais** dans htb-autopwn. Il n'alimente Privateer que par le propre
chemin d'ingestion de Privateer — jamais une écriture directe en base — en
préservant provenance, périmètre et audit.

## Liens connexes

- [Engagements](Engagements-FR) · [Moteur](Engine-FR) · [Transfert de connaissances](Knowledge-Transfer-FR)
- [Dépannage](Troubleshooting-FR) · [Reconstruction depuis zéro](Rebuild-FR)
