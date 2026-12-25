# SEO, GEO & AEO Audit Tool — AI Search & llms.txt Crawler Checker ($0.50 / 1K)

Audit any website's **Generative Engine Optimization (GEO)** and AI-agent readiness at **$0.0005 per domain ($0.50 per 1,000 sites)** — checking `/llms.txt`, `/llms-full.txt`, `robots.txt` rules for GPTBot / ClaudeBot / PerplexityBot, `.well-known` AI manifests, structured schema, security headers, and hidden prompt-injection risks.

Replace $99–$199/month AI-SEO visibility SaaS platforms with a deterministic, zero-browser API that costs up to **250× less** and charges **$0.00 on unreachable or HTTP 4xx/5xx sites**.

---

## For AI Agents & MCP Clients

- **Hosted MCP Endpoint (Claude, Cursor, Windsurf, LangChain, n8n):**
  ```text
  https://mcp.apify.com?tools=0xnut6/apify-ai-readiness-geo-auditor
  ```
- **Apify Store Page:** [apify.com/0xnut6/apify-ai-readiness-geo-auditor](https://apify.com/0xnut6/apify-ai-readiness-geo-auditor)
- **Pay-Per-Event Pricing:** **$0.0005 / `audit-result` ($0.50 / 1,000 domains)** (Apify's $5/mo free tier covers 5,000–10,000 calls at $0 out of pocket; $0 charged on failed inputs).
- **1-Click Free n8n Workflow Template:** [kentsmallt.github.io/apify-n8n-templates](https://kentsmallt.github.io/apify-n8n-templates/) (`04-ai-readiness-geo-auditor-n8n.json`).
- **Quick JSON Input Example:**
  ```json
  {
  "urls": ["https://marginlumen.com", "https://example.com"]
}
  ```

---


## What the 0–100 AI-Readiness Score Measures

- **`llmsTxt` Presence & Structure:** Checks `/llms.txt` and `/llms-full.txt`, byte size, heading count, and link count so AI assistants can index your canonical docs cleanly.
- **`aiCrawlers` Policy Audit:** Parses `robots.txt` across major AI bots (**GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended, CCBot, Applebot-Extended**) and reports exact `allowedCount`, `totalChecked`, and `blockedBots`.
- **`wellKnown` Agent Discovery:** Probes `/.well-known/mcp.json`, `/.well-known/ai-plugin.json`, `/.well-known/agent-skills`, and `/.well-known/security.txt`.
- **`geoSignals` & `securityHeaders`:** Checks title/H1/meta clarity, JSON-LD structured data, canonical tags, HSTS, CSP, and X-Content-Type-Options.
- **`promptInjectionRisk` & `topFixes`:** Scans visible and hidden DOM text for prompt-injection patterns and returns prioritized, copy-pasteable remediation actions.

---

## Input Configuration

Pass `urls`, `checkWellKnown` (default `true`), `checkPromptInjection` (default `true`), `maxConcurrency` (default `5`), and `timeoutSeconds` (default `12`):

```json
{
  "urls": [
    "https://signoz.io",
    "https://docs.stripe.com"
  ],
  "checkWellKnown": true,
  "checkPromptInjection": true,
  "maxConcurrency": 5,
  "timeoutSeconds": 12
}
```

---

## Real Output Examples (JSON & CSV)

### JSON Dataset Item (Exact Schema)

```json
{
  "url": "https://signoz.io/",
  "domain": "signoz.io",
  "status": "ok",
  "httpStatus": 200,
  "charged": true,
  "aiReadinessScore": 84,
  "grade": "B+",
  "categoryScores": {
    "llmsTxt": 25,
    "aiCrawlers": 20,
    "wellKnown": 10,
    "geoSignals": 19,
    "securityHeaders": 10
  },
  "llmsTxt": {
    "present": true,
    "llmsFullPresent": false,
    "bytes": 4820,
    "headingCount": 9,
    "linkCount": 34
  },
  "aiCrawlers": {
    "robotsTxtFound": true,
    "allowedCount": 7,
    "totalChecked": 7,
    "blockedBots": []
  },
  "wellKnown": {
    "mcpJson": false,
    "aiPlugin": false,
    "agentSkills": false,
    "securityTxt": true
  },
  "geoSignals": {
    "hasTitle": true,
    "title": "SigNoz | Open Source Observability & APM",
    "h1": "OpenTelemetry-Native Observability",
    "jsonLdCount": 2
  },
  "securityHeaders": {
    "hsts": true,
    "csp": true,
    "xContentTypeOptions": true
  },
  "promptInjectionRisk": {
    "flagged": false,
    "matches": []
  },
  "topFixes": [
    "Publish /llms-full.txt for deep RAG ingestion",
    "Add /.well-known/mcp.json if you expose an MCP server"
  ],
  "error": null,
  "auditedAt": "2026-12-25T03:30:00+00:00"
}
```

### CSV Export Preview

```csv
domain,status,charged,aiReadinessScore,grade,llmsTxt/present,aiCrawlers/allowedCount,aiCrawlers/totalChecked,promptInjectionRisk/flagged,topFixes/0
signoz.io,ok,true,84,B+,true,7,7,false,"Publish /llms-full.txt for deep RAG ingestion"
```

---

## Cost Comparison: 1,000 GEO & AI-Readiness Audits

| Solution | Pricing Model | Cost per 1,000 Domains | Monthly Minimum | Notes |
| :--- | :--- | ---: | ---: | :--- |
| **This Actor (Apify Free Tier)** | Pay-Per-Event (`audit-result`) | **$0.50** | **$0 / mo** | $5 free monthly credit covers **10,000 domains/mo** |
| **This Actor (Bronze / Silver / Gold)** | Tiered Pay-Per-Event | **$0.45 / $0.40 / $0.35** | **$0 / mo** | Automatic volume discount on paid Apify plans |
| AI Visibility / GEO SaaS Platforms | Monthly subscription | **$99.00 – $199.00** | **$99 – $199 / mo** | Up to **250× higher** entry floor for SEO agencies |
| Custom Headless SEO Crawlers | $0.25 start + $0.03/site | **$30.25** | Variable | Slow Chromium startup + proxy overhead |

---

## Use With AI Agents (Apify MCP) & n8n

### Claude Desktop / Cursor / Windsurf (Apify Hosted MCP)

```json
{
  "mcpServers": {
    "apify-ai-readiness-geo-auditor": {
      "url": "https://mcp.apify.com?tools=0xnut6/apify-ai-readiness-geo-auditor",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

### n8n Agency Prospecting Audit Workflow

1. **Google Sheets / Airtable Trigger:** Read a list of 500 agency prospect domains.
2. **HTTP Request Node:** `POST https://api.apify.com/v2/acts/0xnut6~apify-ai-readiness-geo-auditor/run-sync-get-dataset-items` with `Authorization: Bearer {{ $env.APIFY_TOKEN }}` and body `{ "urls": {{ $json.domains }} }`.
3. **Personalize Outreach:** Filter prospects with `aiReadinessScore < 60` or `llmsTxt.present === false` and auto-insert `topFixes[0]` into your agency audit pitch.

---

## Buyer FAQ

1. **Why does `llms.txt` and AI-crawler access matter in 2026?**
   ChatGPT Search, Perplexity, and Claude pull live citations from sites that allow AI crawlers in `robots.txt` and expose clean markdown indexes at `/llms.txt`. Blocking `OAI-SearchBot` or `PerplexityBot` silently removes your brand from AI answers.
2. **Does this Actor require proxies or a headless browser?**
   No. It runs pure async HTTP/2 requests in 256 MB RAM with built-in SSRF protection.
3. **What if a domain returns HTTP 403, 404, or times out?**
   You receive a structured row with `"status": "http_error"` or `"error"` and `"charged": false` ($0 cost).
4. **How fast can I audit 1,000 client or competitor domains?**
   With `maxConcurrency` up to 20, a 1,000-domain batch finishes in minutes for $0.50 total.
5. **Can I export audit scorecards for clients?**
   Yes — export directly to **CSV, Excel (.xlsx), or JSON** from Apify, or generate automated reports via n8n and MCP.

---

## Related Zero-Browser Actors by 0xnut6

Pair this Actor with the rest of our Pay-Per-Event data & security stack (all 256 MB RAM, zero proxies required, $0 on failures):

| Actor | Free-Tier Rate | Best For |
| :--- | ---: | :--- |
| [Bulk Email MX, SPF & DMARC Verifier](https://apify.com/0xnut6/apify-email-mx-verifier) | **$0.50 / 1,000** | DNS-layer syntax, MX, SPF/DMARC, disposable & typo verification |
| [Shopify Store Pricing & App Stack Intel](https://apify.com/0xnut6/apify-shopify-store-intel) | **$1.00 / 1,000** | Catalog pricing stats, discount depth, stockout ratio & installed apps |
| [Website Tech Stack & Contact Extractor](https://apify.com/0xnut6/apify-website-tech-contact-extractor) | **$1.00 / 1,000** | 21+ tech fingerprints, commercial links, socials & public contact emails |
| [MCP Config Security Auditor](https://apify.com/0xnut6/apify-mcp-security-auditor) | **$1.00 / 1,000** | Static security & prompt-injection scanner for mcp.json and AI tool configs |

Want offline AI DevSecOps checklists and audit templates? Browse our full toolkit library at [nutty230.gumroad.com](https://nutty230.gumroad.com/).

---

## Need Done-For-You 24h Delivery?

Want a human-verified AI-search audit or ready-to-merge fix PR? Book **[$149 AEO / GEO AI-Search Visibility Audit (24h)](https://marginlumen.com/services/#aeo-geo)** or **[$499 24h Technical Fix PR](https://marginlumen.com/services/#aeo-geo)** (writes your `llms.txt`, fixes `robots.txt` AI crawler rules, and adds JSON-LD). Also available: **[$79 n8n Automation Setup (24h)](https://marginlumen.com/services/#n8n)**.

---

## Built by Kent (@0xnut6) — Official Links & Trust Verification

- **Flagship AI-Agent & Merchant Platform:** [marginlumen.com](https://marginlumen.com/) · [Fixed-Price Services ($79/$99/$149)](https://marginlumen.com/services/) ([llms.txt](https://marginlumen.com/llms.txt) · [agent.json](https://marginlumen.com/.well-known/agent.json) · [openapi.json](https://marginlumen.com/openapi.json))
- **All 5 Public Apify Actors:** [apify.com/0xnut6](https://apify.com/0xnut6) · **Free n8n Templates:** [kentsmallt.github.io/apify-n8n-templates](https://kentsmallt.github.io/apify-n8n-templates/)
- **Related One-Time Pro Kits on Gumroad:** [AI DevSecOps Pro Bundle ($79)](https://nutty230.gumroad.com/l/ai-devsecops-pro-bundle) · [All kits at nutty230.gumroad.com](https://nutty230.gumroad.com/)
- **Verify Builder Identity:** [GitHub `kentsmallt`](https://github.com/kentsmallt) · [X `@0xnut6`](https://x.com/0xnut6) (Ex-Acer mobile firmware R&D engineer)
