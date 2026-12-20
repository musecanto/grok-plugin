# MuseCanto for Grok

**开发预览版**。文章专用服务尚未部署，插件尚未上架。目前可以验证本地加载，授权、检索与保存需要等服务上线。

插件能查询工作区、知识库，搜索和阅读文章，按要求保存一份新草稿。不能修改原文、删除或发布内容。

## 本地加载

- **Grok Build 桌面版（Cursor）**　将仓库内容（含隐藏文件）复制到 `~/.cursor/plugins/local/musecanto/`，重新加载窗口，在 Customize 查看。
- **Grok Build 终端版**　执行 `grok plugin install musecanto/grok-plugin`，核对来源并确认安装。使用 `grok inspect` 检查是否识别三个技能和一个名为 `musecanto-articles` 的 HTTP 服务。
- **Grok Bot**　桌面端 Connect apps → Add a custom connector → Remote HTTPS。
- **Grok 网页版**　[Connectors](https://grok.com/connectors) → New Connector → Custom。

手动添加地址只接入五个工具，不会安装仓库里的写作技能。服务上线后，使用下列专用地址并通过浏览器授权。不要填入密钥，也不要在连接失败时切换到权限更大的通用服务。

```text
https://mcp.musecanto.com/mcp/articles
```

## 试用场景

- **查找资料**　从我的 MuseCanto 工作区找到上次发布的笔记，概括要点，附原文链接。
- **另存草稿**　根据这些笔记另写一篇回顾，先让我预览，再保存到指定知识库。
- **项目更新**　把这份公开的更新日志写成面向用户的介绍，先留在对话中。

保存需要写入授权和工作区权限，不指定知识库时进入内容收件箱。连接仅有读取权限时请将草稿保留在对话里。

工具会传输必要的搜索词、标识、文章片段、链接与待保存正文。请勿分享无权披露的材料。同一账号下的其他 Grok Bot 也可以使用连接。可在客户端断开并到 [MuseCanto MCP 设置](https://musecanto.com/dashboard/settings/mcp) 撤销授权。撤销不会删除已有草稿或收回此前返回的数据。

[隐私政策](https://musecanto.com/legal/privacy-policy) · [服务条款](https://musecanto.com/legal/terms-and-conditions) · [反馈](mailto:support@musecanto.com)
