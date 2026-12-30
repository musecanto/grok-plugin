# MuseCanto for Grok

[English](README.md) · [Grok 插件市场](https://grok.com/marketplace/plugins/musecanto/musecanto) · [MuseCanto](https://musecanto.com)

0.2.0 版直接连接 MuseCanto 原生 MCP，工具由同一服务实时提供，涵盖文章与知识库、选题、参考素材、电子书、图片、发布记录、数据分析和 X 工作流。插件还附带三个写作技能。

## 连接方式

- **Grok Bot 市场版**　打开[插件页](https://grok.com/marketplace/plugins/musecanto/musecanto)，点击 **Add to Grok Bot**，然后确认服务名是 `musecanto-workspace`。如果显示 `musecanto-articles`，当前安装仍连接五工具入口。等待市场更新期间，可手动接入完整服务。
- **Grok Build 桌面版（Cursor）**　将仓库内容（含隐藏文件）复制到 `~/.cursor/plugins/local/musecanto/`，重新加载窗口，在 **Customize → Plugins → Musecanto** 找到 `musecanto-workspace`，选择 **Sign In**。团队策略可能限制本地插件安装。
- **Grok Build 终端版**　执行 `grok plugin install musecanto/grok-plugin`，核对来源并确认安装。随后执行 `grok mcp login musecanto-workspace` 授权，再用 `grok mcp list-tools musecanto-workspace` 查看工具。已安装时可执行 `grok plugin update musecanto`。
- **手动接入**　Grok Bot 桌面端选择 **Connect apps → Add a custom connector → Remote HTTPS**。Grok 网页版在 [Connectors](https://grok.com/connectors) 选择 **New Connector → Custom**。填入下方地址即可接入工具。三个写作技能随插件安装。

```text
https://mcp.musecanto.com/mcp
```

在 MuseCanto 浏览器页面核对并批准所需权限。旧的 `/mcp/articles` 授权需要为 `/mcp` 重新连接。若已单独接入 `/mcp`，保留一个完整连接即可。

## 试用场景

| 场景 | 试着这样问 |
| --- | --- |
| 检查工具 | 调用 `get_mcp_info` 查看当前工具数，再列出我的工作区。 |
| 查找资料 | 找到上次发布的笔记，概括要点并附原文链接。 |
| 另存草稿 | 根据这些笔记另写一篇回顾，先让我预览，再保存到指定知识库。 |
| 项目更新 | 把公开更新日志写成面向用户的介绍，先留在对话里。 |
| 使用完整工具 | 找到这篇草稿关联的参考素材，再查看它的发布记录。 |

写入需要 `mcp:write` 和工作区权限。不指定知识库时，新文章进入内容收件箱。发布 X 内容需要在 MuseCanto 对此次操作单独确认。可用[英文验收指南](REVIEW.md)试读文章和保存草稿。

如果只显示五个工具，确认连接地址以 `/mcp` 结尾，重新授权并刷新工具列表。只分享有权披露的材料。断开连接后可前往 [MuseCanto MCP 设置](https://musecanto.com/dashboard/settings/mcp) 撤销授权，已保存的草稿会保留。

[隐私政策](https://musecanto.com/legal/privacy-policy) · [服务条款](https://musecanto.com/legal/terms-and-conditions) · [反馈](mailto:support@musecanto.com)
