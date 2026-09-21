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
