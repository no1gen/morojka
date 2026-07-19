# MÖRO

An awwwards-leaning landing page for a small-batch gelato house, with an interactive 3D ice cream you can spin and re-flavor.

## Live preview

[Explore MÖRO in the browser](https://morojka.vercel.app) — no installation required.

For a local copy, open `index.html` in a browser; there is no build step.

## Highlights

- **Procedural 3D sundae** built in Three.js — faceted scoops, waffle cone, sprinkles, cherry. Auto-rotates, follows the cursor, and is draggable.
- **Interactive flavor picker** — six chips recolor the top scoop with a springy squash-pop, driven from the render loop.
- **Light + dark** themes via `prefers-color-scheme` (the canvas is transparent and works in both).
- **Eight sections** — hero, flavors, craft, marquee, how it's made, testimonials, CTA, footer.
- **Robust & accessible** — dependency-free page chrome (content reveals even if a CDN fails), full `prefers-reduced-motion` fallback, and a single-column mobile layout.

## Stack

Single self-contained `index.html`. Three.js + GSAP ScrollTrigger + Fontshare (Clash Display / General Sans) loaded from CDN, so it needs internet on first load.
