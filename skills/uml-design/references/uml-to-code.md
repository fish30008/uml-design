# Implementing from UML

Use the diagrams and requirements to establish observable behavior. Work through the target codebase's normal entry points so the implementation fits its architecture and existing callers.

## Establish scope and behavior

1. Select the requested use case or the smallest coherent slice of a broader request. Locate the relevant input diagrams or model exports. If a photo or screenshot is the source, use [the image review guidance](image-review.md) to establish which rules can be read. Read requirements and identify whether each view describes the current system or the intended change.
2. Record the actor and entry point, preconditions, success outcome, and documented rejection or failure outcomes. Trace each state or data change to its triggering input and guard. Keep requirement IDs and labels where the model provides them.
3. Compare the views with each other and the current code. Existing code establishes current behavior. Apply the requested target behavior within scope. If authoritative sources conflict, identify the exact rule and its competing interpretations. Ask when choosing would materially change the requested behavior or data contract. Proceed with independent work and record any reversible assumptions. Leave unrelated use cases outside the slice.

## Map the design to code

| Model evidence | What to locate or implement |
| --- | --- |
| Use-case actor, preconditions, and postconditions | The entry point, input checks, externally visible success and failure behavior, and acceptance cases |
| Class relationships and multiplicities | Existing types and ownership, plus invariants where the domain or persistence layer enforces them |
| Sequence or communication messages | Calls between existing collaborators, including the order, inputs, and failure paths the model requires |
| Activity decisions, joins, and retries | Control flow and guards, with concurrency or retries when specified by the design |
| State machine events, guards, and effects | Permitted transitions and their side effects, enforced at the boundary that owns the state |
| Component and deployment views | Ownership across code modules or services, and runtime constraints relevant to the use case |

Treat diagram elements as evidence for behavior and responsibilities. Use abstractions that fit the codebase. For instance, a sequence lifeline may correspond to an existing function or external service, and a business association may be represented by an ID and an existing integrity constraint. Keep related writes consistent when a documented success or failure outcome depends on them changing together.

## Verify and report

Verify through the normal entry point. Check the successful path and the relevant alternatives from the model. For a rejected or failed path, verify the expected error and any required preservation of state or data. Reuse existing tests and add a focused case when a modeled outcome has no suitable coverage. In the handoff, identify the implemented scenario, the code locations that enforce important rules, the checks run, and any remaining assumptions or unresolved decisions.

## Example

`UC-01 Borrow copy` requires an active member and an available copy. The class view allows at most one active loan per copy. The sequence view records the loan and returns confirmation. The state machine allows `Available → On loan` only after the eligibility and availability checks succeed.

Implement the rule through the existing borrowing operation and store the loan and state change as one logical update. Verify that a valid request records a loan and changes the status. Verify that an inactive member or an already-loaned copy gets the documented rejection and leaves both loan records and copy status intact. An undefined renewal policy in a different use case can remain open while borrowing is implemented.
