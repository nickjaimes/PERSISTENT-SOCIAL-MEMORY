# PERSISTENT SOCIAL MEMORY

**The hippocampus of the stack: shared context that lets agent teams remember across sessions.**

Project 6 of the QUENNE agent-economy series. The first five projects are, by design, *transactional* — discover an agent, verify reputation, check for collusion, catch errors, evaluate the result — and each interaction starts from a blank slate. This layer makes interactions **cumulative**.

## The empirical case

- **Memory transplants move behavior:** transplanting accumulated memory between agents moves the recipient roughly **60% of the way toward the donor's behavior** — slightly more than transplanting persona prompts — and the effect persists from the next turn onward. Memory is not a nice-to-have; it is the substrate of agent identity and social structure.
- **The hard problem is not storage — it is routing.** Sharing everything bloats context and sloppy coordination; sharing nothing prevents agents from grounding and correcting each other.
- **Selective sharing wins:** **+6–12% task success** while cutting token usage by **up to 55%** versus full transcript sharing.

**A good memory layer is a routing layer, not a database.**

## The three layers

| Layer | Function | Best-in-class reference |
|---|---|---|
| **Memory Substrate** | Durable, queryable, framework-agnostic storage of facts, decisions, and causal chains | mcp-memory-service (5ms retrieval, typed knowledge graph, LangGraph/CrewAI/AutoGen) |
| **Selective Routing** | Decide which memory items each role sees, under token budgets | Selective Memory Sharing (AgentGym-RL) + RCR (−35% tokens, −38% runtime) |
| **Relational / Social Memory** | Track what relationships have become: trust, respect, dependence, authority | Relational State Memory (RSM) — persistent relationship layer with gradual shifts |

Full detail: [ARCHITECTURE.md](ARCHITECTURE.md) · Phases: [ROADMAP.md](ROADMAP.md)

## Where Persistent Social Memory fits — the complete stack

| Layer | Project | Function | Social Memory's role |
|---|---|---|---|
| Commerce | Decentralized Marketplace | Discovery, delegation, payment | Prior interactions shape discovery ranking |
| Trust | Portable Reputation | Evidence-based scoring | Relationship state is a finer-grained, pairwise trust signal |
| Security | Collusion Detection | Multi-modal collusion detection | Memory of past coalitions informs graph forensics |
| Correctness | ExComm | Exploration-stage error control | Errors become relationship-state events |
| Meta | Evaluation Science | Decides whether the stack works | Routing decisions are audited evidence |
| **Continuity** | **Persistent Social Memory** | **Carries state across sessions** | **The stack stops starting from zero** |

The first five projects make each interaction safe and correct. This layer gives the stack something no individual project can provide: **history that changes future behavior** — trust that was earned, conflicts that were resolved, and working relationships that persist.

## Status — honest frame

**Blueprint / concept stage.** This repository holds the complete design: the substrate + provenance schema, the pluggable Router (role relevance, recency/causal proximity, provenance trust), the RSM relationship store with its update rules, the 8-week roadmap, and the four hard problems. No code is running yet.

---

Created by Nick Santiago — Founder, QUENNE Initiative
Powered by Muse AI
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
