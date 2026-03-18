# Ceremonies

## Merge Session (per-input)

### Trigger
New input arrives (transcript, chat, document, etc.)

### Flow
1. Scribe logs `session_started`
2. Input routed: conversations → Shannon, documents → Faraday → `normalized-input.json`
3. Hawking extracts → `local-concept-graph.json` + `concept-tree.json`
4. Dijkstra resolves identities and computes edit operations → `merge-result.json`
5. **Noether Review Loop**:
   - Noether validates grammar + coherence → `coherence-report.json`
   - If `partial_approval`: Dijkstra revises vetoed operations, resubmits
   - If `blocked`: Pipeline pauses, coordinator alerts human
   - If `approved`: Approved operations applied to HCT
6. **Feynman Challenge Loop** (max 3 iterations):
   - Feynman reviews merged HCT → `challenge-report.json`
   - If `revise`: Dijkstra addresses challenges (may propose new operations, which go through Noether again)
   - If `approved`: HCT version committed
   - If `blocked`: Pipeline pauses for human input
   - If max iterations hit: HCT committed with unresolved challenges flagged
7. Scribe logs `merge_completed` or `merge_partial`
8. All members update `history.md`

### Success Criteria
- HCT version incremented
- Coherence score ≥ previous version
- All CONFLICT operations either resolved or explicitly carried forward
- Identity registry updated

## Synthesis Session (on-demand)

### Trigger
Human requests: "Produce the whitepaper" or scheduled cadence.

### Flow
1. Turing snapshots current HCT version
2. Turing generates whitepaper → `whitepaper.json` + rendered document
3. Von Braun generates delivery plan → `delivery-plan.json`
4. Scribe logs synthesis events

### Success Criteria
- Whitepaper covers all active concepts in HCT snapshot
- Stability levels reflected in both whitepaper and delivery plan
- Volatile concepts have decision gates, not committed work
