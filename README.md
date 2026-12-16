<div align="center">

<img src="resources/icon.png" width="96" alt="zrais logo" />

# zrais

**A desktop IDE on an infinite canvas.**<br />
Editors, terminals, AI, MCP, git, databases and an API client, side by side.

[![Latest release](https://img.shields.io/github/v/release/mmtandico/zrais-releases?style=flat-square&color=3fb950&label=release)](https://github.com/mmtandico/zrais-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mmtandico/zrais-releases/total?style=flat-square&color=3fb950)](https://github.com/mmtandico/zrais-releases/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-0078D4?style=flat-square)](#install)

[![Electron](https://img.shields.io/badge/Electron-191970?style=flat-square&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Monaco](https://img.shields.io/badge/Monaco%20Editor-0078D7?style=flat-square&logo=visualstudiocode&logoColor=white)](https://microsoft.github.io/monaco-editor/)
[![MCP](https://img.shields.io/badge/MCP-ready-8A2BE2?style=flat-square)](https://modelcontextprotocol.io/)

[**Install**](#install) · [**Quick tour**](#quick-tour) · [**Workspace config**](#workspace-config) · [**Security**](SECURITY.md)

<br />

<img src="docs/images/canvas.png" alt="zrais: an editor, a terminal, an API request, a database query and a live preview as cards on one canvas" width="100%" />

<sub>One canvas, many cards: code, a terminal, an API request, a database query and the running app, with run &amp; test, git and problems on the right.</sub>

</div>

> [!NOTE]
> zrais is early. Installers for Windows and Linux (x64) are on [Releases](https://github.com/mmtandico/zrais-releases/releases/latest); macOS is on the [roadmap](#roadmap).

## What you get

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>A canvas, not tabs</h3>
      Files, terminals, API requests and queries are cards you drag, resize, zoom and pan. <kbd>Ctrl</kbd>+<kbd>Tab</kbd> cycles them; double-click a title bar to fill the screen.
    </td>
    <td width="50%" valign="top">
      <h3>Real language servers</h3>
      TypeScript/JavaScript and Python (Pyright): project-wide completions, hover, go to definition, rename and errors, in the Monaco editor.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Many terminals</h3>
      PowerShell, cmd, Git Bash and WSL, each card splittable into panes.
    </td>
    <td valign="top">
      <h3>Run and test</h3>
      Tasks are detected from <code>package.json</code>, pytest, Go and <code>.zrais/tasks.json</code>. Every code card has a <b>Run</b> button (Auto, Run file, Unit test, E2E test or a custom command).
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Results panel</h3>
      Problems from the language servers and the app, test runs with failed names and output, API checks, and GitHub Actions runs, in one place on the right.
    </td>
    <td valign="top">
      <h3>Your own AI agents</h3>
      Claude Code, Codex, Gemini CLI, Copilot CLI and more, signed in with your own accounts, in terminals or the AI chat. In the chat, agents are told to ask before changing anything unless you tick <b>Allow edits and commands</b>.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>MCP servers</h3>
      List the project's stdio and HTTP MCP servers, start one with a click and see the tools it offers.
    </td>
    <td valign="top">
      <h3>Git</h3>
      Stage, commit, discard, branch, fetch, pull and push from the side panel, with history and GitHub sign-in.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>API client</h3>
      Saved requests with environments and <code>{{variables}}</code>, sent from the app (no CORS), with checks like <code>status == 200</code>.
    </td>
    <td valign="top">
      <h3>Database queries</h3>
      PostgreSQL, MySQL, SQLite and MongoDB. Scan finds the project's databases; results as a table, documents, JSON or CSV. Read-only unless you allow writes.
    </td>
  </tr>
</table>

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/agent-asks.png" alt="Claude Code and Codex in terminals, with the activity panel showing one waiting for an answer" /></td>
    <td width="50%"><img src="docs/images/workspaces.png" alt="A second project with its own terminal and agent, next to the other workspace tabs" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Agents</b>: run Claude Code, Codex and others side by side; zrais tells you when one needs an answer</sub></td>
    <td align="center"><sub><b>Workspaces</b>: several projects open at once, each in its own tab</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/editor.png" alt="Monaco editor cards with TypeScript language server" /></td>
    <td width="50%"><img src="docs/images/terminals.png" alt="A split PowerShell card, Command Prompt and a test run on the canvas" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Editor</b>: Monaco with real language servers and a Run button per card</sub></td>
    <td align="center"><sub><b>Terminals</b>: every shell you use, in split panes</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/testing.png" alt="Smoke, performance and load tests with their logs" /></td>
    <td width="50%"><img src="docs/images/database.png" alt="Database query card" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Testing</b>: smoke, E2E, visual, performance and load tests, one button each</sub></td>
    <td align="center"><sub><b>Database</b>: query PostgreSQL, MySQL, SQLite or MongoDB</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/settings-icons.png" alt="Icon settings with nine file icon styles" /></td>
    <td width="50%"><img src="docs/images/settings-themes.png" alt="Appearance settings with themes and accent colours" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Icons</b>: nine file icon styles</sub></td>
    <td align="center"><sub><b>Themes</b>: themes, accent colours and your own background</sub></td>
  </tr>
</table>

<a id="install"></a>

## Install

### Windows

In **PowerShell** on Windows 10/11:

```powershell
irm https://github.com/mmtandico/zrais-releases/releases/latest/download/install.ps1 | iex
```

This downloads the latest [release](https://github.com/mmtandico/zrais-releases/releases/latest), checks its SHA-256, installs it for your user (no admin) and starts zrais. Read [install.ps1](https://github.com/mmtandico/zrais-releases/releases/latest/download/install.ps1) first if you like; it is short. You can also download `zrais-x.y.z-setup.exe` from Releases and run it yourself.

> [!NOTE]
> The Windows installer is not code-signed yet, so Windows SmartScreen may warn when you run the `.exe` by hand.

### Linux (x64)

In a terminal:

```sh
curl -fsSL https://github.com/mmtandico/zrais-releases/releases/latest/download/install.sh | sh
```

This downloads the latest release and checks its SHA-256. On Debian, Ubuntu and their relatives it installs the `.deb` with apt (it asks for your password); run the command again to update. Elsewhere it puts the AppImage in `~/.local/bin` with a menu entry, and the AppImage updates itself. Read [install.sh](https://github.com/mmtandico/zrais-releases/releases/latest/download/install.sh) first if you like. You can also download the `.deb` or `.AppImage` from Releases yourself.

> [!NOTE]
> The AppImage needs FUSE 2 (`libfuse2`, or `fuse-libs` on Fedora). Saving API keys or staying signed in needs a keyring (GNOME Keyring or KWallet); without one, zrais refuses to store them.

<a id="quick-tour"></a>

## Quick tour

1. **Open Folder** (top left) picks the workspace. Click files in the explorer to open them as cards.
2. **new terminal** / **new request** in the canvas bar add terminal and API cards.
3. **AI chat** in the canvas bar opens the chat card. Pick an agent you have installed and signed in to, then ask away, or select code and press **Ctrl+I**.
4. In an API card, add checks such as `status == 200` or `json user.id exists`; results show in the card and in **Results**.

| Keys                           | Action                                                  |
| ------------------------------ | ------------------------------------------------------- |
| Ctrl+S                         | Save the focused file                                   |
| Ctrl+Tab / Ctrl+Shift+Tab      | Next / previous card (brings it forward and focuses it) |
| Double-click a card title      | Fill the canvas / restore                               |
| Ctrl+wheel, or the bar's − / + | Zoom; plain wheel or drag on empty canvas pans          |
| Ctrl+I                         | AI: edit selection                                      |
| F12                            | Go to definition                                        |
| F8                             | Next problem                                            |
| Ctrl+Enter (commit box)        | Commit staged changes                                   |

<a id="workspace-config"></a>

## Workspace config

Optional files in a `.zrais/` folder at the workspace root. Treat them like code from the repo you opened: zrais never runs them on its own.

<details>
<summary><code>.zrais/tasks.json</code>: extra run tasks</summary>

```json
{ "tasks": [{ "label": "lint", "command": "npm run lint" }] }
```

</details>

<details>
<summary><code>.zrais/mcp.json</code>: MCP servers (started only when you click Start)</summary>

```json
{
  "mcpServers": {
    "files": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "."] },
    "remote": { "url": "https://example.com/mcp", "headers": { "Authorization": "Bearer ..." } }
  }
}
```

</details>

<details>
<summary><code>.zrais/http.json</code>: saved API requests and environments</summary>

```json
{
  "environments": { "dev": { "baseUrl": "http://localhost:3000", "token": "dev-token" } },
  "requests": [
    {
      "name": "get user",
      "method": "GET",
      "url": "{{baseUrl}}/users/1",
      "headers": { "Authorization": "Bearer {{token}}" }
    }
  ]
}
```

Values in this file are plain text. Don't commit real secrets.

</details>

<a id="roadmap"></a>

## Roadmap

- [x] Packaged releases with auto-update
- [ ] Workspace search (ripgrep)
- [ ] Inline AI completions
- [ ] Debugging (DAP)
- [x] Linux (x64)
- [ ] macOS

## Security

Please **don't open a public issue** for vulnerabilities. Report them privately through [GitHub security advisories](https://github.com/mmtandico/zrais-releases/security/advisories/new). [SECURITY.md](SECURITY.md) explains what counts as a vulnerability in zrais and how reports are handled.

## License

[MIT](LICENSE)
<p align="center"><sub>Made with care by <a href="https://github.com/mmtandico">@mmtandico</a></sub></p>
