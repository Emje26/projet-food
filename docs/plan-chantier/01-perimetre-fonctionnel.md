# 01 — Périmètre fonctionnel

## 1. Cartographie des fonctionnalités (MoSCoW)

### Must have (V1)
- Authentification (e-mail + OAuth Apple/Google).
- Lecteur audio : play/pause, suivant/précédent, seek, gapless, file d'attente.
- Mini-lecteur + lecteur plein écran.
- Recherche (titres, artistes, albums, playlists).
- Bibliothèque : titres aimés, playlists, albums, artistes suivis.
- Création / édition de playlists.
- Téléchargements hors-ligne.
- Page artiste, page album, page playlist.
- Accueil avec sections recommandées.
- Réglages (qualité audio, data-saver, thème).

### Should have (V1.x)
- Mix quotidien / radios personnalisées.
- File d'attente éditable par glisser-déposer.
- Paroles synchronisées.
- Crossfade configurable.
- Historique d'écoute récent.
- Partage de lien (titre / playlist).

### Could have (V2)
- Collaborative playlists.
- Suivi social léger (amis, activité).
- Connect / casting (AirPlay, Chromecast).
- Égaliseur.
- Statistiques d'écoute personnelles (« wrapped »).

### Won't have (pour l'instant)
- Vidéo-clips, podcasts, livres audio.
- Marketplace / achat de titres.
- Édition audio.

## 2. User stories clés (format Gherkin léger)

```
US-PLAY-01  En tant qu'auditeur,
  quand je tape sur un titre,
  alors la lecture démarre en < 1 s et le mini-lecteur apparaît.

US-PLAY-02  En tant qu'auditeur,
  quand un titre se termine,
  alors le suivant enchaîne sans silence (gapless).

US-LIB-01   En tant qu'utilisateur,
  quand j'aime un titre,
  alors il rejoint « Titres aimés » et devient candidat au téléchargement auto.

US-OFF-01   En tant qu'utilisateur en mobilité,
  quand je télécharge une playlist,
  alors je peux l'écouter sans réseau, avec indicateur d'état clair.

US-SEARCH-01 En tant qu'utilisateur,
  quand je tape une requête,
  alors je vois des résultats groupés (titres/artistes/albums) en < 300 ms.

US-DISCO-01 En tant qu'utilisateur,
  quand j'ouvre l'accueil,
  alors je vois des sections personnalisées qui changent selon l'heure et mes goûts.
```

## 3. Parcours critiques (à ne jamais casser)

1. **Lancer un son** : accueil/recherche → tap → lecture.
2. **Reprendre l'écoute** : ouvrir l'app → reprendre là où on s'était arrêté.
3. **Télécharger puis écouter offline.**
4. **Créer une playlist et y ajouter des titres.**

Ces parcours sont les **tests de fumée** (smoke tests) obligatoires avant tout
déploiement (voir `07`).

## 4. Matrice rôles / permissions

| Capacité | Visiteur | Gratuit | Premium |
|---|---|---|---|
| Écoute | Extraits | Avec pubs / shuffle | Illimité |
| Hors-ligne | ❌ | ❌ | ✅ |
| Qualité élevée | ❌ | ❌ | ✅ |
| Saut illimité | ❌ | Limité | ✅ |

> La logique de quotas et d'entitlements vit côté **backend** (voir `02`), le
> front ne fait qu'afficher l'état renvoyé. Jamais de règle business en dur côté UI.
