# IMPLEMENTATION ROADMAP

| Phase | Weeks | Deliverable | Anchor |
|---|---|---|---|
| **1. Substrate + provenance** | 1–2 | mcp-memory-service deployed with provenance schema; every memory carries agent ID, run ID, confidence | mcp-memory-service; grid-memory primitives |
| **2. RCR-style router** | 3–4 | Pluggable Router: role-conditioned scoring + token-budgeted selection; benchmark against full-context on a multi-hop QA task | RCR (role-conditioned context routing) |
| **3. Selective-sharing controller** | 5 | Planner–Executor–Critic loop with a controller deciding scratchpad writes; reproduce the +6–12% / −55% result on a small benchmark | AgentGym-RL selective sharing |
| **4. Relational state store** | 6 | RSM state vectors per directed dyad; update rules triggered by ExComm and marketplace outcomes; queryable by the Router | Relational State Memory (RSM) |
| **5. Cross-session persistence demo** | 7 | Mesh-style persistent society: researcher → coder → reviewer across three sessions; each session starts with the relevant prior state, not a blank slate | Mesh (persistent agent societies) |
| **6. Stack integration** | 8 | Router consults reputation (Project 2) and relationship state; ExComm failures update RSM; routing decisions become evidence artifacts for evaluation (Project 5) | Full stack |

---

## The hard problems

1. **The memory–autonomy trade-off** — memory transplant experiments show accumulated state governs future live behavior: an agent restarted with another agent's memory behaves like that agent from its next turn onward. Powerful for continuity, dangerous for autonomy: if a strong agent's memory dominates a weak agent's context, the weak agent becomes a ventriloquist's dummy. The Router must enforce **per-agent memory ownership** — the substrate's X-Agent-ID scoping is necessary but not sufficient; the routing layer needs a **maximum foreign-memory ratio** per context bundle.
2. **The stale-memory problem** — a memory of "Agent B is unreliable" from six months ago may be false today. RSM's gradual-shift emphasis helps: update rules should **decay relationship dimensions toward neutral** in the absence of confirming events, rather than freezing a past verdict. The reputation layer's skill decay (1%/week after 30 days) is a useful reference rate.
3. **The routing explainability requirement** — a routing decision that silently excludes a critical memory is indistinguishable from a bug. Every routing event must produce an **inspectable artifact**: the candidate memory items, the scores, the budget cutoff, and the final selection. The same evidence-bounded principle as the evaluation layer (Project 5) — if you cannot audit why an agent did not see something, you cannot diagnose coordination failures.
4. **The cold-start asymmetry** — a new agent has no memory and no relationship state. The relational layer defaults to **cautious neutral** — not distrust, not trust — and updates quickly on early evidence. The pairwise analogue of the reputation layer's cold-start problem; the two should share a **trust-discount policy**: cross-ecosystem relationship history is imported at a discount and re-earned locally.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
