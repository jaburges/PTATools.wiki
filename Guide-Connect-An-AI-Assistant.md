# Connect an AI assistant

Let board members ask an assistant to draft a post, update a product's price or pull last month's sales, acting as themselves with their own permissions.

---

## For an administrator (once)

1. Go to **PTA Tools → System → AI Connectors** and switch it **on**.
2. Open **Settings → What each role can do** and check the grid. By default editors get pages and posts, shop managers get products, orders and reports, and finance also gets read-only Stripe. Administrators always get everything.
3. Optional: point **Settings → Brand guide** at a page with your PTA's voice and style; every assistant reads it before writing content.

## For each person

1. Go to **Users → AI Connectors** and copy the server URL. It looks like `https://your-site.org/wp-json/pta-tools/v1/mcp`.
2. Add it to your assistant:
   - **Claude** (web or desktop): Settings → Connectors → **Add custom connector**. Paste the URL, then **Connect**.
   - **ChatGPT:** Settings → Apps & Connectors → Advanced → turn on **Developer mode**, then **Create**. Paste the URL and choose **OAuth**. Availability depends on your ChatGPT plan.
   - **Microsoft Copilot Studio:** your agent → Tools → Add a tool → **Model Context Protocol**. Paste the URL and choose OAuth 2.0 (dynamic discovery).
   - Anything else that supports MCP: add a remote MCP server with the same URL.
3. Sign in to the site when asked and review what the assistant will be able to do. Untick **Allow changes** for a read-only connection, then **Allow**.

Menu names change between assistant versions; look for "connectors", "custom connector", "MCP server" or "tools".

## If the assistant can't sign in

- **"Not approved yet":** the site only sends sign-in codes to assistant domains an administrator has approved. Approve it once under **AI Connectors → Apps**, then connect again.
- **The assistant has no sign-in support:** create a **personal access token** on **Users → AI Connectors** and send it as an `Authorization: Bearer <token>` header. Tokens are shown once and can be read-only.

## Good to know

- New content is always created as a draft. The assistant asks before trashing anything, and nothing is permanently deleted.
- Every call is in the **audit log**, and anyone's connection can be revoked from the admin page.
- **Download skill file** on Users → AI Connectors gives your assistant the full tool list and house rules.

---

Full reference: [AI Connectors](AI-Connectors-Module)
