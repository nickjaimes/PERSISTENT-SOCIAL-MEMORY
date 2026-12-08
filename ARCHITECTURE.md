# ARCHITECTURE — Substrate → Routing → Social Memory

## Layer 1 — The Memory Substrate (don't build a vector store)

The substrate must answer a different question than a standard RAG database: not *"what text is similar?"* but *"what decisions were made, what causal chains connect them, and which agent owns which memory?"*

**mcp-memory-service** is the closest ready-made primitive — a self-hosted REST/MCP service with:

- **Typed knowledge-graph edges** (`causes`, `fixes`, `contradicts`) — agents share causal chains, not just isolated facts.
- **X-Agent-ID header** for scoped retrieval — memory is tagged by agent identity, so a routing layer can enforce ownership.
- **Local ONNX embeddings** — memory never leaves your infrastructure, which matters for cross-organizational deployments.
- **SSE events** — real-time notifications when any agent stores or deletes a memory, enabling reactive routing.

A lighter alternative is **grid-memory**, exposing first-class primitives for multi-agent teams: `grid.fact()`, `grid.decide(rationale=...)`, and `grid.handoff(from_agent=..., to_agent=..., status=...)` — explicitly modeled for AutoGen, CrewAI, and LangGraph teams.

**Build task:** adopt mcp-memory-service as the substrate. Add a **provenance schema** on top: every memory carries its originating agent ID, the task/run that produced it, and a confidence score. This schema is the interface the routing layer consumes.

## Layer 2 — Selective Memory Routing (the core contribution)

Where the project stops being "just a database" and becomes a **coordination mechanism**. The routing layer decides, at execution time, what each agent should see.

**Reference architecture: Planner–Executor–Critic with a controller.** The AgentGym-RL study formalizes selective sharing as a lightweight controller deciding what information is written to a shared scratchpad — not whether the scratchpad exists, but what enters it and who retrieves what. Three regimes compared — private, fully shared, selectively shared — and **selective wins on both success and token efficiency** (+6–12% success, −55% tokens).

**Role-Conditioned Context Routing (RCR):** role-conditioned relevance scoring + token-budgeted selection. Each agent has a role profile; memory items are scored for relevance to that role and task stage; the top items fitting the token budget are routed. On multi-hop QA, ALFWorld, and WebShop: **−35% token usage, −38% runtime** versus full-context sharing, with task performance maintained or improved.

**Gated-Memory Routing** (for long-horizon teams): routing from complete history forces later decisions to process every prior step. A learned Retrieval Gate supplies each agent a compact, decision-relevant state instead of the full trajectory.

**Build task:** implement a **Router** component with a pluggable scoring function. The default scorer combines:

1. **Role relevance** (RCR-style role-conditioned scoring).
2. **Recency and causal proximity** (memory items produced in the current run get a boost).
3. **Provenance trust** (memory from a high-reputation agent, per Project 2, gets a modest boost — never a mandate).

The Router outputs a **per-agent context bundle under a token budget**, not a global transcript. **Every routing decision is logged** (what was included, what was excluded, why) as an evidence artifact for the evaluation layer (Project 5).

## Layer 3 — Relational State Memory (what the relationship has become)

Most memory systems remember *events*. Persistent social memory must also remember *relationships* — and relationships are not just a history of events; they are an evolving state with **trust, respect, dependence, and authority** as distinct dimensions.

**Relational State Memory (RSM)** defines six relationship patterns, each with five dyads: trust building, betrayal/repair, power asymmetry, cooperation/competition, dependence–respect split, and sudden conflict — spanning both salient turning points and gradual accumulation. It applies nine fixed behavioral questions at each checkpoint, from low-risk (replying to a message) to high-risk (disclosing a secret or entrusting a deadline). **Key empirical result: the effect of memory is more pronounced for gradual shifts in dependence and authority than for only salient breaches.**

**Why it matters for the stack:** the reputation layer (Project 2) computes a *global, portable* score. RSM computes a *pairwise, evolving* state. Two agents may each have high global reputation but a relationship history marked by a past betrayal — and that history should shape routing. An agent with low formal authority but high demonstrated competence in a domain should have its contributions weighted accordingly.

**Build task:** a **relationship state store** alongside the substrate. Each directed dyad (A→B) carries a state vector over the RSM dimensions. Update rules are triggered by execution outcomes:

- a **successful handoff** strengthens trust;
- a **caught error** (from ExComm, Project 4) is a betrayal event;
- a **repeated deferral** to another agent's judgment signals dependence.

The routing layer consults this state — e.g., when a low-trust dyad collaborates, route more verification-oriented memory (prior failures, conflict records) to the trusting agent.

**Reference — Mesh:** the Mesh framework (Apache-2.0) is the closest operational reference for persistent agent societies — in daily research use since February 2026 across four model families, with agents that "remember each other the next day." Its architecture separates the **network router** (message broker, persists conversation history in SQLite) from the **agent router** (manages what is in context for one agent). This project's routing layer is a more sophisticated version of Mesh's agent router — study its separation of concerns.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
