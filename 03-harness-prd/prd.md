You are helping a product manager write an AI PRD for one pillar of Juno, an AI product management assistant at RocketShip.

The pillar: Juno creates a dashboard to track customer feedback on features and capabilities

The PM's first answer for each surface:
Context: Various input sources: slack, emails to support, help board, support tickets in JIRA.  It also has write access to output this information to a web-based dashboard.
Tools: Collate information and draw conclusions based on trends and similarities
Loop: 5
Memory: previous outputs to the dashboard.  memory of what input has already been considered in previous dashboard update cycles
Permissions: read access to the sources listed.  updates to the dashboard (saving previous versions)
Verification: flag suspicious content and report it without putting it into the dashboard such as features that are not actually part of the product, profanity, random or non-sensical content.

The PM said these surfaces matter most for their boring killer: Context, Tools, Memory

The PM chose this archetype: Single-Shot Assistant, where the surfaces that matter most are Context, Verification

Make sure the six surfaces fit the archetype, with the most detail on the ones that matter most.

Turn each first answer into a specific requirement an engineer can build from:
- Context: name the actual sources, what is left out, and how fresh the data must be.
- Tools: list every function as read, draft, write, or send, and name one tool left out on purpose.
- Loop: give a turn ceiling, what makes it stop and hand back to a person, a latency target, and a cost target.
- Memory: say what persists and at what scope, how long it lasts, and who wins when a person corrects Juno.
- Permissions: give auto, confirm, or blocked for read, draft, write, and send, with the reason for each tier that is not obvious.
- Verification: say what check runs before output ships, against what bar, and what happens when it fails.

Create the PRD as a downloadable markdown file named prd.md if you can make files, and also show the full contents in one code block so I can copy it. Use exactly the structure below. Keep every heading and the table as written, replace each placeholder in italics with the requirement, and do not add or remove sections.

# AI PRD · Juno

## Problem & user

_The user problem and who has it._

## The harness

| Surface | Specification |
|---|---|
| 01 Context | _what Juno gets to see_ |
| 02 Tools | _the verb list_ |
| 03 Loop | _turn ceiling and escalation_ |
| 04 Memory | _what persists, at what scope_ |
| 05 Permissions | _read … · draft … · write … · send …_ |
| 06 Verification | _the check before output ships_ |

## 01 Context · Data Requirements

- **Required sources:** _name actual systems and documents, not "internal docs."_
- **Deliberate exclusions:** _what you left out, and why._
- **How fresh it must be:** _how fast a change in a source becomes a change in the answer._
- **When a source is unreachable:** _fail loudly, or degrade how?_

## 02 Tools · System Capabilities

- **The verb list:** _every function Juno may call, with its side-effect class (read / draft / write / send)._
- **Deliberate omissions:** _the tools you did not build, and why. Name at least one._

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** _e.g. 5 turns per request._
- **Escalation trigger:** _what makes it stop and hand back to a human._
- **Latency and cost target:** _e.g. most requests finish in under 8 seconds, under $0.12 per task._

## 04 Memory · Data Requirements

- **What persists, at what scope:** _turn, session, user, or team._
- **How long it keeps it:** _a time limit for each fact._
- **Write rules:** _who outranks the model when a human disagrees._

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | _auto / confirm / blocked_ |
| draft | _auto / confirm / blocked_ |
| write | _auto / confirm / blocked_ |
| send | _auto / confirm / blocked_ |

**Justification:** _blast radius and recoverability for each non-obvious tier._

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** _what is checked, against what bar._
- **Failure behavior:** _what happens when the check fails. Silently dropping the output is never the answer._

## Out of scope

_Any capability not in the verb list, and any action tiered `blocked`. Both are decisions on the record, not omissions._

Ask me a question for any answer that is too vague to specify. Here is an example of the level of detail wanted, from a different product (Airbnb's dispute mediator):

## Context
Required sources, and exclusions:

        Sources:

        • The Listing House Rules, live pull from the production database at the time of claim filing

        • The Damage Claim Form (JSON)

        • The last 48 hours of guest and host messaging on this booking ID only

        Excluded: any message history outside this booking, and either party’s prior dispute record. Scoping to one booking prevents cross-contamination of user history, and prevents the model punishing someone for an unrelated past claim.

      
      
        
How fresh must it be:

        Real-time trigger: the index refreshes instantly on a new damage claim or a new message in the dispute thread.

        Unreachable source: if House Rules cannot be pulled, the mediator does not proceed on cached rules. It halts and routes to a human, because deciding on stale terms is a legal exposure, not a degraded experience.

## Tools
The verb list:

        • search_house_rules(query) — READ

        • read_claim(booking_id) — READ

        • read_thread(booking_id) — READ

        • draft_determination(claim_id, outcome, cited_rules) — DRAFT

        • route_to_human(claim_id, reason) — WRITE

      
      
        
Deliberate omissions:

        No charge_guest(). Moving money is class SEND and irreversible in the guest’s experience even when technically refundable. A human presses that button in V1, full stop.

        No message_guest(). Anything the mediator writes that a guest reads is customer-facing during an active dispute, which is the worst possible place to discover a tone failure.

## Loop
Turn ceiling and escalation:

        Ceiling: 6 turns. On turn 6 it must return its best determination labeled “turn limit reached,” never a silent truncation.

        Escalate: after 2 consecutive failed tool calls, or whenever the rules it retrieves contradict each other. A contradiction is a human’s job, not a tiebreak the model should invent.

      
      
        
Latency and cost:

        Under 12 seconds from claim submission to determination, almost every time. Cost ceiling $0.18 per claim. At ~40k claims a month that is a $7.2k monthly line, which is the number finance actually signed off on.

## Memory
Scope:

        Per claim, never per user. The determination and its cited rules persist for the life of the claim plus the 90-day appeal window. Nothing about a guest crosses from one claim to another.

      
      
        
Expiry and write rules:

        A human mediator’s override is written as the final state and never expires. The model’s original determination is retained alongside it for audit, clearly marked superseded. Model output never overwrites a human decision.

## Permissions
The dial:

        read auto · draft auto · write confirm · send blocked

      
      
        
Justification:

        Reads are auto because the blast radius is wasted tokens. Drafts are auto because a determination sitting in a queue has harmed nobody yet.

        Writes confirm because routing a claim changes a real person’s queue and their expectations about timing. Sends are blocked because money and messages during a dispute are irreversible plus wide, and that combination is never auto no matter how the evals look.

## Verification
The check:

        Every determination must cite at least one house rule clause that appears verbatim in the document pulled this session. Paraphrased or reconstructed clauses fail the check.

      
      
        
Failure behavior:

        If it cannot find a clear rule to support a charge, it stops and says “I do not have enough evidence to decide” and routes to a human. It never produces a better-sounding citation to pass the gate. Cautious beats guessing, and an unverified determination is surfaced labeled, never quietly dropped.
