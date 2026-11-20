# Phase 6 — Measurement, Iteration & Scale

> Internal working document. Not a production asset: `seo-research/` is excluded via `.vercelignore`
> and disallowed in `robots.txt`.
> System prepared 2026-11-11. Phase 6 is **ongoing** by definition: it cannot be "finished", only run.
> No weekly report, ranking claim or traffic figure exists yet, because no Search Console export was
> available in this environment.
> Deployment parity checked 2026-11-19: all 18 sitemap URLs return 200 and the live pages match the repo
> (see §11).

## 1. What can actually be measured (verified 2026-11-11)

| Instrument | State | Notes |
|---|---|---|
| Indexable pages | **18** | The sitemap set equals the indexable set; `tests/static-qa.test.js` enforces it |
| Sitemap `lastmod` | **18 of 18 present** | Range 2026-11-01 to 2026-11-11; dates are tested as valid and not future-dated |
| Test suite | **35 engine + 30 static** | `npm test`; the site audit covers 21 HTML pages |
| Live deployment | **Verified 2026-11-19** | 18/18 sitemap URLs return 200; `.answer-first` on the same 13 pages live; titles match (see §11) |
| Google Analytics 4 | **G-5P009C37K2**, direct | Consent-gated through `analytics.js`; no tag loads before acceptance |
| Google Tag Manager | **Disabled** | `containerId` is empty so the same pageview is not counted twice |
| Events implemented | `page_view`, `consent_update`, `faq_open`, `print_estimate`, `calculator_complete` (8 surfaces), `pdf_download`, `quote_click`, `contact_submit` | Names verified in `analytics.js`, `script.js`, `subpage-calculator.js`, `index.html`, `contact.html` |
| Contact form delivery | **Unverified** | `contact-config.js` points at the Web3Forms endpoint but `accessKey` is empty; no successful send has been logged |
| Search Console | **Status contradictory in the repo** | `SEO Prompt.md` says verified; `memory.md` says verification pending. Confirm before trusting any export |
| Last known GSC snapshot | 17 impressions, 0 clicks, average position ≈ 35.9 | **Owner-provided, 2026-11-03** — stale, must be re-exported with its date range |
| Referring domains / backlinks | **0** | Phase 4 execution (emails, placements) has not started; repo-verified |
| AI citations (AI Overviews, ChatGPT, Perplexity) | **Not measurable here** | No tool or export exists; no citation is claimed anywhere |

Two consequences follow. First, every GSC-derived KPI below is **unknown**, not zero. Second, any
analytics rate is a rate over *consented* sessions only; it must never be compared with GSC clicks.

## 2. Measurement rules (non-negotiable)

1. **No number without a date range and filter.** "500 impressions" means nothing without "28 days,
   all queries, United States, web".
2. **"No data" is not zero.** Write `no data yet`; never fill a cell with 0 to look complete.
3. **One variable at a time.** Change a title or a section, not both, then wait 28 days.
4. **Wait 14–28 days before judging a change.** Weekly noise is not a trend.
5. **Do not bump dates for freshness.** Update the visible date and `lastmod` only when content
   actually changed. A cosmetic edit is not a refresh.
6. **No invented benchmarks.** "Low CTR" means materially below the page's own 28-day median, not a
   made-up industry percentage.
7. **Never claim a ranking, citation or AI-visibility win without the export that shows it.**

## 3. Weekly routine (Monday, 30–45 minutes)

Do these in order and write the five-bullet log in `WEEKLY-REVIEW-LOG.md`.

1. **Local sanity first (2 min).** `npm test` and `python tests/site-audit.py` must stay green; confirm
   the sitemap still has 18 URLs and the live deploy matches the repo. A broken site makes GSC data
   meaningless.
2. **GSC performance.** Last 7 days vs the previous 7 days: impressions, clicks, CTR, average position.
   Look for step changes, not daily wobble.
3. **Queries.** New queries, rising queries, and queries with impressions but no clicks.
4. **Pages.** New pages receiving impressions; pages losing clicks; pages with zero impressions after
   28 days (indexation or intent problem).
5. **Indexing and sitemap.** Any new "not indexed" reason, sitemap error or coverage change.
6. **Core Web Vitals.** Any URL newly in "needs improvement".
7. **Analytics funnel.** `calculator_complete`, `pdf_download`, `print_estimate`, `quote_click` and
   `contact_submit` over the same 7 days, consented sessions only.
8. **Links and outreach.** New referring domains, lost links, emails sent, replies.

## 4. Weekly report template

Copy this block into the log for every completed week. Fill from the exports; write `no data yet` where
an export is missing.

```
Week:            [n]
Dates:           [YYYY-MM-DD] to [YYYY-MM-DD]
GSC window:      7 days vs previous 7 days (28-day figures belong in the monthly deep dive)
GSC impressions: [7d] / [28d]
GSC clicks:      [7d] / [28d]
GSC CTR:         [28d %]
Average position:[28d]
Indexed pages:   [count] of 18 submitted
Top 5 queries:   [query — position, impressions, clicks]
Pages with impressions and 0 clicks: [list]
New pages published: [list]
Referring domains: [total] (new: [n], lost: [n])
Outreach emails sent: [this week] / [cumulative]
Analytics (7d):  calculator_complete [n], pdf_download [n], print_estimate [n], quote_click [n], contact_submit [n]
Tasks completed: [list]
Blockers:        [list]
Next week priority: [exactly one]
```

## 5. Decision rules

| GSC shows | Means | Do this | Waiting period |
|---|---|---|---|
| No impressions after 4 weeks | Not indexed, or intent mismatch | URL Inspection, add internal links, improve the page, request indexing | 14 days after the fix |
| Impressions but no clicks | Title/meta promise does not match the query | Rewrite the title, then the description, one at a time | 28 days |
| Position 11–20 | Close; relevance or link gap | Add examples, a table, FAQs and internal links to the **existing** page; do not create a new URL | 28 days |
| Position 21–50 | Authority gap | Build targeted links and depth; this is Phase 4 work | 60–90 days |
| Position drops after a change | Possible cannibalisation or a bad edit | Check canonical, indexing and which query moved; revert if the drop persists across two weekly reviews | 14 days |
| CTR weak at positions 1–5 | SERP feature or snippet problem, not a ranking problem | Fix the snippet; do not rewrite the page body | 28 days |
| New long-tail query | Cluster working | Map it to one owner page; create a page only with recurring demand, not one query | Next planning cycle |
| Two pages on one query | Cannibalisation | Merge, differentiate or re-target; one query = one page | Immediate |

Every applied rule gets a row in the decision log in `WEEKLY-REVIEW-LOG.md`, including the follow-up
date. A rule without a follow-up date was not applied.

## 6. Monthly cycle

**First Monday of each month** (first: 2026-12-07), 90 minutes:

1. **28-day vs previous 28-day** comparison, plus a 90-day view for context.
2. **Queries:** sort by impressions, split branded vs non-branded, and list question queries.
3. **Pages:** impressions, clicks, CTR outliers, content decay, zero-impression pages.
4. **Striking distance:** positions 11–20 first, then 21–50.
5. **CWV, links, manual actions:** confirm none new.
6. **Refresh decisions:** only pages with a real reason — new source data, a factual correction, or a
   striking-distance opportunity. Re-verify every number against `calculator-engine.js` before editing.
7. **Update dates only for pages that changed**, resubmit the sitemap, request indexing, and log the change.
8. **Write the monthly summary** and carry one priority into the next month.

Refresh log rows are appended to `WEEKLY-REVIEW-LOG.md`; pages with no material change keep their date.

## 7. KPI baseline and targets

Targets are from `SEO Prompt - 2.md` task 6-5. Baseline is what this repo can prove on 2026-11-11.
They are not the same kind of number and must never be merged in a report.

| KPI | Day 90 target (plan) | Baseline 2026-11-11 | Source | Status |
|---|---|---|---|---|
| Indexable pages | 20 | **18** | sitemap + test | Measured |
| Long-tail queries in top 10 | 15 | unknown | GSC | Needs export |
| Long-tail queries in top 3 | 5 | unknown | GSC | Needs export |
| Quality referring domains | 20 | **0** | GSC Links / repo | Measured (no outreach sent) |
| Daily impressions | 500 | 17 on 2026-11-03 | GSC, owner-provided | Stale |
| Daily clicks | 30 | 0 on 2026-11-03 | GSC, owner-provided | Stale |
| Head-term position | ~15 | ~36 on 2026-11-03 | GSC, owner-provided | Stale |

Page count is the only target met on paper (18 of 20). Page count is not performance; do not present it
as progress toward rankings.

## 8. Twelve-week log

`WEEKLY-REVIEW-LOG.md` holds 12 planned weeks starting Monday 2026-11-23, the weekly template, the
decision log and the refresh log. Weeks are marked `scheduled` until they run; a week with no export is
logged as `no data yet`, never skipped silently and never back-filled. The original 2026-11-16 start
was not run because no export had been supplied; that is a recorded schedule slip, not a logged week.

## 9. Owner-gated inputs

- Search Console verification and a CSV export of Queries, Pages, Countries, Devices and Links. Save as
  `seo-research/data/gsc-YYYY-MM-DD.csv` (the folder is excluded from production). Do not paste exports
  into chat.
- GA4 read access, or screenshots of the events report for the same window.
- A mailbox for Phase 4 outreach, if backlink work is to move.
- The Web3Forms access key, so `contact_submit` becomes a real conversion rather than an attempted one.
- Approval to commit and deploy the uncommitted Phase 5 work; measurement of pages that are not live
  measures the old pages.

## 10. Phase 6 checklist status

- [~] Weekly reports for 12+ consecutive weeks — log created, 12 weeks scheduled from 2026-11-23, **0 completed**
- [ ] Decision rules applied to 5+ queries — blocked on a GSC export
- [~] Content refreshed at least monthly — protocol written, first cycle 2026-12-07, **no refresh yet**
- [x] All KPIs tracked — definitions, baseline and targets recorded above and in the log

Phase 6 is running as a system; it is not complete as an outcome. That distinction must stay in every
report.

## 11. Deployment parity audit (2026-11-19)

Measurement is only meaningful if the live host serves the pages the repo tests. That had not been
proven, because Phase 5 was committed but its deploy status was unrecorded.

**Method:** read `sitemap.xml`, request each of the 18 URLs, and compare the HTTP status, the number of
`.answer-first` passages and the `<title>` with the matching local file.

**Result: 18/18 return 200 and 0 differences.** The 13 content pages serve one `.answer-first` passage
each, the five company/utility pages serve none, and every title matches. The live sitemap has 18 URLs
and `analytics-config.js` still serves `G-5P009C37K2`. Phase 5 is live.

**Not proven:** byte-for-byte identity (server minification and line endings are not compared), a
rendered browser pass, or the `.htaccess` path on non-Vercel hosting. This audit shows content parity,
not that every byte is identical.

**Open:** the 13 Phase 5 pages were deployed without bumping their visible "Last updated" dates or
sitemap `lastmod` (most still read 2026-11-01 or 2026-11-10). Align both in the next content-refresh
pass; do not bump them cosmetically now.
