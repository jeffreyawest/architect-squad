# Architect Squad

A pipeline of six AI agents that turns raw architecture discussions — meeting transcripts, design docs, voice memos — into structured deliverables: concept trees, rationalized architectures, whitepapers, and phased delivery plans.

## The Pipeline

```
Raw Input → ROSALIND → HAWKING → OPPENHEIMER ↔ FEYNMAN → TURING → VON BRAUN
               │            │           │            │          │          │
          Normalized    Concept     Rationalized  Challenge  Whitepaper  Delivery
           Input         Tree      Architecture   Report                 Plan
```

| Agent | Role | Named For |
|-------|------|-----------|
| 🧬 **Rosalind** | Input Normalizer | Rosalind Franklin — extracted structure from noisy X-ray data |
| 🌌 **Hawking** | Concept Cartographer | Stephen Hawking — mapped the invisible structure of the universe |
| ⚛️ **Oppenheimer** | Integrator | J. Robert Oppenheimer — unified disparate disciplines into one effort |
| 🔬 **Feynman** | Challenger | Richard Feynman — dismantled root causes others couldn't see |
| 📜 **Turing** | Whitepaper Author | Alan Turing — formalized the abstract into the concrete |
| 🚀 **Von Braun** | Delivery Planner | Wernher von Braun — turned theory into phased engineering programs |
| 📋 **Scribe** | Decision Logger | The unnamed scribes who preserved knowledge across civilizations |

## How It Works

1. **Rosalind** normalizes raw input into speaker-attributed, topic-segmented chunks — the shared ground truth
2. **Hawking** extracts a hierarchical concept tree (~30-50 concepts with typed relationships and evidence links)
3. **Oppenheimer** rationalizes the concept tree against existing architecture knowledge, resolving conflicts
4. **Feynman** stress-tests the rationalized architecture — if the verdict is `REVISE`, Oppenheimer must address challenges and resubmit (max 3 iterations)
5. **Turing** synthesizes the approved architecture into a formal whitepaper with ADRs and diagrams
6. **Von Braun** translates the whitepaper into a phased delivery plan with dependencies and decision gates

**Scribe** observes every stage and maintains an append-only decision log — the institutional memory across runs.

Every agent also has read access to the original transcript through the **lens model**: each reads the same source through their role-specific lens, recovering nuance that upstream abstractions may have flattened.

## What It Produces

From a single 90-minute meeting transcript:

| Artifact | Example |
|----------|---------|
| Normalized input | 8.4 KB — chunked, attributed, topic-segmented |
| Concept tree | 47 concepts, 24 relationships, evidence-linked |
| Rationalized architecture | 4-layer unified view with conflict resolutions |
| Challenge report | Verdict with categorized findings by severity |
| Whitepaper | 15-section document with ADRs and diagrams |
| Delivery plan | Multi-phase plan with dependencies and decision gates |

## Repo Structure

```
agents/           Agent profiles — identity, process, boundaries, quality criteria
schemas/          JSON Schema contracts between agents (draft 2020-12)
  common.schema.json              Shared types: envelope, evidenceRef, conceptId
  normalized-input.schema.json    Rosalind's output format
  concept-tree.schema.json        Hawking's output format
  rationalized-architecture.schema.json  Oppenheimer's output format
  challenge-report.schema.json    Feynman's output format
  whitepaper.schema.json          Turing's output format
  delivery-plan.schema.json       Von Braun's output format
  decision-log.schema.json        Scribe's append-only log format
  pipeline-manifest.schema.json   Orchestrator configuration
routing.md        Pipeline routing rules and the Oppenheimer ↔ Feynman loop
charter.md        Rosalind's agent profile (input normalizer)
OVERVIEW.md       End-to-end pipeline description with first-run results
DESIGN.md         Schema design decisions and extension points
```

## Key Design Decisions

**Artifact envelope** — Every output wraps in a standard envelope carrying `artifact_id`, `input_artifact_ids` (provenance chain), and `session_id`. Any concept in a delivery plan traces back to the original transcript chunk.

**Evidence references** — Every concept links to specific chunks in Rosalind's normalized input via `evidenceRef`. No concept floats without grounding.

**Stable concept IDs** — `C-{kebab-case}` identifiers (e.g., `C-event-driven-messaging`) persist across the entire pipeline, making the concept tree a true knowledge graph.

**Enum-based extension** — All enums (concept types, challenge types, section types, delivery strategies) are the extension points. Adding an enum value is a backward-compatible change.

## Current Status

- **Schemas**: Defined and validated against first pipeline run
- **Agent profiles**: Complete for all six agents + Scribe
- **Pipeline execution**: Manual — sequential calls, each stage takes 2-5 minutes
- **Scribe**: Specified but not yet implemented
