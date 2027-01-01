# Provenance: Florida 2025, Special Session C

This repo is the archive of one finished legislative session: **Florida 2025, Special Session C**
(OpenStates session id `2025C`, from 2025-02-11). It holds only that session's folder:

    country:us/state:fl/sessions/2025C/

| | |
|---|---|
| Bills | 7 |
| Bills with roll-call votes | 6 |
| Roll-call votes | 12 |
| Bill actions | 116 |
| Bills with extracted text | 7 |
| Checked against | The Florida Senate's bill list for the session (`flsenate.gov/Session/Bills/2025C?chamber=both`, 2027-01-01 09:12 UTC): 7 bills, the same numbers as here |
| Seeded | no: Govbot held no earlier copy of this session |
| Scraped | once, 2027-01-01 04:25 to 04:26 UTC, on Govbot's home runner (Ida): OpenStates' `fl` scraper, image `openstates/scrapers` `sha256:af966b4fc09667fc80a9d884a11a052e40a4e85faea0d306861017635fd439d0`; run [53088133890](https://github.com/govbot-archive/fl-2025c-scraper/actions/runs/53088133890) |
| Raw scrape | [`govbot-archive/fl-2025c-scraper`](https://github.com/govbot-archive/fl-2025c-scraper) @ [`f5193e5e`](https://github.com/govbot-archive/fl-2025c-scraper/tree/f5193e5e67bb584430d5ddb02f42f68d7367bba8) |
| Formatted | right after, on a GitHub-hosted runner, by Govbot's formatter (`actions/format` at [`5ec5b958b`](https://github.com/chihacknight/govbot/tree/5ec5b958b5b44df5ed66eba48dcb79842adafb5d)): run [53088325887](https://github.com/govbot-archive/fl-2025c/actions/runs/53088325887) |
| Text extracted | right after that: run [53088366311](https://github.com/govbot-archive/fl-2025c/actions/runs/53088366311); the bill versions (one file each) and their text are in `refs/govbot/files` @ `af7697aa` |
| Documents fetched | 2027-01-01 09:59 to 10:02 UTC, on Ida: the documents the bills list and the roll calls' records, as Florida sent them (39 document files and 12 roll-call records), added to `refs/govbot/files` @ `05f564d3` with a list of them, `documents-fetched.jsonl`. Their text was not extracted. |
| Moved here | 2027-01-01: this repo from `govbot-data/fl-2025c`, the scraper repo from `govbot-openstates-scrapers/fl-2025c-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a manual pair ([chihacknight/govbot#648](https://github.com/chihacknight/govbot/pull/648));
  `jurisdictions.py apply` created `govbot-openstates-scrapers/fl-2025c-scraper` and `govbot-data/fl-2025c`.
- The scraper ran once, on Govbot's home runner (Ida), the state's runner: earlier full Florida runs outlasted
  GitHub's 6-hour job limit. It read Florida's legislature sites directly.
- The formatter built this repo from that one scrape, and the extract-text workflow read each bill version.
  `first_seen` says when Govbot saw an item (2027-01-01 for everything here), not when it happened: every
  action and vote carries its own date.
- Later on 2027-01-01, the documents the bills list and the roll calls' records were fetched as Florida sent them, in case a link
  stops working, and added to `refs/govbot/files` (see Documents fetched above).
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
