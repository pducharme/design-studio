<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/design-studio.svg">
    <img alt="Design Studio — thoughtful interfaces for coding agents" src="assets/design-studio-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <strong>Design better products, not just prettier screens.</strong><br>
  An agent skill for intentional UI/UX, native Apple apps, accessible data visualization, and purposeful motion.
</p>

<p align="center">
  <a href="LICENSE">MIT License</a> · <a href="https://agentskills.io/">Agent Skills</a> · <a href="README.fr.md">Français</a> · <a href="#installation">Install</a> · <a href="#how-it-works">How it works</a>
</p>

---

## Quick start

```sh
gh skill install pducharme/design-studio design-studio --agent codex --scope user
```

Other agents? See [installation](#installation).

**Then ask:** “Use Design Studio to redesign this screen and verify the real interface.”

## What is Design Studio?

Design Studio is a portable **Agent Skill** for building, redesigning and auditing usable, professional interfaces. It helps a coding agent choose the right references and tools for each project instead of piling on libraries or copying trendy components.

It is a set of instructions, examples and quality checks, **not** a UI framework, paid service, MCP server or collection of copied components. The actual skill lives in [`skills/design-studio/`](skills/design-studio/). The instruction files are currently written in French; agents can respond in either language.

### Design decisions that matter

| Foundation | What the agent must deliver |
| --- | --- |
| Product design | A clear visual hierarchy, consistent tokens and task-driven layout |
| Interaction | Real feedback, keyboard access, accessible controls and meaningful error states |
| Appearance | **Light → Dark → System**, one icon button, no menu; persist the selection |
| Languages | **FR / EN**, complete interface localization and persistent preference |
| Apple platforms | New macOS, iOS and iPadOS apps: native Swift, SwiftUI first, Apple HIG and native Liquid Glass where supported |
| Data and motion | Honest charts, intentional transitions, no decorative 3D without a reason |
| Validation | Inspect real screens, test the main flow, document unknown checks |

The theme and language controls are first-class requirements for new interfaces, not optional polish. An existing app should not be rewritten or have unrelated features removed without authorization.

## Installation

The skill is available from this repository; use the version-pinned release for reproducible installs.

### 1. GitHub CLI (recommended)

The [GitHub CLI skill installer](https://cli.github.com/manual/gh_skill_install) supports Codex, Claude Code, Antigravity and other compatible clients. The feature is currently in preview.

```sh
# Install for all your Codex projects on this computer:
gh skill install pducharme/design-studio design-studio --agent codex --scope user
# Or install in the current project for Claude Code:
gh skill install pducharme/design-studio design-studio --agent claude-code --scope project
# Replace claude-code with antigravity for Antigravity.
```

To inspect the skill beforehand, use `gh skill preview pducharme/design-studio design-studio`. For reproducibility, append `@v0.1.0` to the skill name (first release), or pin an existing commit. The local equivalent is `gh skill install /path/to/design-studio design-studio --from-local --agent codex --scope project`.

### Alternative: Skills CLI

Use the [Skills CLI](https://github.com/vercel-labs/skills) if you already trust it. Preview the available skill first, then install to the current project or your user account:

```sh
npx skills add pducharme/design-studio --list
# Shared within the current project:
npx skills add pducharme/design-studio --skill design-studio
# Available across your projects:
npx skills add pducharme/design-studio --skill design-studio -g
```

Choose only the agents and scope you intend to configure. No automatic acceptance flag is required. For a private repository, authenticate using your existing Git access. For a local checkout, substitute its path for `pducharme/design-studio`.

### 2. Or install manually

Clone or download the repository, review the skill files, then copy the **entire** `skills/design-studio` folder, including `references/` and `agents/`.

| Agent | User-wide directory | Project-scoped directory |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/design-studio/` | `.agents/skills/design-studio/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/design-studio/` | `.claude/skills/design-studio/` |
| Other Agent Skills-compatible tools | Use the skill directory documented by the client | Use the client’s project skill directory |

Restart or reload your agent as needed and confirm that **design-studio** appears in its available skills. An isolated cloud session may need its own installation or upload; a local installation does not automatically sync there. Antigravity, T3 and other agent clients may depend on their configuration or underlying provider.

### 3. Tell the agent when to use it

Copy and paste this into your coding agent after installing:

> Use the `design-studio` skill to analyze my existing project. Identify the platform and user workflow, select the relevant design references, improve the actual interface while preserving functionality, and validate the result visually. Implement the required Light/Dark/System cycle and FR/EN localization within the requested scope. Explain what you tested and what remains unverified.

To make it a recurring project standard, add this short instruction to the project's `AGENTS.md` (or equivalent agent instructions):

```md
For all UI/UX design, redesign, and visual QA, use the design-studio skill.
Read its platform-specific guidance and quality checks. Preserve existing
behavior and permissions. Prefer native Swift/SwiftUI for new Apple apps.
For new interfaces, require a one-button Light/Dark/System cycle and FR/EN
localization, with persistent accessible preferences. Verify actual UI behavior.
```

If the agent cannot install skills, provide the local `SKILL.md` and its four referenced guides as project context. Do not hand it only the README.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-en-dark.svg">
  <img alt="Four-step workflow: understand, select, build, verify" src="assets/workflow-en-light.svg" width="100%">
</picture>

**01 — Understand** the users, platform, workflows, current UI and constraints.

**02 — Select** only 1–3 relevant references per stage; prioritize native platform guidance.

**03 — Design and implement** using existing components, a coherent visual system and suitable interactions.

**04 — Validate** the rendered result, core flows, accessibility, theme and language behavior, and relevant performance.

References are selected deliberately, not installed all at once:

| Area | References | When to use |
| --- | --- | --- |
| Foundation and components | [Design.dev](https://design.dev/), [UI SDK](https://ui-sdk.dev/), [The Component Gallery](https://component.gallery/) | Layout, visual hierarchy, accessible primitives |
| Component inspiration | [21st.dev](https://21st.dev/) | Adapt useful interface examples |
| Platform and public services | [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/), [Material Design 3](https://m3.material.io/), [Design Québec](https://design.quebec.ca/design) | Native conventions and appropriate institutional UX |
| Data | [shadcn/ui Charts](https://ui.shadcn.com/docs/components/chart) | Clear and correct charts, not gratuitous graphs |
| Motion inspiration | [Design Spells](https://designspells.com/), [React Bits](https://reactbits.dev/) | Meaningful micro-interactions and visual ideas |
| Motion engines | [Motion](https://motion.dev/), [Anime.js](https://animejs.com/) | Layout and gestures vs. synchronized timelines |
| Spatial experiences | [Three.js](https://threejs.org/) | Actual 3D scenes or interactions where depth matters |

Quality references: [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and [Core Web Vitals](https://web.dev/articles/vitals). No source requires a subscription just to apply the skill; optional third-party resources may offer paid content.

### What's inside?

```text
skills/design-studio/
├── SKILL.md
├── agents/openai.yaml
├── assets/                 # skill logo (SVG and PNG)
└── references/
    ├── selection-and-score.md
    ├── patterns.md
    ├── apple-native.md
    └── theme-language.md
```

- [SKILL.md](skills/design-studio/SKILL.md): entry point, routing and workflow.
- [Selection and score](skills/design-studio/references/selection-and-score.md): decision matrix, design and performance budgets, blocking gates and 0–2 scoring.
- [Patterns](skills/design-studio/references/patterns.md): controls, visualization, animation and 3D.
- [Native Apple](skills/design-studio/references/apple-native.md): SwiftUI, native Liquid Glass, accessibility and OS compatibility.
- [Theme and language](skills/design-studio/references/theme-language.md): precise controls, persistence, localization and tests.

The quality gates take priority over aesthetics. A score is not certification; a successful build is not proof that the interface works.

## Maintenance and safety

Design Studio contains documentation only; no executable installer, credentials, telemetry or client data. Optional resources and separately installed Apple skills are not bundled. Consult each third-party license and current documentation before using its assets or code. To contribute, preserve the design rules and check cross-references, portability and skill metadata.

**License:** [MIT](LICENSE), covering the original contents of this repository. The references, brands and linked resources remain subject to their respective terms. See [branding](BRAND.md) for the logo, palette and assets.
