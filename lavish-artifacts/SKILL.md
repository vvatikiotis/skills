---
name: lavish-artifacts
description: "Trigger this if the user says 'lavish', or asks for a Lavish review. Needs the separate skill 'lavish'."
---

# Lavish artifacts

Read `~/.agents/skills/lavish/SKILL.md`. Use that skill and the current CLI guidance it specifies for command syntax, playbooks, input submission, and session management. Use this skill for content preparation, appearance, and source-file updates. `THEME-SPEC.md` controls the palette and semantic color roles, including when CLI design guidance suggests other colors.

## Choose the task

- **Create:** read the source and build the artifact. Store new HTML under `~/.lavish-axi/artifacts/` unless the user specifies another location; expand `~` before writing. Apply the source-conversion and appearance rules below, then open it using the current CLI workflow.
- **Modify:** inspect and update the existing artifact in place. Read any source affected by the change. Apply the relevant source-conversion and appearance rules, then follow the current CLI workflow for the existing session.
- **Apply feedback:** identify the artifact and any original source files targeted by the feedback. Apply and verify the requested changes as described under Feedback and source updates. Create another artifact only if requested.

## Source conversion

Read an entire Markdown source before converting it. For agent-produced content, preserve the response's structure, claims, and meaning. Make editorial changes only when requested by the user or through review feedback.

Use an available Markdown renderer when practical. Preserve headings, lists, tables, links, code, emphasis, block quotes, metadata, and source links. Show metadata in a source note or panel. If the renderer cannot preserve a construct, including YAML front matter, wiki-style links, or code fences, show the original construct as source text and explain the limitation. Escape source text safely before inserting it into HTML.

## Appearance and diagrams

Before creating or modifying an artifact, read `THEME-SPEC.md` and apply its palette and semantic color roles. Preserve accessible contrast and report material approximations. Use body text of at least 15px and prefer an effective font size of at least 15px in diagrams. Use native HTML controls for input where possible.

Use the available page width: set `max-width: none` on the page and main wrappers, remove framework container limits and fixed widths that constrain the overall layout, and keep modest responsive horizontal padding. Prevent page-level horizontal scrolling; contain oversized tables, code blocks, and diagrams within their own scrolling or pan/zoom regions.

Use an explicit dark background from `THEME-SPEC.md` for every diagram or
schematic, including embedded whiteboards. Apply it to the rendered diagram
surface, not only the surrounding page. Preserve that background in live view
and in saved or exported artifacts so reopening them does not depend on the
editor's theme or surrounding page styles.

Place each diagram or schematic in a full-width viewport with a visible drag
handle that adjusts the viewport height. Size the rendering surface to its
parent and fit the complete diagram within the available viewport on initial
display, preserving its aspect ratio without clipping or distortion. When the
parent resizes, resize the rendering surface and refit static diagrams to the
available viewport. For interactive whiteboards, provide a fit-to-view control
and preserve user-selected pan/zoom during resizing. Resizing must preserve
content, node positions, connections, and saved whiteboard edits. Keep zoomed or
oversized content reachable through scrolling or pan/zoom.

## Feedback and source updates

For artifacts intended for editing, identify the source being reviewed and
explain how to request changes. Apply feedback intended to change a source file
to the original file, not only to the HTML. Preserve unrelated source
formatting. Verify source changes in the original file before reporting them
complete.

If the user ends or disconnects the Lavish session, ask before reopening it.

## Verification and completion

For the work performed, verify that:

- Converted content retains the source's structure, metadata, and links;
  unsupported constructs remain visible as source text with an explanation.
- The artifact uses the theme's palette and semantic color roles, and its
  typography follows the requirements above.
- The page has no horizontal overflow at the tested viewport widths, and
  oversized content remains reachable within its containers.
- Diagrams and schematics retain their dark backgrounds in live view and when
  saved or exported artifacts are reopened.
- Each diagram initially fits its parent without clipping or distortion. Static
  diagrams refit when the parent resizes, and interactive fit-to-view controls
  work.
- Dragging each diagram's handle changes the actual viewport height while
  preserving content, node positions, connections, saved whiteboard edits, and
  user-selected pan/zoom.
- Every feedback item intended as a source modification is reflected in the
  original source file.

Report the artifact and source paths where applicable, theme source, changes
applied, and checks performed. Identify material approximations, conversion
limitations, and checks you could not perform. Distinguish verified behavior
from unverified interactions.
