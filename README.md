# Kemic Studio MCP plugin for Claude Code and Codex

[Kemic Studio](https://www.alkemic.studio/kemic-studio) is a desktop app where you build up your work in workspaces, scenes and stories and make the pictures on your own PC. This plugin lets an AI assistant work with your Kemic Studio library.

The plugin connects Claude Code or Codex to one remote MCP server, `https://ks-mcp.alkemic.studio/mcp`, so the assistant can read and edit your workspaces, scenes, stories, tag groups, compositions, gallery and image sets. claude.ai can use the same server as a custom connector (see below).

If the Kemic Studio app is installed on the same PC, the plugin also connects Claude Code or Codex to that app, so the assistant can check the generation engine and see and operate the app's screen. The plugin registers two MCP servers:

| Name | What | Needs |
|---|---|---|
| `kemic-studio` | Your Kemic Studio library (remote) | One login with your Kemic Studio account |
| `kemic-studio-local` | The Kemic Studio app on this PC: engine status, models, generation queue, jobs, picture details, and the app's screen | The app installed in `C:\Program Files\KemicStudio` (Windows). No login |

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

## The app on this PC (local entry)

- The plugin starts `C:\Program Files\KemicStudio\KemicStudio.exe --mcp --tools engine,screen`. The app stays at that path across versions, so there is nothing to set up. On a PC where the app is installed in another folder, or without the app, the local entry does not connect; the remote entry still works. claude.ai uses the remote server only.
- It brings only the tools the remote server does not have: the engine and generation tools, and the screen tools (`read_screen`, `capture_screen`, `open_screen`, `click`, `type`, `press_key`, `select`, `scroll`, `hover`, `wait_for`). Library tools appear once, from the remote entry.
- The app does not need to be running. The tool list comes straight from the app; the first tool call attaches to the running app or starts it. A screen tool opens the app window if it is closed or minimized, without taking focus.
- Screen tools follow the app's **AI** setting **AI가 화면을 보고 조작하도록 허용** (allow AI to see and operate the screen; on by default). While the AI works, the app shows a banner with a Stop button. Screenshots carry the app's pictures and prompts as they appear on screen, and they go to your AI provider like the rest of the conversation.
- The screen tools need app 0.10.4 or later. An app older than the `--tools` option ignores it and offers all its tools, so every library tool appears twice; update the app.
- If you earlier used the app's **AI 클라이언트에 연결** (connect to AI clients) setting, remove the `kemic-studio` entry it registered (see "If you registered the server by hand before"). It offers every tool, so the library tools would appear twice.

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

- (local entry) Check the engine status, models, generation queue, jobs and picture details of the app on this PC
- (local entry) See the app's screen as text or a screenshot, and click, type, select and scroll in it

Ask in plain words, for example "create three scenes in this workspace".

## What it can't do

- Start generation through an engine tool. The engine tools only read status, the queue and jobs; through the screen tools the assistant presses the app's own buttons, as you would.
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
- **`kemic-studio-local` fails to connect:** the app is not installed in `C:\Program Files\KemicStudio`. The remote entry keeps working.
- **Screen tools are refused:** check that **AI가 화면을 보고 조작하도록 허용** in the app's **AI** settings is on.

## Version

0.2.0
