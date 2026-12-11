# VirusBetaTester — Personal Portfolio

Personal portfolio website of **Trần Hoàng Duy (`VirusBetaTester`)** — **FullStack Developer**, **AI Application**, and **IT Support & Helpdesk** specialist.

Built as a **100% self-contained single-file web application** (`index.html`) with zero external CDN dependencies: fonts, optimized imagery, SVG icons, styles, interactive JavaScript, and background audio are all bundled inline so it runs reliably both offline and on static hosting (GitHub Pages, Netlify, Vercel).

## Key Features

- **Cinematic Welcome Intro & Split-Curtain Transition**: Two-beat kinetic masked typography + glyph-scramble decode (`VirusBetaTester.`) over a 60 FPS ambient canvas, transitioning smoothly into the Hero via a split-curtain reveal (with instant `ESC` skip, `prefers-reduced-motion` respect, and on-demand replay from Footer, `Ctrl+K`, or Terminal).
- **Obsidian Glass (Dark) & Studio Porcelain (Light) Themes**: Persisted via `localStorage` (`vbt-theme`) with no-FOUC bootstrap and smooth `document.startViewTransition` radial reveal.
- **Full Bilingual Support (`VI` / `EN`)**: Complete runtime language switching persisted in `localStorage` (`vbt-language`).
- **Interactive 60 FPS Hero & 3D Bento Layout**:
  - Force-field interactive vector mesh canvas (auto-pauses off-screen and on hidden tabs).
  - Multi-layer 3D parallax portrait stage with dynamic specular glare.
  - Pointer-tracked spotlight borders and responsive 3D tilt across About, Expertise, Capabilities Bento Grid, Projects, and Social cards.
- **Projects Showcase & Quick-View Modal**: Interactive overview for `BlogHub`, `InboxSystemManagement`, and `EduShare` with direct GitHub links and quick-view preview modal.
- **Holographic Certifications Vault (`#certifications`)**: Showcases 4 verified credentials (`Gemini Certified Educator`, `Front-End Programming — PTIT × Rikkei Education`, `Microsoft Office Specialist — Associate`, and `TOEIC 700`) with pointer-tracked holographic foil sheen, category filter pills, animated TOEIC dual-score bars, and full-resolution lightbox preview.
- **Hands-On `WannaCry & MEMZ` Incident Recovery Lab**: Scroll-driven and interactive 3-phase recovery visualizer (`Threat Active` → `Isolate & Scan` → `System Restored`) with live bilingual telemetry logs, simulation replay, and attributed reference gallery lightbox.
- **Interactive Developer Terminal (`#terminal`)**: Supports `Tab` autocomplete with ghost preview, `↑`/`↓` command history, animated `diagnose` stream, and live UI controls (`theme`, `lang`, `fx`, `sound`, `welcome`).
- **Embedded Audio & Mute/Unmute Control**: Bundles the portfolio sound track inline and enables sound by default on every visit (immediate autoplay where permitted by browser policy, with automatic first-interaction unlock fallback), featuring smooth volume fade-in/out, animated equalizer bars, per-session Mute/Unmute toggle, and tab-visibility pause/resume.
- **Command Palette (`Ctrl+K` / `Cmd+K`)**: Diacritic-insensitive search across all sections plus quick actions (Sound, Replay Intro, Theme, Language, FX).

## Interactive Controls & Commands

| Control / Command | Action |
| :--- | :--- |
| `Ctrl+K` / `Cmd+K` | Open quick navigation & actions palette (`Esc` closes immediately) |
| Header `Bật tiếng` / `Mute` | Toggle website audio with smooth volume fade |
| Header `FX` | Toggle animations (also respects OS `prefers-reduced-motion`) |
| Header Sun/Moon | Toggle Dark / Light mode |
| Header `VI` / `EN` | Switch Vietnamese / English interface |
| Terminal: `help`, `about`, `skills`, `projects`, `whoami`, `social`, `contact`, `diagnose`, `theme`, `lang`, `fx`, `sound`, `welcome`, `clear` | Interactive CLI inspection and live UI control |

## Project Structure

```text
My_Portfolio/
├── index.html   # Complete self-contained portfolio (HTML, CSS, JS, Inter font, images, audio)
├── .nojekyll    # Disables Jekyll processing on GitHub Pages for direct static serving
└── README.md    # Project documentation
```

## Run Locally

No build step or package installation is required.

1. **Direct open**: Double-click `index.html` to open it in any modern browser.
2. **Local HTTP server** (recommended for testing `localStorage` and View Transitions):

```bash
python -m http.server 4173
```

Then open `http://127.0.0.1:4173/index.html`.

## Deploy to GitHub Pages

1. Go to repository **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch **`main`** and folder **`/ (root)`**, then save.
4. GitHub Pages will publish `index.html` directly (with `.nojekyll` bypassing Jekyll).

## Credits & Licenses

- **Inter Variable Font**: Embedded inline — SIL Open Font License 1.1 ([rsms/inter](https://github.com/rsms/inter)).
- **Brand Icons**: Inline SVG paths — Simple Icons (CC0-1.0).
- **Malware Reference Images**: Attributed directly in-page to Wikipedia / Securelist (WannaCry) and Squewed / Wikimedia Commons (MEMZ).
