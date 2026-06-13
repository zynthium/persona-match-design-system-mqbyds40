---
name: persona-match-design-system
description: Use this source-backed Open Design system to generate Persona Match high-trust slow-social matching web/app artifacts.
user-invocable: true
---

# Persona Match Design System Skill

Use this skill when generating Persona Match interfaces, previews, decks, or product prototypes that should match the captured Webapp design system.

## What's inside

- `README.md`: package guide, product overview, preview manifest, reuse workflow.
- `DESIGN.md`: canonical product context, visual foundations, color, type, spacing, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css`: reusable CSS tokens and base component classes.
- `preview/`: focused HTML review cards for color, type, spacing, components, chat, candidate/report, profile/data, and brand assets.
- `preview/components-micro-interactions.html`: future structured-collection and feedback component review card.
- `assets/`: source asset preservation area. This package currently includes `source-metadata.json` copied from captured evidence, `source-derived-product-mark.svg` as a review aid, and `future-micro-interactions-reference.png` as an uploaded future component reference.
- `build/`: create only when future source evidence includes runtime build icons or installer assets.
- `fonts/`: create only when future source evidence includes real font files, then bind them in `colors_and_type.css`.
- `source_examples/`: original source-backed examples copied outside `context/` for quick review.
- `ui_kits/app/`: runnable applied interface kit built from modular JSX components.
- `ui_kits/app/components/MicroInteractionPanel.jsx`: reusable structured answer / redline / feedback micro-interaction panel.
- `context/`: bounded intake evidence from the local Persona Match Webapp source folder.

No root `build/` or `fonts/` directory exists yet because the captured evidence did not include runtime build icons or font files. If future evidence provides them, preserve the original files and update this skill.

## Source context

The package is based on local source intake from:

`/Users/joeslee/Projects/GitHub/persona-match/webapp`

Primary evidence files:

- `context/source-context.md`
- `context/local-code/webapp.md`
- `context/local-code/webapp/files/AGENTS.md`
- `context/local-code/webapp/files/src/App.tsx`
- `context/local-code/webapp/files/src/components/ChatView.tsx`
- `context/local-code/webapp/files/src/components/ExploreView.tsx`
- `context/local-code/webapp/files/src/components/ProfileView.tsx`
- `context/local-code/webapp/files/src/components/publicCopy.ts`
- `context/local-code/webapp/files/src/api/personaMatchClient.ts`

Supplemental project-local reference:

- `assets/future-micro-interactions-reference.png`: uploaded future mobile component style board for structured collection patterns. Use it to inform micro-interaction families only; keep current source evidence and `DESIGN.md` as the product authority.

## When to use

Use it for:

- Persona Match product UI screens.
- Mobile-first advisor chat and structured answer flows.
- Candidate preview, matching report, and feedback surfaces.
- Profile progress, evidence, hard-boundary, export, and delete flows.
- Future structured input, redline, ranking, advisor-confirmation, and candidate-feedback components.
- Design-system previews or UI kit extensions for the same product.

Do not use it as a generic dating-app, dashboard, or AI-chat style. This system is evidence-led, backend-driven, and intentionally cautious.

## How to use

1. Read `README.md` for the package map and preview manifest.
2. Read `DESIGN.md` before designing any screen.
3. Import or paste `colors_and_type.css` tokens into the artifact.
4. Inspect `preview/` cards for exact token, spacing, component, and copy behavior.
5. Inspect `preview/components-micro-interactions.html` before adding question-bank, slider, redline, ranking, understanding-confirmation, or feedback controls.
6. Inspect `source_examples/` before changing product copy, backend contract language, chat behavior, or candidate/report framing.
7. Start app prototypes from `ui_kits/app/` when possible.
8. Preserve backend authority: do not invent local profile conclusions, candidates, gates, or report logic.
9. If new assets/fonts/runtime icons are available, copy real source files into `assets/`, `build/`, or `fonts/` and update the previews and docs.

## Design system highlights

- Palette: Warm Parchment `#FFFCF7`, Bone Surface `#F6F0E7`, Zinc Ink `#181A20`, Quiet Slate `#5E6470`, Cedar Gold `#B9822D`, Clay Risk `#9A4D3F`.
- Typography: system Chinese-friendly sans stack; no captured source font files.
- Layout: mobile-first `max-w-md` app shell, sticky headers, bottom nav, 100dvh content, responsive desktop expansion as sidebar + workspace + evidence panel.
- Components: advisor chat bubbles, notice panels, structured pressure answer, candidate card, prediction/check panel, report panel, profile summary, data export/delete controls.
- Future micro-interactions: single/multi choice, scale/range selection, redline grading, ranking, advisor understanding confirmation, and candidate feedback, all adapted to Cedar Gold rather than the uploaded reference's teal accent.
- Motion: restrained opacity/y transitions, streamed assistant text, spinner loading. No gamified reward motion.
- Voice: cautious Chinese with `参考`, `线索`, `待验证`, `当前证据显示`, `复盘`, `不确定性`, `下一步`.

## Non-negotiables

- Do not expose raw prompts, embeddings, API keys, headers, debug payloads, or raw transcripts.
- Do not claim diagnostic, relationship-decision, hiring-screening, or fully automated matching authority.
- Do not use purple neon AI gradients, romance-app red/pink defaults, fake precise scores, emoji feature rows, or swipe-game mechanics.
- Do not synthesize logos, runtime icons, avatars, or brand fonts when source evidence has not provided them.
