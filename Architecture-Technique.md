# Architecture technique

> **Statut :** 🟡 Brouillon · **Màj :** 2026-11-03 · **Tickets :** #125 #135 #162 #265 #397 #408 #427 #450 #456 #464 #470 #472 #485 #486 #492 #531

## Choix et justifications

| Domaine | Choix | Pourquoi |
|---|---|---|
| Mobile | Expo (SDK courant), expo-router, TypeScript | React Native avec build cloud (EAS), mises à jour OTA, routage par fichiers |
| Carte | Mapbox (`@rnmapbox/maps`) | Style personnalisé conforme à la maquette, marqueurs riches, geocoding, directions ; coût nul aux volumes du MVP |
| UI | `@gorhom/bottom-sheet`, `react-native-reanimated`, composants maison | Bottom sheet fluide sans dépendance à une lib UI lourde |
| Style | NativeWind, thème généré depuis [`tokens.json`](design/design-system/tokens.json) ; `StyleSheet` occasionnellement, pour les cas que NativeWind couvre mal (styles animés, couches Mapbox, valeurs calculées à l'exécution) | Décision d'Ilan du 2026-09-24 (D-024) : standard mobile de l'agence, connu de l'équipe et rapide à écrire ; le preset Tailwind généré pourra servir aussi à l'admin web. Une seule source de valeurs, aucune valeur de style en dur. Écarté : `StyleSheet` partout avec un thème recopié à la main, qui avait divergé de `tokens.json`. Essai de compatibilité concluant ([résultat sur #125](https://github.com/Inprogress-Agency/widoo-app/issues/125#issuecomment-5829739070)) : NativeWind 4.2.7, dernière version stable, et Tailwind CSS 3.4.19, avec Expo SDK 57 et React Native 0.86 ; rendu et rechargement à chaud vérifiés en build de développement, sur simulateur iOS 26.4 et émulateur Android API 34. Écartée : la v5 de NativeWind, qui n'existait qu'en RC. Livré par la PR [#132](https://github.com/Inprogress-Agency/widoo-app/pull/132), fusionnée le 2026-09-25 ; précisions dans la section [Mobile](#mobile) |
| Données client | TanStack Query, Zustand pour l'état local, MMKV chiffré (clé dans le Keychain ou le Keystore) pour la persistance (D-117) | Cache, retry, invalidation ; état de filtres et brouillons hors ligne |
| API | Node 22, Fastify 5, TypeScript, Zod | Validation par schéma, performances, typage partagé ; Express reste possible mais n'apporte rien de plus ici |
| Base | PostgreSQL 16 + PostGIS sur Cloud SQL, Drizzle ORM | Requêtes géographiques et filtres combinés natifs, relations, migrations versionnées ; Firestore écarté (une seule clause `array-contains-any` par requête, géo par geohash, pas de jointures) |
| Auth | Firebase Authentication | Apple, Google, e-mail gérés ; jeton vérifié par l'API ; comptes anonymes, créés par l'app avant une opération du store faite sans compte (D-099), nettoyage automatique d'Identity Platform désactivé |
| Push | Firebase Cloud Messaging via Expo Notifications | |
| Stockage média | Google Cloud Storage, URL signées, redimensionnement à l'upload | |
| Hébergement API | Cloud Run (europe-west9, Paris) | Sans état, scale à zéro puis horizontal, VPC vers Cloud SQL |
| Tâches planifiées | Cloud Scheduler → endpoints internes protégés | Recalcul nocturne, rappels de parcours, statuts `stale` |
| Traduction | Modèle de langage via Vertex AI (projet GCP, région UE) | Traduction des parcours et des avis à la publication (`route_translations`) ; modèle choisi sur un test de 3 parcours (Gemini ou Claude selon disponibilité en UE) ; même contrat et même facture que GCP (décision d'Ilan du 2026-09-28) |
| E-mails | Brevo (UE) | E-mails transactionnels en français et en anglais : lien de connexion envoyé par l'API (lien Firebase généré par l'Admin SDK, modèle Widoo), confirmation de changement d'adresse, réponses du support ; offre gratuite au lancement (décision d'Ilan du 2026-09-28). Lien de connexion par Brevo à partir de la v0.4 ; d'ici là, l'e-mail standard de Firebase, pour les tests de l'équipe (décision d'Ilan du 2026-10-14, D-090). Expéditeur par environnement : [E-mails par environnement](#e-mails-par-environnement) (D-105, D-110) |
| Site web | Next.js (`apps/web` du monorepo) sur Vercel (choix d'Ilan du 2026-10-20, D-106, à la place de Cloud Run), détail dans [Site-Web](Site-Web) | Landing et pages de lien `/r/:id` (E-21) : rendu serveur pour l'aperçu des liens (Open Graph), React et types partagés avec l'API ; liens universels et App Links sur le même domaine ; mesure des clics vers les stores sans cookie, donc sans bannière de consentement (décision d'Ilan du 2026-09-28) |
| Météo | Open-Meteo | Gratuit, sans clé, cache 30 min |
| Données de transport | Île-de-France Mobilités, « Gares et stations du réseau ferré d'Île-de-France (par ligne) », Licence Ouverte v2.0 (Etalab), dans `apps/api/src/transit/generated/stations.json` | Accès calculé (D-050) ; source et date affichées sous l'accès de E-05 (D-117) ; jeu rafraîchi chaque trimestre par une action planifiée qui ouvre une PR du diff ([Orchestration › Recalcul périodique](Orchestration#recalcul-périodique), D-120) |
| Abonnements | RevenueCat (`react-native-purchases`) | Achats intégrés Apple et Google, reçus, renouvellements, restauration, webhooks vers l'API ; gratuit sous 2 500 $ de revenus mensuels |
| Analytics | PostHog (cloud UE) | Événements produit, funnels, feature flags |
| Crash | Sentry | Mobile et API |
| Admin web | Next.js (App Router), Tailwind, shadcn/ui thémé depuis `tokens.json`, même monorepo, même API, rendu des données côté client derrière connexion ; Cloud Run (choix d'Ilan du 2026-10-09, D-085, comme le site) | Modération et gestion, voir [Admin-Web](Admin-Web) |
| Monorepo | pnpm workspaces + Turborepo | Types et schémas partagés |
| CI | GitHub Actions | Lint, types, tests, build ; EAS pour les binaires |

Le vrai enjeu de scalabilité n'est pas la charge du MVP mais le modèle de données le jour où il y a vingt villes et des créateurs ; Postgres tient ce rôle sans réécriture.

## Monorepo

```
widoo-app/
  apps/
    mobile/          Expo, expo-router
    api/             Fastify, Drizzle, orchestration
    admin/           Next.js (App Router), Tailwind, shadcn/ui
  packages/
    shared/          schémas Zod, types, énumérations, libellés FR, constantes
    orchestration/   moteur de cohérence, pur, testé sans BDD
    api-client/      client typé généré depuis les schémas Zod, utilisé par mobile et admin
  infra/             Terraform ou scripts gcloud, Dockerfile API
  docs/              plans, procédures
  .github/           workflows, template de PR, CODEOWNERS
  CLAUDE.md          règles de travail des agents
  SECURITY.md        signalement des vulnérabilités
```

Langue : code, identifiants, commits et noms de fichiers en anglais ; wiki, issues, commentaires de PR et libellés utilisateur en français.

## Environnements

| Env | API | BDD | Mobile | Usage |
|---|---|---|---|---|
| local | `pnpm dev` | Postgres+PostGIS en Docker | Expo Go ou dev build | développement |
| preview | Cloud Run par PR (optionnel v1) ou `staging` | Cloud SQL staging, données fictives | build EAS `preview` (canal `staging`) | recette |
| production | Cloud Run `widoo-api` | Cloud SQL prod, sauvegardes quotidiennes, PITR | stores, canal `production` | |

Une fusion sur `main` n'autorise pas un déploiement en production. L'API staging se déploie automatiquement depuis `main` ; la production se déploie par une action manuelle d'Ilan ou de Paul, après un staging vert. Mises à jour OTA (EAS Update) : JavaScript et assets seulement, `runtimeVersion` en politique `fingerprint` ; publiées à la main par Ilan ou Paul sur `staging`, vérifiées sur un build `preview`, puis la même republiée sur `production` ; appliquées au lancement suivant ; retour arrière : republier la précédente. Un changement natif passe par un build et les stores (D-117, [#472](https://github.com/Inprogress-Agency/widoo-app/issues/472)). Un rollback applicatif ne restaure pas une donnée supprimée.

Secrets dans Secret Manager, injectés par Cloud Run ; jamais dans Git ni dans l'app (seules les clés publiques Mapbox et Firebase sont embarquées, restreintes selon [Securite-et-RGPD › Propriétés obligatoires](Securite-et-RGPD#propriétés-obligatoires), D-116).

Tâches planifiées : jeton OIDC de Cloud Scheduler, sans secret partagé, en staging comme en production (D-116, [API › Interne](API#interne-jeton-de-service-cloud-scheduler)) ; d'ici sa livraison, staging garde le jeton partagé `INTERNAL_TOKEN` (risque accepté, [Securite-et-RGPD › Risques acceptés](Securite-et-RGPD#risques-acceptés)).

### E-mails par environnement

Règle (D-105, décision prise par l'opérateur le 2026-10-20, à confirmer par Ilan) : le domaine `widooapp.com` n'était pas acheté ([#366](https://github.com/Inprogress-Agency/widoo-app/issues/366)). **Révisé le même jour (D-106) : Ilan l'a acheté le 2026-10-20.** **Effectif le 2026-10-21 (D-110, décision d'Ilan et de Paul en call) :** `widooapp.com` est authentifié dans Brevo et l'expéditeur « Widoo <contact@widooapp.com> » y est vérifié. **Révisé le 2026-10-21 (D-111, décision de Paul) :** staging envoie lui aussi depuis « Widoo <contact@widooapp.com> » ; `contact@inprogress.agency` n'est plus utilisé. Le tableau ci-dessous vaut :

| Env | Expéditeur Brevo | Envoi |
|---|---|---|
| local | aucune clé Brevo : rien ne part | journal console, sans adresse ni contenu |
| preview (staging) | « Widoo <contact@widooapp.com> », le même expéditeur vérifié qu'en production (D-111, décision de Paul du 2026-10-21) | e-mails de connexion (#397), de nouvelle adresse et « Nous écrire » (#450), vers les adresses de l'équipe et de test |
| production | « Widoo <contact@widooapp.com> » (D-107), expéditeur vérifié dans Brevo le 2026-10-21 (D-110), IP mutualisée ; domaine authentifié : DKIM (`brevo1._domainkey` et `brevo2._domainkey`), DMARC `p=none`, SPF qui inclut Brevo, sous-domaine de marque `em.widooapp.com` pour les liens et les images ([#467](https://github.com/Inprogress-Agency/widoo-app/issues/467)) | aucun envoi en production avant la préparation de la production ([#246](https://github.com/Inprogress-Agency/widoo-app/issues/246)), qui pose la configuration de l'API de production sur `contact@widooapp.com` |

- **Une seule valeur de configuration** : l'adresse Widoo, variable d'environnement de l'API (la clé Brevo restant un secret de Secret Manager). Elle sert d'expéditeur, d'adresse de réponse des e-mails envoyés aux utilisateurs, de destinataire des messages « Nous écrire » et d'adresse du pied des e-mails (E-22). Elle vaut `contact@widooapp.com` partout (D-111) ; la changer un jour serait une rotation de configuration annoncée comme toute action distante (cible, effet, retour arrière), sans changement de code ni de gabarit.
- **Nom d'affichage « Widoo »** dans tous les environnements : l'utilisateur voit « Widoo » dans sa boîte de réception, et l'adresse en détail est `contact@widooapp.com`.
- **Même adresse en staging et en production** (D-111, décision de Paul du 2026-10-21) : la valeur de configuration de l'API (variable d'environnement de l'expéditeur, nommée par CODE dans [#397](https://github.com/Inprogress-Agency/widoo-app/issues/397)) vaut `contact@widooapp.com` dans tous les environnements déployés ; en local, aucune clé Brevo, aucun envoi. L'API n'a pas encore de code d'envoi (#397 et #450 ne sont pas livrés) : il n'y a donc pas de rotation à faire en staging, la valeur est posée dès le premier déploiement du code d'envoi. Raison : un seul expéditeur, celui du produit, déjà vérifié et sur un domaine authentifié (D-110), ce qui teste en staging la délivrabilité réelle de la production. Écarté : garder `contact@inprogress.agency` en staging (D-105), dont la délivrabilité dépendait de la politique DMARC d'un domaine non authentifié dans Brevo.
- **Réponses et « Nous écrire »** (D-110, décision d'Ilan du 2026-10-21) : la boîte `contact@widooapp.com` est un alias Google Workspace du compte de l'agence (MX `smtp.google.com`) ; le courrier qui y arrive, réponses des utilisateurs aux e-mails et messages « Nous écrire », se lit dans la messagerie Google Workspace de l'agence, par Ilan. Google Workspace entre dans les sous-traitants de [Securite-et-RGPD](Securite-et-RGPD#données-personnelles).
- **DNS de `widooapp.com`** : la zone est gérée par Ilan chez PlanetHoster ; Paul n'y a pas accès. Les enregistrements se posent à la demande, par Ilan, en call (D-110). Écarté : ImprovMX pour la boîte de contact, et l'hébergement mail de PlanetHoster.

Pourquoi (D-105, staging révisé par D-111) : #397 et #450 attendaient un domaine qu'on n'achètera pas avant la fin du MVP ; le compte Brevo a déjà un expéditeur vérifié, et la clé de staging est en place. Écarté : attendre `widooapp.com` (bloque la connexion par l'API et « Nous écrire » jusqu'après le MVP) ; garder l'e-mail standard de Firebase pour la connexion (en anglais, sans la marque, arrivé en indésirables, D-090) ; acheter le domaine maintenant (décision d'Ilan contraire) ; une adresse écrite dans le code (le passage au domaine demanderait une PR et un déploiement).

### PostHog et Sentry par environnement

Règle ([D-059](Design-Changelog#d-059--2026-09-28), [#162](https://github.com/Inprogress-Agency/widoo-app/issues/162)) :

| Env | PostHog | Sentry |
|---|---|---|
| local (Metro, build `development`) | **aucune clé** : rien n'est envoyé ; journal console seulement (`EXPO_PUBLIC_ANALYTICS_DEBUG=1`) | aucun DSN par défaut ; pour tester un rapport, DSN du projet existant avec l'environnement `development` |
| preview (staging) | projet **Widoo — staging** | projets `widoo-mobile` et `widoo-api`, environnement `preview` (mobile) et `staging` (API) |
| production | projet **Widoo — production** | mêmes projets, environnement `production` |

- **Le développement local n'envoie aucun événement produit.** Une clé PostHog dans `apps/mobile/.env.local` n'est pas prévue ; et comme ce fichier est relu à l'exécution même quand la variable est vidée dans le shell, l'app ignore la clé en développement : seul un build `preview` ou `production` crée le client PostHog. Pour vérifier un événement, le journal local suffit (nom, propriétés, consentement) ; l'arrivée réelle dans PostHog se vérifie sur un build `preview`, dans le projet staging.
- **Staging et production sont deux projets PostHog distincts**, dans la même organisation PostHog Cloud UE, chacun avec les réglages obligatoires de [Securite-et-RGPD](Securite-et-RGPD#données-personnelles) (« Discard client IP data », pas de PostHog AI). Les tableaux de [Analytics](Analytics#tableaux-posthog-à-créer) se construisent sur le projet production ; le projet staging sert à la recette et peut être vidé sans perte.
- **Sentry garde un projet par surface** (`widoo-mobile`, `widoo-api`) et sépare les environnements par son champ `environment`, toujours renseigné (`EXPO_PUBLIC_APP_ENV` posé par `eas.json` pour le mobile, `SENTRY_ENVIRONMENT` pour l'API). Les alertes et le suivi des régressions filtrent sur `production`.
- **Les clés vivent dans l'environnement EAS du profil** (`preview`, `production`) pour le mobile et dans Secret Manager pour l'API ; jamais dans un fichier versionné, ni dans l'environnement EAS `development`. La clé PostHog et le DSN Sentry sont publics par nature (écriture seule) : le risque n'est pas la fuite, c'est le mélange des données.

Pourquoi : les [hypothèses du MVP](Perimetre-MVP#hypothèses-à-valider-avec-le-mvp) se mesurent sur les funnels et les personnes de PostHog, qui n'ont pas de filtre d'environnement fiable : un seul événement de développement ou de recette fausse un funnel, crée une personne et touche les feature flags, et ne se retire qu'à la main. Sentry, lui, traite l'environnement comme une dimension de premier rang (issues, alertes, releases) : un projet par environnement doublerait les vérifications de [D-019](Design-Changelog#d-019--2026-09-24) sans rien séparer de plus.

Écarté :
- **un projet PostHog de développement partagé** : les sessions de chacun s'y mêlent sans rien valider que le journal local ne montre déjà, et il faudrait tenir ses réglages RGPD pour un projet qui ne sert à aucune mesure ;
- **la clé de staging en local** : c'est le cas relevé dans [#162](https://github.com/Inprogress-Agency/widoo-app/issues/162), qui mêle les sessions de développement à la recette et, par erreur de copie, à la production ;
- **un seul projet PostHog pour staging et production**, filtré par une propriété d'environnement : chaque tableau et chaque cohorte devrait porter le filtre, et un oubli fausse la mesure ;
- **un projet Sentry par environnement** : voir la raison ci-dessus.

## API

- REST JSON, versionnée par préfixe `/v1`. Voir [API](API).
- Validation Zod à l'entrée et à la sortie (`fastify-type-provider-zod`), OpenAPI généré.
- Auth : en-tête `Authorization: Bearer <firebase id token>`, vérifié par le SDK Admin, utilisateur chargé ou créé à la volée. Endpoints publics sans jeton.
- Erreurs : format unique `{ code, message, details }` avec codes stables.
- Limitation de débit par IP (`@fastify/rate-limit`, comptée en mémoire de chaque instance) et refus 401 répétés limités par jeton ([API › Conventions](API#conventions)) ; les limites par compte et par jour (création de lieux, signaux, upload) sont comptées en base (risque accepté de D-115, [Securite-et-RGPD › Risques acceptés](Securite-et-RGPD#risques-acceptés) ; D-120).
- Journalisation structurée (pino), sans donnée personnelle ; identifiant de requête propagé.

## Mobile

- Structure `app/(tabs)/index|routes|profile`, modales `app/route/[id]`, `app/plan/[id]`, `app/go/[id]`, `app/create/*`, `app/auth`.
- Hors ligne : consultation du cache TanStack Query et brouillons persistés ; création complète requiert le réseau (géocodage, calcul).
- Performance : première carte affichée sous 3 s en 4G, liste virtualisée, images via `expo-image` avec tailles servies adaptées.
- Deep links : `widoo://route/<id>`, `https://widooapp.com/r/<id|share_token>` (App Links et Universal Links ; D-109) et `https://widooapp.com/u/<id>` (profil, E-16 ; D-117, [#427](https://github.com/Inprogress-Agency/widoo-app/issues/427)). Le site, sur Vercel (D-106), sert `apple-app-site-association` et `assetlinks.json` à la racine de `widooapp.com`, sans redirection ([Site-Web › Liens universels](Site-Web#liens-universels-et-redirections), [#241](https://github.com/Inprogress-Agency/widoo-app/issues/241)). État au 2026-10-21 : l'app ne déclare encore que le domaine du lien de connexion Firebase (`<projet>.firebaseapp.com`) ; la déclaration de `widooapp.com` (`applinks:` sur iOS, filtre `autoVerify` sur `/r/` et `/u/` sous Android) reste à faire avec #241 et [#39](https://github.com/Inprogress-Agency/widoo-app/issues/39).
- i18n : `i18next`, français et anglais livrés (D-062), clés en anglais ; langue du téléphone par défaut, choix appliqué sans redémarrer ; `users.locale` pour les push et les e-mails ; les réponses de l'API suivent le paramètre `locale` (D-117, [API › Conventions](API#conventions)).
- Style (D-024) : NativeWind, livré par [#125](https://github.com/Inprogress-Agency/widoo-app/issues/125) (PR [#132](https://github.com/Inprogress-Agency/widoo-app/pull/132), fusionnée le 2026-09-25).
  - Une seule source de valeurs : le paquet `packages/tokens` garde une copie de `tokens.json`, tenue identique à celle du wiki et vérifiée en CI, et en génère le preset Tailwind et le module typé `@widoo/tokens`, qui porte les valeurs et les correspondances (familles, catégories de lieux, icônes de filtre, pastilles, points d'ambiance, mouvement). Le preset remplace les valeurs par défaut de Tailwind, et un lint bloquant refuse toute valeur de style en dur.
  - Le preset de NativeWind garde ses plugins, qui traduisent les classes en styles React Native, mais son thème est écarté : seuls les tokens restent.
  - Ombre : `shadow-tabbar` est posée par le `boxShadow` natif, avec la valeur du token, et non par une classe : NativeWind ferait d'une classe d'ombre une `elevation` Android, différente des maquettes.
  - Mouvement : les animations passent par Reanimated et les constantes générées de `mappings.motion`, jamais par les classes `transition-*` ou `animate-*` : une telle classe, activée après le premier rendu, fait remonter le composant par NativeWind.
  - Un `Pressable` ne prend pas de `style` en fonction (`({ pressed }) => …`) : NativeWind ne l'applique plus. L'état d'appui passe par les variantes `active:` ou par un état React.
  - Avec pnpm, `react-native-css-interop` est une dépendance directe de l'app : NativeWind en injecte les imports dans chaque fichier.
  - Interligne sur Android : le composant `Text` garde l'interligne de la police plutôt que celui des tokens, qu'il applique sur iOS, parce qu'Android 14 rogne les jambages à 150 % de texte. La règle reste à valider dans Direction-Artistique par [#135](https://github.com/Inprogress-Agency/widoo-app/issues/135).
  - `StyleSheet` : à la livraison, un seul cas, le voile animé du bouton (Reanimated), avec la couleur du thème généré.
  - Des composants de base (texte, icône, bouton, chip, pastille, point d'ambiance, pastille d'étape, card) portent les règles d'accessibilité de [Direction-Artistique](Direction-Artistique#accessibilit%C3%A9--r%C3%A8gles-pour-le-code) ; les écrans les assemblent.
- Accessibilité : labels sur tous les contrôles, contraste AA, tailles dynamiques.

## Qualité

- TypeScript strict partout, ESLint, Prettier.
- Tests : Vitest (orchestration, API avec base de test), React Native Testing Library pour les composants critiques (filtres, éditeur), Maestro pour deux parcours de bout en bout (découverte → fiche ; création → soumission).
- CI bloquante sur chaque PR : lint, types, tests, build API ; build EAS preview sur `main`.
- Taille des changements, découpage et fusion des PR : règles de travail dans `CLAUDE.md` du dépôt.

## Observabilité

Sentry (mobile et API), logs Cloud Run, alertes sur taux d'erreur 5xx et latence p95 de la recherche (> 800 ms). Tableau PostHog pour les KPI de [Analytics](Analytics).

## Coûts prévisibles (MVP, ordre de grandeur mensuel)

Cloud SQL petite instance ~30 à 60 €, Cloud Run ~0 à 20 €, Mapbox et Firebase dans les paliers gratuits, PostHog et Sentry gratuits aux volumes initiaux, EAS selon formule. À réévaluer à la validation du MVP.
