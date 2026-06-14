# 05 — Stack technique

> Recommandations argumentées. Chaque choix est remplaçable, mais l'ensemble
> vise : un lecteur audio robuste, du code partagé, et une vélocité élevée.

## 1. Clients

### Option recommandée — multiplateforme natif
- **Flutter** ou **React Native** pour iOS + Android avec base partagée.
- **Audio** : `just_audio` (Flutter) / `react-native-track-player` (RN) —
  gèrent gapless, contrôles natifs (lockscreen), background, file d'attente.
- **Web** : app dédiée (Next.js + Web Audio / `hls.js`) plutôt qu'un portage,
  pour ne pas compromettre l'UX desktop.

> Si l'excellence audio prime sur le code partagé → **natif pur** (Swift +
> Kotlin) avec AVFoundation / ExoPlayer. Plus cher, plafond de qualité plus haut.

### Transverse
- State management : Riverpod/Bloc (Flutter) ou Redux Toolkit/Zustand (RN/Web).
- Couche API typée générée depuis l'OpenAPI du contrat `02`.
- Cache local : Isar/Drift (Flutter) ou WatermelonDB/SQLite (RN) pour offline.

## 2. Backend (si à construire / compléter)

- **Langage** : Go ou Node/TypeScript (NestJS) — perf et écosystème.
- **API** : REST `/v1` (contrat `02`) + WebSocket pour la sync temps réel.
- **Données** : PostgreSQL (catalogue, users, playlists) + Redis (sessions,
  rate-limit, cache home).
- **Recherche** : OpenSearch / Meilisearch (typo-tolérant, rapide).
- **Média** : stockage objet (S3) + **packaging HLS/DASH** + **CDN** + URLs signées.
- **Reco** : service séparé (batch + temps réel), commence simple
  (popularité + filtrage collaboratif) avant le ML lourd.
- **Auth** : OAuth + JWT court + refresh ; secrets via vault.

## 3. Mock-first (débloque le front immédiatement)

- Serveur de mock conforme à l'OpenAPI (Prism / MSW) renvoyant des données
  réalistes + quelques fichiers audio de test pour valider le gapless.
- Permet de construire **tout le front** avant le backend réel.

## 4. Infra & CI/CD

- IaC (Terraform), conteneurs (Docker) + orchestrateur (k8s ou service managé).
- CI : lint → tests unitaires → tests d'intégration (contrat) → build → e2e
  smoke (parcours critiques `01`) → déploiement.
- Environnements : `dev` → `staging` → `prod`, feature flags pour le risqué.

## 5. Observabilité

- Logs structurés, traces distribuées (OpenTelemetry), métriques (Prometheus).
- **Analytics produit** : événements de lecture (`02 /playback/events`) →
  alimentent reco + North Star.
- Crash reporting (Sentry/Crashlytics), alerting sur p95 lecture & crash-free.

## 6. Arborescence cible du repo (proposition)

```
/apps
  /mobile        (Flutter ou RN)
  /web           (Next.js)
/packages
  /api-client    (généré depuis openapi)
  /design-tokens (Style Dictionary)
  /ui            (composants partagés web)
/services        (backend, si dans ce repo)
  /gateway /catalog /playback /search /reco /auth
/contracts
  openapi.yaml   (source de vérité du contrat 02)
/docs
  /plan-chantier (ce dossier)
```

## 7. Décisions à acter (ADR à créer)

- ADR-001 : Flutter vs React Native vs natif pur.
- ADR-002 : REST vs GraphQL pour le client.
- ADR-003 : moteur de recherche.
- ADR-004 : stratégie média (HLS vs DASH, DRM ou non).
