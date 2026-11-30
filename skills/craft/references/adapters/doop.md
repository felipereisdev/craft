# Adapter: Doop

Load `get_guide({ topic: "doop-instructions" })` before other Doop calls. Use the requested canvas ID from its `/c/<canvas_id>` link or resolve its name with `list_canvases`. Verify the canvas and page with `get_canvas` and keep the same `agent_name` on calls that accept it. Read the applicable canvas guides with `get_guidelines` before drawing. During design work, keep `set_status` current and clear it when done. Address canvas feedback within the confirmed scope and keep Craft's approval stops.

| Skill verb | In Doop |
|---|---|
| Read the system and related screens | Read the inventory from `get_canvas`, exact token values and themes from `get_tokens`, and related frame HTML and instance props from `get_frame`. For exact bounds and computed styles, use `inspect_frame`. |
| Make the screen | Use `create_frame` with the verified `canvas_id` and `pageId`, the agreed name and size, and empty `html`. Leave space alongside its states. Stream the document in sections with `append_frame_html`, setting `start: true` on the first chunk and `done: true` on the last. Review the first major section before continuing. |
| Use the system | Reference canvas tokens as `var(--name)` and use `<doop-use component="Name" …></doop-use>` for linked components. Establish missing foundations and reusable pieces through the Craft system or sync workflow before the first screen. Use `data-doop-theme` for a canvas theme. |
| Change an existing screen | Use `edit_frame_html` for a targeted change or `update_frame` for position or size. Preserve existing `data-doop-*` attributes and linked instance IDs. |
| Look at it | Inspect the image from `get_frame_screenshot` after creating a frame or making a significant change. Re-render after fixes. Keep new frames in draft for the person's sign-off. |
