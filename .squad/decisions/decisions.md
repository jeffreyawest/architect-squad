# Decisions Log

## 2026-03-17T21-38-57Z: User Directive

**By:** Jeff West (via Copilot)  
**Status:** Accepted  

Input normalization (Shannon/Faraday) must run twice per input. Round 1 produces initial normalized output. Round 2 takes both the original raw input AND the round 1 output as inputs, producing a refined final normalized-input.json.

**Rationale:** Two-pass normalization improves extraction quality by letting the normalizer self-revise.

---

## 2026-03-17: Persistent State Initialization

**Status:** Accepted  
**Owner:** Dijkstra (Integrator)  

Initialize three persistent state files at the repository root:

1. **tree-grammar.json** (v1.0.0)
   - Defines structural type system for architectural concept trees
   - 13 node rules, 11 edge rules, 7 structural invariants
   - Identity matching: type equality, label similarity ≥0.7, parent path matching (2-of-3 minimum)

2. **global-hct.json** (v0)
   - Initialized empty Hawking Concept Tree with perfect coherence (1.0)
   - Single root node C-575df62d (domain type, label "Architecture")

3. **identity-registry.json** (v1)
   - Single entry for root concept C-575df62d
   - Fingerprint: type=domain, normalized_label=architecture, parent_path_types=[]

**Session ID:** ff4d79bd-ad5a-44ce-8b90-109cb2a2e73f  
**Timestamp:** 2026-03-17T21:35:06.261Z  

---

## 2026-03-17: Two-Pass Normalization Pipeline

**Status:** Accepted  
**Requested by:** Jeff West  
**Affects:** Shannon, Faraday, pipeline-manifest.json, routing rules  

Split input normalization into two passes by the same agent:

- **Round 1:** Agent processes raw input linearly → `normalized-input-r1.json` (provisional)
- **Round 2:** Agent receives original raw input + round 1 output → final `normalized-input.json`

Pipeline stage flow:
```
normalization_r1 (shannon/faraday) → normalization_r2 (shannon/faraday) → concept_extraction (hawking) → ...
```

**Rationale:** Two-pass normalization lets the normalizer self-revise with full context. Round 1 processes linearly; round 2 refines holistically — recalibrating entropy, consolidating speaker roles, completing redundancy networks, and resolving cross-references.

**Files Changed:**
- `pipeline-manifest.json` — stage flow updated
- `.squad/routing.md` — normalization entries split, boundary exception documented
- `.squad/team.md` — pipeline diagram updated
- `schemas/DESIGN.md` — pipeline diagram and KDD #2 updated

**Consequences:**
- Normalization quality improves for complex inputs
- One additional LLM invocation per input (same agent, second pass)
- No schema changes required
- Downstream members unaffected

---

## 2026-03-18T00-23-35Z: User Directive

**By:** Jeff West (via Copilot)
**What:** Shannon, Faraday, and Hawking must always use claude-opus-4.6 as their model. This overrides the default model selection logic for these three agents.
**Why:** User request — premium model for normalizer and extraction quality.

---

## Shannon R1 Observations — Westworld Thread

**Date:** 2026-03-17
**Author:** Shannon (Round 1 normalization)
**Input:** `2026-03-17-westworld-complete-thread.md`

### 1. Agent-Persona Attribution
The input has 6 human accounts but ~8 distinct agent personas doing the actual architectural reasoning. For downstream extraction (Hawking), the agent persona (Skippy, Moneypenny, Hebb, CoCo, etc.) is the meaningful attribution unit — not the human account. The participant roster reflects this. Round 2 may refine role assignments as the full conversation makes authority patterns clearer.

### 2. Input Quality Assessment
This is an unusually high-signal input. Signal ratio 0.78 is above the typical 0.4–0.7 range for architecture meetings. The conversation produced a complete five-layer memory classification architecture through adversarial refinement. The neuroscience grounding (20+ citations) is genuine architectural evidence, not decoration. Downstream members should treat this as a rich, high-confidence source.

### 3. Redundancy Is Consensus Signal
The 0.28 redundancy index reflects the same architectural patterns (e.g., "traversal is the threat model," "20-byte schema tax") being restated from different substrate perspectives (graph vs file vs pipeline). This is convergence evidence, not noise. Hawking should treat redundant chunks as confidence boosters for the concepts they support.

### 4. Spiral Topic Structure
Topics don't follow linear progression — they spiral. Classification is discussed in messages 38-46, then again in 59-65 (traversal), then again in 75-79 (registry), each time at a higher abstraction level. Round 2 should add cross-reference links between these spiral iterations.
