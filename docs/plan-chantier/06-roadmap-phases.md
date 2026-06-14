# 06 — Roadmap & phasage des chantiers

> Ordre d'exécution recommandé. Chaque phase produit quelque chose de
> **démontrable**. On ne passe pas à la suivante sans la « porte de sortie ».

## Phase 0 — Fondations (semaine 1–2)
**But :** pouvoir construire vite et bien.
- [ ] Repo structuré (arbo `05`), CI de base, linters, conventions.
- [ ] Contrat OpenAPI (`02`) rédigé + serveur de mock conforme.
- [ ] Design tokens (`03`) + pipeline de génération.
- [ ] Squelette d'app + navigation vide + thème dark/light.
- **Porte de sortie :** app qui démarre, navigue, lit les mocks.

## Phase 1 — Le lecteur d'abord (semaine 3–5)
**But :** le cœur irréprochable avant tout le reste.
- [ ] Intégration moteur audio + MiniPlayer + FullPlayer.
- [ ] File d'attente, play/pause/seek/next/prev.
- [ ] **Gapless** validé sur fichiers de test.
- [ ] Contrôles natifs (lockscreen / casque / background).
- **Porte de sortie :** parcours « lancer un son » (`01`) impeccable.

## Phase 2 — Catalogue & navigation (semaine 6–8)
- [ ] Accueil (sections), pages Album / Artiste / Playlist.
- [ ] Recherche groupée avec debounce + annulation.
- [ ] Composants `03` complets et testés.
- **Porte de sortie :** on explore et on lance n'importe quel contenu.

## Phase 3 — Bibliothèque & comptes (semaine 9–10)
- [ ] Auth (OAuth + e-mail), profil.
- [ ] Favoris, création/édition de playlists, suivi d'artistes.
- [ ] Sync de l'état de lecture multi-appareils.
- **Porte de sortie :** « ma » bibliothèque persiste et se synchronise.

## Phase 4 — Hors-ligne (semaine 11–12)
- [ ] Téléchargements (file, états, qualité, espace).
- [ ] Lecture offline + recherche locale + fallback réseau.
- **Porte de sortie :** parcours « métro » (`01`) fiable en mode avion.

## Phase 5 — Découverte (semaine 13–14)
- [ ] Mix du jour, radios d'artiste, sections « Pour vous ».
- [ ] Boucle d'événements de lecture → reco.
- **Porte de sortie :** > X % d'écoute via reco en test interne.

## Phase 6 — Finitions & lancement (semaine 15–16)
- [ ] Paroles synchronisées, crossfade, normalisation volume.
- [ ] Audit perf, a11y, sécurité (`07`).
- [ ] Beta fermée → corrections → store submission.
- **Porte de sortie :** critères de succès V1 (`00 §7`) tous verts.

## Post-V1 (backlog priorisé)
Casting (AirPlay/Chromecast) · playlists collaboratives · égaliseur ·
stats d'écoute « wrapped » · social léger · espace créateur/artiste.

## Jalons (milestones)

| Jalon | Contenu | Démo |
|---|---|---|
| M1 | Phases 0–1 | Lecteur gapless sur mocks |
| M2 | Phases 2–3 | Navigation + comptes + biblio |
| M3 | Phases 4–5 | Offline + découverte |
| M4 | Phase 6 | V1 prête au store |

## Gestion du risque

| Risque | Parade |
|---|---|
| Backend en retard | Mock-first (`05 §3`) découple le front |
| Gapless instable | Traité en Phase 1, le plus tôt, sur fichiers contrôlés |
| Dérive du périmètre | MoSCoW (`01`) figé par phase, « Could » repoussés |
| Licences média / DRM | ADR-004 tranché en Phase 0 |
