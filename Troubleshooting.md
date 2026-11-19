# Troubleshooting

## Start with the error details

Read the error dialog or the failed step in the conversation. **Show details** contains the technical message. The jobs tray shows progress and errors for exports, previews, downloads, and other long-running work.

| Problem | What to check |
| --- | --- |
| Editing cannot start | Add or check a key under **Settings → Keys**, or sign in for AgentShot credits. |
| Provider rejects a request | Check the error for an invalid key, exhausted credit, or a busy service. Correct the cause and retry. |
| Video cannot be imported | Make sure the file is complete and readable. If necessary, re-export it in a supported format such as MP4. |
| Heavy video plays poorly | Let the background preview-copy job finish. Use **Retry preview** if it fails. |
| Transcription is unavailable | Open **Settings → Tools → Speech recognition** and check the selected engine and required model. |
| Speech acceleration fails | Use automatic fallback or try **CPU only** in builds with the performance controls. |
| Phone cannot connect | Check desktop wake state, **Let my phones connect**, account selection, and Wi-Fi for local code pairing. |
| Phone playback stops offline | Only retained cached blocks are available. Reconnect for missing sections, or save a complete export. |
| An export fails | Check the jobs-tray error and available disk space, then retry. |
| Captions appear twice | Export with captions set to **None** if they are already in the picture. |

## Find your project and history

Choose **File → Show Project in Finder** or **Show Project Folder**. Projects normally live in a `Manul` folder inside Videos, or Movies on macOS. Use **History** in the app to restore an earlier point.

## Check your version

Open **Settings → About** for the installed version and update controls. Compare with [release notes](https://github.com/hormuz-labs/agentshot/releases), especially when a guide describes a recently merged feature.

## Report a problem

Use **Help → Report a Problem** or [open an issue](https://github.com/hormuz-labs/agentshot/issues/new). Include:

- App version and operating system.
- Steps to reproduce, expected result, and actual result.
- The error from **Show details** or the jobs tray.
- For media problems: file format, duration, resolution, and relevant GPU or driver information.
- For phone problems: phone OS and whether the connection is local Wi-Fi or remote.

Remove API keys, pairing codes, and personal details from anything you post publicly. A small sample that reproduces the issue is more useful than a whole private project.

[Full user guide](https://github.com/hormuz-labs/agentshot/blob/main/docs/user-manual.md#10-when-something-goes-wrong) · [support@agentshot.si](mailto:support@agentshot.si)
