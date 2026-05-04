# 🐯 Tall Tiger — SaaS Projects Portfolio

A premium-feeling, single-page landing site for the **Tall Tiger** SaaS portfolio — *Where Bold Ideas Become Reality*. Teases the studio's upcoming products, sets the brand tone (deep-black canvas, glowing orange/purple gradients, glass cards), and hides a fully playable arcade game at the bottom of the page so visitors stay a little longer than they meant to.

Built jointly by **Anas (Tiger) ElNemr** and **Ahmed Eltawel**, November 2025.

## Live

[**talltiger.net**](https://talltiger.net)

## Sections

The page is one long scroll, four sections deep, all wrapped in a `.page-wrapper` over an animated tri-radial gradient that drifts over 20 seconds.

### 1. Hero

- Custom **`logo.svg`** (rendered with a stack of `drop-shadow` filters that give it the warm orange glow), with an inline `🐯 TALL TIGER 🐯` text fallback if the SVG fails to load
- Two-line headline: **"Where Bold Ideas"** in solid white, then **"Become Reality"** in a four-stop animated linear gradient (`#FF6B35 → #FF8C42 → #8B45FF → #FF6B35`) that flows across the text every 8 seconds
- Subhead: *"We're crafting the next generation of SaaS products that don't just solve problems — they transform industries. Get ready to witness innovation that roars."*
- Three glassmorphism badges: **🚀 Launching Soon · 💡 Innovation First · ⚡ Built for Scale**

### 2. Upcoming Projects

A responsive `auto-fit, minmax(280px, 1fr)` grid of four teaser cards. Each card has a glass background, a sweeping orange→purple light-bar that animates across the top edge on hover, and lifts 8px when pointed at.

| Project | Tagline | Status |
|---|---|---|
| 🚀 **Project Alpha** | Revolutionary productivity tool for modern teams | Coming Soon |
| 💡 **Project Nova** | AI-powered analytics platform for businesses | In Development |
| 🎯 **Project Zenith** | Smart workflow automation made simple | Coming Soon |
| 🌟 **Project Stellar** | Next-gen collaboration suite | Planning |

### 3. Sky Pilot Challenge

The interactive section — see [The Tiger Game](#the-tiger-game) below.

### 4. Footer

`© 2025 Tall Tiger. Building the future, one project at a time. 🧡` plus a `mailto:contact@talltiger.net` link.

## The Tiger Game

The discoverable surprise on the page is a fully playable HTML5 Canvas arcade game called **Sky Pilot Challenge** — a Flappy-Bird-style horizontal scroller, hand-drawn entirely in `game.js` with `<canvas>` 2D primitives.

**What you actually do:**

- You pilot a small **airplane** (drawn each frame as an ellipse fuselage in white, two orange triangular wings, a gold triangular nose, and a flickering orange engine trail behind you when in flight)
- **Tall orange walls** scroll in from the right with a fixed 188 px vertical gap; the gap height is randomized per pair. Each wall has a brighter `#FF8C42` highlight strip along its inner edge
- **Spinning ⭐ stars** spawn inside the safe gap of the next incoming wall pair (the spawner is gap-aware so collectibles never appear inside a wall)
- **Floating 🐯 tigers and 🌿 leaves** drift in the background as low-opacity, slowly-rotating decorations — this is where the brand cameo lives

**Controls** (any of these work — every input mode is wired):

- ⬆️ / ⬇️ arrow keys (40 px step)
- `W` / `S` keys
- Mouse-move over the canvas (the airplane smoothly chases the cursor's Y position)
- Touch-drag on mobile

**Scoring & difficulty:**

- **+10** for clearing a wall pair, **+50** for catching a star
- Distance flown is shown in metres alongside score and best score
- Game speed starts at `2` and bumps by `+0.3` every **300 frames** — the longer you survive, the faster the walls and stars come at you
- Best score persists in `localStorage` under the key `skyPilotBest`
- Crashing detonates a 30-particle gold-and-orange explosion at the impact point and shows a tiered end-screen message ("New High Score!" / "Almost beat your record!" / "Keep flying!")

**Visual polish:** every drawn primitive uses `ctx.shadowColor` + `shadowBlur` to give the walls, stars, airplane, and engine plume a soft glow that matches the page palette. A dark navy linear gradient (`#1a1a2e → #16213e → #0f3460`) paints the canvas background each frame.

The score panel below the canvas shows live **Score / Best / Distance**; an animated purple-tinted hint pill ("⌨️ Arrow Keys, W/S, or Mouse to Fly") pulses for the first 4 seconds of every flight, then fades out.

## Tech

- **Vanilla HTML5, CSS3, and JavaScript** — no framework, no build step, no bundler
- **HTML5 Canvas** for all game rendering (~500 lines of plain `ctx.*` calls in `game.js`)
- **`localStorage`** for the Sky Pilot best-score persistence
- **Custom SVG logo** (`logo.svg`, ~570 KB — vector with detailed tiger artwork; the page renders it through a glow stack of `brightness`, `contrast`, and three `drop-shadow` filters)
- **Zero npm dependencies.** `package.json` exists only to expose two convenience scripts that spin up Python's static server

## Design

A confident dark-mode aesthetic — black canvas, orange-glow accents, the occasional purple kicker.

### Colour palette

| Token | Hex | Used for |
|---|---|---|
| Background | `#0A0A0A` | Page base |
| Primary orange | `#FF6B35` | Headline gradient start, walls, button gradient, badge hover, glows |
| Secondary orange | `#FF8C42` | Headline gradient mid, button gradient end, footer link, score values |
| Accent purple | `#8B45FF` | Headline gradient kicker, controls-hint pill border, card sweep gradient |
| Gold | `#FFD700` | Star particles, airplane nose, score-panel value gradients |
| Text | `#FFFFFF` (95 % opacity) | All copy |

The body has a triple-radial-gradient overlay that slowly scales-and-rotates over 20 s (`@keyframes backgroundShift`), giving the page a subtle "breathing" warmth without animating any DOM.

### Typography

System font stack: `-apple-system, BlinkMacSystemFont, 'Segoe UI', 'Inter', 'SF Pro Display', sans-serif`. Headlines run **800–900 weight, -2 to -3 px letter-spacing**; body copy is `400` weight with generous `1.7–1.8` line-height. Section titles are uppercase with `-1 px` tracking.

### Layout & motion

- Container max-width `1200 px`, padded `24 px` (project cards), `40 px` (game container)
- Project grid: `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`
- Hover micro-interactions on every card and badge (4–8 px lift, glow ring, animated light-bar sweep on cards)
- Page-load entrance: hero `fadeInDown 0.8s`, game container `fadeInUp 0.8s`, modals `scaleIn 0.4s` with a slight overshoot easing
- Game canvas: fixed `1000 × 500` internal resolution, scaled responsively via CSS

### Responsive breakpoints

- **`≤ 768 px`** — projects collapse to a single column, hero headline drops from `4.5 / 5 rem` to `2.8 / 3.2 rem`, game canvas height shrinks from 500 → 400 px
- **`≤ 480 px`** — badges stack vertically with a 280 px max width, headline drops further to `2.2 / 2.5 rem`, canvas height 350 px

## Project Structure

```
talltiger.net/
├── index.html        — single-page markup (hero · projects · game · footer)
├── style.css         — full design system, animations, responsive rules
├── game.js           — Sky Pilot canvas game (player, obstacles, stars, particles, clouds)
├── logo.svg          — custom Tall Tiger vector mark
├── package.json      — npm scripts only (no deps)
├── README.md         — this file
├── .gitignore        — node_modules, .DS_Store, .vercel, *.log, .env*
└── Screenshot 2025-11-26 at 11.25.43 PM.png
```

## Local Preview

Pure static — pick whichever HTTP server is closest to hand:

```bash
# Python (matches the npm script in package.json)
python -m http.server 8000

# Node
npx serve

# or any other static server
```

Then open <http://localhost:8000>. There's no build step.

## Authors

- **Anas (Tiger) ElNemr** — [github.com/anaselnemr](https://github.com/anaselnemr)
- **Ahmed Eltawel** — [github.com/ahmedeltawel](https://github.com/ahmedeltawel)

## Acknowledgements

Friendly mirror of the upstream repo at [github.com/ahmedeltawel/talltiger.net](https://github.com/ahmedeltawel/talltiger.net) — same site, two homes.
