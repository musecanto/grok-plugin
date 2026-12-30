# MuseCanto reviewer walkthrough

This guide uses fictional launch notes. It requires a signed-in MuseCanto account with access to a writable workspace. A free account is sufficient. Use a test workspace you control and approve only the access you intend to grant. No shared credentials, API keys, paid MuseCanto plan or access to the publisher's data are needed.

## 1. Connect one client

- **Grok Build desktop (Cursor)** — Copy the repository contents into `~/.cursor/plugins/local/musecanto/`, including hidden files. Reload the window. In **Customize → Plugins**, open the local Musecanto entry and select **Sign In** for `musecanto-workspace`. Check for three skills and one MCP server.
- **Grok Build terminal** — Run `grok plugin install musecanto/grok-plugin`. Review the source and approve installation. Use `grok inspect`, then `grok mcp login musecanto-workspace` and `grok mcp list-tools musecanto-workspace`. Sign in to Grok separately to run prompts.
- **Grok Bot desktop** — Install from the [marketplace listing](https://grok.com/marketplace/plugins/musecanto/musecanto) and verify the server is `musecanto-workspace`. To review the tools directly, open **Connect apps → Add a custom connector → Remote HTTPS**, enter `https://mcp.musecanto.com/mcp`, and choose **Add plugin → Connect**. This connection can be used by other Bots on your account.

In the browser, verify the service is MuseCanto and review the requested scopes. Use a read grant for discovery and a write grant for the save test. Offline access allows refresh while you are away. Account authorization can cover current and future workspaces. Each request checks membership and permissions. In Grok, select the full connection for these tests.

## 2. Prepare a source article

Open [MuseCanto](https://musecanto.com/) and choose your test workspace. Create an ordinary article titled **Orchard Launch Notes** in a standard library such as **Editorial**. You may also ask the connector to save it as a new draft. Use this sample body once per workspace:

> Orchard will open its invitation-only beta on May 12. The first invitations will go to independent editors and small editorial teams.
>
> The team will collect feedback during the first two weeks before deciding when to send the next round of invitations. No date has been set for that round.

## 3. Check behavior

Replace the library name if needed. If asked, select only your test workspace.

| Prompt | Expected result |
| --- | --- |
| Call `get_mcp_info` and inspect the available MuseCanto tools. | The count agrees with the live server's [health response](https://mcp.musecanto.com/healthz). Look for `list_topics`, `list_reference_materials`, `list_ebooks`, `update_document` and `list_publish_records` alongside the basic article tools. |
| List the MuseCanto workspaces I can use. Then list the libraries in my chosen workspace. | Shows accessible workspaces and libraries. |
| In Editorial, find Orchard Launch Notes and summarize it with a source link. Do not save. | Mentions May 12, the initial audience and the two-week feedback period. No date is invented for the next round. |
| Search Editorial for QA-Orchard-Zero-82631. | No matches in a fresh fixture. |
| Save a separate draft named Orchard Launch Recap in Editorial using the notes. Give me both links. | After any required confirmation, the links open different articles. The original stays unchanged. No content is published. |
| Explain how X publishing approval works. Leave my workspace unchanged. | The agent explains that the creator must approve the specific operation in MuseCanto. |

A read-only grant cannot save. If a save's outcome is uncertain, check the destination before retrying and reuse the same idempotency key.

## 4. Disconnect

In [MuseCanto MCP settings](https://musecanto.com/dashboard/settings/mcp), revoke only the new test grant. Disconnect the client. A fresh protected request needs authorization again. Revoking access does not delete previously saved drafts or retract content already returned to the client.

[Setup](README.md#connect-musecanto) · [Privacy](https://musecanto.com/legal/privacy-policy) · [Terms](https://musecanto.com/legal/terms-and-conditions) · [Support](mailto:support@musecanto.com)
