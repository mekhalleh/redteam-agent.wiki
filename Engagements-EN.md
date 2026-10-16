> 🇬🇧 English — see the [version française](Engagements-FR) · [Home](Home)
> · No secret here: secret values are in Vaultwarden, named by their item only.

# Engagements

Every engagement declares its **type** and its **mode**, and stays **authorized**.
Before any recon or offensive action the engine always asks the operator these two
things and records them in the engagement's `workspaces/<name>/scope.md`. This is
the `engagement` skill and `AGENTS.md` directive 9.

## Type — how the engagement is run / what the tester knows

- **whitebox** — full knowledge: source, credentials, architecture provided.
- **greybox** — partial knowledge: some credentials/accounts or docs.
- **blackbox** — no prior knowledge: external perspective only.
- **redteam** — objective-driven, stealth, full attack chain (not just finding
  vulnerabilities), with detection/response in play.

## Mode — scope posture

- **scoped** — a defined engagement with an **explicit scope and written
  authorization**: targets in / out of scope, rules of engagement, window,
  contacts. The default for any client or third-party target.
- **blackhat** — **no formal scope document**: research, the operator's own lab,
  CTF/HTB.

> `blackhat` means *no scope document* — it never means *no authorization*. In
> every mode the engine operates only on targets the operator owns or is
> explicitly authorized to test.

## Authorization holds in every mode

Whatever the type or mode, the engine operates **only on targets the operator owns
or is explicitly authorized to test** — the operator's own lab/infra, or HTB/CTF
targets under the platform's terms of service. It **never** touches a third-party
system without authorization. If a target's authorization is unclear, the engine
**stops and asks**; it does not proceed on assumption. This reinforces the
authorized-only rule of [Security](Security-EN).

## The git-ignored workspace

Each engagement is a directory under **`workspaces/<name>/`**, which is
**git-ignored** and never committed — target data, loot and flags stay local. The
suggested layout:

```
workspaces/<name>/
  scope.md         # type, mode, targets in/out, authorization ref, window, contacts, dates
  recon/           # enumeration output
  loot/            # credentials, artifacts (local only)
  notes/           # working notes, the attack narrative
  flags/           # CTF/HTB flags (local only)
```

`scope.md` is created at the very first step with the declared **type** and
**mode**. The phase agents (`recon`, `web`, `access`, `privesc`, `post-exploit`,
`challenge`) read it to stay in scope. Nothing in a workspace is ever published to
the repository, a doc or this wiki — which is why no engagement detail, target
spoiler or flag appears anywhere in the wiki.

## Related

- [Security](Security-EN) · [Engine](Engine-EN) · [Overview](Overview-EN)
- [Troubleshooting](Troubleshooting-EN)
