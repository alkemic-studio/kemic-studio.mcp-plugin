# Kemic Studio — Claude Code and Codex plugin

Let Claude or Codex read and edit your Kemic Studio library: workspaces, scenes, stories, tag groups, compositions, gallery and image sets.

You log in with your Kemic Studio account. What you can use depends on your account; if your account cannot use MCP, the tools will not appear even after you log in.

## Install

### Claude Code

```
/plugin marketplace add alkemic-studio/kemic-studio.plugin
/plugin install kemic-studio@kemic-studio
```

After installing, log in once:

```
/mcp  →  kemic-studio  →  Authenticate
```

Log in with your Kemic Studio account in the browser and press **Allow**. Log in from an interactive session; `claude -p` cannot open the login window. Claude Code windows that were already open need to be reopened to see the server.

If you previously registered the same server directly with `claude mcp add kemic-studio …`, remove that registration, otherwise the same tools appear twice. Remove it in the scope you used (for example `claude mcp remove --scope user kemic-studio`). Leave your other MCP settings alone.

### Codex

Commands as of Codex CLI 0.169.0:

```sh
codex plugin marketplace add alkemic-studio/kemic-studio.plugin
codex plugin add kemic-studio@kemic-studio
codex mcp login kemic-studio
```

Log in with your Kemic Studio account in the browser, press **Allow**, then open a new Codex session. In the Codex app or IDE, use that client's MCP Authenticate feature. `/mcp` shows the connection status.

If you previously registered the same name directly with `codex mcp add kemic-studio`, that registration takes precedence over the plugin. Check and back up your settings, remove only that registration with `codex mcp remove kemic-studio`, and open a new session. Do not delete other MCP settings or credential files.

### claude.ai

In claude.ai, add a custom connector under Settings › Connectors with this URL. The first time you use it, log in with your Kemic Studio account and press **Allow**.

```
https://ks-mcp.alkemic.studio/mcp
```

## What you can do

- View, create and edit workspaces, scenes, stories (timeline), tag groups, compositions and image sets
- List gallery files, edit their details and move them to the trash
- View and change your settings

Just ask Claude or Codex, for example "create three scenes in this workspace". Image generation, engine and model tools are not part of this plugin; connect those separately from the AI settings of the Kemic Studio app on a PC where it is installed.

## Good to know

- **Deleting needs your confirmation on the web.** When Claude or Codex wants to delete something, it does not delete it right away; it gives you a confirmation link. Open the link, review what will be deleted and confirm within 10 minutes.
- The list of connected AI clients and the **Disconnect** button are under "Connected AI" in My Page on the Kemic Studio website.
