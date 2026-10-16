# redteam-agent — project documentation

Internal documentation for `redteam-agent`, the autonomous red-team engine of
Pirates.RE — the successor to the `htb-autopwn` autopwn release. The *engine*
lives here; the *intelligence* (the knowledge base) stays in `htb-autopwn` and is
transferred read-only through a stable export contract. Each topic exists in
English and French.

No secret value lives in this wiki: operational secrets live only in the local
git-ignored `.env` (the tracked `template.env` is the value-free placeholder) or
the orchestrator Vaultwarden base, fetched by item name. The wiki names the item,
never the value. No flag, engagement detail or target spoiler ever appears here —
engagement data stays in the git-ignored `workspaces/`.

## English

- [Overview](Overview-EN) · [FR](Overview-FR)
- [Architecture](Architecture-EN) · [FR](Architecture-FR)
- [Engine](Engine-EN) · [FR](Engine-FR)
- [Knowledge transfer](Knowledge-Transfer-EN) · [FR](Knowledge-Transfer-FR)
- [Engagements](Engagements-EN) · [FR](Engagements-FR)
- [Security](Security-EN) · [FR](Security-FR)
- [Troubleshooting](Troubleshooting-EN) · [FR](Troubleshooting-FR)
- [Rebuild from scratch](Rebuild-EN) · [FR](Rebuild-FR)
- [Roadmap](Roadmap-EN) · [FR](Roadmap-FR)

## Français

- [Vue d'ensemble](Overview-FR) · [EN](Overview-EN)
- [Architecture](Architecture-FR) · [EN](Architecture-EN)
- [Moteur](Engine-FR) · [EN](Engine-EN)
- [Transfert de connaissances](Knowledge-Transfer-FR) · [EN](Knowledge-Transfer-EN)
- [Engagements](Engagements-FR) · [EN](Engagements-EN)
- [Sécurité](Security-FR) · [EN](Security-EN)
- [Dépannage](Troubleshooting-FR) · [EN](Troubleshooting-EN)
- [Reconstruction depuis zéro](Rebuild-FR) · [EN](Rebuild-EN)
- [Feuille de route](Roadmap-FR) · [EN](Roadmap-EN)
