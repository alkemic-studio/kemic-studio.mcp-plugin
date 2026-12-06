# Kemic Studio MCP plugin for Claude Code and Codex

[Kemic Studio](https://www.alkemic.studio/kemic-studio) is a desktop app where you build up your work in workspaces, scenes and stories and make the pictures on your own PC. This plugin lets an AI assistant work with your Kemic Studio library.

The plugin connects Claude Code or Codex to one remote MCP server, `https://ks-mcp.alkemic.studio/mcp`, so the assistant can read and edit your workspaces, scenes, stories, tag groups, compositions, gallery and image sets. claude.ai can use the same server as a custom connector (see below).

## Requirements

- A Kemic Studio account on a plan that includes MCP access (currently Kemic Studio Pro). Without it you can still log in, but no tools appear.
- One of these clients: Claude Code, Codex, or claude.ai (custom connector).

## Install

Each client follows the same three steps: add the server, log in in the browser, press **Allow**.

### Claude Code

```
/plugin marketplace add alkemic-studio/kemic-studio.mcp-plugin
/plugin install kemic-studio@kemic-studio
```

Then log in once:

```
/mcp  →  kemic-studio  →  Authenticate
```

- Log in from an interactive session. `claude -p` cannot open the login window.
- Claude Code windows that were already open must be reopened to see the server.

### Codex

Commands as of Codex CLI 0.169.0:

```sh
codex plugin marketplace add alkemic-studio/kemic-studio.mcp-plugin
codex plugin add kemic-studio@kemic-studio
codex mcp login kemic-studio
```

Log in in the browser, press **Allow**, then open a new Codex session. In the Codex app or an IDE, use that client's MCP Authenticate action. `/mcp` shows the connection status.

### claude.ai

Add a custom connector under **Settings › Connectors** with this URL, then log in and press **Allow** the first time you use it:

```
https://ks-mcp.alkemic.studio/mcp
```

### If you registered the server by hand before

A server added directly with `claude mcp add` or `codex mcp add` shows the same tools a second time next to the plugin. Remove only that registration:

- Claude Code: `claude mcp remove --scope user kemic-studio` (use the scope you added it with)
- Codex: back up your settings first (the registration lives in `~/.codex/config.toml`), then `codex mcp remove kemic-studio`

Leave your other MCP settings and credential files alone.

## Update and uninstall

Commands as of Claude Code 2.1.337 and Codex CLI 0.169.0.

### Claude Code

```sh
claude plugin marketplace update kemic-studio
claude plugin update kemic-studio@kemic-studio
```

To uninstall:

```sh
claude plugin uninstall kemic-studio@kemic-studio
claude plugin marketplace remove kemic-studio
```

### Codex

```sh
codex plugin marketplace upgrade kemic-studio
```

To uninstall:

```sh
codex plugin remove kemic-studio@kemic-studio
codex plugin marketplace remove kemic-studio
```

Uninstalling the plugin does not revoke the access you granted. To revoke it, disconnect the client under **Connected AI** (see Security and privacy).

## What you can do

- View, create and edit workspaces, scenes, stories (timeline), tag groups, compositions and image sets
- List gallery files, edit their details and move them to the trash
- View and change your Kemic Studio settings

Ask in plain words, for example "create three scenes in this workspace".

## What it can't do

- Generate images or run the engine. Those tools live in the Kemic Studio app's local MCP and are connected from the app's **AI** settings on a PC where the app is installed.
- Delete anything without your confirmation. See below.

## Security and privacy

- You log in with OAuth in your browser. The plugin itself contains no passwords, keys or tokens; it only holds the server address.
- **Deleting needs your confirmation on the web.** When the assistant wants to delete something it gets a confirmation link instead of deleting. Open the link, review what will be deleted and confirm within 10 minutes. After that the link expires; ask the assistant again.
- To see which AI clients are connected, or to disconnect one, go to [Account › Sign-in & security](https://www.alkemic.studio/account/security) and find **Connected AI**.
- Terms of Service and Privacy Policy: [www.alkemic.studio/policies](https://www.alkemic.studio/policies)

## Troubleshooting

- **"Not logged in" or the server asks to log in again:** run the login step again (`/mcp → kemic-studio → Authenticate` in Claude Code, `codex mcp login kemic-studio` in Codex). This also happens after you disconnect the client under Connected AI.
- **Logged in but no tools appear:** check that your plan includes MCP access, then reopen the client window.
- **Every tool appears twice:** remove the old hand-made registration (see above).

## Version

0.1.0
