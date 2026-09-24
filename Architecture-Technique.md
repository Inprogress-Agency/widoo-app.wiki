# Architecture technique

> **Statut :** 🟡 Brouillon · **Màj :** 2026-09-24 · **Tickets :** #125

## Choix et justifications

| Domaine | Choix | Pourquoi |
|---|---|---|
| Mobile | Expo (SDK courant), expo-router, TypeScript | React Native avec build cloud (EAS), mises à jour OTA, routage par fichiers |
| Carte | Mapbox (`@rnmapbox/maps`) | Style personnalisé conforme à la maquette, marqueurs riches, geocoding, directions ; coût nul aux volumes du MVP |
| UI | `@gorhom/bottom-sheet`, `react-native-reanimated`, composants maison | Bottom sheet fluide sans dépendance à une lib UI lourde |
| Style | NativeWind, thème généré depuis [`tokens.json`](design/design-system/tokens.json) ; `StyleSheet` occasionnellement, pour les cas que NativeWind couvre mal (styles animés, couches Mapbox, valeurs calculées à l'exécution) | Décision d'Ilan du 2026-09-24 (D-024) : standard mobile de l'agence, connu de l'équipe et rapide à écrire ; le preset Tailwind généré pourra servir aussi à l'admin web. Une seule source de valeurs, aucune valeur de style en dur. Écarté : `StyleSheet` partout avec un thème recopié à la main, qui avait divergé de `tokens.json`. Essai de compatibilité avec Expo SDK 57 et React Native 0.86 dans #125 : Paul y consigne le résultat |
| Données client | TanStack Query, Zustand pour l'état local, MMKV pour la persistance | Cache, retry, invalidation ; état de filtres et brouillons hors ligne |
| API | Node 22, Fastify 5, TypeScript, Zod | Validation par schéma, performances, typage partagé ; Express reste possible mais n'apporte rien de plus ici |
| Base | PostgreSQL 16 + PostGIS sur Cloud SQL, Drizzle ORM | Requêtes géographiques et filtres combinés natifs, relations, migrations versionnées ; Firestore écarté (une seule clause `array-contains-any` par requête, géo par geohash, pas de jointures) |
| Auth | Firebase Authentication | Apple, Google, e-mail gérés ; jeton vérifié par l'API |
| Push | Firebase Cloud Messaging via Expo Notifications | |
| Stockage média | Google Cloud Storage, URL signées, redimensionnement à l'upload | |
| Hébergement API | Cloud Run (europe-west9, Paris) | Sans état, scale à zéro puis horizontal, VPC vers Cloud SQL |
| Tâches planifiées | Cloud Scheduler → endpoints internes protégés | Recalcul nocturne, rappels de parcours, statuts `stale` |
| Météo | Open-Meteo | Gratuit, sans clé, cache 30 min |
| Abonnements | RevenueCat (`react-native-purchases`) | Achats intégrés Apple et Google, reçus, renouvellements, restauration, webhooks vers l'API ; gratuit sous 2 500 $ de revenus mensuels |
| Analytics | PostHog (cloud UE) | Événements produit, funnels, feature flags |
| Crash | Sentry | Mobile et API |
| Admin web | React + Vite, même monorepo, même API | Modération et gestion |
| Monorepo | pnpm workspaces + Turborepo | Types et schémas partagés |
| CI | GitHub Actions | Lint, types, tests, build ; EAS pour les binaires |

Le vrai enjeu de scalabilité n'est pas la charge du MVP mais le modèle de données le jour où il y a vingt villes et des créateurs ; Postgres tient ce rôle sans réécriture.

## Monorepo

```
widoo-app/
  apps/
    mobile/          Expo, expo-router
    api/             Fastify, Drizzle, orchestration
    admin/           React + Vite
  packages/
    shared/          schémas Zod, types, énumérations, libellés FR, constantes
    orchestration/   moteur de cohérence, pur, testé sans BDD
    api-client/      client typé généré depuis les schémas Zod, utilisé par mobile et admin
  infra/             Terraform ou scripts gcloud, Dockerfile API
  docs/              plans, procédures
  .github/           workflows, template de PR, CODEOWNERS
  CLAUDE.md          règles de travail des agents
  SECURITY.md        signalement des vulnérabilités
```

Langue : code, identifiants, commits et noms de fichiers en anglais ; wiki, issues, commentaires de PR et libellés utilisateur en français.

## Environnements

| Env | API | BDD | Mobile | Usage |
|---|---|---|---|---|
| local | `pnpm dev` | Postgres+PostGIS en Docker | Expo Go ou dev build | développement |
| preview | Cloud Run par PR (optionnel v1) ou `staging` | Cloud SQL staging, données fictives | build EAS `preview` (canal `staging`) | recette |
| production | Cloud Run `widoo-api` | Cloud SQL prod, sauvegardes quotidiennes, PITR | stores, canal `production` | |

Une fusion sur `main` n'autorise pas un déploiement en production. L'API staging se déploie automatiquement depuis `main` ; la production se déploie par une action manuelle d'Ilan ou de Paul, après un staging vert. Un rollback applicatif ne restaure pas une donnée supprimée.

Secrets dans Secret Manager, injectés par Cloud Run ; jamais dans Git ni dans l'app (seules les clés publiques Mapbox et Firebase sont embarquées, restreintes par bundle id).

## API

- REST JSON, versionnée par préfixe `/v1`. Voir [API](API).
- Validation Zod à l'entrée et à la sortie (`fastify-type-provider-zod`), OpenAPI généré.
- Auth : en-tête `Authorization: Bearer <firebase id token>`, vérifié par le SDK Admin, utilisateur chargé ou créé à la volée. Endpoints publics sans jeton.
- Erreurs : format unique `{ code, message, details }` avec codes stables.
- Limitation de débit par IP et par utilisateur (`@fastify/rate-limit`), plus stricte sur la création de lieux et les signaux.
- Journalisation structurée (pino), sans donnée personnelle ; identifiant de requête propagé.

## Mobile

- Structure `app/(tabs)/index|routes|profile`, modales `app/route/[id]`, `app/plan/[id]`, `app/go/[id]`, `app/create/*`, `app/auth`.
- Hors ligne : consultation du cache TanStack Query et brouillons persistés ; création complète requiert le réseau (géocodage, calcul).
- Performance : première carte affichée sous 3 s en 4G, liste virtualisée, images via `expo-image` avec tailles servies adaptées.
- Deep links : `widoo://route/<id>` et `https://widoo.app/r/<id|share_token>` (App Links et Universal Links).
- i18n : `i18next`, français seul livré, clés en anglais.
- Style (D-024) : NativeWind. Le preset Tailwind et les correspondances (familles, catégories de lieux, icônes de filtre, pastilles, points d'ambiance) sont générés depuis `tokens.json`, dont le dépôt garde une copie tenue identique à celle du wiki et vérifiée en CI. Le preset remplace les valeurs par défaut de Tailwind, et un lint bloquant refuse toute valeur de style en dur. Des composants de base (texte, icône, bouton, chip, pastille, point d'ambiance, pastille d'étape, card) portent les règles d'accessibilité de [Direction-Artistique](Direction-Artistique#accessibilit%C3%A9--r%C3%A8gles-pour-le-code) ; les écrans les assemblent.
- Accessibilité : labels sur tous les contrôles, contraste AA, tailles dynamiques.

## Qualité

- TypeScript strict partout, ESLint, Prettier.
- Tests : Vitest (orchestration, API avec base de test), React Native Testing Library pour les composants critiques (filtres, éditeur), Maestro pour deux parcours de bout en bout (découverte → fiche ; création → soumission).
- CI bloquante sur chaque PR : lint, types, tests, build API ; build EAS preview sur `main`.
- Taille des changements, découpage et fusion des PR : règles de travail dans `CLAUDE.md` du dépôt.

## Observabilité

Sentry (mobile et API), logs Cloud Run, alertes sur taux d'erreur 5xx et latence p95 de la recherche (> 800 ms). Tableau PostHog pour les KPI de [Analytics](Analytics).

## Coûts prévisibles (MVP, ordre de grandeur mensuel)

Cloud SQL petite instance ~30 à 60 €, Cloud Run ~0 à 20 €, Mapbox et Firebase dans les paliers gratuits, PostHog et Sentry gratuits aux volumes initiaux, EAS selon formule. À réévaluer à la validation du MVP.
