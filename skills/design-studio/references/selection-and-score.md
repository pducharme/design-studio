# Design Studio — matrice de sélection et barème de qualité

Lire ce guide lorsque le travail dépasse une retouche ponctuelle ou si l'utilisateur demande un audit. Les valeurs sont des points de départ, à adapter à la plateforme, au produit, aux exigences contractuelles et au matériel. Elles ne remplacent pas les mesures ou les directives officielles.

## Ordre de priorité

1. **Règles applicables et système du produit.** Toutes les nouvelles interfaces Web/natives ont Clair/Sombre/Système et FR/EN, avec [sélecteurs et validation](theme-language.md) obligatoires. Le thème utilise une seule icône cyclique sans menu (Clair → Sombre → Système). Accessibilité, confidentialité, contraintes de plateforme, conventions du dépôt, maquette approuvée. Pour une nouvelle app macOS, iOS ou iPadOS, Swift natif, SwiftUI en priorité, HIG et Liquid Glass natif sur systèmes compatibles sont obligatoires; consulter [apple-native.md](apple-native.md). Pour Android, consulter Material 3. Pour un service public québécois ou une demande de client pertinente, consulter Design Québec. Ne pas présumer que le PIV ou les règles propres aux ministères s'imposent à une solution municipale privée; vérifier le contrat et le contexte.
2. **Gabarit et comportement.** Design.dev pour l'orientation; UI SDK et The Component Gallery pour comparer les contrôles et leurs états; 21st.dev pour trouver un exemple de composition/composant pertinent si nécessaire.
3. **Contenu spécialisé.** Charts seulement pour une question de données. Sinon table, indicateur, formulaire ou contenu.
4. **Mouvement et détail.** Design Spells pour observer les interactions; React Bits pour un composant Web React si adapté; CSS ou natif d'abord, Motion ou Anime.js si nécessaire. Three.js uniquement pour la profondeur et une expérience 3D justifiées.
5. **Validation.** WCAG, conventions de plateforme, mesures et tests réels plutôt que jugement esthétique seul.

## Matrice par produit

| Type / tâche | Références prioritaires | Complément si nécessaire | Niveau de mouvement |
|---|---|---|---|
| SaaS de gestion, portail administratif, écran profil | Design.dev + UI SDK + Component Gallery | 21st.dev pour une composition; Québec pour contexte public; Charts pour métriques | discret, confirmation immédiate, pas de décor continu |
| Tableau de bord opérationnel | UI SDK + Charts + Component Gallery | Design.dev pour densité et priorité; 21st.dev pour références visuelles | faible; faire ressortir une variation, jamais distraire d'une alerte |
| Landing page / vitrine | Design.dev + 21st.dev | Design Spells, React Bits, CSS/Motion ou Anime.js | modéré, au service du message et CTA; 3D si elle explique le produit |
| Nouvelle app iPhone/iPad/Mac | Swift natif + SwiftUI + Apple HIG + Liquid Glass natif | AppKit/UIKit selon besoin; Design.dev et Design Spells seulement pour direction adaptée | transitions natives, Dynamic Type (iOS/iPadOS), focus et Reduce Motion |
| App Android | Material Design 3 + composants natifs | UI SDK comme inspiration des comportements | utiliser navigation, gestes et transitions de la plateforme |
| Galerie interactive, démonstration ou objet manipulable | Design.dev + Three.js | Anime.js pour séquence ou Motion pour interface autour de la scène | plus libre, contrôlable et dégradable en statique |
| Maquette statique / identité | Design.dev + 21st.dev | HIG/Material/Québec selon contexte | documenter mouvement seulement s'il est demandé |
| Audit / petite correction | Système existant + UI SDK si interaction | Component Gallery ou guide de plateforme | pas de nouvelle librairie ou refonte sans raison |

**Exemples de décision** :
- Un portail d'administration présente information, préférences et sécurité. Séparer les tâches et permissions, proposer une navigation cohérente, conserver une action d'enregistrement claire. Pas de Three.js, pas de carousel décoratif.
- Une landing page commercialise un appareil : un aperçu interactif du produit en 3D peut être justifié si l'utilisateur peut inspecter les caractéristiques qui motivent l'achat. Un simple effet de lumière sur le produit peut utiliser une image ou SVG.
- Un écran compare des sauvegardes : valeur, horodatage et résultat par catégorie sont prioritaires; choisir une table ou un graphique si utile, afficher les inconnues comme inconnues. Pas d'effet de réussite avant réponse réelle.
- Une app SwiftUI utilise la navigation, fenêtres, listes et composants natifs. S'inspirer du rythme, de la typographie et des transitions sans embarquer JavaScript dans une WebView.

## Références supplémentaires et limites d'accès

| Source | Ce qu'il faut en tirer | Limite |
|---|---|---|
| [21st.dev](https://21st.dev/) | comparer écrans, sections et composants React; retenir la raison du choix (densité, navigation ou interaction) | service freemium : consulter ce qui est librement disponible, vérifier licence spécifique; ne pas dépendre des unlocks, MCP ou services payants |
| [Component Gallery](https://component.gallery/components/) | variantes d'un même composant dans des systèmes publics; lire les docs originales | galerie, pas un package à copier |
| [Design Spells](https://designspells.com/) | microdétails et mouvement issus de produits; expliquer ce que l'effet communique | inspiration seulement, ne pas copier l'animation/actif distinctif ou reproduire un Easter egg sans besoin |
| [React Bits](https://reactbits.dev/) | examiner l'aperçu, l'implémentation, les dépendances et l'impact; intégrer seulement le composant utile ou recréer l'idée | des composants sont disponibles gratuitement, d'autres offres sont payantes; vérifier les conditions de l'élément et la compatibilité React |
| [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) | formes, navigation, tailles, contrôle d'entrée, accessibilité et conventions natives | consulter la version de plateforme et ne pas imposer un style OS récent à une version incompatible |
| [Material 3](https://m3.material.io/components/) | composants, feedback, hiérarchie, adaptation, navigation et écran large | respecter le système du produit; garder les contrôles Android natifs pertinents |
| [Design Québec](https://design.quebec.ca/design) | modèles d'interaction et composants publics, contenu clair, tableaux et formulaires | documentation publique, trousse et identité officielle soumises à règles; ne pas employer l'identité, logos ni ressources à accès restreint sans droit |

Le skill fonctionne même si l'accès réseau est absent. Ne pas payer, s'inscrire, installer un MCP tiers, envoyer du code/captures ou contourner un quota pour accéder aux références. Mobbin n'est pas requis. Un agent n'a pas besoin de toutes les sources pour obtenir un bon résultat.

## Paramètres d'implémentation : points de départ

| Dimension | Valeur indicative / décision | Adaptation et mesure |
|---|---|---|
| Grille | Échelle 4/8 px, espacements répétés de façon cohérente | réutiliser les tokens en place ou unités natives logiques |
| Typographie | Texte courant Web autour de 16 px; interligne souvent 1,4–1,6; une hiérarchie de 3–5 niveaux utiles | densité bureau et labels secondaires peuvent différer; texte dynamique natif et zoom; ne pas diminuer la police pour cacher un débordement |
| Disposition | Desktop, taille intermédiaire, mobile : ex. 1440, 1024, 390 px; vérifier reflow à 320 CSS px si pertinent | formats de contenu et cible priment; exceptions de reflow pour vrais contenus bidimensionnels |
| Contraste Web | Cible WCAG AA : 4,5:1 texte courant, 3:1 grand texte; 3:1 pour composants et graphiques non textuels requis | critères et exceptions [WCAG 2.2](https://www.w3.org/TR/WCAG22/) et exigences du projet; jamais couleur seule; vérifier thèmes et états |
| Cible tactile | WCAG 2.2 AA : 24×24 CSS px ou exception prévue; viser 44–48 px lorsque l'ergonomie et l'espace le permettent | HIG/Material et unités natives selon plateforme; espaces/tolérance et clavier; cible n'est pas nécessairement taille de l'icône |
| Formulaires | Étiquettes explicites, erreurs associées, action principale, réessai sans perte de saisie | confirmations selon conséquences; ne pas introduire trois étapes pour une action réversible simple |
| Graphiques | Barre pour comparaison, ligne pour évolution, tableau pour valeurs exactes; barres à zéro quand longueur encode valeur | axes, unités, période, légendes, valeurs absentes et alternative |
| Animation | Hover/press 100–180 ms, changement d'état 150–250 ms, panneau/transition structurante 220–350 ms | plages stylistiques, non normes; aucune attente forcée; réduire ou supprimer selon préférence système; la durée ne remplace pas le feedback |
| Rendu 3D | Uniquement si valeur spatiale ou mise en scène justifiée; une boucle de rendu, chargement différé, alternative statique | limiter textures, pixel ratio et complexité; suspendre hors écran; tester appareil modeste et libération GPU |
| Performances Web | [Web Vitals](https://web.dev/articles/vitals) : LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1, au 75e percentile des visites réelles par type d'appareil | distinguer test labo et données de terrain; ne pas affirmer un INP terrain à partir d'une seule mesure locale; comparer avant/après; mesurer le coût JS/GPU des effets |
| Animations sous charge | Viser fluidité proche de 60 fps (≈16,7 ms par frame) sur matériel capable; si nécessaire dégrader les effets et respecter la capacité réelle du device | vérifier les saccades, la saisie et scroll sous charge. Pas de 60 fps garanti par un moteur, pas d'animation décorative au détriment des contrôles |

## Barème de validation

Utiliser ce barème comme auto-audit qualitatif pour prioriser, pas comme certification. Appliquer seulement les critères pertinents, documenter les exclusions et les preuves observables. Dans un audit, conserver les défauts non résolus.

### Portes de sortie (bloquantes)

Un seul échec pertinent empêche de déclarer le design prêt. Un critère inconnu reste **non vérifié**, pas réussi.

- Pour une nouvelle app Apple : Swift natif, HIG et Liquid Glass natif sur les OS compatibles, sauf exception explicitement demandée. Les cibles plus anciennes ont un repli natif.
- Pour tout nouveau site/app : modes Clair/Sombre/Système et langue FR/EN réellement disponibles, sélecteurs accessibles et persistance vérifiée; voir [theme-language.md](theme-language.md). La maquette spécifie les variantes et états.
- La tâche principale fonctionne. Les actions essentielles, routes, états, rôles/permissions et données existantes ne régressent pas.
- Aucun débordement/troncature qui rend un contenu ou un contrôle essentiel inutilisable aux tailles cibles.
- Une action asynchrone n'affiche pas un succès factice; l'erreur et le réessai fonctionnent. Pas de contrôle inaccessible au clavier si le parcours est Web interactif, et pas de contraste bloquant selon les exigences.
- Aucune dépendance/asset incompatible ou non autorisé; confidentialité maintenue; pas de données privées confiées à un service tiers. Si le mouvement représente une information, alternative disponible.
- Pas d'erreur d'exécution bloquante ni régression de performance significative non traitée. Les tests humains ou d'accessibilité non disponibles sont identifiés clairement.

### Score de qualité (0–2 par axe pertinent)

0 = défaillant ou cohérence manquante; 1 = acceptable mais perfectible; 2 = solide, avec preuve concrète. Marquer N/A si l'axe ne s'applique réellement pas, NV si non vérifié (NV ne vaut pas 2).

| Axe (poids identique) | 2/2 : ce qui doit être observable |
|---|---|
| Hiérarchie visuelle | Une priorité claire, lecture rapide, structure et équilibre adaptés au métier |
| Système et caractère | Styles cohérents, composants réutilisés, détail distinctif pertinent; apparence professionnelle sans effet générique |
| Parcours et feedback | Contrôles compréhensibles, action principale réussie, attentes et erreurs explicites |
| Adaptation et accessibilité | Responsive/natif, états, focus, contraste, zoom, clavier/tactile selon la cible |
| Données et fidélité | Information exacte, unités, états vides, graphiques/tableaux utiles et interprétables; pour une maquette statique, contenu réaliste et identifié |
| Motion et performance | Mouvement sobre et utile, réduction respectée, interactions/chargement fluides; pas de moteur superflu |

Objectif interne de qualité pour une livraison substantielle: au moins 80 % des points **vérifiables et applicables**, aucun 0, et toutes les portes pertinentes franchies. Si NV sur une porte, rapporter limites et ne pas déclarer validation complète. Éviter un score précis quand le travail est une maquette non interactive ou un petit correctif; expliquer le résultat plutôt qu'inventer une mesure.

### Rapport final court

- Type de produit, direction, références réellement utilisées (et pourquoi).
- Ce qui a changé, ce qui a été préservé, décision technique (ex. CSS seul plutôt que Motion/Three.js).
- Tests réels : tailles/thèmes, parcours, accessibilité, comparaison et performance si pertinentes.
- Défauts corrigés, limites explicites, recommandations restantes si nécessaires. Une CI verte ne prouve pas la qualité visuelle ni les interactions browser/native.
