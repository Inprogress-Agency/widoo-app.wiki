# Direction artistique

> **Statut :** 🟡 Brouillon · **Màj :** 2026-09-23 · **Tickets :** —

Les maquettes et le design system vivent dans Claude Design. Cette page fixe les intentions et les contraintes ; elle ne remplace pas les maquettes.

## Palette de travail

| Rôle | Valeur | Usage |
|---|---|---|
| Bleu principal | `#5A7FCF` | actions, logo, sélection |
| Fond | `#FAF9F6` | fonds d'écran, cartes |
| Bleu clair | `#BFD7EA` | surfaces secondaires, eau sur la carte |
| Accent chaud | à définir dans Claude Design | contraste, ambiance Gastronomie, marqueurs sélectionnés |

Une couleur complémentaire chaude est requise pour éviter une interface monochrome et donner de la personnalité. Chaque ambiance reçoit une couleur de chip cohérente avec la palette (la maquette utilise un orange pour Gastronomie).

## Ton

Moderne, accessible, chaleureux, lifestyle, urbain, premium sans être luxueux, visuel sans être décoratif. Éditorial et émotionnel dans la présentation des parcours : photos grandes, titres qui donnent envie, descriptions qui racontent.

## Interdits

Look agence de voyage, guide touristique institutionnel, application de randonnée, réseau social générique, SaaS ou dashboard (pour l'app mobile ; l'admin web peut être sobre et fonctionnel).

## Carte

Style Mapbox personnalisé : fond clair désaturé, eau en bleu clair de la palette, voirie discrète, noms de quartiers en capitales légères, aucun POI tiers (les seuls marqueurs sont ceux de Widoo). Marqueurs : vignette photo arrondie avec pointe, étiquette de durée en dessous, état sélectionné agrandi avec bordure principale.

## Composants à définir dans Claude Design

Chips de filtre (défaut, actif, avec compteur), carte de résultat, en-tête de fiche, bloc d'infos clés, timeline, carte d'étape, bloc de vérification (« Vérifié il y a 12 jours · Toujours ouvert ? »), bandeau météo, bandeau d'alerte lieu signalé, feuille de connexion, éditeur d'étape, avertissements de cohérence, états vides.

## Accessibilité — règles pour le code

Validées par Ilan le 2026-09-23 avec la planche « Contrôle accessibilité » (ticket #79). Elles s'appliquent à tout écran mobile ; le tableau des contrastes et des libellés de référence est sur le canevas Claude Design et dans [design/composants](design/composants/2026-09-23-composants.png) ; celui de la recherche et des filtres dans [design/composants](design/composants/2026-09-23-controle-accessibilite-recherche-filtres.png) (ticket #70) ; celui de la fiche parcours dans [design/composants](design/composants/2026-09-23-controle-accessibilite-fiche.png) (ticket #71).

**Taille de texte (Dynamic Type, `fontScale`)**
- Tout texte suit le réglage système (`allowFontScaling`, valeur par défaut). Aucune hauteur fixe sur un composant qui contient du texte : cards, boutons, bandeaux, lignes de liste prennent la hauteur de leur contenu ; un carrousel aligne ses cards sur la plus haute ; les tags passent sur deux rangées.
- Plafond `maxFontSizeMultiplier={1.3}` sur les composants denses, posé dans les composants de base du design system : chips, barre d'onglets, étiquettes de marqueurs, compteur de filtres (reste rond, 26 px max), pilule de tri, pastilles sur photo (note, favori, Vérifié, Signature, Premium, Privé, compteur de photos), tuiles d'infos et barre collée de la fiche parcours.
- Deux reflows seulement, à partir de `PixelRatio.getFontScale() >= 1.3` (hook `useFontScale()`) : la tooltip de la carte se réduit au nom du parcours et à la note ; le résumé de parcours remonte « Voir le parcours » sous le titre et le créateur, l'étape, le prix et les tags passant en dessous. Rien d'autre ne branche sur `fontScale`.
- Objectif de recette : 150 % (xxxLarge) sans troncature d'un texte essentiel (titre, prix, durée, distance, étape, messages d'état). Le placeholder de recherche peut se raccourcir en « Qu'est-ce qu'on fait ? » sur l'accueil et en « Zone ou parcours » dans la recherche (E-02).
- Deux actions côte à côte (« Réinitialiser » + bouton principal du panneau de filtres) : rangée en `flexWrap: 'wrap-reverse'`, bouton `flexBasis: 220` ; à grande taille le bouton passe au-dessus en pleine largeur, sans branche sur `fontScale` (ce n'est pas un reflow au sens de la règle ci-dessus). Test : Réglages › Accessibilité › Taille du texte, curseur au maximum, avec et sans « Tailles plus grandes ».

**Contrastes**
- Texte ≥ 4,5:1, composants et icônes porteuses de sens ≥ 3:1 (WCAG 2.2). Sur gris chaud `#F6F5F1`, un lien ou un texte bleu utilise le bleu encre `#3A4FA8`, jamais `#4E74C8` (4,1:1). Contour d'un contrôle non coché : `#7F8A9C`. Alerte (lieu signalé) : ambre foncé `#8C5A00` (5,87:1 sur blanc, 5,36:1 sur ambre pâle `#FFF4D6`), jamais l'ambre `#F5B301` en texte (1,85:1). Signature (parcours de l'équipe Widoo) : pastille bleu encre `#3A4FA8` sur bleu pâle `#E4ECFA` (6,17:1), plus de corail. Premium : pastille encre à 86 % avec « Premium » en blanc et couronne dorée `#F5B301` (l'or seulement en icône, jamais en texte) ; bouton « Débloquer avec Premium » encre ; couronne distincte du sceau de Vérifié et de l'étincelle d'Insolite.
- Décoratifs, hors exigence : étoile jaune (la note est le chiffre), poignée de sheet, filets, squelettes.
- Jamais d'information portée par la couleur seule : chip active = fond encre + coche ; étape = couleur + icône de catégorie ; favori = cœur plein ; Vérifié et Signature = pastille avec texte ; note d'un avis = étoile + chiffre (« ★ 5 »), jamais des étoiles seules.

**Lecteur d'écran (VoiceOver, TalkBack)**
- Chaque contrôle a un libellé (`accessibilityLabel`) et un rôle (`accessibilityRole`) ; une icône seule est libellée, une icône décorative est masquée (`accessibilityElementsHidden`, `importantForAccessibility="no"`). États annoncés par `accessibilityState` (`selected`, `checked`, `disabled`, `busy`).
- Une card est un seul élément accessible qui lit titre, ambiance, quartier, créateur, note, badges, prix, durée et distance, avec les actions « Ajouter aux favoris » et « Voir le profil du créateur » (`accessibilityActions`).
- Messages d'état et chargements annoncés (`accessibilityLiveRegion="polite"` sur Android, `AccessibilityInfo.announceForAccessibility` sur iOS) ; la sheet est un élément `adjustable` dont les crans se changent au balayage vertical ; la tooltip est un dialogue qui reçoit le focus et se ferme par le geste d'échappement.
- Zones tactiles ≥ 44 px : `hitSlop` sur les chips de 36 px et les petites pastilles.
- Ordre de lecture : barre du haut, recherche, chips, carte (marqueurs dans l'ordre du carrousel), sheet, barre d'onglets ; la barre d'état iOS est ignorée.

## Logo

Logo « W » validé ([logo.png](concept/logo.png)), déclinaison horizontale « widoo » avec pictogramme, comme sur la maquette. Icône d'app à produire en 1024 px, sans transparence.

## Références de ton (non de copie)

Google Maps pour la mécanique carte + bottom sheet ; Airbnb Expériences pour la présentation éditoriale ; Citymapper pour la lisibilité d'un trajet en étapes.
