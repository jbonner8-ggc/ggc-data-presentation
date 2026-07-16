# Data-Driven Digital Communications at GGC

A Slidev presentation for Georgia Gwinnett College's Digital Communications Team retreat, covering the transition from connected dashboards to connected decisions.

## About

This deck walks through GGC's existing Data Studio analytics ecosystem — GA4, social media, media publications, advertising & brand, and enrollment data — and proposes an operational framework that connects dashboard insights directly to decisions. It also examines UGA's CVIOG model as a reference for centralized analytics serving multiple functions.

## Tech Stack

- **Slidev** v52+ — presentation framework
- **Theme:** `slidev-theme-tahta` (editorial variant)
- **Icons:** Carbon Design System (`@iconify-json/carbon`)
- **Engine:** UnoCSS (built into Slidev)

## Getting Started

```bash
npm install
npm run dev
```

Open http://localhost:3030

## Export to PDF

```bash
npm run export
```

## Notes

- All dashboard references use **Data Studio**, not Looker Studio
- GGC does not use Slate — the CRM migration is to **Element451** (AI-native)
- Social media data (6 channels) is live in Data Studio — not a gap
- Qlik enrollment data is imported via Excel spreadsheets into Data Studio
- Gold (`#d4a843`) is used for title accent bars only; green (`#00704a`) is the primary accent

## Slides

1. Title — From Connected Dashboards to Connected Decisions
2. Agenda — 6 topics overview
3. UGA's CVIOG Analytics Ecosystem
4. UGA vs. GGC: What We Share, What We Built
5. Current Dashboard Ecosystem
6. The Gap: From Data Infrastructure to Decision Infrastructure
7. The Unified Decision Framework
8. From Data to Decision: A Deeper Dive
9. Our Audience at Large
10. The Data Operations Framework
11. Let's Discuss
