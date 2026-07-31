# Laundry Services – Hero Section

A responsive Navbar + Hero section for a laundry service web app, built with pure HTML & CSS.

## Files
- `index.html` – markup
- `style.css` – styling
- `Readme.md` – this file

## Key implementation notes
- **Navbar**: built entirely with `display: inline` / `inline-block` + `float` (no `flex`). Logo floats left, Username floats right, nav links are centered using `position: absolute` + `transform: translateX(-50%)`.
- **Hero section**: two divs (`hero-left`, `hero-right`) laid out with `display: table` / `table-cell` (no `flex`) so they sit side-by-side and vertically center their content.
- **Viewport fit**: Navbar = `8vh`, Hero = `92vh`, and `body { overflow: hidden }` so the whole section fits in one screen with no scrolling (desktop). A media query restores normal scrolling/stacking on small screens.
- **Left div**: heading, description, and a "Book a service today!" CTA button.
- **Right div**: a laundry/washing-machine image sourced from Unsplash.

## How to run
1. Open `index.html` directly in a browser, or
2. Serve the folder with a local server (e.g. VS Code Live Server) and open `index.html`.
