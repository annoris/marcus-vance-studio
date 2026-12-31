<div align="center">
  <h1>Marcus Vance Studio (`MV`) — Interactive Twin-Wheel Developer Portfolio</h1>

  <p>
    <strong>A locked <code>100vw × 100vh</code> creative developer portfolio featuring a counter-rotating twin-wheel stage, live London telemetry HUD, ambient peer presence cursors, a <code>⌘K</code> Command Palette, and 6 glassmorphic studio drawers—built with pure HTML5, CSS3, and Vanilla ES6.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/marcus-vance-studio/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Fmarcus--vance--studio-4F9CF9?style=for-the-badge&labelColor=141619" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/marcus-vance-studio">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Fmarcus--vance--studio-F3F5F8?style=for-the-badge&labelColor=141619" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-Semantic-141619?style=for-the-badge&logo=html5&logoColor=F3F5F8" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-Obsidian%20%26%20Cobalt-4F9CF9?style=for-the-badge&logo=css3&logoColor=141619" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla%20ES6-98A1AE?style=for-the-badge&logo=javascript&logoColor=141619" alt="Vanilla ES6" />
    <img src="https://img.shields.io/badge/Dependencies-Zero-1C1F24?style=for-the-badge&labelColor=141619" alt="Zero Dependencies" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/marcus-vance-studio/">
    <img src="./assets/marcus-vance-demo.gif" alt="Marcus Vance Studio twin-wheel portfolio preview" width="100%" />
  </a>
  <br />
  <sub><em>Live twin-wheel stage preview — <a href="https://annorisfdez.github.io/marcus-vance-studio/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**Marcus Vance Studio (`MV`)** is an interactive, non-scrolling portfolio built inside a locked **`100vw × 100vh` viewport stage**. Dual counter-rotating radial wheels let visitors glide through **12 curated projects** with bespoke geometric SVG emblems, while a live telemetry HUD reports London time (`LDN::`), `FPS`, `LCP`, active presence count, and booking status. A keyboard-first **`⌘K` Command Palette**, Dark/Light theme switcher, ambient peer presence cursors, and **6 slide-over studio drawers** complete the experience with zero build tools or runtime dependencies.

---

## What Problem It Solves

Most developer portfolios default to predictable vertical grids that blur together after a few seconds. **Marcus Vance Studio** solves this by transforming project browsing into a **tactile, instrument-like interface**—combining physical wheel inertia, real-time performance telemetry, and fast keyboard switching while keeping initial loads crisp and dependency-free.

---

## Who It's For

- **Creative developers, design engineers, and studio founders** looking for an unforgettable interactive portfolio structure.
- **Product designers** exploring dark/light token duality (**Obsidian Slate** `#141619` vs. **Cool Stone Paper** `#E4E6E9`) with **Glacial Cobalt** (`#4F9CF9`) accents.
- **Frontend builders** studying radial wheel transforms, pointer/wheel/keyboard input unification, and `⌘K` command palettes in **Vanilla ES6**.

---

## Key Features

- **Counter-Rotating Twin-Wheel Stage (`100vw × 100vh`):** One radial wheel rotates custom geometric SVG project tiles while the paired stage reveals full-bleed project artwork and metadata—controllable via mouse wheel, touch/pointer drag, or arrow keys.
- **Live Telemetry HUD:** Displays a real-time London GMT/BST clock (`LDN::`), live `requestAnimationFrame` `FPS` monitor, `LCP` metric, `ONLINE` counter, `PRESENCE::ON/OFF` toggle, and `BOOKING` shortcut.
- **Ambient Multiplayer Presence Cursors:** Smoothly gliding peer cursors (`pointer-events: none`) paired with subtle presence toast notifications and instant one-click toggling.
- **Keyboard-First `⌘K` Command Palette:** Jump instantly to any of the 12 projects, open any of the 6 studio drawers, toggle Dark/Light mode, or control presence indicators.
- **12 Curated Projects & Bespoke SVG Marks:** Includes works such as *Kestrel*, *Monolith OS*, and *Tactile Form*, each paired with discipline tags, year metadata, and a custom geometric emblem.
- **6 Glassmorphic Slide-Over Drawers:** Seamless panels for **About**, **Lab**, **Writing**, **Studio**, **Contact**, and **What's new** with backdrop blur and `Escape` dismissal.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Markup** | Semantic HTML5 (locked `100vh` viewport stage + drawer templates) |
| **Styling** | CSS3 Custom Properties (Obsidian Slate Dark & Cool Stone Paper Light themes) |
| **Typography** | `Geist` / `Inter` display sans & `Geist Mono` / `JetBrains Mono` telemetry |
| **Scripting** | Vanilla ES6 JavaScript (zero build steps, zero dependencies) |
| **Graphics** | Custom geometric SVG emblems & 12 curated project visuals |
| **Hosting** | GitHub Pages (static deployment directly from `main`) |

---

## Live Demo

Explore the live interactive studio here: **[https://annorisfdez.github.io/marcus-vance-studio/](https://annorisfdez.github.io/marcus-vance-studio/)**

**What to try:**
1. Scroll your mouse wheel, drag, or press **Arrow keys (`↑` / `↓`)** to rotate the twin radial wheels between projects like *Kestrel*, *Monolith OS*, and *Tactile Form*.
2. Press **`⌘K` (or `Ctrl+K`)** to open the **Command Palette** and jump between projects, drawers, or toggle between **Obsidian Slate (Dark)** and **Cool Stone Paper (Light)**.
3. Click **About**, **Lab**, **Writing**, or **Studio** in the top bar to open the glassmorphic slide-over drawers and inspect the live telemetry HUD (`FPS`, `LCP`, `LDN::`).

---

## How to Install & Run Locally

Zero dependencies or build steps are required—everything runs directly from the `main` branch:

```bash
git clone https://github.com/annorisfdez/marcus-vance-studio.git
cd marcus-vance-studio
python3 -m http.server 8080
```

Alternatively, using Node:

```bash
npx serve .
```

Open `http://localhost:8080` in your browser to explore the twin-wheel stage locally.

---

## Key Screenshots

### Live Interactive Stage Walkthrough

| Twin-Wheel Stage — `N°01` Kestrel (`1440×900`) | Rotated Stage — `N°04` Monolith OS |
| :---: | :---: |
| <img src="./screenshots/01-hero.png" alt="Marcus Vance Studio — Kestrel" width="420" /> | <img src="./screenshots/02-mid-top.png" alt="Marcus Vance Studio — Monolith OS" width="420" /> |

| Rotated Stage — `N°08` Tactile Form | Glassmorphic About Drawer Overlay |
| :---: | :---: |
| <img src="./screenshots/03-mid-bottom.png" alt="Marcus Vance Studio — Tactile Form" width="420" /> | <img src="./screenshots/04-footer.png" alt="Marcus Vance Studio — About Drawer" width="420" /> |

<div align="center">
  <p><strong>Mobile Twin-Wheel View (<code>390×844</code>)</strong></p>
  <img src="./screenshots/05-mobile.png" alt="Marcus Vance Studio Mobile View" width="280" />
</div>

### Featured Project Artwork

| `project-01.jpg` | `project-02.jpg` | `project-03.jpg` | `project-04.jpg` |
| :---: | :---: | :---: | :---: |
| <img src="./assets/images/project-01.jpg" alt="Project 01 Artwork" width="195" /> | <img src="./assets/images/project-02.jpg" alt="Project 02 Artwork" width="195" /> | <img src="./assets/images/project-03.jpg" alt="Project 03 Artwork" width="195" /> | <img src="./assets/images/project-04.jpg" alt="Project 04 Artwork" width="195" /> |

---

## What I Learned Building It

- **Synchronizing dual radial geometry:** Keeping the visual artwork stack and geometric emblem wheel mathematically aligned across mouse wheel, drag gestures, and discrete keyboard steps.
- **Designing a calm telemetry HUD:** Presenting live `FPS`, `LCP`, and timezone data in compact monospace micro-labels so the stage feels engineered without distracting from project artwork.
- **Zero-dependency theme duality:** Structuring CSS custom properties cleanly so switching between Dark Obsidian Slate and Light Cool Stone Paper updates every card, wheel tile, and glass drawer instantly.
- **Desktop-to-mobile stage adaptation:** Re-orienting the twin-wheel composition cleanly for portrait mobile screens (`390×844`) while preserving tactile navigation and legibility.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages directly from `main` with all 12 projects, 6 slide-over drawers, and telemetry HUD active. See [LICENSE](LICENSE) for usage terms.

**Planned improvements:**
- Expanded **full case-study drawer views** with multi-image galleries and architecture notes for every project.
- Optional **subtle mechanical wheel tick audio** with a dedicated mute control in the telemetry HUD.
- Deep-linked **URL hash routing** (`#project/04`, `#drawer/about`) so specific states can be bookmarked and shared.
- Enhanced **`prefers-reduced-motion` support** snapping wheel transitions smoothly without spring overshoot.
