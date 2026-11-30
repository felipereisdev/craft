# Adapter: Doop

Load `get_guide({ topic: "doop-instructions" })` before other Doop calls. Use the requested canvas ID from its `/c/<canvas_id>` link or resolve its name with `list_canvases`. Verify the canvas and page with `get_canvas` and keep the same `agent_name` on calls that accept it. Read applicable guides with `get_guidelines`, token values and themes with `get_tokens`, and existing components with `list_components` and `get_component`.

| Skill verb | In Doop |
|---|---|
| Draft foundations | Present the proposed foundations and interaction rules for approval. Then use `create_tokens` for missing supported values and `set_tokens` for approved changes. Preserve existing themes when extending them with `set_token_themes`. Document values Doop cannot register in the guide. |
| Draw the guide and pieces | Create or reuse a Guide page. Use `create_component` or `create_components` for mains, primitives before dependent patterns. Define variants with enum or boolean props and interactive states with CSS. Show the states matrix and index in guide frames using linked `<doop-use>` instances and `var(--name)` references. |
| Audit or plan propagation | Read the relevant mains, nested components and frames before making changes. Trace instances and token references through `get_frame` and `get_component`, including usages inherited through a component. Present the affected screens and code locations before approval. If a preview would require changing a live token or main, draft the change and matrix separately. |
| Apply and verify | Change the owning main with `update_component` or the agreed token with `set_tokens`. Preserve `data-doop-part` attributes so overrides stay attached. After propagation settles, read back the affected instances, resolved values and overrides. Inspect guide and affected frames with `get_frame_screenshot`. |
