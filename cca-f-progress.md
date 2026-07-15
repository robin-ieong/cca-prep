# CCA-F Exam Prep — Progress Log

**Candidate background:** Senior Java dev, learning Python. Passed AWS AI Practitioner, AWS SAA, GitHub Copilot Cert. Real agentic-coding experience via Codex (not Claude Code). No hands-on Claude API/Claude Code/MCP/Agent SDK experience yet.

**Tutor preferences (read this on ANY machine — these are stored as local Claude memory on the original machine and will NOT carry over automatically to a new machine/project path; this file is the portable source of truth):**
- Before Claude-specific mechanics on a new topic, give a short general/vendor-neutral concept primer first, then transition into Claude-specific terminology and mechanics.
- Practice exercises should be paper-trace style (work through a written scenario/transcript by hand) — no live API calls.
- Don't over-explain general software engineering or basic cert-taking concepts (candidate is a senior engineer); do explain Claude/Anthropic-specific terminology, tools, and workflows from scratch, using Codex analogies where useful.

**Caution note:** This directory contains a `cca-f-progress.md:PG$Secure` alternate-data-stream file (not a normal file) whose content is an unrelated, embedded Gmail-attachment URL with auth tokens — unexplained, not exam content, and should NOT be fetched/opened. Found 2026-07-15; left in place at user's request but flagging again here in case it resurfaces on another machine via file sync.

**Source note (read this first):** No confirmed-official exam guide was accessible (Skilljar course is gated to Anthropic Partner Network members; this account is not one). The curriculum below is based on a detailed PDF found via web search that presents itself as the official "Claude Certified Architect – Foundations Exam Guide" (v1.0, effective July 2026, exam code CCAR-F). It is hosted on a third-party platform, not anthropic.com/skilljar directly, and its file metadata shows it was generated via a browser print-to-PDF 2 days before this session — so it is **not confirmed to be an Anthropic-issued original**. However its content (60 questions/120 min, domain weights, task statements, sample Qs, in/out-of-scope appendix, document revision history) is internally consistent, technically accurate against known Claude Agent SDK/Claude Code/MCP terminology, and far more detailed than typical SEO content. Treat facts below as **high-confidence but unverified against a primary Anthropic source**. Re-verify against official Anthropic Academy materials if/when accessible.

## Exam facts (per the guide found)
- Exam code CCAR-F, $125, 60 items, 120 min, proctored (Pearson VUE), scaled score 720/1000 to pass
- 4 of 6 possible scenarios drawn per exam sitting (see below)
- Domain weights: **Agentic Architecture & Orchestration 27%** | Claude Code Config & Workflows 20% | Prompt Engineering & Structured Output 20% | Tool Design & MCP Integration 18% | Context Management & Reliability 15%
- Explicitly OUT of scope: fine-tuning, API auth/billing, language/framework implementation details, deploying/hosting MCP servers (infra/networking), Claude's internal architecture/RLHF, embeddings/vector DBs, computer use, vision, streaming API, rate limits, cloud provider configs, benchmarking, prompt caching internals, tokenization algorithms
- 6 scenario banks: Customer Support Resolution Agent, Code Generation with Claude Code, Multi-Agent Research System, Developer Productivity with Claude, Claude Code for CI, Structured Data Extraction

## Curriculum order (weight + unfamiliarity, dependency-aware)
1. Domain 1 — Agentic Architecture & Orchestration (27%) — foundational, teach first
2. Domain 3 — Claude Code Configuration & Workflows (20%) — fully new vs. Codex habits
3. Domain 4 — Prompt Engineering & Structured Output (20%)
4. Domain 2 — Tool Design & MCP Integration (18%) — includes Python bridging
5. Domain 5 — Context Management & Reliability (15%) — cross-cutting wrap-up
6. Final timed mixed practice run

## Session log
| Date | Lesson/Topic | Status | Notes |
|---|---|---|---|
| 2026-07-10 | Kickoff: sourced exam guide, built curriculum | done | See source note above |
| 2026-07-10 | Domain 1, Lesson 1: The Agentic Loop (Task Statement 1.1) | done | Re-posted full lesson verbatim (user had left before reading it last time), user read it this time. Covered: stop_reason loop (tool_use vs end_turn), stop_reason values table (end_turn/tool_use/max_tokens/stop_sequence/pause_turn/refusal), 3 anti-patterns. Deep-dive given on why stop_reason exists (content array vs top-level control field). Completed paper-trace exercise (3-turn weather scenario + max_tokens trick question) — user got it right after review. Also delivered a general "what is an AI agent" primer per new [[feedback_topic_context_cca_f]] preference. |
| 2026-07-12 | Domain 1, Lesson 2: Task Statement 1.2 — Coordinator/subagent orchestration | done | Covered: general multi-agent orchestration primer (fan-out/fan-in vs pipeline), then Claude-specific mechanics (Task/Agent tool as tool_use delegation, context isolation enforced by harness not convention, parallel dispatch = multiple tool_use blocks in one turn, coordinator never sees subagent internals unless subagent reports them, cold-start cost of over-delegation). Anti-pattern check (3 options) answered correctly: B+C are anti-patterns, A (parallel dispatch of independent work) is actually correct. Paper-trace exercise (auth/payments null-check dual dispatch) completed correctly — user identified no internal transcripts cross the boundary and that subagent prompts should explicitly request "report what you tried, including dead ends." Also clarified the term **"harness"** (execution runtime between raw model output and actual tool execution/environment — Claude Code and Agent SDK-built systems are harnesses; model decides *when* to hand back control via stop_reason, harness decides *what happens* during handback; context isolation between coordinator/subagent is harness-enforced). |
| 2026-07-15 | Domain 1, Lesson 3: Task Statement 1.3 — Single-agent vs. multi-agent architecture decisions | in progress | Covered: general primer (table of pressures: task independence, context size, latency tolerance, specialization, debuggability — analogy to microservices vs. monolith). Claude-specific: default-to-single-agent guidance, 3 triggers for multi-agent (breadth/isolation/verification-independence), subagents are stateless one-shot dispatches with no back-channel to coordinator (front-load everything needed into dispatch prompt), model tiering as a cost/latency lever in the split decision. Exam trap flagged: sequential+small tasks should never be split across subagents. **Resume here**: paper-trace exercise given but not yet answered — 40-test-files dedup/rewrite scenario (Engineer A: single coordinator handles all; Engineer B: parallel subagent per matching file), plus a follow-up scaling question (4,000 files, monorepo, per-file validation/teardown). Continue from delivering/reviewing user's answer to that exercise, then close out Lesson 3 and move to Lesson 4 or Domain 3 per curriculum order. |

## Struggle log (specific, for review before exam)
_(none yet)_

## Checkpoint quiz results
_(none yet)_

## Review-before-exam list
_(none yet)_
