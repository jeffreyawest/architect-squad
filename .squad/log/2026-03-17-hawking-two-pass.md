# Session Log: Hawking Two-Pass Extraction

**Date:** 2026-03-17  
**Topic:** Two-Pass Extraction for Hawking (Concept Cartographer)  

## Decision

Hawking now runs two extraction passes per input:
- **Round 1** (`extraction_r1`): Produces provisional `local-concept-graph-r1.json`  
- **Round 2** (`extraction_r2`): Refines to final `local-concept-graph.json` with full-picture context  

## Rationale

Two-pass extraction enables self-revision: consolidating duplicates, refining relationships, completing cross-references, and recalibrating confidence levels.

## Scope

- Charter updated with refinement categories  
- Pipeline manifest restructured (extraction_r1 → extraction_r2)  
- Routing rules split across two entries  
- Documentation updated (team.md, DESIGN.md)  

## Files Staged

- pipeline-manifest.json  
- .squad/routing.md  
- .squad/team.md  
- schemas/DESIGN.md  
- .squad/agents/hawking/charter.md
