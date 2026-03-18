# Decisions

> Shared brain for the Architecture Squad. Scribe appends after each session.
> For the structured version, see `decision-log.json`.

## Active Decisions

### Two-Pass Concept Extraction for Hawking

**Date:** 2026-03-17  
**Requested by:** Jeff West  
**Status:** Approved  

Hawking now runs two passes per input, matching the two-pass pattern already established for Shannon/Faraday normalization.

- **Round 1** (`extraction_r1`): Hawking receives `normalized-input.json` and produces `local-concept-graph-r1.json` (provisional).
- **Round 2** (`extraction_r2`): Hawking receives both `normalized-input.json` and his own `local-concept-graph-r1.json`, producing the final `local-concept-graph.json`.

**Pipeline Change:**
```
Before: normalization_r1 → normalization_r2 → concept_extraction → identity_resolution → ...
After:  normalization_r1 → normalization_r2 → extraction_r1 → extraction_r2 → identity_resolution → ...
```

**Rationale:** Two-pass extraction lets Hawking self-revise with full-picture context — consolidating duplicate concepts, refining relationship types, completing cross-references, and recalibrating confidence levels that aren't possible during single-pass extraction.

**Boundary Rule:** Hawking round 2 reads his own round 1 output (`local-concept-graph-r1.json`), not the global HCT. This does not violate the "Hawking never reads the global HCT" rule.

**Files Changed:**
- `pipeline-manifest.json` — renamed `concept_extraction` to `extraction_r1`, added `extraction_r2` stage
- `.squad/routing.md` — split Hawking routing into two entries
- `.squad/team.md` — updated ASCII pipeline diagram
- `schemas/DESIGN.md` — updated pipeline diagram, extended two-pass design decision
- `.squad/agents/hawking/charter.md` — added Two-Pass Extraction section
