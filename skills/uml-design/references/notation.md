# UML notation and source links

The [UML 2.5 diagram overview](https://www.uml-diagrams.org/uml-25-diagrams.html) describes what each view represents. For strict conformance or a specified version, check the corresponding [OMG UML specification](https://www.omg.org/spec/UML/). The checks below focus on semantic mistakes that can survive rendering.

| View | Checks |
| --- | --- |
| Use case | Put documented external roles outside the named subject boundary. Name use cases for observable goals. `«include»` points from the including case to behavior it requires. `«extend»` points from supplementary behavior to an independently meaningful base. Identify the base's extension point and any material condition when the extension is part of the model. An optional form field can stay in the base scenario unless modeling it as separate behavior helps the reader. |
| Class | Keep attributes, operations, and associations at the selected level of abstraction. Read the multiplicity at one end as the number of instances there for one instance at the opposite end. Where cardinality is unresolved, annotate the specific end and distinguish its omission from a contractual default. Put the filled composition diamond on the whole end only when there is composite ownership. Generalization points from the specialized classifier to the general one. |
| Sequence | Scope each interaction to a named scenario. Name or type the lifelines where known. Use `alt` for guarded alternatives, `opt` for a single conditional path, and `loop` for repetition. Show outcomes that affect the scenario and distinguish calls, asynchronous messages, and replies when the distinction matters. |
| Communication | Show participant links and the direction and order of each message. Use nested numbering such as `1.1` for a message sent within the execution of `1`. If paired with a sequence view, check sender, receiver, order, and branch assumptions against that scenario. |
| Activity | Use actions for work and bracketed guards for decision branches. Use merges for alternatives and fork/join bars for concurrent flows. Use partitions when responsibility matters. Distinguish a flow final, which ends a flow, from an activity final, which ends the activity. |
| State machine | Model the lifecycle of one identifiable entity. Name durable states and label transitions with `event [guard] / effect` as applicable. The initial pseudostate's outgoing transition has no trigger or guard. Add a final state only if it represents termination of that region. A stored status such as `Cancelled` may still be a normal state. |
| Component | Identify implementation units and their provided or required interfaces where supported by the design. A usage dependency points from the client to the supplier. Verify the direction from the stated responsibility or interface contract. |
| Deployment | Show deployment targets such as devices and execution environments, their communication paths, and the artifacts deployed to them. An artifact may manifest a component. Name protocols and environments only when known or explicitly proposed. |

For details on symbols and relationships, consult the relevant source.

- Use case relationships. [Use case notation](https://www.uml-diagrams.org/use-case-reference.html), [include](https://www.uml-diagrams.org/use-case-include.html), [extend](https://www.uml-diagrams.org/use-case-extend.html)
- Static structure. [Class diagrams](https://www.uml-diagrams.org/class-diagrams.html), [composition](https://www.uml-diagrams.org/composition.html)
- Interactions. [Sequence notation](https://www.uml-diagrams.org/sequence-diagrams-reference.html), [communication notation](https://www.uml-diagrams.org/communication-diagrams-reference.html)
- Workflows and lifecycles. [Activity controls](https://www.uml-diagrams.org/activity-diagrams-controls.html), [state machine notation](https://www.uml-diagrams.org/state-machine-diagrams-reference.html)
- Architecture. [UML 2.5 overview and component notation links](https://www.uml-diagrams.org/uml-25-diagrams.html), [deployment diagrams](https://www.uml-diagrams.org/deployment-diagrams.html)
- Rendering. [PlantUML quick start and diagram-specific syntax](https://plantuml.com/starting)
