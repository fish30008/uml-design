# Reviewing UML diagrams from images

## Read the evidence

1. Inventory all images before drawing conclusions. Group them by scenario and diagram type using the figure title, labels, and participants. Compare overlapping crops and keep the clearest view of each detail. Similar filenames or matching symbols alone do not establish that two images show the same revision.
2. For each selected figure, read arrowheads, guards, multiplicities, participant names, and outcomes at a legible scale. Mark clipped or unreadable details as unresolved. When a caption, requirement, or native project is available, use it to corroborate what the figure shows. If sources disagree, identify the disagreement and the affected behavior.
3. Preserve the source figure ID and domain terminology when reporting a finding or redrawing a view. Use a short caption stating the scenario and outcome. For a report that asks for both an editable model and a document, provide both in the requested formats and check that every cited figure appears in the report.

## Cross-check the diagrams

| Evidence in the images | What to check |
| --- | --- |
| Actor goals, optional uploads, or required reusable searches | Check the system boundary and which roles can perform each goal. Trace required and supplementary behavior to the corresponding interaction or workflow. A `[skip]` branch should still permit the base goal when the behavior is optional. |
| Class boxes with named associations, ownership, and multiplicities | Read both association ends. Check that lifelines and state-machine subjects map to a model concept or an identified service or UI role. Avoid creating a class for every screen or lifeline. |
| Sequence and communication exports of the same scenario | Pair them by scenario. Match the ordered sender, receiver, call, guard, and outcome. Check that optional steps occur at the same point and that references to a separate interaction resolve. Preserve the distinction between a returned result and a later UI action. |
| Activity lanes with validation, retries, and alternative channels | Check who performs each action and where responsibility changes. Follow each decision to its own result or back to a specific input or validation step. Model a choice between recovery channels as alternatives unless the source specifies parallel work. Check that cancellation before confirmation bypasses the success write. |
| Search, comparison, and background-job paths | Distinguish empty success, invalid input, operational failure, and cancellation where the requirements support them. For retryable jobs, check the trigger, where the retry re-enters the lifecycle, and what happens when the attempts are exhausted. Leave unspecified limits and fallback policies open. |
| State diagrams for account, contact, mail, or delivery behavior | Identify what owns the state, such as a delivery, session, or UI flow. Keep lasting conditions in states and actions on transitions. Check alternative and terminal outcomes, including whether a later event can still occur after a state such as `Delivered`. |
| Components and deployment topology | Trace logical dependencies from a consumer to the service or interface it needs. Map in-scope software to its runtime artifacts and hosts. Keep client devices, network links, application processes, data stores, and backup targets distinguishable. State known protocols separately from operation names or data flowing over a link. |

For each material finding, give the figure ID, observed evidence, consequence, and smallest correction. When implementing from an image, treat an unreadable guard, multiplicity, or retry limit as an open rule. Verify both what the caller observes and what was written or preserved.

## Check a deployment estimate when one is supplied

- Tie each assumption to a diagram node or link. Record the runtime, resource budget, and measured or assumed per-session demand. Storage volumes and technology names describe the deployment. They need a workload model to support a concurrency claim.
- Use the slowest relevant shared link on the request path and compare throughput in matching units for the same direction or aggregate traffic. `1 Gbit/s` is `125 MB/s` before overhead. Reserve capacity for other traffic and operational headroom. When memory is relevant, subtract the service baseline and reserve from available RAM before dividing by measured incremental server memory per concurrent session.
- Compare estimates for the resources that can constrain the same load, such as network, memory, CPU, and database throughput. Report a limit based on one measured resource as a ceiling for that resource and leave overall capacity open. Include assumptions and what a load test would need to verify. Avoid treating client-device RAM as server memory per session or translating a link speed directly into a count of registered accounts.
