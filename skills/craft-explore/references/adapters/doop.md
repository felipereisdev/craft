# Adapter: Doop

Load `get_guide({ topic: "doop-instructions" })` before other Doop calls. Use the requested canvas ID from its `/c/<canvas_id>` link or resolve its name with `list_canvases`. Verify the canvas and page with `get_canvas` and keep the same `agent_name` on calls that accept it. Read the applicable guides with `get_guidelines`. Reuse canvas tokens and linked components for the options.

| Skill verb | In Doop |
|---|---|
| Temporary area | Call `create_canvas_page` for `Exploration · <topic> (temporary)`. Keep its ID and the IDs of the frames created for this round. |
| Build the comparison | Use `create_frame` with the temporary `pageId` and set `x` and `y` to line up the legend, Current and options. For Current, read the original with `get_frame` and show its `image_url` at the original dimensions inside the canvas. If the render is unavailable, create Current from a copy of its HTML on the temporary page. Size the options to match Current and stream new designs with `append_frame_html`. Give each option the states its design changes. |
| Look at it | Inspect the comparison frames with `get_frame_screenshot` and use `inspect_frame` when checking exact geometry. Present the recommendation and wait for the pick before editing the production frames or shared system. |
| Apply and clean up | Apply the approved direction on the production page, preserving frame IDs, and check the changed frames with `get_frame_screenshot`. Refresh the temporary page with `get_canvas`. If it holds only this exploration, call `delete_frame` for the recorded frames. Re-read the full page list and use `set_canvas_pages` with the current ordered `expectedPages` and `pages` omitting only the empty temporary page. If another person added work there, preserve it and report what remains. |
