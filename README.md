# Florida legislature: 2025, Special Session C (2025C)

**A finished legislative session, archived.** From 2025-02-11 (OpenStates' dates); its actions run from 2025-02-10 to 2025-02-14.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped once by Govbot on 2027-01-01, after the session had ended, then archived.
It was `govbot-data/fl-2025c` until it moved here. Govbot held no earlier copy of this session.
Nothing here is scraped again. Corrections are made as visible commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape it was built from | [govbot-archive/fl-2025c-scraper](https://github.com/govbot-archive/fl-2025c-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- No bill is missing. On 2027-01-01 the Florida Senate's bill list for 2025C had 7 bills, and all 7 are here, with the same numbers. Every bill has actions and its versions' text.
- Text was read only from the bill versions. The documents the bills list and the roll calls' records are kept as Florida sent them (see below), without extracted text.
- In `substance.jsonl`, the amendment summary, committee report and fiscal note parts are marked `unsure` on 6 bills; the state statutes part is marked `unsure` on 4 bills and `not_collected` on 3 (HM 5C, HR 8001C, SM 6C).
- 8 of the 12 roll calls have the same yeas and nays as the count in their bill's actions. The others (the committee votes and an amendment vote) have no count there, so they were not checked. Whether any roll call is missing was not checked against Florida's site.
- In the extracted text, words a bill deletes are not marked, and text read from a PDF can be garbled. Check the original before quoting.

## Layout
`country:us/state:fl/sessions/2025C/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first saw it (2027-01-01 here, the one scrape).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `substance.jsonl`: what the bill says, part by part, and where each part came from

The bill versions as Florida published them (one format each, a PDF or a web page), and the text read
from them, are in `refs/govbot/files`, not on `main`, so a clone stays small. One file:
`https://raw.githubusercontent.com/govbot-archive/fl-2025c/05f564d349b734716374497fba20d2027c82a3c2/<path>`, where `<path>` is the
`original.path` of a line in `substance.jsonl` or the `path` of a line in `documents-fetched.jsonl`. All of them:
`git fetch --depth 1 origin refs/govbot/files:refs/govbot/files`, then `git show refs/govbot/files:<path>`.

The documents the bills list and the roll calls' records are there too, as Florida sent them: 39 files for the 36
documents (27 amendments and 9 analyses; each amendment as a PDF, 3 also as a web page) and 12 roll calls' records (9 PDFs and 3 web pages).
They were fetched on 2027-01-01, after the scrape, because a link can stop working. Each is listed in
`country:us/state:fl/sessions/2025C/documents-fetched.jsonl` there, with its URL, when it was fetched, the HTTP status and its sha256.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
