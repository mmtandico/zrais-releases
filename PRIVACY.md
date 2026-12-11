# Zrais Privacy Policy

_Last updated: December 12, 2026_

Zrais is a desktop code editor (IDE) that runs on your computer. This policy explains what data
Zrais handles and where it goes.

## The short version

- Zrais has **no analytics, no telemetry, no ads and no crash reporting**.
- A **zrais account is optional**. Everything except Booster works without signing in.
- Apart from the optional account, the Zrais developer **does not collect, receive or store any of
  your data**.
- Zrais connects to other services only when you use a feature that needs them. It then sends
  that data directly from your computer to the service you chose. The one automatic connection
  is the check for app updates.

## Data stored on your computer

Zrais saves these files in its app data folder on your computer only:

- your settings, the folders you opened recently, and your background image if you choose one;
- API keys you enter for the Testing panel's AI, and your zrais account sign-in if you sign in.
  Both are encrypted with your system's own protection (Windows data protection, or the keyring on
  Linux; without a keyring Zrais does not save them) and never shown to the app's interface.

Screenshots you paste into the AI chat are saved inside the project folder you have open, in
`.zrais/attachments`, so your agent can read them. That folder tells Git to ignore it, so they are
not committed.

Uninstalling the Microsoft Store version removes this folder. If you used the installer from
GitHub, you can delete it yourself at `%APPDATA%\zrais` on Windows, or `~/.config/zrais` on Linux.

## When Zrais connects to the internet

Zrais connects to other services only when you use the feature listed below. Each service handles
your data under its own privacy policy.

| Feature                        | What is sent                                                                                                                                                                               | Where it goes                                                                                |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| AI chat                        | Nothing from Zrais. The agent you start (Claude Code, Codex, …) runs on your computer with its own sign-in and sends what you type to its own service                                      | That agent's service, under its own privacy policy                                           |
| Testing panel AI               | The page or code being tested, and your API key                                                                                                                                            | The AI provider you pick: Anthropic, OpenAI, Google, or your own Ollama server               |
| Usage panel                    | Your Claude Code sign-in token, read from Claude Code's files on your computer                                                                                                             | Anthropic, to show your plan's usage limits                                                  |
| Git (push, pull, fetch, clone) | Your code and Git credentials, as with any Git client                                                                                                                                      | The Git server of your repository                                                            |
| GitHub Actions results         | The repository name; your saved GitHub login only if the repository needs it                                                                                                               | GitHub (api.github.com)                                                                      |
| API requests card              | The requests you write                                                                                                                                                                     | The addresses you enter                                                                      |
| Database card                  | Your queries and database login                                                                                                                                                            | The database server you connect to                                                           |
| MCP servers                    | Only starting, listing and stopping the servers you click                                                                                                                                  | The MCP servers you configure and start                                                      |
| Browser preview                | Normal web requests                                                                                                                                                                        | The local web pages you open                                                                 |
| App updates                    | A standard request for the latest release, shortly after the app starts, then now and then while it runs, or when you click Check now; the update is downloaded only when you click Update | GitHub (the public zrais-releases repository)                                                |
| zrais account (optional)       | A sign-in code, then a sign-in token; your email and plan are read back                                                                                                                    | The zrais account server (zrais.mmta.it.com), only after you sign in from Settings → Account |

Zrais does not send data anywhere else.

## The optional zrais account

If you sign in, the zrais account server keeps your email address, how you signed in, when the account was created, and your plan (Free or Booster).
Payments for Booster are handled by Polar; Zrais never sees your card details. While signed in,
the app checks your plan with the account server; if it can't be reached, your saved plan keeps
working offline for 7 days. Signing out removes the sign-in token from your computer.

## Children

Zrais is a developer tool and is not directed at children.

## Changes

If this policy changes, the new version will be published at this address with a new date.

## Contact

Questions about this policy: open an issue at https://github.com/mmtandico/zrais-releases/issues.
