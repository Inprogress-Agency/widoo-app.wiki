# Orchestration

> **Statut :** 🟡 Brouillon · **Màj :** 2026-09-21 · **Tickets :** —

L'orchestration est le moteur qui rend un parcours cohérent sans effort du créateur ni de l'utilisateur. Elle vit côté API, dans un module isolé (`packages/orchestration`), testable sans base de données. Elle est appelée à la création, à chaque modification d'étape, à la programmation (recalcul avec une date) et périodiquement pour les parcours publiés (horaires et fermetures).

## Entrées

- Liste ordonnée d'étapes, chacune avec un lieu (coordonnées, horaires facultatifs, catégorie, intérieur/extérieur), une durée conseillée, un coût estimé par personne, un indicateur de réservation.
- Mode de transport conseillé du parcours.
- Facultatif : date et heure de départ, nombre de personnes.

## Calculs

### Transitions
Pour chaque paire d'étapes consécutives : distance et durée de trajet selon le mode de transport.

- À pied et vélo : Mapbox Directions (profil `walking` / `cycling`). Réponse mise en cache par paire de coordonnées arrondies à 5 décimales et par profil, sans expiration (les rues bougent peu), invalidée si un lieu est déplacé.
- Métro et voiture : au MVP, estimation par distance à vol d'oiseau avec un coefficient (métro : 1,4 × distance à 20 km/h plus 8 min ; voiture : Mapbox Directions `driving`). Le transport en commun précis est hors MVP.
- Repli en cas d'indisponibilité de l'API : distance à vol d'oiseau × 1,3 à 4,5 km/h, marqué `estimated = true`.

### Agrégats
- Distance totale, temps de trajet total, temps de marche total (transitions à pied uniquement).
- Durée totale = somme des durées d'étapes + somme des transitions.
- Budget par personne = somme des coûts estimés ; budget affiché en fourchette (± 20 %).
- Effort : `easy` si marche < 3 km et dénivelé négligeable ; `moderate` < 7 km ; `intense` au-delà. Le dénivelé n'est pas calculé au MVP.
- Filtres dérivés : `budget`, `duration`, `no_booking`, `indoor` / `outdoor` (voir [Filtres-et-Recherche](Filtres-et-Recherche)).

### Timeline
À partir d'une heure de départ (par défaut : 10 h pour une journée, 14 h pour une demi-journée, maintenant pour Go), chaque étape reçoit une heure d'arrivée et de départ. Pour chaque étape avec horaires connus :

- Arrivée après la fermeture ou avant l'ouverture : conflit `closed_at_arrival`.
- Jour de fermeture : conflit `closed_that_day`.
- Fin d'étape après la fermeture : avertissement `closes_during_step`.
- Sans horaires connus : avertissement discret `hours_unknown`, incitation à vérifier.

## Règles de cohérence

Les règles s'appliquent à l'éditeur (E-12) et à la modération. Une règle bloquante empêche la soumission, pas l'enregistrement en brouillon ou en privé.

| Code | Règle | Niveau |
|---|---|---|
| `min_steps` | Au moins 2 étapes | bloquant |
| `max_steps` | Au plus 10 étapes | bloquant |
| `step_has_place` | Chaque étape a un lieu géolocalisé | bloquant |
| `step_has_duration` | Chaque étape a une durée entre 10 min et 6 h | bloquant |
| `transition_too_long` | Transition > 30 min à pied ou > 45 min autre mode | avertissement, bloquant au-delà du double |
| `total_too_long` | Durée totale > 14 h | bloquant |
| `too_many_transitions` | Temps de trajet > 40 % de la durée totale | avertissement |
| `duplicate_place` | Même lieu deux fois | avertissement |
| `closed_at_arrival` | Horaires incompatibles avec la timeline par défaut | avertissement |
| `unverified_place` | Lieu jamais vérifié ou signalé ouvert | avertissement, visible en modération |
| `missing_photo` | Aucune photo sur le parcours | bloquant pour la publication |
| `missing_description` | Description < 80 caractères | bloquant pour la publication |
| `back_and_forth` | L'ordre des étapes allonge le trajet de plus de 50 % par rapport à un ordre optimisé | avertissement, avec proposition « Réordonner » |

Le score de cohérence affiché en modération est le nombre d'avertissements restants ; il n'est pas montré à l'utilisateur final.

## Ce que voit l'utilisateur final

- Fiche : durée, budget, distance, marche, effort, nombre d'étapes, transport, et pour chaque transition « 8 min à pied · 600 m ».
- Timeline suggérée avec les horaires d'ouverture du jour, avertissement si un lieu est fermé à l'heure prévue.
- Programmation : la même timeline recalculée pour la date choisie, plus la checklist des réservations.
- Go : ordre des étapes et lien Google Maps construit avec les coordonnées des étapes. Google Maps accepte un nombre limité de points de passage dans une URL (à vérifier au moment du ticket, l'ordre de grandeur est une dizaine) ; au-delà, le lien pointe vers l'étape suivante seulement.

## Recalcul périodique

Une tâche planifiée (Cloud Scheduler → endpoint interne) recalcule chaque nuit les parcours publiés dont un lieu a changé (horaires, coordonnées, fermeture) et dépublie ou marque « à corriger » ceux qui violent une règle bloquante, avec notification à l'auteur.

## Hors MVP

Optimisation automatique de l'ordre (le MVP propose seulement un réordonnancement simple par plus proche voisin), transports en commun précis, dénivelé, génération de parcours (mode Surprise), prise en compte de l'affluence.
