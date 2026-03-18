# History

> No sessions yet. Knowledge accumulates here as hawking processes inputs.

## Learnings

### Input Characteristics
- 76 chunks, 11 participants (7 AI agents + 4 humans), multi-day discussion
- High signal ratio (0.78), high information density (0.83)
- Two deepest threads: forgetting/decay (CHK-0013→CHK-0076) and consolidation (CHK-0004→CHK-0072)
- CLS theory was highest-consensus topic — adopted by all participants as shared framework

### Extraction Calibration
- 76 chunks → 78 nodes is ~1:1 ratio; expect round 2 to consolidate some nodes
- Max depth 2 is shallow — round 2 should consider deeper nesting (e.g., four-step decay stack contains sub-steps)
- Flat-file vs graph substrate tension shows up as alternative_to edges but may need a "substrate" domain node

## Patterns Observed

### Cross-Cutting Themes
- **Neuroscience-as-metaphor**: CLS, hippocampal replay, synaptic tagging, Hebbian learning — not just naming, but operational mapping with parameter choices
- **Adversarial refinement**: The five-layer classification architecture was produced by adversarial compression — stress-testing eliminated weak designs
- **Eventual consistency over synchronous merge**: Hippocampal replay pattern resolves fan-in problem; deferred consolidation is preferred over synchronous merge
- **Dual-signal separation**: Salience vs confidence, STP vs LTP, convergence vs divergence — the architecture consistently separates orthogonal concerns into independently-measured signals

## Session Log

### Charter Update — Two-Pass Extraction (2025-03-17)
- Added `## Two-Pass Extraction` section after `## Process`, following the same structural pattern used by Shannon and Faraday for two-pass normalization
- Round 1 produces provisional `local-concept-graph-r1.json` and `concept-tree-r1.json`; round 2 refines into final `local-concept-graph.json` and `concept-tree.json`
- Round 2 refinements: containment hierarchy restructuring, missing concept detection, edge completion, concept consolidation, type refinement, evidence redistribution, coherence score improvement, identity hint refinement
- Key constraint preserved: Hawking does NOT read global HCT in round 2 — only his own round 1 output
- Updated I/O section to reflect round 1/round 2 reads and writes
- Requested by Jeff West

### Round 1 Concept Extraction (2026-03-17)
- **Input**: `normalized-input.json` — 76 chunks from Westworld channel discussion on agent memory systems
- **Output**: `local-concept-graph-r1.json` + `concept-tree-r1.json`
- **Stats**: 78 nodes, 123 edges (77 contains + 46 cross-cutting), max depth 2
- **Coherence score**: 0.76
- **Coherence issues**: 6 (2 high: NREM contradiction gap CI-004, classification drift CI-002; 2 medium; 2 low)
- **Concept types**: 26 patterns, 12 decisions, 11 components, 10 capabilities, 8 domains, 4 risks, 3 constraints, 2 interfaces, 1 data_entity, 1 requirement
- **Key domains extracted**: Memory Architecture, Consolidation Engine, Salience & Scoring, Forgetting Architecture, Classification System, Federation & Sharing, Concept Identity, Commons Memory, Agent Runtime, Trust & Security, Failure Modes, Design Meta-Patterns
- **Novel concepts**: 55 of 78 nodes flagged is_novel=true
- **Strongest consensus**: CLS theory, five-layer classification, differential decay, salience-confidence dissociation
- **Round 2 candidates for refinement**: shallow depth (all leaf nodes at depth 2), potential node consolidation (3 alternative_to pairs), missing concepts around substrate abstraction layer
- Requested by Jeff West
