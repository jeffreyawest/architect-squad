# Architecture Squad — Input Guide

## What You Need to Provide

The squad processes meetings, chats, documents, and voice transcriptions into a living concept graph. It works with as little as **raw content + a purpose statement**. More context makes it better, but it's never required beyond purpose.

---

## The One Requirement: Purpose

Every input must have a purpose. Without it, the squad doesn't know why this content matters and can't prioritize what to extract.

**Purpose has two parts:**

1. **Type** — pick one:

| Type | When to use |
|------|------------|
| `divergent_exploration` | Brainstorming, exploring options, no decision expected |
| `convergent_decision` | Making or ratifying a specific architectural choice |
| `diagnostic_review` | Reviewing something that went wrong or needs improvement |
| `status_update` | Progress check — what's done, what's blocked, what's next |
| `requirement_gathering` | Capturing what the system needs to do |
| `design_review` | Evaluating a proposed design for feedback |
| `incident_response` | Responding to a production issue or outage |
| `knowledge_transfer` | Onboarding, handoff, or explaining existing architecture |

2. **Statement** — one sentence describing what this input is about:
   - "Deciding between event-driven and request-response for the order pipeline."
   - "Reviewing the auth failure from last week's outage."
   - "Exploring options for the data migration strategy."

That's it. With just a purpose and the raw content, the squad works.

---

## Enrichment Levels

You choose how much context to provide. The pipeline is the same at every level — what changes is confidence.

### Level 1 — Raw Content + Purpose

**You provide:**
- The content (transcript, chat log, document, etc.)
- Purpose type + statement

**The squad infers:**
- Who is speaking (from transcript labels if present)
- What role they play (from behavioral signals — who makes declarations, who asks questions, who frames things from a specific perspective)
- How authoritatively each statement was made
- What perspective each speaker represents

**What you get:**
- Full concept graph extraction
- All relationships mapped
- Evidence linked to source
- Every inferred field tagged as `inferred` — nothing pretends to be confirmed

**When to use:** Most of the time. Especially for quick processing of meeting transcripts, Slack threads, or documents where assembling a participant roster isn't worth the effort.

**Example submission:**
```
Purpose: convergent_decision — "Choosing the caching strategy for the product catalog service."

[paste transcript or upload file]
```

### Level 2 — + Participant Roster

**You provide (in addition to Level 1):**
- Who was in the meeting/thread, with:
  - Name
  - Role (e.g., "Principal Architect", "Security Lead", "Dev Lead — Catalog Team")
  - Perspective they typically represent (e.g., "security", "performance", "delivery")
  - Authority level: `decision_maker`, `domain_expert`, `informed_contributor`, or `observer`

**What changes:**
- Speaker attribution is confirmed, not inferred
- Evidence carries confirmed source reliability
- Dijkstra can weight evidence by confirmed authority
- Feynman can verify whether the speaker had standing to make the claim

**When to use:** When the meeting involves people with meaningfully different levels of authority and the distinction matters. Architecture review boards, decision meetings with stakeholders, any session where "who said it" changes how much it should weigh.

**Example submission:**
```
Purpose: design_review — "Reviewing the proposed API gateway architecture before implementation."

Participants:
- Sarah Chen, Principal Architect, perspective: system design, authority: decision_maker
- Marcus Webb, Security Lead, perspective: security, authority: domain_expert
- Priya Patel, Dev Lead — Gateway Team, perspective: delivery, authority: domain_expert
- Jordan Liu, Junior Engineer, perspective: implementation, authority: informed_contributor

[paste transcript or upload file]
```

### Level 3 — + Organizational Context

**You provide (in addition to Level 2):**
- Team/org unit
- Who has decision authority over what topics (may differ from general authority)
- Prior session IDs this continues from (if this is a follow-up)

**What changes:**
- Authority structure is explicit — "Sarah has final say on API design, Marcus has final say on security posture"
- Session lineage lets the squad connect this input to prior context
- Evidence from this session can be weighted against the organizational decision structure

**When to use:** Formal architecture governance, multi-session design processes, situations where organizational authority matters (not just subject-matter expertise).

**Example submission:**
```
Purpose: convergent_decision — "Final decision on the API gateway pattern. Follows sessions from Jan 15 and Jan 22."

Team: Platform Engineering
Org: Cloud Infrastructure Division

Participants:
- Sarah Chen, Principal Architect, perspective: system design, authority: decision_maker
- Marcus Webb, Security Lead, perspective: security, authority: domain_expert
- Priya Patel, Dev Lead — Gateway Team, perspective: delivery, authority: domain_expert

Authority structure:
- Sarah Chen: final authority on API design patterns and integration architecture
- Marcus Webb: final authority on security posture and compliance requirements

Continues from: [session ID from Jan 15], [session ID from Jan 22]

[paste transcript or upload file]
```

---

## Common Scenarios

### "I have a Teams transcript where everyone in the room is 'Room 3'"

Use Level 1. The squad handles this:
- All statements attributed to a group identifier (`group-1`)
- Evidence still extracted, concepts still mapped
- Authority inferred from *what was said*, not *who said it* ("We will use Kafka" is authoritative regardless of who said it)
- All evidence tagged as `source_reliability: unattributed`
- Downstream members note the lower confidence transparently

The concepts are still useful. The confidence is just lower. If the same topic comes up in a later session with proper attribution, the evidence stacks and confidence increases.

### "I have a design document, not a meeting"

Documents are automatically routed to **Faraday** instead of Shannon. Faraday processes documents differently — he respects the document's own structure (headings become topic boundaries, sections become chunks), extracts provenance (author, status, review history), and classifies content types from section context (a "Rationale" section produces `rationale` chunks, not generic `statement` chunks).

**Level 1 example:**
```
Purpose: design_review — "Evaluating the proposed caching strategy for the product catalog."

Document type: design_doc
Document status: proposed

[paste document or upload file]
```

Faraday infers the author from the document if possible and classifies authority from the document's status. A `proposed` design doc from an unknown author carries less weight than an `approved` ADR.

**Level 2 example (adds author metadata):**
```
Purpose: convergent_decision — "This ADR captures the team's decision on the messaging pattern."

Document type: adr
Document status: approved
Author: Sarah Chen, Principal Architect, perspective: system design
Represents: team_position

[paste document or upload file]
```

### "I have an approved ADR vs. a rough draft doc"

Both go to Faraday, but they carry very different authority:

- **Approved ADR**: `document_status: approved`, `represents: organizational_position`. Evidence from this document carries `source_reliability: confirmed_authority` and `information_quality: definitive`. Concepts extracted from this are high-confidence.
- **Draft design doc**: `document_status: draft`, `represents: individual_view`. Evidence carries lower reliability. Concepts are extracted but marked as lower confidence. If a later meeting confirms or contradicts the draft, the evidence stacks.

### "I have an RFC with an 'Alternatives Considered' section"

Faraday shines here. He detects the section structure and classifies each section's content type automatically:
- "Background" → `assertion` chunks
- "Proposed Design" → `assertion` chunks
- "Alternatives Considered" → `alternative_analysis` chunks
- "Rationale" → `rationale` chunks
- "Decision" → `decision` chunks

Hawking then extracts concepts from all of these — including the alternatives that were rejected. Those alternatives enter the concept graph with their own evidence, which means the architecture's decision history is preserved, not just the outcome.

### "I have a Slack thread with 40 messages"

Use Level 1. Slack threads typically have individual attribution (usernames). Shannon maps usernames to speakers automatically. If you want confirmed roles, provide a Level 2 roster.

### "I have a formal architecture review with a decision record"

Use Level 2 or Level 3. The participant roster matters — who had authority to make the decisions that were recorded. If this review follows prior sessions, Level 3 lets you link them.

### "I have a rough voice memo I recorded after a whiteboard session"

Use Level 1 with `voice_transcription` source type. Single speaker (you), single perspective. Purpose is critical here — "knowledge_transfer: Capturing the whiteboard discussion about the event bus topology from today's session." Without purpose, the squad can't distinguish your recollection from a formal decision.

### "I want to process the same meeting that was already processed"

Don't reprocess. If new information has emerged since, feed the new information as a new input. The concept graph accumulates — processing the same transcript twice would create duplicate evidence, not better evidence.

---

## What Happens With Your Input

```
                        ┌─ Shannon (conversations) ─┐
Your input + purpose ──┤                              ├──→ Hawking extracts concept graph
                        └─ Faraday  (documents)      ─┘          │
                                                           Dijkstra merges into living HCT
                                                                  │
                                                           Noether validates coherence
                                                                  │
                                                           Feynman audits traceability
                                                                  │
                                                           Global concept graph updated
```

Your concepts accumulate across inputs. Session 1 starts the graph.
Session 12 refines it. Session 37 might challenge earlier decisions.
The graph gets more coherent over time, not less.

**Conversations** (meetings, chats, voice) go to **Shannon** — she infers speaker roles from behavioral signals.
**Documents** (design docs, RFCs, ADRs, emails) go to **Faraday** — he extracts authority from document provenance.
Both produce the same output format. Everything downstream is the same.

---

## Quick Reference

| What you must provide | What helps but isn't required | What the squad infers |
|----------------------|------------------------------|----------------------|
| Raw content | Participant names | Speaker identity |
| Purpose type | Participant roles | Roles from behavior |
| Purpose statement | Authority levels | Authority from linguistic signals |
| | Perspectives | Perspectives from framing language |
| | Org context | |
| | Prior session links | |

**Rule of thumb:** If you'd spend more than 2 minutes assembling the metadata, skip it. Level 1 works. Come back with Level 2 for the meetings that really matter.
