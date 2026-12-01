# Developer Handover

This doc is for whoever picks up maintenance of this repo next. It covers
what's actually live, how it's built, every business rule currently in
effect, and the gotchas discovered the hard way during development. For
end-user (non-technical) setup instructions, see `SIMPLE_SETUP.md`. For the
dormant advanced pipeline's own API/CLI reference, see `README.md`.

## 1. What this project is

A no-code competitor-ad research tool. Given a list of competitor websites,
it finds every ad they're running (Meta + TikTok, via the TrendTrack API),
filters out junk, picks the best ones by a configurable rule, and publishes
them to (a) a Google Sheet and (b) a static web dashboard (GitHub Pages) —
fully automated, once a day, or on demand.

**There are two systems in this one repo:**

| | Status | Entry point | Docs |
|---|---|---|---|
| **Simple Mode** | **Live** — the only thing actually deployed/scheduled | `src/simple/simpleSync.ts` (`npm run simple:sync`) | `SIMPLE_SETUP.md` |
| **Advanced pipeline** | Built and tested, **not deployed** — no GitHub Actions workflow runs it, no live Meta/Postgres credentials exist for it | `src/worker.ts` (`npm run worker`) | `README.md` |

The advanced pipeline adds a Prisma database, a human approval workflow,
and direct Meta ad publishing on top of the same TrendTrack research idea.
It was built first, then "Simple Mode" was built as a lighter alternative
that skips the database/publishing and just does research → Sheet →
dashboard. **Simple Mode is what the client actually uses.** Everything
below this point is about Simple Mode unless stated otherwise.

## 2. Simple Mode: architecture

```
competitors.simple.json (competitor list + your own landing pages)
        |
        v
TrendTrack API  --[resolve domain -> Facebook page IDs + TikTok shop IDs]-->
        |
        v
Fetch active ads (Meta + TikTok) for every resolved page/shop
        |
        v
Filter: not junk, started running in 2026+  -->  dedupe near-identical creatives
        |
        v
Rank globally (all competitors combined): bucket A by TrendTrack's own
ad rank, bucket B by reach among ads from the last 2 months
        |
        v
Enrich each selected ad (full detail, media URL, TrendTrack preview link)
        |
        v
Classify landing page type, match to your own page, localize ad copy
        |
        v
Club into ad sets (platform + format)
        |
        +--> docs/data.json  --> GitHub Pages dashboard (docs/index.html)
        +--> Google Sheet (one tab, replaced wholesale every run)
```

Runs via **GitHub Actions** (`.github/workflows/simple-sync.yml`): on a
daily cron (6am UTC) and on manual `workflow_dispatch` (with two optional
inputs: `debug_logging` to dump raw TrendTrack API payloads to the log, and
`fetch_tiktok` to toggle TikTok). After the sync script runs, the workflow
commits `docs/data.json` back to the branch itself (`[skip ci]` to avoid
re-triggering) — this is why the branch has a constant stream of
"Update competitor ad data" commits; always `git fetch` + `git merge
--ff-only` (or rebase) before pushing code changes, and expect occasional
push races between concurrent runs (harmless — just re-push).

## 3. Key files

| File | Role |
|---|---|
| `src/simple/simpleSync.ts` | The whole pipeline, top to bottom: gather → filter → rank → enrich → write. Start here. |
| `src/simple/config.ts` | Loads + validates `competitors.simple.json` (zod schema). |
| `src/simple/resolveAdvertisers.ts` | Turns a competitor's domain into TrendTrack Facebook-page IDs + shop IDs (see §5 for the resolution chain). |
| `src/simple/junkAds.ts` | Filters out page-engagement/"Like Page" ads that aren't real product ads. |
| `src/simple/createdDate.ts` | Resolves an ad's real launch date (`firstSeenAt`/`publishedAt`, never TrendTrack's `createdAt`). |
| `src/simple/landingPageType.ts` | Labels a landing page URL as PDP / Collection / Home / advertorial-slug. |
| `src/simple/matchLandingPage.ts` | Matches a competitor ad's landing-page type to the closest entry in your own `myLandingPages`. |
| `src/simple/localize.ts` | Swaps the competitor's brand name for yours in ad copy. |
| `src/simple/headline.ts` | Derives a headline when TrendTrack's `title` field is null (common). |
| `src/simple/adSets.ts` | Groups selected ads into launch-ready ad sets (≤5 ads, never mixes video/static or Meta/TikTok). |
| `src/simple/allocateSlots.ts` | Largest-remainder apportionment helper — **currently unused** by the selection logic (see §4), kept because it's a generically useful, tested algorithm. |
| `src/simple/simpleRow.ts` | The sheet's column list and the row shape written to it. |
| `src/sheets/sheetsClient.ts` | Thin Google Sheets API wrapper (shared with the advanced pipeline). |
| `src/trendtrack/client.ts` | TrendTrack API client (shared with the advanced pipeline) — wraps `/v1/advertisers/{id}/ads`, `/v1/ads/{id}`, `/v1/ads/{id}/media-url`, `/v1/ads/{id}/share`, `/v1/lookup`, `/v1/shops/{id}/advertisers`, `/v1/shops/{id}/tiktok/library`, `/v1/tiktok/library/{id}`. |
| `src/research/dedupe.ts` | Creative-concept deduplication (TrendTrack `collationId` first, falls back to normalized media+copy+headline) — **shared with the advanced pipeline**, don't change its ranking logic without checking `researchWorker.ts` too. |
| `docs/index.html` | The dashboard — a single static HTML file that fetches `docs/data.json` client-side. No build step. |
| `competitors.simple.json` | The only file a non-technical user ever edits: competitor list + your own landing pages. Lives in the repo root, committed directly (not a secret). |

## 4. Current selection rule (read this before changing it)

Two disjoint buckets, both flat global rankings across every competitor
combined (no per-competitor weighting):

- **Two hard floors, no exceptions, no fallback, apply to every candidate before either bucket:**
  1. Not a junk ad (`isJunkAd` — page-engagement CTAs, or landing page on `facebook.com`/`fb.com`/`google.com`).
  2. Started running in **2026-01-01 or later** (`MIN_CREATED_DATE` in `simpleSync.ts`).
- **Bucket A — `SIMPLE_RANK_AD_COUNT` (default 21), any date.** Sorted by
  TrendTrack's own ad `rank` ascending (missing rank sorts last; lower
  number = better, per TrendTrack's own per-advertiser "best ads" ranking
  — available on both the list summary and detail responses, see
  `metaRank`/`tiktokRank`).
- **Bucket B — `SIMPLE_RECENT_AD_COUNT` (default 9), started within the
  last `RECENT_BUCKET_MONTHS` (2) months — a rolling window computed
  fresh every run (`recentBucketCutoff()`), not a fixed date.** From
  whatever's left after Bucket A (no double-counting), sorted by reach
  descending. If that pool comes up short, backfilled with the
  next-best-reach remaining ads (any date) so the total still reaches the
  full count whenever enough inventory exists — a warning is logged when
  it can't.
- List-endpoint fetches use `sortBy: "reach"` (Meta) / `sortBy: "views"`
  (TikTok) — there's no server-side "rank" sort option in TrendTrack's API
  (`TrendtrackSortBy`/`TiktokLibraryParams.sortBy` don't include one), so
  Bucket A's rank sort happens locally over whatever reach-sorted page
  came back within `poolSize = max((SIMPLE_RANK_AD_COUNT + SIMPLE_RECENT_AD_COUNT) * 3, 50)`.

**This has changed shape many times during development** — it started as
a 30-day-running preference with fallback, became a 5,000-reach floor with
an 18/12 two-bucket split (high-reach + "created since June 2026"), the
floor got tuned several times (6,000 → 1,000 → 500 → 6,000 → 2,000), the
total got raised to 120 (90/30 split), the whole reach-based model got
scrapped for a flat days-running ranking (total 20), and now it's back to
a two-bucket model with TrendTrack's own rank as the primary criterion
plus a rolling-2-month recent-high-impression bucket (total 30, 21/9).
**If you're asked to change this again, read the git log for
`src/simple/simpleSync.ts` before assuming the current shape is final** —
it's a frequently-adjusted business dial, not settled architecture.

## 5. How a competitor's ads get found

You give it a website, not a TrendTrack ID. `resolveCompetitorSources()`
(`resolveAdvertisers.ts`) does, via **one** `/v1/lookup?type=auto` call:

1. If `advertiserId` is manually pinned in `competitors.simple.json`, use it directly (still resolves shop IDs separately for TikTok).
2. Otherwise: the lookup returns candidate shop(s) for the domain → for each shop (in order), `/v1/shops/{id}/advertisers` lists every linked Facebook page → first shop with any linked pages wins, **all** its pages are pooled (a brand running ads from 2+ Facebook pages gets both).
3. If no shop candidate has linked advertisers, fall back to a direct advertiser match from the same lookup response.
4. Last resort: guess the advertiser ID equals the domain string itself.

**Known failure mode:** TrendTrack's shop→advertiser linkage can resolve to
pages that aren't actually the competitor's own ads (seen in production:
a competitor's domain resolved to two completely unrelated Facebook pages
running unrelated dropshipping products, with TrendTrack's own reach data
near-zero for both). There's no code fix for this — it's upstream data.
The escape hatch is the manual `advertiserId` override in
`competitors.simple.json` once you've found the correct page on
TrendTrack's own dashboard.

## 6. TrendTrack API gotchas learned in production

- **List-endpoint reach can disagree sharply with detail-endpoint reach**,
  especially for very recently first-seen ads. Confirmed via raw payload
  inspection: an ad whose list summary reported reach ≥ 5,000 had a detail
  response of `{"reach": 5, "aggregatedReach": null, ...}` with TrendTrack's
  own `flags.isLowReach: true`. This is why reach was eventually dropped
  entirely as a selection criterion rather than endlessly re-tuned — it
  isn't reliable enough to filter on, and the "longest running" rule
  sidesteps the problem completely.
- **`createdAt` is TrendTrack's own record-creation timestamp, not the ad's
  real launch date.** Always use `firstSeenAt` (Meta) / `publishedAt`
  (TikTok), falling back to back-calculating from `daysRunning` — see
  `createdDate.ts`. Do not reintroduce `createdAt` anywhere.
- **Meta and TikTok are separate namespaces** in TrendTrack's API with
  different field shapes (no shared `TrendtrackAdCore`-style type) — see
  the doc comment on `TiktokLibraryItem` in `src/trendtrack/types.ts`.
- **`insufficient_credits` (HTTP 402)** from TrendTrack means the workspace
  ran out of API credits mid-run — not a bug, needs a top-up in TrendTrack's
  own billing dashboard. The sync will partially fail (some ads skipped,
  "Could not resolve..." warnings) rather than crash outright.
- **Google Sheets `values.clear()` only clears cell values, not per-cell
  number/date formatting.** As the sheet's column count changed across
  development (columns added/removed), a column that once held a real date
  could keep that formatting forever even after being repurposed for plain
  numbers, rendering them as garbled dates. Fixed in `sheetsClient.ts`'s
  `replaceAll()` by explicitly resetting `numberFormat` on the written
  range before every write — don't remove that reset.

## 7. Configuration reference

**GitHub repository secrets** (Settings → Secrets and variables → Actions):

| Secret | Purpose |
|---|---|
| `TRENDTRACK_API_KEY` | TrendTrack auth |
| `GOOGLE_SHEET_ID` | Target spreadsheet ID |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Full contents of a Google service-account key JSON, shared as Editor on the sheet |

**Environment variables** (`src/config/env.ts`, all optional with defaults):

| Var | Default | Purpose |
|---|---|---|
| `SIMPLE_RANK_AD_COUNT` | 21 | Bucket A size — ads picked by TrendTrack's own ad rank (ascending) |
| `SIMPLE_RECENT_AD_COUNT` | 9 | Bucket B size — ads picked by reach among the last 2 months |
| `SIMPLE_SHEET_TAB` | `Competitor Ads` | Which sheet tab Simple Mode writes to |
| `SIMPLE_FETCH_TIKTOK` | true | Set `false` to fetch Meta only |
| `LOG_RAW_TRENDTRACK_RESPONSES` | false | Dumps raw API payloads to the log (also a workflow_dispatch checkbox) |
| `TRENDTRACK_BASE_URL` | `https://api.trendtrack.io` | Rarely needs changing |

**`competitors.simple.json`** (repo root, plain committed file, validated by
`src/simple/config.ts`):

```json
{
  "myBrand": { "name": "YourDefaultBrandName" },
  "myLandingPages": [
    { "url": "https://yoursite.com/products/x", "type": "PDP", "brandName": "Brand A" }
  ],
  "competitors": [
    { "name": "Competitor 1", "landingPage": "https://competitor1.com" },
    { "name": "Competitor 2", "landingPage": "https://competitor2.com", "advertiserId": "manual-override-id" }
  ]
}
```

`myBrand`/`myLandingPages` are optional (skip the copy-localization
feature entirely by omitting them); `competitors` must have at least one
entry. This file is edited directly by the client — expect frequent
unannounced commits to it from outside any dev session.

## 8. Development workflow

```bash
npm install
npm run typecheck      # tsc --noEmit
npm run lint           # eslint src/**/*.ts
npm test               # vitest run - covers every src/simple/*.ts module
npm run simple:sync    # runs the real pipeline locally (needs real .env credentials)
```

No test exists for `runSimpleSync()` itself (it's inherently
integration-shaped — live network calls to TrendTrack/Sheets). **Every
change to `simpleSync.ts` in this project's history was verified by
triggering a real `workflow_dispatch` run and reading the job logs /
resulting `docs/data.json`** (via `mcp__github__actions_run_trigger` +
`get_job_logs`, or the Actions tab UI), not just unit tests. Keep doing
that — the unit-tested modules (`junkAds`, `createdDate`, `landingPageType`,
`matchLandingPage`, `localize`, `headline`, `adSets`, `dedupe`,
`resolveAdvertisers`) are all pure and well-covered; the orchestration in
`simpleSync.ts` and the live TrendTrack data are where real bugs have
actually shown up.

Git note: the branch accumulates automated `Update competitor ad data
[skip ci]` commits from every scheduled/manual run, and the client edits
`competitors.simple.json` directly and often. Always `git fetch` + merge
before pushing; a rejected push from a race with a concurrent run is
normal, just fetch/merge/retry.

## 9. The advanced pipeline (dormant)

Full details in `README.md`. In short: Prisma + SQLite/Postgres database,
a human approval state machine (`RESEARCHED → ... → APPROVED → ... →
LIVE → WINNER/LOSER`), direct Meta ad creation via the Marketing API, and
performance-based winner/loser verdicts. It shares `src/trendtrack/client.ts`,
`src/sheets/sheetsClient.ts`, and `src/research/dedupe.ts` with Simple
Mode, but has its own Sheet layout, its own CLI (`npm run cli -- ...`), and
its own worker process (`npm run worker`) — **no GitHub Actions workflow
runs it**, and no live Meta/Postgres credentials have been configured for
it in this project's lifetime. Treat it as a built-but-unused foundation,
not a system in production — don't assume it's being exercised by any
current client usage.
