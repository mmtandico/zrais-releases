# Security

## Reporting a vulnerability

**Do not open a public issue.** Report privately through
[GitHub security advisories](https://github.com/mmtandico/zrais-releases/security/advisories/new)
("Report a vulnerability" on the Security tab).

Please include the affected version or commit, the steps to reproduce, and what an attacker gains. You can expect an acknowledgement within a week. Fixes are released before details are published, and reporters are credited unless they prefer otherwise.

Only the latest `main` is supported while zrais is pre-release.

## The model in one paragraph

zrais is a local desktop app that runs commands for you, so "it can run code" is not a bug by itself. The line we defend is **consent**: code and network calls happen only when the user asks for them. A repository you open, a web page an AI fetches, an MCP server, or a model's output must not be able to read files outside the workspace, run commands, or leak your API keys without you approving it.

## Principals

| Who                                               | Trust                                                                                      |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| The user                                          | Trusted. Anything they type into a terminal or click to run is intended.                   |
| Main process (`src/main`)                         | Trusted. Holds secrets, files and processes.                                               |
| Renderer (UI)                                     | **Untrusted.** Every IPC handler validates its input as if the UI were compromised.        |
| The opened folder, incl. `.zrais/*.json`          | **Untrusted.** A cloned repo may be hostile.                                               |
| AI model output                                   | **Untrusted.** Tool calls need approval; edits are shown as a diff first.                  |
| MCP servers                                       | **Untrusted code**, started only by an explicit click.                                     |
| Agent CLIs in the AI chat (Claude Code, Codex, …) | The user's own tools. Only a fixed list, started by a click, never from the opened folder. |
| Language servers                                  | Bundled and trusted, but fed untrusted files.                                              |

## A real finding crosses one of these

1. Reading or writing a file **outside the open folder** through the file APIs (including via symlinks or `..`).
2. **Running a command or process without a user action**: opening a folder, a file or a config must not execute anything.
3. **Starting an MCP server or calling an MCP tool without approval.**
4. **API keys leaving the main process**: in IPC replies, logs, the renderer, or plain-text files.
5. **Argument or option injection** into git, shells, or other spawned tools from renderer-supplied strings.
6. The renderer **reaching Node APIs** directly (context isolation or the preload bridge bypassed).
7. Remote content (an HTTP response, a markdown preview, AI output) **running script** in the app.
8. An HTTP client request being made to a scheme other than `http(s)`.
9. A link opening anything but an `http(s)` or `mailto` URL in the OS, or the app window **navigating away** from the app's own page.
10. The settings' background image or window calls reading a file the user did not pick.

## Intended, not vulnerabilities

- Terminals and tasks run whatever command is shown. That is their purpose.
- `.zrais/tasks.json` and package scripts can contain anything; they run only when you click them.
  The same goes for the test commands found in the folder and its subfolders (composer, PHPUnit,
  cargo, dotnet, …).
- An agent you start in the AI chat can do whatever that agent is allowed to do; its own
  approvals apply.
- `.zrais/http.json` stores variables in plain text, by design (documented). Use it for dev values.
- Approving an MCP tool call lets that tool do what it does.
- The API client can reach `localhost` and private networks; it is a developer tool.

## Where enforcement lives

| Concern                                                                                                                                           | File                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| Paths stay inside the workspace (realpath + containment)                                                                                          | `src/main/workspace.ts`, `src/main/paths.ts`    |
| Encrypted API keys and account token, never sent to the UI                                                                                        | `src/main/ai.ts`, `src/main/account.ts`         |
| AI chat starts only agents on a fixed list, by a click, never a same-named program inside the opened folder                                       | `src/main/agentCmd.ts`, `src/main/agentChat.ts` |
| Pasted screenshots are PNG only, 10 MB max, and saved only inside the open folder (links checked)                                                 | `src/main/attachments.ts`                       |
| Test commands found in the folder use only plain folder and suite names, so a cloned repo can't inject a command                                  | `src/main/tasks.ts`                             |
| Commands the Testing AI may save are limited to known test runners, with no shell operators                                                       | `src/main/testKit.ts`                           |
| MCP config validation, no auto-start                                                                                                              | `src/main/mcpConfig.ts`, `src/main/mcp.ts`      |
| HTTP request validation                                                                                                                           | `src/main/http.ts`, `src/main/httpFile.ts`      |
| Git argument checks, no terminal prompts                                                                                                          | `src/main/git.ts`                               |
| GitHub Actions: Git's saved GitHub login is sent only to api.github.com, only after a click and only when anonymous access fails; never to the UI | `src/main/git.ts`, `src/main/ghActions.ts`      |
| Language-server allow-list                                                                                                                        | `src/main/lsp.ts`                               |
| The full renderer-to-Node surface                                                                                                                 | `src/preload/index.ts`                          |
| Content Security Policy                                                                                                                           | `src/renderer/index.html`                       |
| Sandbox, no navigation, no webviews, permission allow-list                                                                                        | `src/main/index.ts`                             |
| Links that may leave the app                                                                                                                      | `src/main/links.ts`                             |
| Window appearance and background-image IPC                                                                                                        | `src/main/appearance.ts`                        |
| Packaged-binary fuses (no NODE_OPTIONS, no --inspect, asar integrity)                                                                             | `electron-builder.yml`                          |

## How releases are checked

- **CI** (`.github/workflows/ci.yml`): lint, types, unit tests, `npm audit` (runtime, high and up), the end-to-end suite in Electron on Windows and Linux, and installer builds (on Linux, `install.sh` installs the build and refuses a bad checksum), on every push and pull request.
- **CodeQL** (`codeql.yml`): security-extended analysis on every change and weekly.
- **Dependency review** (`dependency-review.yml`): a pull request that adds a dependency with a high or critical advisory fails.
- **Dependabot** (`.github/dependabot.yml`): weekly grouped updates for npm and the workflows' actions.
- **Release** (`release.yml`): publishes only after all of the above pass, with least-privilege tokens and actions pinned to commit SHAs. Installers are published to the public repo mmtandico/zrais-releases, which holds no source, so this repo can stay private. `install.ps1` checks the installer's SHA-256 against the one GitHub publishes; `install.sh` checks the Linux file against `SHA256SUMS-linux.txt`, made by the release job.
- The Windows installer is **not code-signed** yet, so Windows SmartScreen warns on first run.
- On Linux, secrets are stored only when a real keyring (GNOME Keyring, KWallet) is available; Electron's `basic_text` fallback is refused (`secureStorage.ts`).
