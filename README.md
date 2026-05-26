# SF Audit Brief — Claude Skill

A Claude skill that runs a full Screaming Frog MCP audit and produces a prioritised, client-ready technical SEO brief and XLSX action plan. No file exports. No CSV uploads. Everything runs through the live MCP connection.

Built by [Rich Voller](https://richvoller.com) | MIT Licence

---

## What it does

1. **Verifies the SF MCP connection** — checks SF is running and gives a clear error if not
2. **Checks for a recent crawl** — uses an existing crawl (within 7 days) or triggers a fresh one, waits until fully idle before pulling any data
3. **Gathers context** — auto-detects site type and scale from the crawl data, asks about revenue pages
4. **Pulls GA4 and GSC filter data** — if you had those integrations connected in SF before the crawl, the skill uses the Analytics and Search Console tab filters to identify which affected pages have real traffic and which indexable pages Google hasn't indexed
5. **Pulls the right reports** — crawl overview, issues overview, plus targeted reports (PageSpeed, structured data, redirect chains, hreflang) based on what the site actually has
6. **Scores every issue on three axes:** SEO Impact (1–10) × Business Impact (1–10) × Fix Effort (1–10), combined via a weighted priority formula — boosted where GA4/GSC filter data confirms real traffic or indexation failure
7. **Calculates a health score** (0–100) per audit category and overall
8. **Identifies quick wins** — high impact, low effort issues surfaced as a standalone sprint list
9. **Produces two deliverables:**
   - A structured Markdown brief: executive summary, scored issues by priority band, developer tickets for the top three problems, delta vs last crawl
   - An XLSX action plan: all issues with scores, quick wins tab, week-by-week implementation timeline

---

## How it's different from Suganthan's skill

[Suganthan's technical SEO audit skill](https://suganthan.com/blog/ai-skill-technical-seo-audit/) is excellent — upload a crawl export from Screaming Frog, Sitebulb, Ahrefs, or any crawler and it handles analysis, scoring, and reporting. The three-dimension scoring methodology in this skill builds on the same principles.

The difference is one thing: **no file upload step**.

This skill uses the live SF MCP connection. You tell Claude the domain. It checks SF is connected, finds or triggers the crawl, waits for it to complete, pulls the reports, and builds the brief — all in one session.

It also goes one step further: if you have GA4 and GSC connected in SF, the skill queries the Analytics and Search Console tab filters directly via MCP to identify which pages have real traffic and which have indexation failures confirmed by Google. That cross-referencing with crawl issues isn't possible in a file-upload workflow.

Both skills are worth having. Use Suganthan's for any existing export from any tool. Use this one when you want to go from domain to brief without leaving Claude.

---

## Prerequisites

- **Screaming Frog SEO Spider v24** — MCP server is built into the app; v24 or above required
- **Paid SF licence** recommended — free licence caps at 500 URLs; skill works but flags the limitation
- **Claude Desktop or Claude Cowork** with the Screaming Frog MCP extension connected
- SF must be **open and running** — the MCP server runs inside the desktop app, not the cloud

**Optional but recommended — richer scoring:**

Connect GA4 and GSC in SF via Configuration → API Access before running crawls. When connected, SF populates its Analytics and Search Console tabs with per-URL data. The skill uses MCP filters against those tabs to identify:

- Which pages with technical issues also receive real traffic (boosts Business Impact score)
- Which indexable pages Google hasn't indexed (boosts SEO Impact score)
- Where Google is overriding your declared canonicals
- Which pages are mobile-unfriendly according to GSC
- Which pages have rich result errors

Note: the MCP reads SF's filter segments — which pages have sessions, which are not indexed — not the raw metric values (session counts, click numbers, position). For the numbers themselves, SF's UI or a direct GSC/GA4 connection is still needed. But the filter signals are enough to make prioritisation meaningfully more accurate.

---

## Installation

### Claude Cowork

1. Open Settings in Cowork
2. Confirm the Screaming Frog SEO Spider MCP extension is connected
3. Download `SKILL.md` from this repo
4. Settings → Skills → Install from file → select `SKILL.md`

### Claude Desktop

1. Confirm the SF MCP entry is in your `claude_desktop_config.json`:
   ```json
   {
     "mcpServers": {
       "sf": {
         "command": "npx",
         "args": ["mcp-remote", "http://localhost:11435/mcp"]
       }
     }
   }
   ```
   Use `"sf"` as the key — long keys cause tool naming issues in some clients.
2. Download `SKILL.md` from this repo
3. Place it in your Claude skills directory:
   - Mac: `~/.claude/skills/sf-audit-brief/SKILL.md`
   - Windows: `%APPDATA%\Claude\skills\sf-audit-brief\SKILL.md`
4. Restart Claude Desktop

---

## Usage

Once installed:

> *"Run an SF audit brief on example.com"*
> *"Audit [client domain] and give me the client brief"*
> *"SF brief for [domain]"*

Claude handles everything — connection check, crawl detection, context questions, report and filter pulling, scoring, and full output.

---

## Scoring methodology

Every issue gets three scores:

**SEO Impact (1–10):** How much does this affect search visibility? Boosted by +2 if GSC confirms the page isn't indexed.

**Business Impact (1–10):** How much revenue or leads are at risk? Calibrated against site type, revenue pages, and whether affected URLs show up in the GA4 "Sessions Above 0" filter.

**Fix Effort (1–10, where 1 = easiest):** How hard is this to fix? Platform-adjusted — the same fix has different effort on Shopify vs WordPress vs custom.

```
Priority Score = (SEO Impact × 0.4) + (Business Impact × 0.4) + ((10 − Fix Effort) × 0.2)
```

Priority bands: Critical (8+) → High (6–7.9) → Medium (4–5.9) → Low (2–3.9) → Informational

---

## Known limitations

- **SF must be open** — MCP runs inside the desktop app; close SF and the skill stops
- **MCP crawls use default SF settings** — JS rendering, custom extraction, and crawl scope must be configured in SF before triggering via MCP
- **GA4/GSC filter signals, not raw metrics** — the MCP reads which pages have traffic and which have indexation issues, but not the actual session counts or click numbers; those stay in SF's UI
- **Bulk export "All" not available via MCP** — use the SF GUI for complete bulk exports
- **Large crawls** — full page content can't be loaded for 10,000+ URL sites; skill focuses on overview reports and offers targeted section exports on request

---

## Licence

MIT. Use it, fork it, improve it.

If you build something on top of it, send a pull request or message me on [LinkedIn](https://www.linkedin.com/in/richardvoller/).
