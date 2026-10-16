> 🇫🇷 Français — voir la [English version](Overview-EN) · [Accueil](Home)
> · Aucun secret ici : les valeurs vivent dans Vaultwarden, citées par leur nom d'item.

# Vue d'ensemble

`redteam-agent` est le **moteur red-team autonome** de Pirates.RE. C'est le
**successeur de la release autopwn de `htb-autopwn`** — la partie de htb-autopwn
qui *exécutait* les engagements. Dans la nouvelle répartition des responsabilités,
le moteur arrive ici, tandis que l'intelligence sur laquelle il s'appuie reste là
où elle est rédigée.

## Le moteur ici, l'intelligence dans htb-autopwn

- **Le moteur est ici.** `redteam-agent` conduit de bout en bout des engagements
  red-team **autorisés** — reconnaissance → accès initial → élévation de
  privilèges → post-exploitation, plus la résolution de challenges — avec un
  humain dans la boucle à chaque étape conséquente.
- **L'intelligence reste dans `htb-autopwn`.** La base de connaissances (le
  handbook et les corpus `kb-*`) est rédigée et conservée dans `htb-autopwn`. Ce
  moteur ne rédige jamais cette connaissance et n'écrit jamais en retour dans
  `htb-autopwn` ; il la reçoit en lecture seule via un
  [contrat d'export](Knowledge-Transfer-FR) stable.
- **Il partage avec Privateer.** La connaissance transférée peut alimenter la base
  de connaissances IA Privateer Stage-10 (schéma `kb_*`) via le propre chemin
  d'ingestion de Privateer — jamais une écriture directe en base.

## Répartition des responsabilités

| Projet | Rôle à venir |
|---|---|
| `htb-autopwn` | Intelligence / base de connaissances (handbook, `kb-*`), exposée sous forme d'export KB « postable ». Ne livre plus le moteur autopwn. |
| `redteam-agent` | Le moteur — l'agent red-team autonome, qui consomme la KB de htb-autopwn. |
| Privateer | La base de connaissances IA de la plateforme (Stage 10) ; reçoit la connaissance transférée. |

## Principes fondateurs

- **Engagements autorisés uniquement.** Tout exercice sur une cible se déroule
  strictement dans le cadre d'une autorisation écrite (un abonnement HTB sur des
  cibles HTB, ou le laboratoire de l'opérateur). L'OPSEC s'applique ; aucun flag,
  secret de cible ou détail d'engagement ne fuit dans un doc, un wiki ou un
  commit. Voir [Sécurité](Security-FR) et [Engagements](Engagements-FR).
- **Humain dans la boucle, jamais d'offensive autonome.** Le moteur suggère,
  prépare et valide ; il ne déclenche jamais une action offensive ni ne pousse
  vers Privateer de lui-même. L'orchestrateur jarvis revérifie chaque affirmation ;
  l'opérateur approuve chaque action conséquente.
- **Références & métadonnées, jamais de payload brut (clean-room).** La
  connaissance que le dépôt porte ou émet contient des références de référentiels
  (MITRE ATT&CK, OWASP WSTG/MASVS, PTES, CWE/CAPEC), des tags de contexte et la
  provenance — jamais de payloads d'exploitation ni de secrets.
- **Découplé et en lecture seule vis-à-vis des sources.** Il consomme la KB de
  htb-autopwn uniquement via le contrat d'export et n'alimente Privateer que par
  le propre chemin d'ingestion de Privateer.

## Orchestration

`redteam-agent` est l'un des dépôts orchestrés par le plan de contrôle **jarvis**.
Les règles jarvis s'ajoutent à l'`AGENTS.md` de ce dépôt et ne le relâchent jamais
— la règle la plus stricte l'emporte toujours. Tous les fichiers du dépôt sont en
anglais ; la documentation produit vit dans ce wiki bilingue.

## Pour aller plus loin

- [Architecture](Architecture-FR) — l'agencement moteur / kb / sync / validation.
- [Moteur](Engine-FR) — les agents de phase et la boucle d'orchestration.
- [Transfert de connaissances](Knowledge-Transfer-FR) — le contrat d'export.
- [Engagements](Engagements-FR) — type et mode d'engagement.
