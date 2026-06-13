# Persona Match 慢社交找人系统 Design System

> Category: Custom  
> Surface: mobile-first web, responsive app shell  
> Canonical source: `context/source-context.md` + `context/local-code/webapp.md`

Persona Match 是一个基于自然对话、人格线索与后端证据链的高信任场景化匹配产品。当前可见前端是 React/Vite Webapp，用来验证三类核心用户表面：`AI 沟通`、`探索匹配`、`我的画像`。设计系统必须服务“慢速、可复盘、低承诺”的体验，而不是制造即时判断、强刺激滑卡或伪精确匹配结果。

## 1. Product Context

### Source-backed facts

- Source folder: `/Users/joeslee/Projects/GitHub/persona-match/webapp`
- Evidence note: `context/local-code/webapp.md`
- Product docs: `context/local-code/webapp/files/AGENTS.md`, `context/local-code/webapp/files/package.json`, `context/local-code/webapp/files/metadata.json`
- Main surfaces: `src/App.tsx`, `src/components/ChatView.tsx`, `src/components/ExploreView.tsx`, `src/components/ProfileView.tsx`
- Public copy boundary: `src/components/publicCopy.ts`
- Backend contract: `src/api/personaMatchClient.ts`
- Supplemental future interaction reference: `assets/future-micro-interactions-reference.png`, preserved from the uploaded project image. It informs future structured-collection component patterns only; it is not current runtime evidence, a brand asset, or a new color source.

### What the product is

Persona Match Webapp is the current default front-end validation surface for a backend-driven matching system. It lets a user choose a relationship scenario, answer advisor-style prompts, review gradually formed evidence, inspect a small number of candidates, open a bounded matching report, and submit feedback. The frontend consumes backend V1 APIs and streamed advisor responses; it must not assemble matching results, gate decisions, profile conclusions, or candidate reports locally.

### Core UX promise

The interface should feel like a careful advisor, not a dating marketplace. It should:

- Help users describe relationship expectations, boundaries, and scenario-specific pressure points.
- Show progress as evidence and readiness, not as identity labels or deterministic scores.
- Present candidates as “值得验证 / 需要继续了解” rather than “the answer”.
- Make uncertainty, risk, and next verification steps visible before action.
- Preserve user trust through clear recovery messages, data export/delete affordances, and safe public copy.

## 2. Visual Theme & Atmosphere

The visual atmosphere is quiet, warm, mobile-first, and evidence-led:

- **Warm trust**: parchment and bone surfaces soften sensitive relationship content without becoming beige marketing wallpaper.
- **Grounded authority**: zinc ink and quiet slate keep the interface sober and legible.
- **Single brand accent**: Cedar Gold marks active navigation, primary actions, assistant affordances, verification highlights, and sparse status chips.
- **Cautious risk language**: Clay Risk marks hard constraints, data lifecycle warnings, and retry/recovery notices.
- **Soft progressive reveal**: motion appears as small y-axis/opacity transitions, character streaming, and loading spinners, never as gamified reward animation.
- **Quiet micro-interactions**: future structured controls should feel like advisor prompts, not quiz widgets. Use compact cards, visible user agency, and restrained selected states.

Avoid generic AI gradients, purple neon, romance-app red/pink surfaces, swipe-game dynamics, or fake dashboards with invented precision.

## 3. Color

The source repo does not ship a token file. These reusable tokens are fixed from actual Tailwind class usage in `App.tsx`, `ChatView.tsx`, `ExploreView.tsx`, `ProfileView.tsx`, and from the semantic color names recorded in `AGENTS.md`.

| Token | Value | Source use | Role |
| --- | --- | --- | --- |
| Warm Parchment | `#FFFCF7` | notices, structured answer, graph trace, data boundary | Trust and recovery surface |
| Bone Surface | `#F6F0E7` | assistant avatar, candidate fit panel, profile guidance | Secondary warm surface |
| Zinc Ink | `#181A20` | dark profile header, primary text, notice text | Core foreground |
| Quiet Slate | `#5E6470` | inactive nav, secondary text, helper text | Muted text |
| Cedar Gold | `#B9822D` | active nav, primary buttons, assistant icon, validation highlights | Only brand accent |
| Clay Risk | `#9A4D3F` | hard constraints, delete action, warning borders | Risk and privacy boundary |
| Slate App Background | `#F8FAFC` | app body / explore background | Neutral app canvas |
| Surface White | `#FFFFFF` | cards, chat bubbles, bottom nav | Primary surface |
| Mist Line | `rgba(24,26,32,0.12)` | input borders, graph trace, structured form borders | Soft outline |

### Semantic usage

- `--bg`: Slate App Background for app canvases; Surface White for contained cards.
- `--surface`: Surface White.
- `--surface-warm`: Warm Parchment for notices and recovery prompts.
- `--surface-bone`: Bone Surface for assistant affordances and explanatory panels.
- `--fg`: Zinc Ink.
- `--muted`: Quiet Slate.
- `--border`: Mist Line or Tailwind slate borders for quiet separation.
- `--accent`: Cedar Gold. Use at most two prominent accent moments per screen.
- `--danger`: Clay Risk. Use only for hard constraints, deletion, or boundary warnings.

### Color anti-rules

- Do not introduce purple/blue neon AI styling.
- Do not use romance red or pink as the default brand palette.
- Do not turn Bone Surface into a full-page beige wash; use it as a panel/affordance color.
- Do not invent status colors for model confidence that imply certainty. Use text labels and evidence counts instead.

## 4. Typography

The source uses Tailwind `font-sans` with system fonts; no font files were captured. Use system type to preserve app performance and avoid unlicensed brand assumptions.

```css
--font-display: -apple-system, BlinkMacSystemFont, "SF Pro Display", "PingFang SC", "Microsoft YaHei", system-ui, sans-serif;
--font-body: -apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", "Microsoft YaHei", system-ui, sans-serif;
--font-mono: "SFMono-Regular", "JetBrains Mono", "IBM Plex Mono", ui-monospace, Menlo, monospace;
```

### Type scale

- Micro label: `10px / 1.35`, medium weight. Used for tab labels, readiness subtitles, metadata.
- Caption: `12px / 1.65`. Used for helper text, notices, report body, evidence details.
- Chat/body: `14px / 1.7`. Used for message bubbles, summaries, input text.
- Section label: `14px / 1.45`, bold or semibold. Used above evidence groups.
- Surface title: `18px / 1.3`, semibold. Used for candidate/report titles.
- Profile title: `20px / 1.25`, bold. Used sparingly in top headers.

Use Chinese copy with clear punctuation and short clauses. Avoid oversized marketing headlines inside product surfaces.

## 5. Spacing, Radius, Elevation

### Spacing

The source follows a 4px grid with dense mobile rhythm:

- `4px`: icon/text micro gaps.
- `8px`: compact row gaps, chip padding, bubble inner rhythm.
- `8–12px`: compact notice inner padding, composer padding, bottom control spacing.
- `44px`: baseline height for inputs, selects, choice rows, segmented scale buttons, and feedback actions.
- `12–14px`: short helper cards with one title and one sentence; keep copy line-height near `1.5` and avoid fixed empty bottom bands.
- `16px`: standard card padding, page content gutters.
- `20px`: primary mobile horizontal padding.
- `24px`: profile header vertical padding, section grouping.
- `32px+`: empty states and large vertical separation only.

### Radius

- `8px`: compact select/input panels.
- `12px`: chips, small buttons, prediction/stat cells.
- `16px`: notice panels, summary panels, primary controls.
- `24px`: chat bubbles and rounded cards.
- `32px`: large candidate/profile card shells and the profile header bottom curve.
- `999px`: avatars, bottom composer, icon buttons.

### Elevation

Use minimal elevation:

- `shadow-sm`: candidate cards, icon buttons, chat bubbles.
- `shadow-md`: profile header and active round buttons.
- `shadow-2xl`: desktop phone-shell container only.

No glow, no heavy glassmorphism, no layered ornamental shadows.

## 6. Layout & Composition

### App shell

The current product is mobile-first:

- Outer page centers a `max-w-md` white app shell on desktop.
- Shell height is `100dvh`; bottom navigation is fixed inside the shell.
- Main content scrolls vertically; each top-level tab owns its sticky header.
- Mobile target width is 390px to 430px. Keep hit targets at least 44px.

### Main navigation

The source navigation has three stable surfaces:

1. `AI 沟通`: advisor conversation, scene selection, streamed assistant messages, structured pressure answers.
2. `探索匹配`: candidate preview, verification questions, report panel, feedback actions.
3. `我的画像`: progress review, preferences, evidence cards, hard constraints, data/privacy lifecycle actions.

Do not add generated-designer tabs, viewport switchers, style controls, or fake analytics surfaces.

### Responsive expansion

When designing a wider web or desktop variant, preserve the same product structure:

- Left rail: surfaces and scenario list.
- Main center: conversation or active workflow.
- Right panel: readiness, evidence trace, candidate/report details, or privacy/data controls.
- Avoid equal-width three-card dashboards. Use asymmetric layout with the active workflow receiving the most space.

## 7. Components

### App Shell

- Container: white app surface, `max-width: 448px` in mobile preview, full viewport height.
- Desktop expansion: shell can split into sidebar + workspace + evidence panel.
- Chrome: bottom nav for mobile; left rail acceptable for desktop.

### Bottom Navigation / Surface Rail

- Three items exactly map to product surfaces.
- Active state: Cedar Gold icon/text, slightly heavier stroke or type.
- Inactive state: Quiet Slate, hover to Zinc Ink.
- Do not introduce icons for every section; use icons only where they clarify action state.

### Chat Header

- Shows product label and readiness subtitle.
- Includes scenario selector when appropriate.
- Sticky top, white or translucent white background, quiet bottom border.

### Message Bubble

- User bubble: Cedar Gold fill, white text, rounded top-right corner reduced.
- Assistant bubble: Surface White, slate border, slate text, rounded top-left corner reduced.
- Notice bubble: full-width Slate/Bone surface, no avatar, smaller type.
- Signal bubble: amber-tinted surface only for analysis/status lines.

### Input Composer

- Rounded-full input row with slate border.
- Composer outer row is `44px` minimum height; the circular send affordance is a `34px` visual button nested inside that row.
- Single-line text inputs and selects fill their container width, share a `44px` control height, use `14px` horizontal padding, zero vertical padding, and a `20px` text line box so the baseline stays visually centered.
- Multi-line text areas use the same border/radius language but have their own contract: `min-height: 76px`, `9px` vertical padding, and `1.5` line-height. Do not reuse single-line input padding for text areas.
- Selects must use the `pm-select` wrapper so the dropdown caret is drawn by the design system, vertically centered against the `44px` wrapper, and not left to browser-default placement.
- Range controls use the dedicated `pm-range` contract, not the boxed `pm-input` field contract.
- Focus state changes border to Cedar Gold and surface to white.
- Send button is circular; use the centered `pm-send-icon` chevron rather than a text glyph; disabled state is slate.
- Placeholder must state the current action boundary, not generic “Ask anything”.

### Structured Pressure Answer

- Hidden behind a compact “结构化回答” entrance by default.
- Expanded panel uses Warm Parchment, Mist Line, 8px controls, and low-density fields.
- Options should remain visible and editable; do not force all question-bank fields into the first view.

### Future Micro-Interaction Component Family

The uploaded reference image adds a future component family for relationship-scenario collection and verification. Use these patterns when the product needs more structure than free chat, but still keep them subordinate to the advisor conversation:

- **自由文本输入**: assistant prompt plus rounded composer. Placeholder should name the current boundary, for example `补充一个具体情境...`, not generic `说点什么`.
- **单选 / 多选**: quiet radio or checkbox rows inside a white or Warm Parchment card. Show maximum selections in helper text when constrained; disable excess choices instead of hiding them.
- **二元确认**: use for low-commitment confirmation such as `接受 / 不接受` or `准确 / 需要补充`. Never frame the reject action as failure.
- **分段程度选择**: 1-5 or 3-level controls may capture self-rated tolerance or confidence. Labels must be qualitative (`完全不能`, `可以协商`, `完全可以`) rather than precise compatibility scores.
- **阈值 / 范围选择**: use sliders only for concrete bounds such as budget, age range, distance, cadence, or response-time tolerance. Always show the selected value in text.
- **红线分级**: hard constraints should use Clay Risk for `绝不接受`, Cedar Gold/Bone for negotiable states, and neutral slate for `不重要`. Do not turn redline categories into attraction scores.
- **强制二选一**: use sparingly for tradeoff discovery. Include an escape route nearby (`需要补充说明` or `暂不确定`) when the tradeoff is sensitive.
- **排序**: rank at most 5 items at a time. Provide accessible move buttons in addition to drag handles.
- **顾问理解确认卡**: summarize the assistant's interpretation in one bounded paragraph, then offer `准确`, `需要补充`, `不准确`.
- **候选反馈卡**: actions should be `愿意继续`, `暂不确定`, `不愿继续` with optional reason chips. Reasons are feedback signals, not final judgments.

Implementation rules:

- Map selected, positive, and primary states to Cedar Gold. The teal used in the uploaded reference is visual inspiration only and must not become a second brand accent unless future source evidence promotes it.
- Use Surface White cards, Slate/Bone helper panels, 12-16px internal spacing, 12-24px radii, and 44px minimum hit targets for choice rows, segmented controls, and feedback actions.
- Keep one structured control group visible at a time inside the chat surface. If more questions are needed, reveal them step by step.
- Persist user agency in copy: `当前理解`, `可补充`, `先跳过`, `建议先验证`.
- Do not expose internal question-bank IDs, scoring weights, confidence internals, or raw embedding/profile terms.

### Candidate Card

- White card, 32px radius, soft border/shadow.
- Candidate identity is a code, not a full personal profile.
- Fit band is a textual chip (`值得优先了解`, `适合先验证`, `需要谨慎判断`).
- Show verification note and questions before the primary continue action.
- Action hierarchy: secondary `看报告`; primary `继续验证`.

### Prediction / Match Check Panel

- Use bounded qualitative labels (`偏高`, `中等`, `偏低`) and evidence counts.
- Never show fake precise percentages when source data is not provided.
- Explanation copy must pass `publicCopy.ts` style: safe, non-absolute, evidence-first.

### Profile Summary Panel

- White or Slate/Bone panel with check icons.
- Show progress, preferences, evidence, hard constraints, and correction entry as separate groups.
- Do not expose raw profile version, internal claim IDs, embeddings, prompt bodies, or debug traces in normal UI.

### Data & Privacy Controls

- Use Warm Parchment surface.
- Export summary action is Cedar/Bone.
- Delete action is white with Clay Risk border/text and a confirm step.
- Copy must state the operation boundary in plain language.

## 8. Motion & Interaction

Source motion uses `motion/react`, opacity/y transitions, spinner rotation, and streamed text. Preserve that restraint:

- Entry transitions: `opacity: 0 -> 1`, `translateY: 10-20px -> 0`, duration around 160-220ms.
- Streaming assistant text may reveal character-by-character around 18ms per tick.
- Loading refresh icon may spin.
- Hover/focus transitions should be color and border only.
- Micro-interaction state changes should use border/background fades and small check/selection swaps. Avoid bouncing, celebratory transitions, progress fireworks, or gamified completion loops.
- Do not animate relationship outcomes, create confetti, or gamify matches.
- Respect `prefers-reduced-motion`; reduce transforms to opacity.

## 9. Voice & Brand

Product copy is part of the design system. Use cautious, high-trust Chinese:

- Preferred terms: `参考`, `线索`, `待验证`, `当前证据显示`, `建议先验证`, `复盘`, `边界`, `不确定性`, `下一步`.
- Avoid: `一定`, `注定`, `完全不合适`, `人格缺陷`, `100%`, `命中`, `灵魂伴侣`, `诊断`, `筛选掉`.
- Result order: scenario boundary -> evidence summary -> uncertainty/risk -> next action.
- Candidate and report surfaces should make user agency explicit: the product supports judgment; it does not replace it.

## 10. Anti-patterns

- Do not create Tinder-like swipe cards or attraction scoring.
- Do not make a landing page when asked for product UI.
- Do not expose internal state labels, raw prompt/debug payloads, embeddings, API keys, headers, or transcript dumps.
- Do not local-mock candidates, profiles, gates, or matching reports in a way that looks authoritative.
- Do not use generic AI purple gradients, neon glows, emoji feature rows, or fake dashboards.
- Do not invent logos, avatars, runtime icons, fonts, or brand marks; preserve source assets when present, and state absence when not captured.
- Do not over-densify the first view with the full question bank. Default to lightweight entry with progressive disclosure.

## 11. Package Use Rules

Before generating new Persona Match artifacts, future agents should read:

1. `README.md` for package structure, source basis, preview manifest, and reuse workflow.
2. `DESIGN.md` for canonical product and UX rules.
3. `colors_and_type.css` for reusable tokens and component classes.
4. `preview/` cards for focused visual review.
5. `source_examples/` for original source-backed implementation patterns.
6. `assets/future-micro-interactions-reference.png` and `preview/components-micro-interactions.html` when adding structured collection, redline, ranking, or feedback controls.
7. `ui_kits/app/` for a runnable applied interface kit.

If new source evidence later captures logos, app icons, tray icons, runtime assets, or font files, preserve them byte-for-byte in `assets/`, `build/`, or `fonts/`, then update `README.md`, `SKILL.md`, `colors_and_type.css`, and `preview/brand-assets.html`.

## Provenance

Formalized by Open Design from candidate c5be3353-e8c2-4032-bb97-70c49e5ca7b1.
