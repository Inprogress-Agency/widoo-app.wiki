# Design-Changelog

Journal des évolutions de spécification. Chaque entrée porte un identifiant monotone jamais réutilisé. Le mode MANAGER lit ce journal pour créer les tickets et annote les entrées traitées (`→ #N`).

### D-001 — 2026-09-21
- **Pages :** toutes (création du wiki)
- **Quoi :** cahier des charges initial du MVP, à partir du document « WIDOO — Concept, Vision & UX Produit » ([PDF](concept/WIDOO%20Concept%20%26%20Vision.pdf), [Markdown](concept/WIDOO-Concept-Vision.md)) et des décisions de cadrage du 21 septembre 2026 : Postgres/PostGIS, création de parcours dans le MVP avec modération, vérification communautaire, Go via Google Maps, météo contextuelle, consultation sans compte, analytics dès le premier jour, admin web en v0.6.
- **Impact tickets :** bootstrap complet du backlog, jalons v0.1 à v1.0 ; tickets `status:ready` pour v0.1 et v0.2, le reste en backlog jusqu'à validation des maquettes.
- **Répond à :** —

### D-002 — 2026-09-21
- **Pages :** Perimetre-MVP, Ecrans, Filtres-et-Recherche, Compte-et-Monetisation, Creation-et-Moderation, Modele-de-Donnees, API, Analytics, Personas-et-Parcours-Utilisateurs, Roadmap, Direction-Artistique
- **Quoi :** accueil en deux vues (carte et liste) avec algorithme de recommandation explicable ; notation des parcours en fin de sortie (E-15) et avis sur la fiche ; vérification des lieux à chaque étape du Go ; profil public de créateur (E-16) ; freemium dès le MVP sur le modèle « consulter libre, agir limité » avec RevenueCat et écran Premium (E-17) ; charte graphique (palette secondaire, Baloo 2 + Poppins, flat arrondi, exigences d'accessibilité) ; roadmap réorganisée en jalons → epics → tickets.
- **Impact tickets :** 11 epics créés ; tickets #47 à #52 ajoutés (vue liste, recommandation, notation, profil public, quotas, RevenueCat) ; #10, #13, #27, #35 amendés.
- **Répond à :** —

### D-003 — 2026-09-22
- **Pages :** Ecrans (E-01 validé, E-04 à réaligner), Direction-Artistique (à mettre à jour), Filtres-et-Recherche (chips en une rangée)
- **Quoi :** accueil E-01 validé sur maquette ([vue carte](design/E-01/2026-09-22-vue-carte.png), [sheet remontée](design/E-01/2026-09-22-sheet-sections.png), [card](design/composants/2026-09-22-card-parcours.png)). Plus de logo ni de wordmark dans l'interface ; barre du haut avatar + salutation + position + notifications ; recherche avec bouton filtres intégré ; une seule rangée de chips, météo en chip (plus de bandeau) ; carte bord à bord avec tracé du parcours sélectionné ; suppression de la vue liste et de la bascule carte / liste : la bottom sheet remontée est organisée en sections (titre, sous-titre, « Voir tout », carrousel), « Voir tout » ouvrant la liste complète d'une section ; nouvelle card de parcours photo en tête (budget en chiffre clé, durée et distance en tags, Vérifié et Signature sur la photo, hauteur fixe) ; barre d'onglets blanche flottante avec une légère ombre (seule exception au « sans ombre »). Direction artistique : police unique Plus Jakarta Sans (800 titres et chiffres, 500/400 texte ; Baloo 2 et Poppins abandonnées) ; fond blanc pur ; gris chaud #F6F5F1 (cards, disques, bascules) ; encre #14171F réservée à la chip active et à l'onglet actif ; bleu #4E74C8 pour marqueur sélectionné, tracé, compteur de filtres et « Voir tout » ; bleu #5A7FCF sur l'icône de l'onglet actif ; corail #F2592A favori ; jaune #F5B301 étoiles et soleil ; pastilles douces Vérifié #E3F3EC / #1F6B52 et Signature #FFE4D9 / #A63D12 ; chips d'ambiance teintées (prune, vert, corail) ; rayons 18 cards, 12 photos, 999 pilules ; muted #5F6B80.
- **Impact tickets :** #69 (E-01/E-04) : E-01 validée, E-04 à réaligner sur les sections et « Voir tout » (le tri se déplace dans « Voir tout ») ; #62 (vue liste et bascule carte / liste) à requalifier en liste « Voir tout » d'une section ; tickets dev de l'accueil déblocables ; ticket à créer pour la mise à jour de Direction-Artistique et du design system (tokens et police) → #81.
- **Répond à :** —
