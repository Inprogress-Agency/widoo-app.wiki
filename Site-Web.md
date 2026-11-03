# Site web

> **Statut :** 🟢 Architecture validée par Ilan le 2026-09-28, hébergement revu le 2026-10-20 (D-106 : Vercel) ; page d'un partenaire ajoutée le 2026-11-03 (D-116, section en 🟡, `noindex` par D-121), adresse d'un profil le même jour (D-117) · **Tickets :** epic #235 (#233 socle, #236 à #243, #234, #347, #427) · **Maquette :** [E-21](Ecrans#e-21--site-widooapp-landing-et-lien-dun-parcours)

Le site sert quatre choses : faire installer l'app (landing), ouvrir un parcours partagé (`/r/:id`, repli des liens universels), présenter les parcours choisis par un partenaire B2B (`/p/:slug`, D-116) et publier les textes légaux. Il n'y a pas de version web d'un parcours. Modèle de départ : la landing Inprogress (`inprogress-landing-v2`), dont on garde la structure et le référencement, en retirant ce qui alourdit ou ne tient pas sur l'hébergement prévu au départ (Cloud Run, remplacé par Vercel, D-106) (voir « Écarts avec le modèle »).

## Domaines

- **`widooapp.com`** : domaine du site, acheté par Ilan le 2026-10-20 (D-106). Production sur `widooapp.com`, `www.widooapp.com` redirigé ; les liens de partage (`https://widooapp.com/r/<id>`), les adresses légales (`/conditions`, `/confidentialite`), `/app` et l'adresse de contact `contact@widooapp.com` (D-107) en dépendent. La zone DNS est gérée par Ilan chez PlanetHoster ; Paul n'y a pas accès, et ce n'est plus attendu : Ilan pose les enregistrements à la demande, en call (D-110, 2026-10-21). C'est ainsi que le domaine a été authentifié dans Brevo et que la boîte `contact@widooapp.com`, alias Google Workspace de l'agence, a été mise en place ([#467](https://github.com/Inprogress-Agency/widoo-app/issues/467)) ; `admin.widooapp.com` ([Admin-Web](Admin-Web)) se posera de la même façon le moment venu.
- **`widoo.app`** : n'appartient pas à Inprogress (D-077) ; il n'est utilisé nulle part, ni comme lien, ni comme adresse e-mail (D-109).
- **`widooapp.fr`** : abandonné (décision d'Ilan, rapportée par Paul le 2026-10-21, D-111). Il n'est pas acheté et ne le sera pas ; aucune redirection n'est à prévoir. [#366](https://github.com/Inprogress-Agency/widoo-app/issues/366) prévoyait de l'acheter avec `widooapp.com`. Raison : `widooapp.com` suffit au site, aux liens de partage et à l'adresse de contact. Écarté : l'acheter pour le rediriger vers `widooapp.com`.

## Stack

| Couche | Choix | Pourquoi |
|---|---|---|
| Framework | Next.js (App Router), TypeScript strict, React Server Components par défaut | rendu serveur pour l'aperçu des liens et le référencement ; même langage et mêmes types que l'API |
| Emplacement | `apps/web` du monorepo pnpm ; types et libellés partagés via `packages/shared` | un seul dépôt, une seule CI, pas de copie de types |
| Style | Tailwind uniquement, thème généré depuis [`tokens.json`](design/design-system/tokens.json) (même source que NativeWind dans l'app) ; `clsx` pour les classes conditionnelles | zéro coût à l'exécution, compatible avec les composants serveur ; aucune couleur en dur |
| Langues | français et anglais dans l'URL (`/fr/…`, `/en/…`, `/` redirige selon `Accept-Language`), traductions chargées côté serveur, `hreflang` et `canonical` sur chaque page | chaque langue est indexée ; rien ne dépend d'un cookie ni du JavaScript |
| Animation | CSS et Web Animations (tracé en `stroke-dashoffset`, apparitions), `prefers-reduced-motion` respecté ; pas de GSAP ni de framer-motion | aucune bibliothèque d'animation dans le bundle de la landing |
| Données | API Widoo en lecture (#239), appelée côté serveur uniquement, jamais depuis le navigateur | pas de clé ni de CORS côté client, cache maîtrisé |
| Hébergement | Vercel (compte d'Ilan, offre gratuite), projet relié au dépôt GitHub, dossier racine `apps/web` ; production sur `widooapp.com` depuis `main`, `www.widooapp.com` redirigé ; CDN de Vercel pour `/_next/static`, images et pages mises en cache (choix d'Ilan du 2026-10-20, D-106, à la place de Cloud Run) | mise en ligne à chaque fusion sans image ni script de déploiement, préversion par PR, CDN inclus |
| Mesure | clics vers les stores et ouvertures `/r/` comptés sans cookie (événement serveur vers PostHog, sans identifiant persistant) ; pas de GTM, pas de bannière de consentement | décision d'Ilan du 2026-09-28 |
| Erreurs | Sentry (projet web) ; `error.tsx` dessiné (#187) ; `not-found.tsx` : page introuvable légère (E-21, D-074), statut 404, `noindex` | |

## Rendu et cache

- **Landing** : générée statiquement par langue ; blocs de données (parcours d'exemple, notes, avis) revalidés toutes les heures (ISR) et à la demande par l'API quand l'équipe change la sélection.
- **`/r/:id`** : rendu serveur, mis en cache 5 minutes ; revalidation à la demande quand le parcours est modifié, dépublié ou retiré ; `Cache-Control` public pour les parcours publics, `private, no-store` pour un lien privé (`share_token`). Un identifiant inconnu rend l'encart « Ce parcours n'est plus disponible » puis la landing, avec un statut 404 (E-21, D-068) ; toute autre adresse inconnue rend la page introuvable (`not-found.tsx`, D-074). Parcours Premium : pastille et ligne Premium, étapes 2 à 4 sans leur nom (l'API du site ne les envoie pas, #239). La page lit la fiche avec `?trips=estimated` : nos estimations seules, aucun appel à Mapbox, réponse cachable 5 minutes, sa carte ne montrant jamais le détail des étapes ; un parcours retiré (410 `route_removed`) rend le même encart « Ce parcours n'est plus disponible », sans lire `details.near` (D-093, [API › Fiche parcours](API#fiche-parcours)).
- **Pages légales** : statiques, revalidées quand `GET /legal/:doc` change de version.
- **Images** : `next/image` (AVIF, WebP, tailles adaptées), photos des parcours servies depuis Cloud Storage via le CDN ; images décoratives en SVG en ligne.
- **Polices** : Plus Jakarta Sans via `next/font` (auto-hébergée, sous-ensembles latins, `display: swap`), deux graisses (500, 800).

## Page d'un partenaire (`/p/:slug`)

> **Statut :** 🟡 Brouillon · décision du chef de projet, par délégation d'Ilan, le 2026-11-03 (D-116, D-121, D-122, [#347](https://github.com/Inprogress-Agency/widoo-app/issues/347)) · pas de planche : gabarit de [E-21](Ecrans#e-21--site-widooapp-landing-et-lien-dun-parcours)

Page d'un partenaire B2B ([Admin-Web › A-10](Admin-Web#a-10--partenaires-b2b)), rendue côté serveur comme `/r/`, en français et en anglais (`/p/<slug>` redirige vers la langue du navigateur), qui lit `GET /public/partners/:slug`.

- **Contenu, dans l'ordre :** en-tête du site ; « Les sorties choisies par {nom} », puis « Des parcours tout prêts, à suivre avec l'app Widoo. » ; les parcours choisis dans A-10, dans leur ordre, avec la carte de `/r/` (Premium compris), chacune vers `/r/<id>?src=b2b-<slug>` ; le bandeau final de la landing vers `/app?src=b2b-<slug>` ; pied de page.
- **Règles :** page servie à un partenaire actif seulement ; toute autre réponse de l'API (inconnu, prospect, suspendu, résilié) donne la page introuvable (D-074) ; en `noindex`, car elle s'adresse aux clients du partenaire, pas aux moteurs, et jamais dans le sitemap (D-121) ; ouvertures comptées sans cookie par `partner_page_opened`, avec `partner` = le slug, sans préfixe, les liens de la page portant la source `b2b-<slug>` ([Analytics › Site](Analytics#site-événements-serveur-sans-cookie), D-122).

## Référencement

- `lib/seo.ts` : un constructeur de métadonnées (titre 50 à 60 caractères, description 110 à 160, `canonical`, `alternates.languages`, Open Graph, Twitter), repris du modèle.
- Données structurées JSON-LD : `Organization` (Inprogress Agency, éditeur), `WebSite`, `MobileApplication` (iOS et Android, liens des stores) ; sur `/r/:id` public, `TouristTrip` ou `ItemList` des étapes sans leur détail (parcours Premium : départ seul nommé, D-074).
- `sitemap.ts` (landing, pages légales, `/r/` des parcours publics, par langue) et `robots.ts` ; `/r/` d'un parcours privé et `/p/:slug` d'un partenaire en `noindex` (D-121).
- Image Open Graph de `/r/:id` générée à la volée (`ImageResponse`) : photo, titre, durée, budget, logo.
- Middleware : domaine canonique (redirige `www` et l'ancien domaine en 308), redirection de langue sur `/`, en-têtes de sécurité (CSP stricte, HSTS, `X-Content-Type-Options`, `Referrer-Policy`).

## Liens universels et redirections

- `/.well-known/apple-app-site-association` et `/.well-known/assetlinks.json` servis par le site (#241) à la racine de `widooapp.com`, sans redirection et en `application/json` (le routage du site laisse passer `/.well-known/` sans redirection de langue ni de domaine). Les liens partagés par l'app ne pointent que vers `widooapp.com`, jamais vers `www`.
- `/app` : redirige vers l'App Store ou Google Play selon le téléphone, vers la landing sur ordinateur.
- `/u/:id` (profil partagé) : redirige vers `/app` ; `/u/*` déclaré avec `/r/*` dans les fichiers `.well-known` (D-117, [#427](https://github.com/Inprogress-Agency/widoo-app/issues/427)).
- Paramètre `src` conservé de `/r/` jusqu'au store pour la mesure et le lien différé (#234).

## Architecture des fichiers (reprise du modèle)

- `app/[locale]/` : routes seulement (pages fines, métadonnées) ; `app/r/[id]/`, `app/app/`, `app/.well-known/`.
- `containers/` : assemblage d'une page ; `components/` : blocs réutilisables (`sections/`, `ui/`) ; `lib/` : seo, api, analytics, i18n ; `config/` : constantes du site (domaine, liens des stores, par variable d'environnement) ; `messages/fr`, `messages/en` : textes.
- Règles (à reprendre dans `apps/web/AGENTS.md`) : composants serveur par défaut, `'use client'` seulement pour l'interactif (questions, sélecteur de langue) ; aucun texte en dur, clés de traduction en notation pointée ; aucune couleur en dur ; alias `@/` ; aucune requête réseau depuis un composant client.

## Budgets et contrôles de qualité

- Landing au téléphone (4G simulée) : LCP < 2,5 s, CLS < 0,1, INP < 200 ms ; JavaScript envoyé < 100 Ko compressés ; Lighthouse ≥ 90 en performance, accessibilité, bonnes pratiques et référencement.
- CI : lint, typecheck, build, Lighthouse CI sur la landing et un `/r/` de démonstration, test des fichiers `.well-known`, vérification qu'aucun cookie n'est déposé.
- Préversion par PR (déploiement Vercel, lien posté sur la PR) pour relire sur téléphone.

## Écarts avec le modèle (inprogress-landing-v2)

- Retirés : Redux, RTK Query et redux-persist (inutiles pour un site sans état) ; styled-components (coût à l'exécution, incompatible avec les composants serveur) ; GTM et Axeptio (pas de cookie) ; `@vercel/speed-insights` (pas de mesure de plus sans décision, même sur Vercel, D-106) ; langue par cookie et i18next côté client (remplacés par la langue dans l'URL) ; JavaScript (TypeScript strict).
- Gardés : App Router, découpage routes / containers / components / config / lib, constructeur de métadonnées et JSON-LD, `sitemap`, `robots`, middleware de domaine canonique, pages d'erreur, formats d'image AVIF et WebP, fichier `AGENTS.md` de règles et contrôles de qualité avant fusion.

## Montée en charge

Vercel monte en charge selon le trafic et sert la landing par son CDN. Les pages `/r/` interrogent l'API à chaque ouverture, sans cache, tant que l'API ne sait pas purger un parcours retiré (relecture du 2026-10-14) : un pic de trafic sur un lien partagé touche l'API (D-106, à reporter avant de brancher `WIDOO_API_URL`). Pour une nouvelle ville, les pages `/r/` et la landing ne changent pas ; une page par ville (`/fr/lyon`) s'ajoute avec le même gabarit.
