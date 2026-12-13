# Northstar puzzle factory

Landing page for an AI factory that builds levels and prototypes for mobile puzzle studios.

The whole site is one file, `index.html`, with no build step and no dependencies apart from Google Fonts.

## What is on the page

- A playable ball-sort level and a bot that solves it with breadth-first search, in the browser
- Scroll-driven scenes: an exploded phone, a wall of 10,000 levels, a six-week comparison, a sketchbook of AI pitfalls and a zoom into the factory core
- "Which level is harder?": two generated levels, scored by the solver
- Ideas, not teams: a test funnel for publishers and investors looking for new games
- Ads from the game: an ad preview with three modes (gameplay video, a playable you can tap, and a fail hook the bot plays from a real dead end) and three skins
- A small level factory for two games, Ball sort and Arrows: a real generator and solver build a batch, reject unbeatable, duplicate or too-easy levels, chart the difficulty curve and show a level from the batch (Arrows levels can be played)
- English and Russian, switchable in the header

## Run locally

Open `index.html` in a browser.

## Deploy

The repository is connected to Vercel. Every push to `main` deploys the site.
