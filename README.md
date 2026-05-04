# 🐯 Tall Tiger — A SaaS Studio Landing Site

A premium landing page for **Tall Tiger**, a studio building an upcoming portfolio of bold, design-forward SaaS products. The site sets the tone before the products ship: confident hero, glassy product teasers, and a fully-playable arcade game embedded right into the page.

## Live Site

**[talltiger.net](https://talltiger.net)**

## Sections

- **Hero** — Animated orange ↔ purple gradient backdrop, glassmorphism panels, and a custom hand-drawn tiger SVG logo with a soft glow. The tagline *"Where Bold Ideas Become Reality"* anchors the page.
- **Projects** — A four-card grid teasing the studio's upcoming SaaS lineup: **Alpha**, **Nova**, **Zenith**, and **Stellar**. Each card uses the same glass treatment as the hero so the page reads as one cohesive surface.
- **Sky Pilot Challenge** — An embedded arcade mini-game playable directly in the browser (details below).

## ✈️ Sky Pilot Challenge

A Flappy-Bird-style horizontal scroller built in pure Canvas. Pilot a hand-drawn airplane through an endless wall of gates, collect spinning gold stars for bonus points, and survive as the speed steadily ramps up.

- **Endless gate scroller** — dodge the gaps, score climbs with every gate cleared
- **Gold star pickups** — spinning collectibles sprinkled between gates for bonus points
- **Progressive difficulty** — speed kicks up every 300 frames, no plateau
- **Particle explosion on crash** — a satisfying burst when you clip a wall
- **Persistent best score** — saved to `localStorage`, survives reloads
- **Multi-input controls** — Arrow keys, **W** / **S**, mouse clicks, or touch on mobile

Pick whichever input feels right; the game responds to all of them simultaneously.

## Design

- **Dark mode first** — deep background, high-contrast type, calibrated for evening browsing
- **Glassmorphism** — frosted panels with subtle borders sit on top of the gradient
- **Animated gradient** — slow orange ↔ purple transition that breathes behind the content
- **Custom SVG logo** — original tiger mark, rendered as inline SVG for crisp scaling and a soft glow filter

## Tech Stack

- **Vanilla HTML / CSS / JavaScript** — no framework, no build step, no runtime dependencies
- **Canvas API** — powers the entire Sky Pilot Challenge render loop
- **localStorage** — persists the best-score record between sessions

## Project Structure

```
talltiger.net/
├── index.html      Hero, projects grid, game container
├── style.css       Theme, gradient animation, glassmorphism, layout
├── game.js         Sky Pilot Challenge — render loop, physics, input, scoring
└── logo.svg        Custom tiger logo
```

## Local Preview

Any static file server will do — pick whichever you have on hand:

```bash
# Python (built-in)
python -m http.server 8000

# Node
npx serve
```

Then open `http://localhost:8000` (or whatever port your server prints).

## Authors

- **Anas (Tiger) ElNemr**
- **Ahmed Eltawel**
