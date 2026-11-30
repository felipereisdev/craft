# Adapter: Doop

Load `get_guide({ topic: "doop-instructions" })` before other Doop calls. Use the requested canvas ID from its `/c/<canvas_id>` link or resolve its name with `list_canvases`. Verify the canvas and page with `get_canvas` and keep the same `agent_name` on calls that accept it. Read applicable guides with `get_guidelines` and exact tokens with `get_tokens`.

| Skill verb | In Doop |
|---|---|
| Draw the main state | After state approval, use `create_frame` on the chosen page with the agreed screen size and empty `html`. Stream with `append_frame_html`, starting with `start: true` and finishing with `done: true`. Check the first major section with `get_frame_screenshot` before continuing. Build with canvas tokens and linked `<doop-use>` instances. |
| Draw whole-screen states | Read the main state with `get_frame`. Use its HTML as the starting point for new, same-size frames on the same page. Change only the markup and instance props needed for the state. Keep the main frame as its own state. |
| Draw local states | Use a separate frame for a state sheet. Render instances of the same component with the relevant props or CSS states. Keep dimensions stable where the state calls for it. |
| Name and place | Use `<number> · <screen> · <state>` and place the cover note, main frame, other states and sheets in sequence. Use `get_canvas` bounds and set `pageId`, `x` and `y` on creation. |
| Look at it | Inspect every frame with `get_frame_screenshot`. Use `inspect_frame` to verify layout stability, clipping and overflow. |
