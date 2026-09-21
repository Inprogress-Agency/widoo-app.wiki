# Modèle de données

> **Statut :** 🟡 Brouillon · **Màj :** 2026-09-21 · **Tickets :** —

PostgreSQL 16 avec PostGIS. Schéma géré par Drizzle ORM (`apps/api/src/db/schema.ts`), migrations versionnées. Identifiants UUID v7 (triables). Horodatages en `timestamptz`. Clés et valeurs d'énumération en anglais `snake_case` ; les libellés français vivent dans `packages/shared`.

## Vue d'ensemble

```mermaid
erDiagram
  users ||--o{ routes : creates
  users ||--o{ favorites : has
  users ||--o{ planned_routes : plans
  users ||--o{ place_signals : sends
  routes ||--|{ steps : contains
  routes ||--o{ media : has
  routes ||--o{ route_revisions : has
  places ||--o{ steps : used_in
  places ||--o{ place_hours : has
  places ||--o{ media : has
  places ||--o{ place_signals : receives
  cities ||--o{ places : contains
  cities ||--o{ routes : contains
  planned_routes ||--o{ planned_steps : tracks
  routes ||--o{ moderation_actions : receives
```

## Tables

### cities
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| slug | text unique | `paris` |
| name | text | |
| center | geography(Point) | |
| bounds | geography(Polygon) | |
| timezone | text | `Europe/Paris` |
| is_active | boolean | seule Paris est active au MVP |

### users
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| firebase_uid | text unique | |
| email | text | nullable (Apple relay) |
| first_name | text | |
| avatar_url | text | |
| role | enum `user, editor, moderator, admin` | |
| plan | enum `free, premium` | `free` ; mis à jour par les webhooks RevenueCat |
| plan_expires_at | timestamptz | |
| revenuecat_app_user_id | text | |
| is_public | boolean | profil public de créateur visible, défaut `true` |
| bio | text | courte, facultative (préparé, non affiché au MVP) |
| trust_score | numeric | pondération des signaux, défaut 1.0 |
| notification_prefs | jsonb | |
| created_at, deleted_at | timestamptz | soft delete puis purge |

### places
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| city_id | uuid | |
| name | text | |
| category | enum | `restaurant, cafe, bar, bakery, museum, gallery, monument, park, viewpoint, shop, activity, event_venue, walk, other` |
| location | geography(Point) | index GiST |
| address | text | formatée |
| address_components | jsonb | rue, code postal, arrondissement |
| is_indoor | boolean | |
| price_range | enum `free, low, medium, high` | indicatif |
| website_url, phone | text | |
| external_refs | jsonb | ids Google Places, OSM, pour plus tard |
| verification_status | enum `verified, stale, flagged, closed` | |
| verified_at | timestamptz | |
| confirmations_since_verified | numeric | pondéré |
| created_by | uuid | |
| created_at, updated_at | timestamptz | |

Index : `GIST(location)`, `(city_id, category)`, trigram sur `name`.

### place_hours
| Colonne | Type | Notes |
|---|---|---|
| place_id | uuid | |
| weekday | smallint | 0 = lundi |
| opens, closes | time | plusieurs lignes par jour pour les coupures |
| valid_from, valid_to | date | nullable, pour les horaires saisonniers |

Absence de ligne pour un jour = fermé ce jour ; absence totale = horaires inconnus.

### routes
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| city_id | uuid | |
| author_id | uuid | |
| is_official | boolean | « Par Widoo » |
| status | enum `draft, private, pending, changes_requested, published, needs_fix, rejected, unpublished` | |
| access | enum `free, premium` | `free` |
| sponsored | boolean | `false` |
| share_token | text unique | pour les liens privés |
| title, description | text | |
| moods | text[] | clés d'ambiance |
| audiences | text[] | |
| conditions | text[] | saisies + dérivées |
| transport | enum `walk, bike, metro, car` | |
| start_location | geography(Point) | première étape, index GiST |
| bounds | geography(Polygon) | enveloppe des étapes |
| computed | jsonb | résultat d'orchestration : durée, budget min/max, distance, marche, effort, filtres dérivés, avertissements, `computed_at` |
| duration_bucket | enum | dérivé, indexé |
| budget_bucket | enum | dérivé, indexé |
| published_at | timestamptz | |
| stats | jsonb | favoris, programmations, go terminés, `rating_avg`, `rating_count` (dénormalisé, recalculé) |
| recommendation | jsonb | composantes du score hors proximité, recalculées la nuit ; la proximité et le contexte sont calculés à la requête |
| created_at, updated_at | timestamptz | |

Index : `GIST(bounds)`, `(city_id, status)`, `GIN(moods)`, `GIN(audiences)`, `GIN(conditions)`, `(duration_bucket)`, `(budget_bucket)`.

### route_revisions
Instantané JSON d'un parcours publié à chaque nouvelle soumission de l'auteur ; la révision en attente est stockée ici jusqu'à validation, la version publiée reste dans `routes`.

### steps
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| route_id | uuid | |
| position | smallint | ordre |
| place_id | uuid | |
| title | text | nullable, sinon nom du lieu |
| description | text | ce qu'on y fait |
| duration_min | smallint | |
| cost_per_person | numeric | estimé, nullable |
| booking_required | boolean | |
| booking_url | text | |
| booking_provider | enum `restaurant, ticketing, activity, other` | |
| transition_note | text | « Passer par la rue des Rosiers » |
| transition | jsonb | distance_m, duration_min, mode, estimated, calculé |

Unique `(route_id, position)`.

### media
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| owner_type | enum `route, place` | |
| owner_id | uuid | |
| storage_path | text | |
| width, height | int | |
| position | smallint | |
| uploaded_by | uuid | |
| created_at | timestamptz | |

### favorites
`(user_id, route_id)` unique, `created_at`.

### planned_routes
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| user_id, route_id | uuid | |
| route_revision_snapshot | jsonb | ce que l'utilisateur a programmé, figé |
| starts_at | timestamptz | |
| status | enum `planned, in_progress, completed, cancelled` | |
| timeline | jsonb | heures calculées par étape |
| checklist | jsonb | réservations cochées |
| completed_at | timestamptz | |
| personal_note | text | après réalisation |

### planned_steps
`planned_route_id`, `step_id`, `done_at`, `signal_id` (nullable, la confirmation ou le signalement fait à cette étape). Sert au suivi Go et à la pondération des confirmations.

### route_ratings
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| route_id, user_id | uuid | unique ensemble |
| planned_route_id | uuid | la réalisation qui donne le droit de noter |
| rating | smallint | 1 à 5 |
| comment | text | 280 caractères max, nullable |
| status | enum `visible, hidden` | masquage par un modérateur |
| created_at, updated_at | timestamptz | |

### badges, user_badges (préparé, non implémenté)
`badges` : `key`, libellé et description dans `shared`, `icon`. `user_badges` : `user_id`, `badge_key`, `earned_at`. Aucune logique d'attribution au MVP.

### place_signals
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| place_id, user_id | uuid | |
| kind | enum `confirm, report` | |
| reason | enum `closed_permanently, closed_temporarily, wrong_hours, wrong_address, other` | pour `report` |
| comment | text | |
| weight | numeric | calculé à l'insertion |
| context_planned_route_id | uuid | nullable |
| status | enum `open, accepted, rejected` | |
| reviewed_by, reviewed_at | | |
| created_at | timestamptz | |

Unique partiel `(place_id, user_id)` sur 7 jours glissants appliqué côté API.

### moderation_actions
`route_id`, `actor_id`, `action` (`publish, request_changes, reject, unpublish, edit`), `reason_code`, `message`, `created_at`. Journal immuable.

### notifications
`user_id`, `kind`, `payload` jsonb, `read_at`, `sent_push_at`, `sent_email_at`. Historique et centre de notifications futur.

### settings
Clé/valeur jsonb pour les seuils (buckets de budget et durée, seuils de vérification, limites de règles), lus par l'API au démarrage et rechargeables.

## Requête centrale : parcours dans une zone avec filtres

```sql
select r.*
from routes r
where r.status = 'published'
  and r.city_id = $city
  and ST_Intersects(r.bounds, ST_MakeEnvelope($west, $south, $east, $north, 4326)::geography)
  and ($audiences::text[] is null or r.audiences && $audiences)
  and ($moods::text[] is null or r.moods && $moods)
  and ($conditions::text[] is null or r.conditions @> $conditions)
  and ($durations::text[] is null or r.duration_bucket = any($durations))
  and ($budgets::text[] is null or r.budget_bucket = any($budgets))
  and ($transports::text[] is null or r.transport = any($transports))
order by
  (select count(*) from steps s join places p on p.id = s.place_id
   where s.route_id = r.id and p.verification_status = 'verified') desc,
  r.is_official desc,
  r.published_at desc
limit 50;
```

Note : `conditions` utilise `@>` (toutes les conditions demandées) car « intérieur » et « sans réservation » sont des exigences, pas des envies. Public et ambiance utilisent `&&` (au moins une).

## Rétention et RGPD
Voir [Securite-et-RGPD](Securite-et-RGPD). Les tables portant des données personnelles : `users`, `favorites`, `planned_routes`, `planned_steps`, `place_signals`, `route_ratings`, `notifications`, `media.uploaded_by`, `routes.author_id`.
