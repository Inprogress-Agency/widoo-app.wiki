# Écrans

> **Statut :** 🟡 Brouillon · **Màj :** 2026-09-23 · **Tickets :** —

Cette page est le miroir textuel des maquettes réalisées dans Claude Design. Chaque écran porte un identifiant stable (`E-xx` pour le mobile, `A-xx` pour l'admin web) utilisé dans les parcours utilisateurs, les tickets et les noms de routes. Quand une maquette change, cette page change, puis une entrée est ajoutée au [Design-Changelog](Design-Changelog).

Référence visuelle validée : accueil E-01 (2026-09-22), résultats E-04 (2026-09-23), recherche E-02 et filtres E-03 (planches du 2026-09-23) ([vue carte](design/E-01/2026-09-22-vue-carte.png), [sheet remontée](design/E-01/2026-09-22-sheet-sections.png), [tap sur un parcours](design/E-04/2026-09-22-tap-parcours.png), [composants](design/composants/2026-09-23-composants.png), [recherche](design/E-02/2026-09-23-saisie.png), [filtres](design/E-03/2026-09-23-panneau.png), [composants recherche et filtres](design/composants/2026-09-23-composants-recherche-filtres.png), [Claude Design](https://claude.ai/artifact/8xdbKyHFehTvkynTLa8JW6)). La maquette de 2025 ([design-proto.png](concept/design-proto.png)) n'est plus une référence.

## Navigation

Trois onglets : Accueil, Parcours, Profil. Bouton flottant Créer sur l'accueil. Les fiches et l'éditeur s'ouvrent en modales plein écran au-dessus des onglets (expo-router : groupe `(tabs)` et routes modales).

## Mobile

### E-01 — Accueil
> 🟢 Validé le 2026-09-22, révisé le 2026-09-22 (D-004) et le 2026-09-23 (D-010) · [maquette](design/E-01/2026-09-22-vue-carte.png) · [sheet remontée](design/E-01/2026-09-22-sheet-sections.png) · [sections quand il pleut](design/E-01/2026-09-23-sections-pluie.png) · [zone choisie](design/E-01/2026-09-23-zone-choisie.png) · [filtres appliqués](design/E-01/2026-09-23-filtres-appliques.png) · [texte 150 %](design/E-01/2026-09-23-texte-150-accueil.png) · [composants](design/composants/2026-09-23-composants.png) · [Claude Design](https://claude.ai/artifact/8xdbKyHFehTvkynTLa8JW6)
- **Rôle :** écran principal, découverte autour de l'utilisateur. La carte occupe tout l'écran ; les résultats vivent dans une bottom sheet à trois crans organisée en sections (E-04). Il n'y a plus de vue liste séparée ni de bascule carte / liste. À l'ouverture, aucun parcours n'est sélectionné.
- **Barre du haut (flottante sur la carte) :** avatar (ou bouton connexion), « Bonjour {prénom} » avec, en dessous, la position courante et la météo sur la même ligne (icône épingle, « Paris 10e · République · ☀ 22 °C »), bouton notifications rond à droite. Ni logo ni wordmark dans l'interface.
- **Recherche :** pilule blanche « Qu'est-ce qu'on fait aujourd'hui ? » avec le bouton filtres intégré à droite (disque gris clair, badge bleu du nombre de filtres actifs). Tap sur la pilule : recherche E-02 ; tap sur le bouton filtres : panneau E-03.
- **Chips (une seule rangée défilante, 36 px, texte 13, zone tactile 44 px) :** Gratuit, puis les publics (Couple, Solo, Famille…), puis Extérieur (icône banc), puis les ambiances (Culture, Nature, Gastronomie…) aux teintes de leur famille ; chip active en encre avec coche ; mêmes icônes que dans le panneau E-03. Plus de chip météo ni de bandeau météo : la météo pilote une section de la sheet.
- **Carte :** bord à bord, style clair ; marqueur = vignette photo du parcours (coins arrondis, liseré blanc) + étiquette de durée blanche en heures (« 7 h », jamais « Journée ») ; bouton « Rechercher dans cette zone » (pilule blanche) et recentrage (disque blanc) juste au-dessus de la sheet. Le tap sur un marqueur est décrit dans E-04.
- **Bottom sheet :** au repos, 120 px visibles au-dessus de la barre d'onglets : poignée, titre de section « À proximité » avec sous-titre fin « N parcours », lien « Voir tout » en bleu, début du carrousel de cards. Remontée : les sections s'empilent (À proximité, toujours en tête ; la section météo ; Les Signature Widoo ; …), chacune avec titre, sous-titre, « Voir tout » et un carrousel horizontal de cards ; « Voir tout » ouvre la liste complète de la section (E-04). Les sections suivent les composantes de la recommandation (proximité, contexte, Signature, fraîcheur).
- **Zone choisie, filtres appliqués, météo (2026-09-23 : [zone choisie](design/E-01/2026-09-23-zone-choisie.png), [filtres appliqués](design/E-01/2026-09-23-filtres-appliques.png), [pluie](design/E-01/2026-09-23-sections-pluie.png)) :**
  - Zone choisie dans E-02 : la carte se recadre sur la zone (environ 3 km) sans épingle ni marqueur de lieu ; la pilule affiche la zone en gras avec une croix qui ramène « autour de moi » ; la section devient « Autour de Canal Saint-Martin · 18 parcours » ; pas de « Rechercher dans cette zone » (la recherche vient d'être faite), recentrage conservé ; la ligne de position reste celle de l'utilisateur.
  - Filtres appliqués depuis E-03 : les filtres actifs passent en tête de la rangée de chips (encre et coche), les autres suivent ; badge du bouton filtres au nombre de filtres ; sous-titre de section « 9 parcours · 3 filtres » ; un tap sur une chip active la retire sans rouvrir le panneau.
  - Météo : « À proximité » reste toujours la première section ; la section météo vient en deuxième. Beau temps : « Parfait sous ce soleil · Extérieur · 22 °C ». Pluie : « À l'abri de la pluie · Intérieur · pluie cet après-midi », parcours majoritairement en intérieur. Temps neutre : pas de section météo. La ligne de position affiche l'icône du temps (soleil jaune, nuage de pluie bleu) et la température.
- **Card de parcours (carrousel, 270 px, hauteur fixe 348 px) :** photo en tête avec note (étoile jaune) en pastille blanche et favori en disque blanc ; Vérifié (pastille verte translucide) et Signature (pastille corail translucide) posés sur la photo ; titre sur deux lignes au plus ; ligne ambiance (point de couleur) · arrondissement · quartier ; ligne créateur (avatar 22 px et « Par {prénom} », logo Widoo et « Par Widoo » pour les parcours de l'équipe, appui → E-16) ; budget en chiffre clé (« 25 € par pers. », « Gratuit pour tous ») ; tags durée (horloge) et distance (marche). Variante liste 358 px, hauteur 388, tag public en plus.
- **Barre d'onglets :** pilule blanche flottante avec une légère ombre portée (seule ombre autorisée dans l'app), onglets Accueil / Parcours / Profil en disques gris clair à icônes pleines, onglet actif en pilule noire libellée avec l'icône en bleu Widoo.
- **Texte système à 150 % :** la météo passe seule sur une deuxième ligne sous la position ; placeholder court « Qu'est-ce qu'on fait ? » ; chips, pilules et compteur plafonnés à 1,3 (le compteur reste rond) ; cards à hauteur libre ; sheet au repos relevée pour garder l'en-tête de section entier. Règles complètes : [Direction-Artistique › Accessibilité](Direction-Artistique#accessibilité--règles-pour-le-code).
- **États (maquettés le 2026-09-23 : [chargement](design/E-01/2026-09-23-etat-chargement.png), [aucun résultat](design/E-01/2026-09-23-etat-aucun-resultat.png), [erreur](design/E-01/2026-09-23-etat-erreur.png), [hors connexion](design/E-01/2026-09-23-etat-hors-connexion.png), [géolocalisation refusée](design/E-01/2026-09-23-etat-sans-position.png)) :** tous les messages vivent dans la sheet, jamais en bandeau sur la carte ni en toast.
  - Chargement initial : carte sans marqueurs, sheet au repos avec le titre de section et « Recherche autour de vous… », trois squelettes de card gris chaud aux cotes exactes de la card (blocs #E8E7E2 sur #F6F5F1, léger balayage animé) ; `aria-busy` sur le carrousel.
  - Aucun résultat : la sheet monte (haut à 470 px) et remplace les sections par un message centré : icône carte + loupe dans un disque gris chaud de 56 px, titre « Aucun parcours par ici avec ces filtres » (« Aucun parcours par ici » sans filtre actif), texte d'explication, bouton bleu « Élargir la zone » (rayon × 2), lien bleu « Retirer les N filtres » quand des filtres sont actifs. Zone et recentrage masqués.
  - Erreur de chargement : même gabarit, icône nuage barré, « Impossible de charger les parcours », « Vérifiez votre connexion puis réessayez. », bouton « Réessayer ». Sans connexion et sans cache : titre « Pas de connexion ».
  - Hors connexion avec cache : les derniers résultats chargés restent (marqueurs et cards) ; bandeau gris chaud de 40 px sous la poignée, icône wifi barré, « Hors connexion · résultats du 22 sept. à 14:02 ». Zone et recentrage masqués.
  - Géolocalisation refusée : carte centrée sur Paris, ligne de position « Paris · position désactivée » (épingle barrée), même bandeau avec « Position désactivée · autour de Paris » et le lien « Activer » (demande système, ou Réglages si déjà refusée), sous-titre « N parcours · Paris », cards sans tag de distance, tri sans composante distance. Zone et recentrage conservés.
  - Carte déplacée : bouton « Rechercher dans cette zone » (validé avec E-01).
- **Comportement :** la zone et les filtres sont conservés quand la sheet monte ou descend ; la sélection d'un parcours et l'échange carte ↔ sheet sont spécifiés dans E-04.

### E-02 — Recherche géographique
> 🟡 Planches 1 et 2 du ticket #70 validées le 2026-09-23 (recherche, zone choisie ; restent les états et le contrôle accessibilité avant 🟢) · [champ vide](design/E-02/2026-09-23-champ-vide.png) · [saisie](design/E-02/2026-09-23-saisie.png) · [aucun résultat](design/E-02/2026-09-23-aucun-resultat.png) · [zone choisie](design/E-01/2026-09-23-zone-choisie.png) · [composants](design/composants/2026-09-23-composants-recherche-filtres.png) · [Claude Design](https://claude.ai/artifact/8xdbKyHFehTvkynTLa8JW6)
- **Rôle :** choisir une zone (quartier, arrondissement, station, ville) pour y voir les parcours, ou retrouver un parcours par son titre. Widoo cherche des parcours dans une zone : aucune adresse ni aucun lieu isolé n'est proposé, aucune épingle de lieu n'est posée sur la carte.
- **Ouverture :** tap sur la pilule de recherche de l'accueil : la sheet monte au cran plein, le champ prend le focus et le clavier s'ouvre ; chips et sections disparaissent. Champ gris chaud de 48 px (loupe, texte indicatif « Quartier, station ou parcours », croix d'effacement pendant la saisie) et lien bleu « Annuler », qui redescend la sheet au cran précédent sans rien changer. Défiler masque le clavier.
- **Champ vide :** « Recherches récentes » (zones, 10 au plus, stockées sur le téléphone, croix pour en retirer une, lien « Tout effacer »), puis « Parcours consultés récemment » (les 3 derniers : vignette 44 px, titre, point d'ambiance · quartier · note).
- **Saisie (debounce 300 ms) :** deux groupes. « Zones » d'abord : quartiers, arrondissements, stations, villes (géocodage limité à la France, sans adresse ni point d'intérêt), chaque ligne avec une icône carte, le type, l'arrondissement et le nombre de parcours (« Quartier · Paris 10e · 18 parcours »). Puis « Parcours » dont le titre ou les tags correspondent (2 ou 3 lignes et le lien « Voir les N parcours »). La partie tapée est en gras. Tap sur un parcours : fiche E-05.
- **Aucun résultat :** message centré (icône carte et loupe dans un disque gris chaud), « Aucune zone ni parcours pour « {saisie} » », aide « Cherchez un quartier, un arrondissement, une station ou le nom d'un parcours. » Pas de bouton : on corrige la saisie.
- **Zone choisie :** la sheet redescend au repos et la carte se recadre sur la zone (environ 3 km) ; seuls les parcours de la zone s'affichent, sans épingle. La zone s'affiche dans la pilule de l'accueil (détail dans E-01) et entre dans les recherches récentes.
- **Lecteur d'écran :** groupes annoncés comme titres ; ligne de zone « {zone}, {type}, {arrondissement}, N parcours » ; croix « Retirer {zone} de l'historique » ; ligne de parcours « Parcours {titre}, {ambiance}, {quartier}, note {note} sur 5 ».

### E-03 — Filtres complets
> 🟡 Planche 2 du ticket #70 validée le 2026-09-23 (panneau, compteur, zéro résultat, accueil filtré ; restent les états et le contrôle accessibilité avant 🟢) · [panneau](design/E-03/2026-09-23-panneau.png) · [compteur en calcul](design/E-03/2026-09-23-compteur-calcul.png) · [aucun parcours](design/E-03/2026-09-23-aucun-parcours.png) · [accueil filtré](design/E-01/2026-09-23-filtres-appliques.png) · [composants](design/composants/2026-09-23-composants-recherche-filtres.png) · [Claude Design](https://claude.ai/artifact/8xdbKyHFehTvkynTLa8JW6)
- **Rôle :** combiner tous les critères. Taxonomie et logique de combinaison : [Filtres-et-Recherche](Filtres-et-Recherche).
- **Ouverture :** tap sur le bouton filtres de la pilule de recherche. Sheet modale presque plein écran (haut à 60 px), voile encre à 40 %. En-tête collé : « Filtres » et « N actifs » en gris, bouton fermer rond de 44 px, filet bas.
- **Groupes :** Public, Budget par personne, Durée, Déplacement, Ambiance, Conditions, chacun avec son titre (17 px, 800) et ses chips de 36 px qui passent à la ligne ; plusieurs choix possibles dans chaque groupe. Budget en montants (Gratuit, Jusqu'à 25 €, 25 à 70 €, Plus de 70 €) et durée en heures (Jusqu'à 2 h 30, 2 h 30 à 5 h, 5 à 12 h, Plus de 12 h) ; des curseurs pourront remplacer ces deux groupes plus tard.
- **Icônes des chips :** une icône par valeur, sauf Budget et Durée où le montant et les heures suffisent. Culture, Nature, Shopping et Gastronomie reprennent le glyphe et la teinte de leur famille sur la carte (colonnes sur prune, arbre sur vert, sac sur violet `#ECE7F8` / `#5A3FA8`, couverts sur corail), comme sur l'accueil. Les autres valeurs sont en gris chaud avec une icône encre : Solo (personne), Couple (cœur), Famille (deux personnes), Entre amis (trois personnes), Dog friendly (patte), Kids friendly (ballons), À pied (marcheur), Vélo, Métro, Voiture, Romantique (tulipe), Insolite (étincelle), Instagrammable (appareil photo), Détente (fauteuil), Sportif (haltère), Sans réservation (calendrier barré), Accessible PMR (fauteuil roulant), Intérieur (maison), Extérieur (banc), Beau temps (soleil), Jour de pluie (nuage de pluie). Chip active : encre, la coche remplace l'icône.
- **Barre collée en bas :** lien souligné « Réinitialiser » et bouton bleu « Voir N parcours » (52 px) ; le nombre est recalculé à chaque tap (requête `count`, debounce 300 ms). Le bouton applique les filtres, ferme le panneau et filtre l'accueil (E-01). Fermer sans appliquer garde les filtres d'avant l'ouverture.
- **Compteur en calcul :** le bouton garde sa place et sa couleur, affiche un spinner et « Calcul en cours », et reste utilisable (un tap applique, l'accueil se charge avec ses squelettes).
- **Aucun parcours :** bouton gris désactivé « Aucun parcours » ; au-dessus, dans la barre, « Aucun parcours ne réunit tous ces critères. Essayez de retirer : » puis jusqu'à trois filtres actifs, chacun avec le nombre de parcours qu'il ferait regagner (« × Plus de 12 h +12 »), du plus au moins utile ; un tap retire le filtre et relance le calcul. Côté API : un comptage « tous les filtres sauf un » pour chaque filtre actif.
- **Lecteur d'écran :** panneau en `dialog` « Filtres, N actifs » ; chaque groupe en `fieldset` avec sa légende ; chips en boutons à bascule (`aria-pressed`) ; bouton en `aria-busy` pendant le calcul, puis annonce du nouveau total ; suggestion « Retirer {filtre}, N parcours de plus ».

### E-04 — Résultats (bottom sheet, sélection sur la carte, liste « Voir tout »)
> 🟢 Validé le 2026-09-23 (planches 1 à 4 : sheet à trois crans, tap sur un parcours, tap sur une étape, liste « Voir tout » et tri, états, contrôle accessibilité) · [tap parcours](design/E-04/2026-09-22-tap-parcours.png) · [tap étape](design/E-04/2026-09-22-tap-etape.png) · [mi-hauteur](design/E-04/2026-09-22-sheet-mi-hauteur.png) · [plein](design/E-04/2026-09-22-sheet-plein.png) · [Voir tout](design/E-04/2026-09-22-voir-tout.png) · [sheet de tri](design/E-04/2026-09-22-voir-tout-tri.png) · [tri sans position](design/E-04/2026-09-22-voir-tout-tri-sans-position.png) · [Voir tout, chargement](design/E-04/2026-09-23-voir-tout-chargement.png) · [aucun résultat](design/E-04/2026-09-23-voir-tout-aucun-resultat.png) · [erreur](design/E-04/2026-09-23-voir-tout-erreur.png) · [page suivante](design/E-04/2026-09-23-voir-tout-page-suivante.png) · [texte 150 %, tap](design/E-04/2026-09-23-texte-150-tap-parcours.png) · [texte 150 %, Voir tout](design/E-04/2026-09-23-texte-150-voir-tout.png) · [contrôle accessibilité](design/E-04/2026-09-23-controle-accessibilite.png) · [Claude Design](https://claude.ai/artifact/8xdbKyHFehTvkynTLa8JW6)
- **Rôle :** résultats de la zone affichée sous la carte, en sections ; sélection d'un parcours depuis la carte ; liste complète d'une section.
- **Trois crans de la sheet (@gorhom/bottom-sheet) :** repos (120 px au-dessus de la barre d'onglets : poignée, en-tête « À proximité · N parcours · Zone », début du carrousel) ; mi-hauteur (haut à 296 px : sections empilées) ; plein (sous la barre d'état : la barre du haut est couverte, la pilule de recherche et la rangée de chips passent dans la sheet, épinglées en tête, recherche en gris chaud sur blanc, disque filtres blanc). Zone et filtres conservés à chaque cran.
- **Tap sur un parcours (marqueur) :** la carte se recadre sur le parcours ; le marqueur photo disparaît, remplacé par une tooltip encre ancrée sur l'étape 1 (le départ) ; le tracé bleu et les étapes s'affichent. La sheet revient au repos et son contenu devient le résumé du parcours : vignette, titre, ambiance · quartier, créateur, note, prix, tags durée et distance, bouton bleu « Voir le parcours ». « Rechercher dans cette zone » et le recentrage sont masqués pendant la sélection. Tap sur un autre marqueur : on passe à l'autre parcours. Tap ailleurs sur la carte : tooltip fermée, tracé retiré, sheet de retour sur la recommandation.
- **Tooltip (un seul gabarit, une seule ouverte à la fois) :** bulle encre #14171F de 260 px avec flèche vers le point ; titre = nom du parcours (deux lignes max) et note (étoile jaune) à droite ; ligne d'étape = photo du lieu (48 px, rayon 10), nom du lieu, « Étape i/n · catégorie · durée sur place » ; bouton « Voir plus » en pilule blanche pleine largeur. « Voir plus » et « Voir le parcours » ouvrent la fiche E-05 (à l'étape concernée pour une étape).
- **Étapes sur la carte :** l'étape 1 est le départ, les suivantes 2, 3, 4… ; chaque étape est une pastille de 28 px (34 px quand elle est tapée), liseré blanc, couleur de famille et icône de catégorie (`places.category`) : Gastronomie #F2592A (restaurant couverts, café tasse, bar verre, boulangerie pain) ; Culture #7A2A4A (musée colonnes, galerie cadre, monument tour) ; Nature #2A8A62 (parc arbre, point de vue sommets, balade marcheur) ; Shopping #5A3FA8 (boutique sac) ; Loisirs #128A87 (activité éclair, spectacle billet) ; Autre #5F6B80 (épingle). Toutes ≥ 3:1 sous l'icône blanche. Tap sur une étape : sa tooltip s'ouvre (même gabarit), le parcours reste sélectionné et la sheet garde le résumé.
- **Liste « Voir tout » :** route de la pile Accueil (barre d'onglets conservée), retour sans perdre l'état de la sheet (#62). En-tête : bouton retour en disque gris clair, grand titre de la section (« À proximité », 26 px), sous-titre « Autour de République · rayon 2 km » (« Autour de Paris » sans position). Ligne épinglée au défilement, sous l'en-tête, avec un filet bas : nombre de parcours à gauche (« 24 parcours »), pilule de tri à droite (36 px gris chaud, icône tri, libellé du tri courant, chevron). Liste verticale de cards 358 px (variante liste, tag public), pas de 12, défilement infini.
- **Sheet de tri :** ouverte par la pilule, voile encre à 40 %, sheet blanche « Trier par », groupe radio : Recommandé (« Proximité, qualité et contexte du moment »), Distance (« Du plus proche au plus loin »), Durée (« Du plus court au plus long »), Note (« Les mieux notés d'abord ») ; radio cochée en bleu ; le choix s'applique immédiatement, ferme la sheet et se mémorise pour la session. Sans position : « Distance » reste visible mais grisée, avec le lien « Activez la localisation pour trier par distance » qui ouvre la demande de position ; Recommandé se calcule sans composante distance. La forme « tri en rangée de chips » a été écartée.
- **États de « Voir tout » :** chargement (ligne épinglée « Recherche… », trois squelettes 358) ; aucun résultat (« 0 parcours », message centré avec « Élargir la zone » et « Retirer les N filtres ») ; erreur (« — », message avec « Réessayer ») ; page suivante (défilement infini : la liste a défilé, le grand titre est parti, la ligne épinglée reste collée sous la barre d'état, ligne de 56 px en bas avec un anneau bleu et « Chargement… ») ; fin de liste sans indicateur.
- **Texte système à 150 % :** cards à hauteur libre alignées sur la plus haute, tags sur deux rangées, pilules à hauteur minimale, composants denses plafonnés à 1,3 ; la tooltip se réduit au nom et à la note et la carte se recadre sur le tracé ; le résumé remonte « Voir le parcours » sous le titre et le créateur, l'étape, le prix et les tags se lisent en faisant défiler la sheet. Règles complètes : [Direction-Artistique › Accessibilité](Direction-Artistique#accessibilité--règles-pour-le-code).
- **Lecteur d'écran :** marqueur « {titre}, {durée} » ; étape « Étape i sur n, {lieu}, {catégorie}, sélectionnée » ; tooltip en `dialog` nommé « Parcours {titre}, étape i sur n, {lieu} » ; résumé en région « Parcours sélectionné » ; messages d'état en `status` ; squelettes en `aria-busy`.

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
