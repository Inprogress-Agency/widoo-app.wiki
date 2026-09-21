# Écrans

> **Statut :** 🟡 Brouillon · **Màj :** 2026-09-21 · **Tickets :** —

Cette page est le miroir textuel des maquettes réalisées dans Claude Design. Chaque écran porte un identifiant stable (`E-xx` pour le mobile, `A-xx` pour l'admin web) utilisé dans les parcours utilisateurs, les tickets et les noms de routes. Quand une maquette change, cette page change, puis une entrée est ajoutée au [Design-Changelog](Design-Changelog).

Référence visuelle validée : maquette de l'accueil ([design-proto.png](concept/design-proto.png)) — logo, barre de recherche « Qu'est-ce qu'on fait aujourd'hui ? », bouton filtres, chips, carte au style personnalisé avec marqueurs photo et durée, bouton de recentrage, bottom sheet « À proximité · 6 itinéraires · Paris ».

## Navigation

Trois onglets : Accueil, Parcours, Profil. Bouton flottant Créer sur l'accueil. Les fiches et l'éditeur s'ouvrent en modales plein écran au-dessus des onglets (expo-router : groupe `(tabs)` et routes modales).

## Mobile

### E-01 — Accueil
- **Rôle :** écran principal, découverte autour de l'utilisateur. Deux vues, carte et liste, qui partagent la recherche, les filtres et le même jeu de résultats ordonné par la recommandation.
- **Composants communs :** logo, avatar ou bouton connexion, barre de recherche, bouton filtres avec badge du nombre actif, rangée de chips (deux lignes défilantes : public et durée d'abord), bandeau météo contextuel, bascule carte / liste (segment ou bouton flottant, à trancher en maquette ; l'état choisi est mémorisé).
- **Vue carte :** carte Mapbox, marqueurs de parcours (vignette photo + durée), bouton de recentrage, bottom sheet de résultats (E-04).
- **Vue liste :** cards en plein écran (même composant que E-04), en-tête « Autour de toi · N parcours », tri (recommandé, distance, durée, note), défilement infini.
- **États :** chargement initial ; géolocalisation refusée (centrage Paris, tri par pertinence sans distance, bandeau discret) ; aucun résultat (message et suggestion d'élargir) ; carte déplacée (bouton « Rechercher dans cette zone ») ; erreur réseau.
- **Comportement :** un marqueur sélectionné surligne la card correspondante et remonte la bottom sheet au premier cran ; inversement, faire défiler les résultats recentre légèrement la carte sur le marqueur en vue. Passer en vue liste conserve la zone et les filtres.

### E-02 — Recherche géographique
- **Rôle :** trouver une zone (adresse, quartier, arrondissement, ville) ou, secondairement, un parcours par titre.
- **Composants :** champ avec suggestions, section « Autour de moi », historique des recherches récentes (local), résultats géographiques (Mapbox Geocoding, limité à la France) puis parcours correspondants.
- **États :** vide avec suggestions ; saisie ; aucun résultat.

### E-03 — Filtres complets
- **Rôle :** combiner tous les critères. Voir [Filtres-et-Recherche](Filtres-et-Recherche).
- **Composants :** modale bottom sheet plein écran, groupes (Public, Budget, Durée, Déplacement, Ambiance, Conditions), compteur de résultats en direct sur le bouton « Voir N parcours », bouton Réinitialiser.
- **États :** compteur en calcul ; zéro résultat (le bouton indique « Aucun parcours », suggestions de critères à retirer).

### E-04 — Résultats (bottom sheet et card)
- **Rôle :** liste des parcours de la zone affichée, sous la carte ; le même composant de card sert à la vue liste de E-01.
- **Composants :** trois crans (poignée, mi-hauteur, plein), en-tête « À proximité · N parcours · Zone », tri (recommandé, distance, durée, note), cards de résultat.
- **Card de résultat :** photo, chip d'ambiance principale, titre, sous-titre (quartier), ligne d'infos (durée · budget · distance depuis l'utilisateur · nombre d'étapes), note moyenne avec nombre d'avis, badge « Vérifié » ou « À vérifier », badge « Signature » pour les parcours Premium, bouton favori.

### E-05 — Fiche parcours
- **Rôle :** donner envie puis expliquer comment réaliser.
- **Sections :** carrousel photos ; titre, ambiance, public, note moyenne et nombre d'avis, auteur (« Par Widoo » ou avatar et prénom du créateur, appui → E-16), badge de vérification ; description ; bloc d'infos clés (durée, budget, distance, marche, effort, transport, étapes) ; conditions (intérieur/extérieur, météo, PMR, sans réservation) ; carte miniature avec le tracé ; timeline des étapes avec heures suggérées ; détail de chaque étape (photo, nom du lieu, catégorie, durée, coût, horaires du jour, réservation nécessaire avec lien, note de transition « 8 min à pied ») ; bloc de vérification par étape ; barre d'actions collée en bas (Favori, Programmer, Go).
- **États :** parcours avec alerte de lieu signalé ; parcours privé consulté via lien ; parcours dépublié (message) ; parcours signature consulté en gratuit (fiche complète visible, Programmer et Go ouvrent E-17).
- **Avis :** en bas de fiche, les derniers commentaires (prénom, note, date, texte), sans réponse ni fil.

### E-06 — Programmer
- **Rôle :** fixer une date et préparer la sortie.
- **Composants :** sélecteur de date et d'heure de départ, timeline recalculée, avertissements (lieu fermé à cette heure, jour de fermeture), checklist de préparation (réservations avec liens, billets, conseils), bouton Confirmer.
- **États :** timeline valide ; conflits d'horaires ; sans compte (feuille de connexion).

### E-07 — Journée en cours (Go)
- **Rôle :** récapitulatif exécutable.
- **Composants :** heure de départ, liste des étapes avec cases à cocher et heure prévue, étape en cours mise en avant, bouton « Ouvrir dans Google Maps » (itinéraire complet ou étape suivante), lien de réservation de l'étape courante, bouton Terminer.
- **Vérification par étape :** cocher une étape affiche en ligne « Tout allait bien ici ? » avec Oui (un tap, se replie) ou Signaler (motif, commentaire facultatif). Peut être ignoré ; l'étape reste cochée.
- **États :** en cours ; dernière étape cochée → E-15.

### E-15 — Fin de parcours
- **Rôle :** clore la sortie, collecter la note et les vérifications manquantes.
- **Composants :** récapitulatif (durée réelle, étapes faites), note sur 5 (obligatoire pour valider, modifiable ensuite depuis Passés), commentaire facultatif (280 caractères), liste des étapes non vérifiées avec Oui / Signaler par ligne, note personnelle privée, bouton Terminer.
- **États :** parcours partiellement réalisé (étapes non cochées listées, note possible quand même) ; sans réseau (mise en file d'attente et envoi différé).

### E-16 — Profil public de créateur
- **Rôle :** voir qui a créé un parcours et ce qu'il a publié.
- **Composants :** avatar, prénom, membre depuis, nombre de parcours publiés, note moyenne de ses parcours, liste de ses parcours publiés (cards E-04). Aucun bouton de contact ni d'abonnement au MVP.
- **États :** créateur anonymisé (compte supprimé) : page non accessible, prénom « Membre Widoo » non cliquable.

### E-17 — Premium
- **Rôle :** présenter l'abonnement au moment où une limite est atteinte.
- **Composants :** feuille en overlay ; raison contextuelle (« Tu as programmé 3 sorties ce mois-ci »), avantages (illimité, parcours signature), prix mensuel et annuel (achat intégré Apple / Google), bouton d'achat, restaurer les achats, liens légaux.
- **États :** achat en cours ; réussi (retour au contexte et exécution de l'action) ; échec ; déjà abonné (ne s'affiche jamais).

### E-08 — Mes parcours
- **Rôle :** espace personnel.
- **Composants :** segments À venir / Enregistrés / Passés / Créés ; cards enrichies (date programmée ; ma note et note personnelle pour les passés, modifiables ; statut de publication pour les créés).
- **États :** vide par segment avec incitation ; sans compte (explication et connexion).

### E-09 — Profil et réglages
- **Composants :** avatar, prénom, e-mail ; compteurs (parcours réalisés, créés, publiés) ; lien « Voir mon profil public » (E-16) ; bloc abonnement (gratuit avec compteurs du mois, ou Premium avec date de renouvellement, gérer via le store) ; préférences de notifications, langue, liens légaux, suppression de compte, déconnexion, version.
- **À venir (hors MVP) :** badges, niveau de contributeur.

### E-10 — Connexion
- **Composants :** feuille en overlay ; Apple, Google, e-mail ; rappel de l'action en attente (« Connecte-toi pour enregistrer ce parcours ») ; CGU.
- **États :** première connexion (prénom) ; erreur ; e-mail envoyé.

### E-11 — Éditeur de parcours (informations)
- **Composants :** titre, description, photos (jusqu'à 6), ambiances (multi), publics (multi), conditions, transport conseillé, budget indicatif si non calculable ; barre de progression des étapes de création ; enregistrement automatique du brouillon.

### E-12 — Éditeur de parcours (étapes)
- **Composants :** liste réordonnable des étapes ; par étape : lieu, durée, coût, note de transition ; entre deux étapes : distance et temps de marche calculés ; en bas : durée totale, budget, distance, avertissements de cohérence ; boutons Ajouter une étape, Aperçu, Enregistrer en privé, Soumettre.
- **États :** cohérence OK ; avertissements non bloquants ; erreurs bloquantes (voir [Orchestration](Orchestration)).

### E-13 — Recherche ou création d'un lieu
- **Composants :** recherche dans la base Widoo (nom, catégorie, distance) ; « Créer ce lieu » ; formulaire : nom, adresse avec géocodage et épingle ajustable, catégorie, horaires (facultatif, par jour), site ou lien de réservation, gamme de prix, photo.
- **États :** lieu existant proche détecté (proposition de fusion).

### E-14 — Aperçu du parcours créé
- Fiche identique à E-05 en lecture, avec bandeau « Aperçu ».

## Admin web

### A-01 — Connexion admin
Connexion Google restreinte aux comptes ayant le rôle admin ou modérateur.

### A-02 — File de modération
Tableau des parcours en attente : titre, auteur, date, nombre d'étapes, score de cohérence, lieux non vérifiés, aperçu. Détail : fiche complète, carte, actions Publier, Demander des modifications, Refuser avec motif.

### A-03 — Signalements
Liste groupée par lieu : nombre de signalements, motifs, parcours concernés, historique des confirmations. Actions : marquer vérifié, corriger le lieu, fermer le lieu, rejeter.

### A-04 — Lieux et parcours
Recherche et édition de tout lieu ou parcours ; dépublication ; réassignation d'un parcours à l'équipe Widoo ; import CSV de lieux (équipe uniquement).

### A-05 — Tableau de bord
Compteurs : parcours publiés, en attente, signalements ouverts, utilisateurs inscrits, parcours programmés cette semaine. Les analyses détaillées restent dans l'outil d'analytics.
