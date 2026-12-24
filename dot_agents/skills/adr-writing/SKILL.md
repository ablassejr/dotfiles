---
name: adr-writing
description: Write, revise, or review architecture decision records (ADRs) and decision sections of design proposals. Use when capturing an architectural principle, clarifying ownership, or separating a lasting decision from its current implementation. For migration plans or technology evaluations alone, use the appropriate planning or research workflow.
---

# Write a principle-first ADR

Give the reader a rule they can use when the implementation changes. Keep the record short enough to see the decision, its reason, and its practical effect at a glance.

## Find the decision

Read the request, the local ADR index, and the nearest related records. Follow the project's numbering, status, template, and supersession rules. Give each concern one owning record. Amend it or supersede the affected part as local practice requires. Link to decisions that still stand.

Separate what the user approved from what the code happens to do and what you recommend. Record only approved decisions as settled. If drafting a proposal, label it accordingly. Surface any additional restrictions, defaults, or exceptions separately for approval. Never infer approval from an existing implementation.

## Write the record

Use the following shape when the project leaves the format open. Adapt the headings to the decision.

- **Title.** Name the principle in words a future maintainer can repeat. Name a technology in the title only when choosing that technology is itself the decision.
- **Decision.** Lead with the rule in one sentence. Define each responsibility once. When the distinction matters, walk through a short example in ordinary language showing who acts, who decides, and what the user observes.
- **Why.** Describe the concrete ambiguity or failure the rule prevents. Explain the material tradeoff. Include alternatives only when they clarify the decision or the local template requires them.
- **How we apply it.** In a separate, optional section, map each responsibility to its current implementation. Verify what runs today. Label selected but pending choices explicitly. A small table works well when several responsibilities have different owners.

Link to the plan or reference guide for rollout steps, file paths, provider settings, verification procedures, and operational exceptions. Keep the rationale understandable without opening those links. Do not create a plan just to fill a section.

## Example

**One owner for each scheduled delivery**

**Decision**

One worker owns a scheduled delivery at a time. If another worker takes over, the first worker loses permission to send. A retry uses the same delivery identity.

**Why**

A slow worker can resume after a replacement has started. Without a clear owner, both can send the same reminder. Waiting for ownership to expire can delay recovery.

**How we apply it**

The scheduler records the current owner in the shared database. The delivery service checks ownership before sending.

## Review the result

Imagine replacing the named tools tomorrow. Does the decision still tell a maintainer what must remain true? Could a reader recognize a violation from the example? If the record requires a specific mechanism, check that the mechanism itself was approved. Remove repeated rationale and move incidental mechanics out of the decision.

For a review request, identify the precise wording that confuses policy, present behavior, or proposed work. Offer a concise rewrite. For a file edit, check the status, index entries, links, and scope of any supersession.
