# Prospect — Product Requirements & Architecture
**Single source of truth · v0.1 (draft for review) · 2026-07-01**

> One document, two halves: **Part A** is the PRD (problem, users, requirements, scope). **Part B** is the high-level architecture (components, data flow, models, integrations). Built on the design spec at `docs/superpowers/specs/2026-06-30-prospect-problem-discovery-design.md`.

**Assumed decisions (flag any to change):** Tech stack = **Next.js + TypeScript** (Postgres/Prisma). LLM = **Anthropic Claude** (tiered). Primary metric = **Activation**. Timeline = **solo builder, ~weeks to MVP**.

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
- AC: Three exits — Export (one format for MVP: Markdown or share link), Keep watching (weekly digest), Save & resume.

**US-6 — Monitor (opt-in, always-on).**
As a builder, I want the agent to keep watching a space after I leave.
- AC: Scheduled re-scan detects *newly emerging* problems (not re-reporting known ones).
- AC: Digest (in-app inbox and/or email) with source links per item.

### 2.3 Non-Goals (MVP)
- Contacting, messaging, or engaging anyone.
- Building persistent user profiles/dossiers.
- Sources other than Reddit (HN/Stack Exchange are roadmap).
- Lead-finding mode (finding customers for an existing product).
- The conversational "discuss with evidence" layer (first fast-follow).
- Multiple export formats simultaneously; pinning/manual report curation (cut).

## 3. Constraints & Assumptions
- **Compliance:** Official Reddit Data API (OAuth) only. Surface-and-link: store post references/permalinks + minimal cached text needed to render a finding; **do not** stockpile personal data or build people-databases.
- **Rate limits:** Reddit free tier ~100 queries/min — scans must budget and degrade gracefully.
- **Team/timeline:** solo, weeks-to-MVP; scope stays tight.

---

# PART B — Technical Architecture (High-Level)

## 4. Architecture Overview

```
Browser (Next.js/React UI)
   │  interest / auto-pilot          ▲ live scan events (SSE), board, dive, brief
   ▼                                 │
Next.js API (route handlers / server actions)
   ├── Prospecting Engine ──► Reddit Source Adapter ──► Reddit OAuth API
   │        │  (expand interest → subreddits+queries; pull posts; emit progress)
   │        ▼
   │   Clustering & Extraction ──► Claude (Haiku, Batch API + prompt caching)
   │        ▼
   │   Demand Scorer (Volume/Recency/Intensity/Unmet → 0–100)
   │        ▼
   │   Verdict & Synthesis ──► Claude (Sonnet/Opus)
   ├── Brief Assembler
   ├── Space & Memory Store ──► Postgres (Prisma)
   └── Monitor Scheduler (cron) ──► re-scan → diff → digest (email/inbox)
```

**Data flow:** `Enter → Prospecting Engine → Source Adapter (Reddit) → Clustering/Extraction (Claude Haiku) → Demand Scorer → Surface cards → Lean Dive (evidence + score + verdict) → 👍 → Brief/Memory → Close (export / monitor / resume)`.

## 5. Components (boundaries)

| Component | Responsibility | Depends on |
|---|---|---|
| **Web UI** | 5-step journey (Enter/Prospect/Surface/Lean Dive/Brief) in the warm "field-notes" visual system; live scan via SSE | API |
| **Source Adapter (Reddit)** | Given queries/subreddits → normalized public posts (text, author handle, permalink, ts, community). Implements a generic **Source** interface for future plugins | Reddit OAuth API |
| **Prospecting Engine** | Expand interest → communities+queries; orchestrate pulls; emit live progress events | Source Adapter, Memory |
| **Clustering & Extraction** | Group posts into problem themes; write one-line statement + representative quotes | Claude (Haiku) |
| **Demand Scorer** | Compute 4 sub-metrics + composite; auditable given inputs | (pure) |
| **Verdict & Synthesis** | "worth building" judgment + brief prose | Claude (Sonnet/Opus) |
| **Brief Assembler** | Build Opportunity Brief from explored + 👍'd problems; render export | Memory |
| **Space & Memory Store** | Persist space (domain, subreddits, buyer-language model, taste signals, cached findings) | Postgres |
| **Monitor Scheduler** | Cron re-scan of watched spaces; diff vs known clusters; produce digests | Prospecting Engine, Memory |

## 6. AI System Requirements

### 6.1 Model selection (Anthropic Claude — tiered for cost)
| Stage | Model | ID | Why |
|---|---|---|---|
| High-volume clustering & extraction over many posts | **Claude Haiku 4.5** | `claude-haiku-4-5` | Cheapest ($1/$5 per MTok), fast; extraction/classification is Haiku-appropriate |
| Problem-statement synthesis, demand rationale, "worth building" verdict | **Claude Sonnet 4.6** (default) → **Opus 4.8** for hardest calls | `claude-sonnet-4-6` ($3/$15) / `claude-opus-4-8` ($5/$25) | Higher-quality reasoning/synthesis on the small number of surfaced clusters |

- Use `output_config: { format: {...} }` (structured outputs) for clustering/scoring so results are typed, not parsed from prose.
- Use `thinking: { type: "adaptive" }` on synthesis/verdict calls where reasoning quality matters.

### 6.2 Cost controls (batch processing many posts)
- **Message Batches API** for the bulk clustering/extraction pass over a scan's posts → **50% cost reduction**, async (most batches finish < 1h). Fits the "watch it work / come back to the board" UX and the monitor's scheduled re-scans.
- **Prompt caching** of the shared extraction instructions/system prompt across the many per-post/per-chunk requests (cache reads ~0.1× input) — big win when the same instructions front every request in a scan.
- Budget scans against Reddit rate limits and a per-scan token cap.

### 6.3 Evaluation strategy (output quality)
- **Cluster/extraction eval:** curated set of real Reddit threads with human-labeled "expected problem themes"; measure precision/recall of extracted clusters. Target: ≥ 80% agreement on a held-out set before launch.
- **Demand-score eval:** human ranks a sample of problems; measure rank correlation vs the composite score; tune weights.
- **Verdict eval:** spot-check "worth building" against human judgment; ensure it stays evidence-anchored and hedged (heuristic, not guarantee).
- **Evidence integrity check (automated):** assert every surfaced quote/number resolves to a valid Reddit permalink; fail the render if not.

## 7. Integration Points
- **Reddit Data API (OAuth app)** — registered app; token management; search + listings for public posts/comments.
- **Anthropic API** — Messages, Batches, structured outputs, prompt caching (SDK: `@anthropic-ai/sdk`).
- **Postgres (Prisma)** — users, spaces, memory/taste, cached findings (references), monitors, digests.
- **Auth** — email-based accounts (session cookies).
- **Email** — transactional provider for digests (MVP: single provider).
- **Scheduler** — cron for the monitor (platform cron or a small queue).

## 8. Security & Privacy
- Reddit access strictly via official API; **no scraping**, no third-party resellers.
- **Surface-and-link data minimization:** persist permalinks + the minimal cached snippet needed to display a finding; no long-term storage of personal data; no derived per-person profiles.
- Secrets (Reddit + Anthropic keys) server-side only, via env/secret store; never shipped to the client.
- Per-user data isolation in Postgres; standard session security.

## 9. Commands (Next.js + TypeScript baseline)
```
Dev:    npm run dev
Build:  npm run build
Test:   npm test
Lint:   npm run lint
DB:     npx prisma migrate dev   /   npx prisma studio
```

## 10. Risks & Roadmap

### 10.1 Technical Risks
- **Cluster/extraction quality** (LLM-dependent) → mitigate with the eval set + Batch iteration.
- **Demand-score calibration** (unvalidated weights) → tune against human ranking early.
- **Reddit API limits / policy** → budget, cache, degrade gracefully; isolate behind the Source Adapter.
- **Verdict over-confidence** → keep evidence-anchored, clearly a heuristic.
- **Monitor noise** (re-reporting known problems) → diff against stored clusters; only surface genuinely new.
- **LLM cost at scale** → Batch API + prompt caching + Haiku for the bulk pass; per-scan token caps.
- **Auto-pilot space selection** (from nothing) → defined heuristic; fall back to asking one question.

### 10.2 Phased Rollout
- **MVP** — Reddit-only; 5-step flow with **Lean Dive**; tiered Claude pipeline (Haiku bulk + Sonnet/Opus synthesis) via Batch + caching; transparent demand score; persistent memory + 👍/👎 learning; auto-assembled brief with one export format; opt-in weekly monitor.
- **v1.1** — conversational "discuss with the evidence" (grounded Q&A over a cluster's posts); second export format.
- **v2.0** — additional sources via the Source interface (**Hacker News**, then **Stack Exchange**); richer monitoring; optional lead-finding mode as a separate product line.

## 11. Success Criteria (Definition of Done for MVP)
- A user goes from a one-line interest (or auto-pilot) to a ranked, evidence-backed board in one session, watching the scan live.
- Every surfaced problem's score and claims resolve to real Reddit permalinks (automated check passes).
- The user leaves with an auto-assembled Opportunity Brief — no manual curation.
- 👍/👎 measurably re-ranks/refines without extra approval steps (test harness).
- All data access stays within Reddit's official API and the surface-and-link guardrail.

## 12. Open Questions
1. Export format for MVP: **Markdown file** vs **shareable link** (pick one).
2. Monitor default cadence: weekly (assumed) vs configurable.
3. `git init` for versioning this repo — yes/no.
