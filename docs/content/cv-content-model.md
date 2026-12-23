# Canonical CV Content Model

**Source of truth for:** ATS PDF (`cv/ats.html`) + portfolio HTML (`index.html`)
**Aligned to:** `docs/plans/2026-07-17-cv-refresh-design.md`, `docs/plans/2026-07-19-founder-system-design-cv-refresh.md`
**Status:** Shipped and live. This document reflects what is actually deployed, not a draft.
**Last updated:** 2026-12-19

All facts below are locked and match the committed HTML exactly. If you edit `index.html` or `cv/ats.html`, update this file in the same change — it is meant to stay in sync, not drift into history.

---

## Contact

| Field        | Value                                                                                         |
| ------------ | ----------------------------------------------------------------------------------------------- |
| Name         | Oleksandr (Alex) Bodrov — "Alex" is the nickname used at work/by friends; shown in every visible name/branding spot (page titles, nav brand, hero H1, footer, PDF header). Passport/legal name stays **Oleksandr** alone for anything formal (contracts, visa/right-to-work, invoices, background checks). |
| Location     | Burgas, Bulgaria (Remote)                                                                        |
| Email        | [bodrovphone@gmail.com](mailto:bodrovphone@gmail.com)                                            |
| LinkedIn     | [https://www.linkedin.com/in/oleksandr-bodrov](https://www.linkedin.com/in/oleksandr-bodrov)     |
| GitHub       | [https://github.com/bodrovphone](https://github.com/bodrovphone)                                 |
| CV site      | [https://alexbodrov.com](https://alexbodrov.com) — HTML CV + downloadable PDF (HR-facing link)   |
| PDF download | `./assets/CV_FS_oleksandr_bodrov_2026.pdf`                                                       |
| Favicon      | `favicon.ico` (repo root) + `assets/images/apple-touch-icon.png` / `favicon-32.png` / `favicon-16.png` — "OB" monogram, Georgia Bold on the site's teal accent gradient |

---

## Style rules

These are decisions, not defaults — violating them is a regression, not a style choice:

- **No em dashes (—) anywhere**, in either HTML file. Use a comma, colon, or the middot (`·`) depending on context — company lines use commas, summaries/intros use colons, sub-role and cert lines use middots. Em dashes read as an AI-generated tell; keep number ranges as en dashes (`15–20`, `2005–2009`) since those are correct typography, not the same issue.
- **"Founding Engineer" in the headline, "Founder & Product Engineer" in the experience role title.** The headline term targets the roles being pursued (searchable, standard startup terminology); the role title disambiguates it — "Founding Engineer" alone reads as "early employee at someone else's startup," so the actual experience entry needs the founder+engineer pairing spelled out.
- **No "solo" anywhere.** Removed deliberately — Alex gathered and mentored a small group of contributors across the founder projects; "solo" undersold that and read as a lone-wolf claim that isn't accurate. Use language like "gathered and mentored a small group of contributors" instead.
- **Earlier experience (Skillo/Alma Media, Groupon, SoftServe) is visible by default on the web CV** — not collapsed behind a `<details>` toggle. It was collapsed originally; un-collapsed because hiding ~10 years of history behind an optional click contradicted the stated goal of preserving the frontend/full-stack background, not hiding it.
- **ATS PDF layout is single-column** for the skills band and the education/certificates block — two-column grids risk interleaving on text extraction in older ATS parsers. Single-column costs almost no vertical space here since each skill group fits on one line at full page width anyway.

---

## Headline

**Current:** Senior Agentic Systems Engineer · AI SDLC · Founding Engineer

**Deprecated:** ~~Senior Software Engineer & Founder-Engineer — AI, Agentic Systems & System Design~~ — replaced for two reasons: "Founder-Engineer" is non-standard (the real market term is "Founding Engineer"), and the old line mashed two titles plus a tagline behind an em dash.

---

## Executive profile

I build and harden production AI integration platforms (MCP, OAuth, distributed caching, reliability) and design governed agentic SDLC systems. At GiveStar, my orchestration agent, cross-repo knowledge base, and ticket-to-MR pipeline raised output per engineer 26% and cut development-stage cycle time 40%, while publishing the honest negative result that end-to-end lead time stayed flat at ~14 days. Python/FastAPI and TypeScript/React underneath.

**Web:** those three sentences are the hero lead; a separate founder-note paragraph covers OhMyDesk / Trudify / CodeBurg.
**PDF:** opens with "Senior agentic systems engineer with over a decade shipping products", keeps the same Viktor + GiveStar summary in one compact line, and closes with the founder + Python/FastAPI and TypeScript/React stack for ATS keyword coverage.

**Notes**

- Metrics locked to the May 2026 AI rollout boundary and four-month post-rollout Linear+GitLab window; do not invent or round up.
- Avoids prototype-as-product language and unverified ROI claims beyond the measured MR / cycle-time / quality figures below.

---

## Capability groups

Both the ATS PDF's compact skills band and the web Toolkit section use these four groups. The PDF band lists a subset of each for space; JavaScript, REST, and GraphQL were added back to the PDF's compact list after an ATS-keyword-coverage review flagged their absence.

### 1. AI and Agentic Systems

Claude / Anthropic API, Gemini, OpenAI, OpenRouter, Hugging Face, MCP, agent orchestration, tool calling, grounding, guardrails, human-in-the-loop workflows, knowledge systems

### 2. Architecture and System Design

Multi-tenant architecture, API design, OAuth 2.0, permission models, distributed workflows, data modelling, caching, observability, reliability engineering

### 3. Frontend and Product Engineering

TypeScript, JavaScript, React, Next.js, Redux / RTK Query, React Query, SWR, MUI, Tailwind CSS, Storybook, Chromatic, Webpack, Vite

### 4. Backend, Platform and Reliability

Python, FastAPI, Node.js, NestJS, PostgreSQL, MongoDB, Supabase, REST, GraphQL, OpenAPI, Modal, AWS, Docker, Kubernetes, GitLab CI/CD, GitHub Actions, Jenkins, Playwright, Cypress, Jest, React Testing Library, Sentry, PostHog, ELK

---

## Experience

### GiveStar — Senior Software Engineer

**Dates:** Jan 2026 – Present
**Company line:** GiveStar, charity & fundraising platform (via MWS) | Sofia, Bulgaria / Remote
**Placement:** Page 1 lead role (both PDF and web)
**Official title:** Senior Software Engineer (via MWS). Do **not** retitle to Head of AI.

**Role summary:**
Own GiveStar’s agentic / AI-assisted SDLC: designed the orchestration agent, cross-repo knowledge base, autonomous ticket-to-merge-request pipeline, and measurement framework across a brownfield estate (.NET, Next.js, React Native, GitLab CI, Linear) with ~14 engineers.

**Bullets (AI SDLC metrics first; KB governance retained):**

1. Designed and built GiveStar’s AI-assisted SDLC (orchestration agent, cross-repo knowledge base, ticket-to-merge-request pipeline, and measurement framework) across a 14-engineer brownfield estate; merged code MRs per engineer rose 4.6 to 5.8 per week (+26%) with no headcount change, and team merged MRs rose +43%/wk (Linear story points +27%/wk).
2. Cut development-stage cycle time 40% median (In Progress to code complete 3.3 to 2.0 days; p85 18 to 10 days) and ticket pickup time 54% (To Do to In Progress 4.6 to 2.1 days); QA on human tickets fell 2.8 to 1.3 days.
3. Shipped AI-authored merge requests at 90% acceptance (Jun–Aug 2026) with 0% merging without review comments, while holding end-to-end lead time flat at ~14 days and MR-created-to-merged roughly steady (0.64 to 0.70 d median).
4. Moved quality signals the right way under the same rollout: hotfix MRs -72%, review bounce-backs 33% to 27%, bug share of completed work 9% to 8%.
5. Diagnosed that the 40% development-stage gain was absorbed by prioritisation and review/release queues (customer lead time unchanged) and framed that as the next system bottleneck rather than a finished win.
6. Architected governance for an LLM-maintained cross-repository knowledge base with 130+ curated pages (repository routing, bounded handoffs, automated review rounds, human-takeover detection, allow-listed tools, ticket eligibility).

**Web-only extras (optional retain when space allows):**

7. Led a 35+ component React/Next.js design-system rollout to standardize product delivery across frontend repositories.
8. Raised unit-test coverage from 0% to about 35% across GiveStar’s frontend applications; built Playwright E2E from scratch on GitLab CI for two projects, covering critical user paths.

**Stack (compact, once):** .NET, Next.js, React Native, TypeScript, Claude / Anthropic API, GitLab CI/CD, Linear, Playwright, PostHog, Sentry

**Context (do not invent beyond):** AI rollout boundary 13 May 2026; four months post-rollout; Oct 2025–Sep 2026 Linear+GitLab window for baselines; same ~14 engineers.

**Do not include:** 40→20 min release-cycle claim; GiveStar Pro AI analytics ownership; "fully operational for all complex planning paths"; speculative commercial-product framing; retitling to Head of AI; inventing or rounding metrics; leading with 158 tickets / 114 to prod as the primary proof (older ticket counts are secondary context only if needed elsewhere).

**Web proof card (`#system-design` → Governed agentic SDLC):** Orchestration agent, cross-repo knowledge base, ticket-to-MR pipeline, and measurement framework. Four months post-rollout: +26% MRs per engineer and development-stage cycle time cut 40%; end-to-end lead time stayed flat at about 14 days.

---

### Viktor / Zeta Labs — Senior Software Engineer, AI Integrations & Platform Reliability

**Dates:** Apr 2026 – Present
**Engagement:** Independent contract, approximately 15–20 hrs/week
**Placement:** Page 1 lead role (both PDF and web), moved above GiveStar in Dec 2026

**Role summary:**
Built and hardened MCP and native integrations, shared execution paths, and production observability for Viktor: Python/FastAPI on Modal, OAuth 2.0 lifecycles, distributed safeguards, and post-deploy verification.

**Bullets (5):**

1. Implemented shared Google API discovery caching across 22 call sites, reducing observed discovery HTTP requests from about 475,000 to 3 per day in compared 24-hour production windows.
2. Built cross-container rate-limit fast-fail protection and dead-credential safeguards: eliminated about 51,000/day false auth errors and cut upstream calls from 5,000–6,700 to roughly 100 per scheduled run in an affected workspace; shared MCP dead-token fast-fail cut MCP errors from 992 to 277 and dead-token failures from 861 to 235 in matched 3-hour windows.
3. Diagnosed and mitigated an Amazon Seller Central token-renewal gap (expired-token failures down from about 6,500/day to under 300/day), eliminated 982 Google Sheets grid-limit errors in matched 22-hour windows, and shipped a least-privilege Meta pixel fix cutting owner-consent failures from 61.6% to 1.3% (list) and 74.6% to 0% (individual reads).
4. Delivered MCP and native connectors across commerce, ads, CRM, and productivity platforms (Shopify, Meta Ads, Amazon Seller/Ads, Modash, Triple Whale, Google Workspace) with OAuth 2.0 / API-key auth, paid-report spend controls, and a YAML simulation harness.
5. Added credential redaction, metadata-only result logging, and schema-only validation diagnostics without logging argument values; restored daily integration-regression detection on a 738M-row warehouse model completing in about eight minutes.

**Stack (compact, once):** Python, FastAPI, Modal, OAuth 2.0, MCP, ClickHouse, Axiom, pytest

**Do not include:** "Built 700+ integrations"; "Single-handedly replaced Pipedream"; "586k cache hits/day" (resolutions, not proven hits); "60% faster Google tools" (local trace only); "at most 79 calls/run" (later check reached 104); Shopify/Amazon marketplace approval as live; "24-hour window" for the 992→277 / 861→235 dead-token check (it was matched 3-hour windows); ownership of Viktor's full agent-orchestration layer.

---

### Founder & Product Engineer — OhMyDesk · Trudify · CodeBurg

**Dates:** Independent · ongoing
**Company line:** OhMyDesk · Trudify · CodeBurg | Burgas, Bulgaria / Remote
**Placement:** Page 2 lead role on the PDF (after Viktor/GiveStar on page 1); third role on the web Experience section.

**Role title evolution:** `Founder & Solo Product Engineer` → `Founder` → **`Founder & Product Engineer`** (current). "Solo" was cut per the style rule above. Plain "Founder" was tried but weakened the engineering signal in a title-only scan, so "Product Engineer" was added back.

**Role summary:**
Founded, designed, built, launched, and operate three products/businesses end-to-end: from system architecture and implementation to users and day-to-day operations. Gathered and mentored a small group of contributors along the way; several went on to stronger engineering roles.

**Bullets (4 on web, 3 compact on PDF):**

1. **OhMyDesk (AI-native coworking SaaS):** co-founded and scaled from prototype (Aug 2025) into a revenue-generating B2B SaaS for coworking spaces across the EU; shipped a hosted Cloudflare Workers MCP server with OAuth (~40 operator tools for ChatGPT and Claude), a grounded Operator Autopilot (Postgres RLS, allow-listed tools, propose → confirm → execute → audit, anti-injection controls), and an Expo / React Native Android app on Google Play.
2. **OhMyDesk platform & delivery:** designed an AI-agent PR pipeline (stage tags, scheduled build/review agents, guard hooks, human-gated merges) with 54 dated production releases (Oct–Dec 2026) and 570 SQL migrations; led a rehearsed US-to-EU Supabase Postgres migration (93 tables) and integrated six payment providers, three smart-lock platforms, and country e-invoicing (Mexico CFDI 4.0, Portugal, German ZUGFeRD) across 105 Edge Functions.
3. **Trudify:** built and operate a multilingual services marketplace end-to-end with Next.js, DeepL, Stripe, Google Maps, and Telegram automation.
4. **CodeBurg:** founded and operate a technology-focused coworking business and its supporting digital product and operational systems. *(Merged with Trudify into one compact bullet on the ATS PDF to preserve the 2-page budget.)*

**Stack (compact, once):** Cloudflare Workers, MCP, Supabase, PostgreSQL/RLS, Edge Functions, TypeScript, React/Next.js, Expo / React Native, Stripe

**Do not include:** Old "30 operators / 100 members" count, MRR/revenue/customer counts, unapproved customer names, rental module (beta, private), "compliant in 4 countries", "zero-downtime" migration, "10x productivity", hand-coded LOC claims, "solo" anywhere, Obod Soft / ObodSoft as a name.

**Web-only addition:** a `role-summary` on the hero itself (the `.founder-note` blockquote) echoes this positioning in one line: "Founder behind OhMyDesk, Trudify, and CodeBurg: hands-on from product strategy and architecture to launch, users, and operations, bringing in and mentoring contributors along the way."

---

### Skillo / Alma Media — Senior Frontend Developer

**Dates:** Sep 2022 – Dec 2025
**Company line:** Skillo, Alma Media (Finland's largest real-estate marketplace) | Remote, Bulgaria
**Placement:** First role inside "Earlier experience" (web: always visible, not collapsed; PDF: page 2, "Experience (continued)")

**Bullets (3):**

1. Migrated a 50K+ LOC React codebase to Next.js 14, reducing build time by approximately 40% and improving Core Web Vitals by approximately 25%.
2. Implemented Chromatic visual regression testing that caught approximately 95% of UI regressions before production; built an internal CLI for type-generation automation that saved approximately 40 minutes/day per developer.
3. Integrated OpenAI for automated property-description generation, reducing content-creation time by approximately 60%; supported AWS infrastructure for 100K+ daily users.

**Stack:** Next.js, TypeScript, React, AWS, Chromatic, OpenAI, MUI, Jest

**Reference — live on web, not "optional" anymore:** Hannu Moijanen (former manager, Alma Media) — [https://www.linkedin.com/in/hannu-moijanen-2893b5/](https://www.linkedin.com/in/hannu-moijanen-2893b5/). Rendered via `.role-ref` under the bullet list. PDF omits it (space-constrained); web shows it.

---

### Consulting / Self-employed — Senior Full Stack Consultant (part-time)

**Dates:** Jun 2024 – Dec 2025
**Company line:** Independent | Burgas, Bulgaria

**Bullets (2):**

1. Optimized Groupon's high-traffic platform: improved Core Web Vitals by approximately 10–24% (LCP ~3.2s → ~1.9s), reduced API payloads by approximately 40% via GraphQL/Apollo caching, and strengthened monitoring/CI delivery.
2. Developed the Courtly booking platform admin panel and NestJS API for booking management and authentication.

**Naming note:** List **OhMyDesk**, **Trudify**, and **CodeBurg** directly elsewhere on the CV. Do not use "Obod Soft / ObodSoft" anywhere.

---

### SoftServe — Full Stack Developer → Team Lead

**Dates:** Oct 2014 – Sep 2022
**Company line:** SoftServe | Dnipro, Ukraine
**Format:** Compact progression + 3 selected sub-role achievements

**Progression summary:**
Grew from frontend/full-stack engineer to team lead across enterprise clients (Bazaarvoice, social-media aggregation platform, Inditex supply chain), delivering accessible, SEO-aware product UIs and leading distributed Agile delivery.

**Selected achievements (3 sub-roles):**

1. **Inditex supply chain (Senior React / Scrum Master):** Built custom Proxy-based state management with transactions/rollbacks for complex drag-and-drop ↔ backend sync; contributed 20–30 design-system components; migrated Enzyme → React Testing Library (~73% faster).
2. **Curations social platform (Team Lead, team of 4):** Architected Node/Express REST APIs aggregating major social networks; designed MongoDB schemas for high-volume social data; shipped React/Redux customer widgets and admin tools with A/B testing.
3. **Bazaarvoice ratings & reviews:** Delivered SEO (semantic HTML, JSON-LD, rich snippets) and WCAG 2.1 AA components for high-traffic retail widgets across US/Europe/Asia time zones.

---

## Education

| Degree                          | School                  | Dates     |
| -------------------------------- | ----------------------- | --------- |
| Bachelor's in Civil Engineering  | PSACEA, Dnipro, Ukraine | 2005–2009 |

---

## Certificates

Hyperlinked names to verification URLs (no raw credential IDs). **URLs are live** — this was the one open item at M1 ("pending paste"); resolved.

| Certificate                            | Issuer    | Date     | Verification URL |
| --------------------------------------- | --------- | -------- | ----------------- |
| Introduction to Model Context Protocol | Anthropic | Apr 2026 | [verify.skilljar.com/c/rgvr5wi9rakj](https://verify.skilljar.com/c/rgvr5wi9rakj) |
| Claude Code in Action                   | Anthropic | Apr 2026 | [verify.skilljar.com/c/hsvbhgit4vtm](https://verify.skilljar.com/c/hsvbhgit4vtm) |
| Introduction to Claude Cowork           | Anthropic | Apr 2026 | [verify.skilljar.com/c/pwa6w5pj77ee](https://verify.skilljar.com/c/pwa6w5pj77ee) |

---

## Portfolio-only projects (visual)

Web-only `#projects` section — cards link out, no PDF equivalent.

| Project  | URL                                          | One-liner                                              | Card role tag |
| -------- | --------------------------------------------- | ------------------------------------------------------- | -------------- |
| OhMyDesk | [https://ohmydesk.app](https://ohmydesk.app) | Revenue-generating AI-native coworking SaaS for EU operators: bookings, billing, smart locks, country e-invoicing, hosted MCP server, and Android app | Founder · Product engineer |
| Trudify  | [https://trudify.com](https://trudify.com)   | Multilingual services marketplace                        | Founder · Full-stack engineer |
| CodeBurg | [https://codeburg.bg](https://codeburg.bg)   | Tech-focused coworking space in Burgas                    | Founder · Builder & operator |

**Images:** `assets/images/{ohmydesk,trudify,codeburg}.webp` — real product screenshots (not generic placeholders), converted from the original PNG drops via `cwebp -q 82` (combined 1.9MB → ~171KB, no visible quality loss). Card image `object-position: top` (not center) so each screenshot's logo/header stays visible instead of landing mid-photo; card aspect ratio is `10 / 7` (not `16 / 10`) — taller than a standard landscape card so more of each screenshot shows. Do not swap in placeholder or stock imagery — these are the actual product UIs.

**Do not invent metrics** in the one-liners.

---

## Explicit exclusions checklist

- [x] No GiveStar `40 min → 20 min` claim
- [x] No GiveStar Pro AI analytics ownership / "Pro feature" positioning as personal delivery
- [x] No "25 MCP integrations built"
- [x] No Google Drive as owned Viktor integration
- [x] No Shopify App Store live claim until verified
- [x] No ownership claim for Viktor full agent orchestration
- [x] No unverified OhMyDesk revenue / conversion / AI-interaction counts
- [x] No planned WhatsApp / Slack / dynamic pricing / MCP OhMyDesk features as live
- [x] No "solo" anywhere in founder framing
- [x] No em dashes anywhere in either HTML file
- [x] Confidential names, IDs, credentials, internal financial figures generalized

---

## Resolved facts

1. GiveStar ~35% coverage — confirmed (admin + B2C). Public bullet stays outcome-only; app names are interview backup only.
2. Viktor start — **Apr 2026**.
3. Anthropic cert verification URLs — **live**, pasted into both HTML files.
4. Education — **2005–2009**.
5. Tenure phrase — **over a decade**.
6. Founder role dates — **Independent · ongoing** (no start date shown; OhMyDesk/Trudify/CodeBurg have different actual start points and the role is framed as continuous founder work, not a single dated position).
7. Obod Soft — **omit**; list OhMyDesk / Trudify / CodeBurg only.
8. CV public URL — **https://alexbodrov.com** (wired, and now matches the name shown on the CV since "Alex" was added).
9. Shopify App Store — omit live claim until separately confirmed.
10. Name/nickname — **"Oleksandr (Alex) Bodrov"** in every visible branding surface (titles, nav, H1, footer, PDF header); legal name **Oleksandr** alone stays primary for anything formal. Image `alt` text intentionally left as plain "Oleksandr Bodrov" — it's a description, not a branding display.
11. Favicon — **added**, "OB" monogram matching the site's teal accent + serif identity.
12. Project screenshots — **replaced** with real product screenshots (previously generic/placeholder), optimized to WebP, cropped from the top.

---

## Page layout map (current, shipped)

**Web (`index.html`, single scrolling page):**
Header/nav → Hero (name, headline, lead, founder-note, CTAs) → Experience (GiveStar → Viktor → Founder & Product Engineer, all visible; then "Earlier experience" — Skillo → Consulting → SoftServe, **visible by default, not collapsed**) → System Design (4-card architecture-evidence grid) → Technical Toolkit (4 capability cards) → Projects (3 cards, real screenshots) → Education / Certificates → Footer.

**PDF (`cv/ats.html` → `assets/CV_FS_oleksandr_bodrov_2026.pdf`, 2 pages):**
- **Page 1:** Header (name, headline, contact) → Profile → Skills band (**single-column**, 4 rows) → GiveStar → Viktor. GiveStar now leads with measured AI SDLC outcomes (six bullets), so the Founder role returns to page 2 to keep the PDF two pages.
- **Page 2:** "Experience (continued)" → Founder & Product Engineer → Skillo → Consulting → SoftServe (with 3 sub-role blocks) → Education / Certificates (**single-column** stacked block, not side-by-side).

---

## Build & tooling notes

- **`scripts/render-pdf.sh`** generates the PDF from `cv/ats.html` via headless Chrome. Hardened to drop the `pdfinfo` (poppler) dependency — the readiness check now prefers `pdfinfo` if installed, otherwise polls for a stable file size plus a `%%EOF` trailer. Also fixed a font-loading race (`--virtual-time-budget=8000`, and removed `--disable-background-networking`) that was silently falling back to system fonts (Georgia/Helvetica instead of Source Serif 4/Source Sans 3) when Chrome printed before Google Fonts finished loading — a ~190KB file-size drop is the tell if this regresses.
- Always re-render the PDF after any `cv/ats.html` or `cv/ats.css` content change, and visually spot-check both pages (page count, fonts, no overflow) before committing.

---

## Milestone gate

**Shipped.** M1 (content lock) → M2 (ATS PDF + first render) → several rounds of polish (headline/naming, em-dash sweep, single-column ATS layout, earlier-experience visibility, project screenshots + favicon, nickname) have all landed on `main` and are live. Future changes should update this document in the same commit rather than leaving it to drift.
