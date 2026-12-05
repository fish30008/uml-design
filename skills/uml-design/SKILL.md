---
name: uml-design
description: Use when implementing a use case from UML or designing, reviewing, and documenting UML from requirements, code, images, reports, or existing models. Covers use case, class, sequence, communication, activity, state machine, component, and deployment diagrams, including PlantUML and multi-view reports.
---

# UML Design

Treat each diagram as a view of the same system. Choose the view that answers the reader's question and keep names, responsibilities, and outcomes consistent across views.

## Implement a use case from UML

When the user asks for code, follow [Implementing from UML](references/uml-to-code.md) to map one coherent scenario to project entry points, implement its behavior, and verify its outcomes. Use the design workflow below for requests to create or review diagrams.

For diagram photos, screenshots, or cross-view reviews, use [Reviewing UML diagrams from images](references/image-review.md). It also covers deployment sizing when the input includes capacity figures.

## Design or revise a model

1. Establish the system boundary, audience, and level of detail. Determine whether the task documents an existing system or proposes a design. Ground existing behavior in the supplied requirements, code, or model. Mark proposals, assumptions, and unresolved rules where they affect the diagram. Ask only for missing decisions that prevent meaningful progress.
2. Use the requested diagram type or use the table below. Build the smallest set that covers the requested questions. Read the relevant sections of the [offline notation reference](references/notation.md). Consult linked sources when exact version-specific conformance is required.
3. Draft the elements and relationships before choosing the layout. Use the project's domain terms and existing diagram conventions. For multi-view work, give related views a shared scenario name or requirement ID and use the same success and failure outcomes.
4. Apply the checks below and deliver editable source in the requested format. For a report or an archive-based task, read [Report and model examples](references/report-and-model-examples.md).

| Question | View |
| --- | --- |
| What goals can external roles achieve within the system boundary? | Use case |
| What are the domain concepts, their relationships, and their multiplicities? | Class |
| Which participant sends each message, and in what order? | Sequence |
| Which participants collaborate, and over which links do numbered messages travel? | Communication |
| How do actions, decisions, retries, and parallel paths form a workflow? | Activity |
| How does one entity change state in response to events? | State machine |
| What software units provide or require interfaces? | Component |
| Which artifacts run on which devices or execution environments? | Deployment |

## Deliver and verify

- Use the requested format or the project's existing notation and tooling. Default to editable PlantUML when neither specifies a format. Where a renderer lacks a construct, name the approximation or use a modeling tool that supports it. A UML communication diagram, for example, can be approximated with participant nodes and numbered directional messages on links. A Mermaid diagram is appropriate only when its supported notation fits the requested view.
- For observed models, check names and directions against requirements, code, or the original model. In multi-view designs, compare use-case outcomes with interaction paths and workflow exits. Map relevant messages to their receivers and lifecycle changes to their triggers. Check that deployment artifacts correspond to the components they manifest where the mapping is in scope.
- Check notation even if the source renders. Use a local renderer when available and inspect the resulting labels, arrows, guards, and layout. If rendering or native model validation is unavailable, identify the check that remains open. Keep private diagrams in local or explicitly authorized tools.
- When reviewing, cite the diagram, element, or source requirement for each finding. Explain the incorrect or ambiguous meaning and show the smallest correction that resolves it. Preserve the author's terminology where it remains accurate.
