# Hydra Video Editor

A skill structure for editing video in Adobe Premiere Pro with Claude (Cowork / Claude Code) that keeps getting better instead of resetting every session.

Built and used on Longevity Science News. Claude does the rough cut (take selection from the transcript, graphics placed on the spoken beat, intro/outro, music, markers, audio pass, Frame.io delivery); a human editor finishes the last 10 %.

Formerly published as the **Video Editor Hivemind**. Same idea, new name: one shared body, one head per format.

## The idea

One **Hydra** base skill holds everything that is true for every video you cut: tool gotchas, delivery, QA, your standing preferences, and a learning loop. One **format** skill per kind of video (a 16:9 episode, a vertical short, a podcast, an ad) holds only what is different about that format: frame size, layout numbers, pacing, brand assets. Format skills load the base first, so anything that lands in it is live in every format the next time it runs.

Why it matters: every show or format you edit with Claude needs its own skill, with its own branding, animation, length, colors and footage. Without a shared structure, every new skill you find on X has to be rebuilt into each of them. With Hydra you add it once and each format picks up the parts that apply to it.

Three habits make it compound:

1. **A living log on your drive.** Skills can only change through a review card, so every lesson (a correction, a tool failure, a workaround, a preference) is appended to a plain markdown log the moment it happens, tagged with the skill it belongs to. Every session starts by reading the log. Periodically the log is folded into the skill files.
2. **A capabilities index in the base.** It ships with the Premiere bridge, Frame.io delivery, QA and a motion, 3D and audio toolkit (Remotion, Manim, Blender MCP, Three.js, Lottie, WhisperX, FFmpeg and more). Knowing a tool exists is not the same as reaching for it at the right step. Every capability gets a row saying when to use it, and every new one triggers a walk through the format recipes to leave a pointer where it changes a step.
3. **One-way inheritance.** Base → format, never format → format. New formats start from the blank template, not from a copy of an existing one.

## What's here

```
skills/
  hydra-video-editor/      the shared base every format loads first
  format-template/         blank format skill to copy
  example-lsn-longform/    a real 16:9 episode skill, paths and accounts generalised
  example-lsn-shorts/      a real 9:16 shorts skill, paths and accounts generalised
log/
  Edit-Log.md              starter log with the line format
```

## What's new since the Hivemind version

In the base skill:

- **One audio rule for every format.** A Hard Limiter at −8 dB on every voice track and on the Mix, nothing on music or SFX tracks.
- **Framing rules.** One fixed scale and position per framing of a camera setup, punch-ins scaled about the eyes, and graphics kept as separate editable layers instead of baked into a flat video.
- **Foundational producer knowledge** (section 13): what decides a cut, a sound-first build order, pacing, motion and sound rules for jobs with no script or settled format. A format's own rules always come first.
- **More tools in the index**: open-licence asset search, match cuts from public-domain images, reversing a reference video into editable code, films built in code (cinecode), a free editor Claude can drive (FilmCraft), a style and reference library.
- **More bridge and computer-use lessons**: 4K export behaviour, XML rebuilds, Premiere 2027, Track Mixer inserts, Photoshop by script.
- **Delivery discipline**: no review link goes out with loose ends.

In the LSN long-form example: a first-cut gate (20 checks built from two rounds of review notes), the 4K final and the publish copy (description, tags, info cards).

## Install in 5 minutes

**1. The skills (copy and paste).** Open any `SKILL.md` in this repo, paste it into Claude and say "save this as a skill"; Claude offers a card to save it. In Claude Code, drop the folders into `.claude/skills/`. Start with `hydra-video-editor` and `format-template`.

**2. The Premiere bridge (the one real install).** Hydra drives Premiere through the open-source [leancoderkavy/premiere-pro-mcp](https://github.com/leancoderkavy/premiere-pro-mcp) (MIT): a local MCP server plus a CEP panel inside Premiere. If you already have it, skip this.

```
npm install -g premiere-pro-mcp
premiere-pro-mcp --install-cep      # quit Premiere first
premiere-pro-mcp --doctor
```

Then add the server to your client. Claude Desktop: Settings › Extensions › Advanced settings › Install Extension (the `.mcpb` bundle from the bridge repo), or add `{"mcpServers":{"premiere-pro":{"command":"premiere-pro-mcp"}}}` to `claude_desktop_config.json`. Claude Code: `/plugin marketplace add leancoderkavy/premiere-pro-mcp` then `/plugin install premiere-pro@premiere-pro-mcp`. Restart Premiere, open Window › Extensions › MCP for Adobe Premiere Pro, start a new Claude session.

The base skill checks for the bridge on first run and walks you through this if it's missing, so you can also just paste the skills and ask Claude to edit something.

**3. Panels with no API** (Animation Composer, Essential Sound, Track Mixer, the Frame.io panel) are driven with computer use. Claude asks for app access the first time it needs it.

## Setup, the rest

1. Make a `Hydra Video Editor` folder on the drive your footage lives on, put `log/Edit-Log.md` in it, and set its path in `hydra-video-editor` section 0.
2. Copy `format-template` to a new skill per format you cut. Fill in only what is different about that format. Leave the examples as reading material.
3. Replace every `<DRIVE>`, `<channel>`, `<main display name>` placeholder, and rewrite base section 9 (preferences) in your own words. Keep the audio rule at the end of it.

## Credits

Hydra keeps its sources. The craft rules in section 10 come from Jonah Blake's Creator Edit Playbook (https://x.com/jonahblake/status/2114742030434013281). The motion, 3D and audio toolkit was seeded from @e1genqq's list of open-source tools, the style library from @theozguratillay's list of repos, the code-film notes from `sarpstar/cinecode`, the match-cut method from @simplifyinAI, and the flow lessons in section 13 from a thread by @beegnyc and the tutorials it points to. Save your own copies of those posts next to your log; none of them is reproduced here.

## Licence

MIT for the skill files. Your log, your footage and your preferences stay yours.
