# 04 — Blueprints écran par écran

> Plans de chantier de chaque écran : objectif, structure, données, états,
> et règles. À lire avec `03` (composants) et `02` (données).

## 0. Navigation globale

```
TabBar (mobile) : Accueil · Recherche · Bibliothèque · (Premium)
MiniPlayer : ancré au-dessus de la TabBar, persistant.
FullPlayer : modal plein écran, ouvert depuis le MiniPlayer.
Web : sidebar gauche (nav) + zone contenu + barre lecteur en bas.
```

Règle d'or : **le lecteur ne disparaît jamais** tant qu'un son est chargé.

---

## 1. Onboarding / Auth
- **Objectif** : connecter en < 30 s, friction minimale.
- **Structure** : écran d'accueil (valeur en 1 phrase) → boutons OAuth +
  e-mail → (optionnel) sélection de 3 genres pour amorcer la reco.
- **Données** : `POST /auth/*`, puis `GET /home`.
- **États** : loading, erreur réseau, identifiants invalides.

## 2. Accueil (Home)
- **Objectif** : relancer l'écoute en 1 tap.
- **Structure** : sections verticales (carrousels horizontaux) :
  « Reprendre », « Mix du jour », « Pour vous », « Nouveautés », « Vos artistes ».
- **Données** : `GET /v1/home` (sections typées : `shelf`, `hero`, `mix`).
- **États** : skeletons par section, vide (nouvel utilisateur → contenus éditoriaux),
  hors-ligne (afficher contenu téléchargé).
- **Règles** : sections changent selon l'heure ; « Reprendre » en premier si state existe.

## 3. Recherche
- **Objectif** : trouver vite.
- **Structure** : champ collant en haut → état initial (genres/parcours) →
  résultats groupés (Top, Titres, Artistes, Albums, Playlists) → page « voir tout ».
- **Données** : `GET /v1/search` (debounce 250 ms, annulation des requêtes obsolètes).
- **États** : vide, frappe en cours, aucun résultat, hors-ligne (recherche locale dans
  la bibliothèque téléchargée).

## 4. Bibliothèque
- **Objectif** : retrouver ce que j'aime / j'ai téléchargé.
- **Structure** : filtres (Playlists · Artistes · Albums · Titres aimés · Téléchargés),
  tri (récents, alpha), bouton « Tout télécharger » par playlist.
- **Données** : `GET /v1/me/library/*`, `GET /v1/me/playlists`.
- **États** : vide (CTA créer une playlist), offline (n'afficher que le dispo).

## 5. Page Album / Playlist
- **Structure** : header (cover, titre, artiste, durée, boutons Lecture/Shuffle,
  ♥, ↓ télécharger) → liste `TrackRow` → (playlist) édition et réordonnancement.
- **Données** : `GET /v1/albums/{id}` ou playlist + tracks.
- **Règles** : tap titre = lecture dans le contexte (la file = l'album/playlist).

## 6. Page Artiste
- **Structure** : header immersif (image + couleur dynamique), « Titres populaires »,
  discographie, radios, à propos.
- **Données** : `GET /v1/artists/{id}` + `/top-tracks` + `/albums`.

## 7. Lecteur plein écran (FullPlayer) — écran signature
- **Objectif** : l'expérience d'écoute la plus soignée.
- **Structure** :
  ```
  Cover (grande, ombrée)  ← couleur d'accent extraite de la pochette
  Titre / Artiste
  [Slider de progression  00:42 ───────●─────  03:10]
  [shuffle] [prev] [PLAY/PAUSE grand] [next] [repeat]
  [Paroles] [File d'attente] [Périphérique] [♥] [partage]
  ```
- **Interactions** : swipe down = réduire ; onglet Paroles synchronisées ;
  onglet File d'attente (drag & drop).
- **Données** : `manifest`, `playback/state`, paroles, périphériques (V2 casting).
- **Motion** : transition shared-element depuis le MiniPlayer (cover qui grandit).

## 8. File d'attente (Queue)
- **Structure** : « En lecture », « Suivants » (réordonnables), « Source/contexte ».
- **Règles** : drag pour réordonner, swipe pour retirer, « ajouter à la file ».

## 9. Téléchargements / Offline
- **Structure** : liste des contenus offline, état (en cours %, terminé, échec),
  espace utilisé, gestion qualité, bouton « supprimer tout ».
- **Données** : `GET /v1/me/downloads`.

## 10. Réglages
- Sections : Compte, Qualité audio (Wi-Fi/data séparés), Téléchargements,
  Lecture (crossfade, gapless, normalisation du volume), Apparence (thème),
  Confidentialité (export/suppression RGPD), À propos.

---

## Matrice états transverses (à implémenter pour CHAQUE écran)

| État | Exigence |
|---|---|
| Loading | Skeleton, jamais de spinner plein écran sur du contenu connu |
| Empty | Message + CTA utile, illustration légère |
| Error | Message clair + action « Réessayer », jamais de cul-de-sac |
| Offline | Afficher le contenu dispo, badge hors-ligne |
| Slow network | Chargement progressif, pochettes en placeholder dégradé |
