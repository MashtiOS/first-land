# The First Land leaderboard

A Cloudflare Worker with a D1 database. It keeps today's map scores, arcade style.
It never trusts a score: each entry is the day's moves, which the worker replays with
the game's own rules (copied from the game into `worker.js`) to compute the score itself.

## Setting it up (once, about 10 minutes, free)

1. Make a free account at https://dash.cloudflare.com/sign-up.
2. **The database.** In the left menu: *Storage & Databases* → *D1 SQL Database* →
   *Create database*. Name it `first-land`, then *Create*. (The worker builds its own
   table the first time it runs.)
3. **The worker.** In the left menu: *Compute (Workers)* → *Workers & Pages* → *Create* →
   *Start with Hello World* → name it `first-land-board` → *Deploy*.
4. **Its code.** On the new worker, choose *Edit code*. Delete everything in the editor,
   paste in the whole of [`worker.js`](worker.js) (open it, then *Raw*, select all, copy),
   and press *Deploy*.
5. **Connect the two.** On the worker: *Settings* → *Bindings* → *Add* → *D1 database*.
   Variable name `DB` (exactly), database `first-land`. Save, and deploy if asked.
6. Open the worker's address (it looks like `https://first-land-board.<you>.workers.dev`).
   It should answer `{"ok":true,"game":"First Land",…}`.
7. Send that address to Claude, who puts it into the game. (The game talks only to the
   address built into it. `?lb=` on the game's link is for testing against a server on
   your own machine, e.g. `?lb=http://localhost:8787`; any other address is ignored.)

## Keeping it in step with the game

`worker.js` is generated from the game page by `scripts/build-first-land-worker.mjs` in
the design repository. If the scoring rules change, the worker must be rebuilt and pasted
in again (step 4), or it will refuse or misjudge maps played under the new rules.

## What it stores

Per day and name: the name, the computed score, the moves, the map's region names and the
time it arrived. One entry per name per day (names ignore capitals); a later map under the
same name replaces it only if it scores higher. Names are not accounts: anyone can type
any name, which is fine among friends.

## Endpoints

- `GET /board?date=YYYY-MM-DD`: that day's top 25, the count, and the 10 best scores ever.
- `GET /map?date=YYYY-MM-DD&name=NAME`: one map's moves and region names, for viewing it.
- `POST /submit` with `{date, name, moves, names}`: replays and records the map.
