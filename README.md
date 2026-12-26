# lab-health

Health checks for the lab's data. This is the plan. No check is written yet.

| Check | Question | Method |
|---|---|---|
| `diskwatch` | How fast does the scrape database grow, and why? | Compare table sizes over time. Find dead rows, full reloads and duplicate copies. |
| `famwatch` | Which scraper families are stale, and who can repair them? | For each family: last good run, the error, and if the site changed. |
| `webhealth` | Which government websites have problems? | Read pages that the archive already has: status codes, broken links, mixed content. |

## Rules

- The checks only read. They do not change shared databases.
- `webhealth` is passive. It sends no new requests to the websites.
- Security findings go to the site owner or CERT-In. They do not go in this repo.

`crawl.py`, `family.py`, `setup_family.py`, `scrape.json` and `tests/` are the unchanged example from the family template.
Do not run the setup workflow before a real check is written.
