# Connect an AI assistant

Let board members ask an assistant to draft a post, update a product's price or pull last month's sales, acting as themselves with their own permissions.

---

## For an administrator (once)

1. Go to **PTA Tools → Access & AI → AI Connectors** and switch it **on**.
2. Check **Settings → Who can connect** and **What each role can do**. Grant only the [groups and capabilities](AI-Connectors-Module) people need. Check that the relevant modules are on.
3. Optional: set **Settings → Brand guide** to your style guide page. Ask the assistant to read it before drafting.

## For each person

1. In WordPress, go to **Users → AI Connectors** or **Profile → AI Connectors** and copy **MCP server URL**. It looks like `https://your-site.org/wp-json/pta-tools/v1/mcp`. Use the URL from the site you intend to change.
2. Add a remote **Streamable HTTP** server to your assistant:
   - **Grok Bot or a custom bot:** In the bot host's MCP configuration, add the URL and select OAuth if supported. If the host supports only bearer authentication, follow the token instructions below. Pasting a URL into chat alone doesn't connect a bot.
   - **Claude** (web or desktop): Settings → Connectors → **Add custom connector**. Paste the URL, then **Connect**.
   - **ChatGPT:** Settings → Apps & Connectors → Advanced → turn on **Developer mode**, then **Create**. Paste the URL and choose **OAuth**. Availability depends on your ChatGPT plan.
   - **Microsoft Copilot Studio:** your agent → Tools → Add a tool → **Model Context Protocol**. Paste the URL and choose OAuth 2.0 (dynamic discovery).
   - **Gemini CLI:** add the URL as `httpUrl` under `mcpServers` in `settings.json`, then run `/mcp auth`. The site's skill file includes the configuration snippet.
   - Anything else that supports MCP: add a remote MCP server with the same URL.
3. Sign in to the site when asked and review what the assistant will be able to do. Untick **Allow changes** for a read-only connection, then **Allow**.
4. Try this first: **“Call `pta_whoami`. Tell me which site and account you're using and which tools are available. Don't make any changes.”** If the account is wrong, disconnect and sign in again.
5. Optional: choose **Download skill file** on your AI Connectors page. Add the downloaded `SKILL.md` to your assistant's project instructions if supported. It describes this site and your tools. A skill file does not sign you in or grant access.

Menu names change between assistant versions; look for "connectors", "custom connector", "MCP server" or "tools".

## If the assistant can't sign in

- **"Not approved yet":** the site only sends sign-in codes to assistant domains an administrator has approved. Approve it once under **AI Connectors → Apps**, then connect again.
- **The assistant supports HTTP headers but not OAuth:** create a **personal access token** on your AI Connectors page. Give it a descriptive name, choose a short expiry and start read-only. Copy it once to the client's secret store for the `Authorization: Bearer <token>` header. Never put it in a prompt, a shared document, source control or the skill file.
- **Neither method is supported:** use a client that supports authenticated remote MCP. Don't share a WordPress password with a bot.

## Requests to try

- **Newsletter:** “Find the saved December newsletter draft. If you find more than one, ask which to use. Show me the sections and suggest a shorter subject line. Don't edit it yet.” After review, a write-enabled connection can edit the draft and return a preview. A person still handles testing and sending in WordPress.
- **Volunteers:** “Which slots are short of volunteers next weekend? Give me counts only, no names or email addresses.”
- **Calendar:** “Preview a weekly Wednesday book club for next term. Show me proposed dates and possible school breaks with their sources. Don't create anything.”
- **Store:** “Which saved order reports cover the book fair? Show the filters, not the customer records.”

## Before allowing changes

Read-only access can still return private data. Use a private chat. Ask to review proposed edits before publishing or making live changes. A new page, post or product starts as draft or pending, but a coupon can be live immediately. Removing a volunteer slot or calendar series can delete sign-ups. Approve the exact impact first.

To stop access, use **Revoke** beside the connection on your AI Connectors page. An administrator can also revoke connections and review the **Audit log**.

---

[MCP tool reference](MCP-Tool-Reference) · [Role defaults and troubleshooting](AI-Connectors-Module)
