# 03 — Design system (chantier design « page blanche »)

> Le design part de zéro. Ce document est la **fondation** : tokens d'abord,
> composants ensuite, écrans après (voir `04`). Rien de codé « au pixel » sans
> passer par un token.

## 1. Philosophie visuelle

- **Calme & contenu d'abord** : les pochettes sont les héros, l'UI s'efface.
- **Sombre par défaut**, clair disponible. L'audio se vit souvent en sombre.
- **Profondeur par la couleur**, pas par les bordures : surfaces élevées =
  plus claires.
- **Mouvement signifiant** : chaque animation explique une transition, jamais décorative.

## 2. Design tokens (source de vérité)

> Stockés en JSON neutre (Style Dictionary), générés vers CSS vars / Swift / Kotlin.

### Couleur (sémantique, pas littérale)
```
color.bg.base          #0A0A0B
color.bg.elevated      #161618
color.bg.overlay       rgba(0,0,0,.6)
color.surface.default  #1C1C20
color.surface.hover    #26262B
color.text.primary     #F5F5F7
color.text.secondary   #A0A0A8
color.text.disabled    #56565E
color.accent.default   #7C5CFF   (violet "signature")
color.accent.hover     #6A48F0
color.success          #2ECC71
color.danger           #FF5C5C
color.border.subtle    rgba(255,255,255,.08)
```
> L'accent est **theming-ready** : il peut s'adapter à la pochette en cours
> (couleur dominante extraite) pour le lecteur plein écran.

### Typographie
```
font.family.sans   "Inter", system-ui
font.size.xs 12 / sm 14 / md 16 / lg 20 / xl 28 / 2xl 40
font.weight.regular 400 / medium 500 / semibold 600 / bold 700
font.line.tight 1.2 / normal 1.5
```

### Espacement (échelle 4 px)
```
space.1 4 · space.2 8 · space.3 12 · space.4 16 · space.6 24 · space.8 32 · space.12 48
```

### Rayons & ombres
```
radius.sm 8 · radius.md 12 · radius.lg 20 · radius.full 9999
shadow.sm  0 1 2 rgba(0,0,0,.3)
shadow.lg  0 12 32 rgba(0,0,0,.45)
```

### Motion
```
motion.duration.fast 120ms · base 200ms · slow 320ms
motion.easing.standard cubic-bezier(.2,0,0,1)
motion.easing.emphasized cubic-bezier(.3,0,0,1)
```

## 3. Bibliothèque de composants (atomic design)

| Niveau | Composants |
|---|---|
| Atomes | Button, IconButton, Text, Avatar, Cover, Badge, Slider, Spinner, Tag |
| Molécules | TrackRow, AlbumCard, ArtistChip, SearchField, SectionHeader, ProgressBar |
| Organismes | MiniPlayer, FullPlayer, Queue, TrackList, CardCarousel, TabBar, TopBar |
| Templates | HomeLayout, DetailLayout (album/artist/playlist), SearchLayout |
| Pages | voir `04-blueprints-ecrans.md` |

### Spéc d'un composant type — `TrackRow`
```
[Cover 48] Titre (text.primary, md/semibold)        [•••]
           Artiste · Album (text.secondary, sm)      [♥]
États : default · hover · playing(equalizer animé) · downloaded(↓) · explicit(E)
Tap = lecture ; appui long / ••• = menu contextuel.
A11y : rôle button, label « Lire {titre} de {artiste} ».
```

### Spéc — `MiniPlayer` (toujours visible quand un son joue)
```
[Cover] Titre / Artiste ......... [play/pause] [next]
Barre de progression fine en haut. Tap = ouvre FullPlayer (transition shared element).
Swipe horizontal = titre suivant/précédent. Swipe up = file d'attente.
```

## 4. Thèmes

- **Dark (défaut)**, **Light**, **System**.
- **Dynamic accent** : couleur extraite de la pochette pour le FullPlayer
  (avec garde-fou de contraste AA minimum).

## 5. Iconographie & illustration

- Jeu d'icônes linéaire, 24 px, trait 1,5 px, cohérent (un seul set).
- Pochettes : placeholders en dégradé déterministe (à partir de l'`id`) le temps
  du chargement → jamais d'écran vide.

## 6. Règles d'accessibilité (intégrées au design, pas après-coup)

- Contraste texte ≥ 4,5:1 (AA), cibles tactiles ≥ 44×44 px.
- Tout élément interactif a un label lisible par lecteur d'écran.
- Respect de « Réduire les animations » (motion réduit → transitions instantanées).
- Tailles dynamiques (Dynamic Type / font scaling) supportées.

## 7. Livrables du chantier design

- [ ] Fichier de tokens JSON + pipeline de génération.
- [ ] Kit de composants (Figma + code) synchronisés sur les tokens.
- [ ] Specs d'états et de motion par composant.
- [ ] Guide de thèmes (dark/light/dynamic).
