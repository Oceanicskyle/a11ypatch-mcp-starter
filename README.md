# A11yPatch Zero-Browser MCP Servers & Quickstart Configs

Production **Model Context Protocol (MCP)** servers & Apify Actors built for AI agents (**Claude Desktop, Cursor, Windsurf, n8n, LangGraph**) — **100% zero-browser** (pure HTTP/JSON + native DNS), sub-second cold start, pay-per-event pricing, and verified in the **Official MCP Registry** (`com.a11ypatch.scan/*`).

---

## Included Remote MCP Servers

| Server | Official MCP Registry ID | Apify Store & Standby MCP | Best For | Starting Price |
| :--- | :--- | :--- | :--- | :--- |
| **Email Deliverability & Domain Security Verifier** | `com.a11ypatch.scan/email-deliverability-verifier` | [Apify Store](https://apify.com/oceanic_sky/email-deliverability-verifier) · [Public Example](https://apify.com/oceanic_sky/email-deliverability-verifier/examples/email-deliverability-verifier-task) | Bulk cold-email MX, RFC 7208 SPF, RFC 7489 DMARC, DKIM, MTA-STS, BIMI & 500+ disposable domain checks | \$1.50 / 1,000 emails |
| **Shopify Store Deep Intel** | `com.a11ypatch.scan/shopify-store-intel` | [Apify Store](https://apify.com/oceanic_sky/shopify-store-intel) · [Public Example](https://apify.com/oceanic_sky/shopify-store-intel/examples/shopify-store-intel-task) | Detect 78+ Shopify apps/pixels, OS 2.0 theme stack, pricing/discount/stockout stats, and `% images missing alt-text` via public JSON | \$20 / 1,000 stores |
| **Agency Website Lead & WCAG 2.2 / EU EAA Enricher** | `com.a11ypatch.scan/agency-lead-wcag-enricher` | [Apify Store](https://apify.com/oceanic_sky/agency-lead-wcag-enricher) · [Public Example](https://apify.com/oceanic_sky/agency-lead-wcag-enricher/examples/agency-lead-wcag-enricher-task) | Agency prospecting: public emails, tech stack, WCAG 2.2 AA & EU EAA defects, overlay widget detection (accessiBe / UserWay / AudioEye / EqualWeb) & pitch signals | \$15 / 1,000 websites |

> **Free single-store Shopify WCAG 2.2 & EU EAA scanner (no login required):** [https://scan.a11ypatch.com](https://scan.a11ypatch.com) · [38-Store Benchmark Study](https://scan.a11ypatch.com/study) · [Shopify App Store (Free Tier)](https://apps.shopify.com/a11ypatch)

---

## Quickstart: Connect to Claude Desktop / Cursor / VS Code

Get a free Apify API token (`$5/mo` free usage included on the Apify Free tier) at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations), then add any of the Streamable HTTP MCP endpoints below to your `mcp.json`:

```json
{
  "mcpServers": {
    "a11ypatch-email-verifier": {
      "url": "https://oceanic-sky--email-deliverability-verifier.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "a11ypatch-shopify-intel": {
      "url": "https://oceanic-sky--shopify-store-intel.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "a11ypatch-wcag-enricher": {
      "url": "https://oceanic-sky--agency-lead-wcag-enricher.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Example Prompts in Claude / Cursor
- *"Verify these 25 cold outreach emails and flag any missing DMARC/SPF or Null MX domains."*
- *"Analyze `allbirds.com` on Shopify: what apps and theme do they run, and what percentage of product images are missing alt text?"*
- *"Audit these 10 agency prospect websites for WCAG 2.2 AA defects, accessibility overlay widgets, and rank them by remediation opportunity."*

---

## Why Zero-Browser?
- **No Puppeteer / Playwright bloat**: Runs at 256MB–512MB RAM with zero proxy fees and high reliability.
- **Public-only & compliant**: Uses standard DNS lookups (`MX/TXT`), public storefront HTML, and public Shopify Storefront JSON (`/products.json`, `/collections.json`, `/meta.json`). Respects `robots.txt` with built-in SSRF & budget guards.
- **Technical notice**: Automated WCAG/EAA diagnostics assist with technical remediation and do not constitute legal advice.

---

## Links & Tutorials
- Official MCP Registry search: `https://registry.modelcontextprotocol.io/v0/servers?search=com.a11ypatch.scan`
- Apify Creator Profile: [https://apify.com/oceanic_sky](https://apify.com/oceanic_sky)
- Engineering Walkthroughs on Dev.to: [https://dev.to/cyruswu_a11ypatch](https://dev.to/cyruswu_a11ypatch)
- Support: `support@a11ypatch.com`
