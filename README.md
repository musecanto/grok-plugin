# MuseCanto for Grok

[中文说明](README.zh-CN.md) · [Grok Plugin Marketplace](https://grok.com/marketplace/plugins/musecanto/musecanto) · [MuseCanto](https://musecanto.com)

Version 0.2.0 connects Grok to the same MCP server as native MuseCanto clients. The server discovers tools for articles and libraries, topics, reference materials, ebooks, images, publication records, analytics and X workflows. The plugin also includes three writing skills.

## Connect MuseCanto

- **Grok Bot marketplace** — Open the [listing](https://grok.com/marketplace/plugins/musecanto/musecanto), select **Add to Grok Bot**, and check that the MCP server is `musecanto-workspace`. If it shows `musecanto-articles`, that copy uses the original five-tool endpoint. You can connect the full server manually while waiting for the listing to update.
- **Grok Build desktop (Cursor)** — For a local install, copy this repository's contents, including hidden files, into `~/.cursor/plugins/local/musecanto/`. Reload the window, open **Customize → Plugins → Musecanto**, then choose **Sign In** for `musecanto-workspace`. Your organization may restrict local plugins.
- **Grok Build terminal** — Run `grok plugin install musecanto/grok-plugin`, review the trust prompt, then run `grok mcp login musecanto-workspace` and `grok mcp list-tools musecanto-workspace`. Use `grok plugin update musecanto` if it is already installed.
- **Manual connection** — In Grok Bot, open **Connect apps → Add a custom connector → Remote HTTPS**. On Grok web, open [Connectors](https://grok.com/connectors) and choose **New Connector → Custom**. Enter the URL below to load the tools. Plugin installs also include the three skills.

```text
https://mcp.musecanto.com/mcp
```

Approve the scopes you need in the MuseCanto browser flow. If you previously authorized `/mcp/articles`, approve a new connection for `/mcp`. If you already connected `/mcp` separately, use a single full connection to avoid duplicate tools.

## Try it

| Use case | Example |
| --- | --- |
| Check the connection | Call `get_mcp_info` to see the live tool count, then list my MuseCanto workspaces. |
| `search-musecanto` | Find my launch notes, summarize the evidence, and link the original. |
| `draft-from-musecanto` | Write a recap from those notes. Let me review it before saving a new draft. |
| `release-notes-to-article` | Turn these public release notes into an article for customers. Keep it in chat for now. |
| Explore the full catalog | Find reference materials attached to this draft and show its publication records. |

Scopes and workspace permissions still govern operations. Writing requires `mcp:write` and access to the destination. X publishing requires human approval of the specific operation in MuseCanto. Check the [review walkthrough](REVIEW.md) for a read and draft-save test.

## Privacy and troubleshooting

- If discovery shows five tools, confirm your connection points to `/mcp`, reconnect, and refresh the tool list. Some clients group tools under a single permission label.
- If saving fails, check the grant and workspace permissions. New articles without a destination library go to the Content inbox.
- The connector sends tool arguments and returns workspace content as needed. Only share material you are allowed to disclose. To disconnect, remove the connector and revoke its grant in [MuseCanto MCP settings](https://musecanto.com/dashboard/settings/mcp). Saved drafts remain in MuseCanto.

For maintainers, keep `mcp.json` and `.mcp.json` identical and run `grok plugin validate .`. The portable `plugin.json` and Grok Build manifest share plugin metadata. The Grok Build manifest points to `assets/icon.png`. For the Grok marketplace submission's **Logo URL** field, use `https://musecanto.com/favicons/web-app-manifest-512x512.png`.

[Privacy](https://musecanto.com/legal/privacy-policy) · [Terms](https://musecanto.com/legal/terms-and-conditions) · [Support](mailto:support@musecanto.com)
