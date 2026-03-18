# Architecture Squad — Schema Design v4

> **Version 4**: Shannon (information-theoretic conversational normalizer), Faraday (document normalizer), Dijkstra (formal graph integrator with provable correctness), tiered enrichment model.

## The Problem

The squad processes inputs iteratively over time — meeting 1, Slack thread 5, design doc 12, meeting 37. The concept tree must remain coherent across all of them. This requires deterministic concept identity, a structural grammar that prevents invalid tree states, an edit algebra that expresses mutations precisely, and a coherence guardian that prevents degradation.

## Split Pipeline

The pipeline is split into two modes:

### Merge Pipeline (per-input)

```
Input N arrives
                  ┌─ Shannon (conversations: transcripts, chats, voice)
  → Input Router ─┤
                  └─ Faraday  (documents: design docs, RFCs, ADRs, emails)
                        │
                  normalized-input-r1.json (round 1 — provisional)
                        │
  → Same agent (round 2: raw input + r1 → refined)
                        │
                  normalized-input.json (round 2 — final, same schema)
                        │
    → Hawking (round 1: extract LOCAL concept graph — session-scoped)
                        │
                  local-concept-graph-r1.json (round 1 — provisional)
                        │
    → Hawking (round 2: normalized-input.json + r1 graph → refined)
                        │
                  local-concept-graph.json (round 2 — final, same schema)
                        │
      → Dijkstra (resolve identities, compute edit operations, propose merge)
        → Noether (validate grammar, compute coherence, veto/approve)
          → [if conflicts: loop back to Dijkstra]
            → Feynman (audit traceability of merged result)
              → [Dijkstra ↔ Feynman loop, max 3 iterations]
                → HCT version N+1 committed

Scribe observes all stages, logs everything.
All members have read access to normalized-input.json.
```

### Synthesis Pipeline (on-demand)

```
Human says "produce the whitepaper" (or scheduled cadence)
  → Turing (generate whitepaper from current HCT snapshot)
    → Von Braun (generate delivery plan from whitepaper)

Scribe logs synthesis events.
```

## Schema File Index

| Schema | Producer | Consumer(s) | Persistence |
|--------|----------|-------------|-------------|
| `common.schema.json` | — | All | — |
| `tree-grammar.schema.json` | Configured at init | Noether, Dijkstra | Persistent shared state |
| `identity-registry.schema.json` | Dijkstra (write), Noether (validate) | All (read) | Persistent shared state |
| `normalized-input.schema.json` | **Shannon** (conversations) or **Faraday** (documents) | All members | Per-session |
| `normalized-input-r1.json` | **Shannon** (conversations) or **Faraday** (documents) — round 1 | Shannon/Faraday (round 2) | Per-session (same schema as `normalized-input.schema.json`) |
| `local-concept-graph-r1.json` | Hawking — round 1 | Hawking (round 2) | Per-session (same schema as `local-concept-graph.schema.json`) |
| `concept-tree-r1.json` | Hawking — round 1 | Hawking (round 2) | Per-session (same schema as `concept-tree.schema.json`) |
| `local-concept-graph.schema.json` | Hawking — round 2 | Dijkstra | Per-session (**source of truth**) |
| `concept-tree.schema.json` | Hawking — round 2 | Humans, tooling | Per-session (derived view from contains-edge subgraph) |
| `global-hct.schema.json` | Dijkstra (mutate via ops) | All (read) | **Persistent — the living graph** |
| `merge-result.schema.json` | Dijkstra | Noether, Feynman | Per-session |
| `coherence-report.schema.json` | Noether | Dijkstra, Scribe | Per-session |
| `challenge-report.schema.json` | Feynman | Dijkstra | Per-session |
| `whitepaper.schema.json` | Turing | Von Braun, humans | On-demand |
| `delivery-plan.schema.json` | Von Braun | Humans | On-demand |
| `decision-log.schema.json` | Scribe | All (read) | Persistent shared state |
| `pipeline-manifest.schema.json` | — | Orchestrator | Config |

## Key Design Decisions

### 1. Purpose is Required, Everything Else Degrades Gracefully

The one hard input requirement is a purpose statement (type + free-text). Without purpose, the squad cannot scope what matters — the same transcript means different things depending on whether the meeting was exploring options or making a decision.

Everything else operates on a three-tier enrichment model:
- **Level 1**: Raw content + purpose. Shannon infers speaker identity, roles, authority, and perspective from behavioral signals. Every inference is tagged as an inference.
- **Level 2**: + confirmed participant roster (names, roles, perspectives, authority levels). Inferred fields replaced with confirmed metadata.
- **Level 3**: + organizational context (authority structure, session lineage, org unit).

The pipeline is identical at all three levels. What changes is confidence — evidence from Level 1 inputs carries `source_reliability: inferred` or `unattributed`; evidence from Level 3 carries `source_reliability: confirmed_authority`. Downstream members see the enrichment level and calibrate accordingly.

Critical scenario: "Room 3" — a Teams meeting with no speaker diarization. Everyone is `group-1`. The system works: concepts are extracted, evidence is linked, but all evidence carries `source_reliability: unattributed` and Feynman notes the lower confidence. If the same topic surfaces later in a properly attributed session, confidence stacks.

### 2. Two-Pass Processing (Normalization and Extraction)

Input normalization runs twice per input through the same agent (Shannon for conversations, Faraday for documents). Round 1 processes the raw input linearly, producing `normalized-input-r1.json`. Round 2 receives both the original raw input and the round 1 output, producing the final `normalized-input.json`.

Two-pass normalization lets the normalizer self-revise with full context. Round 1 processes linearly; round 2 refines holistically — recalibrating entropy, consolidating speaker roles, completing redundancy networks, and resolving cross-references that weren't visible during sequential processing. The round 1 output is the agent's own prior work, not another member's artifact, so this does not violate encapsulation boundaries.

This two-pass pattern extends to concept extraction. Hawking runs twice per input: round 1 produces `local-concept-graph-r1.json` from the normalized input alone. Round 2 receives both the normalized input and the round 1 graph, producing the final `local-concept-graph.json`. This lets Hawking self-revise — consolidating duplicate concepts, refining relationship types, completing cross-references, and recalibrating confidence levels that weren't possible during a single-pass extraction. Hawking's round 2 reads his own round 1 output, not the global HCT, so this does not violate the "Hawking never reads the global HCT" boundary rule.

### 3. Evidence Carries Source Reliability

Every `evidenceRef` now carries `source_reliability` (confirmed_authority → unknown), `information_quality` (definitive → speculative), `perspective`, and `enrichment_level_at_collection`. This propagates Shannon's tiered metadata through the entire pipeline — Dijkstra weights merges by it, Feynman audits against it, Turing reflects it in the whitepaper.

### 4. Anchor-Based Concept Identity

Concepts get a permanent ID (`C-{8-char-hex}`) on first insertion. The identity registry tracks:
- Canonical label (can change; the ID does not)
- Full label history
- Fingerprint: normalized label + concept type + parent path types + description hash
- Status: active, deprecated, merged_into
- Aliases: IDs of concepts that were merged into this one
- Session appearances: every session that touched this concept

During merge, Hawking's provisional IDs (`LC-{kebab}`) are resolved against the registry using a composite match: type match + label similarity + structural position. Dijkstra documents every resolution with rationale.

### 5. Tree Grammar (Structural Type System)

The grammar defines valid tree shapes:
- **Node rules**: Which concept types can be children of which parent types
- **Edge rules**: Which relationship types are valid between which concept types
- **Structural invariants**: Global constraints (no orphans, no cycles, max depth, etc.)
- **Identity rules**: Match criteria for determining concept sameness
- **Merge precedence**: How to resolve ambiguity (evidence weighting, decision stability, oscillation detection)

Edit operations are validated against the grammar BEFORE application. Failed validation produces CONFLICT operations instead of tree mutations.

### 6. Graph Edit Algebra

All HCT mutations are expressed as atomic operations. Both node operations and edge operations are first-class:

| Operation | Preconditions | Effect |
|-----------|---------------|--------|
| `INSERT_NODE` | Contains-edge to valid parent included. Parent-child type valid per grammar | New node + its contains edge added |
| `UPDATE_NODE` | Node exists, field change doesn't violate invariants | Node field modified |
| `REPARENT` | New contains-edge type valid, old removed, no cycles, contains subgraph remains a tree | Node moves in hierarchy |
| `MERGE_NODES` | Both nodes active, types compatible, edges consolidated | One node absorbs the other |
| `SPLIT_NODE` | Node exists, both resulting nodes grammar-valid, edges partitioned | One node becomes two |
| `DEPRECATE_NODE` | No unresolved dependencies, all edges handled | Node and its edges removed |
| `ADD_EDGE` | Source and target exist, edge type valid per grammar for these concept types | New cross-cutting edge |
| `UPDATE_EDGE` | Edge exists, field change doesn't violate invariants | Edge field modified |
| `REMOVE_EDGE` | Edge exists, removal doesn't orphan evidence | Cross-cutting edge removed |
| `CONFLICT` | Any operation whose preconditions fail | Logged for resolution |

Critical invariant enforced on every operation: **the contains-edge subgraph must remain a valid tree** (connected, acyclic, exactly one parent per node). Any operation that would violate this becomes a CONFLICT.

Operations are ordered and applied sequentially. Each operation carries a **correctness proof** (preconditions, postconditions, invariant preservation argument). The global HCT version increments only after a complete merge (all operations applied or conflicted).

### 7. Dijkstra: Formal Integrator with Provable Correctness

Dijkstra replaces judgment-based integration with deterministic algorithms:

**Identity resolution** is optimal bipartite matching with explicit thresholds. Each local node is scored against every global candidate using a weighted composite (type match + label similarity + structural position + description similarity). Scores above `match_threshold` (0.80) are deterministic matches. Scores below `reject_threshold` (0.60) are deterministic new concepts. Scores between thresholds are CONFLICTs with a proof that no unambiguous resolution exists. The algorithm never guesses.

**Edit operations are deterministic.** Same local graph + same global HCT at same version = same merge result. Always. Every operation carries preconditions and postconditions. The composed sequence is verified for consistency (postconditions of operation N satisfy preconditions of operation N+1).

**Ambiguity emits CONFLICTs, not guesses.** When the algorithm cannot determine the correct operation, it proves why no resolution exists and emits a CONFLICT for Noether escalation or human input.

### 8. Noether: Proof Verifier with Veto Power

Under Dijkstra, Noether's role shifts from independent coherence computation to **proof verification**. She verifies that Dijkstra's correctness proofs are valid — that preconditions hold, postconditions are achieved, and invariant preservation arguments are sound. She independently computes coherence (since Dijkstra doesn't claim to optimize for coherence, only correctness).

Noether's veto types: proof_invalid, grammar_violation, coherence_decrease, identity_ambiguity, oscillation_detected, evidence_insufficient, contradicts_anchored_concept.

The overall coherence score must be **non-decreasing** across merges. This is the fundamental conservation law.

### 9. Feynman: Traceability Auditor (Not Gap Filler)

Feynman's scope is strictly **aggregation, inference, and traceability** — not architectural quality or completeness. He does not know what concepts should exist. He cannot fill gaps. He challenges whether the evidence chain from transcript → local concept → identity resolution → edit operation → tree placement holds for each operation.

He receives the **pre-merge HCT** (version N) and **post-merge HCT** (version N+1) so he can trace continuity: did this merge break an existing relationship? Did it silently redefine a concept? Did it destabilize something anchored?

Challenge types are organized in three categories:
- **Aggregation/inference**: unsupported_inference, conflated_concepts, flattened_distinction, misattributed_evidence, overstated_confidence, unexamined_assumption, internal_contradiction, prior_decision_conflict, terminology_inconsistency
- **Structural placement**: unjustified_placement, broken_relationship, over_specification, under_specification
- **Temporal/traceability**: stability_regression, evidence_decay, concept_drift, identity_erosion

Explicitly excluded: missing_concept, scalability_concern, security_concern, feasibility_doubt, single_point_of_failure. These are subject-matter judgments that Feynman does not make. If concepts are missing because topics were never discussed, that's a collection problem outside the pipeline.

### 10. Concept Stability

Concepts track their stability in the global HCT:
- `volatile`: changed in last 2 sessions
- `stabilizing`: changed in last 5 but not last 2
- `stable`: unchanged for 5+ sessions
- `anchored`: unchanged for 10+ sessions AND referenced by decisions

Stability affects downstream behavior:
- Feynman audits temporal traceability: `stability_regression`, `evidence_decay`, `concept_drift`, `identity_erosion`
- Von Braun gives volatile concepts decision gates instead of committed work items
- Turing flags stability levels in the whitepaper

### 11. Shared Transcript Access (Lens Model)

Every member reads `normalized-input.json` through a role-specific lens:
- **Hawking**: "What concepts exist here?"
- **Dijkstra**: "Does the transcript support this identity resolution or merge?"
- **Noether**: "What was the original context for this conflicting evidence?"
- **Feynman**: "Is the evidence as strong as claimed?"
- **Turing**: "What narrative makes this whitepaper persuasive?"
- **Von Braun**: "What delivery complexity signals did participants express?"
- **Scribe**: "What was the context for this decision?"

### 12. Local vs Global Separation

Hawking produces a **local** concept graph (`LC-{kebab}` IDs, session-scoped, no awareness of global HCT). Dijkstra resolves local IDs to global anchor IDs and computes edit operations. This separation ensures Hawking's extraction is unbiased by the existing graph — he reports what was said, not what fits.

### 13. Graph as Source of Truth, Tree as Derived View

The underlying data model is a **labeled property graph**. Hierarchy (`contains`) is one edge type among many — not a separate structure. This means:

- **One data model** for all concept relationships. No joins between a tree structure and a side-channel of cross-cutting links. An LLM reading the graph can traverse any relationship — containment, dependency, constraint — in one structure.
- **Edge operations are first-class.** `ADD_EDGE`, `UPDATE_EDGE`, `REMOVE_EDGE` sit alongside node operations in the edit algebra. Cross-cutting relationships have the same status as hierarchy.
- **The contains-edge subgraph must form a valid tree** — this is a grammar invariant, not a data model constraint. The graph can have any topology; the grammar enforces that the hierarchy subset is well-formed (connected, acyclic, single-parent per node).

Hawking produces three representations from each extraction:

1. **`local-concept-graph.json`** — Source of truth. Nodes + typed edges (including `contains`). Dijkstra consumes this for merge operations.
2. **`concept-tree.json`** — Derived view. Nested JSON tree from the contains-edge subgraph. Cross-cutting edges listed alongside but authoritative only in the graph.
3. **Concept Hierarchy** — ASCII visualization embedded in `concept-tree.json`. Required, rendered first.

If the graph and tree ever disagree, the graph wins.

## Persistent Shared State

Four files persist across all sessions:
1. `global-hct.json` — the living concept graph
2. `identity-registry.json` — concept identity mappings
3. `tree-grammar.json` — structural rules (configured at init, evolves slowly)
4. `decision-log.json` — append-only institutional memory

These files plus the schemas constitute the portable squad. Deploy them to a new context and the squad resumes with full history.

## Encapsulation

To use this squad in a new context:
1. Deploy schemas (interface contracts)
2. Configure `tree-grammar.json` for the domain
3. Initialize empty `global-hct.json`, `identity-registry.json`, `decision-log.json`
4. Instantiate the pipeline manifest
5. Begin feeding inputs

To resume in an existing context:
1. Deploy schemas
2. Load existing persistent state files
3. The squad picks up where it left off
