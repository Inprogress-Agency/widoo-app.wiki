# Sécurité et RGPD

> **Statut :** 🟡 Brouillon · **Màj :** 2026-11-03 · **Tickets :** #265 #306 #393 #397 #408 #426 #446 #450 #454 #456 #466 #492 #518 #531 #618

Cette page fixe les exigences produit. Les consignes de travail qui en découlent (niveaux de risque des changements, revue OWASP du diff, interventions en production) sont dans `CLAUDE.md` du dépôt ; `SECURITY.md` ne porte que la procédure de signalement d'une vulnérabilité.

## Actifs et menaces

Widoo est une application grand public avec des comptes, du contenu créé par la communauté et des données de sortie.

Actifs : la base, dont les comptes utilisateurs (identité, e-mail, favoris, programmations, historique de sorties, position implicite) ; le contenu créé et les médias (parcours, photos) ; l'intégrité du catalogue de lieux (une fermeture non détectée casse la promesse) ; la disponibilité de la recherche ; les clés des services tiers facturables.

Sont non fiables : les entrées de l'app, les URL, les fichiers envoyés et les textes libres.

Menaces réalistes : vol de compte, contournement des rôles (publier sans modération, éditer le lieu d'un autre), spam de création ou de signalements, injection via textes libres, fuite de secret, abus des API tierces payantes (Mapbox) ou de l'envoi d'e-mails (Brevo : quota, boîtes de tiers inondées) via l'app, upload de contenu illicite, scraping massif du catalogue.

## Propriétés obligatoires

- Jeton Firebase vérifié à chaque requête authentifiée ; rôle relu en base, jamais déduit du jeton.
- Contrôle d'accès par ressource : un utilisateur n'écrit que ses parcours, lieux et programmations ; les statuts de modération ne sont modifiables que par `moderator` et `admin`.
- Validation Zod de toute entrée et de toute sortie de l'API, refus par défaut en cas d'échec ; textes libres nettoyés (longueur, pas de HTML), URL de réservation limitées à `https` et à une liste de domaines connus ou marquées « lien externe non vérifié ».
- Requêtes paramétrées via Drizzle ; aucune concaténation SQL.
- Limitation de débit : recherche 60/min par IP, fiche d'un parcours (`GET /routes/:id`, des requêtes Mapbox à chaque ouverture) 60/min par IP (D-093), création de lieu 20/jour par compte, signaux 30/jour par compte, upload 50/jour, lien de connexion un envoi par adresse toutes les 30 s et 5/heure, 30/heure par IP (D-090) ; refus 401 répétés : au-delà de 20 par minute pour un même jeton (une même IP sans jeton), 429 avec `Retry-After`, sans vérifier le jeton ni lire la base (D-120, [#492](https://github.com/Inprogress-Agency/widoo-app/issues/492)).
- Clés tierces : les clés publiques embarquées sont restreintes : Firebase par application (bundle id iOS, package et empreinte SHA-1 Android, adresses de l'admin pour sa clé web) et aux API Firebase utilisées ; Mapbox, qui ne restreint pas un SDK natif, par un jeton public dédié à chaque client (`widoo-mobile` pour l'app ; pour la carte de l'admin, un jeton `pk.` par environnement, restreint à l'origine de l'admin, en variable `NEXT_PUBLIC_MAPBOX_TOKEN` passée au build, D-120), limité aux scopes `STYLES:TILES`, `STYLES:READ`, `FONTS:READ`, sans scope secret, tourné en cas de fuite ou d'abus et surveillé par une alerte de consommation (D-116, [#265](https://github.com/Inprogress-Agency/widoo-app/issues/265)) ; Directions et Geocoding passent par l'API avec limitation de débit, jamais depuis l'app pour les usages facturables ; Geocoding sans cache serveur au MVP (résultats temporaires de Mapbox, qu'il est interdit de conserver, D-081). L'ancien jeton public par défaut du compte Mapbox de l'agence n'est utilisé par aucun client de Widoo : il reste tel quel (D-122, [#265](https://github.com/Inprogress-Agency/widoo-app/issues/265)).
- Upload : URL signées, type et taille vérifiés (10 Mo max), redimensionnement serveur qui réencode l'image (supprime les métadonnées EXIF, dont la position GPS).
- Secrets dans Secret Manager. Aucun secret, jeton, cookie ni donnée personnelle réelle (e-mail, nom, photo…) dans Git, le code de l'app, les tests, les logs, les prompts, rapports et transcriptions d'agents ou les sorties de commande ; les recettes utilisent des données fictives.
- Stockage local de l'app chiffré : toutes les instances MMKV, clé aléatoire gardée dans le Keychain (iOS) ou le Keystore (Android) par `expo-secure-store`, jamais dans le code ni dans une sauvegarde ; une clé introuvable (sauvegarde restaurée sur un autre téléphone) vide le stockage, sans plantage (D-117, [#456](https://github.com/Inprogress-Agency/widoo-app/issues/456)) ; à la mise à jour, les données en clair d'une version précédente sont rechiffrées sur place au premier lancement, sans déconnexion (D-121).
- Staging et production séparés (projets ou instances distincts), données fictives en staging ; voir [Architecture-Technique › Environnements](Architecture-Technique#environnements).
- Logs structurés sans donnée personnelle ; identifiant utilisateur opaque uniquement.
- Migrations Drizzle additives, versionnées et testées.
- Sauvegardes Cloud SQL quotidiennes, PITR 7 jours, restauration testée avant lancement.
- Dépendances : Dependabot, audit en CI. Une alerte bloque si elle est critique ou élevée, ou moyenne avec un impact plausible sur l'accès, les secrets ou les données ; une alerte faible devient une dette suivie en issue.

## Données personnelles

| Donnée | Finalité | Base légale | Durée |
|---|---|---|---|
| E-mail, prénom, avatar | compte, notifications | contrat | vie du compte + 30 jours |
| Identifiant Firebase | authentification | contrat | idem |
| Compte anonyme : identifiant Firebase et achats faits sans compte (D-099) | reconnaître un achat fait sans compte | contrat | sans achat : 7 jours ; fusionné dans un compte : jusqu'à la fin de son droit Premium ; avec un achat : à fixer |
| Favoris, programmations, historique de parcours | service | contrat | idem ; historique purgeable par l'utilisateur |
| Position de l'appareil | centrage de la carte, tri par distance | consentement (permission OS) | jamais stockée côté serveur |
| Jeton push | rappels | consentement | jusqu'à révocation ou déconnexion |
| Signaux de vérification | qualité du contenu | intérêt légitime | 24 mois, puis anonymisés : compte, sortie, commentaire et relecteur retirés par la tâche de conservation de nuit (D-124, [#657](https://github.com/Inprogress-Agency/widoo-app/issues/657)) |
| Événements analytics | amélioration produit | consentement (bannière au premier lancement, refus possible) | 12 mois, PostHog UE |
| Crash reports | fiabilité | intérêt légitime | 90 jours |
| Langue, préférences de notification (D-062) | service | contrat | vie du compte + 30 jours |
| Changement d'e-mail en attente (D-062) | confirmer la nouvelle adresse | contrat | jusqu'à confirmation, annulation ou expiration du lien |
| Messages au support (D-063) | répondre | intérêt légitime, contrat | 3 ans après le dernier échange, puis purgés par un job de nuit ; un message rattaché à un compte part plus tôt, avec le compte ; la boîte `contact@widooapp.com` suit la même durée (décision d'Ilan du 2026-11-03, D-123, [#453](https://github.com/Inprogress-Agency/widoo-app/issues/453)) |
| Journal de modération : action, motif, auteur de l'action, parcours, lieu ou compte visé | tracer les décisions de l'équipe, répondre à une contestation | intérêt légitime | 5 ans après l'action, délai de prescription de droit commun, puis purgé (décision d'Ilan du 2026-11-03, D-123) |
| Achats : déblocages à l'unité, pass, abonnement (identifiant de transaction du store, formule, dates, origine) | donner accès à ce qui a été acheté | contrat | vie du compte + 30 jours, effacés avec lui ; le client RevenueCat est supprimé par son API à la suppression du compte ; Apple et Google gardent leurs propres reçus, comme responsables de leur traitement (décision d'Ilan du 2026-11-03, D-123, [#416](https://github.com/Inprogress-Agency/widoo-app/issues/416)) |

- Aucune position n'est envoyée au serveur : la recherche reçoit une zone de carte, pas la position exacte ; le tri par distance est calculé côté client.
- Libellé de position de l'accueil (E-01, D-125) : calculé sur le téléphone, avec les contours des arrondissements et les stations embarqués dans l'app ; aucune requête ne porte la position, ni vers l'API ni vers un service tiers (pas de géocodage inverse).
- Mapbox, facturation du SDK Maps iOS et Android (D-123, [#368](https://github.com/Inprogress-Agency/widoo-app/issues/368)) : au lancement de l'app, le SDK envoie l'événement de facturation `appUserTurnstile` (compte des utilisateurs actifs par mois) et ouvre une session (`api.mapbox.com/sdk-sessions/v1`) ; rien pendant l'usage de la carte. Données : identifiant de facturation aléatoire généré par le SDK, stable pour une installation (ni IDFA ni GAID, ni identifiant Widoo), modèle d'appareil, version du système, identifiant et version de l'app, versions des SDK, état de la permission de localisation sans aucune coordonnée, adresse IP (effacée après 30 jours selon Mapbox), jeton public `pk.`. Finalité : facturation du SDK, non désactivable ; la télémétrie est coupée (`setTelemetryEnabled(false)`). Base légale : strictement nécessaire au fonctionnement de la carte que l'utilisateur ouvre, le SDK ne fonctionnant pas sans, donc sans consentement (article 82 de la loi Informatique et Libertés) ; décrit dans la politique de confidentialité (décision d'Ilan du 2026-11-03).
- Sur le téléphone, pour le hors connexion (cache MMKV `query-cache`) : le compte sans son e-mail, le Go en cours et les listes de l'onglet Parcours ; effacés à la déconnexion et à la suppression du compte ; chiffrés avec le reste du stockage local (D-117 ; D-118, [#518](https://github.com/Inprogress-Agency/widoo-app/issues/518)).
- Photos : l'utilisateur atteste des droits ; pas de reconnaissance faciale ; suppression immédiate à la demande ; photo de profil : une seule par compte, l'ancienne effacée dès qu'elle est remplacée ou retirée (D-119, [#426](https://github.com/Inprogress-Agency/widoo-app/issues/426)).
- Droits : accès, rectification (profil), effacement (suppression de compte dans l'app), portabilité (export JSON dans Réglages › Confidentialité, E-19, D-063).
- Mineurs : service réservé aux 16 ans et plus (CGU) ; pas de vérification d'âge au MVP.
- Sous-traitants : Google Cloud (UE), Firebase, Mapbox, PostHog (UE), Sentry (UE), Expo, Brevo (France, UE : e-mails transactionnels ; reçoit l'adresse du destinataire et le contenu de l'e-mail, et pour « Nous écrire » l'adresse de réponse, le texte du message, la version de l'app et le modèle du téléphone ; décision d'Ilan du 2026-09-28, inscrit ici le 2026-10-20, D-105), Google Workspace (messagerie de l'agence : reçoit le courrier adressé à `contact@widooapp.com`, alias Google Workspace du compte de l'agence lu par Ilan, soit l'adresse et le contenu des messages des utilisateurs qui écrivent, réponses aux e-mails et « Nous écrire » ; décision d'Ilan du 2026-10-21, D-110 ; lieu de traitement et garanties de transfert à vérifier, comme pour Firebase et les autres). Registre des traitements à tenir ; politique de confidentialité et conditions d'utilisation rédigées en brouillon le 2026-09-28 ([Politique-de-confidentialite](Politique-de-confidentialite), [Conditions-d-utilisation](Conditions-d-utilisation), D-063), à relire par un juriste avant la soumission aux stores. RevenueCat (achats des stores : reçoit l'identifiant du compte et ses achats ; client supprimé par son API à la suppression du compte, D-123 ; lieu de traitement et garanties de transfert à vérifier) et Vertex AI, dans Google Cloud (UE, traduction automatique des parcours et des avis) complètent la liste.
- Réglages obligatoires des sous-traitants, à vérifier sur chaque nouvelle organisation ou nouveau projet :
  - PostHog : organisation et projets sur **PostHog Cloud UE** (`eu.posthog.com`), « Discard client IP data » activé ; l'assistant PostHog AI n'est pas utilisé.
  - Sentry : organisation en région **UE** (DSN en `.de.sentry.io`) ; « Require Data Scrubber », « Require Using Default Scrubbers » et « Prevent Storing of IP Addresses » activés au niveau de l'organisation ; au niveau de l'organisation également, règles avancées « Remove » sur `contexts.app.device_app_hash` (empreinte d'appareil ajoutée par le SDK natif iOS) et `$user.geo.**` (ville et pays que Sentry déduit de l'IP de l'émetteur avant de la jeter), qui s'appliquent d'office à tout nouveau projet. Vérifié le 2026-09-24 sur `widoo-mobile` ([#108](https://github.com/Inprogress-Agency/widoo-app/pull/108)) et `widoo-api` ([#109](https://github.com/Inprogress-Agency/widoo-app/pull/109)).
- Toute nouvelle donnée personnelle, table, export ou sous-traitant revient au cadrage avant tout code : finalité, durée, information de la personne, transfert éventuel ; le tableau ci-dessus est mis à jour en conséquence.

## Modération et contenu

Charte dans [Creation-et-Moderation](Creation-et-Moderation). Signalement d'un parcours pour contenu inapproprié disponible depuis la fiche (motif, traité dans A-02). Journal immuable des actions de modération, purgé 5 ans après chaque action (D-123).

## Risques acceptés

Un risque résiduel qu'Ilan accepte lors d'une PR de niveau 2 ou 3 est consigné dans cette section, et le [Design-Changelog](Design-Changelog) l'annonce. Une entrée par risque, au format suivant :

```markdown
### <Risque, en une ligne>
- **Contexte :** …
- **Raison de l'acceptation :** …
- **PR :** [#N](https://github.com/Inprogress-Agency/widoo-app/pull/N)
- **Accepté par :** …
- **Date :** AAAA-MM-JJ
- **Date de révision :** AAAA-MM-JJ
```

### Révocation des jetons Firebase non vérifiée
- **Contexte :** l'API vérifie la signature, l'audience, l'émetteur et l'expiration de chaque jeton, mais pas sa révocation (`verifyIdToken` sans `checkRevoked`). Un compte désactivé ou déconnecté depuis la console Firebase garde l'accès jusqu'à l'expiration de son jeton, une heure au plus.
- **Raison de l'acceptation :** vérifier la révocation coûte un appel à Firebase à chaque requête ; un compte supprimé par l'utilisateur est refusé immédiatement par la base (`users.deleted_at`).
- **PR :** [#95](https://github.com/Inprogress-Agency/widoo-app/pull/95)
- **Accepté par :** Paul, par délégation d'Ilan
- **Date :** 2026-09-24
- **Date de révision :** avant la soumission aux stores

### Staging : un seul utilisateur de base aux droits larges
- **Contexte :** en staging, l'API et le job de migration utilisent le même utilisateur Postgres intégré (`cloudsqlsuperuser`), qui peut modifier le schéma à l'exécution.
- **Raison de l'acceptation :** staging seulement, données fictives ; un rôle de migration et un rôle d'exécution séparés sont à créer pour la production.
- **PR :** [#111](https://github.com/Inprogress-Agency/widoo-app/pull/111)
- **Accepté par :** Paul, par délégation d'Ilan
- **Date :** 2026-09-24
- **Date de révision :** avant la mise en place de la production

### Staging : TLS vers Cloud SQL sans vérification du certificat
- **Contexte :** l'URL de la base utilise `sslmode=require` : la connexion est chiffrée (l'instance refuse le clair) mais le client ne vérifie pas le certificat du serveur ; elle ne passe que par le réseau privé du projet.
- **Raison de l'acceptation :** instance sans IP publique, joignable seulement depuis le VPC ; vérification du certificat (CA de l'instance) à ajouter pour la production.
- **PR :** [#111](https://github.com/Inprogress-Agency/widoo-app/pull/111)
- **Accepté par :** Paul, par délégation d'Ilan
- **Date :** 2026-09-24
- **Date de révision :** avant la mise en place de la production

### Staging : sortie VPC directe au lieu du connecteur VPC
- **Contexte :** le ticket [#24](https://github.com/Inprogress-Agency/widoo-app/issues/24) prévoyait un connecteur VPC ; Cloud Run utilise la sortie VPC directe vers le sous-réseau `widoo-run`.
- **Raison de l'acceptation :** même accès privé à Cloud SQL, sans les 10 € par mois du connecteur.
- **PR :** [#111](https://github.com/Inprogress-Agency/widoo-app/pull/111)
- **Accepté par :** Paul, par délégation d'Ilan
- **Date :** 2026-09-24
- **Date de révision :** avant la mise en place de la production

### Audit des dépendances : alertes élevées sans correctif utilisable ignorées (zod 3, decode-uri-component)
- **Contexte :** exception nommée à la règle des alertes de [Propriétés obligatoires](#propriétés-obligatoires), qui reste en place. Ouverte le 2026-10-05 pour `node-forge` et `braces` (D-080), revue le 2026-11-03 (D-112) : `node-forge` est monté en 1.4.2 par un `overrides` de pnpm, qui corrige aussi cinq nouvelles alertes élevées, et l'alerte de `braces` n'est plus signalée. Les deux exceptions sont retirées. Restent deux alertes élevées sans version corrigée utilisable ici :
  - `zod` 3.25.76, [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) : épuisement de la mémoire en validant une très grande collection contrainte. Le dépôt utilise zod 4.6.7, corrigé. Seul `apps/mobile > expo > @expo/cli` garde une zod 3 : aucune 3.x n'est corrigée, et zod 4 ne peut pas la remplacer. Exposition : postes de développement, CI, build EAS.
  - `decode-uri-component` 0.2.2, [GHSA-qr28-fpjm-wq7f](https://github.com/advisories/GHSA-qr28-fpjm-wq7f) : déni de service quadratique sur un composant d'URI piégé. Entre par `apps/mobile > expo-router > query-string` 7, qui exige la version CommonJS 0.2.x ; seule la 0.5.1, un module ES, est corrigée. **Présent dans l'app livrée.**
- **Raison de l'acceptation :** pour zod 3, au pire le plantage d'un outil de développement, qui ne valide que des données du projet. Pour `decode-uri-component`, un lien piégé ouvert sur un téléphone peut figer l'app sur ce téléphone ; aucune donnée n'est atteinte, et relancer l'app suffit. Aucun contournement sans remplacer `expo-router`.
  - **Portée :** ces deux identifiants seulement (`auditConfig.ignoreGhsas` dans `pnpm-workspace.yaml`) ; l'audit continue de bloquer toute autre alerte élevée ou critique, et `scripts/check-audit-exceptions.sh` fait échouer la CI dès qu'un identifiant ignoré ne correspond plus à aucune alerte.
  - **Limites :** pnpm ne sait ni restreindre l'exception à un chemin de dépendance ni la dater. La révision se tient à la main, par le ticket [#280](https://github.com/Inprogress-Agency/widoo-app/issues/280).
  - **Écarté :** bloquer toutes les fusions jusqu'aux correctifs ; `--ignore-unfixable` ; baisser le seuil de l'audit ; forcer zod 4 à la place de la zod 3 d'`@expo/cli`, ou la 0.5.1 de `decode-uri-component` à la place de la 0.2.x, qui casseraient leurs dépendants.
- **PR :** [#637](https://github.com/Inprogress-Agency/widoo-app/pull/637) (révision du 2026-11-03) ; [#279](https://github.com/Inprogress-Agency/widoo-app/issues/279) (exception d'origine)
- **Accepté par :** proposé par le chef de projet le 2026-11-03 ; accepté par l'opérateur à la fusion de [#637](https://github.com/Inprogress-Agency/widoo-app/pull/637), sa demande de fusion valant accord (exception d'origine : Paul Thiberville, par délégation d'Ilan, le 2026-10-05)
- **Date :** 2026-11-03
- **Date de révision :** 2026-12-05 ([#280](https://github.com/Inprogress-Agency/widoo-app/issues/280)), ou plus tôt si une version corrigée devient atteignable : une zod 3 corrigée ou un `@expo/cli` sur zod 4, une version d'`expo-router` sans `query-string` 7. L'identifiant sort alors de `ignoreGhsas`.

### Limites de débit comptées en mémoire de chaque instance
- **Contexte :** `@fastify/rate-limit` compte en mémoire de chaque instance (limite globale, recherche, fiche, `/geocode`, « Nous écrire » 5/h, export 5/h, et les limites à venir du lien de connexion, D-090) ; avec 2 instances au plus (`--max-instances=2`), une limite vaut au pire le double, et un redémarrage la remet à zéro ; les limites par compte et par jour (création de lieu…) sont déjà comptées en base.
- **Raison de l'acceptation :** effet borné au double ; partager les compteurs ajouterait une table et une requête à chaque appel.
- **PR :** [#449](https://github.com/Inprogress-Agency/widoo-app/pull/449) ([#206](https://github.com/Inprogress-Agency/widoo-app/issues/206))
- **Accepté par :** le chef de projet, par délégation d'Ilan
- **Date :** 2026-11-03
- **Date de révision :** préparation de la production ([#246](https://github.com/Inprogress-Agency/widoo-app/issues/246)), ou plus tôt si `--max-instances` dépasse 2 ou si un abus de « Nous écrire » est constaté ; on passera alors à une table Postgres partagée, pas à Redis.

### Staging : jeton des tâches planifiées lisible dans Cloud Scheduler
- **Contexte :** en staging, Cloud Scheduler appelle les routes internes avec `Authorization: Bearer <INTERNAL_TOKEN>` ([API › Interne](API#interne-jeton-de-service-cloud-scheduler)) ; l'en-tête `Authorization` de chaque job s'affiche dans la console et dans `gcloud scheduler jobs describe` pour tout compte qui lit Cloud Scheduler.
- **Raison de l'acceptation :** staging seulement, données fictives ; le jeton ne lance que des recalculs. Il disparaît avec le jeton OIDC de Cloud Scheduler, vérifié par l'API, sans secret partagé, retenu pour staging comme pour la production (D-116).
- **PR :** [#400](https://github.com/Inprogress-Agency/widoo-app/pull/400) ([#408](https://github.com/Inprogress-Agency/widoo-app/issues/408))
- **Accepté par :** le chef de projet, par délégation d'Ilan
- **Date :** 2026-11-03
- **Date de révision :** à la livraison de l'OIDC, au plus tard à la préparation de la production ([#246](https://github.com/Inprogress-Agency/widoo-app/issues/246)) ; avancée si `/internal/reminders` est livré avant l'OIDC, le jeton enverrait alors des push en staging (D-121).

Manques connus, qui ne sont pas des risques acceptés, à combler avant la soumission aux stores :

- la purge des comptes supprimés à 30 jours et la suppression du compte Firebase ne sont pas implémentées (durées du tableau Données personnelles) ;
- aucune tâche n'applique encore les autres durées du tableau : messages au support à 3 ans ([#663](https://github.com/Inprogress-Agency/widoo-app/issues/663)), journal de modération à 5 ans ([#666](https://github.com/Inprogress-Agency/widoo-app/issues/666)), anonymisation des signaux à 24 mois ([#657](https://github.com/Inprogress-Agency/widoo-app/issues/657)), suppression du client RevenueCat avec le compte ([#664](https://github.com/Inprogress-Agency/widoo-app/issues/664)) (D-123, D-124) ;
- le consentement à la mesure d'audience ne peut pas encore être retiré dans l'app : le retrait est dessiné (interrupteur « Mesure d'audience » des Réglages, E-09, avec ou sans compte, D-060) mais pas implémenté ([#107](https://github.com/Inprogress-Agency/widoo-app/pull/107), [#188](https://github.com/Inprogress-Agency/widoo-app/issues/188)) ;
- la politique de confidentialité reste à rédiger et à publier : la sheet de consentement du premier lancement (E-18, D-060) et les Réglages y renvoient ([#107](https://github.com/Inprogress-Agency/widoo-app/pull/107)).

Des risques résiduels sont encore déclarés dans les PR de l'epic [#13](https://github.com/Inprogress-Agency/widoo-app/issues/13), en attente de décision : [#91](https://github.com/Inprogress-Agency/widoo-app/pull/91) (fusionnée), [#96](https://github.com/Inprogress-Agency/widoo-app/pull/96) et [#97](https://github.com/Inprogress-Agency/widoo-app/pull/97) (gardes d'authentification déclarées route par route), [#107](https://github.com/Inprogress-Agency/widoo-app/pull/107) à [#109](https://github.com/Inprogress-Agency/widoo-app/pull/109), [#112](https://github.com/Inprogress-Agency/widoo-app/pull/112).

## Avant lancement

Revue de sécurité sur commit figé, test de restauration, politique de confidentialité et CGU publiées, formulaire de contact RGPD, vérification des permissions demandées par l'app (position « quand l'app est utilisée » seulement, notifications, photos).
