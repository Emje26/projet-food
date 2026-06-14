# 00 — Vision produit

## 1. Pitch

Une application de streaming musical centrée sur **l'écoute sans friction** et
la **découverte personnelle**. Pas un énième clone : l'app vise une qualité
d'exécution irréprochable (audio gapless, hors-ligne fiable, design calme et
rapide) et une couche de découverte réellement utile.

## 2. Proposition de valeur

| Pilier | Promesse | Preuve attendue |
|---|---|---|
| Fluidité | Lecture instantanée, transitions gapless | < 200 ms au tap « play » |
| Découverte | Recommandations qui ont du sens | > 30 % d'écoute via reco |
| Hors-ligne | Ça marche dans le métro | 100 % des titres aimés dispo offline |
| Calme | Interface épurée, zéro surcharge | < 3 actions pour lancer un son |
| Personnel | Bibliothèque qui me ressemble | Mix quotidien, radios d'artiste |

## 3. Personas

- **Léa, 24 ans, auditrice quotidienne.** Veut « appuyer et que ça joue ».
  Playlists d'ambiance, mix du jour, peu de réglages.
- **Karim, 31 ans, mélomane.** Explore les discographies, files d'attente
  précises, qualité audio élevée, crédits et liner notes.
- **Sonia, 28 ans, en mobilité.** Transports, réseau instable. Téléchargements,
  mode data-saver, fiabilité avant tout.
- **(Plus tard) Artiste / créateur.** Upload, stats d'écoute, page profil.

## 4. North Star Metric

> **Temps d'écoute actif hebdomadaire par utilisateur engagé.**

Métriques d'entrée (input metrics) qui la nourrissent :
- Taux de lecture réussie (play start < 1 s) ;
- Part d'écoute issue des recommandations ;
- Taux de rétention J7 / J30 ;
- Nombre de titres sauvegardés par session.

## 5. Anti-objectifs (ce que l'app ne fera PAS au début)

- Pas de réseau social lourd (feed, commentaires) au lancement.
- Pas de vidéo-clips en V1.
- Pas de fonctionnalités « gadget » qui ralentissent le lecteur.
- Pas de publicité intrusive bloquant la lecture.

## 6. Principes de conception

1. **Le lecteur est roi** — il doit toujours être accessible et instantané.
2. **Performance = fonctionnalité** — la lenteur est un bug.
3. **Moins d'écrans, plus de contexte** — la bonne action au bon moment.
4. **Hors-ligne d'abord** — l'app reste utile sans réseau.
5. **Accessible par défaut** — contraste, tailles, lecteurs d'écran.

## 7. Critères de succès du lancement (V1)

- [ ] Lecture audio gapless stable sur iOS / Android / Web.
- [ ] Recherche < 300 ms perçue.
- [ ] Téléchargements offline fiables.
- [ ] Crash-free sessions > 99,5 %.
- [ ] Score d'accessibilité ≥ 95 (audit Lighthouse / équivalent natif).
