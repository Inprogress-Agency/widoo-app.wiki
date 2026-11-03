# Modèle de données

> **Statut :** 🟡 Brouillon · **Màj :** 2026-11-03 · **Tickets :** #164 #383 #393 #413 #417 #424 #425 #426 #434 #436 #438 #445 #452 #460 #466 #477 #523 #531 #534 #613

PostgreSQL 16 avec PostGIS. Schéma géré par Drizzle ORM (`apps/api/src/db/schema.ts`), migrations versionnées. Identifiants UUID v7 (triables). Horodatages en `timestamptz`. Clés et valeurs d'énumération en anglais `snake_case` ; les libellés français vivent dans `packages/shared`.

## Vue d'ensemble

```mermaid
erDiagram
  users ||--o{ routes : creates
  users ||--o{ favorites : has
  users ||--o{ planned_routes : plans
  users ||--o{ place_signals : sends
  users ||--o{ route_reports : sends
  users ||--o{ user_anecdotes : tells
  users ||--o{ user_featured_routes : features
  routes ||--|{ steps : contains
  routes ||--o{ media : has
  routes ||--o{ route_revisions : has
  places ||--o{ steps : used_in
  places ||--o{ place_hours : has
  places ||--o{ media : has
  steps ||--o{ media : has
  places ||--o{ place_signals : receives
  routes ||--o{ route_reports : receives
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

Révision du 2026-10-09 (D-085, [#340](https://github.com/Inprogress-Agency/widoo-app/issues/340)) : `is_active` ne filtre plus rien ; une ville est créée automatiquement par géocodage inverse au premier lieu qui s'y trouve, et `places.city_id`, `routes.city_id` (ville de la première étape) sont remplis par l'API. La recherche se fait par zone, sans ville.

### users
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| firebase_uid | text | unique parmi les comptes actifs (`deleted_at` nul) ; la ligne supprimée le garde jusqu'à la purge, pour refuser les sessions ouvertes avant la suppression (D-120) |
| email | text | nullable (Apple relay) |
| first_name | text | prénom ou pseudo, 50 caractères au plus (D-121), affiché sur le profil et les cards |
| avatar_url | text | URL de la variante 400 px du média `user`, posée par le traitement ; nul = initiale (D-119, [#426](https://github.com/Inprogress-Agency/widoo-app/issues/426)) |
| role | enum `user, editor, moderator, admin` | |
| plan | enum `free, premium` | `free` ; mis à jour par les webhooks RevenueCat |
| plan_expires_at | timestamptz | |
| plan_product | enum `monthly, annual, pass_7d` | nullable ; formule du store en cours, écrite par le webhook RevenueCat ; `null` en gratuit et pour un Premium offert (`plan_source = gift`) (D-116) |
| plan_will_renew | boolean | défaut `false` ; `true` tant que l'abonnement se renouvelle ; résilié dans le store : `false`, Premium jusqu'à `plan_expires_at` ; toujours `false` pour le pass (D-116) |
| revenuecat_app_user_id | text | identifiant RevenueCat du compte : son `firebase_uid`, compte anonyme compris (D-099) |
| is_anonymous | boolean | défaut `false` ; `true` pour un compte anonyme Firebase, créé par l'app avant la première opération du store faite sans compte (D-099), lu dans le jeton (fournisseur `anonymous`) ; repasse à `false` quand une identité Apple, Google ou e-mail est liée au compte |
| merged_into_id | uuid | nullable (D-099) : compte connecté dans lequel un compte anonyme a été fusionné (`POST /me/merge-anonymous`) ; un événement RevenueCat qui nomme encore le compte anonyme s'applique à ce compte |
| is_public | boolean | profil public de créateur visible, défaut `true` ; interrupteur « Profil public » des Réglages (D-025) |
| bio | text | 150 caractères au plus, facultative, affichée sur le profil (D-023) |
| neighborhood | text | quartier affiché sur le profil (« Paris 11e »), facultatif, 60 caractères au plus (D-121) |
| is_certified | boolean | badge Créateur certifié, défaut `false`, recalculé chaque nuit |
| certified_override | enum `none, granted, revoked` | choix de l'équipe dans l'admin, l'emporte sur le calcul ; défaut `none` |
| certified_at | timestamptz | date d'obtention du badge, nullable |
| trust_score | numeric | pondération des signaux, défaut 1.0 |
| notification_prefs | jsonb | `{ reminders, next_day, my_routes }`, booléens, `true` par défaut (D-062, E-19) : `reminders` rappels de la veille et de H-1 ; `next_day` notification `go_closed` de 10:00 ; `my_routes` décisions de l'équipe sur ses parcours et tranches de programmations (`route_*`, D-120), `report_resolved` |
| locale | text | nullable : `fr` ou `en` ; nul = langue du téléphone (D-062). Langue des notifications et des e-mails |
| created_at, deleted_at | timestamptz | soft delete puis purge |

### email_changes (D-062)
`user_id`, `new_email`, `token_hash`, `expires_at`, `created_at`, `confirmed_at`, `cancelled_at`. Une demande en attente par utilisateur au plus (une nouvelle demande remplace l'ancienne) ; l'adresse de `users` ne change qu'à la confirmation. Durée de validité du lien : même valeur que le lien de connexion de E-10.

### support_messages (D-063)
`user_id` (nullable, sans compte), `reply_email`, `topic` (`question`, `problem`, `data`, `other`), `message`, `app_version`, `device`, `locale`, `created_at`, `handled_at`. Durée de conservation à fixer (3 ans après le dernier échange proposés dans la politique de confidentialité).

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
| verification_status | enum `unverified, verified, stale, flagged, closed` | `unverified` par défaut pour un lieu créé par un utilisateur, jusqu'à la modération ou une première vérification ; la règle `unverified_place` s'appuie dessus (D-049) |
| always_open | boolean | « Accessible à toute heure » (parc, rue, point de vue) : pas d'horaires, ne lève pas `hours_unknown` (D-049) |
| ends_on | date | lieu éphémère (exposition, pop-up), facultatif ; la date passée, le lieu sort de Widoo (D-050) |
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
| title, description | text | titre 60 caractères au plus (D-050) |
| moods | text[] | clés d'ambiance, ordonnées : la première est la principale (point d'ambiance, ligne « ambiance · quartier ») (D-050) |
| audiences | text[] | |
| conditions | text[] | saisies + dérivées |
| transport | enum `walk, bike, metro, car` | dérivé des trajets : mode qui couvre le plus de distance ; les autres modes servent de valeurs secondaires du filtre (D-048) |
| suggested_start | time | heure de départ choisie par le créateur ; vide = calculée (D-048, D-050) |
| tips | text[] | « À prévoir » : lignes du créateur seulement, 3 au plus, 80 caractères chacune (D-120) ; les suggestions sont calculées dans `computed` (D-048, D-050) |
| tips_hidden | text[] | clés des suggestions « À prévoir » désactivées par le créateur (D-050) |
| start_location | geography(Point) | première étape, index GiST |
| bounds | geography(Polygon) | enveloppe des étapes |
| computed | jsonb | résultat d'orchestration, sur nos estimations de trajet (D-088) : durée, budget (`budget_per_person_eur`, somme exacte des coûts par personne, sans fourchette, D-032), distance, marche, effort, filtres dérivés, avertissements, départ calculé, accès, station la plus proche de la première étape (`access` : `{ station, lines: [{ mode, line }], distance_m }` ou `null`, D-050), suggestions « À prévoir » (D-050), `computed_at` |
| duration_bucket | enum | dérivé, indexé |
| budget_bucket | enum | dérivé, indexé |
| published_at | timestamptz | |
| unpublished_at | timestamptz | date du dernier passage en `unpublished` (par l'auteur, par l'équipe, ou parce qu'un lieu a fermé définitivement), posée par l'écrivain unique du statut (`moveRoute`), remise à `null` à la republication ; `details.removedAt` de la 410 `route_removed` ([API › Parcours retiré](API#parcours-retiré--la-410), D-093) |
| stats | jsonb | favoris, programmations, go terminés, `rating_avg`, `rating_count` (dénormalisé, recalculé) |
| recommendation | jsonb | composantes stables du score, recalculées la nuit par `POST /internal/recommendation` : `quality`, `rated` (au moins un avis), `reliability`, `freshness`, `official` (entre 0 et 1), `moments` (tranches de la journée où le parcours convient, déduites de la première étape), `computed_at` ; la proximité et le contexte sont calculés à la requête ([Filtres-et-Recherche › Recommandation](Filtres-et-Recherche#recommandation--autour-de-moi-), D-066) |
| created_at, updated_at | timestamptz | |

Index : `GIST(bounds)`, `(city_id, status)`, `GIN(moods)`, `GIN(audiences)`, `GIN(conditions)`, `(duration_bucket)`, `(budget_bucket)`.

### route_revisions
Copie de travail d'un parcours en ligne (publié ou à corriger), créée à sa première modification : `route_id`, `author_id`, `status` (`draft, pending, changes_requested, rejected, published`), `snapshot`, `submitted_at`, `decided_at` ; une seule ouverte par parcours ; supprimée si l'auteur dépublie. Le `snapshot` porte aussi l'ordre des photos du parcours et de chaque étape. La version en ligne reste dans `routes` jusqu'à la validation.

### route_translations (décision d'Ilan du 2026-09-28)
`route_id`, `revision_id`, `locale` (`en`, `fr`), `source_locale`, `fields` jsonb (titre, description, conditions, À prévoir, et par étape : description, le mot, à ne pas manquer, chemin écrit, note de réservation), `provider`, `created_at`. Une ligne par révision publiée et par langue cible ; générée par un modèle de langage à la publication et à chaque modification publiée, jamais à la lecture. Les noms de lieux ne sont pas traduits. Les avis sont traduits à la demande et mis en cache (même principe, `review_translations`, avec `source_locale`, que l'app affiche : « traduit de l'anglais »). Le choix « Voir l'original » (parcours, avis) est gardé sur le téléphone, jamais sur le serveur ; un parcours lancé garde sur le téléphone sa traduction et son original (D-076, [Ecrans › E-05](Ecrans#e-05--fiche-parcours)).

### steps
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| route_id | uuid | |
| position | smallint | ordre |
| place_id | uuid | |
| title | text | nullable, sinon nom du lieu |
| description | text | 600 caractères au plus ; le mot du créateur : « Le mot de {prénom} » dans E-07, conseil dans E-05 ; facultatif |
| highlights | text[] | « À ne pas manquer » dans E-07, 1 à 3 points de 80 caractères au plus, facultatif (D-029, D-116) |
| audio_path, audio_duration_s | text, smallint | piste audio du créateur, colonne gardée mais hors MVP : aucun écran ni lecteur (D-029) |
| duration_min | smallint | |
| cost_per_person | numeric | estimé, nullable |
| booking_required | boolean | |
| booking_url | text | |
| booking_provider | enum `restaurant, ticketing, activity, other` | |
| transition_note | text | « Passer par la rue des Rosiers » ; « Le chemin de {prénom} » dans E-07, facultatif |
| transition | jsonb | estimation, jamais une réponse de Mapbox (D-088) : distance_m, duration_min, mode, estimated ; `mode` choisi par le créateur pour chaque trajet, proposé selon la distance (à pied jusqu'à 1,5 km, métro au-delà), modifiable (D-048) |
| booking_note | text | précision de réservation, 80 caractères (D-048) |
| booking_is_affiliate | boolean | case « C'est un lien affilié » ; affiche « Lien affilié » près de « Réserver » (D-048) |
| ends_on | date | étape éphémère, facultative (D-050) |

Unique `(route_id, position)`.

### direction_cache (désactivée, D-088)
`profile`, `from_lat_e5`, `from_lng_e5`, `to_lat_e5`, `to_lng_e5`, `distance_m`, `duration_s`, `geometry`, `created_at`, `expires_at`. Cache des réponses de Mapbox Directions livré par #34, **vide** : `MAPBOX_DIRECTIONS_CACHE_DAYS` vaut 0, car les conditions de Mapbox interdisent de conserver ces résultats. Il ne s'active qu'avec un accord écrit de Mapbox (option écartée pour l'instant, D-088).

### media
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| owner_type | enum `route, place, step, revision, user` | `step` : photos de l'étape dans E-07, 5 au plus (D-029) ; `route` : photos du parcours, 6 au plus, préremplies avec la première photo de chaque étape, `position` 0 = couverture (D-050) ; `revision` : photo envoyée pendant une révision, rattachée au parcours ou à l'étape à la validation, supprimée au refus ou à l'abandon (D-115) ; `user` : photo de profil, une seule par compte (`owner_id` = `users.id`) ; une nouvelle photo traitée remplace l'ancienne, dont la ligne et les fichiers sont supprimés (D-119, [#426](https://github.com/Inprogress-Agency/widoo-app/issues/426)) |
| owner_id | uuid | |
| storage_path | text | |
| width, height | int | |
| position | smallint | ordre ; photo principale d'un lieu : le média `owner_type = place` de plus petite `position`, à égalité le plus ancien (`created_at`) ; c'est `steps[].photoUrl` de la card de recherche (D-071, [#219](https://github.com/Inprogress-Agency/widoo-app/issues/219)) |
| uploaded_by | uuid | |
| source | enum `upload, commons` | photo envoyée ou photo libre de Wikimedia Commons (D-050) |
| author, license, source_url | text | crédit d'une photo libre, affiché partout où la photo apparaît (D-050) |
| created_at | timestamptz | |

Une photo supprimée perd sa ligne dans la transaction, puis son objet du stockage s'il n'a plus de ligne ; une étape retirée en place perd ses photos tout de suite, une étape retirée dans une révision à la validation (D-115).

### favorites
`(user_id, route_id)` unique, `created_at`.

### planned_routes
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| user_id, route_id | uuid | |
| route_revision_snapshot | jsonb | ce que l'utilisateur a programmé, figé |
| starts_at | timestamptz | |
| started_at | timestamptz | nullable ; posé à chaque passage à `in_progress` (« C'est parti », « Relancer ») ; borne basse de l'heure `occurredAt` des actions du Go (D-102, API › Favoris et programmation) ; début de la durée de sortie (E-15, `go_completed`, D-120) |
| status | enum `planned, in_progress, completed, stopped, cancelled, missed` | `stopped` : « Arrêter le parcours », sans note (D-029) ; « Arrêté » dans les parcours passés, relançable (D-033) ; `missed` : date passée sans lancement, posé par le job de 4:00 du lendemain, « Pas fait » dans les parcours passés, « Reprogrammer » remet `planned` avec un nouveau `starts_at`, ne compte pas comme une sortie terminée ; `cancelled` : « Annuler la sortie », réversible par « Rétablir » tant que le toast est affiché (D-038) |
| timeline | jsonb | heures calculées par étape |
| checklist | jsonb | « À préparer » : `{ stepId, isChecked }` par réservation, `{ tipIndex, isChecked }` par conseil (rang dans `tips` du snapshot) (D-117) |
| completed_at | timestamptz | « Terminer la sortie », ou clôture automatique le lendemain à 4 h |
| closed_by | enum `user, auto` | nullable ; `auto` : sortie restée ouverte, close à 4:00 le lendemain (D-033) |

### planned_steps
`planned_route_id`, `step_id`, `arrived_at` (« J'y suis », D-029), `done_at` (« Étape suivante », « Fait à 10:22 » dans la timeline de E-07), `skipped_at` (« Passer cette étape », D-033 ; une étape passée ne compte pas comme faite), `signal_id` (nullable, la confirmation ou le signalement fait à cette étape). Sert au suivi Go et à la pondération des confirmations.

### route_ratings
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| route_id, user_id | uuid | unique ensemble |
| planned_route_id | uuid | la réalisation qui donne le droit de noter |
| rating | smallint | 1 à 5 |
| comment | text | 280 caractères max, nullable |
| status | enum `visible, hidden` | masquage par un modérateur : un avis `hidden` sort de la moyenne et du nombre d'avis de `routes.stats` (D-120) |
| created_at, updated_at | timestamptz | |

### user_anecdotes
| Colonne | Type | Notes |
|---|---|---|
| user_id | uuid | |
| question_key | text | clé de `anecdote_questions` |
| answer | text | 150 caractères au plus |
| position | smallint | 1 à 3 |

`(user_id, position)` et `(user_id, question_key)` uniques (D-023).

### anecdote_questions
`key`, `label`, `position`, `is_active`. Huit questions au lancement, listées avec leur clé dans [Ecrans › E-09](Ecrans#e-09--mon-profil-et-r%C3%A9glages) (D-026), gérées côté serveur et servies par `/config`. Le libellé affiché vient des traductions de l'app, par la clé ; `label` sert de repli ; une nouvelle question entre dans les traductions de l'app avant d'être activée (D-120).

### user_featured_routes
`user_id`, `route_id` (parcours publié de l'utilisateur), `position` (1 à 3) ; `(user_id, position)` et `(user_id, route_id)` uniques. La ligne disparaît si le parcours n'est plus publié (D-023).

### badges, user_badges (préparé, non implémenté)
`badges` : `key`, libellé et description dans `shared`, `icon`. `user_badges` : `user_id`, `badge_key`, `earned_at`. Aucune logique d'attribution au MVP.

### place_signals
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| place_id | uuid | |
| user_id | uuid | nul une fois le signal anonymisé, à 24 mois (D-124) |
| kind | enum `confirm, report` | |
| reason | enum `closed_today, closed_temporarily, closed_permanently, wrong_hours, wrong_address, works, crowded, not_as_described, other` | pour `report` ; valeurs `closed_today`, `works`, `crowded`, `not_as_described` ajoutées par D-036 |
| comment | text | seulement pour `other`, 80 caractères (D-036) |
| weight | numeric | calculé à l'insertion |
| context_planned_route_id | uuid | obligatoire à l'écriture depuis D-056 : un lieu ne se confirme ou ne se signale que pendant ou après une sortie (E-07, E-15) ; nul une fois le signal anonymisé, en même temps que `user_id` (D-124) |
| status | enum `open, accepted, rejected` | |
| reviewed_by, reviewed_at | | |
| created_at | timestamptz | |

Unique partiel `(place_id, user_id)` sur 7 jours glissants appliqué côté API.

Anonymisation à 24 mois (D-124, [#657](https://github.com/Inprogress-Agency/widoo-app/issues/657)) : la tâche de conservation de nuit ([#663](https://github.com/Inprogress-Agency/widoo-app/issues/663)) vide `user_id`, `context_planned_route_id`, `comment` et `reviewed_by` des signaux créés il y a plus de 24 mois ; `place_id`, `kind`, `reason`, `weight`, `status`, `reviewed_at` et `created_at` restent, pour l'état et l'historique du lieu. `user_id` et `context_planned_route_id` sont nuls ensemble ou renseignés ensemble (contrainte `check`). Un signal anonymisé ne compte plus dans les règles propres à un compte (7 jours, 3 rejets), qui portent toutes sur des durées plus courtes, sauf le compte des rejets, borné de fait à 24 mois.

### route_reports (D-056)
| Colonne | Type | Notes |
|---|---|---|
| id | uuid | |
| route_id | uuid | |
| user_id | uuid | signaleur ; nul seulement pour `low_rating` |
| step_id | uuid | nullable ; pour `place_changed` |
| reason | enum `place_changed, inappropriate, dangerous_place, hidden_ad, copied_content, false_info, other, low_rating` | |
| comment | text | 80 caractères ; obligatoire pour `other`, facultatif pour `place_changed` |
| status | enum `open, accepted, rejected` | |
| reviewed_by, reviewed_at | | |
| created_at | timestamptz | |

Jamais exposé au créateur. Lieux vérifiés du profil : calculés (lieux distincts des `place_signals` `confirm` de l'utilisateur), pas de colonne.

Ajout du 2026-10-09 (D-086, D-087) : motif `low_rating`, créé automatiquement (sans signaleur, `user_id` nul) quand un parcours publié passe sous 2,5 de moyenne avec au moins 5 avis ; un seul ouvert par parcours, rouvert seulement après 5 nouveaux avis.

La note de résolution va dans `admin_actions.reason` (A-12).

### moderation_actions
`route_id`, `actor_id`, `action` (`publish, request_changes, reject, unpublish, edit`), `reason_code`, `message`, `created_at`. Journal immuable.

### notifications
`user_id`, `kind`, `payload` jsonb, `read_at`, `sent_push_at`, `sent_email_at`. Historique et centre de notifications futur. `kind` `go_closed` : notification de 10:00 après une clôture automatique, seulement si la note est possible et pas encore donnée (D-033). `kind` `report_resolved` : retour au signaleur quand son signalement de lieu ou de parcours mène à une correction (D-056). `kind` `route_published`, `route_changes_requested`, `route_rejected`, `route_needs_fix`, `route_unpublished` (décisions de l'équipe sur un parcours de l'auteur) et `route_planned_milestone` (tranche de 10 programmations) ; `payload` `{ routeId, routeTitle, isRevision, reasonCode?, message?, count? }` ; préférence `my_routes` (D-120, [Creation-et-Moderation › Notifications au créateur](Creation-et-Moderation#notifications-au-créateur)).

### route_unlocks
Déblocage définitif d'un parcours Premium, acheté à l'unité (décision d'Ilan du 2026-09-28) ou offert par l'équipe depuis A-06 : `user_id`, `route_id`, `store_transaction_id` (unique : une ligne par achat, un webhook reçu deux fois n'écrit rien de plus ; nul pour un parcours offert), `source` (`store`, `gift` : offert depuis A-06, sans le store, PR [#499](https://github.com/Inprogress-Agency/widoo-app/pull/499)), `created_at`. Clé (`user_id`, `route_id`). Le pass 7 jours ne crée pas de ligne ici : il passe par `users.plan` et `plan_expires_at` (webhook RevenueCat), comme l'abonnement.

**Achat sans compte (décision d'Ilan du 2026-10-19, D-099, [#531](https://github.com/Inprogress-Agency/widoo-app/issues/531), qui amende D-096).** Un achat fait sans compte appartient à un compte anonyme Firebase, que l'app crée juste avant la première opération du store faite sans compte (achat ou restauration) : `user_id` est toujours rempli. Le webhook RevenueCat écrit sous le compte dont l'uid Firebase est l'identifiant RevenueCat de l'événement (`users.revenuecat_app_user_id`), anonyme ou non, et crée sa ligne `users` si elle n'existe pas encore (uid vérifié par l'Admin SDK Firebase) ; un compte anonyme fusionné renvoie à `merged_into_id`. La fiche et la recherche reconnaissent l'achat par la règle commune (`canAccessRoute`), sur le jeton du compte anonyme ([API › Conventions](API#conventions)). Créer un compte sur ce téléphone garde l'uid : rien à déplacer. Se connecter à un compte qui existe déjà : `POST /me/merge-anonymous` déplace les lignes du compte anonyme vers le compte connecté, sans doublon, comme l'a décidé Ilan le 2026-09-29 (les achats passent au compte connecté, téléphone partagé compris). Sans compte, une réinstallation ou un nouveau téléphone perd le compte anonyme et ses déblocages à l'unité (le pass et l'abonnement se restaurent par le store) ; c'est assumé, la sheet « pour le garder » qui suit un déblocage couvre ce cas (D-073). Abandonné avec D-099 : `user_id` nullable, `id` en clé, `revenuecat_app_user_id` sur la ligne et rattachement au `logIn` (D-096), qui ne disaient pas comment lire un parcours acheté sans compte.

### settings
Clé/valeur jsonb pour les seuils (buckets de budget et durée, `max_pending_routes` 3 (révision du 2026-09-28), seuils de vérification, limites de règles, seuils de certification `certification.min_verified_routes` 3, `certification.min_rating` 4,5 et `certification.min_completed_routes` 3 (sorties sur ses parcours, D-091), recherche `search.cluster_area_km2` 40 : surface de zone en km² au-delà de laquelle la recherche répond en clusters, poids de la recommandation `recommendation.weights` : objet partiel `{ proximity, quality, reliability, freshness, context, official }`, chaque poids entre 0 et 10, les poids du wiki par défaut), lus par l'API au démarrage et rechargeables ; les deux clés de la recherche sont relues chaque minute, une valeur absente ou invalide vaut la valeur par défaut (D-066).

`app.versions` : `{ ios: { minVersion, recommendedVersion }, android: { … } }`, chaque clé facultative, changé à chaque sortie de l'app sans déploiement, relu chaque minute. `minVersion` absent ou invalide = `MIN_APP_VERSION` (`0.0.0` par défaut) ; `recommendedVersion` absent = `minVersion`, et jamais plus ancien que lui.


### Admin web (D-085)
Ajouts du cadrage de l'[Admin-Web](Admin-Web) :
- `admin_actions` : `actor_id`, `action`, `target_type`, `target_id`, `before` jsonb, `after` jsonb, `reason`, `created_at`. Journal immuable de toute écriture de l'admin (A-12) ; `moderation_actions` reste l'historique d'un parcours.
- `users` : `suspended_at`, `suspension_reason` ; `plan_source` enum `store, gift` (Premium offert depuis A-06).
- `routes.source` enum `user, team, ai` (brouillons de la pipeline IA, A-07).
- `route_translations` : `status` enum `ok, failed, pending`, `edited_fields` jsonb, `edited_by`, `edited_at` (correction manuelle, perdue à la révision publiée suivante).
- `affiliate_programs` : `name`, `network`, `commission_note`, `cookie_days`, `is_active`.
- `places` : `partner_booking_url`, `partner_program_id` (lien partenaire de Widoo, affiché seulement sans lien du créateur, D-048).
- `booking_clicks` : `step_id`, `user_id` (nullable), `link_origin` enum `creator, creator_affiliate, partner`, `created_at` ; écrit par `GET /go/:stepId`.
- `b2b_clients` : `name`, `slug` unique, `type` enum `hotel, concierge, tourist_office, other`, `contact_name`, `contact_email`, `contact_phone`, `address`, `status` enum `prospect, active, suspended, ended`, `monthly_price_cents` (HT), `started_at`, `notes`.
- `b2b_client_routes` : `client_id`, `route_id`, `position` (3 à 10 par partenaire).
- `support_messages` : `reply_body`, `replied_by`, `replied_at` en plus de `handled_at`.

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

Esquisse d'origine : la recherche livrée sert 50 parcours au plus par page (`limit`, 20 par défaut) dans l'ordre du tri demandé ([Filtres-et-Recherche › Recommandation](Filtres-et-Recherche#recommandation--autour-de-moi-)), et répond en clusters au-delà de `search.cluster_area_km2` (D-066).

Note : `conditions` utilise `@>` (toutes les conditions demandées) car « intérieur » et « sans réservation » sont des exigences, pas des envies. Public et ambiance utilisent `&&` (au moins une).

## Rétention et RGPD
Voir [Securite-et-RGPD](Securite-et-RGPD). Les tables portant des données personnelles : `users`, `user_anecdotes`, `user_featured_routes`, `favorites`, `planned_routes`, `planned_steps`, `place_signals`, `route_reports`, `route_ratings`, `notifications`, `media.uploaded_by`, `routes.author_id`. Comptes anonymes (D-099) : sans achat, supprimés dans Firebase et en base 7 jours après leur création ; fusionnés, supprimés quand plus aucun droit Premium ne leur reste ; avec un achat, gardés (durée à fixer, [Securite-et-RGPD](Securite-et-RGPD)). Le nettoyage automatique des comptes anonymes de Firebase (Identity Platform, au-delà de 30 jours) reste désactivé : il supprimerait des comptes qui portent un achat.
