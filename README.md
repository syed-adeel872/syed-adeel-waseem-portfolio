# Syed Adeel Waseem — Portfolio

AI Automation Engineer | Agentic AI Developer

## Overview

Professional portfolio website showcasing selected AI automation and agentic AI work.

**Live Portfolio:** https://adeel-portfolio-livid.vercel.app

**Download Full Portfolio (PDF):** [assets/syed-adeel-waseem-portfolio.pdf](assets/syed-adeel-waseem-portfolio.pdf)

## Technology Stack

- **HTML5** — Single-file static site (no build step)
- **CSS3** — Custom properties, CSS Grid, Flexbox, responsive design
- **Vanilla JavaScript** — Theme toggle with localStorage persistence (`theme.js`), mobile navigation (`nav.js`)
- **Google Fonts** — Space Grotesk (display), DM Sans (body), JetBrains Mono (code)
- **Vercel** — Hosting and deployment
- **No frameworks** — No React, Vue, or build toolchain

## Key Features

- **Responsive Design** — Mobile navigation, compact topbar, accessible controls
- **Light/Dark Theme Toggle** — Persisted preference via localStorage
- **Selected Work** — Seerah QA Bot (hackathon winner) and HVAC Revenue Recovery (case study)
- **Additional Projects** — Five Think AI Works internship projects: TranslateDocs, Meeting Prep Agent, Study Buddy, Trade Whale Alert Bot, RecallRadar (presented as compact cards; repository links provided where available)
- **Experience** — Lead Generation & Email Marketing (previous employment), Aivon Intelligence (founder-led venture, no longer active), and AI Automation Engineer Intern (remote, Oct–Dec 2026)
- **Project Screenshots** — Seerah QA Bot chat and answer-reference screenshots; HVAC Revenue Recovery dashboard screenshot
- **Education & Training** — Panaversity Agentic AI Architecture program (in progress); Matriculation
- **Award Recognition** — Winner — AI-Chatbot, AI Seerathon 2026 (selected as winner among approximately 15–17 participants)
- **Downloadable PDF** — Full portfolio available for offline viewing
- **Security Hardened** — CSP headers, no external scripts, deployment exclusions

## Links

- **Portfolio:** https://adeel-portfolio-livid.vercel.app
- **GitHub:** https://github.com/syed-adeel872
- **LinkedIn:** https://www.linkedin.com/in/syedadeelwaseem/
- **Seerah QA Bot (Live):** https://seerah-qa-bot.vercel.app
- **Seerah QA Bot (Repository):** https://github.com/syed-adeel872/seerah-qa-bot
- **HVAC Revenue Recovery (Repository):** https://github.com/syed-adeel872/hvac-revenue-recovery
- **TranslateDocs (Repository):** https://github.com/syed-adeel872/taw-python-translatedocs

## Additional Projects (Think AI Works Internship, 2026)

Five compact internship projects completed during the AI Automation Engineer internship at Think AI Works (remote, 2026). Application behavior was validated through testing, documentation, and demonstrations. Repository links are provided where publicly available.

| Project | Domain | Description | Stack | Status |
|---|---|---|---|---|
| TranslateDocs | Document translation | DOCX/PDF document translation application preserving as much readable structure as practical. Mock translation mode is the default; real providers require API keys. | Python, FastAPI, python-docx, PyMuPDF, SQLAlchemy, PostgreSQL | Early-stage · Not publicly deployed |
| Meeting Prep Agent | Meeting preparation | AI meeting briefing agent using Google Calendar, attendee research from public company websites, and scheduled morning briefings. Public-source attendee research partially implemented due to free API limitations. | Python, FastAPI, Supabase PostgreSQL, LangChain, Gemini | Implemented locally · Not deployed · Demo recorded |
| Study Buddy | Study assistance | Web-based study assistant with document uploads, quiz generation and AI explanations grounded in study materials. Not a Telegram or WhatsApp bot. | React, TypeScript, Vite, Express, Tailwind CSS | Implemented · Web MVP |
| Trade Whale Alert Bot | Blockchain monitoring | Ethereum whale transfer monitoring system supporting ETH/ERC-20 transfers, USD thresholds, exchange classification and Telegram alert integration. | Node.js, TypeScript, Express, React, SQLite, Alchemy, CoinGecko, Telegram | Implemented locally · Local-first · Not publicly deployed |
| RecallRadar | Clinic workflow | Clinic patient recall and campaign management system for identifying overdue patients and tracking recall workflows. SMS/email delivery is mocked by default; live delivery is unverified. Deployment: https://recallradar-clinic.vercel.app (authentication required). | Python, FastAPI, SQLAlchemy, PostgreSQL/SQLite | Deployed · Authentication required · SMS/email mocked |

## Local Preview

```bash
# No build required — open index.html directly in a browser
# Or serve with any static server:
npx serve .
# or
python -m http.server 8000
```

## PDF Generation

```bash
npm install
npm run generate-pdf
```

Requires Node.js and a Chrome/Chromium installation (Puppeteer resolves one automatically). The script waits for fonts and images, applies print styles, and patches PDF metadata (title and author) via Python/pypdf when available.

## Deployment

Hosted on Vercel. Deployment exclusions are defined in `.vercelignore` (audit report, scripts, GitHub workflows, node_modules, Vercel local files, env files). Internal files remain in the repository.

## Deployment/Security Exclusions

- `AUDIT_REPORT.md`
- `scripts/`
- `.github/`
- `node_modules/`
- `.vercel/`
- `.env*`

---

*Built with semantic HTML, accessible CSS, and minimal local scripts.*
