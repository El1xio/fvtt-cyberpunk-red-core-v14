# Cyberpunk RED - CORE — portage non officiel pour Foundry VTT v14

Ceci est un **portage non officiel** du système [Cyberpunk RED - CORE](https://gitlab.com/cyberpunk-red-team/fvtt-cyberpunk-red-core) (v0.89.1) pour **Foundry VTT 14.359**.
Il n'est ni développé ni soutenu par l'équipe Cyberpunk RED Core ni par R. Talsorian Games : pour la version officielle, voir le dépôt GitLab ci-dessus.

## Installation

Dans Foundry : *Systèmes de jeu → Installer un système*, puis coller l'URL du manifest :

```
https://github.com/El1xio/fvtt-cyberpunk-red-core-v14/releases/latest/download/system.json
```

L'identifiant du système reste `cyberpunk-red-core` : les mondes existants le reconnaissent sans modification.
Ce manifest remplace celui du GitLab officiel, pour que la mise à jour de Foundry n'écrase pas ce portage par la v0.89.1 d'origine (incompatible v14).

> Sauvegardez vos données et testez d'abord sur une copie de votre monde.

## Changements

- [V14-359-COMPATIBILITY.md](V14-359-COMPATIBILITY.md) — résumé du portage
- [V14-MIGRATION-NOTES.md](V14-MIGRATION-NOTES.md) — détail des correctifs v14, versions successives

## Crédits et licence

- Système d'origine : **The Project Red Team** — https://gitlab.com/cyberpunk-red-team/fvtt-cyberpunk-red-core
- Portage v14 : El1xio
- Code sous licence **GPL v3** (voir le dépôt d'origine).
- Cyberpunk et Cyberpunk RED sont des marques de CD PROJEKT S.A. et de R. Talsorian Games, Inc. Le contenu de jeu inclus dans les compendiums est utilisé selon la politique de contenu homebrew de R. Talsorian Games, comme dans le système d'origine.
