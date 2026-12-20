# MuseCanto for Grok

**文章服务已上线，插件尚未在市场上架。** 可以通过本地插件或远程连接器使用。参见[英文验收指南与虚构样稿](REVIEW.md)或[英文说明](README.md)。

插件能查询工作区、知识库，搜索和阅读文章，按要求保存一份新草稿。不能修改原文、删除或发布内容。

## 连接方式

- **Grok Build 桌面版（Cursor）**　将仓库内容（含隐藏文件）复制到 `~/.cursor/plugins/local/musecanto/`，重新加载窗口，在 Customize → Plugins → Musecanto 找到 `musecanto-articles`，选择 Sign In，在浏览器核对权限。
- **Grok Build 终端版**　执行 `grok plugin install musecanto/grok-plugin`，核对来源并确认安装。使用 `grok inspect` 检查是否识别三个技能和一个名为 `musecanto-articles` 的 HTTP 服务。运行 `grok mcp login musecanto-articles` 授权，再用 `grok mcp doctor musecanto-articles` 和 `grok mcp list-tools musecanto-articles` 检查连接和工具。Grok 模型登录和 MuseCanto 授权是两个步骤。
- **Grok Bot**　桌面端 Connect apps → Add a custom connector → Remote HTTPS。名称填写 MuseCanto Articles，填写下方地址，依次选择 Add plugin 和 Connect。
- **Grok 网页版**　[Connectors](https://grok.com/connectors) → New Connector → Custom。

手动添加地址只接入五个工具，不会安装仓库里的写作技能。使用下列专用地址并通过浏览器授权。不要填入密钥，也不要在连接失败时切换到权限更大的通用服务。

```text
https://mcp.musecanto.com/mcp/articles
```

## 试用场景

- **查找资料**　从我的 MuseCanto 工作区找到上次发布的笔记，概括要点，附原文链接。
- **另存草稿**　根据这些笔记另写一篇回顾，先让我预览，再保存到指定知识库。
- **项目更新**　把这份公开的更新日志写成面向用户的介绍，先留在对话中。

保存需要写入授权和工作区权限，不指定知识库时进入内容收件箱。连接仅有读取权限时请将草稿保留在对话里。

## 连接成功后

Cursor 桌面端会显示三个技能、一个 MCP 服务和五个已启用的工具。

![Cursor 插件及技能列表](assets/cursor-plugin.png)

Grok Bot 可能把全部五个工具列在「写入」分组中。服务端只允许 `create_document` 新建草稿，其他四个工具仅用于查询。

![Grok Bot 文章连接器和五个工具](assets/grok-bot.png)

- 搜索无结果时，核对工作区和知识库，用标题中的短关键词重试。
- 无法保存时，检查工作区写入权限和授权范围。只读连接可以把草稿留在对话里。
- 服务器工具多于五个时，请核对地址以 `/mcp/articles` 结尾。已有通用连接时，请在对话里明确指定文章连接器。

## 隐私与撤销

工具会传输必要的搜索词、标识、文章片段、链接与待保存正文。请勿分享无权披露的材料。同一账号下的其他 Grok Bot 也可以使用连接。可在客户端断开并到 [MuseCanto MCP 设置](https://musecanto.com/dashboard/settings/mcp) 撤销授权。撤销不会删除已有草稿或收回此前返回的数据。

[隐私政策](https://musecanto.com/legal/privacy-policy) · [服务条款](https://musecanto.com/legal/terms-and-conditions) · [反馈](mailto:support@musecanto.com)
