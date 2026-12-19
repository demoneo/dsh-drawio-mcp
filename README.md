# draw.io diagrams for DSH

This configuration-only bundle connects the official [`@drawio/mcp`](https://www.npmjs.com/package/@drawio/mcp) tool server (pinned to 1.15.0) as the MCP server `drawio`. It adds no DSH UI of its own; its tools appear as `mcp__drawio__*`.

Ask the agent for a diagram in the normal way, for example “draw the proposed system architecture and save it as `docs/architecture.drawio`.” Useful tools include:

- `create_drawio_file` — write a new editable `.drawio` file;
- `open_drawio_mermaid`, `open_drawio_xml`, `open_drawio_csv` — return a draw.io browser link for Mermaid, native XML, or CSV;
- `get_drawio_reference` and `search_shapes` — load diagram syntax help or find shapes and icon styles;
- `list_pages`, `get_page`, `set_page` — inspect or update pages in an existing local `.drawio` file.

The server runs locally through `npx -y @drawio/mcp@1.15.0` and needs Node.js plus network access on first launch. No draw.io account is required. Shape search, the optional ELK layout, and icon lookup may download assets from draw.io's CDN; the chart content of an `open_*` link is carried in its URL fragment.

This bundle sets `DRAWIO_BROWSER=off`, so `open_*` returns a link instead of launching the default browser. Open the link to preview/edit in draw.io. Files saved by `create_drawio_file` can be opened in draw.io Desktop, draw.io for VS Code, or app.diagrams.net.

The server is a profile-level custom MCP server row. Disable or remove it from **Plugins** or from **Connectors → Custom MCP servers**.
