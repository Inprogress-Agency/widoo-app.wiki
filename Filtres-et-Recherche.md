# Filtres et recherche

> **Statut :** 🟡 Brouillon · **Màj :** 2026-09-23 · **Tickets :** —

Les filtres sont une mécanique centrale : ils transforment « Je veux faire quelque chose » en « Voilà les parcours réellement adaptés à ma situation ». Ils sont accessibles immédiatement depuis l'accueil (chips) et en version complète (E-03).

## Taxonomie

Les libellés ci-dessous sont des valeurs d'affichage. Les clés techniques (en anglais, `snake_case`) sont la seule chose persistée ; un libellé n'est jamais une clé.

| Groupe | Clé | Valeurs (clé → libellé) | Type |
|---|---|---|---|
| Public | `audiences` | `solo` Solo · `couple` Couple · `family` Famille · `friends` Entre amis · `dog_friendly` Dog friendly · `kids_friendly` Kids friendly | multi-valeurs par parcours |
| Budget par personne | `budget` | `free` Gratuit · `low` Jusqu'à 25 € · `medium` 25 à 70 € · `high` Plus de 70 € | une valeur, dérivée du budget calculé |
| Durée | `duration` | `1_2h` Jusqu'à 2 h 30 · `half_day` 2 h 30 à 5 h · `full_day` 5 à 12 h · `weekend` Plus de 12 h | une valeur, dérivée de la durée calculée |
| Déplacement | `transport` | `walk` À pied · `bike` Vélo · `metro` Métro · `car` Voiture | une valeur principale, valeurs secondaires possibles |
| Ambiance | `moods` | `culture` Culture · `nature` Nature · `shopping` Shopping · `food` Gastronomie · `romantic` Romantique · `unusual` Insolite · `instagrammable` Instagrammable · `relax` Détente · `sport` Sportif | multi-valeurs |
| Conditions | `conditions` | `no_booking` Sans réservation · `wheelchair` Accessible PMR · `indoor` Intérieur · `outdoor` Extérieur · `sunny` Beau temps · `rainy` Jour de pluie | multi-valeurs, certaines dérivées |

Budget et durée s'affichent en montants et en heures (D-010) : « Premium » est réservé à l'abonnement et « Journée » n'est plus employé. Chaque valeur a une icône dans les chips (sauf Budget et Durée), listée dans [Ecrans › E-03](Ecrans#e-03--filtres-complets).

Seuils de dérivation (modifiables en configuration serveur, pas en dur dans l'app) :

- Budget par personne : `free` = 0 € ; `low` ≤ 25 € ; `medium` ≤ 70 € ; `high` > 70 € (clé `high` et non `premium`, pour ne pas confondre ce palier avec les parcours Premium ; décision du 2026-09-23).
- Durée : `1_2h` ≤ 2 h 30 ; `half_day` ≤ 5 h ; `full_day` ≤ 12 h ; `weekend` au-delà.
- `no_booking` : aucune étape avec `booking_required = true`.
- `indoor` / `outdoor` : dérivés de la proportion d'étapes intérieures ; `rainy` implique majorité intérieure ou abritée, `sunny` majorité extérieure. Le créateur peut ajuster.

## Logique de combinaison

- Entre groupes : ET. `couple` ET `rainy` ET `half_day` ET `medium` ET `culture`.
- Dans un groupe multi-valeurs (Public, Ambiance, Conditions) : OU. `culture` OU `food` retourne les parcours ayant l'une ou l'autre.
- Budget et Durée : sélection d'une ou plusieurs valeurs, OU entre elles.
- Le compteur de résultats est recalculé à chaque changement (requête légère `count`), avec un debounce de 300 ms. Sans réponse après 5 s, en erreur ou hors connexion, le bouton du panneau affiche « Voir les parcours » sans nombre et reste utilisable ; hors connexion, les filtres s'appliquent aux résultats en cache (Ecrans › E-03, états, D-011).
- Un filtre appliqué persiste tant que l'app est ouverte ; il est visible dans les chips et sur le badge du bouton filtres.

## Chips rapides de l'accueil

Une seule rangée défilante de chips de 36 px sous la recherche (le bouton filtres est intégré à la pilule de recherche, avec le compteur de filtres actifs) : Gratuit, puis les publics (Couple, Solo, Famille, Entre amis), puis Extérieur (icône banc), puis les ambiances. Quand des filtres sont appliqués depuis E-03, les filtres actifs passent en tête de la rangée ; un tap sur une chip active la retire. La durée se règle dans le panneau de filtres (E-03). La météo n'est plus une chip : elle s'affiche dans la ligne de position de la barre du haut et pilote une section de la sheet (voir « Section météo » ci-dessous, D-004, D-010). L'ordre peut être réorganisé plus tard selon l'usage mesuré (voir [Analytics](Analytics)).

## Section météo

Pas de bandeau ni de filtre appliqué automatiquement (D-004, D-010). La météo du jour à Paris (prévision à l'heure de consultation, ou pour l'après-midi si le matin est passé) s'affiche dans la ligne de position de la barre du haut (icône et température) et pilote une section de la sheet de l'accueil, toujours placée en deuxième, après « À proximité » :

- Pluie ou forte probabilité de pluie : « À l'abri de la pluie · Intérieur · pluie cet après-midi », parcours `rainy` (majorité intérieure ou abritée).
- Beau temps : « Parfait sous ce soleil · Extérieur · 22 °C », parcours `sunny`.
- Sinon, pas de section météo.

La section ne touche ni aux filtres ni au compteur ; son « Voir tout » ouvre la liste de ses parcours (E-04). Source : Open-Meteo (gratuit, sans clé), appelé côté API et mis en cache 30 minutes.

## Recherche par zone

- Les résultats correspondent toujours à la zone affichée (bounding box de la carte), pas à un rayon autour de l'utilisateur.
- Au chargement : zone autour de la position, ou Paris centre. Zoom initial couvrant environ 3 km.
- Déplacement ou zoom manuel : aucun rechargement automatique ; apparition du bouton « Rechercher dans cette zone ». La liste existante reste affichée jusqu'à la nouvelle recherche.
- Zone trop large (dézoom au-delà d'un seuil) : la recherche retourne les parcours en agrégat par quartier (clusters) et la bottom sheet propose « Zoomez pour voir les parcours ».
- Un parcours est rattaché à une zone par le point de départ de sa première étape et par son enveloppe (bounding box des étapes). Il apparaît si son enveloppe intersecte la zone affichée.

## Recherche textuelle

- Priorité aux zones : quartier, arrondissement, station, ville (Mapbox Geocoding, pays FR, langue fr, types limités aux zones et aux stations). Widoo cherche des parcours dans une zone : ni adresse ni point d'intérêt, aucune épingle de lieu sur la carte (D-010).
- Chaque zone proposée affiche son nombre de parcours.
- Zones (`/geocode`) et parcours sont deux requêtes parallèles, affichées indépendamment : si l'une échoue, l'autre groupe s'affiche quand même (D-011). Délai de 5 s avant l'état d'erreur. Hors connexion, aucune requête : seules les recherches récentes et les parcours consultés, stockés sur le téléphone, restent disponibles.
- Secondairement, les parcours dont le titre ou les tags correspondent (recherche `ILIKE` puis `pg_trgm` si besoin de tolérance).
- La sélection d'une zone recentre la carte sur la zone (environ 3 km) et lance la recherche dans la zone ; la zone s'affiche dans la pilule de recherche et entre dans les recherches récentes (stockées sur le téléphone, 10 au plus).

## Recommandation « autour de moi »

Le tri par défaut, dans les carrousels de la bottom sheet (E-01) comme dans les listes « Voir tout » (E-04), est un score de recommandation calculé côté API. Au MVP il est simple, déterministe et explicable ; aucun apprentissage tant qu'il n'y a pas de données d'usage. Il pourra être remplacé par un modèle personnalisé quand il y aura assez d'usage mesuré.

Le score s'applique aux parcours qui passent déjà les filtres (les filtres sont des exigences, pas des préférences). Pour chaque parcours, somme pondérée de composantes normalisées entre 0 et 1 :

| Composante | Poids | Calcul |
|---|---|---|
| Proximité | 0,30 | 1 à 0 entre 0 et 5 km du point de référence (position, sinon centre de la zone) ; distance au point de départ du parcours |
| Qualité | 0,25 | note moyenne bayésienne (moyenne globale comme a priori, 5 avis pour la neutraliser), 0,5 si aucun avis |
| Fiabilité | 0,20 | part des lieux `verified` ; pénalité forte si un lieu est `flagged` |
| Fraîcheur | 0,10 | 1 pour un parcours publié ou recalculé il y a moins de 30 jours, décroissance sur 180 jours |
| Contexte | 0,10 | bonus si les conditions du parcours correspondent à la météo du jour et à l'heure (un rooftop en soirée, un brunch le matin) |
| Officiel | 0,05 | parcours « Par Widoo » |

Après le tri, une passe de diversité : deux parcours consécutifs ne partagent pas la même ambiance principale et le même quartier ; le second est repoussé de trois positions maximum.

Les poids vivent dans `settings`, modifiables sans déploiement. L'API renvoie pour chaque card la raison principale (« À 600 m », « Très bien noté », « Vérifié récemment ») pour l'afficher discrètement, ce qui rend le classement compréhensible.

Autres tris proposés à l'utilisateur : distance, durée croissante, note. Le tri choisi est mémorisé pour la session.
