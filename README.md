# AI Readiness, GEO, `llms.txt` & Prompt-Injection Website Auditor (Apify Actor)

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
