# Firecrawl Credits and Caching

Three mechanisms keep runs cheap and resumable. The **credit guard** reads the Firecrawl cloud plan's remaining credits once per run, never spends a configured reserve, and limits scheduled runs to an even daily share of the rest of the billing period. The **page cache** stores resumes, job pages and source listings per user in Postgres, so a page that was read once is not paid for again. The **context key** hashes everything that decides a job's verdict (resume content, sources, model, requirements, title filters), so a rerun in the same context skips jobs it has already settled. This page documents each in detail, with worked numbers for the daily allowance. The surrounding run is described on [Run Pipeline](Run-Pipeline) and the scraping modes on [Job Sources and Scraping](Job-Sources-and-Scraping).

## Source files

| File | Role |
| --- | --- |
| [`matching/credit-guard.ts`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/apps/api/src/matching/credit-guard.ts) | Allowance arithmetic, per-run credit tracker, cost estimates |
| [`matching/scrape-router.ts`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/apps/api/src/matching/scrape-router.ts) | `CloudBudget`, `RunCloudBudget`, `FirecrawlPlan`, cost of each request |
| [`runs/process-run.ts`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/apps/api/src/runs/process-run.ts) | Where the guard is started, checked and persisted |
| [`matching/page-cache.ts`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/apps/api/src/matching/page-cache.ts) | Cached reads of listings and job pages |
| [`matching/resume-source.ts`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/apps/api/src/matching/resume-source.ts) | Cached resume reads |
| [`cache/cache.controller.ts`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/apps/api/src/cache/cache.controller.ts), [`cache/cache.service.ts`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/apps/api/src/cache/cache.service.ts) | `DELETE /api/cache` |
| [`matching/context-key.ts`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/apps/api/src/matching/context-key.ts) | The context hash |

## Credit guard

### When it applies

| `FIRECRAWL_MODE` | Plan read | Requests limited | Run stops on refusal |
| --- | --- | --- | --- |
| `cloud` | Yes | Every scrape, map and search | Yes (`FirecrawlBlocked`, status 402) |
| `hybrid` | Yes | Only cloud fallbacks and searches | No: the page fails with "needs cloud; credit reserve reached", a search source is skipped |
| `local` | No (`creditUsage` is null) | Nothing | Never; spending is still counted and is always 0 |

The reserve comes from `FIRECRAWL_CREDIT_RESERVE` (a whole number, default 50; any other value throws at startup). In `local` mode the reserve is 0 and unused.

### Lifecycle within a run

`processRun` creates one tracker per run with `makeRunCredits` and provides its `budget` as the `RunCloudBudget` Effect reference. The scrape router reads that reference for every cloud request, so the resume scrape, source reads and job pages are all covered. Outside a run, `RunCloudBudget` defaults to `unlimitedBudget`, and only the plan itself (a 402) refuses requests.

1. **Start.** After the OpenRouter preflight and the local health check, `credits.start(scheduled, spentToday)` calls `FirecrawlPlan.creditUsage` once: the SDK's `getCreditUsage()`, i.e. `GET /v2/team/credit-usage`, which returns `remainingCredits` and `billingPeriodEnd`. This call is not rate limited. The result becomes the run's `CreditAllowance`, and `remainingCredits` is stored in `Run.cloudCreditsAtStart`.
2. **Up-front check (cloud mode only).** `sourceCredits` estimates each source's read. If their sum exceeds `allowance.limit`, the run stops immediately with the refusal message, before the resume is read.
3. **Job selection (scheduled runs only).** After triage and the `maxJobsPerRun` cut, `jobCredits` estimates each selected job and `fitJobs` keeps, in order, the jobs that fit what is left (`credits.left`). Free jobs always fit. The run logs "Run {id} checks X of Y jobs to keep to today's Firecrawl credits." when it drops any.
4. **Every cloud request.** Before sending, `budget.allows(minCredits)` checks `spent + minCredits <= limit`. After the response, `budget.spent(credits)` adds the reported cost.
5. **Persistence.** `credits.spent` is written to `Run.cloudCredits` with each job result and at finish.

Manual runs skip step 3: they run until a request no longer fits, then stop (cloud) or fail that page (hybrid).

### The allowance

`allowanceOf(usage, reserve, scheduled, now, spentToday)`:

| Field | Formula |
| --- | --- |
| `remaining` | `usage.remainingCredits` |
| `usable` | `max(0, remaining - reserve)` |
| `periodEnd` | `billingPeriodEnd` if it parses and is in the future; otherwise midnight UTC on the first day of next month |
| `daysLeft` | `max(1, ceil((periodEnd - now) / 86,400,000))`, i.e. whole days left counting today |
| `limit` (manual) | `usable` |
| `limit` (scheduled) | `max(0, floor(usable / daysLeft) - spentToday)` |

`spentToday` is the sum of `Run.cloudCredits` over the user's **other** runs with `trigger = SCHEDULED` and `createdAt` at or after the current UTC midnight (`startOfUtcDay`). A run is attributed to the day it was created, even if it finishes after midnight. Manual runs never count toward `spentToday`, but because they lower `remainingCredits`, they lower every later share.

### How cost is counted

Spending is counted from each response, with no further API calls:

| Request | Checked before sending (`minCredits`) | Counted after |
| --- | --- | --- |
| Scrape (cloud) | 1 | `metadata.creditsUsed` when Firecrawl reports it, otherwise 1. `rawHtml` and `links` add nothing, and enhanced or `auto` proxy requests are billed like basic ones |
| Map (cloud) | 1 | 1 |
| Search (cloud) | `searchCost(10)` = 2 | `searchCost(results)` = `max(2, 2 * ceil(results / 10))`. The SDK drops the reported cost, so it is derived from the result count; an empty search counts as the minimum 2 |
| Any local request | none | 0 |
| ATS API, cache hit, directly downloaded PDF | none | 0 (not Firecrawl) |

### Cost estimates

The estimates decide the up-front stop and which jobs a scheduled run attempts. Actual spending is still checked request by request.

`sourceCredits(userId, source, mode)`:

| Source | `cloud` | `hybrid` | `local` |
| --- | --- | --- | --- |
| ATS board | 0 | 0 | 0 |
| `PAGE` | 1, or 2 with `useMap` | 0 (local scrapes count as free) | 0 |
| `SEARCH` | 2 | 2 | 0 |
| Any source with fresh cached listings | 0 | 0 | 0 |

Only the first page of a page source is estimated; following "next" pages may cost more.

`jobCredits(userId, listing, kind, mode)` is 1 only in `cloud` mode for a job whose ad is not in the listing, cannot be read from its ATS API, and is not cached. It is 0 in every other case, including `hybrid`, where local scrapes count as free and the budget still decides whether a blocked page may go to the cloud.

`fitJobs(jobs, costs, available)` walks the jobs in order, keeps a job when its cost fits in what is left, and subtracts it. For example, with 1 credit available and costs `[1, 1, 0, 1]` for jobs `a, b, c, d`, it keeps `a` and `c`.

### Messages

| Message | When | Effect |
| --- | --- | --- |
| `Firecrawl credit reserve reached (N left until YYYY-MM-DD)` | Cloud mode, a request does not fit and `limit` equals `usable` (manual runs; also scheduled runs on the last day of the period with nothing spent today) | Run `STOPPED` |
| `Firecrawl daily credit allowance reached (N left until YYYY-MM-DD)` | Cloud mode, a request does not fit and `limit` is below `usable` (scheduled runs) | Run `STOPPED` |
| `needs cloud; credit reserve reached` | Hybrid mode, a page or search that needs the cloud does not fit, or the plan returned 402 | Page fails (`JobResult.error`); search source skipped with a warning |
| Firecrawl's own 402 message | Cloud mode, the plan refused a request | Run `STOPPED` |

In the messages, `N` is `remaining` at the start of the run minus what this run has spent, and the date is `periodEnd` in UTC.

### Worked examples

All examples use the default reserve of 50.

**1. Reported billing period, manual versus scheduled** (from the unit tests). Remaining 450, period end 2026-10-22T00:00Z, now 2026-10-12T00:00Z.

| Quantity | Value |
| --- | --- |
| `usable` | 450 - 50 = 400 |
| `daysLeft` | exactly 10 days, so 10 |
| Manual `limit` | 400 |
| Scheduled share | floor(400 / 10) = 40 |
| Scheduled `limit`, other scheduled runs spent 15 today | 40 - 15 = 25 |
| Scheduled `limit`, others spent 40 or 60 | 0 |
| Message for a scheduled run with 40 already spent by others, before it spends anything | `Firecrawl daily credit allowance reached (450 left until 2026-10-22)` |

**2. Rounding the days up** (from the unit tests). Remaining 300, period end 2026-10-17T00:00Z.

| Now | Days to end | `daysLeft` | Share |
| --- | --- | --- | --- |
| 2026-10-12T12:00Z | 4.5 | 5 | floor(250 / 5) = 50 |
| 2026-10-13T00:30Z (nothing spent) | 3.98 | 4 | floor(250 / 4) = 62 |

In the first case, after the run spends 49 credits it can still send a 1-credit request but not a 2-credit search; after it spends 50 the refusal is `Firecrawl daily credit allowance reached (250 left until 2026-10-17)`.

**3. Free plan without a reported period.** Remaining 1,000, `billingPeriodEnd` null, now 2026-10-01T06:00Z, schedule every 60 minutes.

| Step | `remaining` | `usable` | `daysLeft` | Share | `spentToday` | `limit` |
| --- | --- | --- | --- | --- | --- | --- |
| 06:00 run | 1,000 | 950 | ceil(30.75) = 31 | floor(950 / 31) = 30 | 0 | 30 |
| It spends 6 (1 page source, 5 job pages) | | | | | | |
| 07:00 run | 994 | 944 | 31 | floor(30.45) = 30 | 6 | 24 |
| Later runs bring today's scheduled total to 24 | | | | | | |
| Next run | 976 | 926 | 31 | floor(29.87) = 29 | 24 | 5 |

The share is recomputed from the current balance at each run, and that balance already reflects today's spending, so the day's effective total ends slightly below the morning's figure (here 29 instead of 30). Once `limit` is 0, a cloud-mode scheduled run whose sources need any credits stops at the up-front check; if every source is cached or an ATS board, it continues and checks only jobs that are free.

**4. A manual run lowers later shares.** Continuing example 3 with remaining 970 and scheduled runs having spent 30 today, a manual run may spend up to 920. If it spends 200, remaining drops to 770, and the next scheduled run gets floor(720 / 31) - 30 = 23 - 30, i.e. 0 for the rest of the day. Tomorrow's share is floor(720 / 30) = 24 (assuming 30 days are left by then).

**5. Last day of the period.** Remaining 300 at 2026-10-31T20:00Z with no reported period: `daysLeft` is ceil(4 h / 24 h) = 1, so the scheduled share is the whole 250 minus what scheduled runs spent today. With nothing spent today, `limit` equals `usable`, and a refusal reads "credit reserve reached" rather than "daily credit allowance reached".

**6. Balance inside the reserve.** Remaining 30: `usable` and `limit` are 0 for both manual and scheduled runs. Cloud runs whose sources need credits stop up front; hybrid runs scrape locally and fail only pages that need the cloud.

## Page cache

### Storage

Rows live in the `PageCache` table ([`prisma/schema.prisma`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/prisma/schema.prisma)), with primary key `(userId, url, kind)`, a JSON `content`, a nullable `expiresAt` (null means it never expires) and `createdAt`. Each user's cache is separate. The worker accesses it through the `PageCacheStore` Effect service, implemented over Prisma (`prismaPageCacheStore`): `get` reads one row, `set` upserts it and resets `createdAt`.

### What is cached

| `kind` | Key URL | Content | TTL | Written by |
| --- | --- | --- | --- | --- |
| `SOURCE_LISTING` | The source URL (`search:<query>` for searches) | The source's `Listing[]` (including any ATS-supplied ads) | 15 minutes; 24 hours for `SEARCH` sources | `scrapeSourceListings` |
| `JOB_PAGE` | The job URL | `{ markdown, posting }`: page markdown (or the formatted ATS ad) and the parsed schema.org `JobPosting`, or null | None (until cleared) | `jobPageFor`, `scrapeJobPage` |
| `RESUME` | The resume URL as entered | `{ hash, bytesHash, etag, lastModified, markdown }` | 24 hours for web pages and Firecrawl fallbacks; none for PDFs (revalidated every run) | `resumeSource.resolve` |

Not cached: failed reads (a scrape that fails is never stored), listings' own ads (they are inside the listing row), and the Firecrawl credit balance.

### Read rules

The generic `cached(key, decode, ttl, scrape)` helper:

1. Reads the row and decodes it with an Effect `Schema`. A missing, expired or undecodable row is a miss.
2. On a hit with no expiry or a future expiry, returns the content (the job's `scrapedVia` is then `CACHE`).
3. On a miss, calls `scrape(expired)`, passing the expired content if it decoded. The page adapter uses this to keep its last listings when the page's `listingHash` is unchanged (see [Job Sources and Scraping](Job-Sources-and-Scraping#page-sources)); other adapters ignore it.
4. Stores the result with `expiresAt = time the scrape finished + ttl`. Scrapes may wait on the rate limiter, so the TTL starts when the page arrives.

Backward compatibility: job pages cached as a plain markdown string are read as `{ markdown, posting: null }`, and listings cached before `remote` and `postedAt` existed decode with those fields null. Resume rows missing either hash count as a miss.

`isCached(key)` answers whether a read would be served from the cache. The credit guard's estimates use it, so cached sources and job pages are counted as free.

### Clearing

| Action | Deletes |
| --- | --- |
| `DELETE /api/cache` (`CacheController` → `CacheService.clear`), triggered from the Settings page's clear-cache control | Every `PageCache` row of the user; responds `{ deleted: <count> }` |
| Changing a source's kind or `useMap` (`SourcesService.update`) | That source's `SOURCE_LISTING` row (cached listings came from the previous way of reading it) |

Nothing else deletes rows. An expired row stays in the table until the next read overwrites it or the user clears the cache. Clearing the cache does not clear `JobResult` rows, so jobs already settled in the current context are still skipped; it only forces pages, listings and the resume to be read again.

### Interaction with credits

A job page is cached with no expiry, so in `cloud` mode each job page costs at most one credit per user until the cache is cleared. Source listings expire after 15 minutes, so a page source scraped on the cloud costs a credit on each run more than 15 minutes apart. A search costs 2 credits at most once a day per query.

## Context key

### What goes into the hash

`contextKey(context)` returns the SHA-256 hex digest of a canonical JSON array:

| Position | Value | Canonicalisation |
| --- | --- | --- |
| 1 | `resumeHash` | SHA-256 of the extracted resume text (not the file bytes or URL) |
| 2 | Source ids | De-duplicated and sorted |
| 3 | Model | `OPENROUTER_MODEL` as configured |
| 4 | Requirements | `[experienceYears, experienceMonths, jobMinYears, jobMaxYears, locations, includeUnknown]`, with locations de-duplicated and sorted (case is kept) |
| 5 | Title filters | `[include, exclude]`, each trimmed, lowercased, de-duplicated and sorted; **omitted entirely when both are empty**, so keys created before title filters existed still match |

Not part of the key: `maxJobsPerRun`, `triageEnabled`, the Discord webhook, `FIRECRAWL_MODE`, and the OpenRouter routing settings (service tier, providers, price caps, reasoning effort).

### Why

A job's verdict depends on the resume, the requirements and filters it was judged against, and the model that judged it. Keying results by a hash of exactly those inputs means:

- Changing any of them starts a fresh context in which every job is evaluated again.
- Leaving them unchanged lets a later run skip what an earlier run settled.
- Hashing the resume's **text** means re-uploading an identical file, or a new file at the same URL with the same content, keeps the context; a changed resume at the same URL starts a new one.

### Provisional and final keys

`createRun` cannot read the resume, so it stores a provisional key computed with the resume URL in place of `resumeHash`. Once `processRun` has resolved the resume, it recomputes the key with the real content hash and writes it to the run, together with `found` and `eligible`, before looking up settled jobs.

### Resumability

`JobResult` rows are unique on `(userId, contextKey, jobUrl)`. Before selecting jobs, `processRun` removes every eligible job that already has a result in this context with `error = null`:

| Previous result | Next run in the same context |
| --- | --- |
| Match, not a match, or expired | Skipped |
| Match whose save failed | Skipped (save it from the run page instead) |
| Skipped by triage | Skipped while triage is on; checked when triage is off |
| Errored | Checked again |

This is what makes interrupted, stopped and credit-limited runs resumable: results are written one job at a time, an interrupted run's saved results are kept (see [Run Pipeline](Run-Pipeline#recovery)), and the next run in the same context continues with the jobs that remain. Combined with the page cache, a rerun pays neither Firecrawl credits nor LLM calls for jobs already settled.

Because source ids are part of the key, a manual run over a subset of sources, or a scheduled run after a source was added or removed, is a different context: jobs settled in the old context are evaluated again in the new one (their pages usually come from the cache, so this mostly costs LLM calls).

## Related pages

- [Run Pipeline](Run-Pipeline)
- [Job Sources and Scraping](Job-Sources-and-Scraping)
- [Data Model](Data-Model)
- [Configuration Reference](Configuration-Reference)
