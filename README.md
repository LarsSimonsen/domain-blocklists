# Domain Blocklists

Community-maintained domain blocklists for people who want greater control over which businesses and services they access.

Each list has a defined purpose, documented inclusion criteria, and supporting evidence. Users can choose individual lists according to their own preferences.

## Lists

| List | Scope | Status |
| --- | --- | --- |
| [Headout](data/headout.yaml) | Domains with documented evidence of Headout ownership or operation, including dedicated hostnames on shared services | Verified expanded set: 743 entries |

Additional lists may be added over time, each with its own scope and inclusion criteria.

## Use

The exports contain 743 verified entries and block the listed names and their descendants. Subscribe using the appropriate URL:

| Product or format | Subscription / download |
| --- | --- |
| Pi-hole (FTL 5.22 or newer with compatible Core) | [pihole.txt](https://raw.githubusercontent.com/LarsSimonsen/domain-blocklists/main/lists/headout/pihole.txt) |
| AdGuard Home | [adguard.txt](https://raw.githubusercontent.com/LarsSimonsen/domain-blocklists/main/lists/headout/adguard.txt) |
| Plain domains | [domains.txt](https://raw.githubusercontent.com/LarsSimonsen/domain-blocklists/main/lists/headout/domains.txt) |

Add the Pi-hole URL as a subscribed blocking list, then update Gravity. In AdGuard Home, add the AdGuard URL under DNS blocklists.

Both product exports use `||domain.example^` rules to block the listed name and its descendants. They currently contain the same rules. The plain export contains one domain per line; it does not itself specify subdomain blocking. On shared services, only the verified dedicated hostname and its descendants are covered, never the shared parent.

Format references: [Pi-hole domain matching](https://pi-hole.net/blog/2023/03/22/pi-hole-ftl-v5-22-web-v5-19-and-core-v5-16-1-released/) and [AdGuard DNS filtering syntax](https://adguard-dns.io/kb/general/dns-filtering-syntax/).

## Headout inclusion criteria

This optional list is for people who prefer to avoid Headout-operated websites and book directly with venues or through other providers of their choice.

- Require direct public evidence of ownership or operation, such as a legal notice or an official Headout source. Record the source URL, a short factual explanation, and the date the evidence was verified. An agent may verify a record without human confirmation when a retrieved live page explicitly states that the exact website or hostname is owned by Headout, or identifies Headout as the website's legal entity. Legal-entity evidence is sufficient for automatic approval without repeating the exact hostname or explicitly stating ownership. Use `owned` for explicit ownership, `operated` for legal-entity evidence alone, or `dedicated-hostname` for a verified dedicated hostname on a shared service. Other evidence requires human review.
- Independent affiliates, partners, and venues do not qualify merely because they sell through Headout. Shared hosting, similar design, or Headout images alone are investigation leads, not sufficient evidence.
- A dedicated hostname on a shared service qualifies only with direct evidence of its operation by Headout. Review the blocking boundary carefully.
- Keep unverified candidates out of committed datasets and exports. Public issues may contain unverified suggestions; an issue is not a verified finding.
- If evidence disappears or becomes inconclusive, temporarily remove the entry through a reviewed pull request until reverified. Explain the removal in the change history.

## Contribute and maintain

Use [public issues](https://github.com/LarsSimonsen/domain-blocklists/issues) for suggestions and corrections; no template is required. Supporting sources are helpful. Keep repository text, issues, and commit messages factual and relevant to the list criteria. Never include private local filesystem paths in pull requests, issues, reviews, comments, commit messages, or other public text. Refer to tracked files with repository-relative paths and describe external or temporary artifacts generically, without usernames, home directories, drive letters, workspace roots, or temporary-directory paths.

Discovery work should combine independent sources: official destination and attraction directories, sitemaps and localized links, exact legal-identifier searches, naming-pattern searches, and infrastructure signals such as certificates and DNS. Infrastructure and pattern matches are leads only. Long searches should maintain a resumable candidate ledger outside the repository, including the discovery source, status, attempts, redirects, evidence URL, and reason for rejection or retry. An exhaustive pass ends only after every planned discovery lane has completed, the candidate queue is empty, and repeated full cycles produce no new evidence-backed candidates. This indicates search saturation, not guaranteed completeness; recurring monitoring is needed because domains and public evidence change.

All blocklist-related DNS lookups must explicitly use a primary approved public resolver: Cloudflare at `1.1.1.1` or `1.0.0.1`, Cloudflare's DNS-over-HTTPS endpoint at `https://cloudflare-dns.com/dns-query`, or Google Public DNS at `8.8.8.8` or `8.8.4.4`, instead of DNS supplied through DHCP. Optional independent checks may use Quad9's unfiltered service at `9.9.9.10` or `149.112.112.10`, its DNS-over-HTTPS endpoint at `https://dns10.quad9.net/dns-query`, AdGuard DNS's unfiltered service at `94.140.14.140` or `94.140.14.141`, or its DNS-over-HTTPS endpoint at `https://unfiltered.adguard-dns.com/dns-query`. Agent-controlled web retrieval should use a client configured for an approved unfiltered public resolver when available. Hosted search and browser tools may manage DNS internally; when they do not expose resolver selection, perform a direct lookup through a primary approved resolver for each candidate hostname before browsing and disclose that the browsing tool's resolver could not be controlled. Treat a failure from one resolver as inconclusive: retry the other address from the same provider, inspect relevant A, AAAA, and CNAME records, and require agreeing results from at least two independent unfiltered providers, including Cloudflare or Google, before treating the hostname as unresolved. Never use a negative response from a filtering or user-configured resolver as evidence that a hostname is unresolved.

Keep discovery and verification separate where practical. Discovery produces evidence packets for independent review. Explicit ownership statements and legal-entity evidence meeting the inclusion criteria above qualify for automatic approval without human confirmation. The live page must identify Headout as the legal entity for the website being verified; an incidental company mention is insufficient. Search snippets, redirects, branding, infrastructure, and shared templates alone do not qualify. Pull requests still require maintainer review before merging.

`data/headout.yaml` is the source of truth. All committed records are verified; there is no candidate status. Each record has `domain`, `relationship` (`owned`, `operated`, or `dedicated-hostname`), `verified_on` (the UTC date the evidence was read, YYYY-MM-DD), and a nonempty `sources` list containing `url` and `evidence`. Optional `notes` are reserved for material blocking-boundary clarifications. Keep discovery provenance in the research handoff or pull request. Write explanations in your own words; linked third-party material remains subject to its own terms.

Illustrative schema only (the reserved example domain below is not a list entry):

```yaml
- domain: tickets.example.com
  relationship: operated
  verified_on: '2026-09-04'
  sources:
    - url: https://tickets.example.com/legal
      evidence: Explain which direct statement identifies the operator.
```

Use Python 3.12 or newer:

```sh
python -m pip install -r requirements.txt
python scripts/blocklists.py build
python scripts/blocklists.py check
python -m unittest discover -s tests
```

Commit the YAML changes and regenerated exports together in a pull request. The maintainer reviews and merges changes before they reach the `main` subscription URLs. Automated checks validate structure and export consistency; they cannot establish ownership or verify the truth of evidence. Configure a repository branch rule requiring pull requests and the `validate` check to enforce this workflow; the workflow file alone does not enforce review.

One GitHub Actions workflow also runs monthly and on manual request. `python scripts/blocklists.py review` checks DNS address resolution (of the listed name or a source hostname below it), source availability/redirects, and verification dates older than 90 days. An unavailable source is reported with its HTTP status or connection error. Findings appear in the run summary and fail the review job so GitHub can notify subscribers according to their notification settings. It never edits records or publishes changes. A successful response does not prove that a page still supports inclusion; the page content must be reverified under the rules above. DNS failures and HTTP blocks can be temporary. Scheduled runs begin after the workflow is merged into the default branch.

### Small-context updates

The repository's [domain-update skill](.agents/skills/domain-update/SKILL.md) guides additions, corrections, and reverification in small work units, and the [domain-discovery skill](.agents/skills/domain-discovery/SKILL.md) covers finding new candidates. KISS and YAGNI apply: reuse the existing script and schema; add machinery only for a demonstrated need.

Read a small JSON packet instead of sending the entire dataset to a model:

```sh
python scripts/blocklists.py inspect --list headout --offset 0 --limit 5
python scripts/blocklists.py inspect --list headout --domain tickets.example.com
python scripts/blocklists.py review --list headout --offset 0 --limit 5
python scripts/blocklists.py resolve --domain candidate.example.com
python scripts/blocklists.py candidate --domain candidate.example.com --path /company-details --expect "Headout"
python scripts/blocklists.py add --list headout < packet.json
```

`inspect` is offline and defaults to five records. A domain query reports existing coverage and listed descendants, including the dedicated-hostname boundary. It does not verify a candidate or authorize broadening a block. Domain arguments must be lowercase hostnames and may be repeated. Follow `next_offset` until it is null. Save the dataset fingerprint with any pagination checkpoint; if the data changes, reconcile completed hostnames and restart pagination to avoid skipping records. `review --domain` selects exact existing records only. `resolve` preflights any hostname through Cloudflare and Google DNS-over-HTTPS and prints a receipt per name; it does not verify ownership. `candidate` runs the discovery filter in bulk: it resolves each hostname the same way, fetches the given evidence path over HTTPS through the approved resolvers, and prints the final URL, the HTTP status, whether the expected subject string appears, and a few lines of context around the first match. A hit is a filter result, not an ownership decision; the criteria still require reading the statement in context. `add` reads one record or a JSON list of records on stdin, fills `verified_on` with the current UTC date when absent, inserts each before the first existing record that sorts after it without touching other records, and refuses anything the validator would reject; `--replace` updates an existing record for reverification. An unfiltered `review` still checks all records; `build` and `check` always cover every list.

Keep candidate evidence and progress outside the repository. Checkpoint after each batch and continue the requested scope; five records is a context limit, not a completeness claim. Updating named records does not require starting a new exhaustive search. Requests to discover more Headout domains follow the domain-discovery skill's exhaustive mode unless the user asks for a bounded pass.

#### Model tiers

The script carries the structural work, so a model's only judgment is whether a legal statement covers an exact hostname. That lets cheap models drive the workflow as long as a stronger model verifies each packet before it is applied. These are judgment-based recommendations, not benchmark results; a fixed set of about forty ledger cases (verified records, rejected affiliates, redirect-only pages, shared-host candidates) run against each candidate model replaces them with measurements.

| Task | Smallest tier to rely on | Why |
| --- | --- | --- |
| Driver: running `inspect`, `candidate`, `add`, `build`, `check`, tests, and keeping the ledger | Haiku-class hosted model, or a local model around 27B with reliable tool calling | Procedure following with the checks as a backstop |
| Name generation for discovery lanes | Any model, or a plain script | Mechanical |
| First reading of a hit and the four-way decision | Haiku-class or 27B | A short snippet against an explicit table |
| Verifier for every packet before `add` | Opus-class | Catches redirect, supplier, and shared-host mistakes that the checks cannot |
| Unattended writes to the repository from pages a model fetched | Opus-class or Fable-class | Resistance to instructions embedded in fetched pages |
| Exhaustive discovery as driver, including the saturation decision | Opus-class, Fable-class to run unattended | Long-horizon bookkeeping and honest stopping |

Models around 9B are not recommended for any role that writes to the repository. Their failures are structurally valid and pass the checks: lost batch discipline, silently changed dates, redirect targets treated as evidence for the original hostname, and saturation claimed after a few dry searches.

The monthly review waits for validation and streams findings as each record finishes. Its text report is also saved as a workflow artifact, including partial findings when the upload step can run after a failure. Availability signals remain prompts for review, not automatic evidence decisions.

## Meaning of inclusion

Inclusion means that a domain meets the stated criteria of a particular list. It does not, by itself, imply malicious, fraudulent, or unlawful activity.

This is an independent project. References to businesses and services identify the subjects of individual lists and do not imply affiliation or endorsement.

## Reuse

Original repository data, documentation, and code are dedicated under [CC0 1.0 Universal](LICENSE). You may reuse and redistribute them without attribution. This dedication does not cover third-party material linked as evidence or third-party trademarks. No warranty is provided.
