# 02 — Architecture & contrat backend

> Ce document décrit **le contrat que le backend doit honorer**. Si un backend
> existe déjà, on l'aligne ici ; sinon, c'est la spec de référence à implémenter.
> Le front est codé **contre ce contrat**, jamais contre une implémentation.

## 1. Vue d'ensemble (services)

```
                         ┌──────────────┐
   Clients (iOS/Android/Web)            │   CDN audio + images
        │                               │  (segments HLS/DASH)
        ▼                               ▲
  ┌───────────────┐   ┌──────────────┐  │
  │  API Gateway  │──▶│ Auth Service │  │
  │  (REST/GraphQL)│   └──────────────┘  │
  └──────┬────────┘                      │
         ├──────────▶ Catalog Service ───┤ (titres, albums, artistes)
         ├──────────▶ Library Service     (playlists, favoris)
         ├──────────▶ Playback Service ──▶ délivre les URLs signées + licences
         ├──────────▶ Search Service  ───▶ index (titres/artistes/albums)
         ├──────────▶ Reco Service    ───▶ home, mixes, radios
         └──────────▶ Billing/Entitlements
```

## 2. Principes du contrat

- **Versionné** : préfixe `/v1`. Pas de breaking change sans `/v2`.
- **Stateless** : auth par token (JWT court + refresh). 
- **Pagination par curseur** pour toutes les listes.
- **Idempotence** sur les mutations sensibles (clé `Idempotency-Key`).
- **Erreurs normalisées** (voir §6).
- **URLs média signées et expirantes** (jamais d'URL permanente publique).

## 3. Modèle de données (cœur)

```
User(id, email, displayName, avatarUrl, plan, createdAt)
Artist(id, name, imageUrl, bio, monthlyListeners)
Album(id, title, artistId, coverUrl, releaseDate, trackIds[])
Track(id, title, artistId, albumId, durationMs, explicit, audioVariants[], isrc)
AudioVariant(quality: low|normal|high|lossless, codec, bitrate, url(signed))
Playlist(id, ownerId, title, description, coverUrl, isPublic, trackIds[], updatedAt)
LibraryItem(userId, entityType, entityId, addedAt)   // favoris/suivis
PlaybackState(userId, trackId, positionMs, queue[], context, updatedAt)
Download(userId, trackId, status, quality, sizeBytes, expiresAt)
Entitlements(userId, offline, lossless, skipsPerHour, ads)
```

## 4. Endpoints de référence (REST `/v1`)

### Auth
```
POST /v1/auth/login            { email, password } -> { accessToken, refreshToken }
POST /v1/auth/oauth/{provider} { idToken }         -> { accessToken, refreshToken }
POST /v1/auth/refresh          { refreshToken }     -> { accessToken }
POST /v1/auth/logout
```

### Catalogue
```
GET  /v1/tracks/{id}
GET  /v1/albums/{id}
GET  /v1/artists/{id}
GET  /v1/artists/{id}/top-tracks
GET  /v1/artists/{id}/albums?cursor=
```

### Recherche
```
GET  /v1/search?q=...&types=track,artist,album,playlist&limit=20
     -> { tracks:{items,next}, artists:{...}, albums:{...}, playlists:{...} }
```

### Bibliothèque
```
GET    /v1/me/library/tracks?cursor=
PUT    /v1/me/library/tracks/{id}          // aimer
DELETE /v1/me/library/tracks/{id}
GET    /v1/me/playlists
POST   /v1/me/playlists                    { title, description }
PATCH  /v1/me/playlists/{id}
POST   /v1/me/playlists/{id}/tracks        { trackIds[], position? }
DELETE /v1/me/playlists/{id}/tracks        { trackIds[] }
```

### Lecture (le plus critique)
```
GET  /v1/playback/manifest/{trackId}?quality=auto
     -> { url(signed), licenseUrl?, expiresAt, durationMs, gaplessHints }
POST /v1/me/playback/state                 // sync position + file d'attente
GET  /v1/me/playback/state
POST /v1/me/playback/events                // play, pause, skip, complete (analytics + reco)
```

### Recommandations / Accueil
```
GET  /v1/home            -> { sections:[{id,title,type,items[]}] }
GET  /v1/me/mixes/daily
GET  /v1/radio/artist/{id}
```

### Téléchargements (offline)
```
POST   /v1/me/downloads      { trackIds[], quality }
GET    /v1/me/downloads
DELETE /v1/me/downloads/{trackId}
```

## 5. Contrat « gapless » (exigence forte)

Le `manifest` doit fournir des **hints** permettant l'enchaînement sans silence :
```jsonc
"gaplessHints": {
  "encoderDelaySamples": 576,
  "paddingSamples": 1152,     // nb d'échantillons de padding à couper en fin
  "sampleRate": 44100
}
```
Le client précharge le titre suivant de la file dès 60 % du titre courant.

## 6. Format d'erreur normalisé

```json
{
  "error": {
    "code": "PLAYBACK_FORBIDDEN",
    "message": "Lecture non autorisée pour ce plan.",
    "retryable": false,
    "details": { "requiredPlan": "premium" }
  }
}
```
Codes attendus côté front : `UNAUTHENTICATED`, `FORBIDDEN`, `NOT_FOUND`,
`RATE_LIMITED`, `PLAYBACK_FORBIDDEN`, `OFFLINE_UNAVAILABLE`, `SERVER_ERROR`.

## 7. Temps réel & sync

- **Sync de lecture** entre appareils : WebSocket `/v1/realtime` ou polling
  léger fallback. Événements `playback.state.updated`, `library.updated`.
- **Reprise multi-appareils** : `PlaybackState` fait foi côté serveur.

## 8. Exigences non-fonctionnelles backend

| Sujet | Cible |
|---|---|
| Latence p95 API catalogue | < 150 ms |
| Latence p95 manifest lecture | < 120 ms |
| Disponibilité | 99,9 % |
| URLs média | signées, TTL ≤ 6 h |
| Données perso | chiffrées au repos, RGPD (export/suppression) |

> **Mock-first :** tant que le backend réel n'est pas là, fournir un serveur
> de mock respectant ce contrat (voir `05`) pour débloquer le front immédiatement.
