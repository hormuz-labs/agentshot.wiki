# Editing and exporting

## Give precise notes

| Goal | Example |
| --- | --- |
| Clean up speech | “Cut the ums, false starts, and long pauses.” |
| Make a short | “Find the strongest 30 seconds and make a vertical Short with captions.” |
| Add a title | “Put my name on screen when I introduce myself.” |
| Adjust music | “Keep the music quieter while I speak.” |
| Use a project file | “Put @logo.png at the bottom right.” |

Use **Note** (`N`) for the current moment, **Box** (`B`) for an area of the picture, or drag a timeline range before sending your instruction. Single-key shortcuts work when you are not typing in a text field.

![A box note and its before-and-after result](https://raw.githubusercontent.com/hormuz-labs/agentshot/main/docs/point.webp)

## Review and revise

- Compare **Before** and **After** when a proposal is ready.
- **Accept** keeps it as a new version; **Reject** lets you ask for another approach.
- Use the version picker to switch between kept versions.
- Open **History** to inspect previous changes and restore a point in the project.
- Click **Stop** in the message box if you need to stop the agent.

## Make a manual adjustment

The timeline supports splitting, moving, removing, and reframing clips. Titles and motion clips have their own on-picture editing controls. **⌘Z / Ctrl+Z** undoes a timeline edit.

Manual changes can play from the edited pieces on desktop. Click **Save as version** to render them as a version; exporting also renders the edited timeline.

See the [timeline guide](https://github.com/hormuz-labs/agentshot/blob/main/docs/user-manual.md#5-the-timeline-and-manual-edits) for individual controls.

## Export a video

Open **Export**, **File → Export…**, or **⌘E / Ctrl+E**.

| Output | Typical use |
| --- | --- |
| Original | Keep the film's dimensions |
| 16:9 · 1080p | Websites and landscape video |
| 9:16 · 1080×1920 | Shorts, Reels, and TikTok |
| 1:1 · 1080×1080 | Square posts |

When changing the shape, choose **Blurred fill** or **Crop to fill**. Caption choices are **None**, **In the picture**, and **Separate .srt**. If captions are already part of the picture, select **None** to avoid adding a second set.

For corrected wording or styled captions, give a chat instruction. The optional **Whisper Large-v3** download supplies a separate higher-accuracy export transcription; it does not replace the Base editing transcript.

## Continue in another editor

Choose **Export for another editor** for a timeline handoff with its footage. Open the `.fcpxml` in Final Cut Pro or DaVinci Resolve, or the Premiere `.xml` in Premiere Pro. Follow the included `How to open.txt`. Cuts remain trimmable; titles and motion graphics transfer as rendered video files.

[Full export reference](https://github.com/hormuz-labs/agentshot/blob/main/docs/user-manual.md#6-export)
