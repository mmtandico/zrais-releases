# Zrais Privacy Policy

_Last updated: December 4, 2026_

Zrais is a desktop code editor (IDE) that runs on your computer. This policy explains what data
Zrais handles and where it goes.

## The short version

- Zrais has **no accounts, no analytics, no telemetry, no ads and no crash reporting**.
- The Zrais developer **does not collect, receive or store any of your data**.
- Zrais connects to other services only when you use a feature that needs them. It then sends
  that data directly from your computer to the service you chose.

## Data stored on your computer

Zrais saves these files in its app data folder on your computer only:

- your settings, the folders you opened recently, and your background image if you choose one;
- API keys you enter for AI providers. They are encrypted with Windows' own data protection and
  never shown to the app's interface.

Uninstalling the Microsoft Store version removes this folder. If you used the installer from
GitHub, you can delete it yourself at `%APPDATA%\zrais`.

## When Zrais connects to the internet

Zrais connects to other services only when you use the feature listed below. Each service handles
your data under its own privacy policy.

| Feature                        | What is sent                                                                   | Where it goes                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| AI chat                        | Your messages and any code you include, and your API key                       | The AI provider you pick: Anthropic, OpenAI, Google, or your own Ollama server |
| Usage panel                    | Your Claude Code sign-in token, read from Claude Code's files on your computer | Anthropic, to show your plan's usage limits                                    |
| Git (push, pull, fetch, clone) | Your code and Git credentials, as with any Git client                          | The Git server of your repository                                              |
| GitHub Actions results         | The repository name; your saved GitHub login only if the repository needs it   | GitHub (api.github.com)                                                        |
| API requests card              | The requests you write                                                         | The addresses you enter                                                        |
| Database card                  | Your queries and database login                                                | The database server you connect to                                             |
| MCP servers                    | What the AI chat asks the tool to do, after you approve it                     | The MCP servers you configure and start                                        |
| Browser preview                | Normal web requests                                                            | The local web pages you open                                                   |

Zrais does not send data anywhere else.

## Children

Zrais is a developer tool and is not directed at children.

## Changes

If this policy changes, the new version will be published at this address with a new date.

## Contact

Questions about this policy: open an issue at https://github.com/mmtandico/zrais-releases/issues.
