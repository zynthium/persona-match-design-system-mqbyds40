# Persona Match App UI Kit

This kit is an applied, runnable Persona Match interface example for future Open Design artifacts. It is based on the captured Webapp source surfaces rather than a generic dashboard.

## Structure

| Path | Purpose |
| --- | --- |
| `index.html` | Browser entry that loads React, Babel, `../../colors_and_type.css`, `styles.css`, and the component files |
| `styles.css` | Layout and component styling for the applied kit |
| `components/App.jsx` | Composes the full product surface and manages lightweight UI state |
| `components/Sidebar.jsx` | Product surface navigation and privacy boundary summary |
| `components/AssistantsList.jsx` | Scenario/readiness rail based on advisor collection flow |
| `components/ChatArea.jsx` | Main workspace variants for chat, explore, and profile surfaces |
| `components/MessageBubble.jsx` | Assistant/user/notice/signal bubble primitive |
| `components/InputBar.jsx` | Editable chat composer with send action |
| `components/MicroInteractionPanel.jsx` | Future structured collection, range, advisor-confirmation, and candidate-feedback micro-interaction panel |

## Usage Workflow

1. Open `ui_kits/app/index.html` from the project preview.
2. Confirm the entry page renders the composed `App` component.
3. Use this kit as the starting point for Persona Match app prototypes.
4. Keep `../../colors_and_type.css` loaded first so visual tokens remain canonical.
5. Extend role components instead of collapsing the interface into one static mock.

## Design Notes

- The kit expands the source mobile app shell into a desktop review surface with a left product rail, scenario/readiness rail, and main workspace.
- The three stable surfaces remain `AI 沟通`, `探索匹配`, and `我的画像`.
- Copy follows `publicCopy.ts` boundaries: evidence, uncertainty, next verification, and user agency.
- `MicroInteractionPanel.jsx` adapts the uploaded future component reference into Persona Match controls without adopting the reference image's teal accent as a new brand color.
- Composer, select, choice, scale, range, and feedback controls follow the shared input contract from `colors_and_type.css`: single-line fields are 44px tall with a 20px text line box, text areas use their own 76px multiline contract, selects use `pm-select` for the centered caret, and range sliders use `pm-range`, not the boxed `pm-input` style.
- Candidate/report and profile/data examples use qualitative labels and evidence counts, not fake precise compatibility scores.
- The kit intentionally does not include generated-design controls, theme knobs, viewport selectors, or fake model settings.

## Source Basis

- `context/local-code/webapp/files/src/App.tsx`
- `context/local-code/webapp/files/src/components/ChatView.tsx`
- `context/local-code/webapp/files/src/components/ExploreView.tsx`
- `context/local-code/webapp/files/src/components/ProfileView.tsx`
- `context/local-code/webapp/files/src/components/publicCopy.ts`
- `context/local-code/webapp/files/src/api/personaMatchClient.ts`
- `assets/future-micro-interactions-reference.png` as a supplemental future interaction reference

Every directly loaded JSX component exposes a browser global, matching the reusable kit contract.
