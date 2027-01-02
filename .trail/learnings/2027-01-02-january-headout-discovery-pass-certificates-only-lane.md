---
title: "January Headout discovery pass: only the certificate lane yields; check unmerged branches first"
author: agent
date: 2027-01-02
branch: claude/headout-domains-2027-01-02
scope: repo
status: active
src: agent
touches:
  - data/headout.yaml
---

## Decided
- The pass yielded 9 operated records, all from live TLS SAN names of listed sites. Seven of them were already verified on 2026-12-03 but sat on a local branch that was never pushed. Compare local discovery branches with main before starting a pass.
- `/legal/` is now the path to try first; `/company-details/` is the fallback.
- A bare name with no address can still have a live `www` site. Filter DNS on both before rejecting a name.
## Tried and ruled out
- 89k names from the sitemap and variants of listed names: 3,070 with DNS, no new record. All 43 pages that mention Headout were third parties, mostly Web Maremma and Cruise Media affiliates.
- Outbound links from 583 listed homepages: no new record.
- Retrying 597 unreachable names at lower concurrency: 585 stayed unreachable, no new record.
## Watch out
- Most unlisted names in Headout certificates are dead or redirect to another listed site. Being in the certificate is a lead, not evidence.
- Sites built with JavaScript (japanrailpasstickets.com) return an empty page to the script. Such a site would be counted as a miss.
