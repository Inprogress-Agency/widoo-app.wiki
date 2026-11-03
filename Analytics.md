# Analytics

> **Statut :** 🟡 Brouillon · **Màj :** 2026-11-03 · **Tickets :** #165 #308 #324 #383 #403 #415 #425 #427 #445 #447 #523 #576

PostHog (cloud UE) et crash reporting Sentry, branchés dès le premier jalon (v0.1) : les [hypothèses du MVP](Perimetre-MVP#hypothèses-à-valider-avec-le-mvp) ne se valident pas sans mesure. Consentement demandé au premier lancement ; sans consentement, seuls les événements techniques anonymes (crash, performance) sont envoyés. Identifiant anonyme d'appareil, rattaché au compte à la connexion.

## Propriétés communes

`app_version`, `platform` (`ios`, `android`), `city` (slug de la ville explorée : `paris`), `is_authenticated`, et la session de PostHog (`$session_id`, ajoutée par le SDK). Le catalogue de `packages/shared` refuse tout événement ou propriété que cette page ne nomme pas.

Aucune position ni zone : `city` est le seul lieu envoyé, et `map_search_zone` envoie le niveau de zoom, jamais la zone. Décision (#165, D-067) : pas d'arrondissement ni de quartier dans les événements. Une lecture par secteur (H1 par arrondissement, par exemple) se fait côté données, en rattachant `route_id` à l'arrondissement du départ du parcours, sans rien envoyer de l'appareil qui situe l'utilisateur. Écartée : une propriété de zone de recherche, qui l'aurait situé au quartier près ([Securite-et-RGPD](Securite-et-RGPD) : aucune position envoyée).

## Événements

### Découverte
| Événement | Propriétés | Hypothèse |
|---|---|---|
| `app_opened` | `cold_start` | |
| `analytics_consent_given` | | envoyé seulement après « Accepter » (premier événement autorisé) ; rien n'est envoyé après un refus (décision d'Ilan du 2026-09-28, D-060) |
| `install_attributed` | `src` (source donnée par le lien différé, `b2b-<slug>` pour un partenaire) | envoyé par l'app au premier lancement quand le lien différé donne la source, avec le consentement (D-120, [#576](https://github.com/Inprogress-Agency/widoo-app/issues/576)) |
| `map_search_zone` | `zoom`, `results_count`, `trigger` (`initial`, `button`, `geocode` ; `cluster` : recherche relancée par l'appui sur un badge de regroupement, D-108 ; `recenter` : recherche relancée autour de l'utilisateur par le recentrage, la croix de la pilule de zone, « Autour de moi » (E-02) ou « Réessayer » de la position introuvable (D-114) ; une position tardive que la carte recentre d'elle-même reste `initial` ; D-119, [#324](https://github.com/Inprogress-Agency/widoo-app/issues/324)) | H1 |
| `filters_applied` | `audiences`, `moods`, `conditions`, `durations`, `budgets`, `transports`, `results_count`, `source` (`chip`, `panel` ; plus de `weather` : la météo n'applique aucun filtre, D-010, D-067) | H2 |
| `filters_no_results` | filtres actifs | H2 |
| `weather_section_shown` | `condition` (`rainy`, `sunny`) | une fois par résultats affichés, quand la section météo entre à l'écran (sheet à mi-hauteur ou pleine) ; `weather_banner_shown` et `weather_banner_tapped` sont retirés avec le bandeau (D-010, D-067) |
| `search_text` | `kind` (`geo`, `route`), `has_result` | |
| `result_card_viewed` | `route_id`, `position` (à partir de 0, dans le carrousel ou la liste), `section`, `sheet_level` (`rest`, `half`, `full` ; `list` dans la liste « Voir tout »), `sort` (dans la liste seulement : tri courant) | H1 ; une fois par card et par résultats affichés (D-067) |
| `section_opened` | `section`, `sheet_level` (`rest`, `half`, `full` : cran d'où « Voir tout » est touché), `sort` (tri de la liste à l'ouverture, mémorisé pour la session), `results_count` (nombre annoncé par la section) | H1 ; « Voir tout » d'une section (E-04, #62, D-067) |
| `list_sorted` | `section`, `sort` (`recommended`, `distance`, `duration`, `rating`), `previous_sort` | choix dans la sheet « Trier par » de la liste (E-04) ; rien si le tri ne change pas (D-067) |
| `route_opened` | `route_id`, `source` (`marker` : « Voir plus » ou « Voir le parcours » d'un parcours sélectionné sur la carte ; `card` : carrousel ou liste ; `link`, `favorites`, `planned` ; `search` : parcours ouvert depuis le groupe « Parcours » de la recherche (E-02) ; `recent` : « Parcours consultés récemment » (E-02) ; D-119, [#308](https://github.com/Inprogress-Agency/widoo-app/issues/308)), `step_index` (seulement quand la fiche s'ouvre à une étape touchée sur la carte, #153 ; à partir de 0) | H1 |
| `route_scrolled` | `route_id`, `depth` (`info`, `timeline`, `steps`, `end`) | H1 |
| `route_shared` | `route_id` | |

Règles de la découverte (#165, D-067, confirmées par Ilan le 2026-09-28, D-071, [#220](https://github.com/Inprogress-Agency/widoo-app/issues/220)) :

- `section` : clé technique de la section de la sheet (E-01) : `nearby` (À proximité), `weather` (section météo), `signature` (Les Signature Widoo). Une section ajoutée à E-01 ajoute sa clé ici avant d'être émise.
- Section météo : `weather_section_shown` mesure l'exposition ; son « Voir tout » émet `section_opened` avec `section` = `weather`. `weather_section_opened`, prévu par #31, n'est pas créé : il doublerait `section_opened`.
- Pas d'événement au tap sur une étape (#153) ni à la sélection d'un parcours sur la carte : ce sont des gestes d'exploration ; ce qui compte pour H1 est l'ouverture de la fiche, portée par `route_opened` (`source` = `marker`, `step_index` quand la fiche s'ouvre à l'étape).

### Action
| Événement | Propriétés | Hypothèse |
|---|---|---|
| `auth_prompted` | `intent` (`favorite`, `plan`, `go`, `create`, `signal`, `profile` : « Créer un compte ou se connecter » des onglets Profil et Parcours et des Réglages sans compte ; `unlock` : sheet ouverte d'elle-même après un parcours débloqué sans compte, D-073 ; D-119, [#403](https://github.com/Inprogress-Agency/widoo-app/issues/403)) | |
| `auth_completed` | `provider`, `intent` (mêmes valeurs, D-119), `is_new_user` | |
| `favorite_added` / `favorite_removed` | `route_id` | H3 |
| `route_planned` | `route_id`, `days_ahead`, `has_conflicts`, `bookings_count`, `source` (`route`, `past` pour « Reprogrammer », D-038) | H3 |
| `plan_checklist_item_done` | `route_id`, `kind` (`booking`, `tip`), `provider` (réservation seulement) | « À préparer », D-117 |
| `plan_changed` | `route_id`, `days_moved` | « Modifier la sortie », D-038 |
| `plan_cancelled` / `plan_restored` | `route_id`, `days_ahead` | « Annuler la sortie » et « Rétablir », D-038 |
| `plan_missed` | `route_id` | serveur, job de 4:00 du lendemain, D-038 |
| `booking_link_opened` | `route_id`, `step_id`, `provider`, `context` (`route`, `plan`, `go`) | monétisation |
| `go_started` | `route_id`, `was_planned` | H3 |
| `maps_opened` | `route_id`, `mode` (`full`, `next_step`) | |
| `go_arrived` | `route_id`, `step_index`, `suggested` (pastille « Vous semblez être sur place » affichée) | D-029 |
| `go_step_done` | `route_id`, `step_index` | |
| `go_stopped` | `route_id`, `steps_done_ratio` | « Arrêter le parcours », D-029 |
| `go_step_skipped` | `route_id`, `step_index`, `reason` (`signaled`, `late`, `user`) | « Passer cette étape », D-033 ; `signaled` et `late` depuis l'alerte d'étape, `user` depuis le lien du bas du contenu de l'étape (D-103) |
| `go_completed` | `route_id`, `duration_actual_min`, `steps_done_ratio`, `closed_by` (`user`, `auto`) | H3 ; `duration_actual_min` : du lancement (`started_at`) à la fin (D-120) |
| `route_rated` | `route_id`, `rating`, `has_comment`, `source` (`go_end`, `past`) | qualité ; note facultative depuis D-029 |
| `creator_profile_opened` | `creator_id`, `source` (dont `link` : profil ouvert par son adresse partagée, D-117) | communauté |
| `profile_shared` | `creator_id`, `own` | communauté ; `own` vrai depuis mon profil (E-09), D-117 |
| `certified_info_opened` | `creator_id`, `own` | communauté |
| `profile_updated` | `fields[]` (`photo`, `bio`, `neighborhood`, `anecdotes`, `featured` ; le prénom n'est pas un champ : un changement de prénom seul n'émet rien ; D-119, [#425](https://github.com/Inprogress-Agency/widoo-app/issues/425)) | communauté |
| `paywall_shown` | `reason` (`premium_route`, `premium_card`), `source` (`route`, `profile`, `profile_edit`, `settings`, `planned`) ; aucun paywall ne s'ouvre depuis la création (D-094) | H6 |
| `paywall_dismissed` / `purchase_started` / `purchase_completed` | `plan` (`monthly`, `annual`, `pass_7d`, `route_unlock`), `route_id` (avec `route_unlock` seulement), `trial` (abonnement avec droit à l'essai de 7 jours, D-040 ; faux pour le pass et le déblocage, D-115) | H6 |
| `purchase_failed` / `purchase_pending` | `plan`, `route_id` et `trial`, comme ci-dessus ; `purchase_failed` : `reason` (erreur du store, hors annulation par l'utilisateur, D-045) | H6 |
| `purchase_restored` | `found` (booléen, D-045) ; `plan` seulement si `found` (`monthly`, `annual` ou `pass_7d`) : un déblocage à l'unité ne passe pas par la restauration du store (D-073, D-115) | H6 |
| `reminder_received` / `reminder_tapped` | | |

### Création et qualité
| Événement | Propriétés | Hypothèse |
|---|---|---|
| `create_started` | | H4 |
| `create_step_added` | `place_source` (`existing`, `new`) | H4 |
| `create_coherence_warning` | `codes[]` | H4 |
| `create_saved_private` / `create_submitted` | `steps_count`, `warnings_count` | H4 |
| `moderation_decision` (serveur) | `decision`, `reason_code`, `hours_in_queue` | H4 |
| `place_confirmed` / `place_reported` | `reason`, `context` (`go` ou `end`, plus de confirmation depuis la fiche, D-056) | H5 |
| `route_reported` | `route_id`, `reason`, `step_index` | D-056 |
| `place_flagged` (serveur) | `place_id`, `routes_affected` | H5 |

### Site (événements serveur, sans cookie)
Envoyés par le serveur du site, sans cookie ni identifiant persistant ([Site-Web › Stack](Site-Web#stack), décision d'Ilan du 2026-09-28) ; D-120, D-122, [#576](https://github.com/Inprogress-Agency/widoo-app/issues/576).

| Événement | Propriétés | Hypothèse |
|---|---|---|
| `partner_page_opened` | `partner` (le slug du partenaire, sans préfixe ; la source `src` des autres événements garde `b2b-<slug>`, D-122) | ouverture de la page d'un partenaire (`/p/:slug`, [Site-Web](Site-Web#page-dun-partenaire-pslug)) |
| `shared_route_opened` | `route_id`, `src` (facultatif : source de la visite quand le lien en porte une, `b2b-<slug>` pour un partenaire) | ouverture d'un parcours partagé (`/r/:id`), comptée sans cookie comme le veut [Site-Web › Stack](Site-Web#stack), ligne Mesure (D-122) |
| `store_link_opened` | `src`, `platform` | passage vers l'App Store ou Google Play ; `src` = source de la visite (`b2b-<slug>` pour un partenaire) |

## KPI du MVP

- Activation : part des sessions avec au moins une `route_opened` ; objectif 60 %.
- Pertinence : taux de `filters_no_results` sous 10 % ; médiane de fiches ouvertes avant une action sous 3.
- Conversion : `route_planned` ou `go_started` par `route_opened` ; objectif 8 %.
- Rétention : utilisateurs revenant à J+7 et J+30 après une première programmation.
- Contenu : parcours soumis par semaine hors équipe, taux d'acceptation, délai de modération.
- Fraîcheur : part des lieux `verified` parmi ceux utilisés par des parcours publiés ; objectif 80 %.
- Notation : part des Go terminés qui donnent une note ; objectif 60 %.
- Freemium : part des utilisateurs actifs qui rencontrent un parcours Premium dans le mois, conversion paywall → achat par raison, churn mensuel.

## Tableaux PostHog à créer

Funnel découverte (ouverture → zone → fiche → action), funnel création (démarré → étape → soumis → publié), usage des filtres par valeur, lieux signalés par semaine, Partenaires B2B, par source `b2b-*` (ouvertures de la page, lues par `partner`, le slug sans préfixe, D-122 ; passages vers les stores, installations attribuées ; lien depuis la fiche A-10, D-120).
