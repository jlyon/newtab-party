# CLAUDE.md — newtab.party

## What this project is

A Chrome extension (MV3) + Cloudflare Worker. The extension replaces the new tab page with an arcade game that rotates daily (same game for everyone, like Wordle). Games are static assets served from Cloudflare's edge. Scores are stored in Cloudflare D1 (SQLite) and shown on a per-game, per-day leaderboard that locks at midnight UTC.

## Key files

| File | Purpose |
|---|---|
| `extension/manifest.json` | MV3 manifest. `frame-src` allows iframing games from the worker URL. |
| `extension/newtab.js` | `SERVER_URL` const at top. Fetches `games.json`, computes today's game, loads it in an iframe, listens for `postMessage({highScore})`. |
| `worker/games.json` | Source of truth for the game library. Bundled into the worker at deploy time; also served at `GET /games.json`. |
| `worker/public/games/*.html` | Self-contained game files. Served as Cloudflare edge assets at `/games/*`. |
| `worker/src/index.ts` | Fetch handler + all routes. Intercepts `/games/*` to strip `X-Frame-Options`. |
| `worker/src/db.ts` | All D1 query logic (async). Score reads pass through `moderate()`, which blanks names that fail the filter or were reported. |
| `worker/src/moderation.ts` | Leaderboard name filter (`isNameAllowed`, checked on save and on display) and report helpers. `POST /api/plays/:id/report` records a report; a name with `REPORT_HIDE_THRESHOLD` distinct reporters is hidden everywhere. Required for App Store guideline 1.2. |
| `worker/src/render.ts` | `renderArcade()`, `renderLeaderboard()`, `renderReplay()`, `renderGamesCalendar()` (`/games`), `renderRetiredGames()` (`/games/retired`), `renderPrivacy()` (`/privacy`) — server-rendered HTML. Topbar (🥳 links home, the game name restarts the game at its title screen), name prompt, recent-games about section. |
| `worker/src/types.ts` | `Game`, `Play`, `DailyEntry`, `Env` interfaces. |
| `worker/schema.sql` | D1 table + index definitions. Run once to initialize. |
| `worker/wrangler.toml` | Worker name, D1 binding, assets directory, custom domain route. |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `skills/game-builder/` | The Claude Code plugin. The repo root is both the marketplace and the plugin; skills live at the root `skills/`, never inside `.claude-plugin/`. |
| `scripts/qa/lint.mjs`, `scripts/qa/smoke.mjs` | QA gate for games: static rules + Playwright smoke run on desktop/iPhone (portrait + landscape)/iPad/TV. |
| `package.json` (repo root) | The one npm project. Scripts: `dev`, `deploy`, `db:init:*` (wrangler, run with `--cwd worker`), `typecheck`, `logos`, `schedule`, `retire`, `today`, `qa:lint`, `qa:smoke`. Run from the root; pass script args after `--`. |
| `scripts/gen_logos.mjs` | Batch logo generator (Gemini API, key from `.env`, magenta chroma-key to transparent PNG via `sharp`). No args = generate every missing logo. |
| `scripts/schedule_game.mjs` | Adds games to the rotation without moving today or any aired day (`npm run schedule -- <id>`): airs tomorrow by default, `--date YYYY-MM-DD` for a specific day, `--end` for the end of the cycle. |
| `scripts/retire_game.mjs` | Retires games from the rotation by starting a new schedule era from tomorrow (see Rotation rules). |
| `scripts/deploy.mjs` | `npm run deploy`: diffs local `games.json` against the live one and refuses if today's or any past day's game would change, then runs `wrangler deploy`. |
| `scripts/lib/rotation.mjs` | Shared rotation math for the scripts (mirrors `eraFor`/`getDailyGame` in `index.ts`). |
| `scripts/set_today.mjs` | Makes a given game today's game by swapping it into today's slot (`npm run today -- <id>`). |
| `ios/` | iOS app (`ios/NewTabParty.xcodeproj`): WKWebView on `https://newtab.party` plus native Game Center daily leaderboard, end-of-game score bar (haptics, share sheet), daily reminders, a home screen widget (`NewTabPartyWidget` target) and a settings sheet. Hides the Chrome Web Store buttons. See `ios/README.md`. |
| `tv/` | Google TV / Android TV app: WebView wrapper plus a remote-control layer (remote mode and pointer mode, picked from each game's `controls` text). See `tv/README.md`. |

## Arcade shell + About modal — keep the extension and worker in sync

The arcade shell (topbar, About modal, recent-games cards, name prompt) exists in **two places that must mirror each other**:

- **Worker:** `worker/src/render.ts` → `renderArcade()` — the web version served at `newtab.party`.
- **Extension:** `extension/newtab.html` + `extension/newtab.js` — the Chrome new-tab version.

Any change to the arcade/About UI (About copy, recent-games card design, links, topbar, name prompt, etc.) MUST be made in **both**. Things to watch when porting:

- The extension page is not on the worker origin, so every URL in the extension must be absolute via the `SERVER_URL` const (e.g. `` `${SERVER_URL}/games/logos/<id>.png` ``, `` `${SERVER_URL}/leaderboard` ``), whereas the worker uses root-relative paths (`/games`, `/leaderboard`).
- The `/games` calendar (`renderGamesCalendar()`) is worker-only; both topbars have an "All games" link to it (root-relative `/games` in the worker, `https://newtab.party/games` in the extension, which also links it from About as "Practice room") rather than rendering it. On phones (≤600px) it drops the weekday columns for a newest-first tile grid. Sort links above it (`?sort=plays|boards|named|newest|az`) swap the calendar for a ranked tile grid built from all-time D1 totals (`getGameStats()`): plays, leaderboards (distinct days with plays) and named scores; unaired games stay hidden.
- Recent-games cards (About modal) and the `/games` calendar cells share one look: the transparent game logo (`/games/logos/<id>.png`) centered on a dark square tile, gold border for today, date/day label top-left, no screenshot thumbnails. Keep that consistent across `renderArcade()`, `renderGamesCalendar()`, and the extension.

## Daily game algorithm

Both the extension (`newtab.js`) and worker (`index.ts`) use the exact same algorithm — they must stay in sync. The pick is driven by an explicit **`schedule`** array in `games.json` (a list of game ids in air order) anchored at **`scheduleEpoch`** (a `YYYY-MM-DD` date). Together these are the **current era**; `games.json` may also carry **`scheduleHistory`** (earlier `{ scheduleEpoch, schedule }` eras, oldest first) and **`retired`** (`{ id: "YYYY-MM-DD" }`). Clients only ever need today, so they use the current era as-is; the worker, which also resolves past dates (replays, the `/games` calendar), picks the era whose epoch is the latest on or before the date and runs the same math on it:

```
DAY_EPOCH = Date.UTC(2026, 4, 1)              // fixed reference for day numbers
dayNumber(date) = floor((Date.UTC(date) - DAY_EPOCH) / 86_400_000)
offset    = dayNumber(today) - dayNumber(scheduleEpoch)
id        = schedule[((offset % L) + L) % L]   // L = schedule.length
game      = games.find(g => g.id === id)
```

If `schedule` is absent, both clients fall back to the legacy `index = ((dayNumber % games.length) + games.length) % games.length`.

**Why a schedule instead of `day % games.length`?** With plain modulo, changing the game count re-maps *every* day at once (adding a game reshuffled the whole rotation). Indexing an explicit, append-only `schedule` means appending a game only adds a slot at the end — the days already scheduled for the current cycle never move. That only holds during an era's first cycle: once the offset passes `L`, appending re-maps days that already aired. `npm run schedule` sidesteps this by always slotting new games into a new era that starts tomorrow. The double-modulo still handles negative offsets (pre-epoch replay dates) safely. Scores are date-scoped using D1's `date(played_at)` in UTC.

**Why eras?** Removing an id from `schedule` changes `L`, which re-maps every date, past ones included. Retiring instead freezes the old era in `scheduleHistory` and starts a new one anchored at the retire date, rotated so that day's game is first and the retired ids are gone. Past dates resolve exactly as they aired, and the rotation simply continues with the retired games skipped.

## Adding a game

1. Build with the `game-builder` Claude Code skill (`/newtab-party:game-builder` once the plugin is installed); it starts from `skills/game-builder/assets/scaffold.html` (boilerplate only, no genre templates)
2. Copy `.html` to `worker/public/games/` and run the QA gate from `worker/`: `npm run qa:lint -- <id>` and `SHOTS=1 npm run qa:smoke -- <id>` (desktop, iPhone portrait + landscape, iPad, TV)
3. Add entry to the `games` array in `worker/games.json` (order there is just the registry — it no longer drives rotation). Include `model`: the Claude model ID that built the game (e.g. `claude-opus-5-5`; shown as "built by Claude Opus 5.5" on the game's scores pages via `modelLabel()`, mirrored in the extension's leaderboard modal); update it only when a model rebuilds or substantially reworks the game, not for layout/QA passes
4. **`npm run schedule -- <id>`** — this is what schedules it. **New games go to the front of the queue and air tomorrow** (house rule: a new game is always next up, never appended to the end of the cycle); pass `--date YYYY-MM-DD` only when a specific debut day is wanted (`--end` = end of the cycle). It starts a new era from tomorrow with the game slotted in, so later days shift back one and today and every aired day keep their game. It prints the air date. Deploy before 00:00 UTC so it airs on time.
5. Logo: `npm run logos` generates every missing logo (or `npm run logos -- <id>` for one; Gemini key in `.env`, see `.env.example`) It also writes the 1200x630 link-preview card (`worker/public/games/share/<id>.jpg`, the og:image for `/`); `npm run share` builds any missing cards from existing logos.
6. `npm run deploy` — any time of day; live immediately, no extension update needed

Every game carries its own title screen with instructions (see the game-builder skill), so the web player and extension no longer show a pre-game info card or a how-to tooltip. Title screens have no gameplay screenshot behind them: a dark backdrop with a soft glow in the game's `--primary` color (`worker/public/games/backgrounds/` is no longer used). In the topbar, the 🥳 goes home (today's game; in the extension it reloads the new tab) and the game name reloads the game back to its title screen.

### Rotation rules — read before touching games.json

Rotation is driven by the `schedule` array (game ids in air order), anchored at `scheduleEpoch`. The pick for a date is `schedule[(offset % L) + L) % L]` where `offset = dayNumber(date) - dayNumber(scheduleEpoch)`.

**Critical constraints:**
- **Change the rotation only with the scripts:** `npm run schedule` (add), `npm run retire` (remove), `npm run today` (force today). Hand-appending works only during an era's first cycle; inserting/reordering always shifts days.
- Every id in `schedule` must exist in the `games` array. A game listed in `games` but absent from `schedule` simply never airs; an id in `schedule` with no matching game falls through to the legacy modulo pick.
- **Don't remove ids from `schedule` by hand** — that re-maps every date. Use `scripts/retire_game.mjs` (below), which starts a new era instead.
- **Deploy any time.** `schedule` and `retire` only change tomorrow onward (a new era's epoch may be tomorrow; `GET /games.json` serves clients the era in effect today, so a queued era never leaks into today). `npm run deploy` diffs against the live `games.json?raw=1` and refuses if today's or any past day's game would change. The one window: a queued change must ship before 00:00 UTC on its epoch day; if it misses it, the deploy check fails, so restore `games.json` and re-run the script.
- Don't move `scheduleEpoch` by hand — it's the anchor. Changing it shifts everything. (`schedule_game.mjs`, `retire_game.mjs` and `set_today.mjs` are the only things that may start a new era.)
- Past leaderboard records are stored in D1 by `game_id` and are unaffected — only the computed date→game mapping changes.

### Retiring a game

Run `npm run retire -- <id> [<id> ...]` (add `--dry-run` to preview) and deploy any time before 00:00 UTC. It moves the current era into `scheduleHistory`, writes a new `schedule`/`scheduleEpoch` anchored at tomorrow (rotated so tomorrow continues the old order, retired ids removed; if a change is already queued for tomorrow it edits that instead), and records the id in `retired`. Keep the entry in `games` and the file in `public/games/`: the game stays in the library (`/games` links to `/games/retired`, which lists retired games, each linked to its last airing) and past replays/records still resolve. **Never hand-edit `scheduleHistory` or an old era's `schedule`**: those are what past dates resolve against. Today's game can be retired too: it finishes its day and drops out from tomorrow. To bring a retired game back, `npm run schedule -- <id>` (it removes the `retired` entry).

### Forcing today's game

`npm run today -- <id>` (with `--dry-run` to preview) swaps `<id>` into today's UTC slot; the game that was scheduled for today takes `<id>`'s old slot, so no other day moves. If the current era started before today it starts a new era first (old one into `scheduleHistory`). This is the one change that moves today, so deploy the same UTC day with `npm run deploy -- --allow-today-change`. Doing this mid-day means the plays already recorded for the previous game stay in D1 but leave today's leaderboard page, so prefer running it right after 00:00 UTC.

### postHi() protocol

Every game must report its score to the parent frame. Add this inside the IIFE:

```js
let _hi = 0;   // in-game "best" readout only
function postHi(n) {
  n = Math.max(0, Math.round(Number(n) || 0));
  if (n > _hi) _hi = n;
  try { window.parent.postMessage({ highScore: n }, '*'); } catch (e) {}
}
```

**Best comes from the leaderboard.** The arcade (worker `renderArcade()`/`renderReplay()` and the extension) sends each game `postMessage({ leaderboardBest: N }, …)` once the frame loads and whenever a score tops it; games with a Best readout listen and raise their best to `N` (scaffold games: `_hi` + `#best`). `N` comes from `GET /api/best?gameId=` / `db.getBoardBest()`: today's board for today's game, and for a practice replay the most recent day the game aired with scores. The topbar "Best" shows the same number. Games without an in-game Best readout (e.g. Rack Attack, Penalty Panic) rely on the topbar.

Call `postHi(finalScore)` once on every game end (win, loss, timeout), never per-frame and never gated on a local best. **Scores are not normalized**: the integer shown on the game-over screen as `Score` is exactly the value posted and saved to the leaderboard (no `SCORE_SCALE`, no remapping). The newtab wrapper listens, checks whether it makes today's top 10, and forwards it to `POST /api/plays`.

### Frame-rate independence

Real-time games must run at the same speed on a 60 Hz laptop, a 144 Hz monitor and a 120 Hz iPhone. Canvas games use a fixed-step accumulator (`STEP_MS = 1000 / 60`, step the simulation in a `while (acc >= STEP_MS)` loop, draw once per frame) or scale every motion by a clamped `dt`. See the game-builder skill for the canonical loop.

## Database

Cloudflare D1 (SQLite-compatible, async API). Schema in `worker/schema.sql`:

```sql
CREATE TABLE plays (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  game_id     TEXT    NOT NULL,
  game_name   TEXT    NOT NULL,
  score       INTEGER NOT NULL,
  player_name TEXT,
  played_at   DATETIME DEFAULT CURRENT_TIMESTAMP  -- UTC
);
```

A second table, `name_reports` (`play_id`, `player_name`, `reporter`, `created_at`), holds leaderboard name reports; `reporter` is a salted hash of the reporter's IP, used only to count distinct people. `schema.sql` is all `IF NOT EXISTS`, so re-running `npm run db:init:remote` adds it safely.

All queries are in `worker/src/db.ts`. D1 uses `db.prepare(sql).bind(...).run/first/all()` — everything is async. Key functions:
- `recordPlay(db, gameId, gameName, score)` → `{ id, rank }`
- `getDailyScores(db, gameId, date)` → `Play[]`
- `getDailyCount(db, gameId, date)` → `number`
- `getPreviousDays(db, limit)` → `DailyEntry[]`
- `setPlayerName(db, id, name)` → `boolean` (false if play is from a past day)

## URLs

- Docs: `README.md` (skill users), `DEPLOY.md` (running and hosting the site)
- Production: `https://newtab.party`
- GitHub: `https://github.com/jlyon/newtab-party`
- Local dev: `http://localhost:8787` (wrangler dev default)
- Extension `SERVER_URL` const: top of `extension/newtab.js`
- Extension `frame-src`: `extension/manifest.json` → `content_security_policy`

## Running locally

```bash
npm install                    # repo root: wrangler, typescript, sharp (via wrangler)
npm run db:init:local          # create local D1 SQLite (first time only)
npm run dev                    # wrangler dev → http://localhost:8787
```

All npm scripts run from the repo root; the wrangler ones pass `--cwd worker` so `wrangler.toml`, `schema.sql` and `.wrangler/` state stay in `worker/`.

For extension dev, set `SERVER_URL = 'http://localhost:8787'` in `newtab.js` and reload the extension in `chrome://extensions`.

## Deploying

```bash
npx wrangler d1 create newtab-party --cwd worker   # first time only — paste database_id into worker/wrangler.toml
npm run db:init:remote                              # first time only — runs schema.sql against prod D1
npm run deploy                                      # schedule check + wrangler deploy (any time of day)
```

`npm run deploy` fetches `https://newtab.party/games.json?raw=1` (override with `NEWTAB_URL`) and blocks if the local `games.json` would change today's or any past day's game. Flags: `--check` (verify only), `--allow-today-change` (after `npm run today`), `--force` (skip the check, e.g. the live site is down). Other args pass through to `wrangler deploy`.

## Common tasks

**Check today's game and scores:**
```bash
curl https://newtab.party/api/daily | jq .
```

**Inspect the D1 database (local):**
```bash
npx wrangler d1 execute newtab-party --cwd worker --local \
  --command "SELECT game_id, score, played_at FROM plays ORDER BY played_at DESC LIMIT 10"
```

**Inspect the D1 database (production):**
```bash
npx wrangler d1 execute newtab-party --cwd worker \
  --command "SELECT game_id, score, played_at FROM plays ORDER BY played_at DESC LIMIT 10"
```

**Type-check the worker:**
```bash
npm run typecheck
```
