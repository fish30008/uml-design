# Diagram style guide

Use a clean UML report style for new diagrams when the project leaves the style open. Make each figure legible on its own and keep related figures recognizable as views of the same scenario.

## Appearance

- Use a white canvas (`#FFFFFF`), black labels (`#000000`), pale yellow shapes (`#FFFFCC`), and thin burgundy outlines and connectors (`#990033`). Use light gray (`#C0C0C0`) for swimlane headers when supported. Deployment nodes can use light faces and gray side shading. Keep labels legible at the report's final figure size.
- Use a plain sans-serif font. Keep the main flow aligned, put alternate paths beside it, and leave space around arrowheads, guards, and multiplicities. Split a crowded view by scenario or subsystem before shrinking its labels.
- Use UML shapes, arrowheads, and line styles consistently. A use-case ellipse, rounded activity action, state box, component symbol, and deployment node each identify a different kind of element. Use color as a consistent visual treatment.

## Layout by diagram type

| View | Layout and labels |
| --- | --- |
| Use case | Put the named system boundary around a column or logical groups of goal ellipses. Place external actors at the sides, close to the goals they participate in. Keep `«include»` and `«extend»` labels beside their dashed arrows. Use short verb phrases for actor goals. |
| Class | Put the primary domain class near the center and arrange related classes around it. Use compartments for the name, relevant typed attributes, and operations. Place role names and multiplicities beside their own ends and keep composition diamonds visibly attached to the whole. |
| Sequence | Put the actor on the left, followed by the relevant UI or boundary, coordinator, and domain or service lifelines. Read from top to bottom. Use short call labels with meaningful arguments, dashed replies for returned values, and a visible branch for alternatives. When there is a matching communication view, keep message order and numbering consistent. |
| Communication | Use a compact row or cluster of participants linked by directional, numbered messages. Keep return labels and arrows separated from calls on shared links. Use the same scenario title, participant names, and optional paths as in the sequence view. |
| Activity | Use vertical swimlanes headed by the actual roles or responsibilities, often the actor on the left and the system on the right. Use rounded action boxes labeled with verbs. Put the normal flow top to bottom. Show bracketed guards on outgoing branches and route corrections back to the specific input or validation step. Make the success, empty-result, cancellation, and error outcomes visible where the scenario defines them. |
| State machine | Name the entity or session in the title and put the normal lifecycle down a central column. Put alternate and retry paths beside it. Use the initial dot and final bullseye where appropriate. Keep transition labels close to their arrows in `event [guard] / effect` form where those parts apply. |
| Component | Arrange consumers before their providers, or group them by subsystem. Use UML component symbols and label interfaces or dependencies where the names help explain the design. Keep the application entry point visually separate from supporting components and external services. |
| Deployment | Arrange the client, application host, and supporting nodes along the request path, with workers, storage, or backup nodes on nearby branches. Use node boxes for hosts and clearly identify deployed artifacts inside them. Label known communication paths with the protocol or purpose. Include link rates or host specifications when the report calls for them and the values are known. |

## Report figures

- Group figures by diagram type. Use a stable ID such as `UC1`, `CD1`, `SD1`, `COL1`, `AD1`, `ST1`, `CMP1`, or `DEP1` if the project has no naming convention. Use a concise scenario title and a numbered caption below the image. Follow it with a short explanation of the main outcome and any important alternate path.
- When several views describe one scenario, use the same title and terminology throughout. Reference a companion figure when an optional action or a reused workflow has its own diagram. Keep a hardware or capacity table next to the deployment figure when the requested report includes one.
- Keep editable source with rendered figures when both are requested. Inspect the export at its intended page size to catch clipped labels and crowded connectors.

## PlantUML activity example

```plantuml
@startuml
skinparam SwimlaneTitleBackgroundColor #C0C0C0
<style>
root {
  FontColor #000000
  LineColor #990033
  Shadowing 0
}
canvas {
  BackgroundColor #FFFFFF
}
activityDiagram {
  activity {
    BackgroundColor #FFFFCC
  }
  diamond {
    BackgroundColor #FFFFCC
  }
}
</style>
|Member|
start
:Request copy;
|Library system|
:Check availability;
if (Copy available?) then ([yes])
  :Reserve copy;
  :Show confirmation;
else ([no])
  :Show availability message;
endif
stop
@enduml
```
