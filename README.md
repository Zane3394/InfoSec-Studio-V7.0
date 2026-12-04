# InfoSec Studio V7.0

**Live Interactive Demo:** https://zane3394.github.io/InfoSec-Studio-V7.0/

> **An independent, zero-CDN security management study studio and blueprint-weighted Computerized Adaptive Testing (CAT) practice simulator.**

`Zero External Requests` · `160 Original Synthetic Scenarios` · `8-Domain CAT Engine` · `100% Local-First Privacy` · `MIT Licensed`

<!-- Uncomment and replace with your live URL after enabling GitHub Pages:
**Live Demo:** https://<your-username>.github.io/infosec-studio/
-->

---

---

## Visual Preview

### 1. Calm Linguistic Dissection Study Studio
*3-tier linguistic fog (`Plain` / `Legalese` / `Archaic`), `Cross Out Fluff`, `Clause Map`, `Polarity`, highlighted inverted qualifiers (`LEAST`), 160-item navigator, and Readiness Radar.*

![InfoSec Studio v7.0 Calm Linguistic Dissection Study Studio](./docs/preview-study-studio.png)

### 2. Timed Forward-Only CAT Exam Simulator
*Authentic testing-center delivery weighted to the 8-domain security management blueprint with 3-hour countdown, Highlight, Strikethrough, Noteboard, Calculator, and High Contrast.*

![InfoSec Studio v7.0 Timed Forward-Only CAT Exam Simulator](./docs/preview-cat-simulator.png)

### 3. Illustrated Welcome Hub & Companion Sanctuary
*Zero-CDN offline sanctuary featuring interactive rooftop companions and direct launch into Guided Study Mode or Timed CBT/CAT Simulation.*

![InfoSec Studio v7.0 Welcome Hub](./docs/preview-welcome-hub.png)

---

## Why I Built This

Most security certification drills test rote technical trivia—yet senior security management assessments test **executive risk judgment** under dense legal phrasing, double negatives, strict process chronology, and competing business constraints.

**InfoSec Studio** solves both halves of that challenge in a single, zero-dependency web application:
1. **Calm Linguistic Dissection Studio:** Deconstruct complex exam phrasing, cancel inverted qualifiers, actively tag distractor traps, and target blind spots with spaced-repetition review.
2. **Timed CAT Exam Simulator:** Practice sustained, distraction-free decision-making under authentic forward-only testing-center constraints weighted to the 8-domain security management blueprint.

---

## Key Capabilities

### 1. 160 Vendor-Neutral Synthetic Scenarios (`d1.json`–`d8.json`)
- **20 auto-graded managerial items per domain** across all 8 security domains (Risk Management, Asset Security, Architecture & Engineering, Communications & Network, IAM, Assessment & Testing, SecOps, and Software Development Security).
- **Non-templated multi-position distractor clauses** across `plainStem`, `legaleseStem`, and `archaicStem` so fluff stripping builds real analytical habits instead of pattern memorization.
- Every option includes a specific trap rationale alongside an executive governance debrief.

### 2. Linguistic Dissection & Active Mastery Toolkit
- **3-Tier Linguistic Fog (`Plain` / `Legalese` / `Archaic`):** Switch live between phrasing tiers (`L`) and toggle **Cross Out Fluff (`X`)** while preserving 100% of decisive facts and quantitative risk figures.
- **Inline Archaic & Legalese Glossary:** Hover or click dotted-underlined terms (`notwithstanding`, `forbear`, `dispensable`, `contravene`, etc.) for instant plain-English definitions (disabled in CBT Exam Mode).
- **Clause-by-Clause X-Ray (`M`) & Pre-Reveal Polarity Trainer (`P`):** Break stems into `Signal`, `Noise`, and `Mandate` clauses and invert double negatives before choosing an option.
- **Active Pre-Reveal Trap-Tagging:** Strike out options (`×` or right-click) and tag *why* they fail (`Technical Fix`, `Wrong Order`, `Out of Lane`, `Breaks Constraint`), then compare your reasoning against official rationales post-reveal.
- **Smart Review Queue & Readiness Radar:** Prioritizes **Blind Spots** (`High Confidence + Wrong`) → **Missed** → **Low-Confidence Guesses** → **Flagged** → **Unseen L4** items, plots an SVG **Session Readiness Trend Sparkline** against the `700` proficiency benchmark, and supports **1-Click `.json` Progress Backup & Restore**.

### 3. Standardized CBT / CAT Exam Mode
- Blueprint-weighted adaptive item selection targeting official 2024–2026 domain weights (`D1 16%`, `D3/D4/D5/D7 13%`, `D6 12%`, `D2/D8 10%`).
- Forward-only timed delivery with multi-span stem highlighting, option strikethrough, zero-`eval` calculator + ALE/SLE risk sandbox, digital noteboard, high-contrast toggle, and printable diagnostic report.

### 4. Interactive Lo-Fi Sanctuary & Focus Ergonomics
- Dual **Midnight Sanctuary** and **Nordic Golden Morning** HTML5 Canvas worlds featuring interactive companions (patrolling Black Cat & swooping Barn Owl with streak celebrations), balcony props, **Scenic Sanctuary View (`V`)**, an integrated **Pomodoro Focus Timer (`25/5` & `50/10`) with Auto-Scenic Break**, and a procedural 4-layer offline Web Audio soundscape mixer.

---

## Security & Privacy Architecture

Designed with application security and data-minimization best practices from the ground up:

- **True Zero-CDN Air-Gapped Build:** All Tailwind utility CSS is pre-compiled inline (`<style id="compiled-tailwind">`) and typography uses native system font stacks — **0 external HTTP requests**, **0 cookies**, **0 analytics**, and **0 third-party IP leakage** (EU GDPR-clean by design).
- **XSS & Code-Execution Hardening:** Zero `eval()`, `Function()`, or `document.write()` calls; arithmetic runs through a token-whitelisted recursive-descent parser (`evaluateMathExpression`), and all stem rendering passes through strict HTML escaping (`sanitizeStemHtml`) before selectively allowing tag-free highlight spans.
- **Local-First Persistence:** Answers, confidence ratings, trap tags, score trends, notes, and custom imported packs stay exclusively in browser `localStorage`, with optional local `.json` export/restore.

---

## Quick Start & Deployment

### Run Locally (Offline)
No build tools, Node.js, or servers required:
1. Download or clone this repository.
2. Double-click `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).

### Deploy to GitHub Pages (1 Minute)
1. Push this folder to a public GitHub repository (recommended slug: `infosec-studio`).
2. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/root`)**.
3. Your live HTTPS site will be ready immediately at `https://<your-username>.github.io/<repo-name>/`.

---

## Project Structure

```text
infosec-exam-studio/
├── index.html       # Self-contained Zero-CDN application (compiled CSS, CAT engine, Canvas, Web Audio, embedded fallback bank)
├── d1.json          # Domain 1: Security and Risk Management (20 synthetic items)
├── d2.json          # Domain 2: Asset Security (20 synthetic items)
├── d3.json          # Domain 3: Security Architecture and Engineering (20 synthetic items)
├── d4.json          # Domain 4: Communication and Network Security (20 synthetic items)
├── d5.json          # Domain 5: Identity and Access Management (20 synthetic items)
├── d6.json          # Domain 6: Security Assessment and Testing (20 synthetic items)
├── d7.json          # Domain 7: Security Operations (20 synthetic items)
├── d8.json          # Domain 8: Software Development Security (20 synthetic items)
├── LICENSE          # MIT License
└── README.md
```

---

## Legal, Trademark, Privacy & Liability Notices

- **Trademark & Non-Affiliation (Nominative Fair Use):** CISSP® and ISC2® are registered trademarks of International Information System Security Certification Consortium, Inc. (ISC2). Pearson VUE® is a registered trademark of Pearson Education, Inc. InfoSec Studio is an independent, unofficial educational project and is **not** affiliated with, endorsed by, sponsored by, or approved by ISC2, Inc. or Pearson VUE.
- **100% Original Synthetic Content (Anti-Dump & Ethics Attestation):** Every question stem, distractor, rationale, and debrief in this repository is 100% original, vendor-neutral synthetic educational content written around publicly known information security governance and architectural principles. No actual, recalled, or proprietary exam questions are included, in full alignment with the ISC2 Examination Agreement and Code of Ethics.
- **No Warranty & Limitation of Liability:** Provided **"AS IS"** under the [MIT License](./LICENSE) without warranty of any kind, express or implied. Heuristic proficiency scores and CAT simulations do not guarantee or predict official certification exam results and do not constitute legal, regulatory, compliance, or professional cybersecurity advice. The authors assume no liability for exam outcomes or operational decisions made using this software.
- **Privacy:** All user study data remains strictly on the user's device in browser `localStorage` with zero external network requests.
