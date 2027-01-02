---
title: "Dead or redirecting Headout domains keep live book. hosts; check subdomains before removing a record"
author: agent
date: 2027-01-02
branch: claude/headout-live-subdomains
scope: repo
status: active
src: agent
touches:
  - data/headout.yaml
  - .agents/skills/domain-discovery/SKILL.md
  - .agents/skills/domain-update/SKILL.md
---

## Decided
- Of 121 domains removed on 2027-01-01 because the main site was dead or redirected, 108 hosts below them were still live with their own Headout Inc. legal page, nearly all at `book.<name>`. They are now listed as exact hostnames, like `book.paestumtickets.com`.
- `book.` prefixed to about 90k generated, rejected and removed names gave 42 more hosts that had never been listed. Earlier passes rejected these names because the main site failed.
- This replaces the conclusion in the January discovery learning that only the certificate lane yields.
- Attraction subdomains also stay live under dead or redirecting parents: 30 more hosts, such as `empire-state-building.new-york-tickets.com`.
## Tried and ruled out
- Filtering subdomain labels by words shared with the parent domain: it missed 24 of the 30 hosts, because attraction names rarely share a word with the city.
- All 18,000 sitemap slugs on every parent: about 1.6 million lookups for the city parents alone, and it timed out. The collection slugs, about 4,700 labels, are enough for the first pass.
- Treating contact with `cdn-imgix.headout.com` as a sign of ownership: of 75 ticket sites found on urlscan.io, only two hosts were Headout's. The rest were affiliates and comparison sites, such as TourScanner (`ts-*.pages.dev`) and Cruise Media.
## Watch out
- The main page of a Headout site loads Google Tag Manager `GTM-5LJWNW3`; the booking host uses `GTM-NPMNPB`. Useful for sorting leads, never as evidence.
- Anonymous urlscan.io searches stop at 100 an hour with HTTP 429. Stop on 429 rather than retrying.
