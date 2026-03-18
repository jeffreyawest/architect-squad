# History

> No sessions yet. Knowledge accumulates here as dijkstra processes inputs.

## Learnings

### 2026-03-17: Initial State Initialization
- Created persistent state files for Architecture Squad v4
- Grammar v1.0.0 configured with 12 concept types: domain, component, capability, constraint, quality_attribute, decision, assumption, risk, interface, data_entity, pattern, requirement
- Node rules (GR-N-001 to GR-N-013): Established hierarchical containment rules with ROOT → domain as entry point
- Edge rules (GR-E-001 to GR-E-011): Defined valid relationships across all 11 edge types (contains + 10 cross-cutting)
- Structural invariants (GR-S-001 to GR-S-007): Enforced tree structure, depth limits (≤8), and evidence requirements
- Identity matching: type_must_match=true, label_similarity≥0.7, parent_path_types_must_match=true, minimum 2 of 3 criteria
- Merge precedence: confidence_biased evidence weighting, decision_stability=0.7, oscillation_threshold=3
- Initialized HCT v0 with root concept C-575df62d (domain: "Architecture")
- Identity registry v1 created with root concept entry
- Session ID: ff4d79bd-ad5a-44ce-8b90-109cb2a2e73f

## Patterns Observed
_(empty)_

## Session Log
_(empty)_
