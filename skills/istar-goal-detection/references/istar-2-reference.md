# iStar 2.0 reference for extraction

Based on Dalpiaz, Franch, and Horkoff, *iStar 2.0 Language Guide*, version 3 (17 June 2016), sections 2–8, `/Users/payelm/iStarLanguageGuide.pdf`. The guide focuses on constructs and relationships; it does not prescribe a complete extraction methodology or mandatory naming conventions.

## Actors (sections 2–3)

An actor is an active, autonomous entity pursuing goals through its know-how and collaboration. An actor can be a person, organization, technical system, or combination. Use a generic actor if its subtype is unknown or irrelevant. A **role** is an abstract characterization of behavior in a specialized context; an **agent** is a concrete actor, such as a person or organization. Agent here is an iStar concept, not necessarily an AI agent. An actor boundary contains that actor's intentional elements and their relationships.

Actor association links are binary and directed:
- **is-a**: specialized actor → general actor. Valid only between two roles or two generic actors; agents cannot be specialized via is-a.
- **participates-in**: source → participating target. It covers associations other than specialization, including an agent playing a role and often a same-type actor being part of another actor.

## Intentional elements (section 4)

An internal intentional element represents something its owning actor wants. A **goal** is a desired state of affairs with clear-cut achievement criteria. A **quality** is an attribute for which an actor wants a level of achievement; its desired level can be precise or vague. A quality can help evaluate alternatives. A **task** is an action the actor wants executed, usually to achieve a goal. A **resource** is a physical or informational entity needed to perform a task. Do not equate quality with an exclusively vague softgoal or goal with all functional requirements.

## Dependencies (section 5)

A dependency has a **depender** actor, a **dependee** actor, a separate **dependum** intentional element, and optionally a **dependerElmt** inside the depender's boundary (why the dependency exists) and a **dependeeElmt** inside the dependee's boundary (how the dependee intends to provide it). Direction: depender → dependum → dependee. Endpoints can independently be omitted when unknown or hidden in a view.

Dependum semantics: goal = achieve the state with freedom to choose how; quality = sufficiently satisfy it with freedom to choose how; task = execute the prescribed action; resource = make it available. Even identically named dependerElmt, dependum, and dependeeElmt are distinct elements. Each dependency has its own dependum; do not share one dependum element across dependencies. A depender and dependee must be different actors. An internal endpoint must belong to its respective actor. A dependerElmt cannot be refined or contributed to, because its actor depends on another for it.

## Intentional-element links (section 6)

All endpoints of these links belong to the same actor. Directions below are semantic, including when a visual notation is undirected.

- **Refinement:** child goal or task → parent goal or task. It is a grouped, n-ary relationship, not unrelated pairwise links. AND means all children fulfill the parent and requires at least two children; inclusive OR means at least one child fulfills the parent and permits a single child. A parent has at most one refinement group, of one operator. Do not presume alternatives are exclusive.
- **NeededBy:** resource → task; the resource is needed to execute the task. It does not specify whether it is consumed, read, modified, or created.
- **Contribution:** any intentional element → quality; distinguish **make** (sufficient positive evidence), **help** (weak positive), **hurt** (weak negative), and **break** (sufficient negative evidence). A quality cannot contribute to itself. Infer a strength only when supported.
- **Qualification:** quality → its subject, a goal, task, or resource. It expresses a desired quality of the subject's achievement, execution, or provision; a quality can stand alone. The same intentional element and quality cannot be connected by both qualification and contribution.

## Integrity checks (section 8)

Check that is-a and participates-in have no cycles, and that a pair of actors has at most one actor association link. Check is-a endpoint types, different depender and dependee, dependency endpoint ownership, a distinct dependum per dependency, and the restriction on refining or contributing to a dependerElmt. Check refinement cardinalities, a single refinement group per parent, no refinement cycles, valid source and target types, and same-actor ownership for intentional-element links. Check the contribution/qualification mutual exclusion and no self-contribution by a quality. Flag incomplete information separately from violations; absence of a fact is not proof of an invalid model.

## Views (section 7)

A Strategic Rationale (SR) view shows actors, associations, dependencies, and actors' internal details. A Strategic Dependency (SD) view shows actors, actor associations, and dependencies without internal detail. A hybrid opens selected actor boundaries and may hide actor links. Select a view only when requested or useful; a view omitting detail does not imply that detail is absent from the underlying model.
