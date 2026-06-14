# 07 — Qualité, performance, sécurité, accessibilité

> Le garde-fou transverse. Ces exigences s'appliquent à **toutes** les phases.
> Rien ne sort sans cocher cette liste.

## 1. Performance (budgets)

| Indicateur | Budget |
|---|---|
| Démarrage à froid (cold start) | < 2 s jusqu'à interactif |
| Tap « play » → son | < 200 ms (perçu instantané) |
| Recherche perçue | < 300 ms |
| Scroll des listes | 60 fps constant (pas de jank) |
| Taille initiale Web (JS) | < 250 Ko gz |
| Consommation batterie en lecture écran éteint | minimisée (audio en background only) |

Techniques : préchargement du titre suivant, images responsives + lazy,
virtualisation des longues listes, code-splitting (web), pas de travail lourd
sur le thread UI.

## 2. Fiabilité

- **Crash-free sessions ≥ 99,5 %.**
- Reprise propre après coupure réseau (retries avec backoff, jamais d'écran figé).
- Idempotence des mutations (cf. `02`).
- File de téléchargements résiliente (reprise après échec).

## 3. Tests (pyramide)

```
e2e (smoke des parcours critiques 01)         ▲  peu, mais bloquants
intégration (contrat API vs mock/serveur)     ▲▲
composant / widget (états du design system)   ▲▲▲
unitaire (logique lecteur, reducers, utils)   ▲▲▲▲  nombreux, rapides
```
- **Tests de contrat** : le front est validé contre l'OpenAPI (`02`) → pas de
  dérive front/back.
- **Tests de régression visuelle** sur les composants `03`.
- Parcours critiques (`01 §3`) = tests de fumée **obligatoires** en CI avant déploiement.

## 4. Sécurité

- Auth : JWT court + refresh rotatif, stockage sécurisé (Keychain/Keystore).
- **URLs média signées et expirantes**, jamais d'URL permanente exposée.
- TLS partout, HSTS, pas de secret côté client.
- Validation/échappement des entrées, rate-limiting, protection anti-scraping
  du catalogue.
- Dépendances : scan automatique (SCA) en CI, mises à jour régulières.
- Revue de sécurité avant chaque release majeure.

## 5. Confidentialité / conformité

- RGPD : consentement analytics, **export** et **suppression** des données
  (endpoints dédiés), minimisation des données collectées.
- Politique de rétention claire pour l'historique d'écoute.
- Transparence : ce qui est collecté et pourquoi.

## 6. Accessibilité (AA minimum)

- Contraste ≥ 4,5:1, cibles ≥ 44 px (rappel `03 §6`).
- Lecteurs d'écran : labels sur tout l'interactif, ordre de focus logique.
- Navigation clavier complète (web).
- Respect de « réduire les animations » et des tailles de police système.
- Sous-titres/équivalents textuels si contenu vidéo un jour.

## 7. Internationalisation

- Externalisation de toutes les chaînes dès le départ (pas de texte en dur).
- Support RTL prévu dans les layouts.
- Formats date/heure/nombre localisés.

## 8. Definition of Done (par fonctionnalité)

- [ ] Respecte le contrat `02` (test de contrat vert).
- [ ] Utilise les tokens/composants `03` (pas de style ad hoc).
- [ ] États loading / empty / error / offline gérés (`04`).
- [ ] Tests unitaires + composant + (si parcours critique) e2e.
- [ ] Budgets perf `§1` respectés.
- [ ] A11y `§6` vérifiée.
- [ ] Pas de secret/URL média en dur ; entrées validées.
- [ ] Strings externalisées.

## 9. Tableau de bord à suivre (post-lancement)

North Star (temps d'écoute) · crash-free · p95 lecture · taux de play réussi ·
part d'écoute via reco · rétention J7/J30 · taux de complétion des téléchargements.
