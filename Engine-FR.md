> 🇫🇷 Français — voir la [English version](Engine-EN) · [Accueil](Home)
> · Aucun secret ici : les valeurs vivent dans Vaultwarden, citées par leur nom d'item.

# Moteur

Le moteur est le cœur red-team autonome : les six agents de phase et la boucle
d'orchestration qui les pilote. Il est strictement **humain dans la boucle** et
**rig-first**.

## Les agents de phase

Six sous-agents Sonnet vivent dans `.claude/agents/`, un par phase d'un
engagement. Chacun fait **de l'analyse / préparation uniquement** : il énumère,
parse, trie, mappe sur la base de connaissances et propose — il **ne prend jamais
la décision go/no-go** et **ne déclenche jamais une action offensive de lui-même**.
Tous interdisent `Edit` / `Write` / `NotebookEdit`.

- **`recon`** — reconnaissance & énumération de services. Découvre les
  ports/services, énumère chacun en profondeur, parse la sortie brute des outils
  en un résumé structuré compact, et classe les surfaces d'attaque candidates avec
  leur référence KB.
- **`web`** — test d'application web. Empreinte la surface web, trie les
  vulnérabilités candidates (injection, contournement d'auth, upload, SSRF, IDOR,
  désérialisation…), chacune mappée sur l'**OWASP WSTG** et son entrée KB et classée
  par probabilité/impact.
- **`access`** — accès initial / préparation d'exploitation. Fait correspondre un
  service+version à la CVE et l'entrée KB pertinentes, prépare l'exploit (entrées,
  préconditions, signal attendu, rayon d'impact et avertissements
  `MAY-CRASH`/verrouillage, un rollback propre) sous forme de proposition citée
  dans la KB. Le rig l'exécute, jamais l'agent.
- **`privesc`** — élévation de privilèges. Parse les dumps d'énumération locale,
  mappe chaque candidat (sudo, SUID, capabilities, cron, services, tokens, noyau,
  creds, AD) sur son entrée KB, classe par fiabilité et rayon d'impact.
- **`post-exploit`** — post-exploitation. Récolte creds/clés/config, identifie les
  candidats au pivot, planifie la persistance (seulement si l'engagement le
  requiert, cantonnée au labo) et le **nettoyage des traces**. Les secrets récoltés
  restent dans les artefacts de l'engagement.
- **`challenge`** — résolution de challenges HTB (web, crypto, reversing, pwn,
  forensics, misc). Trie l'artefact, le mappe sur des techniques connues, et
  prépare ou adapte un solveur.

## La boucle d'orchestration

L'orchestration jarvis plate pilote le moteur :

1. L'orchestrateur définit l'engagement (**type** et **mode** — voir
   [Engagements](Engagements-FR)) et écrit `workspaces/<name>/scope.md`.
2. Il dépêche le(s) agent(s) de phase pertinent(s) avec la cible et le périmètre.
   Chaque agent effectue le parsing/triage lourd en tokens dont il a la charge et
   renvoie un rapport structuré : les constats, les candidats classés avec leurs
   citations KB, et les questions ouvertes — jamais une décision d'exploiter.
3. L'orchestrateur **revérifie chaque affirmation** face à la cible, et présente
   l'action préparée à l'opérateur.
4. L'opérateur approuve l'action précise (go/no-go).
5. Sur un go, **le rig exécute** — jamais un agent de phase. Le résultat alimente
   la phase suivante (recon → access → privesc → post-exploit, ou résolution de
   challenge).

## Humain dans la boucle

Aucune étape de la boucle ne laisse un agent décider seul de lancer une action
offensive. Le rôle du moteur est la suggestion, la préparation et la validation.
L'orchestrateur revérifie chaque affirmation de sous-agent ; l'opérateur approuve
chaque action conséquente. Il n'y a pas non plus de push autonome vers Privateer —
le partage de connaissance est revu par un humain avant d'atterrir (voir
[Transfert de connaissances](Knowledge-Transfer-FR)).

## Rig-first

Le travail lourd et offensif (scans, fuzzing, dumps d'énumération, adaptation de
PoC, exécution de solveur, toute exécution contre la cible) tourne sur le **rig**,
après le go de l'opérateur. Les agents de phase préparent et parsent ; ils
n'exécutent pas contre la cible. Cela garde l'analyse lourde en tokens côté agents
et l'exécution sous contrôle explicite.

## Liens connexes

- [Architecture](Architecture-FR) · [Engagements](Engagements-FR) · [Sécurité](Security-FR)
- [Transfert de connaissances](Knowledge-Transfer-FR) · [Dépannage](Troubleshooting-FR)
