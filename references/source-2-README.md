# Persona Match 慢社交找人系统 Design System

Reusable Open Design package for Persona Match, a high-trust, backend-driven matching product that uses natural conversation and evidence-based review instead of long questionnaires or swipe-style matching.

## Product Overview

Persona Match Webapp is the current default front-end validation target for the Persona Match product. The source README and Webapp agent rules describe a React/Vite front-end that consumes backend V1 APIs, streams advisor responses through `POST /api/v1/conversations/{sessionId}/turns/stream`, and avoids long-lived local mock business logic for candidates, profile claims, matching reports, gatekeeping, or result assembly.

The primary user-facing surfaces evidenced in source are:

- `AI 沟通`: advisor-style conversation, scenario selection, streamed assistant messages, structured pressure-test answers, recovery notices.
- `探索匹配`: small candidate preview, verification questions, match report, prediction/check panels, feedback submission.
- `我的画像`: readiness/progress review, preference and hard-boundary summaries, evidence cards, data export and delete controls.

The core product capability is not “instant compatibility scoring”. It is a slow-social workflow that gathers relationship expectations and boundaries, asks for specific evidence, shows uncertainty, proposes next verification steps, and keeps final judgment with the user.

The app helps users move from open conversation to a small set of reviewable next steps. It includes advisor prompts, structured pressure-test answers, readiness copy, candidate validation cards, report sections, feedback capture, and data lifecycle controls.

## Product Context

The source code names the captured app metadata as `SyncMatch AI`, while the current Webapp source and project context use Persona Match as the working product identity. This package uses Persona Match for the design-system name and preserves the captured metadata at `assets/source-metadata.json`.

## Source Context

- Canonical setup source: `context/source-context.md`
- Local evidence note: `context/local-code/webapp.md`
- Source folder: `/Users/joeslee/Projects/GitHub/persona-match/webapp`
- Read method: local folder intake
- Main source files captured under: `context/local-code/webapp/files/`
- Preserved high-signal source examples: `source_examples/`
- GitHub repositories linked: none
- Figma files linked: none
- Runtime visual assets/fonts captured: none
- Source product identity metadata preserved at `assets/source-metadata.json`
- Supplemental future micro-interaction reference preserved at `assets/future-micro-interactions-reference.png`

## Package Contents

| Path | Purpose |
| --- | --- |
| `DESIGN.md` | Canonical product, visual, UX, component, motion, voice, and anti-pattern rules |
| `colors_and_type.css` | Reusable CSS variables, type scale, spacing/radius/shadow tokens, and base component classes |
| `provenance.md` | Evidence inventory, token derivation, missing asset notes, and preservation decisions |
| `assets/README.md` | Asset preservation contract and current visual-asset absence note |
| `assets/source-metadata.json` | Byte-for-byte copy of captured product identity metadata; not a visual logo/icon asset |
| `assets/source-derived-product-mark.svg` | Source-metadata-derived review mark for package preview only; not an official source logo |
| `assets/future-micro-interactions-reference.png` | Uploaded future component reference for structured collection and feedback controls; not runtime evidence or brand source |
| `source_examples/` | Substantive original source-backed component/API/copy examples copied outside `context/` |
| `preview/` | Focused review cards for tokens, spacing, components, chat, candidate/report, profile/data, and brand assets |
| `preview/components-micro-interactions.html` | Focused card for future structured micro-interaction components derived from the uploaded reference |
| `ui_kits/app/` | Runnable applied interface kit composed from modular JSX role components, including `MicroInteractionPanel.jsx` |

No root `build/` directory is present because the intake snapshot did not include `context/.../files/build/...` runtime icons or installer assets. No `fonts/` directory is present because no source font files were captured. `assets/source-metadata.json` preserves captured product identity metadata, but it is not a substitute for a real logo, icon, wordmark, or font file. `assets/source-derived-product-mark.svg` is a generated review aid derived from source metadata, not a captured official brand mark.

## Preview Manifest

Keep this manifest synchronized with the actual `preview/*.html` files.

| Preview path | What reviewers should inspect | Demonstrates |
| --- | --- | --- |
| `preview/colors-primary.html` | Core palette roles and semantic usage | Cedar Gold, Bone Surface, Warm Parchment, Zinc Ink, Quiet Slate, Clay Risk from source classes |
| `preview/colors-theme-light.html` | Default mobile app surface in light mode | App shell background, sticky header, bottom navigation, active/inactive states |
| `preview/colors-theme-dark.html` | Dark profile/header treatment without full dark mode | `ProfileView.tsx` dark zinc header, white overlays, warm subtitle |
| `preview/typography-specimens.html` | Chinese product copy scale and line-height | Source-observed 10/12/14/18/20px typography, cautious public-copy language |
| `preview/spacing-tokens.html` | 4px spacing rhythm and mobile gutters | Source-observed 4/8/12/16/20/24/32px layout rhythm |
| `preview/spacing-radius.html` | Radius ladder across controls and cards | 8/12/16/24/32/999px source-derived shapes |
| `preview/spacing-shadows.html` | Allowed elevation tiers | `shadow-sm`, `shadow-md`, phone shell shadow discipline |
| `preview/components-buttons.html` | Primary, secondary, boundary, icon, and nav actions | `继续验证`, `看报告`, export/delete, active nav semantics |
| `preview/components-inputs.html` | Composer, scenario select, structured answer fields | Chat input, focus states, progressive structured pressure answer |
| `preview/components-micro-interactions.html` | Future collection and verification micro-interactions | Preserved reference image plus adapted Persona Match controls: single/multi choice, range, redline grading, ranking, advisor understanding confirmation, candidate feedback |
| `preview/components-chat.html` | Advisor conversation module | Assistant/user/notice/signal bubbles, streamed status, readiness subtitle |
| `preview/components-candidate-report.html` | Matching preview and report module | Candidate card, fit band, prediction evidence counts, report sections, feedback actions |
| `preview/components-profile-data.html` | Profile progress and data/privacy module | Progress panels, evidence cards, hard constraints, export/delete lifecycle |
| `preview/brand-assets.html` | Asset inventory and preservation status | Shows preserved source metadata, the source-derived review mark, the uploaded future micro-interaction reference, documents that no official visual brand/runtime/font assets were captured, and states future preservation instructions |

## Reuse Workflow

1. Read `DESIGN.md` to understand product boundaries and high-trust UX rules.
2. Load `colors_and_type.css` before writing any Persona Match artifact.
3. Review focused cards in `preview/` to confirm token use and component shapes.
4. Inspect `preview/components-micro-interactions.html` before adding structured question-bank, redline, ranking, or feedback controls.
5. Inspect `source_examples/` before changing product copy, chat flow, candidate/report framing, or backend contract assumptions.
6. For app prototypes, start from `ui_kits/app/` rather than inventing a generic dashboard.
7. Preserve real source assets if new evidence appears; do not synthesize logos, fonts, or icons.

## Design System Highlights

- Mobile-first app shell with three stable surfaces: `AI 沟通`, `探索匹配`, `我的画像`.
- Warm neutral trust palette with one brand accent: Cedar Gold `#B9822D`.
- Product copy must use bounded language such as `参考`, `线索`, `待验证`, `当前证据显示`.
- Candidate and report UI must foreground uncertainty and next verification steps before action.
- Future micro-interaction controls should collect evidence gently: one visible group at a time, qualitative labels, explicit uncertainty, and no quiz-like reward loop.
- Backend remains the source of truth for profile, readiness, candidates, gates, reports, and feedback.
- Debug/prompt/embedding/raw transcript details are not normal user-facing UI.

## Package Maintenance

When source evidence changes, update these files together:

- `DESIGN.md`
- `README.md`
- `SKILL.md`
- `colors_and_type.css`
- `provenance.md`
- `preview/*.html`
- `ui_kits/app/README.md`
- `ui_kits/app/components/*.jsx`

Run the design-system package audit before considering the workspace ready.
