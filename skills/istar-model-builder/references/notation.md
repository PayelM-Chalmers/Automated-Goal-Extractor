# iStar 2.0 visual notation

Source: Dalpiaz, Franch, and Horkoff, *iStar 2.0 Language Guide*, version 3, sections 2–7 and figures 2–13, `/Users/payelm/iStarLanguageGuide.pdf`. Use the guide's figures when the notation is ambiguous. The guide notes that a detailed study of precise visual representation was left to future work; do not claim pixel-level standardization.

## Actors and elements

- Actor: circle with name. Agent: actor circle with a straight line in the top part. Role: actor circle with a curved line in the lower part. A generic actor has neither subtype mark.
- Actor boundary: a graphical container associated with an actor, holding the actor's internal intentional elements and their internal links. Keep an actor's elements inside its boundary, and place dependums outside actor boundaries.
- Goal: oval. Quality: curved cloud-like shape. Task: hexagon. Resource: rectangle. Include readable labels.

## Relationships

- Actor associations: labeled arrows from source to target, using `is-a` for specialization to superclass and `participates-in` toward the participated actor.
- Dependencies: from the depender actor or its internal depender element, through a distinct dependum outside actor boundaries, to the dependee actor or its internal dependee element. The D marker indicates direction like an arrowhead. Preserve distinct dependency paths and optional endpoints. A dependency has two different actors even if one or both internal elements are omitted.
- Refinement: links run from goal/task children to the goal/task parent. AND uses T-shaped arrowheads and has at least two children; inclusive OR uses solid arrowheads and has one or more children. Make membership in each grouped n-ary refinement unambiguous, including when multiple links meet the same parent.
- NeededBy: a link from a resource to a task with a circle arrowhead at the task.
- Contribution: a solid arrow from an intentional element to a quality, labeled make, help, hurt or break.
- Qualification: a dotted line between a quality and its subject goal, task or resource; the relationship semantically runs from the quality to its subject.

## Views

SR shows actor boundaries and internal intentional elements together with dependencies and actor associations. SD shows actors, actor associations and dependencies without internal detail. Hybrid opens selected actor boundaries and can hide actor associations. A diagram is a view of model data; hiding a detail does not mean the detail is absent from the model. Clearly indicate any simplification or inferred item.
