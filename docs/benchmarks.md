# Browslet benchmarks

Measured December 16, 2026. Figures are bench results under the stated conditions, not guarantees for every workload.

## Mac (headed, M3 Max)

- RAM, 1 tab: Browslet 703 MB vs Chrome 1,267 MB
- RAM, 5 tabs: 2,384 MB vs 3,334 MB; 10 tabs: 2,882 MB vs 4,430 MB
- CPU per page load: 45–82% lower across tested pages
- JavaScript: 43.8 ms vs Chrome 41.5 ms (+5.5%, narrowed from +9.2%; not parity)
- Startup: parity (~303 ms vs ~311 ms)
- Fingerprint: 8/8 identical to stock Chrome, including canvas hash

## Linux (headed Xvfb, vs Chrome Canary)

- RAM (PSS): 33% lower at 1 tab, 29% lower at 5 tabs (ABBA alternating runs)
- Idle CPU: 16x lower
- Agent-task wall time: 7.5% faster on the same task
- JavaScript: ~17% faster in alternating runs (directional; no Linux PGO yet)

## Extraction layer

Browslet ships with a JavaScript extraction layer that turns a heavy page into ~1.5k tokens for an agent (Wikipedia: ~155k raw DOM tokens → ~1,508 extracted). The extraction layer is JavaScript and runs in any Chromium; Browslet's advantage is the leaner browser underneath it. Browser-to-browser extracted-token counts are at parity — the savings are RAM, CPU, and wall time.

## Rules we bench by

- Headed only. No headless validation — fingerprint/human checks are the point.
- A cut is adopted only with a measured gain, fingerprint-identical behavior, and crash safety.
- RAM measures (RSS, PSS, available) are reported separately; they are different scoreboards.
