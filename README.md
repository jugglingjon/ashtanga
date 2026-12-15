# Ashtanga · The Four Series

A phone-first reference for the first four series of Ashtanga Yoga: Primary, Intermediate, Third (Advanced A) and Fourth (Advanced B). It shows the traditional vinyasa count for every posture, with drishti, alignment cues and modifications, and a link to Kino MacGregor teaching each posture on YouTube.

Built with plain HTML, SCSS and vanilla JavaScript (ES modules), bundled with Vite. It installs to the home screen and works offline.

## Features

- **Home**: the four series as liquid-glass cards.
- **Series screen**: every posture in order, with Sanskrit and English names. Sun Salutations, the fundamental standing sequence and the finishing sequence are shared by all four series and fold away (folded by default for the Intermediate, Third and Fourth series).
- **Tap a posture** to expand its vinyasa count. Each count shows its number, Sanskrit count word, breath (inhale or exhale) and movement. The state of the posture is highlighted. Standard runs ("Sun Salutation entry", "Vinyasa", "Return to standing") collapse into one line that expands on tap.
- **Reference sheet** (Photo · Alignment · Modifications) opens as a bottom sheet on phones and as a docked side panel on wide screens. It has previous/next buttons for the whole practice and a YouTube link. Swipe down, tap ×, press Esc or use the phone's back gesture to close it.
- **Search** filters the list as you type. Matching ignores case, accents, spaces and hyphens, so `supta kurma`, `suptakurm` and `tortoise` all find Supta Kurmasana. Collapsed sections are searched too.
- **Deep links**: every screen, posture and tab has its own URL, e.g. `#/primary/navasana/alignment`.
- Light and dark mode, `prefers-reduced-motion`, `prefers-reduced-transparency`, safe-area insets and 44px tap targets.

## Getting started

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # validates the data, then builds to dist/
npm run preview    # serve the production build
npm run validate   # check the posture data only
npm test           # Playwright tests (phone + desktop)
```

## Project structure

```
index.html
src/
  main.js            screen routing, view transitions, sheet history
  router.js          hash routes: #/ · #/about · #/<series>/<pose>/<tab>
  icons.js           inline SVG icons + placeholder figure
  lib/data.js        loads JSON, resolves series sections, count badges
  lib/steps.js       expands step templates and numbers each vinyasa
  lib/search.js      accent-insensitive matching and highlighting
  views/home.js      home screen
  views/series.js    series screen, accordion, search
  views/steps.js     vinyasa list markup
  views/sheet.js     bottom sheet / side panel, about sheet
  styles/            SCSS: tokens, glass mixins, screens
  data/
    templates.json   reusable step runs (@sun, @vinyasa, @close, …)
    sequences.json   shared sections (sun salutations, standing, finishing)
    series/*.json    the four series
    poses/*.json     posture library
scripts/
  validate-data.js   data checks (runs before every build)
  make-icons.js      renders PNG app icons from public/icons/icon.svg
tests/               Playwright tests
```

## Posture data

Each posture is defined once and referenced by id from the series files.

```json
"paschimottanasana": {
  "sanskrit": "Paschimottanasana",
  "english": "Seated Forward Bend",
  "drishti": "Padhayoragrai (toes)",
  "vinyasas": 14,
  "steps": [
    "@sun",
    { "b": "in", "m": "Jump through, Dandasana", "h": 5, "p": "dandasana" },
    { "b": "ex", "m": "", "u": true },
    { "b": "in", "m": "Hold toes (A), look up" },
    { "b": "ex", "m": "Fold", "h": 5 },
    { "b": "in", "m": "Look up, lengthen" },
    { "b": "ex", "m": "", "u": true },
    { "n": 8, "b": "in", "m": "Take your wrist (D), look up" },
    { "b": "ex", "m": "Fold", "h": 5 },
    { "b": "in", "m": "Look up, lengthen" },
    { "b": "ex", "m": "", "u": true },
    "@vinyasa"
  ],
  "alignment": ["…"],
  "modifications": ["…"]
}
```

| Field | Meaning |
| --- | --- |
| `steps` | Each object is one vinyasa: `b` breath (`in`/`ex`, left out when none is given), `m` movement, `h` breaths held (marks the state), `u: true` for a breath or movement between counts, `p` the id of a sub-posture this step belongs to, `n` to set the count number (to start part-way, as Parivrtta Trikonasana starts at Dve, or to repeat numbers, as Paschimottanasana counts Ashtau to Dasha once per grip). Strings starting with `@` insert a template from `templates.json`. |
| `vinyasas` | The documented total. The validator fails if the steps don't add up to it. |
| `excerpt` | `true` when only the posture's own steps are listed (Halasana's Ashtau, for example); `vinyasas` then gives the full count. |
| `of` | For a posture counted inside another (Supta Kurmasana inside Kurmasana): the parent's id. Its steps are shown with this posture's vinyasas highlighted. |
| `flow` | Steps are shown without numbers (Savasana). |
| `sides` | `true` if practiced on both sides. |
| `pending` | `true` when cues haven't been written yet; the sheet shows a note instead. |
| `image` | `{ "src": "images/poses/navasana.jpg", "alt": "…", "credit": "…" }`. Put files in `public/images/poses/`. Until then the app shows a placeholder. |
| `video` | A YouTube video id. Without one, the link opens a YouTube search for "Kino MacGregor + posture". |

## About the counts

- **Primary Series**: follows a reference Sanskrit vinyasa count. Ekam to Shat take you from Samasthitih to Down Dog, and each posture's count ends back in Down Dog. Each posture's `vinyasas` matches the reference's total and is checked by the validator.
- **Intermediate Series**: follows a reference Sanskrit vinyasa count. Most postures run from Samasthitih to Down Dog and back to Down Dog, as in the Primary Series. Shalabhasana to Parsva Dhanurasana lower to the floor at Chatvari, and Karandavasana, Mayurasana, Nakrasana and Vatayanasana end standing. Bakasana A and B and each of the seven headstands have a count of their own.
- **Third and Fourth**: counts are reconstructed with the full-vinyasa pattern (from Samasthitih and back to standing) and may differ from published charts.
- **Fourth Series**: the posture list varies the most between sources, especially after Marichyasana H, and several postures are marked `pending`.

Everything should be reviewed by a qualified teacher before you rely on it.

## Deploying

`.github/workflows/deploy.yml` publishes `dist/` to GitHub Pages on every push to any branch, so the site always shows the most recently pushed branch. Each run is named after its branch in the Actions tab. To deploy a branch again without pushing, run the workflow from the Actions tab and pick the branch.

Setup:

1. **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. **Settings → Environments → github-pages → Deployment branches and tags: No restriction**. By default only `main` may deploy, and runs from other branches fail at the deploy step.

The build uses relative paths, so it works from `/<repo>/` or any other sub-path.
