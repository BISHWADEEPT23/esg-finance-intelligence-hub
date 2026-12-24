<div align="center">

# ESG & Finance Intelligence Hub (`v0.2.0-beta`)

**An Open, Privacy-First Learning Directory, Knowledge Graph & Career Universe for Finance and Sustainability**

[![Live Public Beta](https://img.shields.io/badge/Live_Beta-GitHub_Pages-17634c?style=for-the-badge)](https://bishwadeept23.github.io/esg-finance-intelligence-hub/)
[![Cost](https://img.shields.io/badge/Open_Learning-Free_%26_No_Login-2c8c69?style=for-the-badge)](#key-features)
[![Privacy](https://img.shields.io/badge/CV_Processing-100%25_Local_Browser-172b25?style=for-the-badge)](#privacy--architecture)

</div>

> **Live Website:** https://bishwadeept23.github.io/esg-finance-intelligence-hub/

---

## Visual Showcase

| Home & Universal Search (Desktop) | Knowledge Graph Explorer (Desktop) |
|---|---|
| ![Home Desktop](assets/screenshots/v02_desktop_home.png) | ![Graph Explorer](assets/screenshots/v02_desktop_explore_graph.png) |

| Career Universe & 6-Stage Timeline | Software Directory (236 Tools) |
|---|---|
| ![Career Universe](assets/screenshots/v02_desktop_career_universe.png) | ![Software Directory](assets/screenshots/v02_desktop_software.png) |

| Interactive Learning Lab | Tablet (`768×1024`) | Mobile (`390×844`) |
|---|---|---|
| ![Learning Lab](assets/screenshots/v02_desktop_lab.png) | ![Tablet Home](assets/screenshots/v02_tablet_home.png) | ![Mobile Home](assets/screenshots/v02_mobile_home.png) |

---

## Key Features
- **Unified Finance & ESG Knowledge Graph:** Traverse `332` canonical entities and `1,026` relationships across domains, concepts, market instruments, software platforms, occupations, competencies, qualifications, certifications, free resources, and regulators.
- **Software & Technical Skills Directory:** Filter `236` industry tools across `14` categories and `3` tiers (Core & Foundation, Market Intelligence & Data, Enterprise & Specialized).
- **Career Universe (100% Local-First):** Upload `.pdf`, `.docx`, or `.txt` CVs parsed strictly in browser memory (`pdfjs-dist` & `mammoth` — zero external transmission), review/correct extracted fields, explore the reduced-motion-friendly silhouette transition, and customize a **6-stage sequenced learning timeline** with Markdown/JSON export.
- **Free Learning Lab & Official Certifications:** `24` curated free open-access resources with local progress tracking, interactive NPV/WACC and Scope 1/2/3 carbon calculators, plus outbound-only links to official paid certification providers (`CFA`, `GARP SCR/FRM`, `IFRS FSA`, `NISM`, `Microsoft Learn`).
- **Regulatory Registry & Editorial Prototype:** `6` official regulatory portals (`SEBI`, `RBI`, `IFRS Foundation`, `EFRAG`, `European Commission`, `BIS`) with a browser-local `draft → in_review → published` workflow.

---

## Verified Platform Statistics & Knowledge Graph Improvement

| Metric | `v0.1.0-beta` | `v0.2.0-beta` (Live) |
|---|---:|---:|
| Canonical Entities | `323` | **`332`** |
| Total Typed Relationships | `172` | **`1,026`** |
| Direct Relationships (`Verified` / `Taxonomy`) | `172` | **`292`** |
| Inferred Associations (Exploratory) | `0` | **`734`** |
| Isolated (Orphan) Entities | `239` | **`0`** |
| Automated Tests Passing | `28/28` Vitest + `2/2` E2E | **`28/28` Vitest + `2/2` E2E (Desktop & Mobile + axe-core)** |

### Direct vs. Inferred Relationships
- **Direct Relationships (`292`):** Explicitly grounded in domain curricula, official regulatory mandates, free resource descriptions, or career taxonomy definitions. Used as the sole basis for career eligibility assessments.
- **Inferred Associations (`734`):** Clearly labeled `[inferred · Illustrative · medium]` in the Knowledge Graph Explorer, derived from domain-specific software directory metadata for exploratory discovery only — never used to determine mandatory career eligibility.

---

## Privacy & Architecture
- **Zero External CV Transmission:** All `.pdf`, `.docx`, and `.txt` parsing and career matching execute 100% locally in your browser session (`externalRequests === []` verified live).
- **Zero Compulsory Registration or Fees:** Educational resources are free; paid certifications link directly to official providers.

## Current Limitations & Roadmap
- **Browser-Local Persistence:** Learning progress (`localStorage`) and Editorial CMS drafts stay in the user's browser session.
- **GitHub Pages Headers:** Custom HTTP response headers are not supported on GitHub Pages; Content Security Policy is enforced via `<meta http-equiv="Content-Security-Policy">`.
- **Future Phases (Gated by Approval):** Read-only external ESG master library adapter (`P7-D`), optional opt-in semantic search (`P8`), and optional Cloudflare Pages migration for custom HTTP headers / Zero Trust Access.
