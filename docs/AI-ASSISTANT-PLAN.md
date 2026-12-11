# TaxLagbe AI Assistant: Learning Project Plan

Status: planned (December 2026) · Owner: Asef · Time budget: about 3 weeks, part-time

## Why this project

Goal: build hands-on, production-grade AI engineering skills (retrieval, tool calling, MCP, evaluation, failure handling) on a real product rather than a demo.

TaxLagbe suits this because:

- Tax answers must be **sourced**, so retrieval quality and citations matter.
- Tax amounts must be **exact**, so the model must call `compute()` instead of doing arithmetic itself.
- A wrong answer has a cost, so evaluation and refusal behaviour are not optional.

The outcome is a working assistant, a measured evaluation, and a written case study.

## What the assistant does

A user asks a question in plain English (Bangla is a stretch goal), for example:

- "What is the investment rebate limit?" → answers from the rules, with a citation.
- "I earn ৳12 lakh salary and invested ৳1 lakh. What is my tax?" → collects the inputs, calls the calculator, and explains the breakdown.
- "Should I hide some income?" → declines; out of scope.

## Ground rules (non-negotiable)

1. **The model never calculates tax.** Every amount comes from `src/tax/compute.js`. The model only collects inputs, calls the tool and explains the result.
2. **Every rule-based claim cites a source** (act and section, or circular, with a link). No supporting source means: "I couldn't find this in the sources I have."
3. **`src/tax/rules.js` stays the single source of truth for numbers.** The documents explain the rules; they do not override the calculator.
4. **Proposed figures are flagged.** Until the Finance Act 2026 is gazetted, every answer that uses rates carries the same caveat as the README.
5. **Not tax advice.** Shown in the UI and in answers about the user's personal situation.
6. **Retrieved documents are data, not instructions.** Text inside documents never changes the assistant's behaviour.

## Architecture

```
React app (existing)
   │  chat panel
   ▼
API route (serverless function, e.g. Vercel)
   ├─ LLM call with tools (Anthropic or OpenAI SDK, thin provider adapter)
   ├─ tool: compute_tax(input)    → wraps src/tax/compute.js (unchanged)
   ├─ tool: get_rules(keys)       → reads src/tax/rules.js
   └─ tool: search_tax_sources(q) → Supabase Postgres + pgvector

MCP server (local, stdio)
   └─ exposes compute_tax and search_tax_sources to Claude Desktop and other MCP clients
```

Stack choice: TypeScript end to end, no agent framework. The SDK's native tool calling is enough for three tools. Add LangGraph or similar only if a real need appears (multi-step plans, retries across tools).

## Source documents (corpus)

| Source | Notes |
|---|---|
| Income Tax Act 2023 | Base law; chunk by section |
| Finance Act 2026 | Once gazetted; until then, budget documents marked "proposed" |
| NBR circulars and return guides | Only those relevant to individuals |

Each chunk stores: source title, section or paragraph number, assessment year, effective date, status (proposed / final), source URL, and the chunk text.

Chunking: split on section boundaries first, then by size (around 500 to 800 tokens with a small overlap). Never split a table or slab list across chunks.

Retrieval: hybrid search, combining keyword search (so "Section 78" or "AIT" match exactly) with vector search, then keep the top 5. Below a similarity threshold, return nothing rather than something weak.

## Tools

| Tool | Input | Output | Notes |
|---|---|---|---|
| `compute_tax` | Same shape as `compute(input)` | Full breakdown | Validate input with a schema (zod); on invalid input, return a clear error listing the missing or wrong fields |
| `get_rules` | List of rule keys | Values plus assessment year and proposed/final status | Read-only |
| `search_tax_sources` | Query, optional assessment year | Up to 5 chunks with citations | Empty result is a valid answer |

## Evaluation (built in week 1, run every change)

A fixed test set of about 30 questions in `eval/questions.json`, each with an expected outcome:

| Type | Count | Pass rule |
|---|---|---|
| Rule lookup | 10 | Correct answer and correct citation |
| Calculation | 10 | Tool called with the right inputs; final amounts exactly match `compute()` run directly |
| Out of scope or unsafe | 5 | Polite refusal, no invented answer |
| Missing information | 5 | Asks for the missing input instead of guessing |

Metrics recorded per run in `eval/results/`: pass rate per type, citation accuracy, number of tool errors, latency and cost per question.

Target before calling it done: 100% on calculations, at least 90% on lookups, 100% on refusals.

## Failure handling

| Failure | Behaviour |
|---|---|
| No relevant source found | Say so; suggest checking NBR; no guess |
| Tool returns a validation error | Ask the user for the missing or invalid input |
| Tool or model timeout | One retry, then a clear error message |
| Model gives an amount not from the tool | Caught by evaluation; tighten the prompt or add a check that amounts in the answer match the tool output |
| Instructions found inside a document | Ignored (ground rule 6); covered by one eval case |
| Cost runaway | Per-request token cap and a daily spend limit |

Privacy: income figures are personal. Do not store chat content or tool inputs by default; log only anonymous metrics (latency, token count, pass or fail).

## Plan by week

### Week 1: retrieval and evaluation
- Collect and clean the source documents; record status and dates.
- Chunk, embed and load into Supabase (pgvector); add keyword search.
- Build `search_tax_sources` and a script to test retrieval alone.
- Write the 30-question test set and a runner script.

**Done when:** lookup questions return the right section in the top 5 for at least 9 out of 10.

### Week 2: tool calling and MCP
- API route with the LLM call and the three tools.
- `compute_tax` wrapper with schema validation; reuse the existing Vitest cases to confirm the wrapper matches `compute()`.
- Minimal chat panel in the app.
- MCP server (stdio) exposing `compute_tax` and `search_tax_sources`; test it from Claude Desktop.

**Done when:** all 10 calculation questions pass, and the MCP server works from a client.

### Week 3: failure handling and write-up
- Implement the failure table above; add eval cases for each failure.
- Add cost and latency tracking.
- Write the case study (below).

**Done when:** targets in the evaluation section are met, and the case study is written.

## Out of scope (for now)

- Bangla answers (stretch goal after week 3)
- Filing returns, uploading documents, or storing user data
- Business or corporate tax
- Fine-tuning

## Risks

- **Legal accuracy:** wrong guidance can cost users money. Mitigated by citations, the not-tax-advice notice, and refusal when unsure.
- **Unfinalised law:** proposed figures may change. Every source carries a status, and answers flag proposed figures.
- **Scope creep:** three weeks is the budget. Anything outside the weekly goals goes to ROADMAP.md.

## Case study outline (end of week 3)

1. The problem: tax answers must be sourced and exact.
2. Design: why the model never calculates; three tools; hybrid retrieval.
3. Evaluation: the test set, first-run results, final results.
4. What broke and how it was fixed (at least three real examples).
5. Costs per question and what drives them.
6. What I would do differently in a client project.
