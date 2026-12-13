# Northstar puzzle factory

Landing page for an AI factory that builds levels and prototypes for mobile puzzle studios.

The whole site is one file, `index.html`, with no build step and no dependencies apart from Google Fonts.

## What is on the page

- A playable ball-sort level and a bot that solves it with breadth-first search, in the browser
- Scroll-driven scenes: an exploded phone, a wall of 10,000 levels, a six-week comparison, a sketchbook of AI pitfalls and a zoom into the factory core
- "Which level is harder?": two generated levels, scored by the solver
- Ideas, not teams: a test funnel for publishers and investors, and an idea lab that turns a mechanic, setting and pace into a concept, a prototype, 30 solver-checked levels and three ad formats
- Ads from the game: an ad preview with three modes (a satisfying clear, a playable where you race the bot, and a clutch moment where the solver shows the only move that still wins) and three skins
- A small level factory for two games, Ball sort and Arrows: a real generator and solver build a batch, reject unbeatable, duplicate or too-easy levels, chart the difficulty curve and show a level from the batch (Arrows levels can be played); after two free runs the factory runs out of energy and offers a 15-minute call
- English and Russian, switchable in the header

## Run locally

Open `index.html` in a browser.

## Deploy

The repository is connected to Vercel. Every push to `main` deploys the site.
