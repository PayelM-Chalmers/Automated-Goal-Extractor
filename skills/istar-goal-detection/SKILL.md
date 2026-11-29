---
name: istar-goal-detection
description: Extract iStar 2.0 actors, intentional elements, dependencies, and relationships from multi-agent AI projects and present them in an Excel workbook.
---

# iStar 2.0 extraction for multi-agent AI projects

Analyze the supplied multi-agent AI project, which may use LLMs or AI agents to perform different tasks, and produce an Excel workbook of the iStar entities and relationships supported by the project evidence. Read [the language reference](references/istar-2-reference.md) before classifying elements and relationships. It is based on the iStar 2.0 Language Guide at `/Users/payelm/iStarLanguageGuide.pdf`.

## Examine the project

Establish the project scope from the user's request. Examine relevant available documentation, requirements, agent configurations, prompts, orchestration code, tool definitions, and other project files. Follow references to understand actual agent responsibilities, task flows, collaboration, inputs and outputs. Identify evidence by file path and line, section or other precise locator. Distinguish documented intent from implemented behavior and note conflicts or missing material. Do not claim exhaustive coverage of inaccessible or unexamined material.

Identify all supported actors, actor associations, goals, qualities, tasks, resources, dependencies and intentional-element links in the examined scope. Consider humans, organizations, software systems and AI agents when evidence supports them. An AI agent may be an iStar actor when it is represented as an active autonomous participant; do not automatically classify every model, prompt, tool, or API call as an actor. Classify a model or other artifact according to its supported role in the project; distinguish iStar's concrete agent and abstract role from everyday AI-agent terminology.

### Extract all four intentional-element types

Conduct an explicit pass for each of the four types in section 4 of the guide: **goal** (desired state with clear-cut achievement criteria), **task** (desired action), **quality** (attribute for which a level of achievement is desired, whether precise or vague), and **resource** (physical or informational entity required to perform a task). Examine requirements, prompts, documentation, tests, and implementation for relevant evidence of each. Report supported items of every type; a project need not contain evidence for all four.

For qualities, look for desired attributes such as accuracy, correctness, reliability, safety, speed, efficiency, privacy, or cost, including measurable thresholds and qualitative expectations. These are examples of possible qualities, not presumed requirements: a passing test, model capability, operational metric, or adjective alone does not establish a desired quality. Capture the quality, its desired level if specified, its owning actor when supported, and its subject where supported. A quality may be standalone. Do not reclassify qualities as goals merely because their targets are measurable. Identify supported qualification links from a quality to its subject goal, task, or resource, and contribution links to qualities with make/help/hurt/break only when the relationship and its strength are supported; do not infer links solely from proximity.

Review resources separately, including relevant data, instructions, models, files, or tools only when evidence supports their role as physical or informational entities required for a task. Record evidence and explicit versus inferred status for each candidate, including uncertain classifications and ownership. Do not fabricate a quality, resource, actor, or relationship to fill a category.

Apply the guide's definitions, direction, and integrity rules. Do not treat an action as a goal without evidence of a desired outcome. Attach intentional elements to their owning actor where supported. A dependum is distinct from any internal element even if their names match. Do not invent missing elements or links to complete a model. Distinguish explicit evidence from inference, record uncertainty and unknown endpoints, and ask focused questions only when needed to proceed.

## Excel deliverable

Create a real `.xlsx` workbook using the available spreadsheet creation workflow, unless the user asks for a different format. Default to these filterable tables, using separate sheets where useful:

- **Actors:** ID, name, iStar type (generic actor, role, agent, or uncertain), description or responsibility, evidence locator, evidence excerpt or summary, status (explicit or inferred), and uncertainty/notes.
- **Elements:** ID, name, iStar type (goal, quality, task, resource, or uncertain), owner actor ID if known, description, evidence locator, evidence excerpt or summary, status, and uncertainty/notes. Include each dependency's separate dependum as an element and label it as such; do not give it an actor owner.
- **Relationships:** ID, type, source ID, target ID, refinement group ID and operator when applicable, contribution strength when applicable, evidence locator, evidence excerpt or summary, status, and uncertainty/notes. Include actor associations and intentional-element links with the guide's direction. Give children in the same n-ary refinement a shared group ID so AND/OR semantics and cardinalities remain unambiguous.
- **Dependencies:** ID, depender actor ID, depender element ID if known, distinct dependum element ID and type, dependee actor ID, dependee element ID if known, evidence locator, evidence excerpt or summary, status, and uncertainty/notes. Preserve unknown endpoints as blank or explicitly unknown, without inventing them.
- **Review:** concise, actionable integrity violations, unresolved classification or ownership questions, conflicting sources, and limitations in coverage, linked to relevant IDs and evidence. Omit this sheet if there are no review items.

Use stable unique IDs and consistently resolve references across tables. Include every supported record, including inferred candidates labeled as such. Capture evidence separately for entities and relationships, preserve distinct elements with identical labels, and distinguish missing values from confirmed absence. Make column headers readable, enable filtering and freeze headers where practical. Cite sources precisely in the rows and provide source/version context when available. Do not invent confidence scores, findings or completed model details.

In the Review sheet or a compact workbook note, record the outcome of the explicit pass for each of goal, task, quality, and resource (found, or no supported item identified in the inspected material). If none is found, describe any relevant coverage limitation; absence of evidence is not proof of absence. Preserve individual source references and explicit/inferred status for all supported elements.

Check the resulting records against the reference's endpoint types, ownership, direction, dependency, refinement, and cycle rules. Validate IDs and workbook readability. Report the workbook location and any material limitations; do not claim completeness beyond the inspected project evidence.
