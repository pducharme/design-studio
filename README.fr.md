<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/design-studio-fr.svg">
    <img alt="Design Studio — interfaces réfléchies pour les agents de codage" src="assets/design-studio-fr-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <strong>Concevoir de meilleurs produits, pas seulement de plus beaux écrans.</strong><br>
  Un skill UI/UX pour les agents de codage : design professionnel, applications natives, accessibilité, données et animations.
</p>

<p align="center"><a href="LICENSE">Licence MIT</a> · <a href="README.md">English</a> · <a href="#installation">Installation</a> · <a href="#comment-ça-fonctionne">Fonctionnement</a></p>

---

## Démarrage rapide

```sh
gh skill install pducharme/design-studio design-studio --agent codex --scope user
```

Pour les autres agents, voir [l'installation](#installation).

**Puis demande :** « Utilise Design Studio pour refaire cet écran et valider l'interface réelle. »

## Pourquoi Design Studio?

Design Studio donne aux agents une méthode commune pour créer, refondre et auditer des interfaces cohérentes et professionnelles. Il leur indique **quelle référence utiliser, quand l'utiliser et comment vérifier le résultat**, plutôt que de simplement empiler des composants à la mode.

C'est un [Agent Skill](https://agentskills.io/), constitué de guides Markdown portables, pas un framework UI ni un service payant.

| Principes | Exigences |
| --- | --- |
| Design produit | Hiérarchie claire, système visuel cohérent, interface adaptée au métier |
| Ergonomie | Contrôles accessibles, retours réels, erreurs récupérables |
| Thème | **Clair → Sombre → Système**, un seul bouton iconographique cyclique, sans menu |
| Langues | **FR / EN**, traduction complète, préférences persistantes |
| Apple | Nouvelles apps macOS/iOS/iPadOS en Swift natif, SwiftUI en priorité, Apple HIG et vrai Liquid Glass sur les OS compatibles |
| Données et animation | Graphiques utiles, transitions dosées, 3D seulement si justifiée |
| Validation | Tester les parcours et le rendu réel; distinguer les preuves des vérifications manquantes |

## Installation

Le skill est accessible depuis ce dépôt. Utiliser une version fixe pour des installations reproductibles.

### 1. Avec GitHub CLI (recommandé)

La [commande officielle de GitHub](https://cli.github.com/manual/gh_skill_install), actuellement en préversion, prend en charge Codex, Claude Code, Antigravity et de nombreux autres agents.

```sh
# Pour tous tes projets Codex sur cet ordinateur :
gh skill install pducharme/design-studio design-studio --agent codex --scope user
# Pour Claude Code dans le projet courant :
gh skill install pducharme/design-studio design-studio --agent claude-code --scope project
# Remplace claude-code par antigravity pour Antigravity.
```

Pour lire le skill avant installation : `gh skill preview pducharme/design-studio design-studio`. Pour fixer une version, ajouter `@v0.1.0` au nom du skill (première release), ou utiliser un commit existant. Pour la copie locale : `gh skill install /chemin/design-studio design-studio --from-local --agent codex --scope project`.

### Alternative : Skills CLI

Consulter le [projet officiel Skills CLI](https://github.com/vercel-labs/skills). Lire la source et choisir les agents et la portée d’installation :

```sh
npx skills add pducharme/design-studio --list
# Installé dans le projet courant :
npx skills add pducharme/design-studio --skill design-studio
# Installé pour tes projets sur cet ordinateur :
npx skills add pducharme/design-studio --skill design-studio -g
```

Pour un dépôt privé, utiliser l’accès Git déjà autorisé. La même commande accepte un chemin local. N’installe pas automatiquement tous les skills ou toutes les intégrations disponibles.

### 2. Installation manuelle

Télécharger ou cloner ce dépôt et copier le dossier **complet** `skills/design-studio/` avec ses références et métadonnées.

| Agent | Installation personnelle | Installation dans le projet |
| --- | --- | --- |
| Codex | `~/.agents/skills/design-studio/` | `.agents/skills/design-studio/` |
| Claude Code | `~/.claude/skills/design-studio/` | `.claude/skills/design-studio/` |
| Autres agents | Répertoire documenté par l'agent | Répertoire de skills de son projet |

Relancer ou recharger l’agent au besoin et vérifier que le skill est détecté. Antigravity, T3 et les autres clients dépendent de leurs configurations et fournisseurs. Les sessions cloud isolées peuvent nécessiter leur propre installation. Documentation : [Codex](https://developers.openai.com/codex/skills/) et [Claude Code](https://code.claude.com/docs/en/skills).

### 3. Prompt à copier dans ton agent

> Utilise le skill `design-studio` pour analyser et améliorer mon interface. Détermine d’abord le type de produit, le parcours principal et les contraintes. Choisis les références les plus pertinentes, conserve les fonctionnalités et permissions existantes et produis une interface professionnelle, claire et cohérente. Applique les règles natives de la plateforme. Pour toute nouvelle interface, prévois un seul bouton de thème cyclique Clair/Sombre/Système et un sélecteur FR/EN, avec persistance et accessibilité. Vérifie le rendu réel et les interactions, puis indique ce qui a été testé et ce qui reste à confirmer.

Pour l'utiliser systématiquement, ajoute ceci au fichier `AGENTS.md` du projet (ou à son fichier d’instructions équivalent) :

```md
Pour toute création, refonte ou validation UI/UX, utiliser le skill design-studio.
Lire ses guides pertinents et préserver fonctionnalités et permissions.
Nouvelles apps Apple : Swift natif, SwiftUI en priorité, HIG et Liquid Glass natif.
Nouvelles interfaces : thème cyclique Clair/Sombre/Système et FR/EN
accessibles, persistants, réellement fonctionnels. Valider le rendu et les parcours.
```

Si ton agent ne sait pas installer des skills, fournis-lui `SKILL.md` et les quatre guides liés. Le README seul ne suffit pas.

## Comment ça fonctionne

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-fr-dark.svg">
  <img alt="Quatre étapes : comprendre, choisir, concevoir, vérifier" src="assets/workflow-fr-light.svg" width="100%">
</picture>

1. **Comprendre** le produit, les utilisateurs, les tâches, la plateforme et l'existant.
2. **Choisir** de 1 à 3 références pertinentes pour chaque étape.
3. **Concevoir et implémenter** en réutilisant les composants existants et les bons mécanismes natifs.
4. **Vérifier** le vrai rendu, les parcours, l'accessibilité, les thèmes, les langues et les performances pertinentes.

### Les 13 références

| Rôle | Références | Utilisation |
| --- | --- | --- |
| Fondation | [Design.dev](https://design.dev/), [UI SDK](https://ui-sdk.dev/), [The Component Gallery](https://component.gallery/) | Composition, interactions, composants accessibles |
| Inspiration | [21st.dev](https://21st.dev/) | Composants et interfaces à adapter |
| Plateforme | [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/), [Material Design 3](https://m3.material.io/), [Design Québec](https://design.quebec.ca/design) | Conventions natives et services publics |
| Données | [shadcn/ui Charts](https://ui.shadcn.com/docs/components/chart) | Graphiques et données lisibles |
| Inspiration animée | [Design Spells](https://designspells.com/), [React Bits](https://reactbits.dev/) | Micro-interactions et détails visuels |
| Moteurs d'animation | [Motion](https://motion.dev/), [Anime.js](https://animejs.com/) | Transitions, gestes et timelines |
| 3D | [Three.js](https://threejs.org/) | Scènes spatiales réellement utiles |

Deux références qualité : [WCAG 2.2](https://www.w3.org/TR/WCAG22/) et [Web Vitals](https://web.dev/articles/vitals). Les références gratuites sont privilégiées; aucun abonnement ou MCP payant n'est nécessaire.

### Les guides à consulter

- [SKILL.md](skills/design-studio/SKILL.md) : le point d’entrée.
- [Matrice et barème](skills/design-studio/references/selection-and-score.md) : ordre, critères, budgets et portes bloquantes.
- [Patterns](skills/design-studio/references/patterns.md) : contrôles, graphiques, mouvement et 3D.
- [Apple natif](skills/design-studio/references/apple-native.md) : SwiftUI, Liquid Glass et validation native.
- [Thèmes et langues](skills/design-studio/references/theme-language.md) : règles et cas de test précis.

Un beau score ne compense jamais une fonctionnalité cassée. Un build vert n'est pas une validation visuelle.

## Maintenance et sécurité

Le skill n'exécute rien par lui-même et ne contient pas de données privées, de clés API ni de scripts d'installation. Les ressources externes et les skills Apple optionnels ne sont pas redistribués. Vérifier la licence et les API des composants avant utilisation.

**Licence :** [MIT](LICENSE), pour le contenu original de ce dépôt. Les ressources externes conservent leurs licences respectives. Voir l’[identité visuelle](BRAND.md) pour le logo et la palette.
