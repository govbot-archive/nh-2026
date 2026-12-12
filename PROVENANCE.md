# Provenance: New Hampshire 2026 Regular Session

This repo is the archive of one finished legislative session: **New Hampshire 2026 Regular Session**
(OpenStates session id `2026`, 2026-01-08 to 2026-06-30). It holds only that session's folder:

    country:us/state:nh/sessions/2026/

| | |
|---|---|
| Bills | 1,394: 1,387 from the source commit below + 7 from the July 2026 archive |
| Files | 7,927 (7,841 when copied + 86 from the catch-up below) |
| Bills with roll-call votes | 262 |
| OpenStates' count when copied | 1,394 (API 2026-11-28) |
| Added from the July 2026 archive | 7 bills OpenStates stopped returning mid-session, from [`govbot-history/nh-legislation`](https://github.com/govbot-history/nh-legislation/tree/3231ccc664c8cfeea966afa7e62d2d0db3c69b74) @ `3231ccc6` (2026-07-15): HB1164, HB1191, HB1232, HB1437, HB1470, HB1476, HB1545 |
| Copied from | [`govbot-history/nh-legislation-data`](https://github.com/govbot-history/nh-legislation-data) (until 2026-11-27: `govbot-data/nh-legislation`) |
| Source commit | [`4660fa292fa35c9f042e9b568e87a09d4277c518`](https://github.com/govbot-history/nh-legislation-data/tree/4660fa292fa35c9f042e9b568e87a09d4277c518) (2026-11-25T02:04:43-06:00) |
| Copied on | 2026-11-29 |
| Catch-up correction | 2026-12-12, from [`govbot-data/nh-2026`](https://github.com/govbot-data/nh-2026) (see below) |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/nh-legislation-scraper`](https://github.com/govbot-history/nh-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/nh-legislation-data.git src
    git -C src checkout 4660fa292fa35c9f042e9b568e87a09d4277c518
    diff -r src/country:us/state:nh/sessions/2026 country:us/state:nh/sessions/2026   # no output: identical; "Only in" lines for the 7 July-archive bills

**The 7 July-archive bills** were in the old one-file-per-entry layout. They were converted
the way every live repo was on 2026-11-25: `backfill_logs.py` replayed the raw scrapes in
`govbot-history/nh-legislation-scraper`, so **`first_seen` = the date of the first scrape that had the item**,
then `convert_logs.py` folded the old log files into `action_logs.jsonl` / `vote_event_logs.jsonl`.

**Catch-up correction (2026-12-12).** This session was scraped once more after it was copied, on 2026-12-08.
What that scrape found that this copy lacked was added in one commit, from
[`govbot-data/nh-2026`](https://github.com/govbot-data/nh-2026) main `520d70ab` (bill documents from its
`refs/govbot/files` at `855891e0`). Nothing already here was changed or removed except as listed:

- 214 actions added to 151 bills' `action_logs.jsonl` (`first_seen` 2026-12-08). An action was added only if
  no action here has the same day and wording.
- `metadata.json` replaced for 57 of those bills, where the newer copy keeps everything this one had; the other
  94 keep the earlier copy.
- 86 new bill documents under `files/`.
- Not added: 860 actions that match one here in wording but not date, or in date but not wording, and 335
  roll calls that match one here only on day, chamber and result. The copy here is kept for those.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
