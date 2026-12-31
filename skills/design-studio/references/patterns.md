# Références et décisions Design Studio

Ce guide approfondit les six références techniques initiales. Pour sélectionner une référence parmi les 13 sites, consulter [selection-and-score.md](selection-and-score.md). Aucun catalogue de composants à copier. Les liens officiels restent la source pour les détails et les API qui évoluent.

## 1. Direction visuelle : Design.dev

Source : https://design.dev/ (exemples, templates et outils de design/tokens).

- Avant de coder, poser une grille, une hiérarchie, la priorité des actions, une palette de rôles et une échelle d'espacement. Si le dépôt a déjà des conventions, les enrichir plutôt que créer un système parallèle.
- En général, pour un portail de travail, privilégier une navigation persistante compréhensible, des listes ou tables pour les tâches répétitives, et des sections clairement nommées. Pour une landing page, privilégier une proposition de valeur lisible, un visuel utile et une action primaire. Adapter à la marque, à la mission et au contexte.
- Un effet spectaculaire n'est pas une qualité à lui seul. Un bon détail visuel doit aider à reconnaître le métier (ex. progression d'une réunion, statut d'un flux documentaire, série de mesures), pas seulement décorer une tuile. Si des assets sont indispensables, les créer ou utiliser ceux disposant des droits appropriés.
- Si le projet est neuf et le format utile, documenter brièvement ses tokens, composants, couleurs et décisions dans un DESIGN.md local, plutôt que d'imposer un fichier nouveau à toute petite retouche.

## 2. Comportements : UI SDK

Source : https://ui-sdk.dev/ (documentation et démonstrations).

Partir d'un besoin d'interaction, non du nom d'un widget. Les exemples de primitives servent à distinguer popup (positionnement et fermeture), sélection, focus itinérant et recherche au clavier, réordonnancement, redimensionnement et virtualisation. Consulter la documentation de la version du framework avant une implémentation.

| Besoin | Contrôle / comportement à privilégier | Vérification |
|---|---|---|
| 2–5 choix connus, souvent utilisés (sauf choix du thème) | Boutons segmentés, radios ou onglets selon sémantique | Sélection visible sans couleur seule, flèches ou Tab selon le pattern |
| Thème Clair/Sombre/Système | **Un seul bouton iconographique cyclique**, soleil/lune/écran, sans menu ni contrôle segmenté; voir [theme-language.md](theme-language.md) | Chaque activation avance d'un mode; nom accessible, état actuel et persistance |
| Grande liste d'options | Combobox ou recherche avec clavier | Libellé accessible, typeahead, Escape, choix, état vide |
| Action risquée | Dialogue de confirmation si nécessaire | Focus initial logique, annulation, retour du focus, résultat réel |
| Plusieurs étapes | Progression et actions explicites | Pas de perte de saisie lors d'un retour; échec récupérable |
| Données denses | Table sémantique, tri et filtres visibles | Navigation clavier, en-têtes associés, libellés et pagination |
| Déplacement d'items | Drag-and-drop avec alternative clavier/boutons | Annonces, état de dépôt et possibilité de correction |
| Opération en cours | État pending visible, résultat confirmé ou erreur | Éviter double envoi, prise en compte des retours et reprise |

S'inspirer des comportements sans installer UI SDK si la stack actuelle fournit les équivalents. L'attribut ARIA seul ne rend pas une interaction accessible; utiliser les éléments natifs et tester l'action avec les outils disponibles. Pour un formulaire, préserver les valeurs au besoin et associer erreur au champ. Pour un média ou un indicateur audio, afficher un état compréhensible indépendamment du mouvement ou de la couleur.

## 3. Données : shadcn/ui Charts

Source : https://ui.shadcn.com/docs/components/chart (vérifier la variante et version Recharts du projet, ne pas appliquer de migration automatique).

- Valeur courante : un chiffre avec unité, période et contexte; une sparkline seulement si l'évolution est utile.
- Comparaison entre catégories : barres avec une base zéro quand la longueur encode la valeur; trier lorsque la comparaison prime.
- Tendance dans le temps : lignes, dates et intervalle explicites; éviter de relier les données manquantes de façon trompeuse.
- Répartition : barres empilées ou pourcentage si le total est défini; camembert/anneau seulement pour peu de catégories et des parts faciles à comparer.
- Tableau détaillé pour valeurs exactes et tri. Pour séries complexes, ne pas inventer de données ou omettre un écart négatif. Ne pas agréger sans dénominateur ni masquer le délai de mise à jour.
- Palette de données distincte des couleurs d'action; légende ou libellés, contrastes, infobulles accessibles au clavier, et résumé/table alternative pour les lecteurs d'écran. Prévoir le manque de place mobile, l'état vide et le chargement.
- Si Recharts est déjà présent et que le choix convient, réutiliser les composants chart du projet; sinon préférer la bibliothèque existante, notamment pour les applications natives.

## 4. Mouvement : Anime.js et Motion

Sources : https://animejs.com/ et https://motion.dev/. Vérifier la documentation et la version avant d'utiliser leurs APIs.

| Cas | Choix typique |
|---|---|
| Changement court d'opacité ou d'état hover/focus | CSS / API native |
| Animation indépendante de plusieurs éléments, SVG, timeline synchronisée | Anime.js |
| Présence et sortie d'un élément, changements de layout, gestes, réordonnancement en React/Vue/JS | Motion ou mécanisme déjà utilisé dans le dépôt |
| SwiftUI ou AppKit, et autres natives | API native, pas de bibliothèque Web |

Le mouvement doit clarifier l'état ou le lien entre les éléments. Une transition de 120–250 ms peut suffire pour un contrôle; ajuster à la distance et à la plateforme, sans délai imposé pour une action critique. Réduire les animations selon la préférence système; garder le contenu, contrôle et confirmation accessibles. Respecter focus, inversion rapide, annulation, cleanup et démontage de composant. Privilégier transform/opacité; mesurer les interactions coûteuses si elles affectent le scroll, la saisie ou la consommation. N'introduire deux moteurs que si des cas distincts et documentés le justifient réellement.

## 5. Scènes et animations 3D : Three.js

Sources : [Three.js](https://threejs.org/), [documentation](https://threejs.org/docs/), [exemples officiels](https://threejs.org/examples/), [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html), [gestion des ressources](https://threejs.org/manual/pages/cleanup.html) et [adaptateur Three.js d’Anime.js](https://animejs.com/documentation/adapters/threejs-adapter/).

- Réserver la 3D réelle aux cas où la profondeur change l’expérience : produit manipulable, schéma spatial, visualisation scientifique, mini-scène de présentation ou illustration immersive. Préciser les interactions utiles; pour un effet de profondeur simple, CSS/SVG ou une image suffit souvent.
- Three.js est le moteur de scène et de rendu; Anime.js orchestre des propriétés et des séquences, Motion peut gérer les transitions de l’interface autour de la scène. Pour des animations de modèles glTF existantes, utiliser le système d’animation de Three.js; pour une scène orchestrée, consulter l’adaptateur Anime.js compatible. Éviter deux boucles concurrentes ou deux moteurs qui écrivent les mêmes transformations.
- Choisir WebGL/WebGPU selon compatibilité de la stack et des navigateurs cibles, pas par nouveauté. Charger la scène et ses modèles à la demande; optimiser géométrie, textures, résolution, éclairage et effets. Limiter le ratio de pixels et la charge GPU selon le dispositif. Animer uniquement lorsqu’il y a un changement ou un besoin continu; suspendre hors écran/onglet masqué.
- Respecter la préférence de réduction du mouvement, permettre de mettre en pause les animations continues et fournir un rendu statique ou HTML équivalent si la 3D est indisponible ou trop coûteuse. Le canvas ne remplace pas la navigation, les textes, ni les contrôles accessibles du DOM. Prévoir clavier ou alternative à la manipulation par glissement.
- Contrôler le redimensionnement, le ratio de la caméra, l’erreur de chargement, l’absence de WebGL/WebGPU et le démontage/remontage. Libérer géométries, matériaux, textures, écouteurs et ressources de rendu dont la scène est propriétaire; ne pas détruire les ressources partagées. Vérifier l’absence de boucles et de fuites après navigation.
- Tester sur mobile et matériel modeste : temps de chargement, fluidité, mémoire et réactivité réelle. Ne pas ajouter Three.js à un projet natif sauf WebView déjà justifiée; choisir les équivalents natifs.

## 6. Grille d'audit utilisable après une implémentation

- Les tâches principales sont-elles évidentes sans explication? La hiérarchie continue-t-elle sur mobile? Les labels restent-ils lisibles dans les langues du produit?
- La cohérence des composants, espacements, tailles et états est-elle visible? Thèmes ciblés, contraste suffisant, contrôle de zoom et grand texte.
- Parcours réalistes, contrôles accessibles, état pending, réessai, confirmation et permissions. Les composants ne révèlent pas de données au mauvais utilisateur; tester les frontières de rôle si le parcours y touche.
- Les graphiques répondent à une question, légendes et valeurs interprétables, sans données fictives non identifiées. Le contenu demeure utilisable en réduction de mouvement.
- Capturer le rendu aux formats cibles et inspecter les anomalies. Si des outils sont disponibles, vérifier à la fois le résultat visuel et les actions (pas juste un build vert).
- Conserver les résultats de test réellement obtenus et les limites; corriger les points prioritaires. Un seul contrôle non pertinent ne doit pas déclencher une refonte générale.
