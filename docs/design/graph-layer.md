# Design: Graph Layer for the Hermes Harness

**Status:** draft — **canonical copy moved to dot-hermes**  
**Date:** 2026-11-29  
**Repo:** **Canonical design SoT:** [binbash12/.hermes `docs/design/graph-layer.md`](https://github.com/binbash12/.hermes/blob/cursor/graph-layer-design-cbb9/docs/design/graph-layer.md) (PR against `.hermes`). This hermes-agent path is a **temporary mirror** kept for PR #3 history — do not treat it as authoritative going forward. **Implementation** is a **dot-hermes plugin/library** over Kanban **public APIs**, not a hermes-agent core patch.  
**Related code today (public substrate):** Kanban CLI/tools (`hermes kanban create` / `kanban_*` tools, `task_events`, `kanban_request_review`), dispatcher claim/reclaim, Swarm v1 as a reference shape, `tools/delegate_tool.py`, turn loop, `hermes_cli/goals.py`. **Precedent:** Ralph (`~/.hermes/lib/ralph_loop.py`) — custom agent logic beside Hermes without forking core. **Peer graph runtime:** jacobhausler `hermes-workflows` catalog plugin (§13) — coexist, do not merge engines. **Semantic memory (§14):** required architecture pillar via `MemoryProvider` (Cognee, RelateDB, …) — cross-run knowledge; not the coordination SoT.

**Ultimate aim (see §7, narrowed in §12):** the graph layer becomes the shared coordination runtime for *durable multi-step* Hermes agent processing — Electrum topologies, optional Ralph bridge, cron-enqueued multi-node jobs, durable fan-out, Swarm, and interactive escalation — not a mandate that every chat turn or quiet goal loop become a board card.

---

## 1. Goals and non-goals

### Goals

1. **Name and harden a graph layer** that coordinates **branches**, **specialists**, and **control gates** between agents — completing the prompt → agent → loop → graph → harness stack. *(POC control gates = policy + verifier nodes only; see §8.)*
2. **Drive Kanban through public APIs**, not by patching core. Reuse the durable board, dispatcher, review verbs, worktrees, notifications, and dashboard via **`hermes kanban create` / `kanban_*` tools, claim/reclaim, `task_events`, `kanban_request_review`**. Do **not** patch `kanban_db_graph`, `kanban_swarm`, or dispatcher internals. Rationale: Hermes upgrades become **interface compatibility**, not merge conflicts.
3. **Typed topology** operators can declare and test: fan-out / fan-in, specialist assignment, **policy gates and verifier nodes**, join completeness, budgets, and stop rules — without relying on emergent transcript routing. *(Human approval nodes are post-POC only; see §8.)*
4. **Opt-in floor, not a mode switch.** Off-graph means **not required by default**, not unavailable. Chat, Ralph / GoalManager defaults, in-process `delegate_task`, and today’s linear Electrum EOD path stay off-graph by default and keep working unchanged — but **any** workload **may** opt into a graph run when it wants durability, joins, or policy receipts. The graph is a **floor of capability**, not a forced mode.
5. **Ownership:** the **plugin / dot-hermes library** owns the topology registry, edge vocabulary, run identity, and `create_graph_run`. Domain topologies (e.g. Electrum EOD) live in dot-hermes. Needs beyond Kanban’s public surface are **worked around in the plugin** or **pushed upstream** as additive public APIs — never silent core forks. Ralph in dot-hermes is the precedent for custom agent logic alongside Hermes without forking core.
6. **Autonomy-first POC.** Proof-of-concept workloads run **fully autonomously** — no human-in-the-loop approval nodes in the development loop. Control is policy gates + verifier nodes (§8).
7. **Self-improvement through the graph.** The system can **propose, test, and adopt** improvements to its own topologies, prompts, and policies as graph runs governed by policy gates (§8). Human involvement is reserved for **post-POC production hardening**, not day-to-day POC iteration.
8. **Semantic memory as a required pillar (§14).** Cross-run knowledge recall via a configured `MemoryProvider` (e.g. Cognee, RelateDB) is part of the architecture alongside Kanban and the workflows ledger — three durable stores, three jobs. Coordination still does **not** live in a GraphDB.

### Non-goals

1. **Not a second judge or GoalManager.** Ralph (`~/.hermes/lib/ralph_loop.py`) remains a thin GoalManager driver. The graph layer does not absorb Ralph or replace `judge_goal`.
2. **Not Electrum product logic.** Forecast SoT, `derive_action`, EOD jail / porcelain rules, and LM Studio review packets stay in `~/.hermes/quant/`. Hermes only supplies coordination primitives.
3. **Not unbounded multi-agent autonomy.** Graphs are versioned programs with typed edges, budgets, and explicit terminals — not free-form agent swarms. *(Autonomy-first POC still means **bounded** autonomy under policy/verifier gates, not unrestricted self-modification.)*
4. **Not a LangGraph / Temporal reimplementation.** Prefer Kanban’s process-per-worker model and existing review surfaces over importing a foreign orchestrator. Do **not** merge with or replace the dispatcher by jacobhausler `hermes-workflows` `wf.py` either (§13) — coexist or optional backend flag only.
5. **Not mid-conversation toolset / system-prompt mutation.** Graph steps are separate sessions / workers (Kanban or cron) so prompt-caching invariants on a single turn loop remain intact.
6. **Not a hermes-agent core patch series.** No private edits to `kanban_db_graph` / `kanban_swarm` / dispatcher as the delivery vehicle.
7. **Not a GraphDB for task/workflow coordination.** Hermes has no native Neo4j/ArangoDB/Dgraph store for boards or run ledgers; graph engines used by **required** semantic-memory providers (§14) store **knowledge**, not Kanban/workflow SoT.

---

## 2. Build on Kanban’s public surface (and Swarm v1 as a shape)

### What already exists (substrate we call through public APIs)

| Piece | Role today | Graph plugin uses it how |
|-------|------------|--------------------------|
| **Kanban board** (`kanban.db`) | Durable tasks, links, comments, events; board/tenant isolation | Create/link tasks via public create + link APIs |
| **`kanban_db_graph` / Swarm (core)** | Decomposition, cycle check, Swarm helper | **Reference shapes only** — do not patch; reimplement topology validation in the plugin if needed |
| **Dispatcher** | Claim, spawn profile workers, reclaim, failure limits | Unchanged; plugin never replaces claim/spawn |
| **Review / events** | `kanban_request_review`, `task_events`, dashboard | Control receipts + observability |
| **`delegate_task`** | In-process children | Intra-turn only; durable fan-out → graph/Kanban |
| **Turn loop / GoalManager / Ralph** | Per-worker loop; Ralph headless GoalManager driver | Unchanged; Ralph = precedent for edge logic outside core |

### Design stance — plugin over public Kanban

Treat the **graph layer as a plugin / dot-hermes library** that *drives* Kanban through its **public** create / claim / `task_events` / `kanban_request_review` surface:

```
Harness (permissions, tools, budgets, SessionDB, gateway)
  └── Graph plugin / dot-hermes library  ← owns registry, vocabulary, run id, create_graph_run
        └── Kanban public APIs (create, link, claim, events, review)
              └── Dispatcher + agent loop (unchanged core)
                    └── Prompt (per call) — oneshot-per-node correctness
```

**Why this shape:** Hermes upgrades become “does the public API still accept our calls?” — not rebase hell against private `kanban_db_*` diffs. Gaps → workaround in plugin metadata/comments/attachments, or upstream a thin public API. Ralph already proves custom orchestration can live in `~/.hermes` without forking `hermes-agent`. Node execution correctness is **oneshot-per-node**; any in-process Electrum LM Studio batching is a later **performance** note (§5 / Q1), not part of this spine.

**Evolve Swarm v1 shape → Graph v1 templates (in the plugin):**

- Write ordinary Kanban tasks + parent links via public APIs (dispatcher stays SoT for scheduling).
- Topology registry, edge vocabulary, and `create_graph_run` live in the **plugin**, not as hermes-agent siblings that rewrite Swarm.
- Persist **run identity** (graph id, topology version, join policy) in task metadata / events the public surface already allows.
- Blackboard = structured comments / attachments unless a measured need forces more — and that “more” is still plugin-owned or upstreamed.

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
| `policy_gate` | Deterministic / declarative allow-deny before a high-impact edge (POC default control) | Pure function / policy engine / `no_agent` script |
| `approval` | Human gate before a high-impact edge (**post-POC only**; not used in POC topologies) | Human / approval transport |
| `verifier` | Independent check (tests, schema, jail, scorecard) — sole evaluative control with `policy_gate` in POC | Verifier profile or `no_agent` script |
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
| `request_review` | Worker → verifier or (post-POC) human reviewer |
| `request_changes` | Verifier / reviewer → worker (re-open with comments) |
| `policy_allow` / `policy_deny` | Policy gate → unlock or block downstream edge (POC default) |
| `approve` | Human approval → unlock downstream (**post-POC only**) |
| `reject` / `block` | Terminal or circuit-break after failure_limit |
| `compensate` | Optional cleanup node after cancel / reject |
| `propose_improvement` / `adopt_improvement` | Self-improvement cycle (§8): candidate → verify/policy → adopt or discard |

### Contracts on edges

Each edge declares a **payload schema** (JSON schema or named artifact ids): e.g. `EvidenceBundle`, `DraftPatch`, `JailVerdict`, `ReviewJSON`, `ImprovementProposal`. Join nodes enforce completeness (all required branches `done` **or** explicitly `unavailable` — never silent empty-as-healthy). **POC:** `policy_gate` and `verifier` nodes emit immutable receipts (rule id / check id, inputs hashed, pass|fail, timestamp) before downstream mutation edges fire. **Post-POC:** human `approval` nodes may add who/what/when receipts the same way.

### Branching rules

- **Static DAG preferred** for production topologies (Electrum EOD, review pipelines).
- **Bounded dynamic expand** allowed only inside a declared subgraph template (max fan-out, allowed node kinds, tool scopes) — same spirit as Swarm worker lists.
- Cycles forbidden at write time (plugin validates; may mirror Kahn-style checks — do not depend on patching `kanban_db_graph`).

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

1. **Creation API (plugin-owned)** — `hermes graph start --topology …` (or plugin CLI) + `create_graph_run(...)` that calls **public** Kanban create/link (and records run id in metadata/events). Does **not** call into or patch `kanban_swarm.create_swarm` internals; may *mirror* Swarm’s shape as a template.
2. **Dispatcher** — no fork, no private hooks: still claims `ready` tasks. Plugin influences workers only via assignee/skills/body/metadata the public create API already accepts.
3. **Control gates** — **POC:** plugin-side `policy_gate` / `verifier` completion + declarative policy; use public review verbs (`kanban_request_review` / request-changes) only as *machine* verifier workers when helpful. **Post-POC:** optional human `approval` via the same public review transport.
4. **Agent loop** — each specialist remains one AIAgent session with normal tools; graph progress is task status + artifacts + plugin receipts, never mid-turn system-prompt edits.
5. **Observability** — consume public `task_events` + dashboard; plugin may add graph-run filters client-side / metadata conventions without a new core telemetry product.

### Failure and budgets

- Inherit Kanban `failure_limit`, iteration checkpoints, and worktree isolation **as exposed by public behavior**.
- Per-graph **wall budget** and **max concurrent branches** enforced in the **plugin** at create time (and via metadata workers honor) — not by patching the dispatcher.
- Cancel = mark remaining non-terminal nodes blocked/cancelled via public verbs + optional compensate nodes; never leave orphan `ready` work without an event.

### Prompt-caching / core-surface discipline

- No new **core** tool unless a skill + plugin CLI cannot do it. Prefer a plugin-provided tool/CLI that wraps public `kanban_*` create/link/complete.
- Graph guidance injected as **user/tool content** for workers that own a graph task, gated by ownership — same pattern as today’s kanban guidance.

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

Ralph is **not** on this path. Drafts already use the Hermes oneshot harness; head/reviews today bypass the gateway for LM Studio as a **latency optimization**, not as the graph’s correctness model.

### Correctness vs performance (Electrum)

- **Correctness dependency:** the graph layer must work with **oneshot-per-node** semantics (separate session / worker per node — Kanban worker or `hermes chat` oneshot). Joins, receipts, resume, and prompt-caching assume that model.
- **Optimization note (not a design requirement):** today’s in-process LM Studio wave for head/reviews may remain as a **performance refinement** for market-hours latency. It is **not** a correctness dependency of the graph layer; shadow/cutover must still pass under oneshot-per-node execution.

### Target consumer shape (dot-hermes only)

1. **Declare an Electrum EOD topology** (YAML/JSON or Python builder) in e.g. `~/.hermes/quant/tools/eod_loop/graph_topology.py` / `skills/trading/electrum/…`:
   - nodes: `head_open` → fan-out `review:*` → `join_reviews` → `head_close` → optional `draft:*` branches → `jail_verify` (verifier) → optional `policy_gate` → `terminal`
   - **POC:** no human approval node — draft apply / promote is gated by jail verifier + policy only (§8)
   - **Post-POC:** optional human `approval` before applying a draft in production hardening
2. **Map node runners** to today’s functions: LM Studio JSON for head/reviews; `run_hermes_oneshot` + `check_worktree_diff` for drafts; pure Python for jail/join — under **oneshot-per-node** (or equivalent session isolation) for correctness.
3. **Cron** keeps calling a thin entrypoint that creates a graph run (Kanban public APIs or plugin runner). An optional in-process LM Studio wave may batch hot review nodes for latency — **performance only**; must not redefine join/receipt semantics.
4. **Artifacts** remain under the EOD day dir (`packet.json`, review JSON, draft reports); graph metadata stores paths/ids, not a second forecast warehouse.

Dot-hermes depends on public Kanban / graph-plugin APIs; pin/upgrade the Hermes checkout before enabling Kanban-dispatched EOD in production cron.

---

## 6. Open questions and migration path

### Open questions

1. **Performance — when to batch hot Electrum nodes in-process?** **Correctness is settled:** Graph v1 must work with **oneshot-per-node** (Kanban worker / `hermes chat` oneshot) and identical join/receipt semantics. Open only as a **performance** question: for latency-bound EOD head/reviews, is an optional in-process LM Studio wave worth keeping as an optimization on top of that model, or is oneshot-per-node alone fast enough once measured?
2. **Where does topology schema live?** **Resolved:** in the **graph plugin / dot-hermes library** (registry + `create_graph_run`), not as patches to `kanban_swarm` / `kanban_db_graph`. Upstream only if a missing *public* Kanban API is required.
3. **Post-POC approval UX (not POC).** When human gates return for production hardening: reuse messaging/desktop approval widgets as-is, or add a graph-run summary surface on the kanban dashboard first? POC topologies must not depend on this answer.
4. **Relation to GoalManager / Ralph.** **Resolved for design (§11):** do **not** rewrite Ralph into the graph. **Reuse** `GoalManager` / `judge_goal` and keep `ralph_loop` as the headless single-goal driver; **extend** later via an explicit M9 bridge (goal verify may consume a graph receipt, or Ralph may enqueue a one-worker / multi-node topology). v1 keeps goals and graphs separate at the write path until that bridge lands.
5. **Dynamic specialist discovery.** Electrum roster is fixed (`REVIEW_IDS`); general graphs may want profile/skill resolution — how much dynamism before we force static DAGs?
6. **Idempotent resume.** EOD already resumes day artifacts; Kanban has reclaim. One resume story for mixed in-process + dispatched nodes needs a single “node receipt” format.

### Migration path (linear EOD → graph)

| Stage | Change | Risk |
|-------|--------|------|
| **M0 — Design (this doc)** | Agree ownership: **plugin / dot-hermes** owns graph layer; Electrum topology in dot-hermes; Kanban stays stock | None |
| **M1 — Schema + library** | Formalize topology dataclass/JSON schema in the plugin; `create_graph_run` via **public** Kanban create/link; tests for cycle/join/`policy_gate`/verifier edges | Low; additive; no core patch |
| **M2 — Shadow Electrum** | Dot-hermes builds topology from the same packet; runs **oneshot-per-node** (or Kanban workers) along `run_day`, calling existing head/review/draft functions; compare report.json. In-process LM Studio wave is optional optimization only | Low; feature-flag |
| **M3 — Kanban / oneshot dispatch** | Nodes run as separate sessions via public Kanban create/claim (or oneshot); optional in-process batch for hot reviews is a measured perf tweak (**no human approval nodes in POC**) | Medium; needs gateway tick ownership |
| **M4 — Jail as verifier node** | `check_worktree_diff` becomes a first-class verifier with typed `JailVerdict` edge; drafts cannot complete without it | Medium; behavior-preserving if wired 1:1 |
| **M5 — Retire linear-only path** | `run_day` becomes a thin loader of the Electrum topology; keep CLI flags (`skip_drafts`, inject_*) as topology overlays | Higher; only after shadow parity |

### Success criteria

- Existing Kanban/Swarm/chat/cron tests green without flags.
- A documented topology can express: parallel specialists, join, `policy_gate`, verifier, synthesizer (human `approval` optional post-POC only).
- Electrum shadow run produces equivalent `report.json` status classes for the happy path.
- No new core tool without toolset opt-in; no prompt-cache break on ordinary chats.

---

## 7. Ultimate vision — graph as the shared multi-step coordination runtime

**One mental model (narrowed by §12):** every Hermes workload that needs **durable multi-step coordination** (joins, typed handoffs, budgets, resume across process death) runs as a **declared topology on the same graph runtime**. The graph is not an Electrum feature and not a Kanban-only convenience — it is the shared spine for that *class* of work. It is **not** a mandate that every agent turn, quiet Ralph loop, in-process `delegate_task`, or `no_agent` one-liner become a board card (see §12.1).

Product loops that are multi-step (Electrum EOD), durable fan-out that outlives a process, Swarm templates, and interactive chat *when the user escalates to structured multi-agent work* become **thin topology loaders** (or single-node graphs when durability/policy is requested). Single-turn chat, GoalManager/Ralph default loops, and hot paths stay **off-graph by default** — meaning they are **not required** to use the graph, **not** that the graph is unavailable to them. Any of those surfaces **may opt in**; the graph is a **floor of capability**, not a mode switch that disables the old path.

The nesting from §2 still holds. What changes is **coverage for multi-step coordination**: instead of each durable surface inventing its own orchestration story, those surfaces emit or load a topology and let the graph + Kanban kernel + harness own joins, budgets, gates, resume, and observability.

```
Workload entry (chat / cron / Ralph / Electrum / CLI / skill)
  → topology load (named template or ad-hoc DAG) when opted in
    → Graph runtime (this layer)
      → Kanban public APIs + dispatcher (oneshot-per-node correctness)
        → Agent loop / no_agent script / policy_gate|verifier (POC) / pure join
          → Prompt (when a model call is needed)
```

Interactive single-turn chat with no declared multi-step work remains a **degenerate one-node graph** (or stays off-graph by default — still free to opt in) — the vision is universal *coordination*, not forcing a board card for every keystroke. Execution of that graph is **local-first** (§9): Hermes and Electrum run on the user’s machine; GitHub holds source of truth, not the runtime.

### 7.1 What this means for each workload today

| Workload today | Role under the ultimate vision | Becomes thin topology loader? |
|----------------|--------------------------------|-------------------------------|
| **Electrum EOD** (`run_day` → head / reviews / drafts / jail) | First production topology; nodes map to existing runners | **Yes** — `run_day` loads the EOD DAG (see §5–§6) |
| **Electrum broadly** (sweep companion, post-agent, focus narrative, other cron) | Each durable multi-step Electrum job is a named topology in dot-hermes; forecast SoT stays in `quant/` | **Yes** for coordination; product math stays out of the graph kernel |
| **Ralph / GoalManager** | Stay a thin GoalManager driver (§11). Multi-step durable fan-out is graph; single-goal “until done” stays Ralph. Bridge (M9) may enqueue a topology or accept a graph receipt into GoalContract verify | **Bridge over time, not rewrite** — Ralph is not a parallel orchestrator today and must not become one; it remains the GoalManager-shaped headless driver |
| **Cron agent jobs** | Job body = create/resume a graph run (or one specialist node); `context_from` / delivery stay cron concerns | **Yes** — cron ticks enqueue topologies |
| **Cron `no_agent`** | Script nodes are first-class graph nodes (deterministic); still no LLM | **Yes** where the script is one step in a larger topology; pure single-script jobs can stay one-node |
| **`delegate_task`** | Remains the **intra-turn** escape hatch only; restart-safe / multi-profile fan-out is a graph fan-out, not process-local children | **Partially** — durable fan-out migrates to graph; in-turn tools stay `delegate_task` |
| **Interactive chat / TUI / desktop** | Default chat unchanged; slash/`hermes graph` / kanban-swarm start a topology; composer may later offer “run as graph” | **Escalation path** — not every message is a graph |
| **Kanban Swarm v1** | First named template in the topology registry (`swarm_v1`) | **Already** a thin topology helper — keep as Graph v1 template |
| **Ad-hoc tasks / CLI one-shots** | `hermes graph start --topology …` or auto-wrap `hermes -z` as a single specialist node when durability or policy gating is requested | **Yes** when coordination flags are set |

### 7.2 Roadmap beyond M0–M5 (toward universal base)

M0–M5 (§6) remain the Electrum-first spine. The phases below **depend on M1** (schema + `create_graph_run`) and preferably **M2 shadow parity** before forcing other surfaces onto the graph. **Autonomy-first sequencing (§8):** POC phases prioritize policy/verifier gates and self-improvement loops; human-approval UX is deferred to post-POC hardening and must not gate M6–M9.

| Phase | Goal | Depends on | Risk / notes |
|-------|------|------------|--------------|
| **M0–M5** | Electrum EOD topology + shadow → optional Kanban dispatch → jail **verifier** + **policy_gate** → retire linear-only `run_day` (**no human approval nodes**) | Design agreement | As in §6 + §8; Electrum is the proving ground for autonomous POC |
| **M6 — Topology registry + Swarm template** | Register `swarm_v1` and Electrum EOD as named templates; CLI `hermes graph start --topology swarm_v1|…`; Swarm CLI becomes a wrapper; templates ship with policy/verifier nodes, not human gates | M1 | Low; additive. Unblocks non-Electrum callers without teaching raw DAGs |
| **M6a — Self-improvement subgraph (POC)** | Named template `improve_v1`: propose topology/prompt/policy candidate → isolated verify → policy_gate → adopt or discard; writes only under allowlisted paths | M1, M6 | Medium — must bound blast radius (allowlist, budgets, no live SoT mutation without verifier) |
| **M7 — Cron enqueue API** | Documented path for cron agent jobs to create/resume a graph run; `no_agent` script-as-node helper; local-first cron on the user host (§9) | M1, M6 | Medium — must respect headless refuse / gateway ownership (`cron/AGENTS.md`) |
| **M8 — Durable fan-out replaces most `delegate_task` graphs** | Skills/docs steer multi-profile restart-safe work to graph fan-out; `delegate_task` documented as intra-turn only | M6, dispatcher budgets | Medium — behavior change for operators who treated delegate as durable |
| **M9 — Ralph / GoalManager bridge** | **Extend, don’t rewrite (§11).** Option A: GoalContract verify may accept a graph-run receipt. Option B: `ralph run` may enqueue a named topology for durable multi-step work while keep looping GoalManager for single-session goals. Judge stays in GoalManager; `ralph_loop` stays the headless sequencer | M6; Q4 resolved as bridge | Medium — explicit bridge design required; Ralph README: not kanban / not a second judge |
| **M10 — Interactive escalation (still autonomous POC)** | Chat/desktop can start or attach to a graph run without leaving the surface; dashboard graph-run filter; **no human approval required to run POC topologies** | M6 | Medium — UX and prompt-injection ownership gates; open Q3 is post-POC only |
| **M11 — Electrum non-EOD topologies** | Sweep companion, focus, other Electrum crons as named topologies in dot-hermes | M5 or M2+M6 | Low–medium — domain only; pin hermes-agent API version; local execution (§9) |
| **M12 — Default for new multi-step work** | Contribution rubric / docs: new multi-step coordination lands as a topology, not a bespoke loop; autonomy-first unless marked post-POC | M6–M9 + M6a proven | Process risk — enforce in review, not a flag day |
| **M13 — Degenerate / universal entry (optional end state)** | Opt-in entrypoint that wraps a job as a one-node graph for unified receipts/telemetry — **never default** for chat/Ralph/`delegate_task` (§12.1) | M12 | Higher — only after receipts format (open Q6) is stable; never break single-turn chat caching |
| **M14 — Post-POC human approval (optional hardening)** | Re-introduce human `approval` nodes / gateway approval UX for production-hardened topologies only | M12; open Q3 | Explicitly **out of POC development loop**; does not replace policy/verifier |

**Sequencing note:** Do **not** make Ralph or interactive chat require graphs before Electrum shadow (M2) and the registry (M6) exist. Do **not** block POC on human approval UX. Universal base is earned by proving one autonomous topology family end-to-end, then templatizing; self-improvement (M6a) lands once registry + verifier receipts exist.

### 7.3 Still out of scope (even in the ultimate vision)

These non-goals from §1 remain binding when the graph is universal:

1. **No mid-turn system-prompt / toolset mutation** — graph steps stay separate sessions/workers; compression remains the only sanctioned cache break inside a turn.
2. **No unbounded autonomy** — every run has typed edges, budgets, max fan-out, and explicit terminals; dynamic expand stays inside declared templates; self-improvement (§8) is policy-gated, not free rewrite of production SoT.
3. **No second judge engine** — GoalManager / `judge_goal` ownership is not replaced by graph node prose; Ralph does not become a parallel orchestrator again.
4. **No Electrum product SoT in the kernel** — forecasts, `derive_action`, jail rules, LM Studio packet schemas stay in `~/.hermes/quant/`; the graph only coordinates.
5. **No foreign orchestrator import** (LangGraph / Temporal, etc.) as the Hermes coordination spine — Kanban process-per-worker + harness remains the substrate.
6. **Not every keystroke is a board card** — off-graph by default ≠ unavailable; chat/Ralph/`delegate_task` stay off-graph until they opt in; the graph is a capability floor, not a mode switch.
7. **Plugins still must not reimplement the stack** — the graph plugin packages topologies/CLI/UI and drives Kanban/public APIs; it must not fork prompt/agent/loop/harness or replace the dispatcher with a private scheduler (see also §13: do not merge `wf.py` into the Kanban path).
8. **POC does not wait on humans** — human approval nodes / HITL UX are **post-POC production hardening only**, not part of the POC development loop (§8).
9. **Runtime is not GitHub Actions / cloud agents by default** — Electrum and Hermes agent processing for this design are **local-first** (§9); GitHub is source-of-truth for code, not the execution venue.
10. **No LangGraph import** — and no silent replacement of Kanban by hermes-workflows’ runner as the Electrum/board spine (§13).

---

## 8. Autonomy-first POC and self-improvement

### 8.1 POC default: fully autonomous

For proof-of-concept workloads (Electrum EOD shadow/cutover, Swarm templates, early universal topologies):

- **Human `approval` nodes are not part of the POC design.** Topologies must reach `terminal` without a human click.
- The **sole control layer** for high-impact edges in POC is:
  1. **`policy_gate`** — declarative allow/deny (path allowlists, budget caps, forbid lists, schema checks, “no live trading / no SoT mutate” style rules).
  2. **`verifier`** — independent evaluative checks (tests, jail porcelain, scorecard, structured JSON schema, GoalContract-style verify when bridged).
- Existing Hermes human approval surfaces (messaging/desktop approval widgets, `kanban_request_review` as a *human* gate) remain available in the product for **post-POC production hardening** only. They must not be required to develop or iterate POC topologies.

### 8.2 Self-improvement as an explicit goal

The graph should be able to **improve itself** under policy:

```
propose_improvement (specialist)
  → build/test candidate (local worktree / working tree — no feature-branch required)
    → verifier (tests, schema, jail, eval harness)
      → policy_gate (allowlisted paths, max diff, no secrets, no SoT without receipt)
        → adopt_improvement | discard
```

In scope for POC self-improvement (when M6a lands):

- Topology templates (node/edge tweaks within a registry entry).
- Prompts / skill text used by specialist nodes.
- Policy rule packs (tightening or refining gates — never silently disabling them).

Out of scope for autonomous adopt (even in ultimate vision without a later explicit policy allow):

- Unbounded rewrite of Electrum forecast SoT / `derive_action`.
- Disabling verifier or policy nodes.
- Mid-turn system-prompt mutation of a live conversation (§1 / §7.3).

**Hermes-native adopt (§9):** change on the local checkout → **local `git commit`** (on `main` or the working line the operator uses) → **immediate `git push` to GitHub** (hard rule §9.4 / §12.6) → next run pulls latest `main` when needed. **No PR / feature-branch edges are required** for Hermes self-improvement or day-to-day Hermes coding. Cursor-driven authorship of this repo still uses the GitHub PR flow (§9.4).

### 8.3 Humans after POC only

| Phase | Human role |
|-------|------------|
| **POC development loop** | None required for gate passage; operators may observe dashboards/logs |
| **Post-POC production hardening** | Optional human `approval` nodes, change-management review, production allowlist sign-off |

### 8.4 Adoption sequence — Cursor builds → Hermes validates → Hermes earns self-build

Explicit rights ladder for the graph layer (and related Hermes-native tooling). This is **not** optional ceremony; it is how build authority moves from Cursor to Hermes:

| Stage | Who | What |
|-------|-----|------|
| **1. Cursor builds** | Cursor (cloud/local + GitHub PR lane, §9 / §12.6) | Authors and lands the graph plugin / design / harness seams via feature branch → PR → merge. Hermes does **not** yet own self-modification of that surface. |
| **2. Hermes validates** | Hermes (local-only) | Runs shadow/cutover topologies, receipts, Electrum parity, policy/verifier gates against what Cursor shipped. Validation is local execution + push-after-commit of *test/result* artifacts when they land in git — not silent local-only SoT. |
| **3. Hermes earns self-build-and-maintain** | Hermes | Only after validation evidence: Hermes may **self-build and maintain** allowlisted graph/topology/prompt/policy surfaces under §8.2 / M6a (local commit → **immediate push**, §9.4). Jail, Electrum SoT, and core hermes-agent kernel changes stay on the Cursor PR lane unless a higher policy explicitly expands the allowlist. |

Do **not** skip stage 2. Do **not** treat “Hermes can edit files” as already having earned stage 3 for the graph layer itself.

---

## 9. Local-first runtime (Hermes + Electrum vs GitHub / Cursor)

### 9.1 Where work runs

- **Hermes (and Electrum under Hermes) = local execution only.** Agents, cron, gateway, Kanban dispatch, LM Studio / model calls, and Electrum product state all run on the **user’s local system** (`HERMES_HOME`, local checkout, local DBs). Hermes execution **never depends on cloud infrastructure** as its runtime.
- **GitHub = code repository and source of truth for latest `main`.** Hermes pulls that SoT down locally when it needs freshness. GitHub is not Hermes’s scheduler, agent host, or market-data plane.
- **Cursor ≠ Hermes.** Cursor is a coding agent that works within GitHub layers and can execute in **cloud or local** environments (e.g. Cursor cloud agents opening PRs against this repo). Hermes agents must not assume they are Cursor: they do not inherit Cursor’s cloud/PR workflow as the default for their own work.

```
GitHub (SoT: latest main; also hosts Cursor PRs)
        │  hermes: git fetch / pull; commit → push (hard rule)
        │  cursor: branches / PRs / cloud or local runs
        ▼
Local machine — Hermes execution only
  hermes-agent checkout + ~/.hermes (Electrum, Ralph, cron, kanban.db)
        │  graph runtime / harness / agent loops
        ▼
Local side effects: edits, commits+push, tests, Electrum DB, LM Studio, gateway
```

### 9.2 Cursor vs Hermes (agents must know this)

| | **Cursor** | **Hermes** |
|---|------------|------------|
| **Role** | Coding agent / IDE / cloud-agent authoring against repos | Personal AI agent runtime + Electrum / Kanban / cron on the user host |
| **Execution** | Cloud **and/or** local | **Local only** for this design |
| **GitHub** | Native layer: branches, PRs, CI, cloud checkouts | Remote SoT to **pull**; not where Hermes “runs” |
| **Landing code** | Feature branch → PR → merge (typical for design/docs/code authored here) | Edit locally → **commit + push** to GitHub; PRs/branches **not required** for Hermes-native work |
| **Graph / harness** | May *author* topology docs into the repo via PR | *Runs* topologies locally; VCS edges stay simple (§9.4) |

### 9.3 What Hermes agents must assume

Harness and graph worker context should inject this split (guidance, topology docs, worker env):

1. **Before substantive work:** pull latest `origin/main` (or the declared base) into the **local** checkout when freshness matters.
2. **During work:** edit, test, and run topologies **only locally**; Kanban/cron/gateway are on this host.
3. **When saving Hermes-native changes:** **`git commit` locally, then `git push` immediately** to the remote GitHub repo (hard rule — no leave-local-only commits on `main`). Do **not** invent feature branches or PRs as a required step of Hermes graph work.
4. **Self-improvement adopts (§8):** local verify → local commit → **push** → done for Hermes; next run may pull `main` again.
5. **Never treat Cursor cloud, GitHub Actions, or a remote sandbox as “where Hermes is.”** Those may exist for Cursor-driven authorship of this repository; they are not Hermes’s execution venue.

### 9.4 Version-control edges in the graph (Hermes-native vs Cursor-driven)

Simplify VCS-related nodes/edges for Hermes-native topologies:

| Edge / step | Hermes-native (default) | Cursor-driven (e.g. this design doc) |
|-------------|-------------------------|--------------------------------------|
| Refresh SoT | `git fetch` + `git pull` / rebase onto `main` | Same, or cloud checkout of the PR branch |
| Land change | **Local `git commit`** (typically on `main`) | Feature branch → push → **PR** → review → merge |
| Publish remote | **Hard rule: `git push` immediately after every Hermes-native commit** | Required for PR / CI |
| Graph nodes | Prefer `local_commit` → `push_remote` / `verify` / `policy_gate` — **no** mandatory `open_pr` / `create_branch` | May include `open_pr` / CI wait when the topology is explicitly Cursor/CI-authored |

**Hard rule — push after commit (non-negotiable):** When Hermes makes **direct local commits** to `main` (or its Hermes working line) — **no PR ceremony** for Hermes-native work — it **must `git push` immediately after every commit**. Cursor cloud agents (and any other remote analysis) read GitHub as SoT; a local-only commit is invisible to them and forks reality. Commit success → push in the same land step; push failure → retry / rebase / retry; **never** leave a Hermes-native commit local-only. This is **not** “open a PR” — only push of the Hermes working line.

**Design rule:** Hermes graph templates must not force PR/branch choreography onto local-only agents. Optional `open_pr` nodes are for **Cursor-driven or explicitly remote-collaboration** topologies only, not the Electrum/Hermes POC spine. A successful Hermes land is `local_commit` **plus** `push_remote`, not commit alone.

### 9.5 Design implications for harness + graph

- Graph **receipts, day artifacts, kanban.db, Electrum packet/report paths** are local filesystem / local SQLite under `HERMES_HOME` and the Electrum tree.
- Topology runners may call `git` as a **local** tool; `gh` / PR helpers are optional edges for Cursor-style workflows, not Hermes defaults.
- Cron `no_agent` / Electrum EOD runners stay on the user host (aligned with Electrum’s local-only product constraint). Correctness = oneshot-per-node; in-process LM Studio batching is optional performance (§5).
- Cursor cloud / GitHub Actions may *author* design and code into the repo (this document’s PR is that path — **stage 1 of §8.4**); **Hermes/Electrum graph execution remains local-first** and does not depend on those systems for runtime.

---

## 10. Operational gaps — recovery, concurrency, topology versions, self-improvement runtime

### 10.1 Mid-flight recovery and rollback

A graph run is durable Kanban state (plus node receipts; optional in-process LM Studio batch still writes the same receipt schema). Recovery reuses Kanban reclaim / failure_limit; rollback is **compensate nodes + workspace isolation**, not distributed transactions.

| Event | Behavior |
|-------|----------|
| **Worker crash / stale claim** | Dispatcher reclaims; task returns to `ready` or increments failure count toward `kanban.failure_limit` (same as today). Graph run id stays; node receipt not marked `done`. |
| **Node fails within `failure_limit`** | Retry same node (same workspace / worktree). Downstream stays blocked on `depends_on`. |
| **Node hits `failure_limit` / `block`** | Mark node `blocked`; fire `block` / optional `compensate` edges; do **not** silently unlock join. Join policies must treat blocked branch as incomplete unless topology declares `unavailable` / compensate-complete. |
| **Operator / policy cancel** | Mark remaining non-terminal nodes `cancelled`/`blocked`; emit cancel event on the graph run; run optional compensate subgraph (cleanup worktrees, discard draft artifacts). Never leave orphan `ready` tasks without an event (§4). |
| **Verifier / `policy_gate` deny** | No downstream mutation edge; worker may `request_changes` back to an upstream specialist, or terminate with receipt. Deny is not auto-rollback of already-`done` upstream nodes unless a compensate edge is declared. |
| **Oneshot / Kanban node crash** | Resume from day-artifact / node-receipt checkpoints (same spirit as today’s EOD resume); on hard fail, leave receipts immutable and restart from last incomplete node — no rewrite of prior receipts. Optional in-process LM Studio batch uses the same receipt law if present. |

**Rollback rule:** already-`done` nodes are never silently undone. Compensate is an **explicit forward subgraph** (cleanup / reverse side effects) linked from cancel/block, not a time-travel of the DAG.

### 10.2 Concurrent graph runs sharing local resources

Multiple graph runs may share one Hermes host (cron + chat + Electrum + Swarm). Isolation layers:

| Resource | Isolation |
|----------|-----------|
| **Kanban tasks** | Separate `graph_run_id` / root task; links stay within the run. Dispatcher claims are per-task. |
| **Workspaces** | Prefer per-task worktrees / scratch dirs (Kanban `workspace_kind`); never two live writers on the same worktree path. |
| **Profiles / workers** | Existing profile spawn + reclaim; per-graph **max concurrent branches** (§4) caps fan-out. Host-wide `kanban` concurrency still applies. |
| **Electrum day / DB** | Product rule: one EOD-ish writer per day artifacts / Electrum DB lease (existing local-only constraint). Concurrent Electrum topologies that mutate SoT must take an advisory lock or refuse. |
| **Model endpoints (LM Studio)** | Shared; bound with `parallel` / queue — graphs must not assume exclusive GPU. Electrum head/reviews already contend here. |
| **Ralph runs** | Single-writer lock per Ralph `run_id` (`ralph_loop.acquire_run_lock`); shadow `HERMES_HOME` may link `kanban.db` but Ralph does not own board cards (§11). |
| **Git working tree** | Hermes-native local commit (§9.4) on a shared checkout needs a **per-repo advisory lock** (or dedicated worktree) before commit nodes; concurrent graph runs must not interleave commits on the same index. |

**Design rule:** concurrency is enforced at create/dispatch/lock — not by asking the model to be careful.

### 10.3 Topology version updates while runs are live

Topologies are **versioned templates** in the registry (M6). Live runs **pin** the template version at `create_graph_run`:

1. **Pin on create** — store `topology_id` + `topology_version` (content hash or semver) on the graph-run root. Workers read the pin, not “latest”.
2. **Publish new version** — registry update affects **new** runs only. In-flight runs keep executing the pinned DAG shape and edge contracts.
3. **No hot-swap of structure** — do not add/remove nodes or rewire edges under a live run (would break joins and prompt-cache-adjacent worker context).
4. **Allowed live overlays** — budget bumps, cancel, operator block, and **parameter overlays** already modeled as flags today (e.g. Electrum `skip_drafts`, inject_*) may apply if the pinned template declares them as overlay knobs — not as silent schema edits.
5. **Drain then cut over** — to force a new topology, cancel or finish in-flight runs, then start new runs on the new version. Self-improvement adopt (§8 / §10.4) publishes a new template version; it does not mutate pins on live runs.
6. **Receipts** — verifier/policy receipts record the pinned `topology_version` so audits explain which program ran.

### 10.4 Self-improvement: meta-topology on the same runtime

**Decision: reuse the same graph runtime** — do **not** ship a second “meta-orchestrator.”

- Self-improvement is a **named template** (`improve_v1`, M6a) whose nodes are ordinary specialist / verifier / `policy_gate` / `local_commit` nodes.
- The improve run is a normal graph run: same receipts, budgets, cancel/compensate, concurrency locks, and topology pinning (§10.1–§10.3).
- **Adopt** publishes a **new** topology/prompt/policy version into the registry (or local files under allowlist); it never rewrites the improve run’s own pin mid-flight.
- Recursion guard: `improve_v1` may not enqueue another `improve_v1` without an explicit policy allow + depth budget (default **depth 0** nested improve = denied).
- Cursor-authored template changes may still land via PR (§9); Hermes-native adopt lands via local commit (§9.4) after verifier + policy_gate.

```
improve_v1 (same graph runtime)
  propose → verify candidate → policy_gate → local_commit → push_remote (adopt) | discard
                 │
                 └─ on adopt: registry publishes topology_version N+1; remote SoT updated
                    (live runs on N unaffected)
```

---

## 11. Ralph vs the graph layer — reuse, extend, or rewrite?

### 11.1 What Ralph is today

Ralph (`~/.hermes/lib/ralph_loop.py`, CLI `~/.hermes/scripts/ralph`, docs `~/.hermes/ralph/README.md`) is a **thin headless driver** around Hermes **GoalManager** + quiet CLI turns:

- Sequences: turn → `GoalManager.evaluate_after_turn` → continue / done / blocked / budget / wait.
- Hermes owns gates, wait barriers, `judge_goal`, and continuation prompts. Ralph persists operator mirrors under `~/.hermes/ralph/runs/<run_id>/` and exits 0 only on `done`.
- Explicit non-goals in the README: **Not Electrum. Not kanban. Not a second judge engine.** Prefer kanban when work is a board card with workers and review handoffs; prefer Ralph for unattended single-goal “keep going until done.”
- Shadow `HERMES_HOME` may **link** `kanban.db` for gateway/runtime continuity; that is sharing state files, not Ralph owning the board.

GoalManager / `GoalContract` / `judge_goal` live in `hermes-agent` (`hermes_cli/goals.py`). Ralph is the local sequencer that calls them (via `ralph_goal_rpc` in production).

### 11.2 Overlap with the graph layer

| Concern | Ralph today | Graph layer |
|---------|-------------|-------------|
| Shape | Single session, linear continue loop | Multi-node DAG (fan-out, join, handoff) |
| Stop rules | GoalManager verdict + shell gate + contract | `policy_gate` + `verifier` + budgets + terminals |
| Durability | Ralph run dir + SessionDB goal meta | Kanban tasks/links/events (+ node receipts) |
| Fan-out | Optional serial subagents (`parallel=1` shadow); not a board | First-class fan-out / join on Kanban |
| Judge | Must use `judge_goal` | Must **not** invent a second judge |
| Relation to kanban | Explicitly **not** kanban | Extends Kanban |

Overlap is real at the abstract level (“run agents until a stop condition with verify”), but the **ownership and shape differ**. Collapsing Ralph into the graph would either fork a second judge or force every overnight goal through board cards — both contradict Ralph’s charter and §1 non-goals.

### 11.3 Recommendation: **reuse + extend (bridge); do not rewrite**

| Option | Verdict | Why |
|--------|---------|-----|
| **Rewrite Ralph into the graph** | **Reject** | Duplicates GoalManager, violates “not kanban / not a second judge,” large blast radius, breaks existing CLI/skill/e2e. |
| **Leave forever disconnected** | **Reject long-term** | Ultimate vision (§7) wants one coordination story for multi-step work; pure isolation forever reintroduces parallel orchestrators. |
| **Reuse GoalManager + keep `ralph_loop`; extend via bridge (M9)** | **Adopt** | Matches §1 (“Not a second judge”), Ralph README, and M9. Ralph stays the headless GoalManager driver for single-goal loops; the graph owns durable multi-node topologies. |

**Concrete bridge (M9, after M6):**

1. **Default:** `ralph run` unchanged — no graph required for single-goal quiet loops.
2. **Option A:** GoalContract `verification` may require a **graph-run receipt** (e.g. named topology completed with verifier pass) before `judge_goal` may return `done`.
3. **Option B:** Ralph may `--topology X` to **enqueue** a graph run for durable multi-step work, then park on GoalManager wait / poll receipt — Ralph still does not become the scheduler.
4. **Never:** move `judge_goal` into graph node prose; never make Ralph the Kanban dispatcher.

**POC sequencing:** Electrum graph (M0–M5) and registry (M6) before any Ralph bridge. Do not block autonomy-first Electrum POC on Ralph.

---

## 12. First-Principles Scrutiny

This section stress-tests forward-looking bets against real Hermes behavior (prompt-caching, Kanban reclaim/`failure_limit`, Electrum EOD jail, `delegate_task` caps, Ralph’s “not kanban” charter). Verdicts: **keep**, **narrow**, or **drop**.

### 12.1 Universal-runtime vision — must *everything* go through the graph?

**Claim under scrutiny (§7 original wording):** the graph becomes the base for *all* agent processing (Electrum, Ralph, cron, `delegate_task`, chat).

**Case for a shared graph spine**

- Durable multi-agent work already converges on Kanban: dispatcher reclaim, `failure_limit`, worktrees, `task_events`, Swarm’s fixed planning→workers→verifier→synthesizer shape (`hermes_cli/kanban_swarm.py`). Re-implementing joins per product loop duplicates bugs.
- Electrum EOD is already a latent DAG (head → reviews → join → drafts → jail) in `~/.hermes/quant/tools/eod_loop/`; naming it as a topology reduces “linear script vs board” divergence when drafts need restart-safe workers.
- Cron agent jobs that create multi-step work and gateway `/kanban` flows already need the same observe/resume story (`cron/AGENTS.md`, kanban dashboard tails `task_events`).

**Case against forcing all workloads through a graph**

- **Prompt-caching / single-turn chat.** Root and `agent/AGENTS.md` invariants: system prompt byte-stable for a conversation; only compression mutates context. Forcing every chat message onto a Kanban card would spawn sessions, break interactive latency, and fight the caching model. Degenerate one-node graphs are ceremony without benefit for `hermes chat` / TUI turns.
- **In-process `delegate_task`.** `tools/delegate_tool.py` is process-local, capped by `delegation.max_concurrent_children` / `oneshot_max_children`, joined inside the parent turn. It is the right tool for short fan-out; it is explicitly **not** restart-safe durable state. Migrating *all* delegate usage to graph fan-out would add gateway/dispatcher latency and board churn for work that must finish inside one turn.
- **Ralph / GoalManager.** `ralph_loop` + `hermes_cli/goals.py` are a single-session continue/done/blocked/budget loop with Hermes-owned `judge_goal`. README: **Not kanban.** Routing every overnight goal through graph create + dispatcher contradicts §11 and adds failure modes (board empty without gateway tick) Ralph deliberately avoids.
- **Electrum latency / `no_agent` cron.** EOD head/reviews today call LM Studio in-process to avoid gateway contention (`eod_loop`); `electrum_eod_loop.py` is a `no_agent` cron wrapper around `run_day`. That in-process wave is a **performance optimization**, not a correctness requirement of the graph (§5). Graph correctness is **oneshot-per-node**; Q1 asks only whether the optimization remains worth it after measurement — not whether the graph depends on embedded LM Studio.
- **Isolation.** Profiles, shadow `HERMES_HOME`, and Electrum’s local DB lease are load-bearing. A universal “everything is a graph run” slogan invites shared-board coupling where islands were intentional.

**Verdict: narrow.** Keep the graph as the **shared runtime for durable multi-step coordination** (Electrum EOD topology, Swarm, cron-enqueued multi-node jobs, chat/Ralph when escalated). Interactive chat, Ralph / GoalManager defaults, in-process `delegate_task`, and single-script `no_agent` jobs stay **off-graph by default** — **not required**, **not unavailable**. They **may opt in** (e.g. `hermes graph start`, Ralph `--topology`, escalate-to-graph from chat) when durability, joins, or policy receipts are needed. The graph is a **floor of capability**, not a mode switch that turns off those surfaces. **Drop** any mandate that those surfaces always become topology loaders. M13 one-node wrap stays **optional opt-in telemetry**, never default.

---

### 12.2 Self-improvement loop — runaway, oscillation, guardrail erosion

**Claim under scrutiny (§8 / M6a):** the system proposes, tests, and adopts improvements to topologies, prompts, and policies through the graph itself.

**Failure modes**

- **Runaway recursion:** improve run enqueues another improve run → unbounded depth (mitigated in §10.4 with default depth 0).
- **Oscillation:** adopt A → metrics dip → adopt ¬A → repeat; no eval freeze window.
- **Guardrail erosion:** a “successful” improve deletes or softens `policy_gate` / verifier / Electrum jail rules so future runs pass more easily — classic Goodhart on the gate itself.
- **SoT corruption:** autonomous adopt rewrites `derive_action` / forecast SoT under `~/.hermes/quant/` (explicit non-goal §1).

**What existing mechanisms already teach us**

- EOD jail (`check_worktree_diff` in `eod_loop/drafts.py`) is a **deterministic path allow/deny** over `git status --porcelain`: forbid lists, symlink escape, and “main checkout got dirty” → `JailVerdict` blocks the draft. It does **not** ask the drafting model whether the change was OK. Self-modification must be governed the same way: **policy outside the proposing model**.
- Kanban `failure_limit` and reclaim bound retries; they do not bound *semantic* self-edit of the rules engine.
- Ralph refuses custom judges on purpose — same instinct: do not let the worker redefine the scorekeeper.

**Policy gates that are actually sufficient (minimum bar)**

1. **Immutable control cores:** diffs that touch jail helpers, `policy_gate` implementations, forbid lists, verifier binaries/scripts, or “disable gate” flags → **hard deny** (not overridable by the improve topology’s own policy pack).
2. **Allowlisted adopt paths only:** e.g. topology JSON under a registry dir, prompt/skill text under named prefixes — never Electrum SoT, never `hermes-agent` kernel without Cursor/PR path (§12.6).
3. **External verifier must pass on a frozen candidate:** tests / schema / jail porcelain / eval harness against the candidate worktree; receipts hashed (§3 / §8).
4. **Depth budget + cooldown:** nested `improve_v1` default deny; max N adopts per wall clock; optional “require metric non-regression vs pinned baseline.”
5. **No self-authored waiver:** policy packs may tighten rules; they may not remove mandatory verifier/jail nodes from templates that declare them.

**Verdict: narrow.** Keep self-improvement as an **optional, tightly gated** template (`improve_v1`), not a standing always-on loop. It **must not** adopt changes that touch the EOD jail / forbid lists, verifier or `policy_gate` implementations, or Electrum forecast SoT (`derive_action`, packet schemas under `quant/`). Prefer prompt/topology tweaks under allowlist; policy packs may only tighten (never loosen or disable gates) without a higher gate or Cursor PR. Drop any reading that the POC *requires* autonomous adopt of production Electrum or kernel code.

---

### 12.3 Security review of self-modifying topologies

**Question:** how do we stop an improve run from weakening the EOD jail (or equivalent) before adopt?

**Required controls (design law, not aspirational)**

| Layer | Mechanism |
|-------|-----------|
| **Static diff policy** | `policy_gate` runs path/content rules on the candidate diff *before* adopt — mirror `_is_forbidden` / jail path classes; deny touches to `drafts.py` jail, cron admissions, SoT, secrets. |
| **Independent verifier** | Separate node (no shared prompt with proposer) re-runs jail porcelain + unit tests on the candidate; must emit pass receipt. |
| **Template integrity** | Registry refuses to publish a topology version that omits required verifier/`policy_gate` nodes for templates marked `requires_gates=true` (EOD). |
| **Dual-lane publish** | Hermes-native adopt = local allowlisted files only (§9.4). Changes to `hermes-agent` kernel or shared jail semantics land via **Cursor PR review**, not silent local main commits from an improve agent. |
| **Audit** | Adopt writes immutable receipt: diff hash, policy rule ids, verifier ids, pinned parent `topology_version`. |

**Verdict: keep (as mandatory constraints on M6a).** Without the static deny-list + template integrity check, self-improvement is **drop**. Security review is not a human HITL node in POC; it is **deterministic policy + verifier**, with Cursor PR as the human review path when the diff escapes the Hermes allowlist.

---

### 12.4 Resource and cost bounds for autonomous runs

**Risk:** fan-out specialists × retries × LM Studio parallel slots × local CPU → host melt / empty board backlog / runaway tokens.

**Existing Hermes bounds to reuse**

- Kanban: `failure_limit`, claim reclaim, per-task worktrees (`hermes_cli/kanban_db*.py`).
- Delegation: `max_concurrent_children`, `oneshot_max_children`, spawn depth (`tools/delegate_tool.py`).
- Graph doc already: per-graph wall budget + max concurrent branches (§4); Electrum DB/day lease (§10.2).
- Ralph: `--max-turns` judge budget + run lock.

**Gaps to close in implementation**

- Host-wide **graph run concurrency** cap (not only per-run branch cap).
- **Token/time budget** per graph run recorded on the root task; dispatcher refuses spawn when exceeded.
- Electrum oneshot/Kanban nodes (and any optional in-process LM Studio batch) must honor the same wall budget.
- Improve runs: stricter caps than product topologies (small max nodes, no nested improve).

**Verdict: keep.** Autonomy-first without these bounds is unsafe on a local host. Treat missing caps as a **POC blocker** for M3+ dispatch and M6a, not a post-hoc nice-to-have.

---

### 12.5 Observability and debuggability after the fact

**Need:** when an autonomous graph misbehaves, a human must reconstruct *what ran* without re-asking the model.

**Reuse**

- Append-only `task_events`, `hermes kanban tail` / `watch` / `log`, dashboard WebSocket (`website/docs/user-guide/features/kanban.md`).
- Graph run id filter (§4); pinned `topology_version` on receipts (§10.3).
- Electrum day artifacts / `report.json`; Ralph `meta.json` + `decisions.jsonl` as patterns for mirrors.

**Requirements**

- Every node completion writes a **receipt** (inputs hash, outputs ref, policy/verifier verdict, timestamps).
- Embedded runners write the same receipt schema to disk even when not on Kanban.
- Cancel/compensate events are first-class in `task_events`.
- “Explain this run” = export receipt bundle + event slice by `graph_run_id` — no reliance on chat transcript alone.

**Verdict: keep.** Non-negotiable for autonomy-first; if receipts are missing, do not cut over Electrum from shadow (M2→M5).

---

### 12.6 Two-lane authorship (design fact, not an open question)

**Fact — not a bet to challenge:** Hermes and Cursor are different execution/authorship lanes. Graph design and agent context must treat this as settled (see also §9).

| Lane | Execution | How code lands | PR / branch ceremony |
|------|-----------|----------------|----------------------|
| **Hermes** | **Local only** on the user host (`HERMES_HOME`, local gateway/cron, local models) | Edit → **direct local `git commit` → immediate `git push` to GitHub** | **No PR/branch**; push is mandatory, PR is not |
| **Cursor** | **Cloud and/or local**; works in GitHub layers | Feature branch → push → **GitHub PR** → merge | **Required** for shared-repo authorship (this design doc’s lane) |
| **GitHub `main`** | Not a runtime | Source of truth Hermes **pulls** before local work and **pushes** after Hermes commits | Merge target for Cursor; fast-forward from Hermes push-after-commit |

Operational notes (still fact, not scrutiny):

- Graph VCS edges for Hermes-native topologies use `local_commit` → `push_remote` / verify / `policy_gate` — **no** mandatory `open_pr` / `create_branch` (§9.4).
- **Hard rule:** Hermes-native direct commits to `main` (no PR) **must push immediately** so Cursor cloud agents always see the latest GitHub SoT — leave-local-only is a design violation (§9.4).
- Adoption rights follow §8.4: **Cursor builds → Hermes validates → Hermes earns self-build-and-maintain** — two-lane authorship alone does not grant Hermes stage-3 self-build of the graph layer.
- `open_pr` nodes exist only for Cursor-driven or explicitly collaborative topologies.
- Concurrent writers on one checkout use advisory locks / worktrees (§10.2); Hermes pulls before substantive work; never force-push shared `main`.

**Verdict: keep as axiom.** Do not re-litigate “should Hermes use PRs?” — no for Hermes-native execution. Do not re-litigate “should Hermes push?” — **yes, immediately after every commit.** Cursor straddles cloud + GitHub PRs. Self-build rights are earned (§8.4), not assumed.

---

### 12.7 Scrutiny summary

| Item | Verdict | One-line rationale |
|------|---------|-------------------|
| Universal runtime for *all* agent processing | **Narrow** | Durable multi-step only; chat / Ralph / `delegate_task` / `no_agent` off-graph by default (**not unavailable**); graph = capability floor |
| Self-improvement via graph | **Narrow** | Optional gated `improve_v1`; **cannot** touch jail or Electrum SoT; not always-on; rights via §8.4 |
| Security of self-modifying topologies | **Keep (mandatory gates)** | Jail-like static deny + independent verifier + template integrity; else drop M6a |
| Resource/cost bounds | **Keep** | POC blocker without wall/branch/host caps analogous to Kanban/`delegate_task` limits |
| Observability of autonomous runs | **Keep** | Receipts + `task_events` by `graph_run_id`; blocker for Electrum cutover |
| Hermes local vs Cursor PR | **Keep as fact** | Hermes = local-only + direct commit + **immediate push**; Cursor = PR lane; §8.4 adoption ladder |

---

## 13. Peer runtime: jacobhausler `hermes-workflows`

**Source:** [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) — Hermes **plugin-catalog** plugin (production-used). Scale snapshot (research checkout): ~**14k** lines in `wf.py`, **461** `test_*.py` files. It is a **peer** graph engine, not a dependency of this design’s Kanban-backed Electrum path.

### What it is (facts)

| Fact | Detail |
|------|--------|
| **Not Kanban** | Does **not** use `kanban.db` or the Kanban dispatcher. Own durable state under `~/.hermes/workflows/<run-id>/`. |
| **Detached runner** | Door (`workflow` tool / `__init__.py`) admits a graph; a background runner (kernel flock on `runner.lock`) executes outside the caller process tree. |
| **Children** | Agent nodes spawn as `hermes chat` **oneshot** children (separate sessions — prompt-cache friendly). |
| **Fingerprint resume (`efp`)** | Effective fingerprint = hash of the node’s own definition **plus ancestor `efp`s** (`wfcommon.efp`). Crash / restart / `amend`: matching receipts **replay-skip**; only drifted nodes re-run. |
| **Typed failures** | Closed `error_class` set + attempts (timeout, cap/seat/quota, schema, precondition, cancelled, …) with a **death table** / harvest-on-death semantics — never infer cause from prose. |
| **Zero-token machine gates** | `gate` / `gate.wait` (timer or argv probe) park at **zero token cost** until release. |
| **Cooperative steer** | `steer` queues text; child pulls via `inbox` / `inbox.jsonl` at the next natural seam — **never** mid-prompt rewrite (aligns with Hermes prompt-caching law). |
| **Seat caps** | Global agent seat budget (`WORKFLOW_MAX_SEATS` / `workflows.max_seats`); typed `seat_wait` / `seat_cap` / `seat_unsupported` refusals. |

### Coexistence (now)

- **Keep both.** Ad-hoc / chat-authored DAGs → hermes-workflows. Durable board / Electrum / Swarm-shaped product topologies → **this** graph plugin over **Kanban public APIs** (§2).
- **Do not merge engines.** Do **not** replace the Kanban dispatcher with `wf.py`. Do **not** import LangGraph (or treat hermes-workflows as “LangGraph-in-Hermes”).
- Ralph in dot-hermes remains the precedent for edge logic beside core; hermes-workflows is the precedent for a **catalog plugin** owning a full runner without forking `hermes-agent`.

### Optional later backend

A future **opt-in** `runtime: workflows` (or equivalent) flag may execute a graph-layer topology on the workflows runner instead of Kanban workers — same typed topology vocabulary, different substrate. That is a **backend choice**, not an engine merge. Default for Electrum/board remains Kanban public APIs until that flag is designed and measured.

### Adopt as normative requirements (into *this* graph layer)

Borrow these **laws** even while the Kanban substrate stays:

1. **`efp`-style resume** — node receipt identity from def + ancestor fingerprints; amend/restart replay-skips unchanged work.
2. **Typed failures** — closed error classes + attempts on every failed node (death/harvest table as needed).
3. **Zero-token gates** — policy/verifier/machine waits must not burn tokens while parked.
4. **Cooperative steer** — inbox/queue only; never mid-prompt system rewrite.
5. **Seat / concurrency caps** — host-wide limits analogous to workflows seats (§12.4).

### Concept map (vocabulary ↔ workflows)

| This design (§3) | hermes-workflows |
|------------------|------------------|
| `specialist` | `agent` node (`hermes chat` oneshot) |
| `policy_gate` / `verifier` | `gate` + machine `wait` (zero-token) |
| `join` | `join` / echo-style fan-in after `after` / quorum |

---

## 14. Semantic memory layer (required architecture pillar)

**Status:** **required** for the graph-layer architecture — not an optional bolt-on. Graph runs that skip a configured semantic-memory provider fail the design’s cross-run recall contract (Electrum day-over-day narrative, improve_v1 proposals, operator prefs, resume without re-deriving world knowledge from the board alone).

### Three durable stores, three jobs (all core)

| Store | Job | Typical location |
|-------|-----|------------------|
| **Kanban board** | Durable task coordination — create/claim/links/events/review | SQLite `kanban.db` |
| **Workflows ledger** (peer) | Ad-hoc DAG run history, efp receipts, events | `~/.hermes/workflows/<run-id>/` (§13) |
| **Semantic memory** | Cross-run / cross-session **knowledge** recall — facts, entities, provenance | `MemoryProvider` backends (Cognee, RelateDB, …) |

All three are **core to the architecture**. Do **not** collapse them: board rows are not a knowledge graph; memory graphs are not a task dispatcher; workflow run dirs are not a substitute for either. Kanban + receipts remain coordination/audit SoT; semantic memory remains knowledge SoT.

### No native GraphDB for coordination (still true)

Research fact (2026-11): Hermes core has **no** Neo4j / ArangoDB / Dgraph used for tasks or workflow ledgers. Catalog plugins that use graph engines (RelateDB, Cognee’s Ladybug/Neo4j backends, …) do so as **`MemoryProvider` knowledge stores**. The graph layer **must** integrate such a provider for semantic memory; it **must not** relocate Kanban/workflow SoT into that GraphDB.

### Required provider integration

A production graph-layer deployment **configures** a Hermes `MemoryProvider` — typically **Cognee** or **relatedb-memory** (RelateDB / embedded openCypher), or an equivalent that meets the same contract:

- `memory.provider` set (one external provider at a time beside built-in `MEMORY.md` / `USER.md`).
- **`memory` toolset enabled** on every graph specialist / oneshot session so recall tools are on the surface.
- Provider stores graph-shaped **knowledge** for cross-run recall — orthogonal to `create_graph_run` and dispatcher claim.

Choosing *which* catalog provider is an ops decision; **having one active** is a design requirement.

### Retrieval pattern (required behavior)

| Path | When | Requirement |
|------|------|-------------|
| **Prefetch** | Once at **turn start** (before the tool loop); skipped for trivial prompts | Inject a **small relevant slice** into the user-message API copy — never a mid-prompt system rewrite |
| **On-demand recall tools** | Mid-turn, when the model calls provider tools (`cognee_recall`, `relatedb_recall`, …) | Specialists **must** be able to pull historical / targeted knowledge during the tool loop without bloating every prefetch |
| **Built-in `memory` tool** | Curated MEMORY.md/USER.md writes | Frozen system-prompt snapshot for the session (prefix cache); live state via tool responses |

Aligns with prompt-caching law (§1 / §7.3): automatic context is turn-bound injection; deep recall is **tool I/O**.

### Who must get mid-turn recall

| Worker shape | Prefetch + provider recall tools |
|--------------|----------------------------------|
| Graph / Kanban **profile** workers, cron agent jobs | **Required** — `memory.provider` + `memory` toolset on |
| **hermes-workflows oneshots** and graph-layer oneshot-per-node specialists | **Required** — same as primary for that profile; oneshot does **not** strip `memory` by default; node `-t` toolsets **must not** drop `memory` |
| **`delegate_task` leaf** children | **Excluded** — leaf subagents lose the `memory` toolset; host skips provider prefetch/sync for `agent_context="subagent"`. Memory-aware graph nodes **must** use oneshot/profile workers, not leaf `delegate_task` |

### Fingerprint-style memory injection (required; borrow §13 `efp` spirit)

Across resume / amend / re-drive, injected memory **must** follow efp-style discipline:

- **Only re-inject what changed** (or what the current node’s query still needs) since the last receipt for this `graph_run_id` / topology version.
- Prefetch budgets stay small; deeper history goes through **on-demand** recall tools, not ever-growing turn-start blocks.
- Do not dump full provider graphs into every specialist prompt.

### Design stance

Semantic memory is a **required pillar** of the three-store architecture. POC shadow may start with a minimal provider config, but Electrum cutover and any topology that claims cross-run knowledge **fails design review** without an active `MemoryProvider` and memory-enabled oneshot/profile workers.

---

## References (in-tree)

- `cron/AGENTS.md` — kanban dispatcher + isolation invariants  
- `agent/AGENTS.md` — turn loop / prompt-caching  
- `agent/memory_provider.py` / `agent/memory_manager.py` — `MemoryProvider` prefetch + tool injection  
- `website/docs/user-guide/features/kanban.md` — multi-agent board  
- `website/docs/user-guide/features/memory-providers.md` — external memory plugins  
- `website/docs/developer-guide/memory-provider-plugin.md` — prefetch vs tools; subagent scope  
- `hermes_cli/kanban_db_graph.py` — decompose / cycle check (**reference shape only** — do not patch for graph delivery)  
- `hermes_cli/kanban_swarm.py` — Swarm v1 topology helper (**reference shape only**)  
- `hermes_cli/kanban_workflow.py` — column / manual move matrix  

## Out-of-tree consumer context

- `~/.hermes/quant/tools/eod_loop/run.py` — `run_day`  
- `~/.hermes/quant/tools/eod_loop/{head,reviews,drafts,agent}.py` — LM Studio vs `hermes -z`  
- `~/.hermes/lib/ralph_loop.py` — GoalManager driver (not EOD; not kanban; §11); **precedent** for custom agent logic beside Hermes without forking core  
- `~/.hermes/ralph/README.md` — Ralph charter and GoalContract population  
- `~/.hermes/lib/ralph_goal_rpc.py` — production GoalManager RPC for Ralph  
- [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) — catalog plugin peer runner (§13); `~/.hermes/workflows/`, `wf.py`, `efp` resume  
- [cognee](https://hermes-agent.nousresearch.com/marketplace/cognee) / [relatedb-memory](https://hermes-agent.nousresearch.com/marketplace/relatedb-memory) — required-class semantic memory providers (§14)  
