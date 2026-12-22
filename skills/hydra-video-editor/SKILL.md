---
name: hydra-video-editor
description: "Hydra Video Editor, the base skill for every Claude-driven video edit in Premiere Pro, in any format: learning loop and edit log, capabilities index, standing rules, Frame.io delivery, b-roll sourcing, Animation Composer, Premiere bridge and computer-use gotchas, motion/3D/audio toolkit, borrowed craft rules, foundational producer knowledge for unscripted work. Every format skill loads it first; load it directly for any editing question."
---

# Hydra Video Editor (Premiere Pro)

"Hydra" is the name of this editing system (formerly published as the Video Editor Hivemind): one shared base, one head per format.

Base layer for all of the creator's Claude-driven edits, whatever the format. Format skills (`example-lsn-longform`, `example-lsn-shorts`, your own) load this file first and add only their own layout, pacing and assets. A rule lives in exactly one place: general rules here, format rules there.

The first version of this file was seeded by scouring X for the best and most-shared Claude video-editing capabilities and folding them in. Step 6 of the learning loop is how that keeps happening: every new capability the creator sends lands here once and cascades to every format.

## First run: check the bridge before anything else

These skills drive Premiere through the open-source **leancoderkavy premiere-pro-mcp** (a local MCP server plus a CEP panel inside Premiere; MIT; https://github.com/leancoderkavy/premiere-pro-mcp). On the first run in any session, before touching the timeline:

1. Check whether Premiere bridge tools are present (`verify_premiere_connection`, `get_premiere_state`, or any `premiere-pro` tool). If they are, carry on.
2. If they are not, **stop and walk the creator through the install**, step by step, and don't pretend to edit without it:
   - `npm install -g premiere-pro-mcp`
   - quit Premiere fully, then `premiere-pro-mcp --install-cep`
   - `premiere-pro-mcp --doctor` to check the setup
   - add the server to the client: Claude Desktop → Settings › Extensions › Advanced settings › Install Extension (the `.mcpb` bundle from the repo), or `claude_desktop_config.json` with `{"mcpServers":{"premiere-pro":{"command":"premiere-pro-mcp"}}}`; Claude Code → `/plugin marketplace add leancoderkavy/premiere-pro-mcp` then `/plugin install premiere-pro@premiere-pro-mcp`
   - restart Premiere, open Window › Extensions › MCP for Adobe Premiere Pro, start a new Claude session, then come back here.
3. Panels with no API (Animation Composer, Essential Sound, Track Mixer, Frame.io) use computer use; ask for app access the first time it is needed.

## 0. The learning loop (the creator's standing instruction)

> "every time you learn something new, permanently add it to the skill." (the creator, 2026-10-21)

Skills can't be edited silently; every save goes through a review card. So the permanent memory between skill versions is a **living log in the Hydra folder on the creator's drive**:

**`<DRIVE>/Hydra Video Editor/Edit-Log.md`**
From `device_bash` it's usually `"$HOME/mnt/<drive>/Hydra Video Editor/Edit-Log.md"`. Run `ls $HOME/mnt/` first, because the mount name can differ. If the drive isn't connected, request `<DRIVE>` with `device_request_folder_access`. Never reconstruct lessons from memory.

**Optional team copy.** If a second copy of the Hydra folder is kept on a team drive so other editors can read it, the two don't sync on their own: write to the master first, then copy the same change to the team copy in the same step (for the log, append the same lines to both). If the team drive isn't connected, say so and catch it up next time.

1. **At the start of every editing session**, `cat` the whole log with `device_bash`, before touching Premiere. Its lessons override every skill file wherever they conflict, because they're newer.
2. **The moment I learn something, append it.** Don't wait for the end of the session, because it may get compacted. Something counts if the creator corrects me, a tool fails in a new way, a workaround works, I find a new convention, or the creator states a preference. One line per lesson, tagged with the skill it belongs to:
   `- YYYY-MM-DD [skill/area] lesson — source (the creator said / observed in J##)`
   Skills: `core`, `longform`, `shorts`, or a new format's name. Areas: setup, cut, broll, gfx, transitions, audio, markers, export, bridge, computer-use, preference.
   Append with `cat >> "…/Edit-Log.md" <<'EOF' … EOF`. Never rewrite history. If a lesson was wrong, add a dated correction.
3. **Where a lesson goes.** Bridge, computer-use, Frame.io, Animation Composer, QA, playbook rules and the creator's general preferences → `core` (this file), so every format inherits it. Frame size, layout numbers, pacing, brand assets, recipes for one kind of video → that format's skill. A format-level trick that turns out to be general gets **promoted**: add it here and delete it from the format file on the same fold.
4. **Fold the log into the skills.** At the end of a working session with new lessons, or when the creator asks: propose an updated full SKILL.md with `propose_skills` (kind improvement) for each skill that has new lines (`hydra-video-editor`, each format skill, …). Then append `- YYYY-MM-DD folded into <skill> vN (lessons up to here)` to the log. Tell the creator in one line which cards are waiting; on a phone, cards don't render, so say they're for the desktop.
5. **After a human editor finishes a job**, study the finished timeline itself, not just the export (section 4, "Learning from a finished timeline"), and turn every difference into a log line.
6. **Integrating a new capability the creator sends** (an X post, a repo, a skill, a tool). Standing job, no need for the creator to specify where it goes:
   1. Pull the full text/code down and save it verbatim to `Hydra/<slug>.md` (or a folder; see section 3 for the `Hydra/` path) so nothing is lost if the post disappears. X blocks fetches from the sandbox: use the browser on the creator's machine.
   2. **Judge it against every format, current and plausible** (long-form, shorts, ads, product spots, explainers, podcast clips…), never only the job in hand. Then sort it: a **tool or method** (bridge command, QA script, model, Frame.io trick) or a **craft rule that applies to every format** → core. A rule for **one frame shape or one kind of video** → that format's skill; say which one was picked so they can overrule it. A **paid service, not a skill** → one log line, nothing else.
   3. Add a row to the **capabilities index** (section 1) saying when to reach for it. Knowing it exists is not the same as using it at the right step.
   4. **Walk every format recipe once** and, at each step the capability changes, add a one-line pointer to the core section (never a copy of the method). If no step changes, say so and leave the recipes alone.
   5. Propose the cards (core, plus each format touched), append the log line, tell the creator what landed where.

## 1. The skill family

This file is the **base**. It holds everything that is true no matter what is being cut. Format skills load it first and add only what is different about their format:

| Skill | Use it for |
|---|---|
| `example-lsn-longform` | Longevity Science News 16:9 episodes: J-job setup, A-roll rough cut, news-anchor graphics layout, intro/outro GFX, music, finish checklist, first-cut gate, publish copy |
| `example-lsn-shorts` | 30–60 s vertical (9:16) shorts cut from an LSN long form |
| (yours) | one file per format you cut: a two-person podcast, a single-feed call recording, ads, a second channel… Start each from `format-template` |

When the creator asks for an edit, pick the format skill, load it, and it will tell you to load this one. For bridge installs and general Premiere/AE scripting, also load `adobe-premiere-after-effects`.

**Capabilities index.** One row per capability, with the moment to reach for it. A new format built from the template inherits this awareness, not just the methods. Add a row every time something new lands.

| Capability | Reach for it when | Where |
|---|---|---|
| Premiere bridge (leancoderkavy MCP) | Anything the timeline can do by API: cuts, inserts, Motion, markers, exports, review frames | section 7 |
| Computer use on Premiere | Panels with no API only: Animation Composer, Essential Sound, Track Mixer inserts, Frame.io V4 panel, native modals | section 8 |
| Transcript → timeline map | Picking takes, placing stills on the spoken beat, finding shorts, verifying a cut | format recipes |
| Word-level transcription (sherpa-onnx parakeet + silero VAD) | Any job needing word times when no transcript exists; models download from github.com/k2-fsa/sherpa-onnx/releases, ~10× realtime on the sandbox | your podcast format skill |
| Speaker-switch map for a single-feed call recording (Meet/Zoom speaker view) | A podcast arrives as one recording that already cuts between people: frame-accurate cut list, 1-frame glitch patching, per-shot face/eye framing | your podcast format skill |
| Chrome single-zoom screenshots | Website plates: one `zoom` of the 16:9 viewport with `save_to_disk` at scale 1 gives a 1456×820 PNG; hide overlays with JS, never click consent | your format skill |
| Frame.io V4 panel | Every delivery and every revision round; reading the review notes | section 4 |
| Internet Archive / source-video stills | A beat needs footage or a picture the job folder doesn't have | section 5 |
| Open-licence asset search (cinecode `asset_search.py`) | A beat needs a photo, artwork, archive clip, stock video, CC0 sound effect, HDRI or released music track, and you want the licence logged the moment it downloads | section 5 |
| Animation Composer Zoom In/Out | Into and out of brand GFX and other hard visual breaks | section 6 |
| Creator Edit Playbook (claims.md, no-flicker, QA pass, thumbnails, titles) | Before graphics (claims), before calling a cut done (QA), when asked for thumbnails or copy | section 10 |
| Independent reviewer agent | Every final, before delivery: a fresh agent grades against the format's checklist | section 10 |
| Face detect on exported frames | Any reframe (shorts, punch-ins) to confirm where the face landed | section 7 |
| Remotion + Remotion Skills (official agent skills) | Programmatic or data-driven motion graphics: animated charts, lower thirds, kinetic captions, end cards, templated versions of one spot | section 11 |
| Manim | Animated diagrams, equations, step-by-step explainers that draw themselves | section 11 |
| Anime.js / Motion | Web-style UI animation: app or website demos, layout transitions, animated interface mockups | section 11 |
| Lottie | Lightweight vector animations (icons, stickers, logo stings) that play in Remotion and come out of AE via Bodymovin | section 11 |
| Blender MCP | Real 3D: product shots, logo reveals, 3D scene blocking driven by Claude | section 11 |
| Three.js stack (three.js, GPU pathtracer, postprocessing, three.quarks, Jolt) | Browser-rendered 3D with realistic light, bloom/DOF/grade, particles, physics, rendered through Remotion | section 11 |
| Tweakpane | Live sliders while designing a 3D or motion scene with the creator watching | section 11 |
| ComfyUI | Generated b-roll, backgrounds, textures, plates. Never the creator's likeness | section 11 |
| CosyVoice | Multilingual voiceover and localized versions. Never a clone of the creator's voice | section 11 |
| librosa | Beat maps for music-synced cuts or animation outside Premiere (inside Premiere use the bridge's `detect_beats`) | section 11 |
| WhisperX | Caption-grade word timing: .srt files, kinetic text, word-accurate cut points | section 11 |
| OBS Studio | Screen capture for tutorials, demos, software walkthroughs | section 11 |
| LosslessCut / `ffmpeg -c copy` | Trimming huge raw files before import without re-encoding | section 11 |
| FFmpeg | Encoding, delivery, loudness and QA checks | section 11 |
| Style and reference library (8 repos: style catalogs with prompts + code, example archives, case studies) | Before designing any motion graphic, animated sequence or a new format's look: pick a proven style and adapt it instead of starting from a blank prompt | section 11 |
| Reverse a reference video (free, our own tools) | The creator sends a video they like and wants an editable version, or the same feel in one of their formats | section 12 |
| Match cut from public-domain images | A hook, transition or montage beat wants a fast run of different objects that share one shape (circles, faces, doors, hands), with no stock fees | section 5 |
| FilmCraft (free open-source editor with its own MCP server) | Someone has no Adobe or Resolve Studio licence, or a job needs a free editor Claude can drive live. Alpha: rough cuts only, never a deadline job. Not yet tested here | section 7 |
| cinecode (MIT kit: films built entirely in code) | A piece or insert with no camera footage: an animated explainer segment, a code-built cold open, an ad spot, a music-video sequence; also its camera-move and typography vocabularies and its QC checks when designing any motion piece | section 11 |
| Foundational producer knowledge: flow across cuts (22 tutorial lessons on pacing, motion, sound and holds) | A job with no script or settled format, where Claude is asked to make the production choices. A built-out format's own rules come first | section 13 |

**Inheritance runs one way**: every format skill loads this file; no format skill is built on another one. **New format**: start from the blank `format-template` skill (sections: where things live, job setup, recipe, preferences, finish checklist, delivery), fill in only what is different about that format, propose it as a new skill, and add a row to the table above. Never copy content from one format skill into another; if a rule applies to both, it belongs here.

## 2. Standing rules

Everything runs on one editing Mac (**Premiere Pro 2027**, bundle `com.adobe.PremierePro.27`). Every new job is edited in the current version unless the creator says to use another one for that job. A job that was already started in an older Premiere (2026, `com.adobe.PremierePro.26`) is finished in that version, so it never gets converted partway through: a project saved in 2027 can't be opened in 2026 again. Don't open anything in a Beta. Before any edit, run `get_version_info` and confirm the bridge reports that job's version. If it shows the wrong one, stop and ask the creator to close the other Premiere, rather than quitting it yourself. Footage and projects live on a shared drive, `<DRIVE>/` below. Claude's shared editing outputs (log, playbook, shared tool code) go in `Hydra/` (section 3). Anything made for one job goes in that job's own folder.

- **Ask before creating any folder on the drive.** Name the exact path and wait for the creator's yes, every time, so they know where things go. Editing-system material goes in `Hydra/`, job material in that job's own folder.
- **Everything that belongs to a job lives inside that job's folder.** Per-job code, generators, timeline XML, scratch files, logs and notes go in `<job>/Projects/_claude-work/`. Only tools shared across jobs live in `Hydra/<tool>/`. Creating `_claude-work` is still a new folder: ask first.
- **Never modify past jobs, templates or hero assets.** They are read-only. To learn from an old project, open a copy or unzip the `.prproj` (gzip XML) and parse it. In the first session the creator said: "Work read-only first and never touch my real projects." Leave footage where the creator put it unless they say otherwise.
- **Never save over a project a human editor may also have open.** If Save pops "Project Modified – the file has been modified since last save", Cancel it (native modal: needs full-screen control) and `save_project_as` to a new name (the creator: "Save as a new project and just add 'shorts' to the name").
- Do the read-only handshake before any edit: `verify_premiere_connection`, `get_premiere_state`. Confirm the project path and the active sequence.
- **Save after every step**, and say so when a step is done and saved. The creator switches projects or models at those points ("tell me when you're done with this step and you've hit save").
- Don't keep a reference project open once its structure is captured; the creator closes it.
- **Monetization is the creator's decision.** Assume a video is not monetized unless they say so; licence or rights checks that only matter for monetized work apply once they mark a piece monetized (a format skill can set its default).
- Scratch files go in `<job>/Projects/_claude-work/`. `rm` isn't allowed on the drive, so tell the creator it can be deleted at the end.
- Report briefly: what changed, where it is on the timeline (timecode), that it's saved, and anything that still needs a human listen.

## 3. Where things live (shared)

`Hydra/` = `<DRIVE>/Hydra Video Editor/` (VM `$HOME/mnt/<drive>/Hydra Video Editor/`). Each kind of Claude output gets its own named folder, separated by what it is for; Hydra is the editing one.

| What | Path |
|---|---|
| Edit log | `Hydra/Edit-Log.md` |
| Creator Edit Playbook (Jonah Blake, your saved copy) | `Hydra/creator-edit-playbook.md` (section 10 has the parts that apply) |
| Premiere bridge install kit | wherever you keep it on `<DRIVE>/` |
| Blank format-skill template | the `format-template` skill |
| Per-job code, XML, scratch | `<job>/Projects/_claude-work/` |
| Shared tools | `Hydra/<tool>/` |

Format-specific paths (job folders, hero assets, bins) live in the format skills.

## 4. Review notes and delivery (Frame.io)

**Frame.io notes come back as markers.** The creator's review comments arrive on the timeline as markers named after the reviewer (color 5). At the start of any revision pass, `list_markers`, and treat every one as a to-do. Green (color 0) markers are chapters; ignore unnamed ones. Check the marker times against the current cut length: they were written against a specific upload, and a lift applied since shifts everything after it.

**Learning from a finished timeline** (how the long-form finish checklist was built):
1. `get_full_sequence_info` one track at a time (`track_type` + `track_index`, `clip_limit` 200); big results are saved to a file, so parse them with a short python script.
2. `get_effect_properties` Motion on a few representative clips per layout.
3. `export_frame` at 20–25 beats into `<job>/Projects/_claude-work/review/` (`mkdir -p` first), build one contact sheet on the Mac with PIL (composite over black), stage that one jpg and look at it.
4. Timeline screenshots: drag the bottom scrollbar handle to scroll, its end handle to zoom, then `computer_app_zoom` on the track area.
5. Log every difference, then fold.

**Where uploads go.** Keep everything in ONE Frame.io project, with a folder per show or client and a subfolder per job where a client has several. Pick the job's folder in the Upload Location picker (pencil → the project › expand the tree; children load after ~2 s). Create missing folders in the Frame.io web app. Review uploads come out of Frame.io once the notes are implemented; deleted items sit in Recently Deleted for 30 days (they may still count against storage). On the free Frame.io for Adobe Creative Cloud plan (100 GB, up to 5 projects, 2 members, 1 workspace), Settings › Usage shows live storage; check it before a big upload (a 63-min 16:9 cut at 1080p HD is ~9.6 GB).

**Export straight to Frame.io** (Premiere 26.5):
- Export mode has **no** Frame.io destination, and Window › Frame.io is greyed out while in Export mode. Go to **Edit** mode, then `computer_app_menu` `["Window","Frame.io","Frame.io V4"]`.
- In the panel's **Sequences** tab, click the purple **+** next to Share. The "Export to Frame.io" dialog has: Name, Upload Location (pick the job's folder in your project), Range, Preset (High Quality 1080p HD, H.264 20 Mbps), Upload Markers as Comments (on), Save a Local Copy (off).
- **Range defaults to "Sequence In / Out"** and showed 00:00:00:00. Switch it to **Entire Sequence** and check the footer duration matches the cut before clicking Export.
- Premiere encodes itself (not Media Encoder) and shows "Encoding" then the upload in the panel. The asset then appears in the Browse tab under your project, in the folder picked.
- To see live notes: Sequences tab → the linked asset → its comment list; clicking a comment jumps the playhead.
- **Reading the real notes.** Frame.io → timeline marker sync is unreliable across several sequences (one short's sequence showed another short's notes), and Gmail digests carry no comment text. Read notes in the panel: Browse → double-click the asset → "All comments". Comment timecodes are source TC; subtract the clip's start TC shown in the player. Notes left from a second account arrive as markers with that account's name; treat them the same way.
- **Revision rounds (version stacks).** With the revised sequence active, the Sequences tab shows "Current Sequence Asset"; its **+** opens Export to Frame.io with **Add to Version Stack** on, so the upload lands as v2 on the same asset and keeps the comment thread. Turn **off** "Upload Markers as Comments" on revisions or the old note markers come back as duplicate comments. Loop per sequence: `set_active_sequence` (bridge) → wait for the panel to switch → + → check name and duration → Export. Four shorts took ~12 min.
- **Batch uploads** (first delivery): the + always exports the ACTIVE sequence, so loop `set_active_sequence` → + → Export; the dialog remembers Range and Preset, and the panel queues them (badge count on the Sequences tab). Uploads run ~3 at a time and the last few % sit for minutes. Pick the preset by frame shape: 16:9 → High Quality 1080p HD; anything else → **Match Source - Adaptive High Bitrate** (15 Mbps; the 1080p preset letterboxes, "Medium" is only 2 Mbps). Share: Frame.io web → project → select all → Create Share Link.

## 5. Finding b-roll, photos and music

**Internet Archive (free, no API key)**: 17M+ films and 14M+ audio recordings. Flagged by the creator on 2026-10-22.
- Collections worth searching:
  - `prelinger`: about 10,000 public-domain stock films. Good for vintage lab, hospital, "future of medicine" and science-reel b-roll.
  - `78rpm`: 187,000 old records, for period music under comedic beats.
  - `etree`: 300,000+ live concert recordings.
- Search: `https://archive.org/advancedsearch.php?q=collection:prelinger+AND+(laboratory)&fl[]=identifier,title,year&rows=50&output=json`
- File list: `https://archive.org/metadata/<identifier>`. Download: `https://archive.org/download/<identifier>/<file>`. Prefer the `.mp4` derivative.
- Docs: https://archive.org/developers/
- Download on the Mac with `device_bash` + curl into `<job>/Assets/Footage/Research B-roll/`, if archive.org is on the egress allowlist. Otherwise use Chrome.
- **Check the rights line** (`licenseurl` / `rights` in the metadata) on every item before it goes in a monetized video. "Public domain" on archive.org is only as good as the uploader.

**Open-licence asset search (cinecode's `asset_search.py`, MIT, Python standard library only)**. Added 2026-11-07 from sarpstar/cinecode.
- One command searches Wikimedia Commons, Art Institute of Chicago, Cleveland Museum, The Met, Rijksmuseum, NASA, Poly Haven (HDRIs, textures), Internet Archive (music, recordings, films), Openverse and Pixabay (needs a free key) side by side, about 30 s max. Keeps only CC0, public domain, CC BY, CC BY-SA and the Pixabay licence; drops everything else.
- `python3 asset_search.py search --q "<subject>" --type image|video|sound|music|hdri --out research/<name>`, then look at the one contact sheet `research/<name>/sheet.jpg`, then `fetch --results research/<name>/results.json --pick N --dest <job>/Assets/...`. Every fetch writes a licence row: keep it with the job, it is the rights record if the creator marks the piece monetized.
- Kenney CC0 sound effects come through its `sounds.py`.
- Get it: `git clone https://github.com/sarpstar/cinecode.git` (or pull just `scripts/asset_search.py` and `scripts/keys.py`) into the sandbox or the Mac, run from outside the clone dir. Some sources may be off the Mac's egress allowlist; the sandbox then runs the search and the picks are committed to the job folder.
- FilmGrab results are mood-only (copyrighted film stills): never in a frame.

**Match cut from public-domain images** (added 2026-12-02 from @simplifyinAI; verbatim thread in `Hydra/simplifyinai-match-cut-2026-11-30.md`; not yet built here, so log what works on the first one).
- What it is: 10 to 40 different images of things that share one shape, each held 3 to 6 frames, with the shape at the same centre and the same size in every frame so the eye reads one object changing.
- Sources, public domain or CC0 only: Wikimedia Commons, Europeana, Internet Archive, Library of Congress, Smithsonian Open Access, Rijksmuseum, The Met, New York Public Library, NASA Image Library, National Gallery of Art. Use `asset_search.py` above for the ones it covers and the museums' own open-access search for the rest. Check the rights line on every item and keep the licence rows with the job.
- Build: detect the shape in each image (circle: Hough or contour fit; face: the face detect in section 7), scale and translate so centre and size match a target, pad or crop to the sequence frame, write a numbered PNG run, encode with FFmpeg at the sequence frame rate, import as one clip. Order by colour or brightness so the run flows.
- Check on a contact sheet before import: the shape must not drift or pulse. Drop any image where the fit is loose. Code goes in `<job>/Projects/_claude-work/`.
- For a graphic that goes on screen as evidence, the usual rule still holds: what the image shows must match what the script says at that beat.

**Stills from a source's own video** (when a script beat needs a picture, not a screenshot of words):
- Example: Google's VERID robot-lab video.
- The sandbox and Mac proxies may block the media host. Open the `.mp4` URL directly in Chrome; it's then same-origin, so a canvas isn't tainted.
- In `javascript_tool`, seek a `<video>` to each time, `drawImage` onto a 1920×1080 canvas, `toBlob`, and click an `<a download>`. The files land in **~/Downloads**.
- Build a thumbnail contact sheet first and pick frames with no on-screen captions.
- **Preference**: when the creator asks for photos, just hand over the files; they drop them in themselves. Don't build `.command` scripts or drive Finder for it.

## 6. Animation Composer (Mister Horse) transitions

AC has no scripting API, so use **computer use** on its panel. The panel is a tab in the top-middle group, next to Effect Controls / Effects / Properties.

- **Browse**: Transitions › Camera › Zoom holds **Zoom In** and **Zoom Out**. Camera also has Blurs & Fades, Pan, Rotate, Shake, Zoom & Rotate. Other transition groups are Glitch, Light Leaks and Shapes. Click a folder name to load its previews on the right, and scroll the preview pane to find the preset.
- **Never type into the AC search box in background mode.** The text doesn't land in the field and goes to Premiere as shortcuts instead (Z, O, M…). Browse the folders.
- **Apply**:
  1. `set_playhead_position` exactly on the cut. Use the full-precision edit time from `get_full_sequence_info`.
  2. `deselect_all_clips`.
  3. **Double-click** the preset thumbnail.

  AC puts "Graphic" adjustment clips on the first free tracks above and adds a track if needed (on one job: V3 + a new V4). That's 2 clips per track, straddling the cut:
  - Zoom In: −0.25 s / +0.50 s.
  - Zoom Out: −0.25 s / +0.71 s.

  "Add sound" (bottom of the panel) is off by default. Leave it off unless asked.
- **Remove** a transition: run `remove_from_timeline` (ripple false, include_linked false) on each of its Graphic clips (4 for one transition on V3+V4).
- **After applying**, Premiere's main window can drop out of `computer_app_list_windows`. Only an off-Space "Save Project" / "Import Files" window shows. Fix it with `computer_app_bring_to_current_space` on that window, then list windows again.
- **Verify**: export one frame on each side of the cut and check the zoom-blur renders. Each AC graphic carries a hidden "If the transition isn't working, visit misterhorse.com/help/pcadj" text. If that text shows in a frame, the transition didn't render.
- **Premiere 2027**: Window > Extensions > Animation Composer opens a floating window on the second display (over the Program monitor); it is not in `computer_app_list_windows`, so it needs full-screen control. `computer_switch_display` to that display, expand Transitions > Camera, click Zoom, then per transition: bridge `deselect_all_clips` + `set_playhead_position` on the cut, double-click the thumbnail, check the Graphic clips with `get_sequence_structure`.
- In XML, AC transitions show up as "Mister Horse Adjustment" graphics carrying Transform / Mirror / Directional Blur effects. AC's whoosh SFX (e.g. "Transition Complex 14") only goes in if asked.

## 7. Bridge gotchas (leancoderkavy premiere-pro-mcp, CEP)

- Pass `expected_project_path` and `expected_cep_target {"backend":"cep","sequence_id":…}` on **every** call. Also pass `sequence_id` where the tool takes one. The active sequence can silently flip (e.g. to Assembly).
- After any failed or unknown result, run `inspect_operation_recovery`. Its output is large, so read the saved file with jq. Then `acknowledge_operation_recovery`, re-activate the sequence, and only then retry.
- Insert times must be exact frame multiples (frame = 1001/24000 s). Use full precision.
- Inserting on V2 shifts V1/A1 but **not** later V2 clips. For V2 overlays after V1 is built, use `overwrite_clip`.
- `undo` does not revert the bridge's DOM-level shifts. Don't rely on undo to repair inserts.
- `export_sequence` can outlive the 60 s reply window. Poll the file on disk.
- **4K export** (a 14-minute episode, Media Encoder system preset `YouTube 2160p 4K.epr`, 4.1 GB to the shared drive): the call times out at the transport after a few minutes while Premiere carries on. The encode took about 7 min. Premiere then wrote a second file, `<name>.mp4._00_`, beside it for about 9 more minutes and swapped it in. During that time the first file already plays and the bridge answers "busy". The export is done only when the `._00_` file is gone. Tell the creator up front that a temp file will appear, or the two files look like a mistake. Afterwards the bridge needs inspect + acknowledge (reason `abandoned_process_lease`).
- A bridge call fired right after an Animation Composer apply can time out with "outcome unknown" while AC is still writing: inspect (clip count and length unchanged), acknowledge, carry on. Premiere 2027 picks up an overwritten WAV after `refresh_media` on the item.
- `export_frame` needs its output folder to exist. A failed call leaves `HOST_RECOVERY_REQUIRED`; inspect + acknowledge, then retry.
- `remove_from_timeline` returns `undoSteps` / `undoStackIndex`. Note them in case a reversal is needed.
- `get_full_sequence_info` pages at about 80 clips per 40k-character page. Walk `clip_offset` (0, 79, 163…) and pass `track_type` + `track_index` to page one track at a time. Oversized results are saved to a file; parse them with python rather than reading the JSON.
- `split_clip` is per track and leaves linked audio alone. Split V1 and A1 separately at the same time. Likewise `move_clip`: video and audio move separately.
- `ripple_remove` and the ripple tools refuse 23.976 fps. To shorten a sequence: `set_clip_duration end_seconds` on the clip (music needs `keyframe_policy preserve`), then `move_clip` every later clip left by the same frame-exact delta.
- Keyframed Motion ignores `set_clip_properties_batch`: `remove_keyframe_range` Scale AND Position (end ≤ clip length) first, then set.
- Deleting or moving clips can leave an orphan audio transition past the last clip, which extends the sequence with black and has no delete tool → extend the last clips to cover it (check the tail is silent).
- Masks are invisible to the bridge. To delete one: open the sequence in the timeline, `set_clip_selection` the clip, click the mask name under Opacity in Effect Controls, press delete (a background keystroke works), zoom to confirm.
- Compact listing: `get_sequence_structure` (video). Review loop: `export_sequence_review_frames` (2–24 frames, dir must exist) + a PIL contact sheet. Check host centring with a Haar face detect on the frames (container OpenCV; the Mac VM's cv2 has no CascadeClassifier).
- Any import (`freeze_frame`, AC apply) or Save can make the main window vanish from `computer_app_list_windows`; see section 8.
- **Never fire parallel mutating calls.** One validation error (e.g. `remove_keyframe_range` with `end_seconds` past the clip) poisons the batch with `HOST_RECOVERY_REQUIRED`. Sequential only; read-only calls can run in parallel.
- `set_clip_properties_batch` reports "verified" on a keyframed property while changing nothing. Check `get_keyframes` first and remove the range.
- `trim_clip` refuses nested-sequence sources (no ffprobe duration) and trips HOST_RECOVERY; use `set_clip_duration`.
- `device_bash` is a Linux VM, not macOS: no `sips`; use PIL or ffprobe for image dims.
- When the VM's disk is full (`/sessions` at 100 %), pip installs fail with "No space left on device". The fix is the creator's: Help > Troubleshooting > Free Up Cowork Disk Space in the Claude app on the editing Mac. Until then, do Python installs in the cloud sandbox and move files with `device_stage_files` and `device_commit_files`.
- Parakeet with VAD can drop a whole sentence that starts under a sound effect when given a long excerpt. Re-run on a tight 10 s excerpt and compare with the previous cut before deciding a word is masked.
- Never grep ffmpeg's ebur128 output for "I:" (every 100 ms line matches). Read the summary with `tail -12`.
- **f.io links**: a capital I and a lowercase L look the same in the Share dialog. Open the link in Chrome before sending it: the wrong spelling stays on f.io with no redirect, the right one lands on next.frame.io with the cut's name in the tab title.
- **Clip volume from FCP7 XML lands about 3 dB hotter in Premiere 2027** than the dB the generator meant when it multiplies by 1.4125 to compensate. Drop the compensation, read levels back with `get_clip_volume`, and level clips by ebur128 per clip range on an export, never by arithmetic on nominal values.
- **Rebuilding by XML**: move the old sequence and all its media into a temp bin and `delete_bin` it, then `import_fcp_xml mode=into_open_project`; the import lands in a root bin named `<xml name>.prproj`. Re-sort with `move_items_to_bin` by name. Node ids change on every import; markers, transitions, Essential Sound, Animation Composer and mixer inserts are lost, so list them in a README in `_claude-work` and redo them after the last rebuild.
- `slip_edit` with include_linked true fails on XML-imported clips and leaves HOST_RECOVERY_REQUIRED: inspect, acknowledge, then slip video and audio separately with include_linked false.
- `export_sequence` with the AME preset "YouTube 1080p HD" (path from `get_encoder_presets`) writes a 15-minute 1080p review file in about 3 minutes; the call can time out while the file completes, so poll it on disk.
- **Word times from ASR can run up to 0.3 s late.** Before building a cut from word times, gate every join on audio energy: speech-level energy in a removed span with no transcribed word means a clipped word; move the cut to the nearest silent 20 ms frame. Re-transcribing the cut also catches leftover fragments as inserted words at piece heads.

**FilmCraft, a free editor Claude can drive** (noted 2026-12-02; facts from two reviews, saved in `Hydra/filmcraft-notes-2026-12-02.md`; nothing tested here yet).
- Free and open source (MIT or Apache-2.0), from the ArtCraft team: `github.com/storytold/filmcraft`. macOS, Windows, Linux and a web build.
- It ships its own MCP server (17 tools over 650+ engine commands). Reported setup: `claude mcp add filmcraft -- filmcraft-cli mcp`, headless by default; to drive an open window, start `filmcraft --control 9876` with `FILMCRAFT_CONTROL_TOKEN` set and connect with `filmcraft-cli mcp --bridge 127.0.0.1:9876`.
- Interchange: FCP 7 XML, FCPXML, OTIO, EDL and AAF in and out, so a cut can move to Premiere or Resolve for finishing. It cannot open `.prproj`.
- Its own README calls it alpha, about 56% ready for production work. Known gaps in October 2026: gap close, timeline zoom, velocity easing, no plug-ins, CPU-only colour and export. Use it for rough cuts when there is no Adobe or Resolve Studio licence; never for a deadline job, and never move a live Premiere job into it.
- First use: install from the official release, run the read-only handshake, cut a throwaway test, and log every difference from the Premiere bridge before trusting it on a real job. One outlet has raised an open legal question about the ArtCraft apps being AI reimplementations; tell the creator if that develops.

## 8. Computer-use gotchas (Premiere)

- Grant: the job's Premiere bundle (`com.adobe.PremierePro.27`, or `.26` for a job started there) in background mode. Get the main window id from `computer_app_list_windows` (it changes per launch). Screenshot frame is 1456×819.
- Dropdowns inside Premiere's own dialogs (e.g. the Frame.io export Range menu) open fine with a background `computer_app_click`; only Track Mixer slots and context menus need full control.
- Premiere's AX summary is empty. Clicks go as raw input, so verify every click with a screenshot or a bridge readback.
- Access expires after 30 idle minutes: `computer_resolve_access` then `computer_request_access` again.
- Stray keystrokes become shortcuts. If a tool change, marker or in/out may have happened, check with `list_markers` and `get_sequence_in_out_points`. Restore the Selection tool from the top of the left toolbar.
- Prefer the bridge for anything it can do. Use computer use only for panels with no API: AC, Essential Sound, Audio Track Mixer inserts, Transcribe, Enhance Speech.
- **Two displays.** Premiere's main window is on **`<main display name>`**; the Program monitor may be on a second display, which `computer_screenshot` can pick by default. Run `computer_switch_display "<main display name>"` before display-scope work.
- **Main window gone from the list**: only an off-Space "Save Project" / "Import Files" window shows. `computer_app_bring_to_current_space` on that window brings the main window back (it may time out, but the main window is back on the next `list_windows`). A bridge save can trigger this too.
- Native modals ("Project Modified", Save dialogs) ignore background clicks; they need full-screen control.
- **Masks in Premiere 2026: Program Monitor Clip / Frame toggle** (next to the Fit dropdown). In **Clip** mode (default) a mask is clip-wide and automated: dragging vertices reshapes it on every frame and never creates a Path keyframe. Hand-keyframing a mask needs **Frame** mode (a background click on "Frame" works). Moving or scaling the whole mask writes to the mask's Transform group, which has its own stopwatches. Background drags in the Program Monitor don't reach the mask; the creator drags, or ask for full control.
- **Essential Sound** (background mode works): with the clips selected, the Edit tab shows "Multiple Clips Selected", the Dialogue tag, and a Loudness section with Auto-Match. Click Auto-Match, wait ~15 s, screenshot to read the confirmation.
- **Audio Track Mixer inserts** need full-screen control (`computer_request_full_control`), because the slots are pop-up menus:
  1. Click the ">" at the mixer's top-left to show effects and sends.
  2. Click slot 1 of a track, then its ▾ → Amplitude and Compression › Hard Limiter.
  3. **Double-click** the slot name. The "Track Fx Editor" window opens. Click the blue Maximum Amplitude value, type `-8`, Return. Close the editor with its red button.
  4. Repeat for every other voice track, then the Mix (the limiter rule is in section 9). Single-clicking the knob value in the mixer does not open an edit field.
  In Premiere 2027 the Track Fx Editor opens in the same place for every track, so the three repeats (double-click slot name, click value, cmd+a, type -8, Return, close) batch into one `computer_batch` call.
- **Premiere 2027 main window missing from `computer_app_list_windows`** (only an off-Space "Save Project" window listed): one `computer_app_menu` list call (for example list "Window") brings it back.
- After an XML re-import the sequence is active for the bridge but not open in the Timeline panel: expand the Sequences bin and double-click the sequence before Essential Sound or the Frame.io panel.
- After any `computer_app_*` call, run `computer_app_release` before a full-screen screenshot.
- The Project panel sorts sequence rows v4 … v9, v10, so the newest version is the last row, not the first. Double-click it and read the timeline tab's name before any panel step.
- **Photoshop by script, no bridge** (bundle `com.adobe.Photoshop`, "Adobe Photoshop 2027"): write a `.jsx` into the job's `_claude-work`, run it with File > Scripts > Browse... through `computer_app_menu` (background), and take full-screen control only for the file picker (cmd+shift+G, type the path, Return, click Open). Have the script log to a text file the VM can read. To change the words in a type layer and keep its styles, read the layer's `textKey` descriptor, `putString('Txt ')` and `setd` it back. Work on a copy of the PSD in the job folder, never the original. psd-tools in the cloud sandbox reads the layers, fonts and sizes of a 250 MB PSD and composites a faithful preview in about 16 s, which is the quick way to make mock-ups.
- **Approval cards can sit for hours** (7.5 hours on one job). Deliver the review link before asking for control, then re-read project state and Frame.io comments after the wait; app grants will have expired.

## 9. Creator preferences (general; the format skills add their own)

These are one creator's standing preferences, kept as a worked example of what belongs here. Rewrite them in your own words and keep them current through the log. The audio rule at the end is not a preference: keep it.

- **Save after every step** and say so. Report briefly: what changed, where (timecode), saved, what still needs a human listen.
- Claude cuts get 80–90 % of the way there; a human editor finishes, the creator reviews in Frame.io and leaves timecoded notes.
- The creator may set things up mid-task. Read the screen before redoing work.
- When asked for photos or files, hand them over. No Finder driving, no `.command` scripts.
- The creator is often on a phone: skill cards don't render there, so say the card is waiting for the desktop.
- Ask for full-screen control only when background mode can't do the job (Track Mixer slots, context menus, native modals).
- **No AI-generated likeness of the creator anywhere.** Thumbnail faces only from that day's recording, no face grading, no AI images (also a playbook rule).
- Empty tracks get deleted, not left around. Old animation takes are left disabled, not deleted.
- Say what timeline markers mean when asked. Green = chapters, red = to-do placeholders, markers named after a reviewer = Frame.io notes.
- Graphics never cover the creator's face.
- **Graphics stay editable.** Text, graphs and visuals that pop over the picture go on the timeline as separate layers the editor can trim or disable, never baked into one flat video. That includes roto work: the graphic and the front talking-head layer stay separate. Building them in code is fine.
- **One fixed framing per mode. Never re-frame the talking head take by take.** Each framing of a camera setup (wide, punch-in, left-graphic, close-up) gets ONE scale and position for the whole episode, set once from the median face position, and every take in that framing gets the identical numbers. Tracking the face on each take to hit a target moves the picture a few pixels on every cut, which reads as the shot jumping. Position changes only when the framing itself changes. Before the first cut, check where the host sits in the raw wide: if off-centre, scale the wide slightly and centre once. A camera setup means the camera position, not the file: when two recordings come from the same position (register a background patch; within about 1 px it is the same setup), they share one set of numbers. Per-file medians moved the picture 56 px on a cut between two files on one job.
- **Punch-ins keep the eyes where they were.** Every closer framing is scaled about the eye point, so wide, medium, tight and close-up hold the speaker's eyes at the same spot on screen and nothing sits low in the frame. Check on a sheet of review frames with a line drawn at eye height.
- **A transition gets a sound, and the sound stays off the first word.** Lay the sound's 100 ms level against the voice either side of the cut: whoosh and impact go in the gap, and anything after the impact is dropped about 12 dB when the host starts talking within a second. Fix it in the sound file, then `refresh_media` on the item.
- **Before the limiter pass, write down which tracks carry speech** and insert only there and on the Mix (the audio rule below). Limiters on music tracks have to come off again.
- **No review link with loose ends.** Before sending a link, finish everything I would otherwise list as still to do: fixes I already know about, credits, checks on the exact version that was uploaded, re-uploads. The delivery message lists only what needs the creator (a recording, a decision, a retake). If something of mine truly can't be done yet, say why in one line.
- **Audio pass on every job, in every format**: Dialogue tag + Auto-Match on the A-roll track. A **Hard Limiter at −8 dB** goes in slot 1 of **every voice track and the Mix**, nothing else. Voice tracks are any track carrying speech: host A-roll, guest mics, research or interview clips with people talking. Music-only and SFX-only tracks get no limiter: music is already mastered, and a limiter only flattens it. The voice limiters tame peaks before the tracks are summed, so the Mix limiter, the final safety cap, doesn't pump the music on loud lines. Section 8 has the clicks. A format skill never sets its own limiter rule; this one applies everywhere.

## 10. Creator Edit Playbook rules (Jonah Blake, added 2026-10-29)

Borrowed from Jonah Blake's Creator Edit Playbook (https://x.com/jonahblake/status/2114742030434013281). Save your own copy of his post at `Hydra/creator-edit-playbook.md` (sections 0–16 + appendix) and read it when a rule below needs its detail; it is not reproduced here. It was written for a finance streamer, so the referral/QR/ticker parts are templates, not house rules. What carries over to every format:

**Profile and feedback.** Section 9 of this file plus each format skill's preferences are the creator's `creator.md`. Every lasting preference the creator states becomes a rule here (via the log), never re-learned.

**Cut without losing a word** (playbook §5). The creator's words are sacred; only dead air comes out. Shrink silences (<−50 dB for ≥0.42 s) to ~0.25 s; never drop a 5 ms frame above −50 dB; gap-check every removed span; re-transcribe the cut and diff it word by word against the source (the "verify before reporting" step in the format recipes). No generative voice enhancers. Non-speech scan: zero coughs; mute breaths only inside pauses.

**Fact-check kit before graphics** (§6). One `claims.md` per job: every claim with timestamp, verdict (VERIFIED / PARTLY / UNCONFIRMED / RUMOR / OPINION / PREDICTION / NOT FOUND), real source with date, and the exact on-screen label. Neutral labels only ("Unconfirmed: …", "[Name]'s take"); **no "WRONG" stamps**: show the real dated figure as a plain fact card. Every number on screen comes from a VERIFIED line. `footage.md` lists what may never be shown in screen captures: address bars, tabs, notifications, other people's handles and referral codes, community notes, ads and sidebars.

**News-show graphics** (§7). Something changes every 5–8 s while a point is made. Real posts and profile cards with real avatar, name, handle, text and date; article screenshots highlighted on the measured line boxes (LSN: the Line MOGRT, see `example-lsn-longform`); charts from real data with source and date; a small dated source label on every image; one chip at a time in a fixed corner. Motion deterministic (tickers, one light sweep, words rising from a mask), never sparkles/meteors/rainbow gradients/typewriter on long lines. **No flicker, ever**: no graphic under ~0.5 s, no 1–10 frame glimpse of the camera between graphics, every edge snapped to a frame and onto the camera cuts, flash detector 0 events. **Ending**: the final stat readable ≥1.5 s, no new graphic in the last 1.5 s, then the end card over the real sign-off (LSN keeps its sting + 4 s freeze). On-screen copy: no placeholder text, no editorial text inside a real profile's bio slot, profanity masked.

**Sponsors** (§8). One "Ad" chip over the whole read; a referral card (logo, "Try X", the real URL in a pill that lights on "link below", QR decoded to check, code, "link in the description"); a disclosure chip from the first frame of any section about the sponsor's product; never a discount number on screen; hide other people's referral links in screenshots; set the platform paid-promotion toggles; sponsored posts only use licensed music.

**Shorts** (§9), on top of `example-lsn-shorts`. **Frame 1 must already work**: hook title readable, source label on (no fade-in), disclosure chip from frame 1 if sponsored. Never lead with the creator's own company. Captions 2–3 words per page, heavy font with black stroke, active word highlighted, on the seam between face and graphic. Every number carries source + date; unconfirmed lines carry their label while spoken. No music or SFX on talking shorts unless the creator wants it; if music, also deliver a no-music version. Audio −14 LUFS, true peak about −1.5 dBFS.

**Audio** (§10). −14 LUFS integrated, true peak ≤ −1 dBTP, static gain + limiter (not dynamic loudnorm on the voice). Measure: `ffmpeg -i out.mp4 -af ebur128=peak=true -f null -`. The Hard Limiter −8 dB pass on the voice tracks and the Mix (section 9) is the Premiere-side equivalent; check the export with ebur128.

**Captions** (§11). Build `.srt` from a re-transcription of the final audio with word times, a spelling list (drug names, companies, people), two lines max per cue, read once for names.

**Thumbnails** (§12). Face only from that day's recording: closed mouth, open eyes, small yaw/pitch, sharp, clear expression (concern, skepticism, confident half-smile, wide eyes); reject hands in front, glasses glare, goofy side-eye. Cut out, then only resize + white outline + soft shadow; **never grade, mirror or edit the face; no AI images**. Design: 2–4 giant words or one verified number, one idea plus a real photo/object/logo, red arrows where they add tension, check at 320×180 and 168×94, complement the title, never repeat it. Licensing: Pexels/Unsplash, Wikimedia PD or CC BY (attribute in the description), logos for commentary, log every source. Make A–D and run three in YouTube Test & Compare.

**Titles, descriptions** (§13). Titles 40–55 chars, no ALL CAPS, matching the first minute and carrying the searched phrase (personal stakes / twist / mystery patterns). Description: 2–3 line hook (first 150 chars matter), "In this video:" 4–5 bullets, chapters (first at 0:00, ≥10 s, at least 3, times from the timeline rounded down, no separate "Intro" chapter), sponsor block "Ad: …", disclosures, sources with title/date/URL, three hashtags last. Tags 20–30 phrases under 500 chars. Pinned comment: a question + CTA, "(Ad)" if it carries a sponsor link. (The script skills own the wording; this is the checklist.)

**QA and independent review** (§14). On every final: flash detector 0 events, loudness ≈ −14 LUFS, sync <20 ms with audio length = video length, full decode with no errors, re-transcription diffed against the cut, non-speech scan, contact sheet (`ffmpeg -i v.mp4 -vf fps=0.5,scale=480:-1,tile=6x5 sheet.jpg`) then full-res frames where something looks off. **Builders never grade their own work**: a separate agent that didn't build the cut reviews it against a written brief and reports FIX FIRST / SHOULD FIX / OK with output times. Judge its findings against the creator's real rules.

**Delivery** (§15). Phone previews under 30 MB (720×1280, two-pass x264, AAC 128k; VB kbit/s ≈ 28·8·1024/seconds − 140) go out as soon as they're ready (the creator is often on a phone). Finals, `.srt`, thumbnails and copy files in dated folders; verify md5 after transfers. Summary: what's ready with lengths, flags (unconfirmed items, anything changed), and what's next.

**Jonah's creator-specific rules** (no em dashes anywhere, no casino branding, funnel tags per piece, "Trade with me" cards) are optional unless the creator adopts them.

## 11. Motion, 3D and audio toolkit (open source)

Seeded 2026-10-31 from @e1genqq's list of 20 open-source tools (verbatim copy: `Hydra/e1genqq-20-motion-tools-2026-10-30.md`). None is installed by default: install on the first job that needs it, note the install command in the log, and render outputs into the job's GFX folder so Premiere imports them like any other asset.

- **Remotion** (`remotion-dev/remotion`) and **Remotion Skills** (`remotion-dev/skills`, Remotion's official skills for coding agents): load the Remotion skill and the official skills together. React components render to ProRes 4444 with alpha for overlays. `@remotion/three` and `@remotion/lottie` bring in the Three.js and Lottie items below.
- **Manim** (ManimCommunity): Python; renders explainer animations (curves that draw, equations that transform, diagrams that build). Export with a transparent background for overlays.
- **Anime.js** and **Motion** (motiondivision): timeline and layout animation for web-style UI; render inside Remotion or a headless browser.
- **Lottie** (airbnb): play `.json` animations in Remotion; export from After Effects with Bodymovin.
- **Blender MCP**: Claude builds and edits Blender scenes over MCP. Blender must be installed and the add-on running. For 3D product shots and logo reveals; render image sequences or ProRes.
- **Three.js stack**: three.js for scenes and camera moves, three-gpu-pathtracer for realistic light, pmndrs postprocessing for bloom, DOF and grade, three.quarks for particles, Jolt Physics for collisions. Use it when a format needs 3D without leaving the Remotion pipeline.
- **Tweakpane**: live parameter panel while designing a scene, so the creator can tune values before render.
- **ComfyUI**: node-based image and video generation for b-roll, plates and textures. Hard limit: never generate or alter the creator's face or body. Follow each format's own AI-disclosure rules.
- **CosyVoice** (Qwen): multilingual TTS for localized versions or non-host voiceover. Hard limit: never clone the creator's voice. Label AI voice where platforms require it.
- **librosa**: beat and onset detection in Python for cuts or animation synced to music outside Premiere.
- **WhisperX**: word-level forced alignment. Use it for `.srt` captions and kinetic type when the default transcription's word times aren't tight enough.
- **OBS Studio**: screen and app capture for walkthroughs and demos.
- **LosslessCut** / `ffmpeg -ss … -to … -c copy`: cut long raw files down before import, without re-encoding.
- **FFmpeg**: encode, deliver, check loudness (`ebur128`), contact sheets, flash and sync checks (section 10).

**Style and reference library.** Seeded 2026-11-02 from @theozguratillay's list of 8 repos (verbatim copy: `Hydra/theozguratillay-8-animation-repos-2026-11-02.md`). All eight are free and public (checked 2026-11-02). Read these before designing a motion piece or a new format's look: pick a proven style, then adapt it to the format's brand.
- **Style catalogs (prompt + code per style):** `lemomo-ai/lemo-opuscar` (MIT; 66 styles prepared for Claude Code, code-generated, no AI video model), `Vincentwei1021/mg-styles-15` (MIT; 15 motion-graphics styles, each with a 10 s example, prompt and source; strong for stats animations, YouTube graphics, product intros), `joeseesun/opus-video-prompts` (no licence; 54 production prompts).
- **Example archives:** `yihui-dev/awesome-opus5-5-videos` (MIT; 400+ videos with exact prompts, browsable at skillry.dev) and `athemeroy/awesome-claude-5-5-videos` (CC BY 4.0): Claude-made animations with their prompts, tools and workflows. Use them to find a reference before writing a prompt from scratch.
- **Case studies:** `mexicat/pdoom-video` (MIT) and `JohnHeibel/PDoomVideo` (no licence): two music videos built entirely in code for the same song (music sync, karaoke text, 3D, 4K render). Pattern for any beat-synced piece; pairs with librosa above.
- **Character animation:** `JohnHeibel/ClaudeAnimationBase` (MIT): starter for cartoon characters with 31 emotion expressions and a development guide. For mascot or explainer-character formats.
- **Licences and monetization:** assume a video is **not monetized** unless the creator says it is; monetization is their call, never mine. When they mark a piece monetized: MIT and CC BY 4.0 code can be adapted (keep the licence notice; CC BY needs credit), and the two no-licence repos are ideas only, write our own code.
- When a format settles on a style from here, record it in that format skill's "house style source" line so every job in the format reuses it.

**cinecode** (`sarpstar/cinecode`, MIT, free; added 2026-11-07, verbatim post and English README in `Hydra/sarpstar-cinecode-2026-11-07.md` and `cinecode-README.en.md`). A Claude Code skill that makes whole films in code: script, every frame (Canvas 2D or three.js in headless Chrome), sound design (Web Audio, Kenney CC0 effects, open-licence music), −14 LUFS master. Its style shelf is mostly LemoLab's, the same source as `lemo-opuscar` above.
- **Use it for** inserts and pieces with no camera footage: a code-built explainer segment or cold open in a long form, a vertical explainer, an ad spot, a music-video sequence. Render it as its own MP4 (or frames with alpha) into the job's GFX folder and cut it in Premiere like any other asset. It does not edit Premiere timelines; the format recipe still owns the cut.
- **Borrow even without running it:** `references/camera-moves.md` (named moves with duration and easing, as pure functions of time), `references/typography.md` (open-licence pairings, phone-size legibility and contrast checks), and its QC rules: motion from frame 1 in the first 2 s, every frame a pure function of t, a cold first-time viewer on every draft (same idea as our reviewer agent, section 10).
- **Hard limits that override the kit:** its narrator is TTS (Gemini, ElevenLabs). The creator's formats are narrated by the creator: no TTS narrator stands in and nothing clones the voice. Its "decide everything overnight" mode is fine for a draft, never as a delivery that skips the creator's review. Default not monetized (section 2); its per-asset licence log is the record if that changes.
- Install only when a job needs the full kit: `git clone https://github.com/sarpstar/cinecode.git ~/.claude/skills/cinecode` (needs Node 22+, Python 3.9+, ffmpeg, Chrome). For one-off code-built inserts the existing Canvas/Remotion pipeline above is enough.

## 12. Reverse a reference video

The free version of HyperFrames' paid `/reverse-any-video` (logged 2026-11-05). The creator sends a video they like; we rebuild it as editable code, check the rebuild against the original, then make it theirs. Work in `<job>/Projects/_claude-work/reverse/<slug>/` or the cloud scratchpad.

1. **Get the file.** Download it with your downloader (H.264), or take the file the creator attaches. Keep the original untouched as `ref.mp4`.
2. **Measure.** `ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate,duration -of csv=p=0 ref.mp4`. Find every cut: `ffmpeg -i ref.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null - 2>&1 | grep -o 'pts_time:[0-9.]*'` (lower to 0.15 for soft transitions). That gives the shot list. Shortcut: cinecode's `scripts/ref_video.py analyze ref.mp4 --out research/ref-video` (section 11) does steps 2 to 4 in one pass (shot count and lengths, tempo, palette, BPM, cuts on the beat, a frame-per-shot sheet, `REFERENCE.md`).
3. **Read each shot.** Contact sheet per shot at 4 fps (`-vf "fps=4,scale=480:-1,tile=6x4"`), then full-res frames every 2 to 3 frames around each move to read easing, timing and layout. Measure positions and sizes with PIL; pull the palette with `Image.quantize(6)`. Identify fonts by eye and use the nearest free face (npm `@fontsource/*`; Google Fonts is blocked in the sandbox).
4. **Timing map.** Extract the audio (`-vn -ac 1 -ar 22050`) for reference only. Beat and onset times from librosa (section 11), so cuts and moves land where the original's do. The original's music is not shipped unless the creator has the rights.
5. **Rebuild.** One deterministic `render(t)` per scene in Canvas or Remotion (section 11), with every value from step 3. Text and graphics are rebuilt as code. Photos and logos can be cut from the original as placeholders, marked as such. **People stay real**: the creator's own footage or a marked placeholder, never an AI avatar or a generated face.
6. **Render and diff.** Render frames with Playwright, encode with FFmpeg. Side-by-side check: `ffmpeg -i rebuild.mp4 -i ref.mp4 -filter_complex "[1][0]scale2ref[r][b];[b][r]hstack" side.mp4`. Score: `ffmpeg -i rebuild.mp4 -i ref.mp4 -lavfi "[1][0]scale2ref[r][b];[b][r]ssim=stats_file=ssim.log" -f null -`, then average SSIM per shot. Fix the lowest-scoring shots first; stop when every shot is visually right, not when a number is hit.
7. **Make it theirs.** Swap palette, fonts, copy and logos to the target format's brand and house style (section 11 style library; the format skill's "house style source"). Keep the timing and structure.
8. **Deliver.** The editable source folder, an MP4 (and ProRes 4444 with alpha if it overlays footage), and `REVERSE.md`: what was rebuilt exactly, what is approximate, what is a placeholder, and the per-shot SSIM. Default: not monetized (section 2); the creator decides.

## 13. Foundational producer knowledge: flow across cuts

**When this applies.** Each format needs its own production notes and its own flow. This section is the fallback for work that doesn't have that structure yet: no script, a new or loose format, or a job where Claude is asked to make more of the production choices. A scripted format such as the LSN long form example is led by its script and its format skill, so little of this is needed there.

**Precedence.** As a format gets more solidified and built out, its format skill takes precedence over anything here. Where a format skill and this section disagree, the format wins, every time. The creator's notes on a job outrank both. Never use this section to argue with or loosen a format rule. When a format has no rule for a moment, use this section, then log what worked so the format skill gets its own rule and stops depending on this one.

Source: a thread on X (beegnyc: an AI edit where every shot looked good and the whole had no flow, fixed by having the agent study the tutorials a human editor would be sent). Keep your own notes and the 22 links in `Hydra/` (thread: https://x.com/beegnyc/status/2134363157141582132). **Status (2026-12-21): studied.** The 16 YouTube tutorials were read as transcripts around their timestamps, with frames checked where the lesson is shown and not spoken; the 3 X articles were read in full; the 3 Notion breakdowns were checked by frames only (their spoken commentary is not transcribed yet). Claude cannot hear: the sound rules are what the tutors say and show on their timelines, so check them on the waveform and with the creator's ear. The notes file has, for every lesson, what breaks without it, why it works, when to skip it and how to spot it; read it before a job that leans on one of these.

**The question at every cut.** Look at both sides of the join and name what pulls the viewer into the next shot: a movement that continues, a sound that leads, an idea that needs answering. If nothing does, the cut is a jump, however good each shot is. For every choice, ask what breaks if it is removed. If nothing breaks, remove it.

**What decides a cut, most important first:** the feeling, then the story, then rhythm, then matching movement. A cut that matches motion perfectly and loses the feeling is the wrong cut. Movement hides a cut; it is never the reason for one.

**Build order when there is no script**
- Sound first: lay the voice or text beats, the music and a few key effects before any picture. A setup that runs too long shows up at once.
- Then a rough assembly in story order, played start to finish, before polishing anything. Don't perfect the first 30 seconds of a piece that doesn't exist yet.
- Choose music by its shape: builds and drop-offs give natural scene changes. Use sections, not whole tracks, and join tracks in the same key.
- Be ruthless: a shot that doesn't move the story goes, however good it is. One shot instead of three when one does it.

**Pacing and story**
- Pace is shot length, motion inside the shot, and music together. Change it: holding one speed too long is the usual fault. Mark the loud and quiet moments first, then let cuts, motion and music move between them.
- Compress a routine action into a shot sequence: several angles of the one action, each the same length, joined on the movement. It also works as a hook.
- Land the action on the beat (a step, a drop, a raised eyebrow), not the cut. Cutting on every beat turns predictable within a few bars.
- One surprise per stretch (a freeze, sudden silence, an early title), and only if it belongs to the story.
- Keep a pause, a long silence or a shaky move when the feeling lives in it. Cut pauses that carry nothing.
- A joke: say it deadpan, show the punchline instead of explaining it, then cut straight to the next thing. No hold for a laugh.
- A demo or launch piece: plain words that still get the technical parts right; one promise; each beat one plain ask with a visible result that makes the next one wanted. The opening has to read from two or three visual cues, because nobody reads the whole post.

**Motion and focus**
- Direction carries across the cut: left-to-right stays left-to-right, a head turned left stays left in the wider shot, a shake down meets a shake down, right foot meets right foot. Keep the eye where it already is.
- A transition or camera move needs a job: time passing, a change of place, a reveal. Motion shot in camera (push through, pull out, whip pan) beats a digital effect, and it moves the way the transition goes. If it isn't building rhythm, joining scenes or adding meaning, remove it; with many, none stand out.
- Match cut run: every image scaled and centred on one reference point, about four frames each, opening and closing on a moving shot of the same shape, rotation with motion blur, zoomed until no edges show (section 5 match cut, Supercut).
- Speed ramps: each roughly one-second clip gets the same curve, fast in, slow through the peak of the action, fast out into the cut. Interpolate frames first or the slow part stutters. Music montage only.
- Flash cut: the last three or four frames brighten in steps, then a near-white frame on the cut at 80 to 90 percent so the picture shows through. It needs a sound on it or it reads as a glitch.
- Before and after: build the after from the before (same view, palette and texture) so it reads as one object changing.
- Colour for focus: pull overall colour slightly down and raise one hue so one thing stands out. Never on the creator's face (standing rule).
- Mixed sources (archive, screens, generated shots where AI is allowed): one grain or texture layer over the whole piece ties them together, and generated shots need the most treatment or they break the look.

**Sound**
- Three families do most of the work: whoosh for movement, riser for tension, impact for emphasis; clicks for quick runs of related shots. Heavy slow whooshes read serious, light quick ones comic.
- Solo test: play the stretch with only the effects. Each should read as movement, anticipation or emphasis for something on screen; cut the rest.
- Peak on peak: the loudest point of a whoosh sits on the peak of the movement, starting just before the shot. One move cut across several angles gets one unbroken sound, heaviest on the middle shot.
- Silence is an effect. Take everything out before the moment that has to land, and use recorded location sound where it exists.
- Under uneven cuts keep the sound pulse even, even if one hit sits a frame off its cut: the ear catches an uneven tick before the eye catches the frame. Vary repeats by a semitone.
- Reverb on the music or effects track so a cut clip rings out instead of stopping dead. Voice tracks stay dry under the limiter rule.
- Keep effects in the middle and high range when the music holds the low end. Work in passes: hits, whooshes, risers, small detail.

**Restraint, holds and callbacks**
- Edit for the viewer, not for other editors. Before delivery watch it as someone seeing it for the first time: does it make sense, would I keep watching?
- Screen graphics sit on their own layers over the footage so text can change later (seen on the breakdown timelines; already a standing rule here).
- From the thread only, not yet confirmed from the sources: bring an earlier shot back wider when the context has changed; cut between locations through the same gesture; start a counter just before the number matters, then hold the final figure steady.

**How to use it on an unstructured job**
- Before cutting: with no script to follow, write a short beat plan first (what each stretch is for and what leads into the next) and mark where these ideas apply. Show the creator the plan when the choices are big ones.
- After the cut is built: one pass that looks only at the joins. Export the last and first frame of each cut and check the audio across it. Fix weak joins before delivery.
- Say in the delivery line which production choices were Claude's, so the creator can overrule them, and turn the answers into rules for that format.

**Studying the tutorials** (when the creator asks). Claude cannot hear audio, so: pull each tutorial's transcript around its timestamp with your transcript tool, look at frames on both sides of the example cuts, and check the sound lessons on waveforms. For each lesson write: what breaks without it, why it works, when to skip it, and how to spot the same problem in another edit.