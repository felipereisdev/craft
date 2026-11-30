# Adapter: Doop

Load `get_guide({ topic: "doop-instructions" })` before other Doop calls. Use the requested canvas ID from its `/c/<canvas_id>` link or resolve its name with `list_canvases`. Verify the canvas and page with `get_canvas` and keep the same `agent_name` on calls that accept it. Read the applicable guides with `get_guidelines`.

| Skill verb | In Doop |
|---|---|
| Inventory | Read `get_tokens` in JSON format for names, types, values and themes. Use `list_components` and `get_component` for existing mains and props. Match CSS custom property names as written in source. Flag differences, unsupported types or names, and ambiguous theme mappings before approval. |
| Import tokens | Use `create_tokens` for missing agreed tokens, with alias targets created before their aliases. Use `set_tokens` only for settled conflicts. Use `set_token_themes` only when the import calls for a theme change and preserve existing themes and their values. Check the result for each token and read it back before counting it as synced. |
| Import components and build the guide | Create or reuse a Guide page. Build selected mains with `create_components` and the source's variant names and states where supported. Set `code.path` and `code.name` to the source file and export. Use linked `<doop-use>` instances on guide frames, label states absent from code as proposed, and inspect the rendered frames with `get_frame_screenshot`. |
| Read guide values for export | Read the token catalog and component props again. Compare base and agreed theme values with the matching source entries, retaining aliases where supported. Propose the source diff and wait for approval before applying it. A rendered CSS block is a reference for the diff. |

In `design-sync.json`, identify the canvas and Guide page in `tool` and keep `naming` as “CSS custom property names as written in the source.” Record only names and values that match on both sides. If the source uses separate values by theme and the baseline cannot represent them unambiguously, leave those differences open.
