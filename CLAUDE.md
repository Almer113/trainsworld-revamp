# CLAUDE.md — Trainsworld Overhaul

A fork of [circularsquare/trainsworld](https://github.com/circularsquare/trainsworld): a browser railway and transit game on a real-world map.

**The stack**
- Page: TypeScript + Preact + MapLibre in `trainworld/app/`.
- Simulation and demand model: Rust compiled to WASM, in `trainworld/sim/`.
- Data: Python scripts that build the data packs, in `trainworld/pipeline/`.

**Docs**
- `TRAINSWORLD-OVERVIEW.md` is the full write-up: mechanics, architecture, data, sizes and setup log.
- Paths in the upstream docs are written from the repo root.

## Git workflow

- **`main` is a pure mirror of `upstream/main`.**
  - Never commit to it.
  - Update it only by fast-forward, then push it to `origin`.
- **All our work goes on `revamp`** (it tracks `origin/revamp`), or on feature branches cut from it.
- **To sync with upstream:**

  ```powershell
  git fetch upstream; git switch main; git merge --ff-only upstream/main; git push origin main; git switch revamp; git merge main
  ```

  Then run `npm run wasm` if `trainworld/sim/` changed.
- **Identity:** commits use the repo-local GitHub noreply identity that is already configured. Don't change it.
- **Sending changes upstream:** upstream doesn't merge PRs with the button. The maintainer re-applies accepted ones. A change meant for upstream must be:
  - small;
  - about one thing;
  - based on the latest `main`;
  - accompanied by its doc update.

## Commands

Run these from `trainworld/app` unless noted.

| Task | Command |
|---|---|
| Dev server (http://localhost:5173/) | `npm run dev`. In the desktop app, use the `trainsworld-dev` config in `.claude/launch.json`. |
| Rebuild WASM after **any** change in `trainworld/sim/` | `npm run wasm` (release, ~6–8 min) or `npm run wasm:agent` (no LTO, faster, for edit-test loops) |
| Type-check | `npm run check` (fails until `npm run wasm` has generated `src/wasm/`) |
| Production build | `npm run build` (runs wasm + check + vite build) |
| Rust tests (from `trainworld/sim`) | `cargo test --release` and `cargo test --release --features demand --lib` |
| Lint (Rust, from `trainworld/sim`) | `cargo clippy --all-targets -- -D warnings` and `cargo clippy --all-targets --features demand -- -D warnings`. Upstream's `checks/lint.cmd` also runs ruff from a `venv/` we don't have. |

**Toolchain:** Node 24, Rust stable (1.100+) with `wasm32-unknown-unknown`, wasm-pack 0.15.1. `RUSTUP_HOME` and `CARGO_HOME` are under `D:\Software\`.

## Rules (from upstream CONTRIBUTING.md and docs)

**Docs and comments**
- **A rule change updates its doc in the same change.** The docs describe what is true now. The places to update:
  - `trainworld/SPEC.md`;
  - the right file in `trainworld/docs/` (`docs/code-map.md` says where each module lives);
  - the player wiki in `trainworld/wiki/`.
- **Comments say why, not what.**

**In-game text**
- Text goes in `trainworld/app/src/i18n/messages/en.json` (ICU MessageFormat). Other languages load lazily.
- It follows the "Look" and "Hover tags" sections of `docs/ui-panels.md`:
  - UI only: pastel, minimal, map-first;
  - Nunito font, at most 3 sizes and 2 weights;
  - few colour tokens in `ui/style.css`, and map colours from `game/shades.ts`; never `if dark` checks;
  - square buttons with 1 px borders;
  - no ruled lines inside a section.

**Code**
- TypeScript is strict (`noUnusedLocals`, `noUnusedParameters`, `noImplicitReturns`). Keep `npm run check` clean.
- **The main thread never loads WASM.** Heavy work belongs in the workers:
  - the clock worker uses `TrackApi`;
  - the demand workers use `DemandApi`.
  - Data crosses threads as flat typed arrays. Messages are defined in `workers/protocol.ts` and `workers/demandProtocol.ts`.
- **Some logic exists in both TypeScript and Rust and must stay in step:**
  - the period table (`game/periods.ts` ↔ `sim/src/track/params.rs`);
  - `SAVE_LEVEL` (TS) ↔ `LEVEL` (`save.rs`);
  - the diagram carry solve.
- **Saves hold inputs only, and their format is versioned** (`TWG1` header + `TWT6` track bytes). A format change bumps the level and keeps older saves loading.
- **New data, fonts, pictures or sounds** need their source and licence stated (`NOTICE.md`).
- **Licence:** code is AGPL-3.0, data is ODbL.

## Gotchas

**Data**
- **The game data (~6 GB) is not local.**
  - With no `trainworld/data/packs`, the dev server fetches it from `https://data.anita.garden/trainworld/<data-version.txt>/`, so you need to be online.
  - Don't mirror it all: disk on D: is tight.
  - Don't hammer the host: no bulk HEAD sweeps, no re-downloading in loops.
- **The D: drive is nearly full** (free space has swung between ~4 and ~12 GB). Check before big builds or downloads.

**Generated files**
- **Never commit these:** `trainworld/app/src/wasm/`, `trainworld/sim/target/`, `trainworld/app/src/game/market-corridors.bin` (all gitignored).

**Missing and private pieces**
- **Task IDs (`T-1234`) in comments and docs** point to the upstream author's private notes, which are not in the repo. Treat them as history, not as references you can open.
- **Files the docs mention but the public repo lacks:** `checks/dev-nowatch.mjs`, `tools/deploy.py`, `tools/aws/`, `cores.py`, `ruff.toml`, the sounds.
  - So `node checks/smoke.mjs` won't start a server on its own.
  - Playwright isn't installed, and `checks/lib.mjs` hard-codes a Chrome path.
  - Several tools and checks hard-code `C:/Users/anita/...`.
- **Not needed for the game:** `tools/` includes the upstream author's AI-agent tooling (`gemini_agent.py`, `tasks.py`, `handoff.py`, …).

**Server features**
- Accounts, leaderboards, community and cloud saves need the author's server, which is not in the repo. They are off on localhost.
- Local builds are marked unofficial.

## Testing changes

**Every change**
- Run `npm run check`.
- If `sim/` changed, run both cargo test commands, then `npm run wasm`.

**Changes you can see in play**
- Run the dev server and play-test in the browser:
  - New game → New York;
  - check the demand bubbles load and the trips bar reads ~68.5 M trips/day;
  - build track, stations and a line, set trains, run at 16×;
  - confirm the console has no errors.

**Test baseline** (2026-12-14, code at `b7dece2`): all tests pass.

| Command | Result |
|---|---|
| `cargo test --release` | 821 passed, 12 ignored |
| `--features demand --lib` | 1,058 passed, 44 ignored |

Any failure from now on is ours. Details are at the end of `TRAINSWORLD-OVERVIEW.md`.
