---
name: <format>-edit            # kebab-case, e.g. podcast-longform, product-ads, interview-clips
description: "Edit <what this format is> in Premiere: <frame size>, <the two or three things that make it different>. Loads hydra-video-editor first."
---

# <Format name> (<aspect ratio>, <frame size>)

**Load `hydra-video-editor` first** and read the edit log it points to; this file adds only what is specific to <format>. <One line on what the creator wants from this format and who finishes it.>

## 1. Where things live

| What | Path (under `<DRIVE>/…/`) |
|---|---|
| Jobs | |
| Templates / hero assets (read-only) | |
| Brand GFX (intro, end card, logos, subscribe) | |
| Music bed | |
| Footage conventions | |

- Source media conventions (camera + recorder, sync offset, screenshots naming, b-roll folders).
- Project bins.

## 2. New job setup

1. Copy the template project, Save As `<naming rule>`.
2. Import into bins.
3. Assembly sequence (what's on V1/A1/A2).
4. Main sequence: **W×H, fps**, audio. Naming rule for sequences.

## 3. Recipe

**Transcribe / pick takes**: what to keep, what to cut, pacing target.

**Cut points and build**: how V1/A1 is built; dissolves.

**Overlays**: layout rules with exact Scale / Position numbers in sequence pixels, by asset shape. Where the host sits; where graphics go; punch-in rules.

**Brand GFX**: intro and outro steps, transitions.

**Music**: level, timing, fades.

**Markers**: colours and names.

**Audio pass**: what differs from the core audio pass, if anything. The limiter rule (core section 9) is never overridden here.

**Verify before reporting**: re-transcribe, contact sheet, `check_offline_media`, save.

## 4. <Format> preferences (on top of the core list)

- One line per preference, with the date and the creator's words when they gave them.

## 5. Finish-quality checklist

Numbered list of what a human editor had to fix on this format's first jobs. Empty until the first finished job is studied (core section 4, "Learning from a finished timeline").

## 6. First-cut gate (optional)

Once a format has been through a round or two of review notes, turn the notes into checks that run before the first upload, grouped by kind (words, frames, clips, graphics, audio). See `example-lsn-longform` section 6.

## 7. Delivery

- Frame.io preset for this frame shape; where exports go; anything the core delivery section doesn't cover.
