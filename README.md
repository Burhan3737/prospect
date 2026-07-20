# Prospect

**Find real problems worth solving.** Prospect mines Reddit to surface problems people are *actively voicing and want solved* — clustered into themes, ranked by demand, and backed by the actual posts as evidence. It **finds opportunities; it never contacts anyone.**

For idea-stage builders deciding what to build next.

---

## What it does (the 5-step flow)

1. **Enter** — describe an interest in plain language, or hit auto-pilot.
2. **Prospect** — watch it scan Reddit live (communities, posts, clusters forming).
3. **Surface** — get a board of real problems, ranked by a 0–100 demand score.
4. **Dive** — open one: *why* it scores, the actual posts behind it, a "worth building" read; react 👍/👎.
5. **Take it with you** — an auto-built **Opportunity Brief** (download as PDF), or keep it **watching** weekly.

**Nothing is unsourced** — every problem, quote, and number links back to a real Reddit post.

## How it works (in a sentence)

A fixed pipeline — `expand → fetch → rank → shortlist → map → verify → reduce → score` — where the LLM only fills in content at a few stages, and **a code-side verification gate drops anything it can't match to a real post.** That's how we get grounded, evidence-backed results without hallucination, and small batched calls keep it from timing out. It's a defined pipeline, *not* an autonomous agent.

## Tech stack (MVP — all free-tier)

- **Frontend:** React (Vite), plain JavaScript
- **Backend:** Node + Express (plain JavaScript)
- **Data:** SQLite via Prisma
- **LLM:** Google Gemini Flash, behind a swappable `LLMProvider` interface (Claude later)
- **Source:** Reddit Data API (OAuth) — official, sanctioned, surface-and-link
- **Jobs:** in-process scan tasks + `node-cron` weekly monitor
- **Auth:** email + session · **Export:** PDF

## Project structure

```
prospect/
├── README.md            ← you are here
├── human-docs/          ← quick-look explainers (open in a browser)
│   ├── index.html         ·  docs hub — start here
│   ├── product-overview.html ·  what it does (the user journey)
│   ├── agent-harness.html    ·  how a scan runs (the agent loop)
│   └── architecture.html     ·  how it's built (system architecture)
├── docs/
│   ├── PRD.md           ← the source of truth (product + architecture)
│   └── superpowers/specs/  ·  original design spec
├── client/              ← React SPA            (to be built)
├── server/              ← Node/Express + engine (to be built)
└── prisma/              ← schema (SQLite)       (to be built)
```

## Documentation

| I want to… | Open |
|---|---|
| Understand the product in 1 minute | [`human-docs/product-overview.html`](human-docs/product-overview.html) |
| See how a scan actually runs | [`human-docs/agent-harness.html`](human-docs/agent-harness.html) |
| See how it's built | [`human-docs/architecture.html`](human-docs/architecture.html) |
| Read the full spec | [`docs/PRD.md`](docs/PRD.md) |
| Browse everything | [`human-docs/index.html`](human-docs/index.html) |

> The HTML explainers are best opened locally in a browser. `docs/PRD.md` renders on GitHub.

## Status

**In design / pre-build.** The product vision, PRD, and architecture are complete; the codebase (`client/`, `server/`, `prisma/`) is next. Everything is scoped to run on free tiers for the MVP.

## Principles

- **Offload the human** — minimal in-the-loop; the agent does the digging.
- **Every claim is traceable** — no unsourced AI assertions.
- **Compliant by construction** — official Reddit API only; link to public posts, don't stockpile personal data.
- **Keep the first phase simple** — don't over-engineer.
