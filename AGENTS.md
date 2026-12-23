# Notes for AI agents

Group trip website, live at https://piotrexplores.com. The owner is Piotr.

## Setup

- The whole site is one file, `index.html`: plain HTML, CSS and JavaScript, with no framework or build step.
- GitHub Pages publishes every push to `main` within a few minutes. Keep `CNAME` and `.nojekyll`.
- To test, run `python3 -m http.server 8765` in the repo and open http://localhost:8765. This uses the **live** database, so don't leave test votes, ideas or task changes behind.

## Data

- Firebase Firestore, project `red-air-296505`. Collections: `votes`, `ideas`, `tasks`, `payments`.
- Visitors only type a name (anonymous sign-in). Only "Piotr" has a password. Never ask for it or put it in code.
- Only Piotr's login can write to `payments`. Everyone can read it.
- The security rules are in the Firebase console, not in this repo. They limit field names, task ids and payment ids, so a new field, task or person needs a rules change that Piotr must publish. Don't loosen the rules.
- The Firebase config in `index.html` is meant to be public.
- Each visitor's cost settings are saved in their browser (`localStorage`), so changing a default in `DEF` doesn't affect people who have already visited.

## Where things are in `index.html`

- Prices and options: `FLIX`, `LIFT`, `FOOD`, `ACT_BUDGET`, `HOTELS`, `RET` (flights), `ACTS`, `TASKS`, `PAYERS`.
- Cost math: `costs()`.
- One render function per section: `renderHome`, `renderPlan`, `renderCosts`, `renderVote`, `renderIdeas`, `renderPays`.
- The links, hikes, day options and bus directions are plain HTML, not data.

## Settled: don't change unless Piotr asks

- Group of 6, Dec 30, 2026 to Jan 3, 2027, 1 ski day.
- Flights: WestJet WS1161 out, WS1166 home, $191 each.
- Hotel: Banff Inn, $1,350 total, $225 each.
- Dark "Alpine night" look, Sora headings, current layout.
- No rental car.

## How to work

- If a price, date or time changes, update it everywhere it appears: Home, Plan, Costs, Vote, tasks and payments. Some are written directly in the HTML.
- Show Piotr the change before pushing to `main`.
- This repo and site are public. Don't add private details such as phone numbers, booking codes or passwords.
