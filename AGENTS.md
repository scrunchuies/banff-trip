# Notes for AI agents

Group trip website, live at https://piotrexplores.com. The owner is Piotr.

## Setup

- The whole site is one file, `index.html`: plain HTML, CSS and JavaScript, with no framework or build step.
- GitHub Pages publishes every push to `main` within a few minutes. Keep `CNAME` and `.nojekyll`.
- To test, run `python3 -m http.server 8765` in the repo and open http://localhost:8765. This uses the **live** database, so don't leave test answers, packing ticks or task changes behind.

## Data

- Firebase Firestore, project `red-air-296505`. Collections: `votes` (now only the "Who's in" answers), `tasks`, `payments`, `packing`. The `ideas` collection and old activity votes are still stored but no longer shown.
- Visitors only type a name (anonymous sign-in). Only "Piotr" has a password. Never ask for it or put it in code.
- Only Piotr's login can write to `payments`. Everyone can read it.
- `packing/{person}` holds `items` (ticked item ids) and `at`. Until its rule is published, the site keeps ticks in each browser's `localStorage`.
- The security rules are in the Firebase console, not in this repo. They limit field names, task ids and payment ids, so a new field, task or person needs a rules change that Piotr must publish. Don't loosen the rules.
- The Firebase config in `index.html` is meant to be public.
- Each visitor's cost settings are saved in their browser (`localStorage`), so changing a default in `DEF` doesn't affect people who have already visited.

## Where things are in `index.html`

- Prices and options: `FLIX`, `LIFT`, `FOOD`, `ACT_BUDGET`, `HOTELS`, `RET` (flights), `TASKS`, `PAYERS`.
- Day-by-day plan and its food suggestions: `ITINERARY`. Restaurants, pubs, shops and essentials: `PLACES`.
- Bookings page: `BOOK` (items, links, prices) and `PHOTOS` (Wikimedia Commons pictures; keep the credit and license). "Done" labels follow the `TASKS` checkboxes.
- Packing list: `PACKERS` (people) and `PACK` (items). Don't rename item ids; saved ticks use them.
- Cost math: `costs()`.
- One render function per section: `renderHome`, `renderPlan` (one day at a time), `renderPlaces`, `renderBook`, `renderPack`, `renderCosts`, `renderPays`.
- Pages and sub-pages use the address: `#plan/jan2`, `#guide/groceries`, `#book/first`, `#costs/paid`. `DAYS` and `GUIDE` hold their names; `show()` switches between them.
- Food, groceries, tickets, transport, backup plans and laundry live in the Guide page, not under the itinerary.
- The links, hikes, day options and bus directions are plain HTML, not data.

## Settled: don't change unless Piotr asks

- Group of 7, Dec 30, 2026 to Jan 3, 2027, 1 ski day. Jack sleeps separately, so the hotel is still split 6 ways.
- Dec 30: six people, Jack included, take the 2 PM FlixBus to Banff. Michael lands at 3:30 PM and reaches Banff at 7–7:30 PM.
- Jan 3: 10 AM FlixBus to downtown Calgary, an afternoon there, then Route 500 to the airport for the 8 PM flights.
- Flights: WestJet WS1161 out, WS1166 home, $191 each.
- Hotel: Banff Inn, $1,350 total, $225 each.
- Light "clear winter day" look: snow, spruce, lake turquoise and larch gold, Overpass type, square corners, no emoji icons. Nothing important at the bottom of a long page.
- No rental car.

## How to work

- If a price, date or time changes, update it everywhere it appears: Home, Itinerary, Costs, tasks and payments. Some are written directly in the HTML.
- Show Piotr the change before pushing to `main`.
- This repo and site are public. Don't add private details such as phone numbers, booking codes or passwords.
