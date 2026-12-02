# Build log — token-radar-01 entry (model radar-2)

A factual log of this build session: what was read, written, run and verified, in order.
Times are WIB (UTC+7) on 2 Dec 2026 unless noted. This log is a working record, not a
transcript export: the agent session logs are what the submission's transcript bundle reads.

## 18:50–18:55 — Reading the kit
- Read `kit/token-radar-01-kit/RULES.txt` in full (425 lines) and the live requirements at
  `https://make.fun/api/competitions/token-radar-01/requirements` (transcript-gate thresholds match
  RULES.txt: reproduces ≥30%, ≥5 assistant turns, ≥2 writes to a file; handed_over_places none;
  entries close 2026-12-14T10:00:00Z; entry fee null; escrowed $1,325 on Solana).
- Read `starter/main.ts`, `starter/lib/model.ts`, `starter/vendor/makefun-board.ts`,
  `starter/dashboard/` (index.html, app.css, app.js), `input/README.md`.
- Node on this VM: v24.22.1 (requirement: 22.18+ — met).
- Snapshot stats: 758 protocols, 40 watchlist, 342 pre-token, 289 rankable, 186 rankable below the
  $50M floor. Global median live mcap/TVL: 0.2138 (128 live protocols with mcap and TVL).

## 18:55–19:00 — Browser search (screenshots)
- No browser binary on PATH. The VM's bundled Chromium (`/opt/meta-chromium/chrome`, "Muse Browser
  157.0.8103.81") refuses direct headless runs ("Hatch WebGL domain policy is required for browser
  startup"); the `hatch-chromium-sandbox` wrapper runs (exit 0) but writes no screenshot and no
  dump-dom output.
- `apt-get update` started, still running after ~4.5 min with no output — killed (SIGTERM).
- Downloading Chrome for Testing (stable) via curl to /tmp/chrome-testing — in progress.

## 19:00 — Repo set up
- `entry/` created from starter as the base: LICENSE (MIT, make.fun team), vendor/makefun-board.ts
  (copied verbatim — vendored library), main.ts (copied, then edited), dashboard/index.html (copied,
  then rewritten), lib/, dashboard/, screenshots/ directories.
- Placeholder screenshots: the starter's 3 PNGs copied to entry/screenshots/ TEMPORARILY so main.ts
  can run end-to-end. They MUST be replaced with screenshots of this dashboard before submission.

## 19:00–19:05 — Model written (lib/model.ts, fresh)
- Comparables model radar-2: category median mcap/TVL (live protocols only), shrunk toward the
  global median with prior 3, clamped [0.05, 1.5]; growth 1 + clamp(change_7d, -60, 120)/100 × 0.5;
  maturity 0.6 + min(age, 1095)/1095 × 0.4 (unknown age 365). Board = 40 watchlist + all 186
  below-floor rankable = 226 rows. Farm plans: 6 steps, category action + chain-aware gas notes
  (Ethereum $5–15, Solana <$0.10, other chains <$1), capital tiers by TVL, hold by age.
- data.js rows now carry farm_steps verbatim from board.json (page and board cannot disagree) plus
  the model breakdown and the watchlist slugs.

## 19:05 — main.ts edited
- Header comment rewritten for radar-2; stdout line now names the model version and global multiple.

## 19:05–19:10 — Dashboard written (fresh)
- index.html rewritten (661 bytes). app.css rewritten: dark radar theme, amber accent, teal
  positives (9,237 bytes). app.js rewritten (21,452 bytes): search, category + chain filters,
  watchlist-only toggle, pre-token/live tabs, sorting (implied/TVL/growth/age/multiple/name),
  detail drawer with the model equation and a recompute check, comparables table, hash state.
  Dashboard source total: 31,350 bytes (under the 65,536-byte dossier text cap).

## 19:10 — First run + verification
- Run 1: `MAKEFUN_OUTPUT_DIR=/tmp/radar-out1 node main.ts --input ../kit/.../input/snapshot.json`
  → 758 protocols, 40 watchlist, 226 rows (186 early, 24 live), global comparable 0.2138.
- Run 2 to a different output dir: `diff -r` → IDENTICAL (deterministic).
- Board validation (Python): 226 rows, watchlist 40/40, ranks 1..N, implied non-increasing, not all
  equal, no invented slugs, all farm steps 3–12 per row and 20–600 chars. Top: steakhouse-financial
  $1,965,788,066. Bottom: valdora-finance $359,475. board.json 344,663 bytes.
- BUG FOUND + FIXED: farm step 2 read "about $5 to $15 of gas of gas" (a string replace on the gas
  note). Fixed by giving gasNote a separate `setup` field. Re-ran both runs: determinism OK, board
  PASS, 0 occurrences of the bug.

## Still to do (this session)
- [x] Browser for screenshots — Chrome for Testing 158.0.8127.91, ~/chrome-testing.
- [x] Take 3 screenshots of this dashboard (board, detail view, filtered view) at 1440×900, each
      300–350 KB, and replace the starter placeholders in entry/screenshots/.
- [x] Re-run main.ts twice, run the local gate replica (verify.mjs), confirm all 7 checks pass.
- [x] Final report to the parent agent with the exact remaining submit steps (GitHub + wallet).

## 19:15–19:20 — Browser resolved, screenshots taken
- `/tmp` is a 512 MB tmpfs (100% full) — Chrome for Testing could not unzip there. Moved the
  208 MB zip to ~/chrome-testing and unzipped on the overlay filesystem (7.3 GB free).
- Chrome for Testing **158.0.8127.91** works headless: `--screenshot` writes real 1440×900 PNGs.
- 3 screenshots taken from /tmp/radar-out1/dashboard and visually inspected (all render correctly):
  1-board.png 170,048 B (board, 226 rows shown), 2-detail.png 221,072 B (Steakhouse Financial
  detail dialog), 3-filtered.png 170,906 B (Watchlist-only, 40 rows shown). All ≤512 KiB.

## 19:20–19:25 — BUG FOUND in the detail dialog, fixed
- The detail dialog's recompute check said "which differs from the board: the data would be
  stale" on 225 of 226 rows. Cause: `impliedValue` in lib/model.ts computed `implied` from
  full-precision multipliers but returned them rounded to 4 decimals (round4), so the dashboard's
  recompute from the stored multipliers missed the board integer by a few thousand dollars
  (e.g. steakhouse +$43,336 on $1.97B). The board values were right; the dialog text was wrong.
- Fix: `impliedValue` now returns growthMult/maturityMult at full precision (display rounding
  moved to the dashboard: app.js formats both with toFixed(4) — 0.9890 / 0.7984). Implied values
  are unchanged (top $1,965,788,066, bottom $359,475). Recompute mismatches after fix: **0/226**.
- Re-ran main.ts twice after the fix: determinism OK, gate replica 7/7 PASS. Re-took 2-detail.png
  from the fixed build; the dialog now reads "the same number board.json carries."

## 19:25–19:30 — Final verification (clean run, final screenshots in place)
- Node v24.22.1. Two fresh runs to /tmp/radar-final1 and /tmp/radar-final2: `diff -r` IDENTICAL.
- Local gate replica (`../verify.mjs`, 7 checks): ALL PASS — dashboard_files 3 files / 31,356 B,
  no http(s) URLs; board_file 226 rows / 346,168 B; sorted_by_value ranks 1..N, non-increasing,
  226 distinct values; coverage watchlist 40/40; farm_steps 226×6, all 20–600 chars; screenshots
  3× 1440×900 (170,048 / 223,074 / 170,906 B); dossier_matches byte-identical (784,751 B).
- Official `makefun check` (kit CLI, --worktree, no transcripts): **4 passed, 1 failed, 15 skipped,
  5 checked at submission**. Passed: competition_open (now 2026-12-02, deadline 2026-12-14T10:00Z),
  snapshot (12 files, 653,182 B, within intake caps), license_osi (MIT), entrypoint (main.ts →
  node22). Failed: transcripts_present — expected: no transcript bundle was supplied; the bundle
  is made by the parent at submit time from the agent session logs. At submission: repo_public,
  repo_owner (GitHub login linked, or commit .makefun/owner.json with the account wallet),
  repo_created_after_open, commit_in_repo, duplicate_snapshot — all need Mang's GitHub + push.
- Dossier keys: cover, images, text, schema. The transcript itself is NOT in dossier.json; it is
  attached by `makefun bundle` at submit time (parent's job).
- Repo final state: 12 files, 653,182 bytes. Nothing pushed, no account created, no wallet linked.
