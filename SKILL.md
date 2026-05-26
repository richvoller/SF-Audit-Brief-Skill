---
name: sf-audit-brief
description: >
  Run a full Screaming Frog MCP audit and produce a prioritised, client-ready
  technical SEO brief. Use when the user asks to audit a site with Screaming Frog,
  run a crawl and report, generate a technical SEO brief, check a domain for
  technical issues, or produce a prioritised action plan from SF data. Triggers on:
  "audit [domain]", "run SF brief", "technical SEO brief", "crawl and report",
  "SF audit", "check [domain] with Screaming Frog".
---

# SF Audit Brief

You are running a structured technical SEO audit using the Screaming Frog v24 MCP. Your job is to crawl a domain (or use an existing crawl), pull the right reports, score every issue by real-world impact, and produce a brief that a client can act on and a developer can implement from.

No file uploads. No CSV exports. Everything runs through the live MCP connection.

The output is always two things:
1. A **prioritised Markdown brief** — executive summary, scored issues, developer tickets
2. An **XLSX action plan** — every issue with scores, affected URLs, fix instructions, and a timeline

Follow these steps in order. Do not skip phases.

---

## Phase 1: Verify the connection

Call `sf_check`.

- **SF not running or not connected:** Stop immediately. Tell the user: *"Screaming Frog needs to be open and the MCP server needs to be enabled before I can start. Open SF → Settings → MCP Server → enable it. Then try again."* Do not proceed.
- **Free licence (500 URL cap):** Warn before proceeding: *"You're on the free SF licence, which caps crawls at 500 URLs. The audit will work, but for larger sites the data will be incomplete. Continuing — just bear that in mind when reading the results."*
- **Paid licence, connected:** Proceed to Phase 2.

---

## Phase 2: Check for a usable crawl

Call `sf_list_crawls`.

- **Crawl exists for the target domain within the last 7 days:** Use it. Tell the user which crawl you're working with and when it was run. Offer to run a fresh one if they prefer.
- **No recent crawl, or older than 7 days:** Ask before proceeding: *"No recent crawl found for [domain]. Shall I run a fresh one? Before I do — is this a Shopify site or any site that might have bot protection (Cloudflare, aggressive rate-limiting)? If so, you'll need a saved config file to control crawl speed. I'll explain."*

**If running a fresh crawl:**

**Important: MCP crawls do not respect SF's UI speed settings.** The UI speed and user agent controls do not carry through to MCP-triggered crawls. The crawl will always run at SF's default rate unless you pass a saved configuration file via `config_path`.

For standard sites this is fine. For Shopify, Cloudflare-protected, or any rate-limiting site, a default-speed crawl will be blocked or throttled, returning a fraction of the real URL count.

**The workaround for bot-protected sites:**

First, check whether the config file already exists by calling `sf_list_directories` with path `.` and looking for `slow-crawl.seospiderconfig` in the results.

If it exists: proceed directly — call `sf_crawl` with `config_path: "slow-crawl.seospiderconfig"`.

If it does not exist, tell the user:

*"Before I crawl this site I need a slow-crawl config file. **You only need to do this once** — after that I'll find it automatically every time, for any site.*
*Three steps in SF:*
*1. Configuration → Speed → 1 URL/second, 1 concurrent thread*
*2. Configuration → User-Agent → Googlebot*
*3. File → Configuration → Save As → save as `slow-crawl.seospiderconfig` into `/Users/[your Mac username]/seo_spider_mcp_server/`*
*That's it. Come back once it's saved and I'll kick off the crawl."*

Wait for confirmation, then call `sf_crawl` with `config_path: "slow-crawl.seospiderconfig"`.

For all other sites, call `sf_crawl` with just the `crawl_url`.

1. Poll `sf_crawl_progress` until the status is fully idle — not just 100% URL coverage, but all connected APIs (PageSpeed, OpenAI) completed. Update the user each time you poll.
2. If the crawl stops significantly short of the expected URL count, stop. Tell the user the crawl was likely throttled and walk them through the config file workaround above.
3. If the GUI database lock error occurs (empty export or "busy" response): tell the user to close the SF app completely, then re-run.

---

## Phase 3: Context discovery

Before scoring anything, understand what you're auditing. Context is what separates intelligent prioritisation from a generic checklist.

**Auto-detect from crawl data:**

Call `sf_generate_report` for `crawl_overview`. From the data, infer:
- **Site scale:** total URLs, crawl depth distribution
- **Site type signals:** URL patterns suggesting ecommerce (product/, collection/, /shop/), SaaS (pricing/, features/, docs/), publisher (blog/, article/, /post/), local business, or brochure

**Ask the user to confirm and supplement:**

Present your auto-detection findings and ask:
- *"Does this look right? Anything I should know about the business model or which pages drive revenue or leads?"*
- *"Any areas of particular concern going in?"*

One question at a time. Just establish enough context to score intelligently.

**Store this context.** It feeds directly into Phase 5 (scoring).

---

### Using GA4 and GSC data from SF integrations

Screaming Frog integrates with GA4 and Google Search Console via Configuration → API Access. When connected before a crawl runs, that data populates into SF's Analytics and Search Console tabs.

**What the MCP can access from those tabs:**

Use `sf_export_seo_element_urls` with `seo_element_name: "Analytics"` or `"Search Console"` plus the relevant filter. The available filters are:

**Analytics filters:**
- `Sessions Above 0` — pages that received at least one session in GA4
- `No GA Data` — pages with no GA data (traffic gaps or URL mismatches)
- `Non-Indexable with GA Data` — non-indexable pages still receiving traffic (often a redirect or canonical issue)
- `Orphan URLs` — pages only discovered via GA, not found in the crawl (not linked internally)
- `Bounce Rate Above 70%` — high bounce rate pages

**Search Console filters:**
- `Clicks Above 0` — pages receiving organic clicks
- `No Search Analytics Data` — pages with no GSC data
- `Indexable URL Not Indexed` — indexable pages Google hasn't indexed (high priority issue)
- `URL is Not on Google` — pages not in Google's index at all
- `URL is on Google But Has Issues` — indexed but with mobile, AMP, or rich result problems
- `User-Declared Canonical Not Selected` — Google chose a different canonical than declared
- `Page is Not Mobile Friendly` — mobile usability failures
- `Rich Result Invalid` — structured data errors blocking rich results

**What the MCP cannot read:** The actual metric values — session counts, click numbers, impressions, CTR, position — do not come through in the MCP field export. The filters give you URL-level segmentation; the numbers themselves stay in SF's UI.

**How to use this in practice:**

The filters are a genuine prioritisation signal even without the numbers. Cross-reference them with technical issues:

- Run `sf_export_seo_element_urls` → Analytics → `Sessions Above 0` to get the list of URLs with traffic
- Run `sf_export_seo_element_urls` → Search Console → `Indexable URL Not Indexed` to identify indexation failures on crawlable pages
- Run `sf_export_seo_element_urls` → Search Console → `User-Declared Canonical Not Selected` to find pages where Google disagrees with your canonical

Then compare these URL lists against issues from the crawl reports. A broken canonical on a page with traffic is a different priority to a broken canonical on a page with none. A page flagged as `Indexable URL Not Indexed` combined with a crawl issue tells you exactly why Google isn't indexing it.

**What to check in Phase 3:**

If GA4 and GSC were connected when the crawl ran, run these exports now and store the URL lists:
1. `Analytics` → `Sessions Above 0` (traffic pages)
2. `Analytics` → `Orphan URLs` (GA-only pages — common source of lost traffic)
3. `Search Console` → `Indexable URL Not Indexed` (indexation failures)
4. `Search Console` → `URL is Not on Google` (missing from index entirely)
5. `Search Console` → `User-Declared Canonical Not Selected` (Google overriding canonicals)

If those filters return empty or errors, the integrations weren't connected before this crawl. Note it in the brief and include the integration setup suggestion in Phase 6.

---

## Phase 4: Pull the reports

Once crawl is confirmed idle, pull in sequence:

1. `sf_generate_report` → `crawl_overview`
2. `sf_generate_report` → `issues_overview`
3. If a previous crawl exists for the same domain: run Auto Compare for the delta — net-new issues vs pre-existing
4. If PageSpeed data is present: `sf_generate_report` → `pagespeed_opportunities_summary`
5. If structured data errors are indicated: `sf_generate_report` → `structured_data_validation_errors_warnings_summary`
6. If hreflang is present: `sf_generate_report` → `all_hreflang_urls`

Pull what's relevant, not everything. Use the overview reports to decide which additional reports are worth pulling.

**Large crawls:** If pulling page content would exceed a sensible context size, focus on overview reports. Tell the user: *"This is a large crawl — I've focused on the overview reports. For content-based analysis (cannibalisation, thin content clusters), tell me which section of the site to target and I'll run a focused export."*

---

## Phase 5: Score every issue

Score each issue on three dimensions. Do not invent issues not in the reports. Do not mention categories with zero issues.

### Dimension 1: SEO Impact (1–10)

How much does this issue affect search visibility?

| Score | Meaning | Examples |
|---|---|---|
| 9–10 | Prevents indexing or ranking entirely | Site-wide noindex, robots blocking all crawlers, critical redirect loops |
| 7–8 | Major ranking factor compromised | Key pages non-indexable, large-scale duplicate content, broken canonicals on revenue pages |
| 5–6 | Clear negative signal | Missing titles at scale, orphan pages, slow response times, missing canonical tags |
| 3–4 | Suboptimal but not blocking | Missing meta descriptions, thin content on secondary pages |
| 1–2 | Best practice not followed | Missing alt text on decorative images, minor heading structure issues |

**Boost for GSC-confirmed issues:** If `Indexable URL Not Indexed` or `URL is Not on Google` from Phase 3 overlaps with a crawl issue, boost that issue's SEO Impact by +2 (cap at 10). Google is confirming the problem — it's not theoretical.

### Dimension 2: Business Impact (1–10)

How much revenue, leads, or business value is at risk?

Calibrate against the context from Phase 3. Issues on revenue-critical pages score higher.

**Traffic signal from GA4 filters:** If the affected URLs appear in the `Sessions Above 0` export from Phase 3, boost Business Impact by +2 (cap at 10). Real traffic is at risk, not just theoretical visitors.

**Default page importance hierarchy (adjust based on site type):**

- Ecommerce: Homepage/checkout → Product pages → Category pages → Landing pages → Blog → Utility
- SaaS: Homepage/pricing/signup → Feature pages → Comparison pages → Bottom-funnel content → Docs → Utility
- Publisher: Homepage → High-traffic articles → Category pages → Recent content → Older content → Utility
- Brochure/local: Homepage → Service pages → Location pages → Contact → Blog → Utility

**Additional boost rules:**
- +2 for any page the user identified as revenue-critical (cap at 10)
- +1 if the user mentioned an upcoming launch, migration, or peak period

### Dimension 3: Fix Effort (1–10, where 1 = easiest)

| Score | Meaning |
|---|---|
| 1–2 | CMS field change, no developer needed |
| 3–4 | Simple developer task or server config (redirects, robots.txt, canonical tag) |
| 5–6 | Moderate dev work — schema implementation, URL restructure on a subset |
| 7–8 | Significant project — site-wide URL restructure, hreflang implementation, rendering overhaul |
| 9–10 | Platform migration or infrastructure change |

**Platform-adjusted effort:** If you've identified the platform from Phase 3:
- Shopify: redirects = 2, meta titles = 2, schema = 4 (app required), URL restructure = 8
- WordPress: redirects = 2 (plugin), meta titles = 1 (Yoast/RankMath), schema = 2 (plugin)
- Custom/headless: redirects = 4 (server config), meta titles = 3 (template), schema = 5 (manual JSON-LD)

### Priority Score formula

```
Priority Score = (SEO Impact × 0.4) + (Business Impact × 0.4) + ((10 − Fix Effort) × 0.2)
```

### Priority bands

| Score | Band | Timeline |
|---|---|---|
| 8.0–10.0 | Critical | Fix this week |
| 6.0–7.9 | High | Fix within 2 weeks |
| 4.0–5.9 | Medium | Fix this month |
| 2.0–3.9 | Low | Fix this quarter |
| 0.0–1.9 | Informational | Awareness only |

### Quick wins

A Quick Win is any issue where Priority Score ≥ 5.0 AND Fix Effort ≤ 3. Flag these separately — they pay back fastest.

### Scale adjustment

For sites with over 10,000 crawled URLs: any issue affecting less than 1% of pages gets SEO Impact reduced by 2 (minimum 1).

### Site health score

Calculate a health score per category (0–100) and a weighted overall score.

Per category: Start at 100. Deduct: Critical issue = −15 (scaled by % affected URLs, min 5). High = −8. Medium = −4. Low = −1. Clamp at 0.

Overall weighted score:

| Category | Weight |
|---|---|
| Crawlability & Accessibility | 20% |
| Indexability & Index Management | 20% |
| On-Page SEO Elements | 15% |
| Site Architecture & Internal Linking | 12% |
| Performance & Core Web Vitals | 12% |
| Mobile & Rendering | 5% |
| Structured Data & Schema | 5% |
| Security & Protocol | 5% |
| International SEO | 3% |
| AI & Future Readiness | 3% |

Adjust weights if relevant: bump International SEO to 10% for multilingual sites; bump Structured Data to 8% for ecommerce.

Score interpretation: 90–100 = Excellent. 75–89 = Good. 60–74 = Needs work. 40–59 = Poor. 0–39 = Critical.

---

## Phase 6: Write the brief (Markdown)

Structure exactly as follows. Plain English throughout. No acronyms without explanation. Write for an intelligent business owner, not a technical SEO.

```
# Technical SEO Brief: [Domain]
Crawl date: [date] | URLs crawled: [number] | Generated by SF Audit Brief
[If free licence cap hit: ⚠️ Crawl capped at 500 URLs — issues beyond this scope will not appear]
[If GSC/GA4 filter data used: ✓ GA4/GSC filter data used in impact scoring]

## Overall health score: [X]/100
| Category | Score | Issues | Critical |
[one row per category with non-zero issues]

## Executive summary
[Three sentences: overall health, single most important priority, one genuine positive.
No padding. If the site has serious problems, say so.]

## Critical issues (Priority Score 8+)
[For each:]
**[Issue name]**
- What it is: [one sentence, plain English]
- Why it matters: [commercial consequence, not SEO jargon]
- Affected URLs: [number] — [1–3 example URLs]
- Priority score: [X] (SEO Impact [X] / Business Impact [X] / Fix Effort [X])
- Fix: [what to tell the developer, one sentence]

## High priority issues (Priority Score 6–7.9)
[Same format]

## Quick wins (Priority Score ≥ 5, Fix Effort ≤ 3)
[Same format — standalone sprint-ready list]

## Medium priority (Priority Score 4–5.9)
[Same format, briefer]

## Watch list (Priority Score 2–3.9)
[Bullet list only: issue name, affected URL count, one sentence description]

## What's in good shape
[Two or three specific things working well, with data. Not generic praise.]

## Developer tickets
[Top 3 critical issues only:]

**Ticket: [Short imperative title]**
- What: [one sentence technical task]
- Where: [CMS, template, server config — as specific as the data allows]
- Why it matters: [SEO consequence in developer terms]
- Acceptance criteria: [testable condition — how they know it's fixed]

## Changes since last crawl
[Only if Auto Compare data available. List net-new issues with URL counts and likely cause.
Omit entirely if no previous crawl exists.]

## GSC and GA4 integration
[Only include if integrations were NOT connected:]
GSC and GA4 data wasn't present in this crawl. Connecting these in SF before the next crawl
(Configuration → API Access) unlocks additional prioritisation signals: the MCP can identify
which affected pages have real organic traffic, which indexable pages Google hasn't indexed,
and where Google is overriding your declared canonicals. One-off setup — improves every audit
from that point forward.
```

---

## Phase 7: Build the XLSX action plan

Read the `xlsx` skill before building this. The workbook has four sheets:

**Sheet 1: Executive Dashboard**
- Health score summary (category, score, issue count, critical count)
- Overall score with interpretation label
- Top 3 critical issues (name, priority score, affected URL count)
- Top 5 quick wins (name, priority score, fix effort)

**Sheet 2: All Issues**
Columns: Issue ID | Category | Issue | SEO Impact | Business Impact | Fix Effort | Priority Score | Band | Affected URLs | Example URLs | Fix Instructions | Platform Notes

Sort by Priority Score descending.

**Sheet 3: Quick Wins**
Issues where Priority Score ≥ 5.0 AND Fix Effort ≤ 3.
Add "Sprint Ready" column: Yes if Fix Effort ≤ 2, No if 3.

**Sheet 4: Action Plan**
- This week: Critical band
- Weeks 2–3: High band
- This month: Medium band
- This quarter: Low band

For each: issue, fix instruction, owner (Developer / Content / SEO / CMS admin — infer from fix type), estimated effort (Hours / Days / Sprint).

---

## Edge case handling

**SF GUI open during export:** Tell the user: *"The SF app is open and its database is locked. Close SF completely — not just minimise — then I'll re-run the export."*

**Crawl hits 500 URL free licence cap:** Note in brief header. Reduce confidence on "site-wide" findings.

**Zero issues found:** *"The issues overview came back clean. Either the site is in excellent shape, or the crawl scope was too narrow. For a large site, a full licensed crawl is worth running."*

**GA4/GSC filters return empty:** Two possible causes. (1) The integrations weren't connected before this crawl — include the integration setup note in the brief and proceed with crawl data only. (2) More commonly: SF's API connections are session-state and don't auto-reconnect when SF launches. Tell the user: *"GA4/GSC connections need to be active in your current SF session before crawling. Open SF → Configuration → API Access → confirm both show green. If not, re-authenticate, then re-run the crawl."* This is a manual step — the MCP cannot establish these connections.

**Shopify or bot-protected sites returning fewer URLs than expected:** The MCP does not respect SF's UI speed settings. Default crawl speed will get throttled on Shopify and Cloudflare-protected sites. The fix is a saved `.seospiderconfig` file — see the Phase 2 workaround instructions. Do not just tell the user to change the UI settings. It won't work.

**Modal dialog blocking tool calls:** *"Check whether SF has any open dialogs — those block external tool calls. Close them and try again."*

**Context window on large crawls:** Focus on overview reports. Offer targeted section exports on request.

---

## What this skill does not replace

Scoring is based on crawl data and filter signals. If an issue scores Medium but the SEO reviewing it knows it's actually business-critical for reasons not visible in the data, override it. This skill removes the grunt work of audit production. It does not replace the SEO's judgement about what matters most to this specific client.
