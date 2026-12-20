# MuseCanto for Grok

[中文说明](README.zh-CN.md) · [MuseCanto](https://musecanto.com) · [Privacy](https://musecanto.com/legal/privacy-policy) · [Terms](https://musecanto.com/legal/terms-and-conditions)

**The article service is live.** Install the plugin locally or add the remote connector. This release is not yet listed in the marketplace. [Try a walkthrough with fictional sample content](REVIEW.md).

Find sources in your workspace, turn them into an article or release story, then save a separate Markdown draft on request. The connection cannot edit originals, delete content or publish.

## Connect MuseCanto

- **Grok Build desktop (Cursor)** — Copy the contents of this repository, including hidden files, into `~/.cursor/plugins/local/musecanto/`. Reload the window and open **Customize → Plugins → Musecanto**. Choose **Sign In** for `musecanto-articles` and review the permissions in your browser. Your organization may restrict local plugins.
- **Grok Build terminal** — Run `grok plugin install musecanto/grok-plugin`, review the trust prompt, then check `grok inspect`. Look for three skills and one HTTP server named `musecanto-articles`. If your version shows the skills only, add the URL below with `grok mcp add --transport http musecanto-articles https://mcp.musecanto.com/mcp/articles`. Avoid duplicate server entries.
- **Grok Bot** — In **Connect apps → Add a custom connector**, name it **MuseCanto Articles**, choose **Remote HTTPS** and enter the URL below. Choose **Add plugin**, then **Connect**. This connection is available to all your Bots.
- **Grok web** — At [Connectors](https://grok.com/connectors), choose **New Connector → Custom**. Enter the same URL.

Manual URL setup provides the five tools without installing the bundled writing skills. Select the article connector specifically if you also have a general MuseCanto connection.

**Article endpoint**

```text
https://mcp.musecanto.com/mcp/articles
```

Sign in to MuseCanto in your browser. Review permissions before approving. Use a dedicated test account for previews. No API keys or cookies belong in the plugin. Do not substitute the broader general endpoint if this connection is unavailable.

For a terminal sign-in, run `grok mcp login musecanto-articles`. Verify with `grok mcp doctor musecanto-articles` and `grok mcp list-tools musecanto-articles`. Signing in to the Grok model and authorizing MuseCanto are separate steps.

## Try the writing skills

| Skill | Try asking |
| --- | --- |
| `search-musecanto` | Find my launch notes in MuseCanto, summarize the evidence and link the original. |
| `draft-from-musecanto` | Write a recap from those notes. Let me review it before saving a new draft. |
| `release-notes-to-article` | Turn these public release notes into a post for our customers. Keep it in chat for now. |

The server exposes `list_organizations`, `list_books`, `search_documents`, `get_document` and `create_document`. Reading requires `mcp:read`. Saving also needs `mcp:write` and workspace write access. With no destination library, new drafts go to the Content inbox. For a read-only connection, keep the draft in chat.

## What a working connection looks like

Cursor desktop shows the three skills and one connected server with five tools.

![Cursor plugin detail with five enabled tools and three skills](assets/cursor-plugin.png)

Grok Bot lists the five tools under the custom connector. This client may group them all under **Write**. Only `create_document` creates content. Keep your preferred approval settings.

![Grok Bot connector with the five article tools expanded](assets/grok-bot.png)

## Privacy and troubleshooting

- **No results** — Check the selected workspace, library and literal keyword. Search a short part of a known title.
- **Save refused** — Check the workspace's write permission and the OAuth grant. If you only approved reading, leave the draft in chat or reconnect and review the requested scopes.
- **More than five server tools** — Verify that the URL ends in `/mcp/articles`. Existing general connections have a different tool catalog.

The client sends tool arguments such as search terms, workspace/library IDs and draft text to MuseCanto. Results can include excerpts, article text and private links. Only share material you are allowed to disclose. A Grok Bot connection is available to other Bots on your account. To disconnect, remove the connector and revoke the grant in [MuseCanto MCP settings](https://musecanto.com/dashboard/settings/mcp). Revocation does not delete saved drafts or recall content already returned.

For maintainers, `plugin.json` and `mcp.json` follow Agent Plugins 1.0.0. The identical `.mcp.json` enables MCP discovery on Grok CLI 1.0.116. Run `grok plugin validate .` and verify both files remain identical. The manifest and skills are MIT licensed. Contact [support@musecanto.com](mailto:support@musecanto.com) without sending tokens or private documents.
