# Case studies — AI systems that run in production

Three systems I built for real businesses. Each one is written as an engineering
decision record, not a portfolio caption: the constraint, the architecture, the
hard call, and what I would change.

Most of this code is client-owned or private. The live links and the reasoning
are the evidence.

---

## 1. Multi-tenant jewellery rewards platform

**Live:** https://jriq.in/gift
**Stack:** React, TypeScript, Supabase, PostgreSQL, Row-Level Security, Vercel

### The problem
Jewellery stores run seasonal "spin the wheel" campaigns. The usual
implementation picks the reward in the browser, which means the reward is a
client-side suggestion, not a business decision. Stores also need to know which
claim codes were issued, and a customer must not be able to submit the same
purchase twice.

### Constraints
- One codebase, many stores; store A must never see store B's customers.
- The reward must be chosen on the server, from a store-approved pool.
- Retries must be safe: a double-tap on a slow connection cannot issue two codes.
- The public page can only do one thing: submit an entry.
- The browser is untrusted; the anon key is public by design.

### Architecture

```
customer (public slug)
      │
      ▼
React SPA ── anon key ──► Supabase
                            │
                            ├─ RLS: active campaign config only
                            └─ RPC submit_customer_entry(slug, phone, amount, request_id)
                                  │
                                  ├─ resolve tenant by slug
                                  ├─ validate amount + phone
                                  ├─ select one active tier/reward (atomic)
                                  ├─ snapshot the award
                                  └─ insert submission (unique request_id)
```

Collection is a separate authenticated RPC, `mark_submission_collected`, which
checks the caller's tenant membership and refuses duplicate claims.

### The hard call
I did not put reward selection in a React handler, and I did not let the client
insert into `submissions`. The public role has no insert grant. The only write
path is one `SECURITY DEFINER` function that re-validates everything and picks
the reward inside the transaction. That makes the client unable to forge an
award even if someone edits the bundle.

Idempotency is a client-generated UUID stored with a unique constraint. The
retry returns the original result instead of creating a second row.

### What shipped
- Tenant isolation enforced by Postgres RLS, not by application `WHERE` clauses.
- Atomic reward assignment; no read-then-write race.
- Masked phone numbers in public confirmations.
- Audit tables for platform admins; server-only admin bootstrap.
- Vercel SPA fallback; migrations checked in and applied in order.

### What I would change
Move the rate limit from the edge into Postgres (or a queue) so it is enforced
even if the function is called directly. Add a per-store reward budget with a
hard daily cap, and a reconciliation job that compares issued codes against
collected codes.

---

## 2. Approval-gated Reels pipeline

**Live output:** 14 Reels published through the official Instagram Graph API
**Stack:** Python, PostgreSQL, FFmpeg, Gemini, ASR, Instagram Graph API

### The problem
Turning long GTA6 streams into short-form Reels is easy to demo and hard to run.
The failure modes are factual (a caption invents a feature), technical (wrong
framerate, clipped audio), and operational (publishing twice, or publishing
something nobody approved).

### Constraints
- Official Graph API only; no scraping or unofficial clients.
- Every published claim must be traceable to the source window.
- A human approves the hook and first frame.
- Publishing must be idempotent.
- Metrics must be reported honestly: no zero-filling missing reach, no virality
  claims from a handful of views.

### Pipeline

```
candidate selection
   → 1080p60 source window
   → timed ASR
   → script with deterministic claim checks + extractive fallback
   → ASS captions
   → single H.264 encode (CRF 18, measured loudnorm)
   → technical QC
   → recorded human approval
   → Graph API publish (idempotent)
   → local review + insights snapshot
```

The judge schema is versioned (`judge-v2.1`). Pattern analysis is shadow-only:
observations are recorded, but they never change the script, hook, layout,
effects, queue, or publish payload.

### The hard call
I made the reward metric nullable and gated. The canonical outcome is
`shares_per_1k_reach`, only computed above `MIN_REACH=1000`. Views, likes, and
completion ratio are not rewards. That makes the dashboard less impressive and
the decisions more honest.

I also deprecated all 250 existing database labels rather than training on
noisy labels. The detector now counts only independent human gold labels or
schema-valid, human-reviewed judge labels.

### What shipped
- 14 Reels published; publish path is approval-gated and idempotent.
- Claim checks block unsupported facts before render.
- Technical QC catches resolution, framerate, and audio problems before upload.
- Insights snapshots recorded without inventing missing values.

### What I would change
Add a rights/consent manifest per source window and a kill switch that can
unpublish. Both are designed but incomplete; they are the reason autonomous mode
is still off.

---

## 3. Local-LLM trip planner with a price guard

**Stack:** Next.js 16, React 19, TypeScript, Ollama (qwen2.5:3b), local-only

### The problem
A travel planner wants faster first drafts, but the brand promise is honest
pricing. A general chatbot will confidently invent a ₹ amount. One hallucinated
price sent to a customer costs more than the time saved.

### Constraints
- Customer names, numbers, and dates must never leave the planner's machine.
- The model may only rearrange facts from the live trip catalogue.
- Missing facts must become questions, not guesses.
- Prices are placeholders until a human fills them in.

### Architecture

```
request (cities, dates, pace, group)
   → facts pack imported live from src/lib/trips.ts
   → local Ollama model (qwen2.5:3b)
   → draft itinerary
   → mechanical sanitizer
        · invented ₹ amounts → [PRICE] + HONESTY GUARD warning
        · phone-like numbers → [PHONE] + warning
   → markdown draft + questionsForPlanner
   → human edits and sends
```

The facts pack is imported, never copied, so the catalogue cannot drift from the
site. The sanitizer is shared by the CLI and the site route, so there is one
enforcement point.

### The hard call
I did not rely on the prompt to prevent invented prices. Prompts are requests;
sanitizers are enforcement. The model can still hallucinate, but the output
cannot reach a customer with a fabricated number in it.

### What shipped
- On-device drafting; no customer data leaves the machine.
- Deterministic sanitizer with explicit warnings, not silent rewriting.
- Missing business facts stay bracketed (`[PRICE]`, `[PLANNER_NAME]`, …) until a
  human supplies them.
- A dry-run mode that prints the prompt without calling the model, for debugging.

### What I would change
Add a small eval set of adversarial prompts (fake discounts, currency changes,
"just estimate it") and run it on every prompt change. Right now the sanitizer is
tested; the prompt is not.

---

## What these three have in common

1. **The server owns the decision.** Reward selection, publish approval, and
   price validation are not client-side suggestions.
2. **Retries are designed, not hoped for.** Unique request IDs, idempotent
   publish, and explicit state transitions.
3. **Honesty is mechanical.** A sanitizer, a claim checker, and a nullable
   metric beat a promise in a prompt.
4. **The deploy is part of the feature.** Live links, migrations, QC, and a
   runbook are why these are products and not demos.

If you want to talk about any of these, email **ojaswag5@gmail.com**.

— **Ojaswa Mohan Srivastava** · [github.com/shauryaojaswa](https://github.com/shauryaojaswa)
