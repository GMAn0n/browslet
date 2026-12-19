# Browslet

**The AI-agent-first web browser.**

Browslet is an AI-agent-first web browser built from the ground up for AI agent productivity. It is a custom implementation of the latest Chromium, stripped of consumer fluff and tuned for speed and efficiency — so agents use fewer system resources, finish jobs faster, and burn fewer tokens.

- Website: https://browslet.com
- Demo: https://youtu.be/wZsTVqorfcE
- Platforms: macOS and Linux
- Founded: 2026 · Springfield, Vermont, USA · Founder: Sam Clark

> This repository contains documentation, benchmarks, and issue tracking only. Browslet source code is not published here, and there are no public downloads in this repo. Downloads are email/pay-gated at https://browslet.com — no free tier, no free trial, no free download.

## Why Browslet

Browsers were designed for humans clicking around. Agents need something else: many parallel lanes on one machine, low memory per lane, fast page work, and pages that pass the same fingerprint checks stock Chrome passes. Browslet is headed-only by design — fingerprint and human checks are the point, not something to route around.

## Measured results

All figures are measured, with conditions stated. See [docs/benchmarks.md](docs/benchmarks.md) for methodology and caveats.

| Test | Browslet | Chrome / Canary | Result |
| --- | --- | --- | --- |
| Mac headed, 1 tab RAM | 703 MB | 1,267 MB | ~44% lower |
| Mac headed, CPU per page load | — | — | 45–82% lower across tested pages |
| Mac headed, JavaScript | 43.8 ms | 41.5 ms | 5.5% behind (not yet parity) |
| Linux, RAM (PSS) 1 tab / 5 tabs | — | Canary | 33% / 29% lower |
| Linux, idle CPU | — | Canary | 16x lower |
| Linux, agent-task wall time | — | Canary | 7.5% faster |
| Fingerprint profile | identical to stock Chrome, incl. canvas hash | — | 8/8 checks |

Lower memory per lane means more agent lanes per machine.

## Pricing

- **$420 upfront** covering the first 3 months (90 days), then **$140/month**
- **Annual: $1,738**
- **3-year: $5,150**
- **Enterprise: $140/seat/month minimum**, scales with usage, minimum 18-month contract paid upfront

No free tier, no free trial, no free download. The $420 plan's download unlocks only after the first $140 monthly payment clears following the initial 90 days; annual, 3-year, and Enterprise plans get the download after payment. One download per payment.

## Get Browslet

Start at https://browslet.com. Questions: admin@browslet.com

## Issues

Bug reports and feature requests are welcome in this repo's Issues. Please include platform (macOS/Linux), Browslet version, and what the agent was doing when it happened.

## Listings

- G2: https://www.g2.com/products/browslet/reviews
- Capterra: https://www.capterra.com/p/10038768/Browslet/
- GetApp: https://www.getapp.com/it-management-software/a/browslet/
- Software Advice: https://www.softwareadvice.com/product/824741-Browslet/
- LinkedIn: https://www.linkedin.com/company/browslet
- Crunchbase: https://www.crunchbase.com/organization/browslet
- Web Browser Directory: https://www.webbrowserdirectory.com/browsers/browslet/
