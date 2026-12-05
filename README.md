# UML Design skill

Design or review UML from requirements, source code, reports, or an existing model. Use the [diagram style guide](skills/uml-design/references/diagram-style.md) for the default layout, palette, labels, and report figures. Implement a use case from UML in an existing codebase using the [UML-to-code workflow](skills/uml-design/references/uml-to-code.md). The skill covers use case, class, sequence, communication, activity, state machine, component, and deployment diagrams. It uses editable PlantUML by default when the request and project leave the format open.

## Use in Codex

Install from GitHub with the skills CLI.

    npx skills add fish30008/uml-design --skill uml-design

Install the skill through your agent's skill installer, or place the `skills/uml-design` folder in a Codex skill discovery directory such as your project's `.agents/skills` folder. Invoke it with `$uml-design`.

Example prompt

> $uml-design Read the booking requirements. Draft a use case diagram and a sequence diagram for a successful booking and a rejected request. Flag any rules the requirements leave open.

The skill includes a [notation reference](skills/uml-design/references/notation.md) and [report guidance](skills/uml-design/references/report-and-model-examples.md).
