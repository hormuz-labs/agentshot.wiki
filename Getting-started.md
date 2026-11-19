# Getting started

## 1. Install the desktop app

Open [the latest release](https://github.com/hormuz-labs/agentshot/releases/latest) and choose your platform:

| Platform | Download or installation route |
| --- | --- |
| macOS, Apple silicon | `AgentShot-arm64.dmg` |
| macOS, Intel | `AgentShot-x64.dmg` |
| Windows 10 version 1903+ / Windows 11, x64 | `AgentShot-windows-x64-Setup.exe` |
| Debian / Ubuntu | `.deb` for your architecture, or the [apt installation instructions](https://github.com/hormuz-labs/agentshot#install) |
| Other Linux | AppImage for x86-64 or arm64 |

On macOS, Homebrew is another supported route:

```sh
brew install hormuz-labs/tap/manul
```

The package name `manul` is retained in some installation commands. Desktop installers include the core media tools; source-build prerequisites are covered in [Development and contributing](Development-and-contributing).

## 2. Connect an AI provider

Open **Settings → Keys**:

- **AgentShot key:** sign in to use AgentShot credits.
- **Your own keys:** add a provider key. Your own keys are used before AgentShot credits.
- **Other providers:** configure a compatible endpoint if you use a company gateway or local server.

Choose the model from the message-box dropdown. For detailed provider setup, see [Set up an AI](https://github.com/hormuz-labs/agentshot/blob/main/docs/user-manual.md#set-up-an-ai).

## 3. Make your first edit

1. Drop a video on the start screen, or click the paperclip to choose files.
2. Type a specific request, such as **“Trim this to the best 30 seconds and add my name at the start.”**
3. Send the message. Follow progress and any questions in the conversation.
4. When the proposal appears, compare **Before** and **After**.
5. Click **Accept** to keep it, or **Reject** and explain what to change.

Your original remains a separate version. Use the version picker or **History** to revisit earlier work.

## 4. Save a finished video

Click **Export** at the top right. Choose the output shape and caption options, then pick where to save the MP4. See [Editing and exporting](Editing-and-exporting).

**Want a guided tour?** Choose **Help → Product Tour**, or open the command palette with **⌘K / Ctrl+K** and search for “tour.”
