# Copilot Instructions — Architect Squad

## What This Repo Is

This repo defines a **six-agent sequential pipeline** that transforms raw input (meeting transcripts, design docs, voice memos) into structured architecture artifacts. It is a specification repo — markdown agent profiles, JSON schemas, and design docs. There is no application code, no build system, no tests.

## The Pipeline

```
Raw Input → ROSALIND → HAWKING → OPPENHEIMER ↔ FEYNMAN → TURING → VON BRAUN
               │            │           │            │          │          │
          Normalized    Concept     Rationalized  Challenge  Whitepaper  Delivery
           Input         Tree      Architecture   Report                 Plan
```

Each agent reads the previous agent's JSON output and produces the next artifact. The **Oppenheimer ↔ Feynman loop** is the only non-linear step: Feynman challenges Oppenheimer's architecture, and if the verdict is `revise`, Oppenheimer must address the challenges and resubmit (max 3 iterations). **Scribe** observes all stages and maintains an append-only decision log.

Every agent also has read access to Rosalind's `normalized-input.json` (the "lens model" — each reads the transcript through a role-specific lens), but transcript access supplements the upstream artifact, never bypasses it.

## Agent Boundary Rules

These are strict — violating them breaks the pipeline's separation of concerns:

- **Rosalind** normalizes only. Never interprets content or extracts concepts.
- **Hawking** extracts concepts from current input only. Never reads existing architecture or the decision log.
- **Oppenheimer** integrates only. Never challenges — that's Feynman's job.
- **Feynman** challenges only. Never resolves his own challenges — that's Oppenheimer's job.
- **Turing** documents only. Never invents concepts not in the rationalized architecture.
- **Von Braun** plans delivery only. Never makes architecture decisions.
- **Scribe** logs only. Never modifies artifacts, never speaks to the user. Append-only.

## Schema Conventions

All schemas live in `schemas/` and follow JSON Schema draft 2020-12.

- **Artifact envelope**: Every artifact wraps in `artifactEnvelope` (from `common.schema.json`) carrying `artifact_id`, `input_artifact_ids` for provenance, and `session_id`.
- **Concept IDs**: Pattern `C-{kebab-case}` (e.g., `C-event-driven-messaging`). Stable across the entire pipeline — same ID from Hawking through Von Braun.
- **Evidence references**: `evidenceRef` links any claim back to a specific `chunk_id` in Rosalind's normalized input. Every concept must have at least one.
- **Extension via enums**: All enums (concept types, challenge types, section types, delivery strategies, member IDs) are the extension points. Adding an enum value is a intended way to extend the system.

### Schema → Agent Mapping

| Schema | Producer | Primary Consumer |
|--------|----------|-----------------|
| `common.schema.json` | — | All agents (shared types) |
| `normalized-input.schema.json` | Rosalind | All agents |
| `concept-tree.schema.json` | Hawking | Oppenheimer |
| `rationalized-architecture.schema.json` | Oppenheimer | Feynman, Turing |
| `challenge-report.schema.json` | Feynman | Oppenheimer (loop) |
| `whitepaper.schema.json` | Turing | Von Braun |
| `delivery-plan.schema.json` | Von Braun | Humans |
| `decision-log.schema.json` | Scribe | All agents (read) |
| `pipeline-manifest.schema.json` | — | Orchestrator |

## File Organization

- `agents/` — One markdown file per agent (`rosalind.md` is `charter.md` at root level). Each defines identity, purpose, inputs/outputs, process, boundaries, and quality criteria.
- `schemas/` — JSON Schema files defining the contract between agents. `DESIGN.md` documents the schema design decisions.
- `OVERVIEW.md` — End-to-end pipeline description with first-run results.
- `DESIGN.md` — Top-level schema design and key architectural decisions.
- `routing.md` — Pipeline routing rules, the Oppenheimer ↔ Feynman loop, and shared transcript access rules.

## When Editing

- **Agent profiles**: Preserve the standard structure (Identity → Purpose → Expertise → Input → Output → Process → Boundaries → Quality Criteria → Reads → Writes). The "does / does NOT" boundary section is critical.
- **Schemas**: Maintain backward compatibility. Extend via enum values, not structural changes. Every schema must reference `common.schema.json` for shared types.
- **Provenance chain**: Any new artifact type must include `artifactEnvelope` and link `input_artifact_ids` to its upstream producers.
- **Concept ID stability**: `C-{kebab-case}` IDs must remain stable as concepts flow through the pipeline. Never rename a concept ID mid-pipeline.
