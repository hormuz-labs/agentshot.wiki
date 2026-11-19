# Large videos and transcription

This page describes the resumable speech and playback improvements merged in [PR #134](https://github.com/hormuz-labs/agentshot/pull/134). Check your installed release notes for availability.

## Work on the part you need

When a note concerns a short section, select that timeline range and describe the edit. Bounded transcription can work on that source interval without requiring a full-film transcript first. Searching an entire film still needs full coverage.

Full indexing and range requests share **60-second checkpoints**, with two seconds of context at each edge. Completed chunks are saved atomically. After an interruption, transcription can resume the missing chunks rather than starting over.

Interactive requests are prioritized. Background transcription yields between chunks while a render runs. Source files, models, and recognition settings are included in cache identities, so relevant changes cause new recognition work.

## GPU first, CPU fallback

In automatic mode, the native speech engine tries supported acceleration before CPU:

| Platform | Native backend order |
| --- | --- |
| macOS | Embedded Metal, then CPU |
| Windows / Linux | Optional CUDA sibling, Vulkan sibling, then baseline / CPU |

Vulkan can support compatible NVIDIA, AMD, and Intel GPUs. Selection depends on a working driver and successful model initialization. Failed accelerated attempts fall back. **CPU only** bypasses acceleration, and explicit custom engine choices are respected.

Speech acceleration is separate from video-encoding acceleration; support for one does not imply support for the other.

## What gets reused after an edit?

- Supported cuts, reordering, and muted items can reuse source transcripts when recorded file revisions still match.
- Unsupported audio combinations require listening to the rendered sound.
- Visual-only edits can reuse an unchanged complete AAC audio track.
- Changes to cuts or sound can require a new audio encode. Final output still needs to be written as a complete file.

Heavy footage may also receive a lighter playback preview. Exports use the original footage.

## Measured results

On a Ryzen 9 3900X with a Radeon RX 5500 XT and the Base model:

- A 25.689-second narration/music fixture took **2.72 s on Vulkan** versus **5.13 s on native CPU** in the initial comparison.
- A 10,807-second source resumed from **36 retained checkpoints**, completed the remaining 145 chunks in **19m 30s**, and retained all 181 checkpoints for a **73 ms full cached replay**.

The long source was predominantly timer/music content and produced spurious, repetitive text. That run validates resume behavior, not speech accuracy or a clean full-source transcription time. These figures are specific measurements, not performance promises for other hardware or material.

Chunk boundaries and long silence can change recognized wording. Review captions before delivery. AMD Vulkan was hardware-tested on Linux for this work; NVIDIA CUDA, Intel Vulkan, Windows GPU execution, and Apple Metal need their respective runtime validation.

## Technical references

- [Transcription architecture, tests, and benchmark methodology](https://github.com/hormuz-labs/agentshot/blob/main/docs/transcription-performance.md)
- [Audio reuse across visual edits](https://github.com/hormuz-labs/agentshot/blob/main/docs/render-audio-cache.md)
- [Phone playback and transfer](https://github.com/hormuz-labs/agentshot/blob/main/docs/mobile-media-transfer.md)
