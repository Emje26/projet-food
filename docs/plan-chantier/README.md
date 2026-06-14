# 🎧 Plans de chantier — Application de musique

> **But du dossier.** Servir de blueprint complet (« plans de chantier ») pour
> construire une application de musique de très haut niveau, à partir d'une
> base vierge côté design. Chaque document est un chantier autonome, lisible
> par un humain comme par un agent.

## État actuel du dépôt

| Élément | État réel | Cible |
|---|---|---|
| Code applicatif | ❌ Aucun (dépôt vierge, un `README`) | App complète |
| Backend | ❌ Pas encore présent dans le repo | API « solide » décrite en `02` |
| Design | ⬜ Page blanche (volontaire) | Design system complet `03` |
| Plans | ✅ Ce dossier | — |

> ⚠️ **Honnêteté technique :** l'énoncé suppose « tout le backend déjà solide ».
> Dans le dépôt, il n'existe pas encore. Ces plans définissent donc *le contrat*
> que le backend doit honorer, pour que le front puisse être construit dessus
> sans surprise. Si un backend existe ailleurs, mapper son API sur le document `02`.

## Sommaire des chantiers

| # | Document | Sujet |
|---|---|---|
| 00 | [`00-vision-produit.md`](./00-vision-produit.md) | Vision, positionnement, personas, North Star |
| 01 | [`01-perimetre-fonctionnel.md`](./01-perimetre-fonctionnel.md) | Features, MoSCoW, user stories |
| 02 | [`02-architecture-backend.md`](./02-architecture-backend.md) | Contrat API, modèle de données, services |
| 03 | [`03-design-system.md`](./03-design-system.md) | Tokens, composants, motion, thèmes |
| 04 | [`04-blueprints-ecrans.md`](./04-blueprints-ecrans.md) | Plans écran par écran, navigation |
| 05 | [`05-stack-technique.md`](./05-stack-technique.md) | Choix techniques front/back/infra |
| 06 | [`06-roadmap-phases.md`](./06-roadmap-phases.md) | Phasage, jalons, lotissement |
| 07 | [`07-qualite-perf-secu-a11y.md`](./07-qualite-perf-secu-a11y.md) | Qualité, perf, sécurité, accessibilité |

## Comment lire ces plans

1. Lire `00` puis `01` pour comprendre **quoi** et **pour qui**.
2. Lire `02` (contrat backend) et `05` (stack) pour le **comment technique**.
3. Lire `03` et `04` pour le **design et les écrans**.
4. Suivre `06` pour l'**ordre d'exécution** et `07` comme **garde-fou qualité**.

## Principe directeur

> **« Une expérience d'écoute si fluide qu'on oublie l'interface. »**
> Latence imperceptible, design épuré, lecture audio sans accroc, hors-ligne
> fiable. Tout le reste sert cet objectif.
