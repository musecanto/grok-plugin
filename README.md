# MuseCanto for Grok

[中文说明](README.zh-CN.md) · [MuseCanto](https://musecanto.com) · [Privacy](https://musecanto.com/legal/privacy-policy) · [Terms](https://musecanto.com/legal/terms-and-conditions)

**Developer preview.** The article endpoint is awaiting deployment. The plugin has not been listed in a marketplace. You can check local discovery now. OAuth and the examples below require the service rollout.

Find sources in your workspace, turn them into an article or release story, then save a separate Markdown draft on request. The connection cannot edit originals, delete content or publish.

## Local preview

- **Grok Build desktop (Cursor)** — Copy the contents of this repository, including hidden files, into `~/.cursor/plugins/local/musecanto/`. Reload the window and open **Customize**. Your organization may restrict local plugins.
- **Grok Build terminal** — Run `grok plugin install musecanto/grok-plugin`, review the trust prompt, then check `grok inspect`. Look for three skills and one HTTP server named `musecanto-articles`. If your version shows the skills only, add the URL below with `grok mcp add --transport http musecanto-articles https://mcp.musecanto.com/mcp/articles`. Avoid duplicate server entries.
- **Grok Bot** — In **Connect apps → Add a custom connector**, choose **Remote HTTPS**. **Grok web** — At [Connectors](https://grok.com/connectors), choose **New Connector → Custom**. Use the URL below. Manual URL setup connects the five tools only and does not install the bundled skills.
**Article endpoint**

```text
https://mcp.musecanto.com/mcp/articles
```

Sign in to MuseCanto in your browser. Review permissions before approving. Use a dedicated test account for previews. No API keys or cookies belong in the plugin. Do not substitute the broader general endpoint if this connection is unavailable.

## Try it after rollout

| Skill | Try asking |
| --- | --- |
| `search-musecanto` | Find my launch notes in MuseCanto, summarize the evidence and link the original. |
| `draft-from-musecanto` | Write a recap from those notes. Let me review it before saving a new draft. |
| `release-notes-to-article` | Turn these public release notes into a post for our customers. Keep it in chat for now. |

The server exposes `list_organizations`, `list_books`, `search_documents`, `get_document` and `create_document`. Reading requires `mcp:read`. Saving also needs `mcp:write` and workspace write access. With no destination library, new drafts go to the Content inbox. For a read-only connection, keep the draft in chat.

## Privacy and troubleshooting

The client sends tool arguments such as search terms, workspace/library IDs and draft text to MuseCanto. Results can include excerpts, article text and private links. Only share material you are allowed to disclose. A Grok Bot connection is available to other Bots on your account. To disconnect, remove the connector and revoke the grant in [MuseCanto MCP settings](https://musecanto.com/dashboard/settings/mcp). Revocation does not delete saved drafts or recall content already returned.

For maintainers, `plugin.json` and `mcp.json` follow Agent Plugins 1.0.0. The identical `.mcp.json` enables MCP discovery on Grok CLI 1.0.116. Run `grok plugin validate .` and verify both files remain identical. The manifest and skills are MIT licensed. Contact [support@musecanto.com](mailto:support@musecanto.com) without sending tokens or private documents.
