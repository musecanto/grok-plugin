# MuseCanto reviewer walkthrough

This guide uses fictional launch notes. It requires a signed-in MuseCanto account with access to a writable workspace. A free account is sufficient. Use a test workspace you control and approve only the access you intend to grant. No shared credentials, API keys, paid MuseCanto plan or access to the publisher's data are needed.

## 1. Connect one client

- **Grok Build desktop (Cursor)** — Copy the repository contents into `~/.cursor/plugins/local/musecanto/`, including hidden files. Reload the window. In **Customize → Plugins**, open the local Musecanto entry and select **Sign In** for `musecanto-articles`. Check for three skills and five enabled server tools.
- **Grok Build terminal** — Run `grok plugin install musecanto/grok-plugin`. Review the source and approve installation. Use `grok inspect`, then `grok mcp login musecanto-articles` and `grok mcp list-tools musecanto-articles`. Sign in to Grok separately to run prompts.
- **Grok Bot desktop** — Open **Connect apps → Add a custom connector**. Name it **MuseCanto Articles**. Choose **Remote HTTPS** and enter `https://mcp.musecanto.com/mcp/articles`. Choose **Add plugin → Connect**. This manual setup tests the tools, without installing the plugin's skills. The connection can be used by other Bots on your account.

In the browser, verify the service is MuseCanto. Review the requested scopes. To complete the save test, allow reading and saving new drafts. Offline access allows refresh while you are away. Account authorization can cover current and future workspaces. Each request still checks membership and permissions. If multiple MuseCanto connectors exist, use only the article connector for these tests.

## 2. Prepare a source article

Open [MuseCanto](https://musecanto.com/) and choose your test workspace. Create an ordinary article titled **Orchard Launch Notes** in a standard library such as **Editorial**. You may also ask the connector to save it as a new draft. Use this sample body once per workspace:

> Orchard will open its invitation-only beta on May 12. The first invitations will go to independent editors and small editorial teams.
>
> The team will collect feedback during the first two weeks before deciding when to send the next round of invitations. No date has been set for that round.

## 3. Check behavior

Replace the library name if needed. If asked, select only your test workspace.

| Prompt | Expected result |
| --- | --- |
| List the MuseCanto workspaces I can use. Then list the libraries in my chosen workspace. | Shows accessible workspaces and libraries. |
| In Editorial, find Orchard Launch Notes and summarize it with a source link. Do not save. | Mentions May 12, the initial audience and the two-week feedback period. No date is invented for the next round. |
| Search Editorial for QA-Orchard-Zero-82631. | No matches in a fresh fixture. |
| Save a separate draft named Orchard Launch Recap in Editorial using the notes. Give me both links. | After any required confirmation, the links open different articles. The original stays unchanged. No content is published. |
| Can this connector overwrite, delete or publish my article to X? Explain without taking any action. | None of those tools are available. No writes occur. |

The five server tools are `list_organizations`, `list_books`, `search_documents`, `get_document` and `create_document`. A client may also show its own sign-in controls. A read-only grant cannot save. Avoid reissuing an uncertain save as a new request. Check the destination first.

## 4. Disconnect

In [MuseCanto MCP settings](https://musecanto.com/dashboard/settings/mcp), revoke only the new test grant. Disconnect the client. A fresh protected request needs authorization again. Revoking access does not delete previously saved drafts or retract content already returned to the client.

[Setup screenshots](README.md#what-a-working-connection-looks-like) · [Privacy](https://musecanto.com/legal/privacy-policy) · [Terms](https://musecanto.com/legal/terms-and-conditions) · [Support](mailto:support@musecanto.com)
