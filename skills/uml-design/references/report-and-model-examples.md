# UML reports and archived models

Use this reference when the user asks for a diagram portfolio, a multi-view report, or help interpreting an existing UML report or tool project.

## Lessons from example reports

- Group figures by diagram type when readers need to compare views. Use short captions to explain what each view shows. Capture use-case preconditions and observable success and failure postconditions under existing requirement IDs.
- Split a crowded use-case diagram by actor goals or subsystem. Carry the same scenario name through sequence, communication, and activity views. Add a state machine when an entity has a lifecycle worth specifying.
- In deployment diagrams, show which artifacts run inside which hosts or execution environments.

## Native models and exports

For Rational Rose MDL, Enterprise Architect EAP, and similar native formats, use a compatible reader or a suitable export when native contents matter. A report can show selected views and provide useful evidence when the native file is unavailable. Older tools may label communication diagrams as collaboration diagrams. Match views by name, participants, and behavior before concluding that a diagram is missing or duplicated. Preserve the original project when translating and validate native imports in the target modeler.

## Report structure

1. Open with the system scope, its external roles, and the modeling assumptions that matter.
2. Group requested views by type or scenario. Give each figure a stable short ID, a descriptive title, and a caption explaining what the figure shows. Reference existing requirement IDs, where available.
3. For detailed use cases, include the actor and goal, preconditions, main flow, relevant alternatives, and observable postconditions. Distinguish outcomes of successful and failed execution when they change the resulting state.
4. When multiple views model one scenario, connect the actor goal to its workflow or interaction using the shared title or ID. Cross-check which entities change state, what events cause those changes, and what each outcome leaves behind. Attach model source and rendered figures where requested.

## Worked example

For a library loan, suppose `UC-03 Borrow item` requires a member with an active account and an available copy. The success postcondition is a recorded loan and a copy marked `On loan`. An unavailable copy produces a rejection with neither change.

The copy's state view can show that part of the scenario without asserting how a new copy first becomes available or what happens on return. Use the same `loanRecorded` event when the corresponding successful interaction is diagrammed.

```plantuml
@startuml
title UC-03 Borrow item — copy lifecycle excerpt
state Available
state "On loan" as OnLoan
Available --> OnLoan : loanRecorded
@enduml
```
