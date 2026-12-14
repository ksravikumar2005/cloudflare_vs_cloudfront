# Enterprise CDN Factual Comparison: AWS CloudFront Stack vs. Cloudflare

A zero-dependency, single-file interactive HTML reference report presenting **factual, cited pricing, architectural, operational, and security data** for **CIOs, CTOs, CFOs, and CISOs** evaluating an **AWS CloudFront companion stack** against **Cloudflare** at enterprise scale (millions of users/hour).

This tool **does not score or pick a vendor**; it provides transparent published rate cards, user-selectable private pricing sliders, component parity mappings, and primary vendor documentation links so leadership teams can reach their own decision.

## Key Capabilities

1. **Public Rate Card Baseline + Interactive Private Pricing Sliders**
   - Defaults to **0% (Published Public Pricing)** using official AWS tiered rate cards and published Cloudflare metered add-on rates.
   - Explicitly separates **published public rates** from **Cloudflare Enterprise custom contracts** (Cloudflare does not publish an Enterprise list rate card; users can leave the quote at `$0` to compare published/AWS-egress components or enter their vendor RFP quote).
   - Provides user-selectable **AWS Private Pricing Slider (`0%–75%`)** (including quick presets for the **1-Year Security Savings Bundle 30% + 10% WAF credit** and NDA **Private Pricing Agreements**) and **Cloudflare Private Pricing Slider (`0%–50%`)**.

2. **Apples-to-Apples AWS Component Stack Parity**
   - Because **Amazon CloudFront** alone is a CDN delivery layer, the comparison includes toggleable companion AWS services required for parity with Cloudflare's bundled platform:
     - **Amazon CloudFront** (DTO tiers, HTTPS requests, `$0.00/GB` AWS origin fetch)
     - **CloudFront Origin Shield**
     - **AWS WAF** (Web ACLs, Rules, `$0.60/M` requests, plus note on Feb 1, 2027 simplified WAF pricing)
     - **AWS WAF Bot Control** (Common `$1/M` & Targeted `$10/M`, billed separately from Shield Advanced)
     - **AWS Shield Standard & AWS Shield Advanced** (`$3,000/mo` org fee + CloudFront DTO usage, 24/7 SRT, DDoS cost protection, and included base WAF up to 1,500 WCUs & 50B reqs/mo)
     - **Amazon Route 53 Authoritative DNS**, **ACM TLS Certificates (`$0`)**, **CloudFront Functions / Lambda@Edge**, and **Real-Time Logs**
   - On the Cloudflare side, transparently calculates **published AWS EC2/S3 Internet Egress (`$0.090→$0.050/GB`)** for cache misses fetched from AWS origins, plus optional published rates for **Argo Smart Routing**, **Cloudflare Workers Paid**, and **Cache Reserve**.

3. **Persona-Specific Factual Views & Official Citations**
   - Role views for **CFO**, **CTO**, **CIO**, and **CISO** highlighting the exact financial, architectural, operational, SLA, and compliance facts each stakeholder requires.
   - Every major figure and capability includes clickable inline citations linking to **27 official AWS and Cloudflare documentation & pricing URLs** in Tab 6 (*Citations & Sources*).

## Usage

Open [`index.html`](index.html) directly in any browser (works offline with zero build step) or enable GitHub Pages on the `main` branch root.
