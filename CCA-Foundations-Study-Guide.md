# Claude Certified Architect — Foundations (CCA): Study Guide

> A consolidated prep doc built from the **official exam guide** (Anthropic, v0.1, Feb 10 2025) plus the
> community practice repo [`aderegil/claude-certified-architect`](https://github.com/aderegil/claude-certified-architect).
>
> **Source-of-truth rule:** the official exam guide defines what's tested. The GitHub repo is an *unofficial*
> practice companion ("not produced, endorsed, or affiliated with Anthropic"). If the two ever conflict, trust the guide.

---

## 1. Exam at a glance

| Attribute | Detail |
|---|---|
| Format | Multiple choice — 1 correct + 3 distractors |
| Guessing | No penalty (answer everything) |
| Scoring | Scaled **100–1,000**; **passing = 720**; pass/fail |
| Structure | Scenario-based: **4 scenarios drawn at random from a pool of 6** |
| Candidate profile | ~6+ months hands-on with Claude API, Agent SDK, Claude Code, MCP |
| Validates | Practical judgment about architecture, configuration, and tradeoffs in production |

### The 5 domains (memorize the weights)

| # | Domain | Weight | Task statements |
|---|---|---|---|
| 1 | **Agentic Architecture & Orchestration** | **27%** | 1.1–1.7 |
| 3 | **Claude Code Configuration & Workflows** | **20%** | 3.1–3.6 |
| 4 | **Prompt Engineering & Structured Output** | **20%** | 4.1–4.6 |
| 2 | **Tool Design & MCP Integration** | **18%** | 2.1–2.5 |
| 5 | **Context Management & Reliability** | **15%** | 5.1–5.6 |

### The 6 scenarios (4 appear on your exam)

1. **Customer Support Resolution Agent** — Agent SDK + MCP tools (`get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`); 80%+ first-contact resolution target. (D1, D2, D5)
2. **Code Generation with Claude Code** — slash commands, CLAUDE.md, plan vs direct. (D3, D5)
3. **Multi-Agent Research System** — coordinator + search/analysis/synthesis/report subagents. (D1, D2, D5)
4. **Developer Productivity** — built-in tools (Read/Write/Bash/Grep/Glob) + MCP. (D1, D2, D3, D5)
5. **Claude Code for CI/CD** — automated review/test-gen, actionable feedback, minimize false positives. (D3, D4)
6. **Structured Data Extraction** — JSON-schema-validated extraction from unstructured docs. (D4, D5)

---

## 2. The 7 answer patterns that win the exam

Across the official samples, these recurring "correct answer" shapes show up again and again:

1. **Critical sequencing / business rules → programmatic enforcement** (hooks, prerequisite gates), *not* prompts. Prompts have a non-zero failure rate.
2. **Tool misselection → fix the tool *descriptions* first** (input formats, examples, edge cases, boundaries) before few-shot or routing layers.
3. **Calibration / precision problems → explicit criteria + few-shot examples**, *never* self-reported confidence scores or sentiment (poorly calibrated; the agent is confidently wrong on hard cases).
4. **Shared team config → `.claude/` (version-controlled)**; rules that span dirs → `.claude/rules/` with **glob frontmatter**, not subdirectory CLAUDE.md.
5. **Latency-tolerant → Batches API; blocking workflow → synchronous API.**
6. **Strict JSON schema fixes *syntax* errors, not *semantic* ones** — add a validation step for semantics.
7. **Provenance & error context → pass *structure*, not prose** (structured error context, claim→source mappings).

---

## 3. Domain-by-domain key facts

### Domain 1 — Agentic Architecture & Orchestration (27%)
- **Agentic loop:** continue while `stop_reason == "tool_use"`, terminate on `"end_turn"`. Append tool results to history each iteration. **Anti-patterns:** parsing NL for termination, arbitrary iteration caps as the primary stop, checking assistant text for completion.
- **Coordinator/subagent (hub-and-spoke):** subagents have **isolated context** — they do NOT inherit the coordinator's history. Pass context **explicitly in the prompt**.
- **Spawning:** via the **`Task` tool**; coordinator's `allowedTools` must include `"Task"`. Parallel = multiple `Task` calls **in one response**.
- **Enforcement vs guidance:** deterministic compliance (e.g., verify identity before refund) needs **programmatic prerequisites / hooks** (`PostToolUse`, tool-call interception), not prompt instructions.
- **Task decomposition:** prompt chaining (predictable multi-aspect) vs dynamic adaptive decomposition (open-ended investigation). Watch for **too-narrow decomposition** missing whole sub-domains.
- **Sessions:** `--resume <name>`, `fork_session` for divergent branches; prefer a **fresh session + structured summary** over resuming with stale tool results.

### Domain 2 — Tool Design & MCP Integration (18%)
- **Tool descriptions are the primary selection mechanism.** Include input formats, example queries, edge cases, when-to-use-vs-alternatives. Split generic tools into purpose-specific ones; rename to remove overlap.
- **Structured errors:** MCP `isError` flag + `errorCategory` (transient/validation/business/permission) + `isRetryable` + human-readable message. Generic "Operation failed" blocks recovery. Distinguish **access failure** (retry) vs **valid empty result** (success, no matches).
- **Tool distribution:** too many tools (18 vs 4–5) degrades selection. Scope tools to role; provide limited cross-role tools for high-frequency needs.
- **`tool_choice`:** `"auto"` (may return text), `"any"` (must call some tool), `{"type":"tool","name":...}` (force specific).
- **MCP config:** project `.mcp.json` (shared) vs user `~/.claude.json` (personal); `${ENV_VAR}` expansion for secrets; all servers' tools available simultaneously; **MCP resources** expose content catalogs to cut exploratory calls.
- **Built-in tools:** Grep=content search, Glob=path patterns, Read/Write=full file, Edit=unique-match targeted edit (fall back to Read+Write when match isn't unique). Build understanding incrementally (Grep → Read → trace), not read-everything-upfront.

### Domain 3 — Claude Code Configuration & Workflows (20%)
- **CLAUDE.md hierarchy:** user `~/.claude/CLAUDE.md` (personal, not shared), project `.claude/CLAUDE.md` or root `CLAUDE.md`, directory-level. `@import` for modularity; `.claude/rules/` for topic files; `/memory` to inspect what's loaded.
- **Commands & skills:** project `.claude/commands/` (shared) vs user `~/.claude/commands/`. Skills in `.claude/skills/` with `SKILL.md` frontmatter: `context: fork` (isolate verbose output), `allowed-tools` (restrict during skill), `argument-hint`.
- **Path rules:** `.claude/rules/` YAML frontmatter `paths: ["**/*.test.*"]` → load only when editing matching files. Beats subdir CLAUDE.md for conventions spread across the tree.
- **Plan vs direct:** plan mode for large/architectural/multi-approach/multi-file; direct for well-scoped single changes. **Explore subagent** isolates verbose discovery.
- **CI/CD CLI:** `-p` / `--print` (non-interactive, prevents hangs), `--output-format json` + `--json-schema` (machine-parseable PR comments). Use an **independent review instance** (not the generator session). Pass prior findings to avoid duplicate comments.
- **Iterative refinement:** concrete I/O examples beat prose; test-driven iteration; interview pattern; batch interacting fixes in one message, sequence independent ones.

### Domain 4 — Prompt Engineering & Structured Output (20%)
- **Explicit criteria > vague** ("flag comments only when claimed behavior contradicts code" > "check comments are accurate"). "Be conservative"/"high-confidence only" don't improve precision. Define severity with concrete examples. High-FP categories erode trust in good ones.
- **Few-shot** (2–4 targeted, show reasoning for chosen vs alternative) is the best lever for consistent format, ambiguous-case handling, generalization, and reducing extraction hallucination.
- **Structured output via `tool_use` + JSON schema** = guaranteed schema-valid (no syntax errors), but **not semantic** correctness. `tool_choice: "any"` when doc type unknown; force a tool to run a step first. Make fields **nullable/optional** so the model returns null instead of fabricating.
- **Validation-retry:** append the doc + failed extraction + specific validation error. Retries fix format/structure errors, NOT missing-from-source info. Add `detected_pattern` to analyze FP dismissals; extract `calculated_total` vs `stated_total` to catch semantic errors.
- **Batch:** Message Batches API = 50% cheaper, ≤24h, no latency SLA, `custom_id` correlation, **no multi-turn tool calling**. Batch overnight/audit jobs; sync for blocking pre-merge.
- **Multi-instance / multi-pass:** independent reviewer beats self-review; split big reviews into per-file + cross-file integration passes.

### Domain 5 — Context Management & Reliability (15%)
- **Preserve facts:** extract transactional facts (amounts/dates/IDs/statuses) into a persistent **case-facts block** outside summarized history. Beware **lost-in-the-middle** — put key findings at the start, use section headers. Trim verbose tool output to relevant fields. Pass full history each request.
- **Escalation triggers:** explicit customer request (honor immediately), policy gap/ambiguity, inability to progress. Sentiment and self-confidence are **unreliable** complexity proxies. Multiple matches → ask for more identifiers, don't guess.
- **Error propagation (multi-agent):** structured context (failure type, attempted query, partial results, alternatives). Local recovery for transient failures; propagate only unresolved ones. Don't silently suppress errors or kill the whole workflow on one failure.
- **Large codebase:** scratchpad files persist findings across context boundaries; subagents isolate verbose exploration; structured state manifests for crash recovery; `/compact` when context fills.
- **Human review / calibration:** field-level confidence calibrated on labeled sets; stratified sampling for error rates; segment accuracy by doc type/field (aggregate 97% can hide bad segments); route low-confidence/contradictory to humans.
- **Provenance:** structured claim→source mappings preserved through synthesis; annotate conflicting stats with attribution (don't pick one); require publication/collection dates so temporal diffs aren't read as contradictions; distinguish well-established vs contested findings.

---

## 4. Out-of-scope (do NOT study)

Fine-tuning/training · API auth/billing/account mgmt · deep language/framework impl · deploying/hosting MCP servers · Claude internals/training/weights · Constitutional AI/RLHF/safety training · embeddings/vector DBs · computer use · vision/image analysis · streaming/SSE impl · rate limits/quotas/pricing math · OAuth/key rotation · cloud provider configs · benchmarking · prompt-caching internals (beyond "it exists") · tokenization specifics.

---

## 5. Study schedule (~2 weeks, ~30h)

Hours by exam weight. Per block: **read task statements → do the lab (starter→solved) → reinforce → self-test.**

**Week 1 — core agent foundation**
- **Days 1–3 · Domain 1 (~8h):** TS 1.1–1.7. Labs **1** + **3**. Loop, programmatic enforcement, subagent context isolation, `Task`/`allowedTools`, parallel spawn, fork/resume.
- **Days 4–5 · Domain 2 (~5h):** TS 2.1–2.5. Lab **4**. Descriptions as selection lever, split vs consolidate, `isError`/structured errors, `.mcp.json` vs `~/.claude.json`, tool-count degradation.

**Week 2 — tooling, prompting, reliability**
- **Days 6–8 · Domain 3 (~6h):** TS 3.1–3.6. Labs **2** + **5** (need Claude Code). CLAUDE.md hierarchy/`@import`, `.claude/rules/` globs, `context: fork`/`allowed-tools`/`argument-hint`, plan vs direct, `-p`/`--output-format json`/`--json-schema`.
- **Days 9–10 · Domain 4 (~6h):** TS 4.1–4.6. Lab **6**. Explicit criteria, few-shot, `tool_use`+schema (syntax≠semantic), nullable fields, validation-retry limits, Batches, multi-pass review.
- **Day 11 · Domain 5 (~3h):** TS 5.1–5.6 (woven through Labs 1/3/6). Case-facts, lost-in-the-middle, trimming, escalation triggers, error propagation, provenance, calibration.
- **Days 12–14 · Review + official practice exam.** Re-drill the 7 patterns; take the official practice exam (link "provided separately" per the guide — wherever you obtained the PDF).

---

## 6. Repo reference

[`aderegil/claude-certified-architect`](https://github.com/aderegil/claude-certified-architect) — Python 3.11+, Anthropic API key, Claude Code (Labs 2 & 5). Each lab has `starter/` and `solved/` versions + a `manage.py` harness.

| Lab | Folder | Domains |
|---|---|---|
| 1 | `01_customer_support_agent` | D1, D2, D5 |
| 2 | `02_code_generation_workflows` | D3, D5 |
| 3 | `03_multi_agent_research` | D1, D2, D5 |
| 4 | `04_developer_productivity` | D1, D2, D3, D5 |
| 5 | `05_ci_cd_integration` | D3, D4 |
| 6 | `06_structured_data_extraction` | D4, D5 |

**Verification spot-check (Lab 1):** `solved/main.py` + `tools.py` correctly implement TS 1.1 (loop on `stop_reason`), 1.4 (`check_prerequisite` gates `process_refund` on `get_customer`), 1.5 (`post_tool_use_hook` blocks over-limit refunds → escalate, `isRetryable: False`), 2.2 (`errorCategory`/`isRetryable`), 5.1 (case-facts injected into system prompt). Faithful to the guide.

> ⚠️ Caveats: unverified third-party code (treat as practice; trust the guide on conflicts); running labs spends real API tokens.

---

## 7. Practice questions

Cover the answer and choose first. Exam style: 1 correct + 3 distractors.

**Q1 (D1 — Multi-Agent).** Coordinator delegates to search + synthesis subagents. Final report is coherent but every statistic is unattributed; the search subagent's raw output *does* include URLs. Best fix?
A) Tell synthesis to "be more careful about citations."
B) Require subagents to emit **structured claim→source mappings** (claim, excerpt, URL, date) preserved through synthesis.
C) Give synthesis web-search to re-find sources.
D) Run synthesis twice, keep the one with more citations.
**→ B.** Attribution is lost in summarization unless structurally enforced (TS 5.6). A vague; C duplicates work; D non-deterministic.

**Q2 (D2 — Tool Design).** A research agent has 18 tools, increasingly picks wrong ones, and the synthesis agent runs web searches. Best first step?
A) `tool_choice: "any"`.
B) **Scope each agent to only its role's tools** (~4–5 > 18).
C) Merge into one mega-tool.
D) Add more few-shot examples.
**→ B.** Too many tools + cross-role tools degrade/ misuse selection (TS 2.3). A forces *a* call not the *right* one.

**Q3 (D3 — Claude Code).** Test files scattered beside their source (`Button.test.tsx` next to `Button.tsx`); apply test conventions wherever a test file is edited. Best mechanism?
A) One root CLAUDE.md "tests" section.
B) A `.claude/skills/` skill the dev invokes manually.
C) `.claude/rules/` file with frontmatter `paths: ["**/*.test.*"]`.
D) A CLAUDE.md in every test directory.
**→ C.** Glob path rules apply by type regardless of location (TS 3.3). A=inference; B=not automatic; D=can't span scattered dirs.

**Q4 (D4 — Structured Output).** `tool_use` + strict JSON schema, yet invoices arrive where line items don't sum to the total. True statement?
A) Strict schemas prevent this; schema bug.
B) Switch to text + regex.
C) **Strict schemas eliminate *syntax* not *semantic* errors** — add validation (`calculated_total` vs `stated_total`).
D) Lower temperature.
**→ C.** Tool-use guarantees valid JSON, not correct values (TS 4.3/4.4).

**Q5 (D4/5 — Batch).** Blocking pre-merge security check (devs wait) + overnight tech-debt report. Move both to Batches API for 50% savings?
A) Both to batch with polling.
B) **Batch the overnight report only; keep pre-merge synchronous** (batch ≤24h, no SLA).
C) Keep both sync to avoid ordering issues.
D) Both to batch with timeout fallback.
**→ B.** Match API to latency tolerance (TS 4.5). C's ordering fear is moot (`custom_id`); D over-engineers.

**Q6 (D5 — Escalation).** Agent at 55% first-contact resolution: escalates easy cases, attempts hard policy-exception ones. Tempted to add confidence-threshold auto-escalation. Better?
A) **Explicit escalation criteria + few-shot** (escalate vs resolve).
B) Self-report 1–10 confidence, route below threshold.
C) Train a classifier on historical tickets.
D) Escalate on negative sentiment.
**→ A.** Root cause = unclear boundaries (TS 5.2). Self-confidence is poorly calibrated; sentiment ≠ complexity; classifier over-engineered before prompt fixes.

---

*Doc version 1 — compiled for personal exam prep. Official guide is the authority on tested content.*
