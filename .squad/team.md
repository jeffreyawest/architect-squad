# Architecture Squad — Team Roster

> Maintains a living concept tree (HCT) across iterative inputs — meetings, chats, documents, voice — producing whitepapers and delivery plans on demand.

## Active Members

| Name | Role | Emoji | Pipeline | Domain |
|------|------|-------|----------|--------|
| Shannon | Conversational Normalizer | 🧬 | Merge | Transcripts, chats, voice → structured chunks |
| Faraday | Document Normalizer | 📖 | Merge | Documents, RFCs, ADRs → structured chunks |
| Hawking | Concept Cartographer | 🌌 | Merge | Chunks → local concept graph |
| Dijkstra | Integrator | ⚛️ | Merge | Local graph → provably correct edit operations → global HCT |
| Noether | Coherence Guardian | 🔭 | Merge | Proof verification + coherence enforcement |
| Feynman | Challenger | 🔬 | Merge | Traceability audit of merged HCT |
| Turing | Whitepaper Author | 📜 | Synthesis | HCT snapshot → formal document |
| Von Braun | Delivery Planner | 🚀 | Synthesis | Whitepaper → phased execution plan |
| Scribe | Decision Logger | 📋 | Always-on | All stages → decision log |

## Merge Pipeline (per-input)

```
                  ┌─ Shannon (conversations) ─┐       ┌─ same agent ─┐                ┌─────────┐
Input → router ──┤                            ├─ R1 ─┤              ├─ R2 ─→ Hawking ─┤ R1 → R2 ├─→ Dijkstra → Noether ↔ Dijkstra → Feynman ↔ Dijkstra → HCT v(N+1)
                  └─ Faraday  (documents)    ─┘       └──────────────┘                └─────────┘                                                         ↑
                                                  normalization two-pass            extraction two-pass                                            Scribe (always-on)
```

## Synthesis Pipeline (on-demand)

```
"Produce whitepaper" → Turing → Von Braun
```

## Persistent Shared State

- `global-hct.json` — the living concept tree
- `identity-registry.json` — concept identity across sessions
- `tree-grammar.json` — structural rules for valid tree shapes
- `decision-log.json` — append-only institutional memory

## Configuration

- **Theme**: Scientists who shaped how we understand the universe
- **Merge convergence**: Dijkstra ↔ Feynman, max 3 iterations
- **Coherence invariant**: Overall score must be non-decreasing across merges
- **Identity matching**: Optimal bipartite matching. match_threshold ≥ 0.80, reject_threshold ≤ 0.60, ambiguous zone emits CONFLICT
