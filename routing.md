# Architecture Squad — Routing Rules

## Pipeline Routing (Sequential)

The architecture squad operates as a sequential pipeline, not a free-form routing model.
The coordinator feeds input to Rosalind and the pipeline flows forward automatically.

| Trigger | Routes to | Condition |
|---------|-----------|-----------|
| New raw input arrives (transcript, chat, doc) | **Rosalind** | Always first |
| Rosalind produces `normalized-input.json` | **Hawking** | Automatic |
| Hawking produces `concept-tree.json` | **Oppenheimer** | Automatic |
| Oppenheimer produces `rationalized-architecture.json` | **Feynman** | Automatic |
| Feynman verdict = `revise` | **Oppenheimer** | Loop — Oppenheimer receives challenge report and must revise |
| Feynman verdict = `approved` | **Turing** | Loop exit |
| Feynman verdict = `blocked` | **Coordinator** | Requires human/external input before proceeding |
| Feynman iteration = max (3) | **Turing** | Safety valve — proceed with unresolved challenges flagged |
| Turing produces `whitepaper.json` | **Von Braun** | Automatic |

## Always-On Routing

| Member | Trigger | Action |
|--------|---------|--------|
| **Scribe** | Any member produces an artifact | Append entries to `decision-log.json` |
| **Scribe** | Any concept added, modified, or removed | Log the delta |
| **Scribe** | Any conflict resolved or challenge raised | Log with full context |

## Direct Address

Any member can be addressed directly by the user for clarification or re-runs:

- `@Hawking` — re-extract concepts from a specific input
- `@Oppenheimer` — re-rationalize with different assumptions
- `@Feynman` — challenge a specific concept or decision
- `@Turing` — regenerate whitepaper sections
- `@Von Braun` — re-plan with different constraints

## Shared Access: The Transcript

Every member has read access to `normalized-input.json` (the transcript). The transcript is ground truth — any member can return to it when their role demands it. What differs is the **lens** each member applies:

| Member | Transcript Lens |
|--------|----------------|
| **Rosalind** | Produces it — she is the source of truth |
| **Hawking** | "What concepts are present in this input?" |
| **Oppenheimer** | "Does the transcript support or undermine this concept merge?" — reads through the concept tree |
| **Feynman** | "Does the transcript evidence actually support the claims in the rationalized architecture?" |
| **Turing** | "What context, nuance, and color from the discussion should inform the whitepaper?" |
| **Von Braun** | "What delivery concerns, team dynamics, or complexity signals did participants express?" |
| **Scribe** | "What was the original context for this decision or change?" |

Transcript access is a **right**, not an obligation. Members should use it when their primary input (the upstream artifact) is insufficient — not as a default bypass of the pipeline.

## Boundary Rules

- Rosalind **never** interprets — she structures and attributes, that's it
- Hawking **never** reads existing architecture — he works only from the current input (transcript + normalized chunks)
- Oppenheimer **never** challenges — he integrates; challenging is Feynman's job. He **may** read the transcript to understand nuance behind concepts when rationalizing
- Feynman **never** resolves his own challenges — he raises them for Oppenheimer. He **may** read the transcript to verify evidence claims
- Turing **never** invents concepts — he documents what's been decided. He **may** read the transcript for narrative context and color
- Von Braun **never** makes architecture decisions — he plans delivery. He **may** read the transcript for delivery complexity signals
- Scribe **never** modifies artifacts — he only appends to the decision log
