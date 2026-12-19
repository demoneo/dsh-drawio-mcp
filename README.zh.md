# DSH 的 draw.io 绘图连接

这是一个纯配置包，把 draw.io 官方的 [`@drawio/mcp`](https://www.npmjs.com/package/@drawio/mcp) 工具服务器（固定为 1.15.0）接入为 MCP 服务器 `drawio`。它不增加 DSH 界面，工具以 `mcp__drawio__*` 出现在智能体工具列表中。

直接用自然语言提要求即可，例如“画出方案的系统架构图并保存为 `docs/architecture.drawio`”。常用工具：

- `create_drawio_file`：保存一个新的、可继续编辑的 `.drawio` 文件；
- `open_drawio_mermaid`、`open_drawio_xml`、`open_drawio_csv`：根据 Mermaid、原生 XML 或 CSV 返回 draw.io 浏览器链接；
- `get_drawio_reference`、`search_shapes`：加载绘图语法说明，或搜索图形与图标样式；
- `list_pages`、`get_page`、`set_page`：查看或修改本地 `.drawio` 文件中的页面。

服务通过 `npx -y @drawio/mcp@1.15.0` 在本机运行，首次启动需要 Node.js 和网络，不需要 draw.io 账号。搜索图形、可选的 ELK 自动布局和图标查询可能会从 draw.io 的 CDN 下载资源；`open_*` 链接中的图表内容放在 URL 片段里。

此配置设置了 `DRAWIO_BROWSER=off`，`open_*` 只返回链接，不会自动弹出浏览器。点击链接即可在 draw.io 中预览和编辑。`create_drawio_file` 保存的文件可用 draw.io Desktop、draw.io for VS Code 或 app.diagrams.net 打开。

它作为配置文件层面的自定义 MCP 服务器行存在，可在「插件」或「连接器 → 自定义 MCP 服务器」里停用、编辑或删除。
