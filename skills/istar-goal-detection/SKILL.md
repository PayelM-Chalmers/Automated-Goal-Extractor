---
name: istar-goal-detection
description: Extract iStar 2.0 actors, intentional elements, dependencies, and relationships from multi-agent AI projects and present them in an Excel workbook.
---

# iStar 2.0 extraction for multi-agent AI projects

Analyze the supplied multi-agent AI project, which may use LLMs or AI agents to perform different tasks, and produce an Excel workbook of the iStar entities and relationships supported by the project evidence. Read [the language reference](references/istar-2-reference.md) before classifying elements and relationships. It is based on the iStar 2.0 Language Guide at `/Users/payelm/iStarLanguageGuide.pdf`.

## Examine the project

Establish the project scope from the user's request. Examine relevant available documentation, requirements, agent configurations, prompts, orchestration code, tool definitions, and other project files. Follow references to understand actual agent responsibilities, task flows, collaboration, inputs and outputs. Identify evidence by file path and line, section or other precise locator. Distinguish documented intent from implemented behavior and note conflicts or missing material. Do not claim exhaustive coverage of inaccessible or unexamined material.

Identify all supported actors, actor associations, goals, qualities, tasks, resources, dependencies and intentional-element links in the examined scope. Consider humans, organizations, software systems and AI agents when evidence supports them. An AI agent may be an iStar actor when it is represented as an active autonomous participant; do not automatically classify every model, prompt, tool, or API call as an actor. Classify a model or other artifact according to its supported role in the project; distinguish iStar's concrete agent and abstract role from everyday AI-agent terminology.

### Identify actors and their goals

In the iStar 2.0 guide (section 2), an actor is an active, autonomous entity that aims to achieve its goals by exercising its know-how, in collaboration with other actors. Actors may be people, organizations, technical systems, or combinations. A **role** is an abstract characterization of behavior in a specialized context; an **agent** is a concrete actor with a physical manifestation. Use a generic actor when the subtype is unknown or not relevant. The iStar term agent is not synonymous with an AI agent.

Examine the scenario, documentation, instructions, configurations, and code for distinct participants that have responsibilities, pursue desired outcomes, exercise agency, or collaborate or depend on others. Use their context and evidence together to judge whether they are actors; a software component, LLM, tool, or file is not automatically an actor because it is named or used. Consider human, organizational, and technical participants where supported. Identify whether each candidate is an abstract role, concrete agent, or generic actor without inventing subtype details. Distinguish documented or configured participants from participants instantiated in the observed workflow, and note uncertainty, inferences, and source references. Do not invent actors or relationships.

### Extract all four intentional-element types

Conduct an explicit pass for each of the four types in section 4 of the guide: **goal** (desired state with clear-cut achievement criteria), **task** (desired action), **quality** (attribute for which a level of achievement is desired, whether precise or vague), and **resource** (physical or informational entity required to perform a task). Examine requirements, prompts, documentation, tests, and implementation for relevant evidence of each. Report supported items of every type; a project need not contain evidence for all four.

For each identified actor, examine the scenario for **all supported goals** it wants to achieve. An actor can have zero, one, or multiple goals: do not stop after the first goal or force one when evidence is absent. A goal is a desired state of affairs with clear-cut criteria of achievement, not merely an action. Record each distinct supported goal as a separate row in that actor’s containment table with its own ID, evidence, and the same owner actor ID as appropriate; preserve the distinction between explicit and inferred goals. Do not merge distinct goals simply because they share an actor, and do not assign an actor ownership without evidence.

For qualities, look for desired attributes such as accuracy, correctness, reliability, safety, speed, efficiency, privacy, or cost, including measurable thresholds and qualitative expectations. These are examples of possible qualities, not presumed requirements: a passing test, model capability, operational metric, or adjective alone does not establish a desired quality. Capture the quality, its desired level if specified, its owning actor when supported, and its subject where supported. A quality may be standalone. Do not reclassify qualities as goals merely because their targets are measurable. Identify supported qualification links from a quality to its subject goal, task, or resource, and contribution links to qualities with make/help/hurt/break only when the relationship and its strength are supported; do not infer links solely from proximity.

Review resources separately, including relevant data, instructions, models, files, or tools only when evidence supports their role as physical or informational entities required for a task. Record evidence and explicit versus inferred status for each candidate, including uncertain classifications and ownership. Do not fabricate a quality, resource, actor, or relationship to fill a category.

Apply the guide's definitions, direction, and integrity rules. Do not treat an action as a goal without evidence of a desired outcome. Attach intentional elements to their owning actor where supported. A dependum is distinct from any internal element even if their names match. Do not invent missing elements or links to complete a model. Distinguish explicit evidence from inference, record uncertainty and unknown endpoints, and ask focused questions only when needed to proceed.

## Excel deliverable

Create a real `.xlsx` workbook using the available spreadsheet creation workflow, unless the user asks for a different format. Use the tables and column names below in the order specified. Add columns after the requested columns where needed to retain evidence, identifiers, inference and modeling information.

### Actors sheet

List all supported actors in a filterable table with at least:

| ID | System Components | i Star Element | File Source |
| --- | --- | --- | --- |

Use a unique actor ID; `System Components` is the identified actor name or component; `i Star Element` is its iStar actor type (generic actor, role, agent, or uncertain). `File Source` contains a source path and line number or range for traceability; use a precise page or section locator when line numbers are unavailable. Include additional columns for evidence summary, explicit/inferred status, and uncertainty or active/configured-only status as relevant.

### Actor containment and links

For each actor, create an actor-specific worksheet clearly labeled with its actor ID and name. Include the following two distinct tables on the sheet; keep each actor separate. If an actor has no supported internal elements or links, show the headers and state that no supported items were found, rather than inventing them.

**Containment:** list each intentional element that belongs to the actor, with at least:

| SR.No | Intentional Element | Data | File Source |
| --- | --- | --- | --- |

`SR.No` is the row number; `Intentional Element` is the type (goal, task, quality, resource, or uncertain); `Data` is the element name or description; `File Source` gives evidence path and line number or another precise locator. Add a globally unique Element ID column, status and uncertainty/notes columns. Repeat a row for each distinct supported element, including multiple goals for the same actor when appropriate. Keep uncertain ownership or non-internal dependums out of actor containment; record unresolved ownership in the Review section.

**Links within this actor:** list supported links between its contained intentional elements, with at least:

| Source element | Source type | Link | Target element | Target type |
| --- | --- | --- | --- | --- |

Use the guide’s direction and valid endpoint types. Add stable source and target Element ID columns, link ID, evidence locator with line numbers when available, explicit/inferred status, and notes. For refinement add shared group ID and AND or inclusive OR operator; for contributions record make/help/hurt/break only when supported. Distinguish same-named elements by ID. Qualification, contribution, refinement and needed-by links relate elements within the same actor, not social dependencies.

### Actor associations

If supported, provide a separate system-level `Actor Links` sheet containing each is-a or participates-in relationship, source and target actor IDs and names, source evidence, explicit/inferred status, and notes. These links between actors are distinct from the internal links in each actor’s containment. Do not invent associations.

### System dependencies sheet

List dependencies across the overall system, with at least:

| ID | Depender Actor | Dependum | DependumType | Dependee Actor |
| --- | --- | --- | --- | --- |

Give every dependency a unique ID and a distinct dependum with its own stable ID even if names repeat. `DependumType` is goal, task, quality or resource. Add depender actor ID, dependee actor ID, dependum ID, optional depender and dependee internal element IDs when supported, evidence locator with line numbers where available, explicit/inferred status, and uncertainty/notes. A dependum is outside actor boundaries and must not be assigned an actor owner. Preserve unknown endpoints as blank or explicitly unknown; never invent them.

### Review and handoff

Include a Review sheet or compact note for unresolved ownership, classifications, integrity violations, source conflicts and coverage limitations. Record the outcome of checking each of goal, task, quality, and resource (found, or no supported item identified in inspected material). Absence of evidence is not proof of absence. Ensure all relevant workbook content can be read by Model Builder: preserve unique IDs, actor ownership, evidence, uncertainty, complete relationships and dependency arguments; never rely on labels alone. Use worksheet names that are valid for Excel, unique, and map clearly to actor IDs. Make headers readable and apply filtering and frozen headers where practical.

Check records against the reference’s endpoint types, ownership, direction, dependency, refinement, and cycle rules. Validate IDs, references and workbook readability. Report the workbook location and material limitations; do not claim completeness beyond inspected evidence.
