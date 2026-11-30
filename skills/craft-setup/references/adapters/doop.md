# Adapter: Doop

Load `get_guide({ topic: "doop-instructions" })` before other Doop calls. Use the requested canvas ID from its `/c/<canvas_id>` link or resolve its name with `list_canvases`. Verify the canvas and page with `get_canvas` and keep the same `agent_name` on calls that accept it. Read the applicable canvas guides with `get_guidelines`.

| Skill verb | In Doop |
|---|---|
| Read what exists | Inspect the canvas pages, tokens, components, fonts and pinned references. Read token values with `get_tokens`, pinned references with `get_reference` and relevant examples with `get_frame`. Bring any open brand decisions into the interview. |
| Record the brief | Write `DESIGN.md` in the project. After approval, hand foundations to `craft-system` or offer `craft-sync` when the system already lives in code. |
| Optional references board | Use a `References` page, creating it with `create_canvas_page` if needed. After foundations are available, add reference frames with `create_frame` and the page's `pageId`. Use approved reference images and add their links and Take and Avoid notes. For an image file use `upload_asset` when it is appropriate to host it, or keep the link and notes. For an editable webpage reference, use `import_webpage`, then move the returned frame with `update_frame` and the References `pageId`. |
| Look at it | Inspect every reference frame with `get_frame_screenshot`. |
