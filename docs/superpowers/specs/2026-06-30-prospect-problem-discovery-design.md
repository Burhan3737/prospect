# Prospect — Problem Discovery Engine
### Design Spec · 2026-06-30

> A SaaS that mines Reddit to surface **real problems people are actively voicing and want solved** — clustered into themes, ranked by demand, and backed by the actual posts as evidence. It finds opportunities; it does not contact anyone.

---

## 1. Purpose & Users

**Problem being solved:** It is hectic and slow for builders to manually trawl Reddit and forums to find validated problems worth solving. Prospect automates the discovery and ranking, and proves each finding with linkable sources.

**Primary user:** an **idea-stage builder / founder** exploring where to build. They may arrive with a rough interest, a loose hypothesis, or nothing at all.

**Out of scope (user-side):** lead generation for an existing product (finding individual customers to sell to). This was explicitly considered and cut to keep the product single-purpose. May be revisited post-MVP as a separate mode.

---

## 2. Core Principles

These constrain every downstream decision. When a feature conflicts with one, the principle wins.

1. **Offload the owner.** Minimize human-in-the-loop. Low-friction input; the agent infers and self-corrects; it only asks a clarifying question when it detects it is off-track.
2. **Conversational, low-friction input.** The user talks about interests in plain language, or hands control to the agent ("auto-pilot").
3. **Persistent memory of the explored space.** The agent remembers the domain, the communities, the language buyers use, and what the user reacted to. It deepens over time rather than restarting.
4. **Learn from lightweight feedback.** A single 👍 / 👎 per problem both (a) teaches the agent's taste and (b) includes the problem in the user's brief. No approval gates, no separate curation step.
5. **Compliant by construction.** Official Reddit Data API (OAuth) only. Surface-and-link: link to public posts; do **not** build persistent dossiers on individuals or store personal data beyond what's needed to display a finding.
6. **Every claim is traceable.** No unsourced AI assertion. Every theme, quote, and number resolves to linkable original posts.
7. **Pluggable sources.** Reddit is the only MVP source, behind a source interface so Hacker News / Stack Exchange can be added later without touching the core.

---

## 3. The User Flow (5 steps)

The product is one continuous journey. It uses conversation where dialogue helps, a live scan where trust is earned, and ranked cards where scanning helps.

### Step 1 — Enter
- User types an interest in plain language (e.g. "tools for freelancers — invoicing & getting paid"), **or**
- Chooses **auto-pilot**: the agent selects a promising space and starts immediately (for users with no idea yet).
- Quick-start chips (e.g. "surprise me", suggested subreddits) lower the barrier further.

### Step 2 — Prospect (live)
- The search is **visualized in real time** — this is the product's signature differentiator.
- Communities light up as they're scanned (done ✓ / scanning ◴ / queued), real post titles stream by, a progress indicator advances, and "problem clusters forming" is surfaced.
- Showing the work earns trust before any result lands.

### Step 3 — Surface
- The scan resolves into **clustered problem themes**, rendered as ranked cards.
- Each card: one-line problem statement, a **demand score** (0–100) on the heat scale, post count + recency signal, source community, and a representative quote.
- User selects a card to focus.

### Step 4 — Dive (lean) & steer
The depth layer. **MVP = "Lean Dive":**
- **Why it scores** — the demand score broken into sub-metrics (Volume, Recency, Intensity, Unmet), each with a plain-English reason. Makes the score auditable.
- **A "worth building" verdict** — a short synthesized judgment.
- **The evidence** — the actual Reddit posts behind the cluster: subreddit, author, age, representative quote, and a direct "open on reddit ↗" link each; "show all N posts".
- **React** — 👍 / 👎 → adds to brief + teaches taste (single action, double duty).
- **Steer** — a follow-up command re-aims the hunt (e.g. "B2B only, ignore hobby projects").
- **Deferred to fast-follow:** an open-ended **conversational discussion** over the cluster's posts ("who feels this most? is anyone solving it?"). Shown in the UI as a locked, labeled affordance so the deferral is visible and has a home.

### Step 5 — Take it with you
- The **Opportunity Brief** assembles itself from the problems the user explored and 👍'd — nothing to compile by hand. An "Open report anytime" button makes it reachable mid-flow.
- Brief contents: the space explored, top opportunity(ies) with verdict + evidence, supporting problems, representative quotes/insights, and all source links.
- Three exits:
  - **Export** — MVP ships **one** format (Markdown or share link); others deferred.
  - **Keep watching** — turn on the always-on monitor (see §4).
  - **Save & resume** — persist memory to continue the thread later.

---

## 4. Engagement Modes

- **On-demand (first-run / exploration):** the user runs an exploration interactively. Instant gratification; also calibrates the agent from early feedback.
- **Always-on monitor (opt-in):** after a space is dialed in, the user flips on monitoring. On a schedule (default weekly), the agent re-scans the space, detects **newly emerging problems**, and delivers a **digest** (in-app inbox and/or email). Every digest line carries its source links.

---

## 5. Demand Scoring Model

A problem cluster's demand score (0–100) is a transparent composite of four sub-metrics, each independently displayed with a reason:

| Sub-metric | Captures | Example evidence shown |
|---|---|---|
| **Volume** | how many distinct posts express the problem | "41 distinct posts across 3 subreddits" |
| **Recency** | how current / trending it is | "28 of them in the last 30 days · trending ↑" |
| **Intensity** | frustration / urgency in the language | "strong frustration / urgency in the language" |
| **Unmet** | how underserved (tools named but abandoned, no good solution) | "4 existing tools named but abandoned" |

The composite weighting is a tunable parameter. The heat scale (pine → amber → persimmon) encodes the score consistently across the whole UI (cards, bars, badges).

---

## 6. Data Source & Compliance

- **MVP source:** Reddit, via the **official Reddit Data API (OAuth)**. Register an app, authenticate, query public posts/comments and search within rate limits. Free tier (~100 queries/min) is sufficient for MVP.
- **No scraping.** Scraping reddit.com and third-party resellers were considered and rejected for a SaaS due to terms-of-service and liability risk.
- **Surface-and-link guardrail:** the product links to public posts and shows representative quotes. It does **not** assemble persistent profiles/dossiers of individual users, and does not retain personal data beyond what is needed to render a finding. This guardrail is both an ethical/legal posture and a product principle.
- **Future sources (documented, not built):** Hacker News (open API), Stack Exchange (official API) are the natural next two — both official-API, public-content, intent-rich. Each is added as a source plugin implementing the same interface.

---

## 7. Components (boundaries & responsibilities)

Each unit has one clear purpose and a well-defined interface so it can be understood and tested independently.

- **Source Adapter (Reddit)** — given search terms / subreddits, returns normalized public posts/comments (text, author handle, permalink, timestamp, community). Implements the generic **Source interface** so future sources drop in without touching the core. *Depends on:* Reddit OAuth API.
- **Space & Memory Store** — persists each exploration "space": the domain, inferred subreddits, the buyer-language model, and the user's reactions/taste signals. *Consumed by:* the agent for targeting and the learning loop.
- **Prospecting Engine** — orchestrates a scan: expands an interest into communities + queries, pulls posts via the Source Adapter, and emits live progress events for the visualization. *Depends on:* Source Adapter, Space & Memory.
- **Clustering & Problem Extraction** — groups posts into problem themes, writes the one-line problem statement and representative quotes. *Depends on:* an LLM + the pulled posts.
- **Demand Scorer** — computes the four sub-metrics + composite score from a cluster's posts. Pure/auditable given its inputs.
- **Brief Assembler** — builds the Opportunity Brief from explored + 👍'd problems and their evidence; renders export format. *Depends on:* Space & Memory.
- **Monitor Scheduler** — for watched spaces, re-runs the engine on a schedule, diffs against known clusters, and produces digests. *Depends on:* Prospecting Engine, Space & Memory.
- **Web UI** — the 5-step journey (Enter / live Prospect / Surface / Lean Dive / Brief & close) in the warm "field-notes" visual system.

Data flow: `Enter → Prospecting Engine → Source Adapter → Clustering → Demand Scorer → Surface cards → Lean Dive (evidence + score) → 👍 → Brief Assembler / Memory → Close (export / monitor / resume)`.

---

## 8. MVP Scope

**In:**
- Reddit-only, official API, surface-and-link.
- The 5-step flow with **Lean Dive** (evidence + score rationale + verdict + 👍/👎 + steer).
- Demand scoring with the four transparent sub-metrics.
- Persistent space memory + lightweight taste learning.
- Auto-assembled Opportunity Brief with **one** export format.
- On-demand exploration; opt-in weekly monitor with digest.

**Out (deferred, with a home in the design):**
- Conversational discussion over evidence (first fast-follow).
- Additional sources (Hacker News, Stack Exchange).
- Multiple export formats / share-link + PDF + Markdown all at once.
- Lead-finding mode (finding individual customers).
- Pinning / manual report curation — **cut entirely** (redundant with 👍 + auto-brief; violated the offload principle).

---

## 9. Non-Goals

- Contacting or messaging anyone. Prospect finds; it never reaches out.
- Building user profiles / dossiers.
- Scraping or any non-sanctioned data access.
- Being a general social-listening or brand-monitoring tool.

---

## 10. Visual / Brand Direction

Warm **editorial / field-notes** aesthetic (decided against a dark, glowing "AI-demo" look):
- Bone-paper background with a faint dot-grid texture; crisp hairline borders.
- Type: Fraunces (display serif) + Hanken Grotesk (UI) + JetBrains Mono (data).
- One color system — the **heat scale**: pine (steady) → amber (rising) → persimmon (acute) — doubles as the demand legend.
- Motion reserved for high-impact moments: staggered reveals, animated heat bars, a live "scanning" pulse.

Reference mockups live in `.superpowers/brainstorm/` (interface comparison, flow storyboard, full single-screen app, lean-dive, and the 5-step walkthrough).

---

## 11. Risks & Open Questions

1. **Cluster/problem-statement quality** depends on LLM extraction; needs evaluation against real Reddit data early.
2. **Demand-score weighting** is unvalidated — the four-metric composite needs tuning against examples a human agrees with.
3. **Reddit API limits / policy changes** — rate limits and terms may constrain scan breadth; design must degrade gracefully.
4. **"Worth building" verdict** risks over-confidence; must stay evidence-anchored and clearly a heuristic, not a guarantee.
5. **Monitor noise** — weekly digests must surface genuinely *new* problems, not re-report known ones.
6. **Auto-pilot space selection** — how the agent picks a space from nothing needs a defined heuristic.

---

## 12. Success Criteria

- A user can go from a one-line interest (or auto-pilot) to a ranked, evidence-backed problem board in a single session, watching the scan happen live.
- Every surfaced problem's score and claims resolve to real, linkable Reddit posts.
- A user leaves with an auto-assembled Opportunity Brief without any manual curation.
- The agent measurably re-ranks/refines based on 👍/👎 without additional approval steps.
- All data access stays within Reddit's official API and the surface-and-link guardrail.
