# AWS CloudFront Stack vs. Cloudflare: Pricing & Technical Comparison

A single-file HTML pricing and technical comparison report for CIO, CTO, CFO, and CISO teams evaluating an AWS CloudFront stack against Cloudflare for sites serving millions of users per hour.

This tool does not score or pick a vendor. It presents published public rate cards, optional private pricing sliders, component parity mappings, and links to official AWS and Cloudflare documentation.

## What Is Included

1. **Public Rate Card Comparison + Private Pricing Sliders**
   - Starts at 0% (published public list rates) using official AWS tiered rate cards and published Cloudflare metered add-on rates.
   - Separates published public rates from Cloudflare Enterprise custom contracts (Cloudflare does not publish an Enterprise rate card; leave the quote at $0 to compare published/AWS-egress components or enter your vendor RFP quote).
   - Includes separate private pricing sliders for AWS (0-75%, plus quick presets for the 1-year Security Savings Bundle 30% + 10% WAF credit and custom PPAs) and Cloudflare (0-50%).

2. **AWS Component Stack Parity**
   - Because Amazon CloudFront provides CDN delivery only, Section 2 includes toggles for the companion AWS services needed to match Cloudflare's integrated platform:
     - Amazon CloudFront (regional DTO tiers, HTTPS requests, $0.00/GB AWS origin fetch)
     - CloudFront Origin Shield
     - AWS WAF (Web ACLs, rules, $0.60/M requests, plus note on the Feb 1, 2027 simplified AWS WAF pricing)
     - AWS WAF Bot Control (Common $1/M and Targeted $10/M, billed separately from Shield Advanced)
     - AWS Shield Standard and AWS Shield Advanced ($3,000/mo org fee + CloudFront DTO tiers, 24/7 SRT, DDoS cost protection, and included base WAF up to 1,500 WCUs and 50B reqs/mo)
     - Amazon Route 53 DNS, ACM TLS certificates ($0), CloudFront Functions / Lambda@Edge, and Real-Time Logs
   - For Cloudflare, calculates published AWS S3/EC2 Internet Egress ($0.090 to $0.050/GB) on cache misses fetched from AWS origins, plus optional published rates for Argo Smart Routing, Workers Paid, and Cache Reserve.

3. **Role Views & Official References**
   - Role filters for CFO, CTO, CIO, and CISO showing the commercial, architectural, operational, SLA, and compliance details relevant to each team.
   - Inline citations linked to 27 official AWS and Cloudflare documentation and pricing URLs in Tab 6 (Citations & Sources).

## Usage

Open [`index.html`](index.html) directly in a browser (works offline with no build step) or enable GitHub Pages on the `main` branch root.
