# Prospect — Product Requirements & Architecture
**Single source of truth · v0.5 (draft for review) · 2026-07-04**

> One document, two halves: **Part A** is the PRD (problem, users, requirements, scope). **Part B** is the architecture (components, data flow, stack, folder structure). Built on the design spec at `docs/superpowers/specs/2026-06-30-prospect-problem-discovery-design.md`.

**Decisions locked:** Tech stack = **React (Vite) + Node/Express**, **plain JavaScript** (not Next.js, not TypeScript). LLM = **Google Gemini Flash (free tier)** behind a swappable `LLMProvider` interface (Claude as a later quality upgrade). Data = **SQLite + Prisma**. Auth = **email + session cookie**. Export = **downloadable PDF**. Monitor cadence = **weekly** (configurable later). Primary metric = **Activation**. Timeline = **solo builder, ~weeks to MVP**. Guiding rule: **keep the first phase simple — do not over-engineer.**

---

# PART A — Product Requirements

## 1. Executive Summary

- **Problem Statement.** Builders waste hours manually trawling Reddit to find validated problems worth solving, with no way to rank what's real or prove demand.
- **Proposed Solution.** Prospect mines Reddit (official API) to surface real, actively-voiced problems — clustered into themes, ranked by a transparent demand score, and backed by the actual posts as evidence. It finds opportunities; it never contacts anyone.
- **Success Criteria (measurable KPIs):**
  1. **Activation (primary):** ≥ 60% of new users reach a ranked, evidence-backed problem board in their first session.
  2. **Time-to-first-board:** median < 90 seconds from interest submitted to first ranked board rendered.
  3. **Evidence integrity:** 100% of surfaced problems and demand scores resolve to linkable Reddit permalinks (hard requirement — zero unsourced claims).
  4. **Perceived relevance:** ≥ 50% 👍 rate on surfaced problems across the first 20 user reactions per space.
  5. **Learning signal:** measurable re-ranking of the board after ≥ 3 👍/👎 reactions in a space (verified by test harness).

## 2. User Experience & Functionality

### 2.1 User Personas
- **Primary — "Idea-stage builder."** A solo founder/indie hacker exploring where to build. Arrives with a rough interest, a loose hypothesis, or nothing. Wants validated problems + proof of demand, with minimal manual effort.
- **Secondary — "Builder with a thesis."** Has a hunch ("freelancers struggle with invoicing") and wants it validated/expanded before committing.

### 2.2 User Stories & Acceptance Criteria

**US-1 — Enter (low-friction start).**
As a builder, I want to describe an interest in plain language (or let the agent auto-pick a space) so I can start without configuration.
- AC: Free-text interest accepted; agent infers subreddits + query terms.
- AC: "Auto-pilot" option selects a promising space with no input.
- AC: Agent asks a clarifying question *only* when it detects it's off-track.

**US-2 — Prospect (live search).**
As a builder, I want to watch the search happen so I trust the results.
- AC: UI shows communities being scanned (queued/scanning/done), streamed post titles, progress, and "clusters forming."
- AC: Progress reflects real API activity, not a fake animation.

**US-3 — Surface (ranked problems).**
As a builder, I want problems ranked by demand so I can scan the best first.
- AC: Board renders clustered problem cards with a one-line statement, demand score (0–100), post count, recency signal, source community, and a representative quote.
- AC: Cards sorted by demand descending by default.

**US-4 — Dive (lean, MVP).**
As a builder, I want to judge a problem from evidence.
- AC: Shows the "why it scores" breakdown (Volume/Recency/Intensity/Unmet), each with a plain-English reason.
- AC: Shows a "worth building" verdict.
- AC: Shows the actual Reddit posts (subreddit, author, age, quote, permalink) with "show all N".
- AC: 👍/👎 reaction adds the problem to the brief and updates taste.
- AC: A follow-up command re-aims the exploration (e.g., "B2B only").
- AC (deferred): open-ended "discuss with the evidence" chat is shown as a locked FAST-FOLLOW affordance.

**US-5 — Take it with you (brief + close).**
As a builder, I want a takeaway and control over what continues.
- AC: Opportunity Brief auto-assembles from explored + 👍'd problems (no manual curation).
- AC: "Open report anytime" available mid-flow.
- AC: Three exits — **Export (single format: a downloadable, readable PDF of the brief)**, Keep watching (weekly digest), Save & resume.

**US-6 — Monitor (opt-in, always-on).**
As a builder, I want the agent to keep watching a space after I leave.
- AC: A scheduled re-scan runs on a **cadence** (MVP default: **weekly**) and detects *newly emerging* problems (not re-reporting known ones).
- AC: Digest (in-app inbox and/or email) with source links per item.

### 2.3 Non-Goals (MVP)
- Contacting, messaging, or engaging anyone.
- Building persistent user profiles/dossiers.
- Sources other than Reddit (HN/Stack Exchange are roadmap).
- Lead-finding mode (finding customers for an existing product).
- The conversational "discuss with evidence" layer (first fast-follow).
- Multiple export formats; pinning/manual report curation (cut).
- An open-ended autonomous agent (see §11 — the engine is a fixed pipeline for MVP).

## 3. Constraints & Assumptions
- **Free for MVP:** Reddit API (free tier) + Gemini Flash (free tier) + SQLite (no infra) + local/Hobby hosting. No paid dependencies to build and run the MVP.
- **Compliance:** Official Reddit Data API (OAuth) only. Surface-and-link: store post references/permalinks + minimal cached text needed to render a finding; **do not** stockpile personal data or build people-databases.
- **Rate limits:** Reddit free tier ~100 queries/min and Gemini free-tier request limits — scans must budget and degrade gracefully.
- **Team/timeline:** solo, weeks-to-MVP; scope stays tight; simplicity over cleverness.

---

# PART B — Architecture

## 4. Overview & Guiding Principle

A **simple two-part monolith**: a plain **React (Vite) SPA** in **JavaScript** talking to a small **Node/Express** server (also plain JavaScript) over a REST API. The server holds all secrets, talks to Reddit and the LLM, owns the SQLite database, and runs scans as **in-process background tasks** with the browser **polling** for progress. A **node-cron** job inside the same server process powers the opt-in monitor. **No queues, no serverless, no external scheduler, no hosted DB, no TypeScript build step** in phase one — those are deferred until real need justifies them.

## 5. High-Level Architecture

```
┌────────────────────────┐        REST / JSON (poll for progress)        ┌──────────────────────────────────────┐
│  React SPA (Vite, JS)  │  ───────────────────────────────────────────► │  Node / Express server (JavaScript)   │
│  explore · board ·     │  ◄─────────────────────────────────────────── │                                       │
│  dive · brief          │        board / dive / brief / status          │  ┌─ API routes ──────────────────────┐ │
└────────────────────────┘                                               │  │ auth · start scan · scan status · │ │
                                                                          │  │ board · dive · react · brief(PDF) │ │
                                                                          │  └───────────────────────────────────┘ │
                                                                          │  ┌─ Prospecting Engine (pipeline) ───┐ │
                                                                          │  │ expand → scan → cluster → score → │ │──► Reddit OAuth API (free)
                                                                          │  │ verdict   (writes progress rows)  │ │──► LLMProvider ──► Gemini Flash (free)
                                                                          │  └───────────────────────────────────┘ │        └ (swap) Claude (later)
                                                                          │  Brief Assembler (→ PDF) · Memory      │
                                                                          │  node-cron Monitor (in-process)        │
                                                                          │            │                           │
                                                                          │            ▼                           │
                                                                          │      SQLite (via Prisma)               │
                                                                          └──────────────────────────────────────┘
```

**Runtime model:** `start scan` returns immediately with a `scanId`; the engine runs as a background task in the Node process, writing `scan_events` + results to SQLite; the SPA polls `GET /scans/:id/status` (~1–2s) to animate the live Prospect view, then loads the board when the scan completes.

## 6. Components

| Component | Responsibility | Tech |
|---|---|---|
| **React SPA** | 5-step journey (Enter/Prospect/Surface/Lean Dive/Brief) in the warm "field-notes" visual system; polls scan status | Vite + React (JS) |
| **Express API** | REST endpoints; email+session auth; kicks off scans; serves board/dive/brief/status | Node + Express (JS) |
| **Source Adapter (Reddit)** | Given queries/subreddits → normalized public posts (text, author handle, permalink, ts, community). Implements a generic **Source** interface for future plugins | Reddit OAuth API |
| **Prospecting Engine** | The pipeline: expand interest → communities+queries; pull posts; cluster; score; verdict; emit progress rows | JS module |
| **LLMProvider** | One interface, swappable adapters. MVP: Gemini Flash. Later: Claude | `@google/generative-ai` (MVP) |
| **Demand Scorer** | Compute 4 sub-metrics + composite (0–100); auditable given inputs | plain JS |
| **Brief Assembler** | Build Opportunity Brief from explored + 👍'd problems; render a downloadable PDF | JS module + lightweight PDF lib |
| **Space & Memory Store** | Persist space (domain, subreddits, buyer-language notes, taste signals, cached findings) | Prisma / SQLite |
| **Monitor** | node-cron re-scan of watched spaces on a cadence; diff vs known clusters; produce digests | node-cron |

## 7. Tech Stack Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Frontend | **React (Vite) SPA, plain JavaScript** | User knows plain React/JS; no Next.js or TypeScript build overhead |
| Backend | **Node + Express (JavaScript)** | Natural home for in-process scan jobs + cron; serves the built SPA in prod (single deploy) |
| Database | **SQLite + Prisma** | Zero infra, free, file-based; Prisma keeps a clean migration path to Postgres later |
| LLM | **Gemini Flash (free)** behind `LLMProvider` | Free for MVP; interface prevents lock-in; swap to Claude for quality later via one env var |
| Data source | **Reddit Data API (OAuth)** | Only sanctioned, free, intent-rich source; behind the Source interface |
| Auth | **Email + session cookie** | Minimal, no external vendor; sessions in SQLite. Magic-link/OAuth deferred |
| Export | **Downloadable PDF** | The one takeaway format; simple, readable, portable. A lightweight PDF lib — no headless-browser complexity |
| Background work | **In-process async task + node-cron** | No queue/scheduler service; simplest thing that works for MVP volume |
| Hosting | **Local / single Node host** | Express serves API + built SPA together; free |

## 8. Directory Structure

```
prospect/
├── client/                      # React SPA (Vite, plain JS)
│   └── src/
│       ├── components/          # UI: cards, heat bars, scan view (warm field-notes system)
│       ├── pages/               # explore · board · dive · brief
│       ├── lib/                 # api client, polling hooks
│       └── main.jsx
├── server/                      # Node + Express (plain JS)
│   └── src/
│       ├── routes/              # auth · scan (start/status) · board · dive · react · brief(pdf)
│       ├── reddit/              # Source Adapter (impl of generic Source interface)
│       ├── llm/                 # LLMProvider interface + gemini adapter (claude later)
│       ├── engine/              # the pipeline: expand → scan → cluster → score → verdict
│       ├── brief/               # Opportunity Brief assembler + PDF renderer
│       ├── memory/              # space & taste store access
│       ├── jobs/                # in-process scan runner + node-cron monitor
│       ├── db/                  # prisma client + queries
│       └── index.js             # Express app; serves built client in prod
├── prisma/
│   └── schema.prisma            # data model (SQLite for MVP)
├── docs/                        # PRD.md (this file) + design spec
└── package.json                 # workspaces (client + server), or root scripts
```

## 9. Data Model (SQLite via Prisma — MVP shape)

| Table | Key fields | Notes |
|---|---|---|
| `User` | id, email, passwordHash, createdAt | Email + session auth |
| `Session` | id, userId, token, expiresAt | Server-side sessions |
| `Space` | id, userId, title, domain, subreddits[], languageNotes | The persistent exploration + memory |
| `Scan` | id, spaceId, status, startedAt, finishedAt | One run; interactive or monitor |
| `ScanEvent` | id, scanId, type, payload, ts | Live-progress rows the SPA polls |
| `Problem` | id, spaceId, scanId, statement, score, subMetrics(json), verdict | A clustered theme |
| `Evidence` | id, problemId, permalink, subreddit, author, quote, postedAt | Surface-and-link only |
| `Reaction` | id, problemId, userId, value(👍/👎), ts | Feeds brief + taste learning |
| `Monitor` | id, spaceId, cadence, lastRunAt, enabled | Opt-in watching |

> Data minimization: `Evidence` stores permalinks + short quotes needed to render a finding — no full-user profiles, no bulk personal data.

## 10. Key Data Flow (interactive scan)

1. User submits interest (or auto-pilot). SPA `POST /scans` → server creates `Scan`, starts the background task, returns `scanId`.
2. Engine: expand interest → subreddits + query terms (LLMProvider) → pull a bounded set of posts (Reddit adapter), writing `ScanEvent` rows (communities scanning, posts read).
3. Engine: cluster posts into problem themes + extract quotes (LLMProvider), score each (Demand Scorer), synthesize verdict (LLMProvider) → write `Problem` + `Evidence`.
4. SPA polls `GET /scans/:id/status` (~1–2s) to animate the live view; on `finished`, loads the board.
5. User opens a card → `GET /problems/:id` (why-it-scores + evidence + verdict). 👍/👎 → `POST /reactions` (updates brief + taste). Follow-up re-aims → new scoped scan.
6. Brief auto-assembles from explored + 👍'd problems; **Export → PDF** downloaded from the server.

## 11. The Engine: a Defined Pipeline, NOT an Autonomous Agent (MVP)

For MVP the "agent" is a **fixed, linear pipeline** — a known sequence of stages, run in order, with the LLM used at specific stages to fill in content. It is **not** an open-ended agent that decides its own next action from a toolbox and loops until "done."

```
[Enter] → expand → scan → cluster → score → verdict → [Board]
            (LLM)  (Reddit) (LLM)  (rules)  (LLM)
```

- **Deterministic control flow.** Our code decides the order; the LLM only produces content at the expand / cluster / verdict steps. Predictable, cheap, and easy to debug — the right call for a first phase.
- **The only "loops" are simple and bounded:**
  - **Refine loop (human-driven):** user gives a follow-up ("B2B only") → we re-run a *scoped* pipeline pass. Not autonomous.
  - **Monitor loop (time-driven):** node-cron re-runs the pipeline on a cadence. Not autonomous.
- **Deferred (v1.1+):** a more agentic version where the model self-directs — e.g., decides which subreddits/queries to try next, judges whether results are strong enough, and iterates on its own (a multi-node/tool-using loop). We are intentionally *not* building that yet.

## 11a. How It Works Technically — Engine Internals

The engine has two layers. The **data-acquisition layer** is deliberately *mechanical* (no LLM deciding control flow); the **intelligence layer** is where the LLM works, tightly grounded. Key insight: **getting the right data is a retrieval + filtering problem, not an LLM problem** — Reddit search + ranking do the heavy lifting, so the LLM only ever sees a small, curated shortlist.

```
INTEREST
  │
  ▼  ── Data-acquisition layer (deterministic, no agent) ──────────────
  1. EXPAND   (LLM, 1 call) interest → candidate subreddits + search queries
  2. FETCH    (Reddit API)  search those subreddits/terms → pool of posts
  3. RANK     (rules)       score pool by relevance + engagement + recency
  4. SHORTLIST(rules)       take top N (hard cap ~150 posts)
  │
  ▼  ── Intelligence layer (LLM, grounded) ───────────────────────────
  5. MAP      (LLM, batched) 10–20 posts/batch → candidate problems,
                             each with source post IDs + verbatim quote
  6. VERIFY   (code)         drop any citation/quote that isn't real
  7. REDUCE   (LLM, 1 call)  merge/dedupe candidates → clustered themes
  8. SCORE    (mixed)        Volume+Recency from data; Intensity+Unmet from LLM
  │
  ▼
RANKED BOARD (every claim links to a real Reddit permalink)
```

### 11a.1 Data-Acquisition Layer (getting the *right* data)
Deterministic **retrieve-then-filter** (MVP choice "A" — no agent in this layer):
1. **Expand** — one LLM call turns the user's interest into candidate **subreddits + search queries**; we validate the subreddits exist via the Reddit API.
2. **Fetch** — run Reddit search across those subreddits/terms; pull **posts (submissions)** sorted by relevance/top (deep comment trees deferred).
3. **Rank** — score the fetched pool with a **rules formula**: relevance (keyword/text overlap with the interest) + engagement (upvotes + comments = it resonated) + recency.
4. **Shortlist** — keep the **top N** (hard cap ~150). Only this curated shortlist enters the intelligence layer.
- **Problem-detection is folded into extraction** (§11a.2), not a separate pass, for MVP. If the board turns out noisy with non-problems, a cheap batched "problem? yes/no" pre-filter is the targeted fix.

### 11a.2 Intelligence Layer (extraction + grouping)
**Map-reduce** over the shortlist:
- **Map** — split posts into small batches (10–20); for each batch, Gemini extracts candidate problems under a **closed-world prompt** (*use only these posts; skip posts with no genuine problem*). Every candidate must return its **source post IDs** and a **verbatim quote**.
- **Reduce** — a second Gemini pass merges/dedupes the candidates into the final **clustered problem themes**.
- **Structured output** — Gemini returns a fixed JSON schema per cluster: `{ statement, memberPostIds[], quote, intensity, unmetNote }`. Malformed responses are rejected/repaired, never guessed.
- **Scoring (Demand Scorer)** — **Volume** (cluster post count) and **Recency** (timestamps) are computed **from the data, not the LLM**, so they can't be faked; **Intensity** (frustration in language) and **Unmet** (tools named but abandoned) are LLM-judged *with cited evidence*; the composite 0–100 is a rules formula over the four.

### 11a.3 Reliability & Guardrails
**Anti-hallucination (grounding):**
- Closed-world prompting (no outside knowledge).
- Mandatory citations — problems cite post IDs, quotes are verbatim.
- **Verification pass in plain code** — check each cited post ID exists in the batch and each quote is a real substring of that post; **drop anything that fails.** This is what enforces the "100% evidence integrity" KPI — a fabricated problem or quote can't reach the board.
- Data-derived Volume/Recency (can't be hallucinated).
- Structured JSON output (guaranteed shape).

**Timeout & error handling:**
- Small batched calls → no single request large enough to stall.
- Per-call **timeout + retries** with exponential backoff (≈2 retries).
- **Gemini free-tier rate-limit handling** — small concurrency cap + queue + backoff on 429s.
- **Graceful degradation** — a batch that fails after retries is **skipped**, the scan still produces a board from the rest, and the gap is **logged** (no silent "covered everything" claim).
- **Resumable** — the scan is a background task writing progress to SQLite, so a crash leaves a partial, resumable state.
- **Hard scan budget** — caps on posts (N) and total LLM calls per scan → bounded time and cost, always.

## 12. What NOT to Over-Engineer (MVP)

| Area | Keep Simple | Avoid (for now) |
|---|---|---|
| Engine | Fixed linear pipeline | Autonomous multi-node/tool-using agent |
| Jobs | In-process async + node-cron | Queues, Inngest, serverless workers |
| LLM | Single Gemini Flash model, sync calls | Batch API, multi-model tiering, embeddings/vector clustering |
| Clustering | LLM map-reduce over a **bounded** post set (few hundred) | Embedding pipelines, vector DBs |
| DB | SQLite, single file | Postgres, read replicas, sharding |
| Realtime | Poll a status endpoint | SSE/WebSockets/realtime services |
| Export | One PDF via a lightweight lib | Headless-browser rendering, multiple formats |
| Auth | Email + session cookie | Custom JWT infra, OAuth providers |
| Language | Plain JavaScript | TypeScript build pipeline |

## 13. Risks & Roadmap

### 13.1 Technical Risks
- **Cluster/extraction quality** (LLM-dependent) → early eval set; Gemini→Claude swap available if quality lags.
- **Demand-score calibration** (unvalidated weights) → tune against human ranking early.
- **Reddit + Gemini free-tier limits** → bound posts per scan, budget requests, degrade gracefully.
- **Verdict over-confidence** → keep evidence-anchored, clearly a heuristic.
- **Monitor noise** → diff against stored clusters; only surface genuinely new.

### 13.2 Phased Rollout
- **MVP** — React+Express monolith (plain JS); Reddit-only; 5-step flow with **Lean Dive**; **Gemini Flash** (free) via `LLMProvider`; fixed pipeline; in-process scan + weekly node-cron monitor; SQLite; email+session auth; transparent demand score; memory + 👍/👎 learning; auto-assembled brief exported as **PDF**.
- **v1.1** — swap/allow **Claude** for higher-quality synthesis; conversational "discuss with the evidence"; Batch API + prompt caching for the monitor's cost savings; a more agentic (self-directing) engine option.
- **v2.0** — Postgres; additional sources via the Source interface (**Hacker News**, then **Stack Exchange**); embeddings-based clustering for scale; richer monitoring; optional lead-finding mode as a separate line.

## 14. Success Criteria (Definition of Done for MVP)
- A user goes from a one-line interest (or auto-pilot) to a ranked, evidence-backed board in one session, watching the scan live.
- Every surfaced problem's score and claims resolve to real Reddit permalinks (automated check passes).
- The user leaves with an auto-assembled Opportunity Brief, exportable as a readable PDF — no manual curation.
- 👍/👎 measurably re-ranks/refines without extra approval steps (test harness).
- All data access stays within Reddit's official API; runs entirely on free tiers.

## 15. Resolved Decisions
Export = **PDF** · Auth = **email + session** · Language = **plain JavaScript** · Monitor cadence = **weekly** default (configurable later) · Engine = **fixed pipeline** (not autonomous). No blocking open questions remain; PDF styling and monitor configurability are build-time details.

## 16. Future Considerations

Everything below is **deliberately out of MVP scope** — captured here so the MVP architecture doesn't paint us into a corner. The through-line is the **shared-space / semantic cache** (§16.2): it improves results, slashes cost, *and* is what makes concurrent scale affordable — the single highest-leverage future investment.

### 16.1 Better, more efficient results for the user
- **Agentic retrieval loop.** Upgrade the fixed pipeline into a self-directing searcher: if clusters come back weak, it tries different subreddits/queries and judges when it has enough (the deferred multi-node/tool-using agent from §11).
- **Embeddings + vector clustering.** More consistent semantic grouping than LLM-only; unlocks **cross-scan dedup** (never re-surface a known problem) and **incremental scans** (only new posts since last run).
- **Feedback-trained ranking.** Learn the demand-score weights from aggregate 👍/👎 so the score calibrates to what builders actually value; per-user taste becomes a real relevance model.
- **Cross-source triangulation.** A problem confirmed on Reddit *and* Hacker News *and* review sites scores higher and reads as more real.
- **Trend / velocity.** Time-series across scans to answer "is this problem *growing*?" — surfaces rising opportunities, not just large ones.
- **Conversational dive** (v1.1) — grounded Q&A over a cluster's posts.

### 16.2 Cost efficiency (LLM calls, caching, hallucination)
- **Shared-space cache (highest leverage).** Cache scan results keyed by a **space / post-set hash** so users exploring overlapping spaces reuse an existing board — large cost + latency win.
- **Semantic cache.** Embedding-based match of similar interests → reuse a recent board instead of a fresh scan.
- **Provider prompt caching** of the shared extraction/system prompt (~0.1× on cached tokens).
- **Batch API** for the (non-interactive) monitor → ~50% cheaper.
- **Model tiering & routing.** Cheap model for extraction, stronger model only for the few synthesis/verdict calls; route by difficulty.
- **Token hygiene.** Strip boilerplate, cap tokens per post, adaptive batch sizing (single-pass when N is small).
- **Confidence gating.** Skip reprocessing low-value clusters (hallucination re-work is also wasted spend; the §11a.3 verification already prevents most of it).

### 16.3 Scaling to many concurrent users (architecture)
- **Jobs: in-process → real queue + workers** (e.g. BullMQ/Redis or a managed queue). Scans run on horizontally-scalable workers, not the web process.
- **DB: SQLite → Postgres**; add **Redis** for hot cache, shared boards, and rate-limit tokens.
- **Progress: polling → SSE/WebSockets or pub/sub** once poll load is high.
- **Stateless API behind a load balancer;** web and workers scale independently; SPA served from a CDN.
- **Shared, rate-limited Reddit fetch service** — a global token bucket so many users don't blow the API quota; queue + backoff (possibly multiple pooled API apps).
- **LLM cost governance** — per-user/tier **spend caps**, concurrency control, **usage metering → billing**, provider fallback.
- **Multi-tenancy** — per-user data isolation, per-tenant quotas.
- **Observability** — logging, metrics, tracing, and **cost + hallucination-rate dashboards** with alerting.
- **Reliability at scale** — idempotent jobs, retries, a dead-letter queue for failed scans; data-retention/pruning for compliance + cost.
