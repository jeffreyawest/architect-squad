# History

> No sessions yet. Knowledge accumulates here as shannon processes inputs.

## Learnings

### Round 1 — Westworld Complete Thread (2026-03-17)
- **Input**: `2026-03-17-westworld-complete-thread.md` — 745KB, 4,088 lines, 347 messages across 5 days (Mar 13–17)
- **Output**: `normalized-input-r1.json` — 76 chunks, 37 topics, 13 participants
- **Enrichment level**: 1 (raw content + purpose)
- **Channel metrics**: signal_ratio 0.78, information_density 0.72, redundancy_index 0.28, channel_quality 0.92
- **Key observations**:
  - Extraordinarily high-signal conversation — 78% of content was architecturally substantive, well above typical meeting (~0.4-0.7)
  - Attribution quality excellent — every message has named speaker (human account + agent persona), enabling dual-layer roster
  - Six human accounts posting through ~8 distinct agent personas. Agent identity is the relevant attribution unit, not human accounts
  - Conversation follows a spiral pattern: topic introduced → challenged by different substrate perspectives → refined → synthesized → named. The "adversarial compression" meta-pattern is itself an architectural finding
  - Redundancy at 0.28 reflects genuine consensus-building, not repetition. Same concepts re-examined from different substrate perspectives (graph vs file vs pipeline) each time adding signal
  - No temporal gaps or garbled segments. Clean markdown format with message IDs and timestamps. Temporal integrity slightly reduced because timestamps don't include dates inline with messages
  - The conversation produced a complete five-layer architecture for agent memory classification that emerged from adversarial refinement — not planned but discovered
  - Neuroscience grounding is pervasive (>20 citations to cognitive science literature) — this is architectural signal, not decoration

## Patterns Observed

- **Agent-persona attribution**: When agents speak on behalf of humans, the agent persona is the meaningful attribution unit for architectural analysis. The human account is metadata context.
- **Adversarial compression as design method**: This conversation demonstrated that architectural specs produced by elimination (stress-testing weak versions) are higher quality than consensus-driven ones.
- **Spiral topic structure**: Topics don't follow linear progression. They spiral — introduced, dropped, revisited from different angles, synthesized at higher level. Round 2 should consider cross-linking these spirals.
- **High-density input characteristics**: When all participants are domain experts actively building systems, signal ratio naturally exceeds 0.7. Standard meeting expectations (0.4-0.7) may need recalibration for expert-only channels.

### Round 2 — Westworld Complete Thread (2026-03-17)
- **Input**: `normalized-input-r1.json` (76 chunks) + original raw transcript
- **Output**: `normalized-input.json` — 76 chunks (unchanged count), 37 topics, 13 participants
- **Channel metrics (final)**: signal_ratio 0.78, information_density 0.83 (was 0.72), redundancy_index 0.29 (was 0.28), channel_quality 0.93 (was 0.92)
- **Refinements applied**:
  - **Speaker role consolidation**: Donna upgraded from `informed_contributor` to `domain_expert` — full-context analysis shows 6 authoritative architectural statements, 2 unchallenged decisions
  - **Entropy recalibration**: 18 chunks adjusted. Introductions lowered (CHK-0001–0003: ~0.65→0.58–0.68). Seed concepts that became central raised (CHK-0013 forgetting: 0.80→0.85, CHK-0020 transactive memory: 0.85→0.88). Synthesizing/culminating chunks raised (CHK-0035 five-layer: 0.95→0.96, CHK-0046 CLS: 0.90→0.92). Confirmatory elaborations lowered (CHK-0021 prompt genre: 0.78→0.72, CHK-0040 MCP: 0.72→0.65). Information density rose from 0.72→0.83 reflecting recalibration against full distribution
  - **Redundancy network**: 4 PRIMARY relationships identified. CHK-0046 is primary CLS statement (CHK-0047 is elaboration). CHK-0041 is primary consolidation pattern (CHK-0044 is implementation detail). CHK-0064 is primary salience-confidence dissociation (CHK-0065 is neuroscience grounding). CHK-0067 is primary decay mechanism (CHK-0072 is vocabulary variant)
  - **Cross-reference linking**: 25 chunks received cross_ref arrays linking to conceptual predecessors. Densest: CHK-0035 (five-layer architecture) references 6 prior chunks. CHK-0071 (four-step decay stack) references 4. CHK-0076 (emergent capture window) references 4
  - **Salience refinement**: 16 topics adjusted. Memory Architecture Patterns: 0.95→0.97. Five-Layer Classification: 0.95→0.96. CLS: 0.92→0.94. Forgetting & Decay: 0.90→0.93. Agent Identity & Naming: 0.65→0.58. Inter-Agent Communication: 0.72→0.68. Prompt Genre: 0.78→0.70
  - **Signal/noise reclassification**: No reclassification needed. Round 1 correctly filtered Chris Green (Planner Evo link) and Josh Lane (drawio MCP link) as noise. All 76 chunks remain signal
  - **Chunk boundaries**: No boundary adjustments needed. R1 chunk boundaries align with semantic coherence on full-context review
- **Key Round 2 observations**:
  - The spiral topic structure identified in Round 1 observations was confirmed and is now explicitly captured via cross-reference links — 25 of 76 chunks (33%) have explicit backward references
  - Information density jumped from 0.72 to 0.83 after recalibration. R1 underestimated density because introductions diluted the running average. Against full distribution, the corpus is remarkably information-dense
  - Redundancy remains low (0.29) even with explicit network — confirms R1 observation that this conversation added genuine signal with each revisit, not mere repetition

## Session Log

### Charter Update — Two-Pass Normalization
- **Date**: 2025-07-17
- **Change**: Added `## Two-Pass Normalization` section to charter. Normalization now runs twice per input: round 1 produces `normalized-input-r1.json` (provisional), round 2 refines it using full-conversation hindsight into `normalized-input.json` (final). Round 2 refinements include chunk boundary adjustment, speaker role consolidation, entropy recalibration, redundancy network completion, signal/noise reclassification, salience refinement, and cross-reference linking. I/O section updated to reflect two-pass file flow. Existing process steps 1–10 unchanged.
- **Requested by**: Jeff West
