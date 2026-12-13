# trainsworld — overview report

Written 2026-12-05 for the *Trainsworld Overhaul* fork
([Almer113/trainsworld-revamp](https://github.com/Almer113/trainsworld-revamp)).

**How this report was made**
- I cloned the fork into this folder. It is identical to upstream [circularsquare/trainsworld](https://github.com/circularsquare/trainsworld) at commit `3a340c4` ("sync to maps a7180878 (2026-11-26)"), which is added as the `upstream` remote.
- I played the hosted game at <https://anita.garden/trainsworld/> (build 3449) in a browser.
- Three research passes covered:
  - the code and docs;
  - the player wikis (the in-repo `trainworld/wiki/` and the fan site <https://trainsworld.org/>);
  - the data host <https://data.anita.garden/trainworld/>.
- I set up the game locally on this machine; see section 5.

All repo paths are written from the repo root. The game folder is called `trainworld/`, without the "s", because that was the game's working name.

---

## 1. What the game is

trainsworld is a browser railway and transit building game on a map of the whole real world. You lay track, build stations and set up lines. The game then works out, from real population, jobs and road data, who rides your trains and who drives or walks.

**Who makes it**
- It is designed by **Anita Chen**. Most of the code was written by Claude, working with her (README).
- The code is **AGPL-3.0**; the data is **ODbL**.
- It is young: changelog v0.1 came out on 2026-11-09 and v0.4.7.1 on 2026-11-26. The hosted build is 3449.
- Its stated lineage is Subway Builder's data-driven demand combined with NIMBY Rails' whole world (SPEC.md).

**There is no win condition.** You chase these instead:
- **Points**, per city and for the whole network, on a forecast typical weekday:
  - 20 per rail trip, plus 1 per passenger-km;
  - each line's points are scaled by its fare **cost recovery**: a line whose fares cover half its running cost earns half its points, and a free line earns nothing;
  - points are not cumulative, so they fall if the network gets worse, and they unlock nothing yet.
- **City goals**: 10 / 20 / 30 / 40 % rail share of the city's trips. The 10 % goal is the city's "star". Goals are measured on the average day and kept once reached.
- **Achievements** (29 visible), in four kinds:
  - tiered ones: cities served, trips per day, busiest station, busiest line;
  - "firsts", such as Bullet train, Money train, Sleeper and Bicontinental;
  - hidden corridors, such as Trans-Siberian, Orient Express and Cape to Cairo;
  - hidden national rail shares.
- **Leaderboards**: world, country and city, by points or profit, showing the top 50.

**Modes**
- **Normal**: start with US$10B on day 1 at 07:00, paused.
- **Sandbox**:
  - money is never a limit; there are no loans, rankings or achievements;
  - a normal game can switch to sandbox once, and never back;
  - sandbox can start a city with its **real rail network already built** (about 37–41 cities).
- There are no scripted scenarios. Start cities are tagged easy, medium or hard by trip density.

**Starting a game**
- Quick picks: New York (the default), London, Paris, Guangzhou, Tokyo, or Current location.
- You can also use "Find a city" across about 4,830 zones in 134 countries, or "Choose on map".
- A tutorial card walks you through the first line.

### What I saw playing New York (hosted build 3449)

**Before building anything**
- The region makes **68.5 M trips a day**: 76.5 % drive, 23.4 % walk, **0 % transit**. You start with no transit at all.
- I clicked a Brooklyn home bubble: 57 k trip legs a day, 77 % driving.
- One trip from there, 9.1 km to Midtown, was 100 % car:
  - driving cost **126 perceived minutes** (30 min of driving + 74 min of parking + car ownership cost converted into time);
  - walking cost 178 minutes;
  - no transit route existed.

**Building**
- I drew 5 km of track. The default level is +1 (viaduct) at $75 M/km. The blueprint came to $824 M and $448 k a day in upkeep.
- I added three stations. They were named automatically from OSM: Stuy Town, Williamsburg, Bedford-Stuyvesant.
- With the stations the blueprint was **$1.18 B**. Construct took cash from $10 B to $8.816 B.

**Running a line**
- I made Line 1: 3 stops, 6.2 km, round trip 15 m 22 s, five-car trains at 160 km/h top speed.
- Trains per demand level: High 2 (7.7-minute headway), Medium 1, Low 1. Ten cars cost $25 M.
- After about two game hours at 16×:
  - **175 k riders a day**, 54 % average load, 7 of 299 trains leaving full, 2 k riders left on the platform;
  - about **+$59 M profit a day**;
  - city transit share **0.3 %** and **4.48 M points**.

**Panels I looked at**

| Panel | What it shows |
|---|---|
| Finances | Ledger, fare curve, history, loans |
| Cities | Points, the 0/29 achievements, leaderboards |
| Saved games | Autosave, versions, Share network, download as file, Community, Sign in |
| Settings | 13 languages, 50+ currencies, themes, performance options. Memory showed **2.3 GB / 8 GB+** in use. |

**Possible bug:** the saved-games list showed my one-minute save as **"1.8 GB"**, but the browser's IndexedDB held only about 1.9 MB. It may be a units mix-up, or the memory figure shown in the wrong place.

---

## 2. How it works

### The core loop

The loop is: draw a **blueprint** (free and undoable), **Construct** it (paid), create a **line** and pick its stops, set its **schedule**, and the **demand model recalculates** who rides. Then you watch riders, crowding and money, adjust, and expand.

### The demand model (`docs/demand-*.md`, `wiki/read/*`)

**The grid**
- The world is cut into **H3 resolution-9 cells**, about 0.1 km² each; sparse cells are merged.
- The cells are grouped into city zones, countryside zones (of about 500 k people or more), and "dead space".

**Who travels**
- **Commutes** use a doubly constrained gravity model, built from census commute data: US LODES, or national censuses elsewhere. Outside those, global sources (GHSL, Kontur) are used as "tier 0", a low-fidelity first pass.
- **Everyday purposes**: errands, social and leisure, school, university, medical, airport, and attractions (about 12,700 attractions from Wikidata, sized by visitors).
- Everyday trip rates come from national travel surveys, with distance-decay "half-distances": errands 0.7 km, school 1.0 km, university 2.4 km, airport 14 km, attractions 10 km.

**When they travel**
- There are **five periods**: morning peak, midday, evening peak, evening, night. 70 % of work trips start between 6 and 10.
- Weekdays, Saturdays and Sundays/holidays each have their own demand. "Superholidays" (Golden Week, Spring Festival, Thanksgiving) have outbound and return days.

**How choices are scored: perceived minutes**

| Part of a trip | Weight per minute |
|---|---|
| Riding or waiting | 1 |
| Walking to a station | 1.5 |
| Walking between platforms | 1.39 |
| Driving the whole way | 1.33 |
| Driving to a station | 2.66 |

- **Money counts as time.** In a rich country $1 of fare is about 4.4 minutes, scaled by (GDP per head / $90 k)^-0.5. For example Japan 7.0, China 11.2, India 25.
- **Waiting** counts as half the headway. A **transfer** costs 2 minutes plus the walk plus the wait.

**Mode choice**
- Walking is decided first, by a logit.
- Rail and car split what is left: **rail share = 1 / (1 + (rail/car)³)**. At twice the car's cost rail gets 1/9, and from about 4× it gets nobody. There is no built-in bonus for rail.
- The car pays about $2 per trip plus $0.13–0.14 per km, 7 minutes to find parking, and paid parking that rises with job density (up to 50 minutes). Manhattan and London have congestion charges.

**Crowding**
- Riding counts more from 70 % of rated load. Up to three crowding rounds are solved.
- Riders only come if a train with room is due within 30 minutes. A platform holds at most 5,000 people.

**Intercity trips**
- These are a world market split between car, plane and your rail.
- The plane costs $100 + $0.05/km, flies at 750 km/h and adds 135 minutes of terminal time.

**What is not modelled:** car ownership. A separate layer for it exists but is not used.

### Trains and capacity (`docs/track-and-service.md`)

**Trains are not stepped.** A train's position is a precomputed motion profile (accelerate, cruise at the curve speed limit, brake, dwell), evaluated at the current time. **There are no signals or blocks.** Capacity comes from the schedules:

| Resource | Limit |
|---|---|
| Double track, 160 km/h trains | 25 trains/h each way |
| Double track, 320 km/h trains | 17 trains/h each way |
| Platform | 40 trains/h |
| Turnback at a station | 15 trains/h (30 with a terminal) |

- Delay rises past 90 % use. Trains beyond capacity wait at the line ends.
- **Curve speed:** v = √(1.1·R) in m/s. A 1 km radius allows 119 km/h. The minimum rail radius is 25 m.

### The economy

- **The economy runs at 100×:** fares and running costs per game day are worth 100 real days. Construction prices are not scaled. That is why profits look huge next to building costs.
- **Fares:** a curve through three points. The US default is $2.50 base, $6.50 at 20 km and $22.50 at 100 km. Advanced mode allows 1–12 points.
  - Country fares scale by (income ratio)^0.5.
  - There are per-line multipliers (0–10×) and a transfer fare.
- **Loans:** one at a time, of $1 B, $5 B or $10 B, repaid in 60 daily payments at 1 % a day.

---

## 3. Mechanisms and features

### Track

**Levels.** There are 7 levels, 8 m apart. Price per km of double track:

| Level | Price per km |
|---|---|
| +3 | $150 M |
| +2 | $112.5 M |
| +1 (viaduct) | $75 M |
| 0 (ground) | $37.5 M |
| −1 (cut and cover) | $75 M |
| −2 (bored tunnel) | $120 M |
| −3 (deep tunnel) | $150 M |

**Track types**

| Type | Top speed | Notes |
|---|---|---|
| Regular | 160 km/h | |
| High-speed | 320 km/h | ×1.5 cost |
| Tram | 75 km/h | |
| Busway | — | |
| Single track | — | ×0.6 cost |
| Quad track | — | ×2 cost |

**Surcharges**
- Ground track pays $10 M per road it crosses. Above about 3.8 roads/km, a viaduct is cheaper than ground track.
- Terrain adds to the cost multiplier: low hills +0.5, high hills +1.2, mountains +3. Bored tunnels ignore terrain.
- Water adds +2.5 at any level. Ground track over water becomes a bridge automatically. Viaducts and cut-and-cover can cross at most 30 km of open water.

**Other track features**
- Ramps between levels, automatic flyover junctions, per-section speed caps.
- Rebuild in place (change level, type, or single/double).

**Upkeep per km per day**

| Kind | Upkeep |
|---|---|
| Ground | $35 k |
| Viaduct | $50 k |
| Cut and cover | $100 k |
| Bored tunnel | $130 k |

### Stations

**Basics**
- A 200 m station costs $50 M plus a part that depends on its level.
- Suggested spacing is 1–2 km. People beyond about 3 km won't walk to a station.
- Platform length caps train length.

**Upgrades** (no refunds; upkeep is 0.2 % of the price per day)

| Upgrade | Price | Effect |
|---|---|---|
| Terminal | 1 km of double track at the station's level | Turnbacks 15 → 30 trains/h |
| Passing tracks | Platform + 0.4 km of double track | Expresses can overtake locals |
| Park and ride | $20 M ($5 M at a tram stop) | A drive to the station counts −10 minutes |
| Waiting room | $5 M | Waits count ×0.8 |
| Passage | $10 M + $90 M/km (max 1 km) | Walkway linking platforms |
| Station building | $2,000 per m² | Waits count ×0.8, transfer penalty halved |

**Other options:** one-way stations, platform on one track only, boarding-only or alighting-only stops.

### Lines and schedules

- **Making a line:** click stations in order and press Enter. Right-click makes loops and turnbacks. Lines can reverse partway. "Copy line" makes branches and expresses.
- **Train counts:** set per demand level (High 6–20 h, Medium 20–24 h, Low 0–6 h), or as a headway from 1 minute to 4 hours, or with 4–5 custom periods.
- **Weekends and holidays** run 10–200 % of the weekday trains.
- **Line panel:** riders, average load, trains leaving full, riders left behind, profit, timetable chart, departure board, and line improvements.

### Vehicles

**Trains and trams**
- A car is 20 m long, with 44 seats, a rated load of 160 and a crush load of 240. A car costs $2.5 M ($3.75 M high-speed). Cars are never sold.
- Running cost: $4 per train-km plus $2 per car-km (high-speed $5 + $3), scaled by √(country income).
- Trams run up to 75 km/h.

**Buses and BRT**
- Buses follow real roads, with stops placed automatically about every 400 m. Costs: $0.1 M per road-km, $0.6 M per bus, $6 per bus-km.
- BRT lanes cost $5 M/km and take 100 buses/h each way. BRT stations cost $2 M.

**Ferries**
- Ports cost $10 M.

| Boat | Riders | Price |
|---|---|---|
| Small | 160 | $15 M |
| Medium | 320 | $8 M |
| Large | 1,280 | $50 M |

- 15 % of everyday riders are "ferry fans" who barely count time on board.

### Views and tools

**Map overlays**
- Demand bubbles (Homes, Destinations, Total) by purpose.
- Trip explorer.
- Track coloured by line, traffic, level or speed.
- Station ridership circles.
- Network diagram (key M), which can be saved as a picture.
- Real-world rail overlay with snapping to it.
- Terrain hillshade, satellite, globe view.
- Trouble list.

**Keys**

| Key | Action |
|---|---|
| 1–4 | Track, Station, Delete, Select |
| Shift+1…7 | Draw level +3 … −3 |
| N | New line |
| U | New bus line |
| O | New ferry line |
| S | Edit stops |
| C | Construct |
| M | Network diagram |
| T | Trip explorer |
| D | Cycle demand bubbles |
| Space | Pause |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+S | Save |
| / or Ctrl+K | Search |
| F1 | Help |
| F2 | Hide UI |

**Time controls:** a speed slider from real time to 100×, plus 1× / 4× / 16× buttons. The clock is capped at 4× while demand recalculates.

**Settings:** 13 languages, 50+ currencies, themes, running side (left or right), and performance options (more cores, run in background, intercity trips on or off, less detail).

### Saves, accounts, community

**Saves**
- Autosave to IndexedDB (database `anitabuilder`), with backups at about 10 minutes, 1 hour, 1 day and 1 week.
- Saves can be downloaded and opened as `.save` files.

**Server features**
- An optional account brings cloud sync (up to 50 games), leaderboards, Community (share a network, browse, like, bookmark, open a copy) and in-game feedback.
- **All of these need the author's server ("shonei-server", written in Go), which is not in the repo.** They are off on localhost unless you run your own server and add `?acct=local`.
- **Builds from the public repo are marked "unofficial"/modded, so they never appear on leaderboards.**

### Real-world data used in play

- **OpenStreetMap:** roads (walking and driving paths, bus routes), places and names, shops and parks for destinations, medical facilities, and the real-rail reference layer.
- **Population and jobs:** GHSL and Kontur population, plus national censuses: US LODES/ACS, StatCan, INSEE, Zensus, Japan 2020, IBGE, India 2011, China grid, and more.
- **Other sources:** schools (NCES/IPEDS), airports (FAA, OurAirports), Wikidata attractions, GDP (World Bank, Maddison), and travel surveys (NHTS 2017).
- **Terrain and water:** GEDTM30 terrain classes; Natural Earth water plus a water mask.
- **Real networks:** operator GTFS (MTA, NJ Transit, PATH, TfL, TTC/GO, IDFM), otherwise OSM routes. They seed the real-network sandbox starts and are used as loose calibration checks.
- **Basemap:** OpenFreeMap tiles, which need no key.

### Wikis

- **`trainworld/wiki/`** is the developer's own wiki.
  - It has 28 one-idea pages.
  - `tools/wiki_build.py` fills in the numbers from the code and writes the results to `wiki/read/*.md`.
  - **This is the current reference.**
- **<https://trainsworld.org/>** is an *unofficial fan wiki*.
  - It was written against build 1648. It condenses the repo wiki into 13 topic pages and adds Controls, Achievements, Community and Glossary pages.
  - It is partly out of date: it gives the per-line fare cap as 3×, where it is now 10×, and it is missing the newer achievements.

### Known limitations and roadmap

**Limitations**
- No signals, no track gauges, and terrain never slows trains.
- No car-ownership model.
- Data outside the US is "tier 0" quality.
- Points unlock nothing yet.
- Known calibration gaps: Tokyo commute share, commuter rail running high.

**Milestones** (SPEC §10): M0–M2 (New York, then the Northeast) are done. M3, the world, is under way. M4 covers points of interest, a look pass, sharing and accounts.

---

## 4. Architecture

```
Python pipeline (offline, trainworld/pipeline)
        │ builds
        ▼
Data packs on Cloudflare R2 ── https://data.anita.garden/trainworld/<version>/  (~6 GB)
        │ fetched per zone, on demand
        ▼
Browser
 ├─ Main thread: Preact 11 UI + MapLibre GL basemap + custom WebGL2 overlay renderer
 │      (also demandClient.ts — the demand pool coordinator, 7k lines, runs here)
 ├─ Clock worker ── Rust→WASM "track" module (TrackApi): network, edits+undo, capacity,
 │      fleet, money, boarding loads, clock, autosave, cloud sync
 ├─ 1–5 demand workers ── Rust→WASM "demand" module (DemandApi/EverydayApi/IntercityApi):
 │      gravity → access → route search → mode choice → crowding rounds
 └─ ~15 helper workers: diagram, realRoute (snap to real rail), shade/outline, cacheWrite,
        gzip, placeSearch, ferryWater, demandSums, commuters…
Optional: account server (Go, not in repo) at market.anita.garden
```

### Tech stack

**Page:** TypeScript 7.0, Vite 8.3 (rolldown bundler), Preact 11 with `@preact/signals`, MapLibre GL 6.13, pmtiles 3.2, pako 3, earcut 3, and intl-messageformat 12. TypeScript runs in strict mode.

**Simulation:** a Rust crate `trainworld-sim` (edition 2021) with very few dependencies: wasm-bindgen 0.2, serde/serde_json behind a feature, and dlmalloc on wasm. It is built three ways:
1. A WASM **track** module (default features `track-api`, `diagram`) for the clock and diagram workers.
2. A WASM **demand** module (`--no-default-features --features demand`) for the demand workers.
3. **Native binaries** (`sim/src/bin/*`, 18 tools) that the Python pipeline runs. The game and the pipeline therefore share the same maths.

- The WASM is built with SIMD (`+simd128`).
- There are three build profiles: `release` (LTO), `wasm` (one codegen unit), and `agent` (fast, for AI-agent edit cycles).

**Pipeline:** Python with numpy, pandas, shapely, geopandas, h3, pyproj, rasterio, osmium, pmtiles and others. **There is no `requirements.txt`.** It expects a `venv/` at the repo root.

**Checks:** Playwright with headless Chrome. Playwright is not in `package.json`.

### Size of the codebase

| Area | Lines | Files |
|---|---|---|
| `trainworld/app/src` (TS/TSX) | ~151 k | 557 |
| `trainworld/sim/src` (Rust) | ~121 k (about 36 k are tests; 1,091 `#[test]`) | 225 |
| `trainworld/pipeline` (Python) | ~43 k | 122 |
| `trainworld/checks` | ~51 k | ~360 |
| `trainworld/tools` | ~9 k | |
| `trainworld/docs` | ~2 MB (~280 k words) | |

**Main TypeScript areas**

| Folder | Lines | What it holds |
|---|---|---|
| `map/` | 52 k | Renderer, tools, network drawing, overlays |
| `workers/` | 33 k | `demandClient`, `demand.worker`, `clock.worker`, protocol, saves |
| `game/` | 26 k | Rules, state, money, points, account, community. Also about 172 k lines of JSON data: `registry.json` 3.1 MB, `market-rows.json` 13.9 MB |
| `ui/` | 24 k | Preact panels |
| `diagram/` | 13 k | Network diagram |
| `ferry/` | 1.6 k | Ferry water routing |
| `i18n/` | small | 3,305 English keys and 12 other languages |

**Main Rust areas**
- `track/` (72 k lines): world model, edits and undo, `TrackApi` (about 500 exported functions), service, capacity, overtaking, boarding, saves, bus, ferry, streets.
- `demand/` (42 k lines): `api.rs`, the kernel (gravity, access, search, mode, assign, stalls), everyday trips, intercity, pack reader, day types, SIMD lanes.

### How data flows in play

1. An edit on the main thread is sent to the clock worker as an `EditOp`. There are 105 kinds of edit op.
2. Rust applies the edit and sends back the rows that changed. The renderer redraws only the strokes that changed.
3. If the service changed, the clock worker sends a `NetworkSnapshot` to `demandClient`.
4. `demandClient` splits the network into clusters that share no riders, and sends only the clusters the edit touched.
5. It fetches the zone packs that the stations reach.
6. The demand workers solve their periods.
7. The loads go back to the views and to the clock worker. The clock worker turns them into per-train and per-platform loads and fare income.

Everything crosses between threads as flat typed arrays.

### Saves

**Save file format**
1. The whole file is gzipped.
2. Inside, it starts with the magic `TWG1`, then a u32 length, then a JSON header (city, clock, cash, fares, ledgers, regions).
3. Then come the track bytes. The current format is `TWT6`; `TWT4` and `TWT5` are converted on load. They use varints and millimetre deltas, with optional 4-character blocks after them.

**Other facts**
- A save holds **inputs only**. Ridership is recalculated from the packs on load.
- The save level is 41, pinned between TypeScript and Rust by a test.
- The two `.save` files in `trainworld/` are **test fixtures** in the old TWT4 format:
  - `T-007-real-nyc.save`: New York's real network, 109 lines and 1,756 stations;
  - `T-125-northeast.save`: the same plus Philadelphia.

### Things to know before an overhaul

**Bookkeeping and missing pieces**
- **Heavy task bookkeeping:** comments and docs are full of task IDs (T-xxxx) that point to private, unpublished notes (`notes/`, `TASKS.md`, `DECISIONS.md`, `CLAUDE.md`).
- **Files the public repo references but does not include:**
  - `checks/dev-nowatch.mjs`, so `node checks/smoke.mjs` with no URL fails;
  - `checks/INDEX.md`, `ruff.toml`, `tools/deploy.py`, `tools/aws/`, `cores.py`, the sounds, `tools/feedback-inbox/`.

**Author-specific setup**
- **Hard-coded author paths** (`C:/Users/anita/...`) appear in several tools and checks.
- `checks/lib.mjs` hard-codes the Chrome path and expects a particular folder layout.
- Ports 8800 and 8083 are assumed.
- **Private AI-agent tooling** ships in `tools/`: `gemini_agent.py`, `tasks.py`, `handoff.py`, `agy_session.py` and others. The game doesn't need any of it.

**Coupling and duplication**
- **Large files:** `demandClient.ts` (7 k lines, on the main thread) and `clockClient.ts` (2.3 k). `main.ts` imports more than 100 modules.
- **Logic written twice, in two languages:**
  - the period table (TypeScript and Rust);
  - the diagram solve (Rust and JavaScript);
  - real-rail routing (TypeScript and Python).
- **Branding tied to the author's site:** anita.garden URLs, `privacy.html` and `terms.html`, Ko-fi and Discord links, the IndexedDB name `anitabuilder`, localStorage keys.
- **Very new toolchain:** TypeScript 7, Vite 8, Preact 11, MapLibre 6.

**Strengths worth keeping**
- A main thread that never blocks; heavy work runs in WASM workers.
- Deterministic, inputs-only, versioned saves.
- A GPU-instanced train renderer.
- A strong Rust test suite.
- An interpretable demand model with detailed documentation.
- Strict TypeScript.

**Best starting docs:** `trainworld/SPEC.md`, `trainworld/docs/code-tour.md` (with its "Odd things" list), `trainworld/docs/code-map.md`, and `trainworld/docs/architecture.md`.

---

## 5. Running it locally

### Prerequisites (from the README)

- Node 22+ (this machine has Node 24.14, npm 11.9).
- Rust stable with the `wasm32-unknown-unknown` target.
- wasm-pack 0.15.

### Steps

Run these in PowerShell:

```powershell
rustup update stable
```
```powershell
rustup target add wasm32-unknown-unknown
```
```powershell
cargo install wasm-pack
```
```powershell
cd trainworld/app; npm install; npm run wasm; npm run dev
```

Then:
- Open <http://localhost:5173/>.
- `npm run wasm` takes a few minutes the first time. Re-run it whenever anything in `trainworld/sim/` changes.
- `npm run check` type-checks the page.
- `npm run build` produces `dist/`.

### Useful switches

| Switch | Effect |
|---|---|
| `$env:TW_DATA_VERSION="<folder>"; npm run dev` | Use a different data version |
| `$env:TW_DATA="off"; npm run dev` | Offline: fill `trainworld/data/` yourself |
| `$env:TW_PACKS="<dir>"` | Use a local copy of the packs |
| `?acct=local` in the URL | Use a local account server, if you run one |

### Before a pull request

- `npm run check` passes.
- After any change in `trainworld/sim/`, run from `trainworld/sim`:
  - `cargo test --release`
  - `cargo test --release --features demand --lib`
- **Process:** upstream doesn't merge PRs with the GitHub button. The maintainer re-applies accepted changes to the private working tree and credits you as co-author.

### Notes for playing locally

- A build from the public repo is marked unofficial, so it never appears on leaderboards.
- Accounts, community and cloud saves are off.
- The four building sounds aren't included.
- Otherwise it plays fully.

### On this machine

**This setup is done.**
- Rust 1.100.1, wasm32 target, wasm-pack 0.15.1.
- WASM built, `npm run check` passes.
- The game runs at <http://localhost:5173/>.

For the full step-by-step log, measured disk use and caveats, see the **Setup log** at the end of this document.

---

## 6. The data, and whether to download it

### How the game gets its data

**Data version**
- The version is pinned by `trainworld/data-version.txt`, currently `2026-11-25`, the same version the live site uses.
- The live page names its data address in `<meta name="tw-data">`.

**Where files come from in the browser**
- Every fetch goes through `app/src/game/dataBase.ts`. It reads from `packs/` next to the page, or from the `tw-data` address.

**The dev-server fallback** (`dataFallback()` in `trainworld/app/vite.config.ts`)
- **When it runs:** only if `trainworld/data/packs` does **not** exist. It is all or nothing: once that folder exists, remote fetching switches off completely.
- **How it maps paths:**

| Local path | Remote address |
|---|---|
| `/packs/*` | `https://data.anita.garden/trainworld/<version>/*` |
| `/packs/terrain-world/*` | `https://data.anita.garden/trainworld/terrain-world/v2/*` (not versioned) |
| `/noritetsu/*` | `https://data.anita.garden/noritetsu/*` (the author's real-rail map project) |

- **How it fetches:** server-side, with Node `fetch`. It forwards byte-range (`Range`) requests.
- **There is no disk cache.** Only the browser caches; the host sends `immutable`, max-age one year.

**What one zone contains** (5 files)

| File | Contents |
|---|---|
| `<id>.json` | Header: array table, cells, totals, sources, gravity, and so on |
| `<id>.bin` | Little-endian typed arrays per H3 cell, published as one gzip member per array |
| `<id>.boundary.geojson` | Zone outline |
| `<id>.places.json` | OSM place list, fetched lazily |
| `<id>.market.json` | The zone's share of the intercity market |

**Shared files**
- `outlines.json`, `market-drives.bin`, `world.water`
- `real/<id>.save` (41 real-network starts)
- `realgraph/*.rgr` (real-rail routing graphs)
- `place-index/` (search)
- `terrain-world/v2/` (19,341 blocks of 1° each)
- From noritetsu: `<cc>.pmtiles`, `<cc>_extra.pmtiles`, `stations.json`

**Zone list:** the 4,830 zones are listed in the bundled `app/src/game/registry.json`. There is no server-side manifest or directory listing.

**The host**
- CORS is `*`, HEAD and Range requests work, and files are immutable.
- Old versions are kept (`2026-11-20`, `2026-11-24`, `2026-11-25` were found), so you can pin a version.

**What a session downloads**
- New York needed `nyc.json`, `nyc.bin` (4.1 MB), `nyc.market.json`, `market-drives.bin` (10.2 MB), `nyc.places.json`, the boundaries of nearby zones, `outlines.json`, and parts of `noritetsu/data/us.pmtiles` (a 39 MB file read by byte range).
- That is **tens of MB per city**.

### How packs are built (only needed to add a place)

- **Scripts:** `trainworld/pipeline/` (`build_city.py` → `places.py` → `routes.py` → `merge_cells.py` → `everyday_rates.py` → `market_zones.py`), driven per country by `world_run.py`.
- **Inputs:** Geofabrik OSM extracts, GHSL population, national censuses, geoBoundaries/TIGER outlines.
- **Native Rust step:** the native Rust binaries (`pack_gravity`, `pack_walk`) must compile.
- **Cost:** about **30 GB of raw downloads** and hours of compute. A country needs at least 15 GB free plus twice the size of its biggest extract.
- **Docs:** `docs/adding-a-country.md`, `docs/world-run.md`, `docs/adding-a-city-by-hand.md`, `docs/data-register.md`.
- Parts of it name private tooling (AWS, a cores ledger).

### Recommendation

**Don't download all of it now.** D: is nearly full: **3.7 GB free** after the setup, and the full set is about 6 GB, so it won't fit.

**For now**
- Use the dev-server fetch-through. It is pinned, polite (the README allows it) and uses no disk.

**If offline work is needed later, the best change for a fork**
- Patch `dataFallback` so it *reads through and writes through*:
  - serve from a local cache folder when the file is there;
  - otherwise fetch it, save it to `data-cache/<version>/<path>`, and serve it;
  - drop the all-or-nothing `!existsSync(PACKS)` condition.
- Then you only keep the cities you actually play.

**A partial local copy works today, with caveats**
- Missing zone files get Vite's `index.html` with status 200, so the zone silently drops out.
- Missing terrain blocks **block Construct**.
- Copy whole realms (for example all 31 `us-northeast` zones), so neighbouring zones and the market are complete.

**Be polite to the host**
- Mirror once per version, don't re-download in CI, and set a User-Agent.
- If a public fork gets many players, host your own copy (README).

---

## 7. Sizes

| Thing | Size |
|---|---|
| Git clone | ~116 MB (git history 36 MB + files 80 MB) |
| ↳ `trainworld/app` without node_modules | ~50 MB (`src` 35 MB, incl. `market-rows.json` 13.9 MB and `registry.json` 3.1 MB; `public` 15 MB) |
| ↳ `pipeline` / `sim` / `checks` / `docs` / `tools` / `wiki` | 17 MB / 6.3 MB / 4.1 MB / 2.1 MB / 0.6 MB / 0.3 MB |
| `trainworld/app/node_modules` | 113 MB |
| Published data, one version | **~4.75 GB to download, ~6 GB on disk** (JSON inflates about 3×) |
| ↳ zone `.bin` (4,830, exact) | 2.51 GB |
| ↳ zone `.market.json` (exact, gzipped) | 0.47 GB |
| ↳ terrain blocks (estimate) | 0.78 GB |
| ↳ noritetsu tiles + stations (exact) | 0.52 GB |
| ↳ realgraph `.rgr` (exact) | 0.15 GB |
| ↳ place index (estimate) | 0.15 GB |
| ↳ other zone JSON (estimate) | 0.16 GB |
| ↳ shared files + real saves | ~18 MB |
| Raw pipeline inputs for a world rebuild | ~30 GB |
| Hosted game, first load | ~11 MB of app assets + tens of MB of data per city |
| Browser memory while playing New York | 2.3 GB (Settings → Memory) |

**Data size per realm** (zone `.bin` + `.market.json` only)

| Realm | Zones | Size |
|---|---|---|
| us-northeast | 31 | 32 MB |
| japan | 41 | 34 MB |
| germany | 75 | 41 MB |
| france | 55 | 52 MB |
| brazil | 178 | 237 MB |

### Rust toolchain on this machine (before the update)

- `RUSTUP_HOME` is `D:\Software\rustup` and `CARGO_HOME` is `D:\Software\cargo`.

| Item | Size |
|---|---|
| stable 1.68.1 toolchain | 999 MB (556 MB of that is offline docs) |
| nightly-2025-12-04 toolchain | 1,268 MB |
| cargo registry | 427 MB |
| cargo bin | 136 MB |

**Expected additions from the update** (estimates)

| Item | Added |
|---|---|
| Toolchain, `rustup update stable` (replaces 1.68 in place) | about +0.3 GB |
| `wasm32` target | about +0.1–0.2 GB |
| wasm-pack, kept after install (source cache + binary) | about +0.1–0.2 GB |
| wasm-bindgen and wasm-opt helpers | about 20–60 MB, on C: |
| `trainworld/sim/target` (build output) | about 0.3–1 GB |
| **Total** | **about 1–1.5 GB** |

**Free space before the setup:** C: 7.5 GB, D: 7.7 GB. For the measured additions and the space left afterwards, see the Setup log.

---

## Setup log

**Done on 2026-12-05 on this machine (Windows 10, Node 24.14, npm 11.9). The local game works end to end.**

### Steps run

| Step | Result | Time |
|---|---|---|
| `git clone https://github.com/Almer113/trainsworld-revamp.git .`, then `git remote add upstream https://github.com/circularsquare/trainsworld.git` | Fork identical to `upstream/main` (`3a340c4`) | |
| `cd trainworld/app; npm install` | 113 MB `node_modules`, 0 vulnerabilities | ~1 min |
| `rustup update stable` | 1.68.1 → **rustc 1.100.1** / cargo 1.100.1 | a few min |
| `rustup target add wasm32-unknown-unknown` | Installed (99 MB) | |
| `cargo install wasm-pack --version 0.15.1 --locked` | Built from source, installed to `D:\Software\cargo\bin\wasm-pack.exe` | 5 min 03 s |
| `npm run wasm` | Both modules built (details below) | **7 min 44 s** |
| `npm run check` | **Passes, 0 errors.** Before the WASM build it failed with 73 errors, all caused by the missing `src/wasm/` bindings. | |
| `npm run dev` | Vite 8.3.4 ready in 830 ms on <http://localhost:5173/> | |

**What `npm run wasm` produced**
- The track module: `src/wasm/track/sim_bg.wasm`, 2.8 MB.
- The demand module: `src/wasm/demand/sim_bg.wasm`, 2.2 MB.
- `market-corridors.bin`, 424 KB.
- On first use, wasm-pack downloaded `wasm-bindgen` and `wasm-opt`.

**What `npm run dev` printed:** `[data] no local data/packs: fetching the game's data from https://data.anita.garden/trainworld/2026-11-25/`.

### Local play test (New York, Normal mode)

- **Title screen** loads, showing "build dev".
- **Demand** bubbles load, so the demand WASM module and the remote data both work.
- **Building:** I drew 6.1 km of track with 3 stations (auto-named Clinton Hill, Alphabet City, NoMad). Construct took cash from $10 B to $8.912 B ($1.07 B).
- **Line 1:** trains High 2 / Medium 1 / Low 1, run at 16×. After about 2 game hours:
  - **215 k riders/day**, 78 % average load, 44 of 301 trains leaving full, 15 k riders left on the platform;
  - **+$77.3 M profit/day**, city transit share 0.3 %;
  - trains animate on the map.
- **No browser console errors and no dev-server errors.**

### Running it again

- **In PowerShell:**

  ```powershell
  cd "D:\Projects\AI Code Projects\Trainsworld Overhaul\trainworld\app"; npm run dev
  ```

- **In the Claude desktop app's browser pane:** `.claude/launch.json` defines `trainsworld-dev`, which runs `npm --prefix trainworld/app run dev` on port 5173.
- **After changing anything in `trainworld/sim/`,** run `npm run wasm` again. Expect about 8 minutes for a full release build. `npm run wasm:agent` uses a faster profile without LTO, for edit-and-test cycles.

### Disk space the setup used (measured)

| Item | Before | After | Added |
|---|---|---|---|
| Stable toolchain `D:\Software\rustup\toolchains\stable-…` (includes the wasm32 target, 99 MB) | 999 MB | 1,439 MB | +440 MB |
| Cargo registry `D:\Software\cargo\registry` | 427 MB | 742 MB | +315 MB |
| Cargo bin `D:\Software\cargo\bin` (wasm-pack.exe) | 136 MB | 183 MB | +47 MB |
| `trainworld/sim/target` (Rust build output) | — | 223 MB | +223 MB |
| `trainworld/app/src/wasm` (generated bindings) | — | 6 MB | +6 MB |
| `C:\Users\Almer\AppData\Local\.wasm-pack` (wasm-bindgen, wasm-opt) | — | 24 MB | +24 MB (on C:) |
| **Total** | | | **≈ 1.03 GB on D: + 24 MB on C:** |

- The whole project folder, including `node_modules` and the build output, is now **450 MB**.
- rustup's `downloads` and `tmp` folders are empty. cargo built wasm-pack in `%TEMP%` on C: and deleted it afterwards.
- **D: went from 7.7 GB free to 3.7 GB free during this time.** Only about 1 GB of that is from the steps above. `D:\Downloads` was also written to in the same window. The data-mirroring advice in section 6 matters even more now.

### Notes and caveats

- **`rustfmt` warning (fixed 2026-12-14):** `rustup update` warned that `rustfmt.exe` and `cargo-fmt.exe` in `D:\Software\cargo\bin` were not installed by rustup.
  - They turned out to be old 2023 copies of the rustup launcher, which already passed through to the new rustfmt.
  - I deleted both and ran `rustup update`. They are now rustup-managed links to `rustup.exe`.
  - `rustfmt --version` and `cargo fmt --version` both report 1.11.0-stable (2026-11-25), and the warning is gone.
- **Untracked generated file:** `trainworld/app/src/game/market-corridors.bin` is regenerated by `npm run wasm`, but it isn't in `.gitignore`. It shows as untracked in `git status`, so don't commit it by accident, or add it to `.gitignore`.
- **One Rust warning** during the build: the methods `sketch` and `unsketch` in `sim/src/track/world.rs` are never used. It's harmless.
- **Data comes from the internet:** the dev server fetches all game data from `data.anita.garden`, so the local game needs an internet connection.
- **Server features are off:** accounts, leaderboards, community and cloud saves are disabled on localhost. A local build is marked unofficial.

### Upstream sync (2026-12-14)

**What came in**
- Upstream had one new commit: `b7dece2`, "sync to maps 1270443a (2026-12-05)".
- It touches 218 files (+13,939 / −1,521): 117 in `app/src`, 36 in `sim/src`, 46 in `checks/old`, plus docs and wiki pages.
- `package.json`, `Cargo.toml` and `data-version.txt` did not change.

**What I did**
- Fast-forwarded local `main` and pushed it to the fork, so `origin/main` = `upstream/main` = `b7dece2`.
- Re-ran `npm run wasm`, because the simulation code changed.

**Git workflow from here**
- `main` stays a clean mirror of upstream.
- Own work goes on the `revamp` branch.
- Commits use the GitHub noreply identity, set for this repo only.
- **To sync again:**

  ```powershell
  git fetch upstream; git switch main; git merge --ff-only upstream/main; git push origin main; git switch revamp; git merge main
  ```

  Then run `npm run wasm` if `trainworld/sim/` changed.

### Test baseline (2026-12-14, code at `b7dece2`, Rust 1.100.1)

Run from `trainworld/sim`. **No test failed.** Any failure from now on comes from our changes.

| Command | Result | Time |
|---|---|---|
| `cargo test --release` | **821 passed, 0 failed, 12 ignored** (unit tests; the 7 other test binaries have 0 tests) | 3 min 54 s, including the build |
| `cargo test --release --features demand --lib` | **1,058 passed, 0 failed, 44 ignored** | 5 min 04 s, including the build |

**Also from these runs**
- Each run printed 2 compiler warnings, both harmless "never used" (dead-code) warnings, like the `sketch`/`unsketch` one.
- The native test builds took `trainworld/sim/target` from 223 MB to 439 MB. D: had 9.5 GB free afterwards.

**Housekeeping**
- `market-corridors.bin` is now in `.gitignore`.
- A project `CLAUDE.md` at the repo root holds commands, workflow, rules and gotchas for future sessions.
