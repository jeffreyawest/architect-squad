# Architecture Squad — Routing Rules

## Input Routing

| Input type | Routes to |
|-----------|-----------|
| `meeting_transcript`, `chat_history`, `voice_transcription` | **Shannon** (conversational normalizer) |
| `document`, `email_thread`, `pr_discussion` | **Faraday** (document normalizer) |

Both produce the same `normalized-input.json` schema. Downstream members see no difference.

## Merge Pipeline Routing (per-input)

| Trigger | Routes to | Condition |
|---------|-----------|-----------|
| New raw input arrives | **Input Router** | Routes to Shannon or Faraday based on source type |
| Shannon or Faraday produces `normalized-input-r1.json` (round 1) | **Same agent** (Shannon or Faraday) | Round 2 — agent receives raw input + r1 output for holistic revision |
| Shannon or Faraday produces `normalized-input.json` (round 2 complete) | **Hawking** (round 1) | Automatic |
| Hawking produces `local-concept-graph-r1.json` (round 1) | **Hawking** (round 2) | Round 2 — Hawking receives normalized-input.json + r1 graph for holistic revision |
| Hawking produces `local-concept-graph.json` (round 2 complete) | **Dijkstra** | Automatic |
| Dijkstra produces `merge-result.json` | **Noether** | Automatic |
| Noether verdict = `approved` | **Feynman** | Operations applied to HCT |
| Noether verdict = `partial_approval` | **Dijkstra** | Must revise vetoed operations |
| Noether verdict = `blocked` | **Coordinator** | Requires human input |
| Feynman verdict = `revise` | **Dijkstra** | Loop — revise challenged operations. Feynman receives pre-merge HCT (v N), post-merge HCT (v N+1), and merge-result for full traceability |
| Feynman verdict = `approved` | **HCT commit** | Merge complete, HCT version incremented |
| Feynman verdict = `blocked` | **Coordinator** | Requires external input |

## Synthesis Pipeline Routing (on-demand)

| Trigger | Routes to | Condition |
|---------|-----------|-----------|
| Human requests whitepaper | **Turing** | Reads current HCT snapshot |
| Turing produces `whitepaper.json` | **Von Braun** | Automatic |
| Human requests plan only | **Von Braun** | Reads existing whitepaper |

## Always-On Routing

| Member | Trigger | Action |
|--------|---------|--------|
| **Scribe** | Any member produces an artifact | Append to `decision-log.json` |
| **Scribe** | Any edit operation applied | Log with coherence snapshot |
| **Scribe** | Any veto or conflict | Log with full context |

## Shared Normalized Input Access (Lens Model)

Every member has read access to `normalized-input.json` regardless of whether Shannon or Faraday produced it:

| Member | Lens |
|--------|------|
| **Shannon** | Produces it for conversations |
| **Faraday** | Produces it for documents |
| **Hawking** | "What concepts are present?" |
| **Dijkstra** | "Does the evidence data satisfy the matching criteria for this identity resolution?" |
| **Noether** | "What context explains this conflicting evidence?" |
| **Feynman** | "Does the evidence chain from source to graph placement hold?" |
| **Turing** | "What narrative context serves the whitepaper?" |
| **Von Braun** | "What delivery complexity signals exist?" |
| **Scribe** | "What was the original context for this decision?" |

## Boundary Rules

- Shannon **never** processes documents — she handles conversations only. She **never** interprets architectural meaning
- Faraday **never** processes conversations — he handles documents only. He **never** infers speaker roles from behavioral signals (that's Shannon's domain — Faraday works from provenance)
- Hawking **never** reads the global HCT — his extraction must be unbiased
- Dijkstra **never** makes judgment calls — he produces deterministic, provably correct merges. He **never** resolves ambiguity through guessing. He **never** bypasses Noether's proof verification
- Noether **never** makes architectural judgments — she enforces grammar and coherence only
- Feynman **never** fills gaps or makes subject-matter judgments — he challenges aggregation, inference, and traceability only. He **never** resolves his own challenges
- Turing **never** invents concepts — he documents what exists in the HCT
- Von Braun **never** makes architecture decisions — he plans delivery
- Scribe **never** modifies artifacts — append-only to the decision log
- Shannon/Faraday round 2 **reads its own round 1 output** — this is the ONE exception to the "normalizers don't read other members' output" rule. The round 1 output is their own prior work, not another member's artifact
- Hawking round 2 **reads his own round 1 output** — this is NOT a violation of the "Hawking never reads the global HCT" rule. He reads his own prior extraction (`local-concept-graph-r1.json`), not the global state
