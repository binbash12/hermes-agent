# Design: Graph Layer for the Hermes Harness

**Status:** draft  
**Date:** 2026-11-29  
**Repo:** `hermes-agent` (runtime). Consumers such as Electrum live in `~/.hermes` (dot-hermes).  
**Related code today:** `hermes_cli/kanban*.py` (esp. `kanban_db_graph.py`, `kanban_swarm.py`, `kanban_workflow.py`), `tools/kanban_tools.py`, `tools/delegate_tool.py`, `agent/conversation_loop.py` + `agent/turn_*.py`, `hermes_cli/goals.py`, gateway approval / kanban dispatcher paths.

**Ultimate aim (see §7):** the graph layer becomes the shared coordination runtime for *all* multi-step Hermes agent processing — Electrum, Ralph/goals, cron, durable fan-out, Swarm, and interactive escalation — not only the Electrum EOD sketch in §5–§6.

---

## 1. Goals and non-goals

### Goals

1. **Name and harden a graph layer** that coordinates **branches**, **specialists**, and **approvals** between agents — completing the prompt → agent → loop → graph → harness stack inside Hermes.
2. **Extend Kanban**, not replace it. Reuse the durable SQLite board, dispatcher, review verbs, worktrees, notifications, and dashboard. Prefer growing `kanban_db_graph` / `kanban_swarm` / `kanban_workflow` over a second workflow engine.
3. **Typed topology** operators can declare and test: fan-out / fan-in, specialist assignment, human or policy approval gates, join completeness, budgets, and stop rules — without relying on emergent transcript routing.
4. **Opt-in for existing workloads.** Default chat, GoalManager / Ralph turns, cron `no_agent` scripts, in-process `delegate_task`, and today’s linear Electrum EOD path keep working unchanged until a consumer opts into a graph run.
5. **Clear ownership split:** graph *primitives* live in `hermes-agent`; *domain topologies* (e.g. Electrum EOD specialist graph) live in dot-hermes as consumers (skills, cron wrappers, packet schemas).

### Non-goals

1. **Not a second judge or GoalManager.** Ralph (`~/.hermes/lib/ralph_loop.py`) remains a thin GoalManager driver. The graph layer does not absorb Ralph or replace `judge_goal`.
2. **Not Electrum product logic.** Forecast SoT, `derive_action`, EOD jail / porcelain rules, and LM Studio review packets stay in `~/.hermes/quant/`. Hermes only supplies coordination primitives.
3. **Not unbounded multi-agent autonomy.** Graphs are versioned programs with typed edges, budgets, and explicit terminals — not free-form agent swarms.
4. **Not a LangGraph / Temporal reimplementation.** Prefer Kanban’s process-per-worker model and existing approval surfaces over importing a foreign orchestrator.
5. **Not mid-conversation toolset / system-prompt mutation.** Graph steps are separate sessions / workers (Kanban or cron) so prompt-caching invariants on a single turn loop remain intact.

---

## 2. Build on Kanban / `db_graph` (and Swarm v1)

### What already exists

| Piece | Role today |
|-------|------------|
| **Kanban board** (`kanban.db`) | Durable tasks, links, comments, events; board/tenant isolation |
| **`kanban_db_graph.py`** | Parent validation, triage → child decomposition, cycle check (Kahn), root wake-on-children-done |
| **`kanban_swarm.py`** | Fixed topology helper: planning root → parallel specialists → verifier → synthesizer; blackboard via structured comments; **no second scheduler** |
| **`kanban_workflow.py`** | Column / manual-move matrix (groundwork for per-board workflows) |
| **Dispatcher** | Claim, spawn profile workers, reclaim, failure limits, review verbs |
| **Approvals / completion** | `kanban_request_review` / `request-changes`, PR completion contracts, gateway approval transport |
| **`delegate_task`** | In-process, process-local children — good for short fan-out inside one turn, **not** restart-safe graph state |
| **Turn loop** | Per-agent observe → tool → verify harness inside one worker |
| **GoalManager** | Single-goal continue / done / blocked / budget loop (Ralph sequences quiet turns against it) |

### Design stance

Treat the **graph layer as a typed facade and kernel contract over Kanban**, with Swarm v1 as the first concrete topology library:

```
Harness (permissions, tools, budgets, SessionDB, gateway)
  └── Graph runtime (declared topology + join/approval rules)
        └── Kanban kernel (tasks, edges, dispatcher, reviews)
              └── Agent loop (per worker turn loop / tools)
                    └── Prompt (per call)
```

**Evolve Swarm v1 → Graph v1:**

- Keep writing ordinary Kanban tasks + parent links (dispatcher stays SoT for scheduling).
- Promote ad-hoc swarm shapes into a small **topology registry** (named templates + validated custom DAGs).
- Persist **run identity** (graph id, topology version, join policy) in task metadata / events — not a parallel store.
- Keep the blackboard pattern (structured comments / attachments) unless a measured need forces a dedicated state blob table.

---

## 3. Node and edge model

### Nodes (units of work)

Each node is a Kanban task (or a deterministic non-agent step represented as a task the dispatcher / cron completes without an LLM).

| Kind | Meaning | Typical assignee |
|------|---------|------------------|
| `orchestrator` | Owns join / routing; often waits on children | Orchestrator profile or human |
| `specialist` | Domain worker (research, code, Electrum reviewer, …) | Named profile / skill set |
| `branch` | One arm of a fan-out (same kind as specialist; tagged for join sets) | Specialist profile |
| `join` | Completeness gate: wait for N branches / evidence bundle | Orchestrator or pure function |
| `approval` | Human or policy gate before a high-impact edge | Human / approval transport |
| `verifier` | Independent check (tests, schema, jail, scorecard) | Verifier profile or `no_agent` script |
| `synthesizer` | Merge branch artifacts into one handoff | Specialist / orchestrator |
| `terminal` | Success / blocked / cancelled sink | — |

Non-agent nodes (script, assert, webhook) must be first-class so not every node pays for a model.

### Edges (allowed transitions)

Edges are **typed Kanban links + status verbs**, not free-form chat.

| Edge type | Semantics |
|-----------|-----------|
| `depends_on` | Child stays `todo` until parents `done` (today’s parent links) |
| `fan_out` | Orchestrator → N branch specialists (decompose / swarm create) |
| `fan_in` | Branches → join (root or join node linked under every branch) |
| `handoff` | Specialist → next specialist with artifact contract |
| `request_review` | Worker → approval / reviewer |
| `request_changes` | Reviewer → worker (re-open with comments) |
| `approve` | Approval → unlock downstream edge |
| `reject` / `block` | Terminal or circuit-break after failure_limit |
| `compensate` | Optional cleanup node after cancel / reject |

### Contracts on edges

Each edge declares a **payload schema** (JSON schema or named artifact ids): e.g. `EvidenceBundle`, `DraftPatch`, `JailVerdict`, `ReviewJSON`. Join nodes enforce completeness (all required branches `done` **or** explicitly `unavailable` — never silent empty-as-healthy). Approval nodes require an immutable receipt (who/what/when) before downstream mutation edges fire.

### Branching rules

- **Static DAG preferred** for production topologies (Electrum EOD, review pipelines).
- **Bounded dynamic expand** allowed only inside a declared subgraph template (max fan-out, allowed node kinds, tool scopes) — same spirit as Swarm worker lists.
- Cycles forbidden at write time (`kanban_db_graph` Kahn check remains mandatory).

---

## 4. Plugging into the harness without breaking workloads

### Compatibility matrix

| Workload | Graph layer impact |
|----------|-------------------|
| Interactive chat / TUI / desktop | None unless user starts a graph / kanban run |
| `delegate_task` | Unchanged; document as *intra-turn* only. Long-lived coordination → graph/kanban |
| GoalManager + Ralph | Unchanged. Optional later: a goal’s verify step *enqueues* a graph; not required for v1 |
| Cron agent jobs | Unchanged; may `hermes kanban` / API-create a graph as the job body |
| Cron `no_agent` | Unchanged (Electrum sweep, etc.) |
| Existing Kanban boards | Unchanged; new APIs are additive (topology create, join policy metadata) |
| Swarm v1 callers | Keep working; implement as thin wrappers over Graph v1 templates |

### Harness integration points

1. **Creation API** — `hermes graph start --topology …` (CLI) + library `create_graph_run(...)` that only inserts Kanban rows/links/events (extend `kanban_swarm.create_swarm`).
2. **Dispatcher** — no fork: still claims `ready` tasks. Graph metadata may influence priority / skill injection only through existing worker env builders.
3. **Approvals** — reuse `kanban_request_review` / gateway approval transport; graph `approval` nodes are tasks whose completion verb is approve/reject, not a new approval bus.
4. **Agent loop** — each specialist remains one AIAgent session with normal tools; graph progress is task status + artifacts, never mid-turn system-prompt edits.
5. **Observability** — `task_events` + dashboard; add graph-run filters (graph id) without new telemetry product.

### Failure and budgets

- Inherit Kanban `failure_limit`, iteration checkpoints, and worktree isolation.
- Per-graph **wall budget** and **max concurrent branches** (config under `kanban:` or `graph:`), enforced at create/dispatch — not inside the model.
- Cancel = mark remaining non-terminal nodes blocked/cancelled + optional compensate nodes; never leave orphan `ready` work without an event.

### Prompt-caching / core-surface discipline

- No new core tool unless a skill + CLI cannot do it. Prefer extending the existing `kanban_*` toolset with a small `kanban_graph_*` or topology create verb behind the same `kanban` opt-in.
- Graph guidance injected as **user/tool content** for workers that own a graph task, gated by ownership (`delegation_context` / dispatcher-owned worker rules) — same pattern as today’s kanban guidance.

---

## 5. Electrum consumption from dot-hermes

Electrum’s once-daily EOD path today (in `~/.hermes`, **not** this repo):

```
scripts/electrum_eod_loop.py
  → quant/tools/eod_loop/run.py::run_day
      → head open / head close   (LM Studio JSON via run_lmstudio_json)
      → reviews                  (parallel LM Studio JSON)
      → drafts                   (hermes -z oneshot + drafts.py jail)
```

Ralph is **not** on this path. Drafts already use the Hermes oneshot harness; head/reviews bypass the gateway for LM Studio.

### Target consumer shape (dot-hermes only)

1. **Declare an Electrum EOD topology** (YAML/JSON or Python builder) in e.g. `~/.hermes/quant/tools/eod_loop/graph_topology.py` / `skills/trading/electrum/…`:
   - nodes: `head_open` → fan-out `review:*` → `join_reviews` → `head_close` → optional `draft:*` branches → `jail_verify` → `terminal`
   - approval node only where a human must green-light applying a draft (if desired)
2. **Map node runners** to today’s functions: LM Studio JSON for head/reviews; `run_hermes_oneshot` + `check_worktree_diff` for drafts; pure Python for jail/join.
3. **Cron** keeps calling a thin entrypoint; entrypoint either:
   - **Phase A:** local in-process executor that *follows* the topology spec but still calls current functions (no Kanban required), or
   - **Phase B:** creates a Kanban graph run and lets the Hermes dispatcher execute specialist profiles / scripts.
4. **Artifacts** remain under the EOD day dir (`packet.json`, review JSON, draft reports); graph metadata stores paths/ids, not a second forecast warehouse.

Dot-hermes depends on a hermes-agent build that exports the graph/kanban APIs; pin/upgrade the checkout before enabling Phase B in production cron.

---

## 6. Open questions and migration path

### Open questions

1. **Kanban-backed vs in-process graph runner for EOD.** EOD is latency-bound and currently avoids gateway contention for head/reviews. Should Graph v1 require Kanban workers for every node, or allow an embedded runner that executes the same topology schema in-process (cron/`no_agent`) with identical join semantics?
2. **Where does topology schema live in-repo?** `hermes_cli/graph_*.py` siblings vs expanding `kanban_swarm` / `kanban_db_graph` only.
3. **Approval UX.** Reuse messaging/desktop approval widgets as-is, or add a graph-run summary surface on the kanban dashboard first?
4. **Relation to GoalManager.** Should a successful graph run be allowed to satisfy a GoalContract verify gate, or keep goals and graphs strictly separate in v1?
5. **Dynamic specialist discovery.** Electrum roster is fixed (`REVIEW_IDS`); general graphs may want profile/skill resolution — how much dynamism before we force static DAGs?
6. **Idempotent resume.** EOD already resumes day artifacts; Kanban has reclaim. One resume story for mixed in-process + dispatched nodes needs a single “node receipt” format.

### Migration path (linear EOD → graph)

| Stage | Change | Risk |
|-------|--------|------|
| **M0 — Design (this doc)** | Agree ownership: primitives in hermes-agent; Electrum topology in dot-hermes | None |
| **M1 — Schema + library** | Formalize topology dataclass/JSON schema; implement `create_graph_run` as generalization of `create_swarm`; tests for cycle/join/approval edges | Low; additive |
| **M2 — Shadow Electrum** | Dot-hermes builds topology from the same packet; runs **in-process** along `run_day` but still calls existing head/review/draft functions; compare report.json | Low; feature-flag |
| **M3 — Optional Kanban dispatch** | High-latency or human-approval nodes become Kanban tasks; hot LM Studio reviews may stay embedded | Medium; needs gateway tick ownership |
| **M4 — Jail as verifier node** | `check_worktree_diff` becomes a first-class verifier with typed `JailVerdict` edge; drafts cannot complete without it | Medium; behavior-preserving if wired 1:1 |
| **M5 — Retire linear-only path** | `run_day` becomes a thin loader of the Electrum topology; keep CLI flags (`skip_drafts`, inject_*) as topology overlays | Higher; only after shadow parity |

### Success criteria

- Existing Kanban/Swarm/chat/cron tests green without flags.
- A documented topology can express: parallel specialists, join, approval, verifier, synthesizer.
- Electrum shadow run produces equivalent `report.json` status classes for the happy path.
- No new core tool without toolset opt-in; no prompt-cache break on ordinary chats.

---

## 7. Ultimate vision — graph as the universal coordination runtime

**One mental model:** every Hermes workload that coordinates work across steps, specialists, approvals, or durable handoffs runs as a **declared topology on the same graph runtime**. The graph layer is not an Electrum feature and not a Kanban-only convenience — it becomes the **base for all agent processing** that needs multi-step coordination. Product loops (Electrum), goal loops (Ralph / GoalManager), cron fires, ad-hoc tasks, durable fan-out that today wants `delegate_task`, Swarm templates, and interactive chat when the user starts structured multi-agent work all become **thin topology loaders** (or single-node degenerate graphs) over that runtime.

The nesting from §2 still holds. What changes is **coverage**: instead of each surface inventing its own orchestration story, they all emit or load a topology and let the graph + Kanban kernel + harness own joins, budgets, approvals, resume, and observability.

```
Workload entry (chat / cron / Ralph / Electrum / CLI / skill)
  → topology load (named template or ad-hoc DAG)
    → Graph runtime (this layer)
      → Kanban kernel + dispatcher (or embedded runner for hot paths)
        → Agent loop / no_agent script / approval / pure join
          → Prompt (when a model call is needed)
```

Interactive single-turn chat with no declared multi-step work remains a **degenerate one-node graph** (or stays off-graph until the user escalates) — the vision is universal *coordination*, not forcing a board card for every keystroke.

### 7.1 What this means for each workload today

| Workload today | Role under the ultimate vision | Becomes thin topology loader? |
|----------------|--------------------------------|-------------------------------|
| **Electrum EOD** (`run_day` → head / reviews / drafts / jail) | First production topology; nodes map to existing runners | **Yes** — `run_day` loads the EOD DAG (see §5–§6) |
| **Electrum broadly** (sweep companion, post-agent, focus narrative, other cron) | Each durable multi-step Electrum job is a named topology in dot-hermes; forecast SoT stays in `quant/` | **Yes** for coordination; product math stays out of the graph kernel |
| **Ralph / GoalManager** | Goal continue/done/blocked/budget becomes graph node semantics + stop rules; Ralph sequences quiet turns as the worker for goal nodes, or enqueues a topology whose verify edge is the GoalContract | **Yes over time** — Ralph stops being a parallel orchestrator; it is a GoalManager-shaped worker/driver on graph nodes. v1 may keep GoalManager separate (open Q4) |
| **Cron agent jobs** | Job body = create/resume a graph run (or one specialist node); `context_from` / delivery stay cron concerns | **Yes** — cron ticks enqueue topologies |
| **Cron `no_agent`** | Script nodes are first-class graph nodes (deterministic); still no LLM | **Yes** where the script is one step in a larger topology; pure single-script jobs can stay one-node |
| **`delegate_task`** | Remains the **intra-turn** escape hatch only; restart-safe / multi-profile fan-out is a graph fan-out, not process-local children | **Partially** — durable fan-out migrates to graph; in-turn tools stay `delegate_task` |
| **Interactive chat / TUI / desktop** | Default chat unchanged; slash/`hermes graph` / kanban-swarm start a topology; composer may later offer “run as graph” | **Escalation path** — not every message is a graph |
| **Kanban Swarm v1** | First named template in the topology registry (`swarm_v1`) | **Already** a thin topology helper — keep as Graph v1 template |
| **Ad-hoc tasks / CLI one-shots** | `hermes graph start --topology …` or auto-wrap `hermes -z` as a single specialist node when durability/approval is requested | **Yes** when coordination flags are set |

### 7.2 Roadmap beyond M0–M5 (toward universal base)

M0–M5 (§6) remain the Electrum-first spine. The phases below **depend on M1** (schema + `create_graph_run`) and preferably **M2 shadow parity** before forcing other surfaces onto the graph.

| Phase | Goal | Depends on | Risk / notes |
|-------|------|------------|--------------|
| **M0–M5** | Electrum EOD topology + shadow → optional Kanban dispatch → jail verifier → retire linear-only `run_day` | Design agreement | As in §6; Electrum is the proving ground |
| **M6 — Topology registry + Swarm template** | Register `swarm_v1` and Electrum EOD as named templates; CLI `hermes graph start --topology swarm_v1|…`; Swarm CLI becomes a wrapper | M1 | Low; additive. Unblocks non-Electrum callers without teaching raw DAGs |
| **M7 — Cron enqueue API** | Documented path for cron agent jobs to create/resume a graph run; `no_agent` script-as-node helper | M1, M6 | Medium — must respect headless refuse / gateway ownership (`cron/AGENTS.md`) |
| **M8 — Durable fan-out replaces most `delegate_task` graphs** | Skills/docs steer multi-profile restart-safe work to graph fan-out; `delegate_task` documented as intra-turn only | M6, dispatcher budgets | Medium — behavior change for operators who treated delegate as durable |
| **M9 — Ralph / GoalManager bridge** | Option A: goal verify edge may require a graph receipt. Option B: Ralph `run` loads a one-worker goal topology with gates/contracts as node stop rules. Prefer keeping judge ownership in GoalManager | M6; resolve open Q4 | Medium–high — do not fork a second judge; Ralph README already forbids coupling to kanban ownership without an explicit bridge design |
| **M10 — Interactive escalation** | Chat/desktop can start or attach to a graph run without leaving the surface; dashboard graph-run filter | M6, approval UX (open Q3) | Medium — UX and prompt-injection ownership gates |
| **M11 — Electrum non-EOD topologies** | Sweep companion, focus, other Electrum crons as named topologies in dot-hermes | M5 or M2+M6 | Low–medium — domain only; pin hermes-agent API version |
| **M12 — Default for new multi-step work** | Contribution rubric / docs: new multi-step coordination lands as a topology, not a bespoke loop | M6–M9 proven | Process risk — enforce in review, not a flag day |
| **M13 — Degenerate / universal entry (optional end state)** | Shared entrypoint that wraps any agent job as at least a one-node graph for unified receipts/telemetry when opted in via config | M12 | Higher — only after receipts format (open Q6) is stable; never break single-turn chat caching |

**Sequencing note:** Do **not** make Ralph or interactive chat require graphs before Electrum shadow (M2) and the registry (M6) exist. Universal base is earned by proving one topology family end-to-end, then templatizing.

### 7.3 Still out of scope (even in the ultimate vision)

These non-goals from §1 remain binding when the graph is universal:

1. **No mid-turn system-prompt / toolset mutation** — graph steps stay separate sessions/workers; compression remains the only sanctioned cache break inside a turn.
2. **No unbounded autonomy** — every run has typed edges, budgets, max fan-out, and explicit terminals; dynamic expand stays inside declared templates.
3. **No second judge engine** — GoalManager / `judge_goal` ownership is not replaced by graph node prose; Ralph does not become a parallel orchestrator again.
4. **No Electrum product SoT in the kernel** — forecasts, `derive_action`, jail rules, LM Studio packet schemas stay in `~/.hermes/quant/`; the graph only coordinates.
5. **No foreign orchestrator import** (LangGraph / Temporal, etc.) as the Hermes coordination spine — Kanban process-per-worker + harness remains the substrate.
6. **Not every keystroke is a board card** — universal coordination ≠ forcing Kanban dispatch for trivial single-turn chat; degenerate/off-graph single turns remain valid.
7. **Plugins still must not reimplement the stack** — a catalog plugin may package topologies/CLI/UI against the graph API; it must not fork prompt/agent/loop/harness.

---

## References (in-tree)

- `cron/AGENTS.md` — kanban dispatcher + isolation invariants  
- `agent/AGENTS.md` — turn loop / prompt-caching  
- `website/docs/user-guide/features/kanban.md` — multi-agent board  
- `hermes_cli/kanban_db_graph.py` — decompose / cycle check  
- `hermes_cli/kanban_swarm.py` — Swarm v1 topology helper  
- `hermes_cli/kanban_workflow.py` — column / manual move matrix  

## Out-of-tree consumer context

- `~/.hermes/quant/tools/eod_loop/run.py` — `run_day`  
- `~/.hermes/quant/tools/eod_loop/{head,reviews,drafts,agent}.py` — LM Studio vs `hermes -z`  
- `~/.hermes/lib/ralph_loop.py` — GoalManager driver (not EOD)
