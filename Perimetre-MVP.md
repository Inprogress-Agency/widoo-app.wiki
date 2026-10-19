# Périmètre du MVP

> **Statut :** 🟡 Brouillon · **Màj :** 2026-10-16 · **Tickets :** —

Objectif du MVP : trouver rapidement un parcours pertinent, comprendre immédiatement comment le réaliser, et permettre à la communauté de créer et de vérifier des parcours à Paris.

## Décisions de cadrage (21 septembre 2026)

| Sujet | Décision |
|---|---|
| Ville | Création de parcours ouverte partout : la ville est déduite de la position (décision d'Ilan du 2026-10-09, D-085, [#340](https://github.com/Inprogress-Agency/widoo-app/issues/340)) ; marketing et parcours de l'équipe concentrés sur Paris pendant le test de 3 à 6 mois, puis d'autres villes |
| Création de parcours | Dans le MVP, via l'app mobile, par les utilisateurs et par l'équipe Widoo. Création libre, publication publique soumise à modération |
| Cohérence des parcours | Calculée par l'app (distances, temps, durée, budget), pas saisie par le créateur |
| Suivi d'itinéraire | Pas de GPS maison : Widoo met en avant des lieux et compose des moments cohérents, il ne développe pas de guidage. Pendant le parcours en cours, « Itinéraire » ouvre Google Maps jusqu'à l'étape suivante, dans le mode du trajet, étape par étape ; aucun lien pour tout le parcours (D-032, D-052, voir [Orchestration](Orchestration)) |
| Vérification communautaire | Dès le MVP, à la Waze : confirmation et signalement par les utilisateurs, date de dernière vérification par lieu |
| Météo | Suggestions contextuelles pluie / beau temps sur l'accueil, via une API météo |
| Consultation | Sans compte. Le compte est exigé au premier favori, à la première programmation, à la première création ou au premier signalement |
| Analytics | Branché dès le premier jour |
| Back-office | Dashboard admin web : modération, gestion des lieux et des parcours, signalements. Moins urgent, cadré dans le MVP mais livré en dernier jalon avant lancement |
| Monétisation | Freemium dès le MVP, recentré le 24 septembre 2026 (D-023) : tout est gratuit et sans limite, favoris et programmations compris, sauf les parcours Premium et la création au-delà du premier parcours ; Premium ouvre les parcours Premium (Widoo ou utilisateurs ; Signature = parcours de l'équipe Widoo, gratuits ou Premium, D-014). Affiliation préparée dans le schéma, non activée |
| Accueil | Carte plein écran, résultats dans une bottom sheet organisée en sections, chacune avec « Voir tout » vers sa liste complète (E-01, E-04) ; pas de vue liste séparée ni de bascule carte / liste (révisé le 2026-09-22, entrée D-003 du [Design-Changelog](Design-Changelog)). Ordre par un algorithme de recommandation autour de l'utilisateur, simple et explicable (voir [Filtres-et-Recherche](Filtres-et-Recherche#recommandation--autour-de-moi-)) |
| Notation | Note sur 5 et commentaire facultatif à la fin d'un parcours réalisé ; moyenne affichée et utilisée par la recommandation |
| Vérification | À chaque étape pendant le Go, après « J'y suis », puis récapitulatif en fin de parcours pour les étapes non renseignées |
| Profil public | Page de créateur légère (avatar, prénom, parcours publiés, note moyenne) accessible depuis toute fiche ; badges et communauté après le MVP |
| Base de données | PostgreSQL + PostGIS (voir [Architecture-Technique](Architecture-Technique)) |

## Dans le MVP

### Découverte
- Accueil carte (E-01) : marqueurs de parcours et bottom sheet à trois crans, organisée en sections (À proximité, Parfait sous ce soleil, Les Signature Widoo…), chacune avec un carrousel de cards ordonnées par la recommandation et un lien « Voir tout » vers la liste complète de la section, triable (E-04). Pas de vue liste séparée.
- Algorithme de recommandation « autour de moi » : score explicable (distance, filtres, note, vérification, fraîcheur, diversité), sans apprentissage au MVP.
- Barre de recherche géographique (adresse, quartier, ville).
- Bouton « Rechercher dans cette zone » après déplacement manuel de la carte.
- Chips de filtres rapides et panneau de filtres complet, critères combinables, partagés par la carte, la sheet et les listes « Voir tout ».
- Suggestion météo du jour sur l'accueil.
- Cards de résultat : thème, ambiance, durée, budget, distance, note, photo.

### Fiche parcours
- En-tête : photos, titre, description courte, ambiance, infos essentielles.
- Détails : durée totale, budget estimé, distance, temps de marche, effort, transport conseillé, nombre d'étapes, contraintes, météo adaptée, réservations nécessaires.
- Liste des étapes : quoi, où, combien de temps, coût, transition vers l'étape suivante, réservation nécessaire.
- Timeline suggérée à partir d'une heure de départ.
- Actions : Favori, Programmer, Go, Partager (lien), Signaler.

### Programmer et partir
- Programmer : choisir date et heure de départ ; Widoo affiche la checklist des réservations et billets (liens externes).
- Go : page du parcours en cours (E-07) ; Google Maps vers l'étape suivante, dans le mode du trajet, étape par étape (D-032, D-052) ; arrivée par « J'y suis », vérification du lieu à chaque étape ; parcours « en cours » puis « réalisé ».
- Fin de parcours : note sur 5, commentaire facultatif, récapitulatif des vérifications manquantes.

### Espace personnel
- Onglet Parcours : « À venir », « Favoris », « Passés », « Créés » ; une sortie programmée a sa page « Votre sortie » (date, préparation, programme, « C'est parti ») (D-035).
- Onglet Profil : mon profil tel que les autres le voient (photo, prénom, bio, quartier facultatif, chiffres, à la une, anecdotes, tous mes parcours) avec « Modifier le profil » ; réglages sur une page secondaire (compte, préférences, informations, déconnexion, suppression du compte) ; encart Premium pour un compte gratuit. Espace perso avec statistiques après le MVP.
- Profil public de créateur : la même page sans « Modifier le profil », accessible depuis toute fiche et toute card ; badge Créateur certifié (critères automatiques recalculés chaque nuit, attribution ou retrait par l'équipe).

### Freemium
- Gratuit : tout, sans limite (catalogue, favoris, programmations, Go, vérification, notation), hors parcours Premium ; création de parcours sans limite (révision du 2026-09-28).
- Premium, par achat intégré : accès aux parcours Premium, en abonnement (mensuel, annuel), en pass 7 jours sans renouvellement ou par déblocage d'un parcours à l'unité (révision du 2026-09-28).
- Écran de présentation Premium depuis un parcours Premium, depuis « Créer un parcours » quand le premier est déjà créé, ou depuis l'encart Widoo Premium ; rien n'est bloqué avant.

### Création et modération
- Éditeur mobile : titre, description, photos, ambiance, public, étapes (recherche d'un lieu ou création d'un lieu), durée par étape, budget par étape.
- Calcul automatique de la cohérence avec avertissements bloquants ou non.
- Statuts : brouillon → privé (utilisable par son auteur) → en attente de modération → publié / refusé.
- Admin web : modération, signalements et avis, lieux et parcours, utilisateurs, brouillons IA, traductions, affiliation, partenaires B2B, réglages, journal, support ([Admin-Web](Admin-Web), D-085).

### Vérification communautaire
- Pendant le Go, à chaque étape, après « J'y suis » : « Tout allait bien ici ? » avec confirmation en un tap ou signalement (fermé, horaires faux, adresse fausse, autre) ; récapitulatif en fin de parcours.
- Sur toute fiche, bloc de vérification par étape pour confirmer ou signaler hors parcours.
- Date de dernière vérification affichée ; alerte sur la fiche parcours si un lieu a un signalement non traité.

### Compte
- Connexion Apple, Google, e-mail (lien magique ou mot de passe).
- Consultation intégrale sans compte.

### Transverse
- Analytics produit, crash reporting, notifications push (rappel de parcours programmé).
- Français et anglais (décision d'Ilan du 2026-09-28, D-062) : interface, notifications et e-mails ; langue du téléphone par défaut, choix dans Réglages › Langue (E-19) ; les parcours sont traduits automatiquement à la publication et à chaque modification (décision d'Ilan du 2026-09-28), avec la mention « Traduit automatiquement » et « Voir l'original » ; la langue d'origine reste celle du créateur.
- iOS et Android.

## Hors MVP

- Navigation GPS intégrée, guidage tour par tour.
- Réservation ou paiement dans l'app, affiliation active.
- Mode Surprise, génération automatique de parcours.
- Personnalisation par apprentissage.
- Communauté avancée : badges, abonnement à un créateur, fil d'activité, favoris publics, réponses aux commentaires.
- Contenus sponsorisés, affiliation active.
- Autres villes que Paris (le modèle le permet, l'offre non).
- Import automatique de lieux depuis Google Places à grande échelle (une recherche manuelle assistée à la création reste dans le MVP).
- Mode hors ligne.
- Piste audio du créateur sur les étapes, section « Écouter » de E-07 : la colonne est prévue dans le modèle de données, sans écran ni lecteur (décision d'Ilan, D-029).

## Hypothèses à valider avec le MVP

1. Les utilisateurs cherchent des parcours plutôt que des lieux : taux d'ouverture de fiche depuis la carte, temps passé sur la fiche.
2. Les filtres produisent des résultats jugés pertinents : taux de recherche sans résultat, nombre de filtres appliqués avant ouverture d'une fiche.
3. Les utilisateurs passent à l'action : taux de programmation et de Go par fiche ouverte.
4. La communauté produit du contenu de qualité : parcours soumis, taux d'acceptation, parcours publiés hors équipe Widoo.
5. La vérification communautaire fonctionne : confirmations et signalements par lieu, délai de traitement.
6. Le freemium convertit sans casser l'usage : part des utilisateurs qui rencontrent un parcours Premium, taux de conversion Premium, abandon après affichage du paywall.

Voir [Analytics](Analytics) pour les événements correspondants.

## Contenu de lancement

30 à 50 parcours à Paris créés par l'équipe (au moins 30, décision d'Ilan du 2026-09-28 ; une génération assistée par IA de parcours génériques, relus et vérifiés par l'équipe avant publication, est envisagée), couvrant les combinaisons principales (couple, famille, amis, solo ; gratuit à premium ; 2 h, demi-journée, journée ; intérieur, extérieur ; pluie, soleil ; culture, food, insolite, romantique). Chaque parcours de lancement est créé via l'éditeur mobile, ce qui en fait aussi le test du parcours de création.
