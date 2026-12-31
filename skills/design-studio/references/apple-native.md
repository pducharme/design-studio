# Applications Apple : Swift natif et Liquid Glass

## Règle de création

Pour toute nouvelle application macOS, iOS ou iPadOS, la règle de Design Studio est **Swift natif + SwiftUI en priorité + Apple Human Interface Guidelines (HIG) + Liquid Glass natif sur les systèmes compatibles**. Choisir un projet Xcode et une cible de déploiement adaptée au besoin. Utiliser AppKit sur macOS, UIKit sur iOS/iPadOS pour les fonctionnalités spécialisées que SwiftUI ne couvre pas correctement. Ne pas emballer un site dans Electron, Tauri, une WebView, React Native ou Flutter comme substitut à une application Swift sans demande explicite et motivée du propriétaire. Une API serveur, un moteur natif existant ou un module C/C++ ne nécessite pas de réécriture. Cette règle concerne les nouvelles apps; ne pas migrer une application existante vers Swift sans accord explicite. Lors d'une refonte native, adopter les composants système appropriés sans défaire les fonctions ou la compatibilité existantes.

Sources : [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/), [Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass), [Applying Liquid Glass to custom views](https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views), [HIG Materials](https://developer.apple.com/design/human-interface-guidelines/materials).

## Préférences universelles

Les apps Apple doivent elles aussi fournir Clair/Sombre/Système et FR/EN avec des contrôles natifs élégants et un choix persisté. Voir [theme-language.md](theme-language.md). Ce sont des exigences pour toutes les plateformes, y compris les sites Web.

## 1. Architecture visuelle

- SwiftUI pour la composition, navigation et états; AppKit/UIKit quand leur API native est nécessaire. Respecter le style, les raccourcis, la sélection, la navigation, les fenêtres, le menu et les interactions de la plateforme, pas une transposition directe d'un dashboard Web.
- **macOS :** fenêtres redimensionnables, sidebar et split view lorsque la navigation le justifie, toolbar et commandes macOS natives, menu de l'application, raccourcis clavier, pointeur, menus contextuels, états actifs/inactifs des fenêtres et focus. Prévoir les petits écrans et grands écrans; ne pas imposer une app iPhone agrandie.
- **iOS :** navigation, tabs, barres d'outils et feuilles adaptées au tactile, zones sûres, Dynamic Type, VoiceOver, gestes système, retour arrière et contrôles suffisamment grands. Tenir compte de l'orientation et du contexte d'usage.
- **iPadOS :** adapter au multitâche, au redimensionnement de fenêtre, au clavier et au pointeur; split view/sidebar si approprié. Ne pas simplement agrandir la composition iPhone.
- Appliquer les couleurs et matériaux sémantiques, SF Symbols lorsque pertinents et les conventions typographiques Apple. Un système de design métier peut ajouter des tokens et contrôles particuliers sans dénaturer les conventions OS.

## 2. Adoption réelle de Liquid Glass

- Utiliser les SDK stables Apple compatibles avec le projet et les composants standard SwiftUI/UIKit/AppKit qui rendent le nouveau style sur macOS 26/iOS 26/iPadOS 26 et plus. Ne pas fixer arbitrairement une version minimale si une compatibilité plus ancienne est requise; utiliser les API avec checks de disponibilité et une alternative **native** pour les versions antérieures.
- Conserver une couche fonctionnelle distincte du contenu : barres de navigation, toolbars, tab bars, sidebar et contrôles appropriés. Les zones de lecture, tableaux, formulaires et cartes ne doivent pas tous devenir du verre. Laisser les contrôles système gérer leurs matériaux, les états de focus et le scroll-edge; ne pas les recouvrir avec un fond personnalisé incompatible.
- Pour un contrôle personnalisé qui mérite Liquid Glass, utiliser les API SwiftUI officielles telles que `glassEffect(_:in:)` et `GlassEffectContainer` lorsque compatibles; grouper les effets associés, tester leur interaction. Ne pas imiter Liquid Glass avec CSS, des flous cumulés, des contours brillants ou des shaders lourds. La priorité reste la lisibilité et la structure.
- Respecter les préférences système de réduction de transparence/mouvement et d'augmentation du contraste. Tester apparences claire/sombre et variantes d'icône/teinte si applicables. Adapter le contenu à l'état réel du système, pas à une unique capture.
- Vérifier la fluidité et la consommation sur le matériel cible, notamment les longues listes, les scènes redimensionnables et les éléments transparents superposés. Préférer les animations natives, la réduction du mouvement et les transitions de plateforme.

## 3. Validation du produit Apple

Utiliser les skills natifs réellement disponibles dans la session, par exemple `swiftui-pro` ou, si installés, `swiftui-ui-patterns` et `swiftui-liquid-glass`, en complément du présent guide. Leur absence ne bloque pas le travail : suivre les règles et la documentation Apple ci-dessus, sans installer automatiquement de skill. Une app nouvelle n'est pas prête simplement parce qu'elle compile dans Xcode.

- Valider sur le ou les OS cibles et tailles réels/simulateurs; tester au minimum un appareil ou fenêtre représentative, et une ancienne version si promise. Inspecter les captures de l'app rendue, pas un mockup.
- Tester trajet principal, navigation, clavier/pointeur/tactile, VoiceOver et tailles de texte si disponibles, contrôle de thème et options de réduction. Vérifier le focus, les erreurs, les fenêtres/navigation et les fonctions métier. Ne pas déclarer la validation d'un device non testé.
- Pour une application macOS/iOS nouvelle, **Swift natif, HIG et adoption Liquid Glass sur systèmes compatibles** sont des conditions de conception; signaler une exception demandée par le propriétaire et les limites de test. En cas de refonte, respecter l'architecture existante et les contraintes de déploiement.
