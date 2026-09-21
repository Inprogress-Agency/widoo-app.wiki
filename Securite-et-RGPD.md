# Sécurité et RGPD

> **Statut :** 🟡 Brouillon · **Màj :** 2026-09-21 · **Tickets :** —

Cette page fixe les exigences produit. Les niveaux de risque des changements et la routine de revue sont dans `SECURITY.md` du dépôt.

## Actifs et menaces

Actifs : comptes utilisateurs (identité, e-mail, historique de sorties, position implicite), contenu créé (parcours, photos), intégrité des lieux (une fermeture non détectée casse la promesse), disponibilité de la recherche.

Menaces réalistes : vol de compte, contournement des rôles (publier sans modération, éditer le lieu d'un autre), spam de création ou de signalements, injection via textes libres, fuite de secret, abus des API tierces payantes (Mapbox) via l'app, upload de contenu illicite, scraping massif du catalogue.

## Propriétés obligatoires

- Jeton Firebase vérifié à chaque requête authentifiée ; rôle relu en base, jamais déduit du jeton.
- Contrôle d'accès par ressource : un utilisateur n'écrit que ses parcours, lieux et programmations ; les statuts de modération ne sont modifiables que par `moderator` et `admin`.
- Validation Zod de toute entrée ; textes libres nettoyés (longueur, pas de HTML), URL de réservation limitées à `https` et à une liste de domaines connus ou marquées « lien externe non vérifié ».
- Requêtes paramétrées via Drizzle ; aucune concaténation SQL.
- Limitation de débit : recherche 60/min par IP, création de lieu 20/jour par compte, signaux 30/jour par compte, upload 50/jour.
- Clés tierces : Mapbox public token restreint aux bundle ids et aux URL ; Directions et Geocoding passent par l'API avec cache, jamais depuis l'app pour les usages facturables.
- Upload : URL signées, type et taille vérifiés (10 Mo max), redimensionnement serveur qui réencode l'image (supprime les métadonnées EXIF, dont la position GPS).
- Secrets dans Secret Manager ; aucun secret dans Git, dans l'app, dans les logs, dans les prompts d'agents.
- Logs structurés sans donnée personnelle ; identifiant utilisateur opaque uniquement.
- Sauvegardes Cloud SQL quotidiennes, PITR 7 jours, restauration testée avant lancement.
- Dépendances : Dependabot, audit en CI, alerte bloquante sur vulnérabilité critique ou élevée.

## Données personnelles

| Donnée | Finalité | Base légale | Durée |
|---|---|---|---|
| E-mail, prénom, avatar | compte, notifications | contrat | vie du compte + 30 jours |
| Identifiant Firebase | authentification | contrat | idem |
| Favoris, programmations, historique de parcours | service | contrat | idem ; historique purgeable par l'utilisateur |
| Position de l'appareil | centrage de la carte, tri par distance | consentement (permission OS) | jamais stockée côté serveur |
| Jeton push | rappels | consentement | jusqu'à révocation |
| Signaux de vérification | qualité du contenu | intérêt légitime | 24 mois, puis anonymisés |
| Événements analytics | amélioration produit | consentement (bannière au premier lancement, refus possible) | 12 mois, PostHog UE |
| Crash reports | fiabilité | intérêt légitime | 90 jours |

- Aucune position n'est envoyée au serveur : la recherche reçoit une zone de carte, pas la position exacte ; le tri par distance est calculé côté client.
- Photos : l'utilisateur atteste des droits ; pas de reconnaissance faciale ; suppression immédiate à la demande.
- Droits : accès, rectification (profil), effacement (suppression de compte dans l'app), portabilité (export JSON depuis le profil, v1).
- Mineurs : service réservé aux 16 ans et plus (CGU) ; pas de vérification d'âge au MVP.
- Sous-traitants : Google Cloud (UE), Firebase, Mapbox, PostHog (UE), Sentry (UE), Expo. Registre des traitements et politique de confidentialité à rédiger avant la soumission aux stores.

## Modération et contenu

Charte dans [Creation-et-Moderation](Creation-et-Moderation). Signalement d'un parcours pour contenu inapproprié disponible depuis la fiche (motif, traité dans A-02). Journal immuable des actions de modération.

## Avant lancement

Revue de sécurité sur commit figé, test de restauration, politique de confidentialité et CGU publiées, formulaire de contact RGPD, vérification des permissions demandées par l'app (position « quand l'app est utilisée » seulement, notifications, photos).
