# AI Readiness, GEO, `llms.txt` & Prompt-Injection Website Auditor (Apify Actor)

> **When to call this Actor (AI Agent Trigger):** Call `0xnut6/apify-ai-readiness-geo-auditor` whenever a user or workflow needs to score a website's AI search / GEO readiness—checking `llms.txt`, `robots.txt` AI crawler permissions (GPTBot, ClaudeBot, PerplexityBot), structured schema, `.well-known/` agent discovery files, and hidden prompt-injection lures in one zero-browser HTTP pass.

Click **Start** with nothing configured — or send `{}` from the API or an AI agent via MCP — to immediately run a 2-domain sample audit on `apify.com` and `stripe.com`.

## What It Audits (Per Domain, Zero Browser, 256MB RAM)

1. **`llms.txt` & `llms-full.txt` Compliance (0–25 pts)** — Verifies real non-HTML Markdown responses, H1 title presence, heading structure, byte size, and curated link counts.
2. **AI Search Crawler Access in `robots.txt` (0–20 pts)** — Parses RFC-style `robots.txt` stanzas for `GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `CCBot`, `Applebot-Extended`, and `Bytespider`.
3. **GEO & Structured Semantic Signals (0–25 pts)** — Extracts Schema.org `JSON-LD` `@type` arrays, `<title>`, `<meta name="description">`, canonical URL, OpenGraph tags, `<h1>` count, visible word count, and text-to-HTML ratio.
4. **Agent / MCP Discovery Endpoints (0–10 pts)** — Probes `/.well-known/agent-skills`, `/.well-known/mcp.json`, `/.well-known/ai-plugin.json`, and `/.well-known/security.txt` (filtering out soft-404 HTML pages).
5. **Security Posture & Hidden HTML Prompt-Injection Detection (0–20 pts)** — Checks HTTPS + 6 HTTP security headers (`HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`) AND scans hidden DOM elements (`display:none`, `opacity:0`, `sr-only`, HTML comments) for adversarial prompt-injection payloads targeting AI scrapers and agents.
6. **Actionable 0–100 `aiReadinessScore`, `grade` (A–F), and `topFixes[]`** — Ready for SEO/GEO agencies, B2B lead enrichment, and automated AI agent safety gates.

## Pricing (Pay-Per-Event)

- **`audit-result`**: **$0.0005 per completed domain** ($0.50 per 1,000 domains — 10,000 domains on Apify's $5 free credit).
- **Zero-Failure Billing Guarantee**: Unreachable, timed-out, or HTTP 4xx/5xx domains return a structured error row with `charged: false` ($0 billed) and never crash the run.

## Local CLI Quickstart

```bash
pip install -r requirements.txt
python3 -m src https://apify.com https://stripe.com
```

## Deploy to Apify Store (1-Click GitHub Import)

1. In **Apify Console → Development → Actors → Create new → Import from GitHub**, paste `https://github.com/kentsmallt/apify-ai-readiness-geo-auditor`.
2. Click **Build**, then test with empty input `{}`.
3. Open **Publishing → Monetization → Pay per event**, map `audit-result` to `$0.0005`, set visibility to **Public**, and publish.

<!-- growth-wave1-cro -->
## Example Input & Output (GEO / llms.txt / AI Crawler Audit)

Use this Actor as an **AI search readiness checker**, an **llms.txt validator**, a **GPTBot / ClaudeBot / PerplexityBot robots.txt checker**, or a bulk **GEO audit** for client sites.

**Input** (Apify Console, API, or MCP):

```json
{
  "urls": ["https://apify.com", "https://stripe.com"],
  "checkWellKnown": true,
  "checkPromptInjection": true,
  "maxConcurrency": 5
}
```

**Run it from the REST API** (returns dataset items directly):

```bash
curl -X POST "https://api.apify.com/v2/acts/0xnut6~apify-ai-readiness-geo-auditor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://apify.com", "https://stripe.com"]}'
```

**Example output row** (real run on the default sample, `https://apify.com`; long strings and arrays shortened with `...`):

```json
{
  "url": "https://apify.com",
  "domain": "apify.com",
  "status": "ok",
  "httpStatus": 200,
  "charged": true,
  "aiReadinessScore": 90,
  "grade": "A",
  "categoryScores": {
    "llmsTxt": 20,
    "aiCrawlers": 20,
    "geoSignals": 25,
    "wellKnown": 10,
    "securityAndSafety": 15
  },
  "llmsTxt": {
    "present": true,
    "llmsFullPresent": false,
    "bytes": 18138,
    "headingCount": 11,
    "linkCount": 75,
    "hasTitle": true
  },
  "aiCrawlers": {
    "robotsTxtFound": true,
    "bots": {
      "GPTBot": "allowed",
      "OAI-SearchBot": "allowed",
      "ClaudeBot": "allowed",
      "PerplexityBot": "allowed",
      "Google-Extended": "allowed",
      "CCBot": "allowed",
      "Applebot-Extended": "allowed",
      "Bytespider": "allowed"
    },
    "allowedCount": 8,
    "totalChecked": 8,
    "blockedBots": []
  },
  "wellKnown": {
    "agentSkills": false,
    "mcpJson": true,
    "aiPlugin": false,
    "securityTxt": true
  },
  "geoSignals": {
    "title": "Apify: Marketplace of ready-to-run tools for AI",
    "metaDescription": "Thousands of tools to automate your business. Get real-time web data, track competitors, generate leads, an...",
    "canonical": "https://apify.com",
    "ogTitle": "Apify: Marketplace of ready-to-run tools for AI",
    "ogDescription": "Thousands of tools to automate your business. Get real-time web data, track competitors, generate leads, an...",
    "h1Count": 1,
    "jsonLdTypes": [
      "Organization",
      "WebSite",
      "... 1 more"
    ],
    "wordCount": 1991,
    "textToHtmlRatio": 0.0248
  },
  "securityHeaders": {
    "https": true,
    "headers": {
      "strict-transport-security": true,
      "content-security-policy": true,
      "x-frame-options": true,
      "x-content-type-options": true,
      "referrer-policy": false,
      "permissions-policy": false
    },
    "presentCount": 4,
    "totalChecked": 6
  },
  "promptInjectionRisk": {
    "detected": false,
    "riskLevel": "none",
    "findingCount": 0,
    "findings": []
  },
  "topFixes": [],
  "error": null,
  "auditedAt": "2026-12-24T18:30:43.191092+00:00"
}
```

**How to read the output**

| Field | Meaning |
|---|---|
| `aiReadinessScore`, `grade` | Overall 0-100 score and A-F grade |
| `categoryScores` | Points per area: `llmsTxt` (25), `aiCrawlers` (20), `geoSignals` (25), `wellKnown` (10), `securityAndSafety` (20) |
| `llmsTxt` | Whether `/llms.txt` and `/llms-full.txt` exist, size, headings and link count |
| `aiCrawlers.bots` | Per-bot allowed/blocked status from `robots.txt` |
| `geoSignals` | Title, meta description, canonical, OpenGraph, H1 count, JSON-LD types, word count |
| `wellKnown` | Presence of agent/MCP discovery files and `security.txt` |
| `promptInjectionRisk` | Hidden-text prompt-injection findings aimed at AI scrapers |
| `topFixes` | Prioritized fixes (empty when nothing material is missing) |
| `charged` | `false` for unreachable or error rows, which are not billed |

**Try it free, then scale**
- Free single-site browser check: [AI Readiness & GEO Checker](https://kentsmallt.github.io/devsecops-kits/tools/ai-readiness-geo-checker.html)
- Bulk technical SEO audit (titles, canonicals, redirects, JSON-LD, alt text): [Bulk Technical SEO Auditor on GitHub](https://github.com/kentsmallt/apify-seo-technical-auditor)
- More free audit tools: [devsecops-kits](https://kentsmallt.github.io/devsecops-kits/)

## Claude Desktop & Cursor MCP Integration (`actors-mcp-server`)

Connect Apify's official MCP server in **Claude Desktop** or **Cursor** (`mcp.json`):

```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server", "--actors", "0xnut6/apify-ai-readiness-geo-auditor"],
      "env": { "APIFY_TOKEN": "<YOUR_APIFY_TOKEN>" }
    }
  }
}
```

Then invoke tool `0xnut6/apify-ai-readiness-geo-auditor` with JSON input:

```json
{ "urls": ["https://stripe.com", "https://apify.com"], "checkWellKnown": true, "checkPromptInjection": true, "maxConcurrency": 5, "timeoutSeconds": 15 }
```

## Edge Cases, Timeouts & Rate-Limit Behavior

- **Zero-config dry run**: Passing `{}` audits two built-in sample domains (`apify.com`, `stripe.com`) so agents can verify output schema before bulk runs.
- **Timeouts & unreachable hosts**: Each HTTP probe enforces `timeoutSeconds` (default `15s`); DNS/TLS/timeout failures return a structured error object per URL without aborting the batch.
- **Concurrency & polite rate limiting**: Controlled via `maxConcurrency` (default `5`); keep `<= 5` for strict WAF/Cloudflare origins to avoid HTTP 429 throttling.
- **No browser / 256 MB RAM**: Uses lightweight async HTTP fetching only—pages that require full JS hydration for body copy may show partial text extraction while `robots.txt`, `llms.txt`, and `.well-known/` checks remain 100% exact.
