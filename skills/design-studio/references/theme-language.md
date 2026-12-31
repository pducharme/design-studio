# Préférences universelles : thème et langue

## Règle de produit

Toute nouvelle interface Web (site, SaaS, tableau de bord, application Web) ou application native conçue avec Design Studio, ainsi que ses maquettes, doit prévoir **3 thèmes : Clair / Sombre / Système** et **2 langues : Français / English (FR/EN)**. Cela s'applique à toutes les plateformes, pas uniquement Apple. Les deux choix sont des fonctionnalités de première classe de l'interface, pas des options cachées dans du code. Dans une refonte substantielle, conserver et améliorer ces fonctions; si l'existant n'en a pas, intégrer le support dans le périmètre demandé et signaler les limites si une migration plus large est nécessaire. Ne pas modifier des applications existantes non visées.

## Design des sélecteurs

| Préférence | Composant et emplacement | Comportement attendu |
|---|---|---|
| Thème (3 choix) | Un seul bouton iconographique compact : soleil (Clair), lune (Sombre), écran (Système). Le bouton affiche l'état actuellement choisi; accessible dans la barre d'outils, l'en-tête ou les préférences pertinentes. Aucun sous-menu, popover, liste, contrôle segmenté ni groupe de trois choix. | Chaque activation (tap, clic, Espace/Entrée) passe au mode suivant : Clair → Sombre → Système → Clair. Icône actuelle, infobulle au survol/focus et libellé accessible qui nomme état actuel et prochain mode. Changement immédiat et persistance après redémarrage. |
| Langue (2 choix) | Sélecteur binaire FR / EN, avec noms accessibles Français / English et sélection visible. Sur site, facilement repérable, p. ex. en-tête ou menu mobile; app, barre d'outils, menu ou préférences à un emplacement stable. | Traduire l'interface et annonces d'état, sans perte de saisie ni perte du contexte de navigation. Persister le choix; maintenir les libellés des deux langues reconnaissables. |

Références de conception : [UI SDK](https://ui-sdk.dev/) pour le comportement du bouton, le focus et la sélection; les contrôles segmentés sont réservés aux cas appropriés, pas au thème; [The Component Gallery](https://component.gallery/components/) pour comparer contrôles des systèmes de design; [21st.dev](https://21st.dev/) et [Design.dev](https://design.dev/) pour le traitement visuel s'il est adapté et librement disponible. Utiliser la version native de ces contrôles sur macOS/iOS/iPadOS/Android. Ne pas utiliser un interrupteur binaire, un bouton à menu ou une sémantique ARIA binaire (aria-pressed/switch) pour ce contrôle cyclique à trois états; un bouton sémantique nommé et utilisable au clavier convient. Éviter les drapeaux pour représenter une langue. Une icône seule doit avoir un nom accessible et une indication d'état. Pas de widget lourd ni animation décorative qui retarde le choix.

## Thèmes

- Définir des tokens sémantiques pour surfaces, texte principal/secondaire, bordures, accent, focus, alertes et graphiques. Les thèmes clair et sombre doivent être conçus, pas inversés mécaniquement; respecter contrastes, lisibilité et l'identité du produit. Utiliser les icônes et illustrations qui s'adaptent aux deux thèmes.
- Système suit la préférence de l'OS, y compris un changement en cours d'utilisation; clair et sombre la remplacent jusqu'à ce que l'utilisateur choisisse à nouveau Système. Valeur initiale Système si le projet ne prévoit pas un autre choix. Si une application utilise un état de compte serveur, vérifier sa réponse avant d'afficher un enregistrement confirmé; restaurer le choix précédent ou signaler l'erreur en cas d'échec. Ne pas perdre le choix à la reconnexion ni provoquer de clignotement de thème au démarrage (notamment SSR et hydration).
- Sur Apple, utiliser les mécanismes natifs d'apparence/couleurs sémantiques compatibles avec SwiftUI/AppKit/UIKit; le thème Système ne doit pas forcer une couleur. Respecter Liquid Glass et ses réglages système. Sur Android, adopter le mécanisme DayNight/Compose ou l'équivalent existant. Sur Web, utiliser les préférences système de couleur et les tokens CSS; préserver la pile actuelle.

## Langues

- Utiliser internationalisation structurée, clés stables et ressources FR/EN, pas un bloc de conditions par libellé. Swift natif : String Catalog/ressources de localisation et formats Foundation adaptés; Android : ressources localisées; Web : mécanisme i18n de la stack et attribut de langue correct. Utiliser les mêmes données métier dans les deux langues.
- Couvrir tout le texte d'interface : navigation, boutons, erreurs, libellés, aide, infobulles, accessibilité, états vides/chargement, dates, unités et formats. Adapter nombres, devises et dates à la locale et au contexte; ne pas convertir les montants ou modifier les valeurs. Ne pas traduire automatiquement les documents et contenus saisis par utilisateurs. Prévoir FR-CA et EN-CA si le contexte québécois/canadien le justifie; valeur initiale selon configuration ou locale prise en charge, sinon français. Le choix explicite de l'utilisateur reste prioritaire.
- Une langue sélectionnée est conservée localement ou au compte selon architecture avec un retour d'erreur si nécessaire. Changer de langue sans perdre la vue, l'état ou les données; si une contrainte native nécessite un redémarrage, expliquer clairement et préserver l'état. Pas de traduction silencieuse incomplète: signaler les clés manquantes lors des tests.
- Tester le texte allongé (FR peut être plus long), la largeur des contrôles, le retour à la ligne, les accents et l'apostrophe, les menus, notifications, chaînes de pluralisation, nombres et formats; le choix de langue doit rester accessible dans chaque thème.

## Validation : exigences bloquantes pour une nouvelle interface

- Vérifier le cycle complet et l'icône du mode courant dans les deux langues, sans menu : 6 combinaisons, en particulier contraste, focus et état sélectionné, avec captures représentatives sur formats cibles.
- Vérifier que le mode Système suit un changement du système (clair puis sombre) et que les choix forcés ne sont pas modifiés. Tester rechargement/redémarrage et navigation pour les deux préférences, sans flash ni retour involontaire au défaut.
- Vérifier que chaque écran et état métier représentatif a des ressources FR/EN complètes; tester les erreurs et libellés accessibles; saisies et navigation sont conservées au changement. Dans une maquette, fournir les variantes ou spécifier leurs états et interactions; ne pas déclarer la persistance réellement testée si pas d'app.
- Si une vérification ne peut pas être exécutée, préciser laquelle. Le barème visuel ne compense pas l'absence d'un des trois thèmes ni d'une langue sur le périmètre livré.
