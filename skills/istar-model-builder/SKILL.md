---
name: istar-model-builder
description: Build editable iStar 2.0 diagrams from Goal Detector workbooks or equivalent structured project evidence, using the iStar metamodel and notation.
---

# Build an iStar 2.0 diagram

Turn a supplied Goal Detector Excel workbook, or other explicitly supplied structured iStar model data, into an editable diagrams.net (`.drawio`) diagram. Read [notation guidance](references/notation.md) and consult [the metamodel](references/istar-2-metamodel.yaml) and [language reference](references/istar-2-reference.md) for types, relationship direction, cardinalities and integrity constraints. Their source is the user's iStar 2.0 Language Guide at `/Users/payelm/iStarLanguageGuide.pdf`; refer to its figures when a notation detail is unclear.

## Interpret and validate input

Read all relevant workbook sheets and preserve stable IDs, owners, relationship endpoints, dependency arguments, refinement group IDs and operators, contribution strengths, evidence and uncertainty. Use the available spreadsheet reading workflow. Resolve IDs rather than matching labels: separate records with the same label remain distinct. A dependum is a separate element outside actor boundaries. If there are multiple projects or views, honor the requested scope; otherwise default to an SR view of the available model. Use SD or hybrid views when requested or useful for legibility, and label the selected view.

Check the extracted model against the metamodel and the guide's integrity constraints, including endpoint types and ownership, actor links, dependency roles, refinement groups and cycles. Incomplete source evidence is not necessarily a model violation. Never silently invent, merge, delete or repair uncertain entities or relationships to make a valid-looking diagram. If a missing or contradictory fact prevents an unambiguous valid diagram, retain the source data and flag the issue; ask a focused question when needed. Where useful, represent tentative items distinctly and explain the notation. Report unresolved inconsistencies and coverage limitations alongside the deliverable.

## Create and deliver

Produce a valid, uncompressed `.drawio` XML file containing individual editable diagrams.net shapes, text, actor boundaries, and connected edges, with meaningful stable cell IDs mapped to model records. Do not use a flattened image as the diagram. Respect the guide's iStar 2.0 notation and the direction and grouping of links; see the notation reference. Keep separate same-name nodes distinct. Show evidence, uncertainty or identifiers in object metadata, labels or a companion mapping when useful without cluttering the diagram. Use a clear layout, avoid crossing links where practical, and keep text legible.

Also export a viewable SVG or PDF, defaulting to SVG if a suitable renderer is available. Use an actual diagrams.net-compatible rendering or another verified method that faithfully matches the editable diagram; do not silently substitute a misleading preview. If no reliable export method is available, deliver the editable `.drawio` and explain the limitation. Prefer both SVG and PDF only when requested.

Validate that the XML parses, node and edge references resolve, each model relationship uses the intended endpoints and direction, and AND/OR groups, dependency participants and separate dependums remain intact. If rendering is available, inspect the rendered diagram for legibility, clipping and overlapping connections. Report any validation or rendering that could not be performed. Save final user-facing files to the requested destination or the current session's designated output directory.
