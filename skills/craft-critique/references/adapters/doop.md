# Adapter: Doop

Load `get_guide({ topic: "doop-instructions" })` before other Doop calls. Use the requested canvas ID from its `/c/<canvas_id>` link or resolve its name with `list_canvases`. Verify the canvas and page with `get_canvas` and keep the same `agent_name` on calls that accept it. Read the applicable canvas guides with `get_guidelines`.

| Skill verb | In Doop |
|---|---|
| Read the system and exact values | Use `get_tokens` for values and themes, `get_frame` for HTML, instance props and theme markup, and `inspect_frame` for computed styles, bounds and suspected clipping or overlaps. Confirm geometry findings against the rendered image. |
| Look at it | Use `get_frame_screenshot` for each relevant frame at its current width, including any existing mobile version. In review mode, leave the live frames as they are. When an alternate width cannot be rendered within scope, report it as unchecked. |
| Refine or self-check | Use targeted `edit_frame_html` changes, preserving `data-doop-*` attributes and linked instance IDs. Use `update_frame` if the findings call for a size correction. Route shared main or token changes through `craft-system`, then repeat `get_frame_screenshot` and the relevant exact-value checks. |
