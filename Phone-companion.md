# Phone companion

The phone app is a remote for AgentShot's desktop editing engine or a selected cloud worker. Use it to send footage and notes, review proposals, and download exports.

For current installation and build instructions, see [AgentShot mobile](https://github.com/hormuz-labs/agentshot/blob/main/mobile/README.md). Store availability and platform support can differ from the desktop release.

## Connect to your computer

### With the same account

1. On desktop, open **Settings → Mobile** and sign in.
2. Turn on **Let my phones connect**.
3. On the phone, use **Continue with Google** with the same account and select your computer.

### With a pairing code

1. On desktop, choose **Settings → Mobile → Connect without an account → Show a pairing code**.
2. On the phone, choose **Other ways to connect**.
3. Scan the QR code or enter the six-digit code on the same Wi-Fi.
4. If the code expires, generate a new one on desktop.

The current user guide documents away-from-home connectivity and AgentShot Cloud on Android, with iPhone connections on the same Wi-Fi. Consult [the connection guide](https://github.com/hormuz-labs/agentshot/blob/main/docs/user-manual.md#7-on-your-phone) for the supported workflow in your build.

## Review and edit

- Open a project to view its conversation; tap the film strip for full-screen playback.
- Use **Note**, **Box**, or **Range** to attach precise feedback.
- Compare **Before / After**, then **Keep** or **Send back**.
- Open the project menu for **Versions**, **History**, **Transcript**, and **Timeline & mix**.
- After a manual timeline or mix change, use **Render preview** to review the rendered result on the phone.

## Playback, offline access, and exports

Current `main` reads video in on-demand **1 MiB blocks** instead of starting an automatic whole-film download. Playback blocks and pictures share a **2 GiB cache**.

Cached sections can play offline while retained in the cache. Uncached sections need a connection to the computer or worker hosting the project; opening a film once does not guarantee that the whole film is available offline. A new render has a new revision and may need new blocks. This is the precise offline behavior for block-cache builds, including where older guides describe films as “kept on the phone.”

**Export film** renders on the connected computer or worker, downloads the complete result, and opens the phone's share sheet. Save it to Files or your preferred app if you want a durable copy. Export downloads are separate from the playback cache.

Details: [phone media transfer](https://github.com/hormuz-labs/agentshot/blob/main/docs/mobile-media-transfer.md).

## Connection trouble

For a desktop connection, keep the desktop awake with AgentShot running and phone access enabled. For initial code pairing, confirm both devices are on the same Wi-Fi. Try reconnecting or generating a fresh pairing code. When using AgentShot Cloud, the selected cloud worker hosts the project instead, so your personal desktop can be off. Use **Retry preview** after playback fails or the film changes.

[More troubleshooting](Troubleshooting)
