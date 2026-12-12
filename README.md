# Enterprise CDN Decision Workbench: AWS CloudFront vs. Cloudflare Enterprise

An interactive, zero-dependency, single-file HTML executive advisory application built for **CIOs, CTOs, CFOs, and CISOs** evaluating **AWS CloudFront** vs. **Cloudflare Enterprise** for mission-critical web and API workloads serving **millions of users per hour**.

## Live Usage

Simply open [`index.html`](index.html) directly in any modern browser (works 100% offline with zero external CDN scripts or build steps), or enable **GitHub Pages** on the `main` branch root to host it directly for leadership reviews.

## What This Decision App Covers

1. **Senior IT Leader Input Workbench & Enterprise Presets**
   - Scale & traffic modeling: Peak concurrent users/hour (0.5M–20M/hr), requests/user, average payload size, Cache Hit Ratio (CHR), burst/spike volatility, and regional traffic split.
   - Live telemetry derivation: Peak RPS, monthly request volume (Billions), monthly edge egress (TB), and origin-fetch miss volume (TB).
   - Architecture, security, commercial, and governance controls: Primary origin hosting (100% AWS vs. Multi-Cloud vs. Hybrid), edge compute complexity, cache invalidation velocity, SLA requirements, threat/bot exposure, SRE team topology, AWS EDP discount & commit burn-down, and compliance mandates (PCI-DSS v4.0, SOC 2, HIPAA, FedRAMP High, GDPR, Mainland China ICP).
   - Executive decision priority weight sliders (auto-normalized to 100%) and optional **CFO Custom Vendor Quote Overrides**.

2. **Executive Persona Lenses (Unified Board / CFO / CTO / CIO)**
   - Dynamically highlights role-specific takeaways and navigates directly to the most relevant analytical views.

3. **CFO FinOps, Private Pricing & 3-Year TCO Engine**
   - **AWS CloudFront Private Pricing** support: Switch between *On-Demand PAYG + EDP*, *CloudFront Security Savings Bundle (1-Yr · 30% off + 10% free WAF credit)*, *1-Yr Private Pricing Agreement (PPA)*, and *3-Yr Petabyte-Scale PPA* with adjustable private discount sliders (0–75%) and blended $/GB readout.
   - **Cloudflare Enterprise Private Pricing** support: Switch between *Initial 1-Yr Enterprise Quote (6% YoY escalator)*, *Negotiated 1-Yr Private Deal (15–25% off · 3% YoY)*, and *Strategic 3-Yr Private Commit (25–40% off · 0% price lock)* with adjustable private discount sliders (0–50%) and bundled Bot/Argo/Workers discounts.
   - Side-by-side **List vs. Negotiated Private Pricing** comparison card quantifying exact 3-year negotiated savings on both vendors.
   - Transparent line-by-line monthly and 3-year TCO comparison: regional tiered CloudFront DTO, $0 AWS origin fetch vs. AWS-to-Cloudflare Internet egress penalty, Shield Advanced, WAF Bot Control, Cloudflare Enterprise clean-traffic commitments, Workers/Argo/Cache Reserve, Enterprise Support, and SRE labor.
   - Interactive **Cache Hit Ratio (CHR) Crossover Curve** pinpointing the exact egress break-even inflection point.
   - **Bill-Shock & Attack-Spike Stress Test** (3x flash sale, 10B L7 bot/DDoS flood, and -15% CHR misconfiguration).

4. **CTO Architecture & Scale Deep-Dive**
   - Global edge topology (750+ PoPs + 1,140+ embedded ISP caches vs. 330+ city pure Anycast), VPC Origins & S3 OAC vs. Cloudflare Tunnel & Cache Reserve, CloudFront Functions/Lambda@Edge vs. Cloudflare Workers, and sub-150ms global tag purge vs. async invalidations.

5. **CIO Operations, Reliability & SRE Governance**
   - 100% Enterprise SLA (10x–25x credits) vs. 99.9% SLA, global config propagation speed, SIEM/Logpush vs. Kinesis/CloudWatch pipelines, AWS Organizations/IAM vs. multi-cloud portability, and Multi-CDN blast-radius advisory.

6. **CISO Security, Compliance & Implementation Roadmap**
   - 500+ Tbps unmetered Anycast DDoS vs. Shield Advanced, ML Bot Management vs. metered Bot Control, compliance matrix, phased zero-downtime migration blueprint, top executive risks, and vendor negotiation playbook.
   - Built-in **Copy Board Brief (Markdown)**, **Export/Import Scenario JSON**, and **Print / Save PDF Board Memorandum** mode.
