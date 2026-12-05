# Offline UML notation reference

Use this guide for the eight views covered by the skill. Structure views show what the system contains and how it is organized. Behavior views show what the system does. Sequence and communication diagrams are both interaction views, with different ways of showing message order.

## Use case

- Draw external roles as actors outside the named system boundary and goals as labeled ellipses inside it. A role can be another system. A line between an actor and a use case indicates participation. Capture the order of steps in an activity or sequence view.
- `«include»` is a dashed arrow from the base goal to required behavior extracted into its own use case. `«extend»` is a dashed arrow from supplementary behavior to a base use case that can complete independently. Name the extension point in the base and record any condition that controls the extension. Model a simple optional input in the scenario unless the input represents behavior worth showing separately.
- Example. `Check out` includes `Verify membership` when verification is required. `Request a receipt` can extend `Check out` at `after payment` when the customer asks for one.

## Class

- A classifier box has a name and can show separate attributes and operations compartments. Use `+` for public, `-` for private, `#` for protected, and `~` for package visibility when visibility matters. A typical operation label is `+findCopy(id: CopyId): Copy`.
- Use a solid line for an association. A multiplicity describes how many objects at that end can relate to one object at the opposite end. `1` means exactly one, `0..1` means optional, `0..*` means zero or more, and `1..*` means one or more. Mark unresolved cardinality at the affected end. For example, `Library "1" — "0..*" Copy` permits an empty library and assigns each copy to one library.
- A filled diamond on the whole marks composition. A part can belong to at most one composite at a time, and deleting the whole deletes its current parts. A part may be detached beforehand if the model permits it. A hollow diamond marks shared aggregation, whose detailed meaning depends on the model. Use a plain association when the requirements only establish a relationship.
- A solid line with a hollow triangle pointing to the parent represents generalization. A dashed line with a hollow triangle pointing to the interface represents interface realization. A dashed arrow from client to supplier represents a dependency. Use open arrows on association ends only where navigability is meaningful and known.

## Sequence

- A lifeline represents one participant and may be labeled `catalog:Catalog`. Read message occurrences down each lifeline. Use a solid filled arrowhead for a synchronous call, a solid open arrowhead for asynchronous sending, and a dashed open arrowhead for an explicit reply. An execution bar shows when a participant is carrying out behavior.
- Put mutually exclusive paths into `alt` operands with guards such as `[available]` and `[else]`. Use `opt` for one conditional block, `loop` for repetition, and `par` for operands that may execute concurrently. Draw a creation message to the new participant's head if its creation is significant to the scenario.

## Communication

- Arrange participants around the links they use. Label each message with a directional arrow and its sequence number. For example, `1: borrow()` from the member to the service may contain `1.1: findCopy()` from the service to the catalog. A later top-level message starts with `2`.
- When both interaction views cover the same scenario, check that they agree on message senders, receivers, order, and branch conditions. Keep complex branching in the sequence view if the numbered messages would become hard to follow.

## Activity

- Use rounded action boxes, a filled dot for the initial node, and arrows for flow. A control flow carries permission to proceed. An object flow carries data or objects, which can be shown as object nodes or action pins. Partitions show which role or system is responsible for an action.
- A decision diamond routes an incoming flow to a branch based on guards. Make branches mutually exclusive when the choice must be deterministic, and use `[else]` when a fallback is required. A merge diamond lets alternative flows continue without synchronizing them.
- A fork bar starts concurrent paths. A join bar normally waits for all incoming paths. Merge alternatives within a parallel branch before the join if only one alternative can arrive. A circled X ends the arriving flow. A bullseye ends the entire activity.

## State machine

- Choose one entity and give stable conditions names such as `Available` and `On loan`. Use arrows between states with labels of the form `event [guard] / effect`. A guard must hold for the transition to fire. The effect is behavior performed when the transition fires. For example, `borrowRequested [eligible] / recordLoan()` can move a copy from `Available` to `On loan`.
- Use a filled dot for an initial pseudostate and ordinarily leave its transition unlabeled. A completion transition has no explicit event and can occur when the source state completes. A bullseye means the enclosing region has finished. A stored status such as `Cancelled` can remain a regular state if the entity persists in that condition.

## Component

- Draw components as boxes with the `«component»` keyword or component icon. Show a provided interface as a small circle and a required interface as a socket. A square at the component boundary marks a port. An assembly connector wires required behavior to a provider. A delegation connector passes a boundary interaction to an internal part or port.
- If drawing dependencies explicitly, point the usage arrow from the consuming component to the interface or supplier it uses. An interface name identifies the service contract, such as `CatalogLookup`.

## Deployment

- Model a device or execution environment as a node, often drawn as a three-dimensional box. Put an `«artifact»` inside its target to show where a file, executable, or deployable package runs or resides. A `«manifest»` dependency points from the artifact to the model element it implements.
- A communication path links deployment targets. Label known protocols or channels when they matter. For example, `catalog.jar` can reside inside `Java runtime` on `Application host`, while a communication path connects that host to `Database host`. Use consistently named types for target design and underlined `instance:Type` labels when showing a specific running configuration.

## Sources for further detail

- [UML 2.5 overview](https://www.uml-diagrams.org/uml-25-diagrams.html) and the [OMG UML specification](https://www.omg.org/spec/UML/)
- [Use case notation](https://www.uml-diagrams.org/use-case-reference.html), [class notation](https://www.uml-diagrams.org/class-reference.html), and [composition](https://www.uml-diagrams.org/composition.html)
- [Sequence notation](https://www.uml-diagrams.org/sequence-diagrams-reference.html) and [communication notation](https://www.uml-diagrams.org/communication-diagrams-reference.html)
- [Activity controls](https://www.uml-diagrams.org/activity-diagrams-controls.html) and [state machine notation](https://www.uml-diagrams.org/state-machine-diagrams-reference.html)
- [Component notation](https://www.uml-diagrams.org/component-diagrams-reference.html) and [deployment notation](https://www.uml-diagrams.org/deployment-diagrams.html)
