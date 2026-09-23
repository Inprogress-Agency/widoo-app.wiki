# Compte et monétisation

> **Statut :** 🟡 Brouillon · **Màj :** 2026-09-23 · **Tickets :** —

## Principe

Consultation intégrale sans compte. Le compte est le prix de l'engagement, jamais celui de la découverte : aucune barrière avant la fiche parcours ; le compte est demandé au premier favori, à la première programmation, à la première création ou au premier signalement, et l'action reprend après la connexion (PU-02 dans [Personas-et-Parcours-Utilisateurs](Personas-et-Parcours-Utilisateurs)). Le freemium est dans le MVP (décision d'Ilan, 21 septembre 2026) sur le modèle « consulter libre, agir limité » : la découverte n'est jamais bloquée, ce sont les actions répétées qui le sont.

## Anonyme vs compte

| Fonction | Sans compte | Avec compte |
|---|---|---|
| Carte, recherche, filtres, météo | oui | oui |
| Fiche parcours complète, timeline, étapes | oui | oui |
| Partager un parcours (lien) | oui | oui |
| Ouvrir dans Google Maps depuis la fiche | oui (sans suivi) | oui |
| Favoris | — | 10 en gratuit, illimité en Premium |
| Programmer, notifications | — | 3 par mois calendaire en gratuit, illimité en Premium |
| Go avec suivi, notation, historique | — | oui |
| Parcours signature (`access = premium`) | consultation | Programmer et Go en Premium |
| Créer un parcours | — | oui |
| Confirmer ou signaler un lieu | — | oui |
| Profil public de créateur | consultation | oui |

Un identifiant anonyme d'appareil sert à l'analytics et aux recherches récentes locales ; il est rattaché au compte à la connexion.

## Authentification

- Apple (obligatoire sur iOS dès qu'une connexion tierce est proposée), Google, e-mail avec lien magique.
- Firebase Authentication comme fournisseur d'identité ; l'API vérifie le jeton Firebase et gère ses propres utilisateurs en base (id interne, rôle, plan).
- Rôles : `user`, `editor` (équipe Widoo, publie sans modération), `moderator`, `admin`.
- Suppression de compte depuis l'app (exigence des stores) : anonymisation des parcours publiés (auteur « Membre Widoo ») ou suppression si l'utilisateur le demande, suppression des favoris, programmations, signaux.

## Modèle économique

Les champs de monétisation (`users.plan`, `routes.access`, `steps.booking_provider`, `routes.sponsored`) existent dès le premier schéma, pour éviter une migration le jour où ils servent.

### Freemium (MVP)

| | Gratuit | Premium |
|---|---|---|
| Catalogue, fiches, recherche, filtres | tout | tout |
| Favoris | 10 | illimité |
| Programmations | 3 par mois calendaire | illimité |
| Parcours signature Widoo | consultables, non programmables | programmables |
| Création, vérification, notation | oui | oui |

- Abonnement mensuel et annuel par achat intégré (Apple et Google l'imposent pour du contenu numérique). Gestion via RevenueCat pour ne pas réimplémenter les reçus, les renouvellements et la restauration ; l'API reçoit les webhooks RevenueCat et met à jour `users.plan` et `plan_expires_at`.
- Prix décidés (21 septembre 2026) : 4,99 € par mois, 29,99 € par an. Le prix n'est jamais en dur dans l'app, il vient du store.
- L'écran Premium (E-17) n'apparaît qu'au moment où une limite est atteinte, avec la raison. Aucune relance push au MVP.
- Compteurs : `users.monthly_plans_count` réinitialisé le 1er du mois (ou calculé à la volée sur `planned_routes`), favoris comptés en base. Les limites sont dans `settings`.
- Un utilisateur qui repasse en gratuit garde ses favoris existants au-delà de 10 mais ne peut plus en ajouter.
- Parcours signature : `routes.access = premium`, créés par l'équipe uniquement, badge « Signature » sur les cards ; objectif 5 à 10 au lancement.

### Préparé, non activé

- `steps.booking_url` et `steps.booking_provider` (`restaurant`, `ticketing`, `activity`, `other`) : lien externe simple au MVP, remplaçable par un lien affilié sans changement de schéma.
- `routes.sponsored` booléen, `false` partout, prévu pour la mise en avant partenaire avec mention obligatoire.
- Événements analytics `booking_link_opened` avec le fournisseur, pour mesurer le potentiel d'affiliation avant de la négocier.

### Pistes après validation du MVP

- **Premium élargi** : mode Surprise, personnalisation, badges exclusifs, selon les données d'usage.
- **Affiliation** : restaurants (TheFork), billetterie (musées, expositions), activités. Cohérente avec la programmation.
- **Partenariats** : offices de tourisme, villes, hôtels, lieux culturels ; parcours co-créés et marqués.
- **Mise en avant sponsorisée** : parcours ou lieux partenaires, toujours signalés comme tels pour préserver la confiance.

### Ce qui est exclu
Publicité display, vente de données, limitation du nombre de parcours consultables ou de fiches ouvertes en gratuit : la consultation reste illimitée pour garder une mesure propre de l'intérêt du produit.

## Profil public et communauté

- Profil public de créateur (E-16) dès le MVP : avatar, prénom, membre depuis, parcours publiés, note moyenne. Accessible depuis toute fiche et depuis son propre profil. Pas de contact, pas d'abonnement, pas de messagerie.
- Un utilisateur peut rendre son profil non public (`users.is_public = false`) : ses parcours affichent alors « Membre Widoo » sans lien.
- Après le MVP : badges (premier parcours publié, 10 vérifications, parcours 100 fois programmé), abonnement à un créateur, fil d'activité. Le modèle prévoit une table `badges` et `user_badges` sans les implémenter.
