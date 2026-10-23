---
name: diagram-buddy
description: Use when the user asks to diagram, visualize, map out or sketch code, a system, a flow, a schema or an idea (flowchart, architecture, sequence, ER, class, state, network diagram), or mentions Diagram Buddy or draw.io. Builds the diagram with the draw.io MCP tools.
---

# Diagram Buddy

Turn what the user describes, or what is in the codebase, into a draw.io diagram using the `drawio` MCP server bundled with this plugin.

## Workflow

1. **Understand the subject.** If the diagram is about code, read the relevant files first. Diagram what the code actually does, not what its names suggest. Skip this step when the user describes the subject themselves.
2. **Pick the diagram type** that answers the user's question: flowchart for control flow, sequence for interactions over time, ER for data models, architecture/component for system structure, state for lifecycles.
3. **Pick the tool.**
   - `open_drawio_mermaid`: default for flowchart, sequence, class, state, ER, gantt and similar standard types. Pass `postLayout: "elk"` for flowcharts.
   - `open_drawio_xml`: when the user needs custom styling, cloud or vendor shapes, containers/swimlanes, or precise positioning. Pass `postLayout: "elk"` and `routing: "libavoid"` so you don't have to compute coordinates or route edges by hand.
   - `open_drawio_csv`: when the source is tabular (org charts, lists of nodes with a parent column).
   - `search_shapes`: call first when the diagram needs AWS, Azure, GCP, Kubernetes or other vendor icons, to get real shape names.
4. **Keep it readable.** Aim for 5-15 nodes. If the subject is larger, split it into several diagrams or show one level of detail and offer to zoom in. Label every edge that carries meaning.
5. **Check for overlaps before opening.** See "Avoiding overlaps" below. Do this pass every time you hand-place coordinates (`open_drawio_xml` without `postLayout: "elk"`) — it is the default failure mode for architecture/container diagrams.
6. **Open it and summarize.** After the tool opens the editor, say in one or two sentences what the diagram shows and any simplification you made.

## Avoiding overlaps

Overlapping boxes, crossed edges, and clipped or colliding text make a diagram unreadable, and hand-placed architecture diagrams (containers, swimlanes, vendor icons) are the case most likely to produce them since there's no auto-layout pass. Before opening:

- **Give every node its own lane.** Lay out multi-step flows (pipeline stages, request/response paths) in a single row or column with generous, consistent spacing (60px+ gaps) rather than scattering boxes across a grid and hoping edges find a clean path around them.
- **Never hand-add `<Array as="points">` waypoints when `routing: "libavoid"` is set.** Libavoid computes its own routing around obstacles; a manually-guessed waypoint (especially one that doesn't actually sit between the source and target) forces an ugly or wrong path that the router can't fix. Set correct `exitX`/`exitY`/`entryX`/`entryY` (the side of the box actually facing the other node) and let the router draw the line.
- **Group calls to the same downstream target instead of fanning long edges across the whole canvas.** If three nodes each call the same external service, place that service adjacent to them (e.g., directly below their shared row) so each edge is a short, single-bend hop — not a line that has to travel past or through unrelated nodes.
- **Give containers padding around their children**, and give text labels room to breathe (don't let a label's bounding box butt up against a neighboring box or edge).
- **Re-scope before you fight the layout.** If honoring the spacing rules above pushes a single diagram past ~20 nodes or forces long cross-canvas edges no matter how you arrange it, that's a signal to split into multiple diagrams (per step 4) rather than cram everything in and hope routing saves it.
- **Self-check pass, every time:** before calling the tool, mentally trace each node's bounding box against every other node placed in the same x or y range, and each edge's likely path against every box it isn't connecting. Fix anything that collides. This check is mandatory for architecture/container diagrams with 10+ nodes.

## Saving to a file

The MCP tools open the editor but do not write files. If the user wants a `.drawio` file in their project, write the same XML to a file and mention the path. For multi-page files, `list_pages`, `get_page` and `set_page` read and edit pages of an existing local `.drawio` file.

## Notes

- Ask before guessing when the subject is ambiguous (for example "diagram the app" in a large repo): ask what the diagram should answer.
- Do not invent components. If something is unclear from the code, leave it out or mark it as an assumption.
- Use `lightbox: true` only if the user wants a read-only view.
