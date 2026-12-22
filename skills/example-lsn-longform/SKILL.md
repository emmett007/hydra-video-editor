---
name: example-lsn-longform
description: "Edit and publish a Longevity Science News 16:9 episode: J-job setup, A-roll rough cut, research clips, news-anchor screenshot layout with punch-ins, LSN intro/outro GFX, music, markers, audio pass, finish checklist, first-cut gate, 4K final, YouTube description, tags and info cards. Loads hydra-video-editor first."
---

# LSN long form (16:9 episodes)

> **Worked example.** This is a real format skill from Longevity Science News, kept intact (with drive paths, accounts and sponsor details generalised) so you can see how much lives in a format file versus the Hydra base. Build yours from `format-template`, not by editing this.

**Load `hydra-video-editor` first** and read the edit log it points to; this file adds only what is specific to LSN episodes. For shorts cut from a finished episode, use `example-lsn-shorts`.

**Before the first upload of any cut, run the first-cut gate in section 6.**

**Emmett's standing notes (J83, Dec 2026). These override anything softer below.**
- **A cut is not done until every visual in the script is placed.** Every SCREENSHOT, IMAGE, GFX and B-ROLL line, every editor note that names footage (his own clips included), the members-only GFX, the Subscribe graphic and every AGENT OPUS CANDIDATE. Do the work; never deliver a cut with a "not placed" list.
- **Dead source link: replace it, don't skip it.** Find a live alternate for the same story, confirm the story is still real, capture the alternate, place it, and update the link in the script master.
- **Agent Opus is Claude's job.** Export each AGENT OPUS CANDIDATE's VO (A-roll audio only, the cut pieces for that span) into `<job>/Assets/Agent Opus/AO exports/`, run it through the animation tool (here Agent Opus: audio mode, 16:9, his voice drives the timing), save results in `Assets/Agent Opus/Outputs/`, and place them silent on V2 under the VO.
- **Reuse the outro assets**: the members-only playlist GFX from an earlier job (10 s, ends on "LINK TO JOIN IN THE DESCRIPTION") for every membership callout, and `Subscribe graphic.mov` (6 s, 1080 square with alpha) on "like and subscribe". Reference them in place; no need to copy.

## 1. Where things live

| What | Path (under `<DRIVE>/<channel>/`) |
|---|---|
| Jobs | `J## Title` / `J##_ Title` (naming varies), e.g. `J78 Rentosertib`, `J79_ ER-100 First Results` |
| Folder template | `J00_ORG-TEMPLATE/`: `Assets/{Scripts, Images, Footage/{Research B-roll, A7iii, EOSR, RX100viii, gopro, iphone, Drone, 360}}`, `Exports/`, `Projects/J00_ORG-TEMPLATE.prproj` |
| Intro sting | `00_Hero Assets/LSN Opening GFX.mp4`: 2.169 s, has its own audio |
| End card, logos | `00_Hero Assets/LSN End Card 16x9.png`, `Logo_LSN_*.png`, `Awed Media Logo.png` |
| Intro music bed | `00 GFX Template/Projects/Intro & Outro Template/Copied_Template/Audiio_Lucha_Demons_Demons_Inst.wav` |
| Job GFX | `<job>/Assets/GFX/`: animated tweets/quotes/graphs, `Subscribe graphic.mov`, the end-freeze PNG |
| AI animations | `<job>/Assets/Agent Opus/Outputs/` |
| Scripts | job `Assets/Scripts/J##_…_SCRIPT.md` + `_TELEPROMPTER.md`; Claude's script drafts are in `Claude outputs/` |

- **A-roll** is a camera `.mp4` plus a separate recorder `.WAV` with the same base name (e.g. `LSN_J79_ER-100_&_SL-100.mp4/.WAV`) in `Assets/Footage/`. They must be synced. In J79 the WAV led by **3.4618 s** (assembly time = WAV time − 3.4618). Cross-correlate the two audio tracks to find the offset for each new job.
- The camera mp4 carries **3 extra silent audio channels**. Emmett wants the empty tracks deleted and the WAV moved up to A2.
- **Screenshots**: `Assets/Images/NN - Source, description.png`, numbered in script order. Sub-shots get a letter (`22b`, `41a`). The script's editor notes say where each one goes.
- **Research clips**: `Assets/Footage/Research B-roll/`, numbered `#01…`. J78 used `Assets/B-Roll Clips`, `Assets/AO`, `Assets/GFX` instead. For J79 Emmett chose Images + Research B-roll.
- **Photos of people and company logos**: ask the image researcher (a person or another agent) or find them yourself (core section 5). They arrive as `Portrait - First Last.jpg` files plus a `SOURCES.md` line each. Headshot cards use the same layout as the J83 de Grey card, with a small credit line under the title (`portrait83.py` in J83 `_claude-work`). They land in `Assets/Images/` with a line in `Assets/Images/SOURCES.md` (source, licence, credit). The credit goes on the card and into the YouTube description.
- **Cue list**: `Assets/Scripts/J##-Screenshot-and-GFX-Cue-List.md` (J81) lists every still, card and plate with its timeline time and layout. Keep it current; it is the map for revision rounds.
- **Project bins** (template): AO, Comps, Footage, GFX, Images, Music, Prev Proj, Sequences, SFX. Animation Composer adds its own `Animation Composer` bin the first time it's used, and writes `Projects/Animation Composer/Packs/`.

## 2. New job setup (J79 is the reference)

1. Copy `J00_ORG-TEMPLATE.prproj` into the job's `Projects/`. Open it, then Save As `J##_<Title>.prproj` (J78: `J78_Rentosertib.prproj`; J79: `J79_ER-100 First Results.prproj`). Keep the copied template untouched.
2. Import into the matching bins:
   - A-roll mp4 + WAV → Footage
   - screenshots → Images
   - research clips → Footage (or a B-roll sub-bin)
   - `LSN Opening GFX.mp4` → GFX
   - intro music → Music
3. Build an **Assembly** sequence from the camera mp4: V1 camera video, A1 camera audio (muted), A2 the synced WAV. Delete the empty extra audio tracks.
4. Build the main sequence named exactly like the project (`J79_ER-100 First Results`): **3840×2160, 23.976 fps**, 48 kHz stereo. Short reordered pieces become their own sequences named `J## piece - <what>`. All sequences go in the Sequences bin.

## 3. Rough cut recipe

**Transcribe**:
- Stage a 16 kHz mono MP3 of the WAV into the cloud container. Staging a big WAV off the shared drive times out, so compress on the device with ffmpeg first.
- Run sherpa-onnx with `sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8` plus `silero_vad.onnx`.
- That gives segments and word times. The VAD can drop segments, so check coverage against the script.

**Pick takes**: compare against the TELEPROMPTER script. Keep the **last complete** take of each line. Drop false starts, restarts and off-script chatter. Also drop his **reactions to clips** ("cut this reaction from me and just start with 'this news represents…'") and any scene that doesn't land. When in doubt, cut.
- "Last complete take" is the default, not the rule. If the last take has a stumble or a mispronounced word, use an earlier clean one (J81: a mispronounced "homeowner" stayed in the cut).
- Where one kept take ends and the next begins, the same word often survives twice (J81 notes: "the", "George", "in" and "home electricity" each said twice, "like a glitch"). Trim the overlap so the word plays once.
- Cut connectors that add nothing ("but, my point is that").

**Cut points**:
- At segment level: start −0.12 s, end +0.18–0.25 s.
- At word level: start −0.10 s, end +0.05 s.
- Snap to the quietest 10 ms frame nearby. Never bisect a word.
- **Pacing target: the finished J79 V1 is 148 pieces with a median length of 3.5 s** (29:08 of Assembly → 16:47). My rough cut kept sentence-length runs; the editor cut on breaths. Tighten every pause >0.5 s inside a run to ~0.25 s, and pauses between sentences to ~0.5 s.
- Put a 2–4-frame Constant Power dissolve on A1 at hard jump cuts, and into every research clip.

**Build V1/A1**:
- Nest the Assembly into the main sequence.
- Remove everything not kept with `ripple_remove_timeline_ranges`. Run `dry_run` first, then apply with the token. Use at most 50 ranges per call, all in pre-edit coordinates, batched from the **end backward**.
- For reorders, build a piece sequence and insert it.

**V2/A2, research clips**:
- Insert with `apply_edit_plan` (`insert_clip`) from the end backward. The scripted part starts 3 s into each clip, with 3 s handles.
- Then ripple-remove the handles.
- Scale **200 %**, because the clips are 1080p in a UHD sequence.
- **A clip ends on a finished thought.** Read the clip's transcript: the out-point is the end of the sentence that completes the idea, even past the scripted timecode (J81: "the Bostrom clip cuts off before he finishes his thought"; on v2 Emmett asked for the moment in the raw footage where he says it in full). If the scripted range never completes it, search the source transcript for where it does.
- When the host's argument rests on a clip, keep enough of the speaker's lines to make the case (J81: the Palmer Luckey clip needed more of his quotes on running AI locally at home).
- If the speaker says the same line twice, keep one (J81: Gurley's "if it's not regulatory capture…").
- **Check clip edges by decode index.** A clip from 23.976 or 29.97 media in a 30 fps sequence shows source frame floor(in_seconds × fps). Compare the first three and last three frames with `ffmpeg select=between(n,a,b)`, not `-ss` seeks, which round to the wrong frame (J83: the Gladstone clip opened on one frame of the previous speaker; `edgecheck.py` in J83 `_claude-work`).
- **No shot change inside the used range.** Source videos cut to another angle or a close-up near the edges. Run a scene-change check on the head and tail of every clip's used range and trim to the cut, so the clip opens on the person talking (J81: three notes about a "rogue frame" or a flash of a close-up at a clip's start or end; `Hydra/j81-premiere/tools/scan_edges.py`).
- **Coming back from a clip, his first word is whole** (J81: the cut back "is abrupt and cuts off my 'so'"). Start his A1 piece about 0.10 s before the word, let the clip's audio tail out under it, and check the word in the re-transcription.
- **A clip with a line he wants out and too little left: replace the clip.** Search that interview's transcript for one clean, complete sentence that makes the same point and leads into his next line (J83: Aubrey's "kitchen sink" line was swapped for "We at LEV Foundation are the only people doing this work.").
- **His own archive footage gets a label chip top-left**: "FILMED BY EMMETT SHORT · LONGEVITY SCIENCE NEWS" and the event, city and date from that video's description (J81: Healthspan Summit, Los Angeles, May 6, 2023).

**LSN Opening GFX, intro**:
- Goes on V2/A2 at the **Intro** chapter, with a gap on V1 under it (the A-roll stops for the sting).
- In J79 it plays right after the cold open, at 1:18:17.
- AC **Zoom Out** at its start, AC **Zoom In** at its end (core section 6).

**LSN Opening GFX, end of video** (Emmett's spec, 2026-10-21):
1. `overwrite_clip` the GFX on V2/A2 at the last A-roll frame, scale 200 %.
2. AC **Zoom Out** at its start. **No** Zoom In after it.
3. `freeze_frame` at (GFX end − 1 frame), `duration_seconds` 4. It writes a 4K PNG, so give it `<job>/Assets/GFX/LSN Opening GFX - last frame.png`. The still lands in the project root: `move_items_to_bin` → GFX.
4. `overwrite_clip` the still on V2 at the GFX end. 4 s snaps to 96 frames (4.004 s).
5. `add_transition_to_clip` **Cross Dissolve**, position `end`, 1 s on the still. Nothing is under it, so it fades to black. Emmett didn't set the fade length; 1 s was accepted.

**V3, screenshots (news-anchor layout)**:
- `overwrite_clip` at the spoken beat, 0.10 s before the cue word.
- **Duration = the whole beat it illustrates.** Read the transcript words and keep the still up until he stops talking about that thing, or the next graphic starts. Never leave a still at Premiere's default 5 s. The J79 editor's stills ran 3–20 s; Emmett's notes on my cut were "still talking about the last GFX and it's gone" and "the previous tweet can show through this whole section". Don't run into a V2 clip.
- **Match content, not just the note number.** Before placing, check that the still actually shows what he's saying at that beat ("wrong image: optic nerve, not OSK molecules", "this is a tweet from a whole different guy").
- **Show the primary evidence.** When results are first stated, the company's own press release / X post / data table must be on screen.
- **Name lower-third** on the first appearance of every person: a Text graphic on V3 with name + title, over their headshot (`Assets/Images/<Name>.jpg`). Pull a headshot for every scientist/CEO the script names.
- **Highlight the words he reads**: a red underline from the Mister Horse MOGRT "Line 2 - Left To Right" (3840×2160, Motion Graphics Templates panel), `import_mogrt` on V4 over a flat still; animated quote/tweet cards carry a **yellow highlighter** on the key phrase instead.
- Key beats (the headline tweet, the main quote, the main graph) get an **animated** version instead of a flat still: Agent Opus / AE renders in `Assets/GFX/` (`sinclair tweet animated.mov`, `median lifespan graph.mp4`…), played at 1.5–2× so the build finishes inside the beat. Article quotes become quote GFX, not screenshots.
- **Never centre a graphic over the host's face.** Two layouts, picked by the still's shape (seen in the finished J79):
  - **Tall / portrait** (tweets, infographics, phone screenshots, headshots): **left column**, over his right shoulder. Fit inside a **1430 × 1700 px box centred at (815, 1080)**; `scale = min(1430/w, 1700/h, 3.0) × 100`. The A-roll is **punched in** under it (next block).
  - **Wide / landscape** (headlines, article quote cards, Google AI-overview, data tables): **lower-third band**, centred, Position **(1920, 1690)** = (0.5, 0.78), scaled to ~75 % of frame width. The A-roll stays at **100 %** with his head centred. No punch-in.
  - Over a research clip, a still goes to the **top** of frame so the clip's faces stay clear.
  - Set with `set_clip_properties_batch` (16 clips per call, `position_x`/`position_y` in sequence pixels).
- **Headshot card**: portrait photo about 25 % of frame width in the left column, caption **under** the photo: white text with drop shadow, centred, "Name - Title" (or Name / Title on two lines). J79: "George Church - Geneticist", "Shinya Yamanaka / Nobel Laureate", "Christopher Petty / PhD Student - Harvard", "Vadim Gladyshev - Biologist", "Aubrey de Grey - Gerontologist".
- **Host PiP over a full-frame animation**: when an Agent Opus clip runs full frame on V2, the A-roll piece nest goes on V3 at Motion scale **59 %**, Position **(0.146, 0.338)**, with an **ellipse Opacity mask** around his head → a round talking-head bubble top-left, about 18 % of frame width. That's how the "J## piece" nests are used.
- Emmett corrected a centred 75 %-wide first pass on 2026-10-21.
- **A card never shows empty.** A lower third or panel appears when its first piece of information does, timed to the word (J81, twice: "the lower third pops in way too early before any actual info shows up inside it").
- **A headline alone is not enough when he recites specifics.** Add the numbers and names he says to the plate (stat chips, highlighter on the lines) so the screen keeps up with the voice (J81: "the headline GFX here needs augmented info about the specifics i talk about").
- **When he quotes, show the quoted words.** Capture the paragraph of the source that holds the quote, in large type, and highlight the phrase as he says it (J81: "is there a better GFX that shows the actual quote?").
- **No bare talking head over facts.** A stretch where he gives numbers, names or claims with nothing on screen gets an info card (J81: "include some info GFX here").
- **Company named, logo shown**: in the left column, one logo at a time as he names each (J81: Generate, Divergence, Enveda; the Grok logo, then the Palmer Luckey card).
- **Every person named gets a picture**, people in his ad libs included (J81: Cody Tranbarger, Elon Musk). Get them before the first cut, not after the note.
- **Counted lists get a running tally top-left.** When the script counts things ("five moves", a list of concerns), each item joins a stacked list in the top-left as he introduces it and stays up; concerns get crossed out as he answers them (two J81 notes).
- **One look per kind of graphic.** If the hook sets a style for big numbers (J81: neon), every big number in the episode uses it (J81: "make 170,000 neon like the other neon gfx"). J81's builders are in `Hydra/j81-premiere/` (`gfx`, `hook-gfx`, `notes-gfx`): reuse them instead of starting over.

**A-roll punch-in while a graphic is up** (Emmett's spec, 2026-10-21):
- Only where a **left-column** graphic is on screen. The rest of the A-roll, and anything under a lower-third graphic, stays at 100 %.
- Scale **130 %** (his range: 125–140), Position **(2460, 1330)**. That moves his head right so the right side has less dead space, and the +250 px Y keeps headroom. His face lands at about 0.65–0.70 of frame width.
- How: for every graphic start/end that is more than 6 frames from an existing V1 cut, `split_clip` V1 **and** A1 at that time (it's per track; the left piece keeps its node id, the right piece gets a new one). If a boundary is within 6 frames of a cut, snap to the cut instead so there are no 1–2-frame slivers. Then re-read V1 and `set_clip_properties_batch` every piece that sits inside a graphic range.
- Results in a hard punch-in on the frame the graphic appears, which reads as deliberate.
- If two graphics are **<4 s apart, hold the punch-in through the gap**. A 100 % clip between two punched-in clips reads as a "weird zoom" (Emmett, J79 at 15:36).
- The J79 editor kept these numbers (130 % at (0.64, 0.616); stills at x = 0.212), so they are house style now.

**Punch-ins on long plain stretches** (J81: "we should periodically punch in on the talking head if it goes too long in the same framing"):
- Any run of A-roll of 10 s or more with no graphic or clip over it alternates wide and punched-in framing.
- Change framing only at an existing cut. Hold each framing at least ~2.3 s, keep a punched block under ~13 s, and end the run wide.
- Check his face position on a review frame for each punched block.
- **Framings are fixed per camera setup and scaled about his eyes** (core section 9). J83's numbers in the 4K frame, as a starting point: wide 107 %, medium 122 %, tight 140 %, close-up 162 %, left-graphic 168 % with his face at 0.735 of the frame width. Two A-roll files shot from the same camera position share one set of numbers. The final J83 values are on the v10 sequence.
- **Centre him in the wide.** Check where he sits in the raw wide before the first cut. If he is off to one side, move the frame so he is centred (J83: he sat about 110 px left as shot).

**Transitions**:
- Into and out of montages and other hard breaks in the cold open: the glitch transition, as a short overlay on the track above with picture under it on both sides (J81: "needs a glitch transition here").
- **No black or dark frames in any transition** (J81: "not a fan of how the screen goes black here in the transition between the talking head and the montage", "don't love these dark frames in these transitions"). The only black in an episode is after the final fade.

**A3/A4, music**:
- The intro bed runs from 0 to the first content chapter after the intro, at **−38 dB**.
- −20 dB masked the voice, which the transcription check caught. Emmett on the J79 cut: "music is too loud on intro", "music crescendo happens too early and is distractingly loud".
- Time the bed so its **crescendo lands on the LSN Opening GFX**, not before it. Fade in 0.7 s at 0, fade out ~3 s under the sting.
- Outro music sits as low as the intro bed (J81: "lower outro music").

**Outro** (Emmett's J79 notes): before the end sting, show the **members-only content GFX**, then the **Subscribe graphic** (`Assets/GFX/Subscribe graphic.mov`), with the headshot of whoever he name-checks last (Aubrey de Grey in J79).

**Sponsor read**: a separate recording (e.g. `LSN_<Sponsor>_Read.mp4`) on V1 at the red marker; add Lumetri Color to match the A-roll. The read opens and closes on the **same LSN logo transition** (the logo builds up over the picture, covers the cut, then breaks apart; J83's is `J83 transition - LSN logo build and break.mov`, 40 frames with alpha, built by `gfx9.py` in that job's `_claude-work`), each with its transition sound (core section 9). Emmett asked for it in place of the AC zooms (J83 v8: "one that uses the logo and builds up and then breaks down in a cool techy way"; and the same transition closes the read). **Ad music** is clearly audible: about 13 dB under his voice, starting about 5 dB higher for the first 3 seconds and then settling (J83 v9: "the music needs to be louder for the ad and start slightly louder before getting softer for the main section"). A thin **progress bar along the bottom** runs for the whole read so viewers see how long the ad lasts (both from Emmett's J81 notes). Check the sponsor's own conditions before the cut is called done (one sponsor required the read to show him using the product).

**Markers**, with `add_markers_batch`:
- **Green** (color 0) chapter markers named with the chapter title, comment `Chapter`. J79: Cold Open, Intro, then one per script section, ending with Conclusion.
- A **red** (color 1) placeholder for the sponsor read, e.g. `SPONSOR READ - <Product>, code <CODE>` (the code and link change between campaigns: take them from Emmett or the sponsor's latest brief), comment "insert here", at the script's sponsor slot.

**Audio pass** (Emmett's spec, 2026-10-21):
1. Select all A-roll clips on V1/A1 (`select_clips_in_range` or Emmett does it). Nested-sequence clips are fine.
2. Essential Sound (a tab next to the Audio Track Mixer): tag **Dialogue** if not already, then Loudness › **Auto-Match**. Premiere's target is −23 LUFS. The panel says "Auto-Matched to target loudness of -23.00 LUFS" when done. A1 only.
3. Audio Track Mixer: the core limiter rule (core section 9). A **Hard Limiter** at **−8 dB** goes on every voice track (A-roll, research clips with speech, the sponsor read) and the Mix. The music bed and SFX tracks get none. Needs full-screen control, see core section 8.
4. Auto-Match adds clip gain on top of any Volume from the XML: after it, set A1 Volume back to 0 dB (`set_clips_volume` track 0). Then export, measure each research clip and the sponsor read with ebur128 over its own range, and set A2 clip Volume so each lands within 0.5 LU of the A-roll. J83 result: programme −23.2 LUFS, true peak −7.9 dBFS.

**Agent Opus / AI animations**: keep the newest generation on the track and leave older takes **disabled** as alternates. Speed-change (0.8–2×) to fit the beat. If a beat has a real image (a magazine cover, the company's data), Emmett prefers that over an animation.

**Verify before reporting**:
- Export the cut's audio and transcribe it again. Read it against the script and correlate it with the source.
- Spot-check frames with `export_frame` to `_claude-work/` and look at a contact sheet.
- Run `check_offline_media`, then save.
- Then run the first-cut gate (section 6) on the exported review file.

## 4. LSN preferences (on top of the core list)

- Rough cut means everything placed: A-roll cut, intro GFX, research clips, screenshots, music bed, chapter markers, sponsor placeholder.
- Keep the music bed low under the cold open. The voice must stay clear.
- The camera mp4's empty extra audio tracks get deleted and the WAV moved up to A2.
- News-anchor layout: graphic left, host right. While a graphic is up, punch the A-roll in to 125–140 % and move his head right. Not elsewhere.
- The video ends on the LSN graphic: Zoom Out in, freeze the last frame 4 s, fade out.
- **AC intro convention**: Zoom OUT into the Opening GFX at its start, Zoom IN out of it at its end. Emmett corrected the reverse on 2026-10-21.

## 5. Finish-quality checklist (what the human editor had to fix on J79)

Run this before calling a cut done. Each line came from diffing the editor's finished J79 sequence against the Claude cut, from 22 exported frames of it, and from Emmett's Frame.io notes on it.

1. **Pacing**: V1 pieces average ~4 s; no pause >0.5 s inside a run. Reactions to clips and weak scenes are cut.
2. **Every graphic stays up for its whole beat**, and ends on a topic change or the next graphic, never on the 5 s default.
3. **Every still matches the words** being said at that moment. The primary source (press release, data, the actual tweet) is shown when results are stated.
4. **Every named person** gets a headshot card with the name/title caption under it on first appearance.
5. **Key beats are animated** (tweet, quote, graph) and dense screenshots get a Line underline on the words he reads.
6. **Layout by shape**: tall stills left + punch-in; wide stills lower-third + 100 %; full-frame animations get the round host PiP top-left.
7. **Punch-in holds** across gaps <4 s between graphics.
8. **Music** ducks under every word; the crescendo hits on the LSN sting; fades on both ends.
9. **Audio dissolves** (2–4 frames) on hard A1 jump cuts and into research clips.
10. **Sponsor read** colour-matched with Lumetri.
11. **Outro**: members GFX → Subscribe graphic → LSN sting (Zoom Out in, 4 s freeze, fade).
12. Old AO takes left disabled, not deleted; new generations used.
13. Read every review-note marker and close it out.

## 6. First-cut gate (from Emmett's 44 notes on J81)

J81 took two rounds of Frame.io notes. Nearly all of them fall into the groups below, and every one can be caught before he sees the cut. Run each check on the exported review file or on review frames, never from memory of what was placed. Fix, check again, then upload.

**Words**
1. Re-transcribe the cut and scan for the same word or phrase twice in a row. Listen at every hit.
2. Read the re-transcription against the script for stumbled or mispronounced takes; swap in a clean take.
3. The first word after every clip and after the sponsor read is whole.
4. Filler connectors are out, and no clip repeats a line.

**Frames**
5. No V1 piece shorter than about 0.11 s. List them; remove or absorb each one (J81: "cut this rogue frame of me", three times).
6. No shot change inside any research clip's used range (scene-change scan at head and tail).
7. No black or dark frames except after the final fade: `ffmpeg -i cut.mp4 -vf blackdetect=d=0.03:pix_th=0.10 -an -f null -`, then look at the frames around every transition.
8. Step through the frames around any A-roll cut that no graphic covers. A face that jumps or flickers gets moved to a pause or covered (J81 v2: "not sure what's going on with my lips here but it looks glitchy").

**Clips**
9. Each clip ends on a finished thought and carries enough of the speaker to make its point.
10. Anything Emmett cut stays cut: after every round, search the whole timeline for the source file of each removed clip.

**Graphics**
11. No card on screen before its content.
12. Specifics on screen when he recites them, the real quote when he quotes, an info card over every stretch of facts.
13. A logo for each company named, a picture for each person named (ad libs included).
14. A top-left tally for every counted list.
15. One style per kind of graphic across the episode.
16. His own footage is labelled with event and date.
17. Long plain stretches alternate wide and punched-in.

**Transitions, sponsor, audio**
18. Glitch transition at montage boundaries; no dip to black anywhere.
19. Sponsor read: the same logo transition with its sound at both ends, ad music audible under the read, progress bar along the bottom, sponsor's conditions met.
20. Outro music as low as the intro bed.

In the delivery message, list anything in the gate that is knowingly not done, with the reason. That list is for things only Emmett can supply (a line he never recorded, a decision that is his). Anything Claude can place, capture, generate or find is done before upload, not listed.

## 7. Revision rounds, the final and publish copy

- **Revision rounds** follow core section 4 ("Closing a round of notes"). On LSN, also re-time the green chapter markers after any ripple (they do not move with ripple removes) and update the cue list.
- **Review uploads are 1080p; the final is 4K.** When Emmett calls a version final, export 4K (the sequence is 3840×2160) into the job's `Exports/` with the bridge's `export_sequence` and the Media Encoder system preset `YouTube 2160p 4K.epr` (J83: 14 min, 4.1 GB, about 38 Mbps; the temp file Premiere writes is described in core section 7), check it (length, every frame decodes, audio identical to the checked 1080p review file) and say in the delivery line which size went up. Never call an upload final yourself.
- **Before he takes the project over or exports it himself**, confirm every media path in the `.prproj` is on the shared drive and nothing is offline (parse the gzip XML for paths), tell him, then stop editing and saving the project until he says otherwise.
- **Agent Opus source sections**: when he wants clean sections for Agent Opus, export story sections of 25 to 45 s each (A-roll only, no graphics) into `Assets/Footage/AO sections/`, named `J## AO n - <what it covers>.mp4`. Show a credit estimate before running Agent Opus.
- **YouTube description** (J81, corrected on J83): save as `Assets/Scripts/J##_YouTube_Description.txt`, plain text, and paste it in chat as one code block. The file holds the description and nothing else, in the order of his live descriptions (the script skill holds the template). A file that also carried the pinned comment, the full source list and tags came back as far too long and not what was asked for. Before writing, read his last two live main-video descriptions and match them (on youtube.com: `fetch('/watch?v=ID')`, the `"shortDescription"` field, printed about 950 characters at a time with `?`, `&` and `=` swapped out, or the output is cut or blocked). The pinned comment, the full source list and photo credits go in a second file, `J##_YouTube_Pinned_Comment_and_Sources.txt`, only when he asks for them. Nothing gets posted; Emmett approves first. No dashes of any kind. What the edit supplies:
  - timestamps from the exported video, not from the chapter markers: transcribe the export with word times, look at frames, and put each chapter on the second its section card and intro sentence start, named as the card reads. First at 0:00, written `0:00 Cold Open`, and the sponsor row is `<Product> Ad`. On J83 the markers ran 2 s late at two chapters;
  - the sponsor block and pinned comment exactly as the sponsor wrote them, and the sponsor's name kept out of the title;
  - no photo credits in the description (his live ones carry none); they go in the sources file when he asks for it;
  - credits exactly as his live descriptions carry them, with no one added;
  - the sponsor's current code and link, from the sponsor's latest brief;
  - sources for what is in the cut only. The script's draft description predates the cut: drop sources for material that was cut, add the ones for clips and stills that were added, and check every URL against the job's scripts;
  - YouTube's limits: 5,000 characters for the description, 500 for tags. If the full source list doesn't fit, keep the main sources in the description and put the full list in a reply under the pinned comment;
  - the standing links (Patreon, channel membership, shop), copied from his live descriptions. Use a `[link]` placeholder only for something that is in neither the job folders nor his live descriptions, and name it in the delivery line;
  - the source list built by script from the script master (J83: `_claude-work/desc83.py`). Each source is found by a label key that must match exactly one URL, because a loose key ("Nature Communications") pulled the wrong story on the first try.
- **Tags**: one comma-separated line he can paste, under YouTube's 500 characters. Start from the tags of the last comparable video (the `"keywords"` field on the same watch-page fetch), keep the evergreen aging terms in both spellings, change the year terms, and add this episode's named therapies, drugs and people.
- **Info cards** (J83: "note all the times I mention things like videos on the channel or members content and go into the youtube studio and edit the video to add a card at those moments and link the appropriate thing"):
  - List every spoken call-out to a channel video or to members content from the export's word-timed transcript, and tell him the plan before opening Studio. YouTube allows 5 cards a video: with more call-outs than that, keep the ones he points at most directly and say which were left out.
  - Each card starts on the second he names the thing and links the video whose thumbnail is on screen at that moment. Members-only videos can be picked.
  - In YouTube Studio: the video's Details page, Cards, `+ Card`, Video. Click the "Search your videos" box, wait a second, click it again, type, and check the text landed before picking a tile (the first click after the picker opens is ignored). Type the start in the new card's time box as `MM:SS:FF` and press Return. Save (top right), then reopen the editor and confirm every card held.
  - Studio has to be signed in already in the browser. A Google sign-in or passkey prompt is his to answer, and with two browsers connected, ask which one.
  - Change nothing else on the video (title, description, visibility). If the live description differs from the delivered file, tell him and let him decide.
