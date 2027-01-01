---
title: "Review reports the real source error; January 404s were not throttling, so no pacing or retries"
author: Lars
date: 2027-01-01
branch: claude/review-source-errors
id: l-5555f029
scope: repo
status: active
src: agent
touches:
  - ".github/workflows/checks.yml"
  - README.md
  - scripts/blocklists.py
  - tests/test_blocklists.py
---

## Decided
- `review` prints the HTTP status or connection error for an unavailable source, and treats an empty 202 as unavailable, as `candidate` does.
## Tried and ruled out
- Pacing and retrying in `review`: the 2027-01-01 run reported 69 unavailable sources, which looked like WAF throttling. A paced recheck the same day gave 66 plain 404s and 3 names without DNS. Retries would not have helped.
## Watch out
- Those 66 hosts return 404 on both /company-details/ and /legal/, so changing the source path does not fix their records.
