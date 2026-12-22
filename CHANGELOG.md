# Changelog

## v4.0.0-rc4 (2026-12-22): one standalone system prompt

### Changed
- **`SYSTEM_PROMPT.md` now holds every instruction** (Sections 0–9). The prompt no longer opens a playbook from GitHub, so it works the same when pasted into a chat, added to a Project or copied from the community page.
- **Removed** `PLAYBOOK.md`, the four `playbook/` part files, `PROMPT_COMPACT.md` and `tools/split_playbook.py`; every file now points to `SYSTEM_PROMPT.md`.
- The instruction text is the same as v4.0.0-rc3, apart from wording that referred to the playbook files.
- **Added rule 16, keep going until the video is delivered,** and a Section 9 row for a closed browser session. A test run stopped after setup, before the first image, because its browser session ended and the agent took "browser only" as a reason to stop. The agent now reopens the browser, checks its ledger and continues; it ends its turn only with the final delivery, a user takeover, or a step that still fails after the Section 9 fixes.

## 4.0.0-rc3 (2026-12-22): switch presenter image style to Broadcast TV ENG (PBS/BBC)

- **What changed and why:** After the image-generation model changed, a 10-variation comparison test (Intro A, 10 s speaking presenter at the Roman Colosseum, 2026-12-22, dev server) selected **V7 — Broadcast TV ENG (PBS/BBC documentary)** as the best-looking realistic presenter style. Updated `PLAYBOOK.md` (3b, Section 4), `SYSTEM_PROMPT.md`, `PROMPT_COMPACT.md`, `SKILL.md`, and `documentary-look-people-and-prompts.md` to **`Image Type: Photorealistic (Cinematic)`**, **Creative mode OFF**, **Auto-enhance OFF**, with the exact PBS/BBC 2/3-inch ENG broadcast wording and neutral color profile (replacing the earlier 24 mm smartphone deep-DOF wording).
- **Housekeeping:** Added `tools/split_playbook.py` to regenerate `playbook/part-1..4`; trimmed `PROMPT_COMPACT.md` under 11,000 bytes; bumped all version markers to `v4.0.0-rc3`. Production (`https://app.videoexpress.ai/`) remains the default server everywhere.
- **Not yet verified:** Full end-to-end documentary run with the new Broadcast TV ENG presenter style (this test covered Intro A only), the production server, and Vertical 9:16.

## 4.0.0-rc2 (2026-12-21): lock V4 presenter style and new default presenter (Nathan Cole)

After a full 2-minute dev-server test run (The Panama Canal, 124.36 s, 16 clips) and a 10-variation presenter image-style comparison:
- **New default presenter:** **Nathan Cole** (25-year-old man, short dark brown hair, faint stubble, crisp plain white formal cotton button-front shirt, charcoal gray tailored dress trousers, black belt/shoes, locked warm medium-low baritone General American voice anchor), replacing Daniel Reed.
- **Locked V4 presenter image style:** switched from `Photorealistic (Cinematic)` + `50 mm lens, soft directional light` to **`Image Type: Human`**, **Creative mode OFF**, and **24 mm handheld smartphone deep depth-of-field** wording (`NO fake creamy portrait bokeh`, unretouched natural daylight skin, zero studio polish).
- **Consistency fixes:** version markers bumped to rc2; the voice anchor now matches the 25-year-old presenter and keeps the "same accent, pitch, rhythm" line; Save Project As works with an empty editor (save right after the first clip) across the playbook, skill, agent files and docs; the image-enhancer re-check is in Section 4 steps 2 and 6; a troubleshooting row for "Your project is empty."; the Eiffel example is marked as an rc1 production.
- **Verified dev-server quirks noted:** empty timelines reject `Save Project As` (`"Your project is empty."`), and editing `Image Prompt` or toggling Consistent Character automatically re-checks `Automatically enhance my image prompt`.

## 4.0.0-rc1 (2026-12-20): rewrite for VideoExpress 4.0 in the playbook layout

The Historical Documentary workflow, rebuilt for VideoExpress 4.0 and packaged like the other playbook repos (a short `SYSTEM_PROMPT.md` loader, a full `PLAYBOOK.md` with an END OF PLAYBOOK marker, four part files, ChatGPT setup, compact prompt, agent files, docs, an example and a skill). The previous workflow (rev 25e4ac3, 3.5 interface) is replaced; its story rules, locks and timeline ideas are kept where they still apply.

**Tested on the VideoExpress dev server only (2026-12-19).** Production is not verified.

### What changed in how it works

| Area | Previous | Now | Why / evidence |
|---|---|---|---|
| Packaging | One `SYSTEM_PROMPT.md` with everything | Short loader prompt + `PLAYBOOK.md` + four parts + compact backup + ChatGPT setup + AGENTS/CLAUDE | Same layout as the other playbook repos; the loader works around pasted-prompt length limits |
| Operating rules | Browser rules scattered | Section 0: no preflight, no approval rounds, platform confirmations respected, Full access note, ledger and checkpoints, resume block | Matches the playbook house style; resumable sessions |
| Narration | Generate in app.clonevoice.ai, import via My CloneVoice.ai Audio | Import Media → Text to Speech Integration → CloneVoice.ai (System, Ethan Sterling, Boost Similarity on); old route kept as fallback; the agent never enters keys | Worked in the run (37.6 s). Needs the user's key connected |
| Presenter reference | Save Image → pick it as Reference Photo | **Save character** once, **Use Character** for each scene | Verified: Use Character fills Reference Photo 1 |
| Presenter realism | "photorealistic … natural skin texture", Creative mode on | "Real photograph, not a render", camera/lens/light, explicit skin detail, "never waxy…", **Creative mode off** | Manual QA: first version looked plastic; fixed in the new sheet and keyframes |
| Face sharpness | Not addressed; push-in on intro B | Locked-off camera, "tack-sharp … no smoothing, no motion blur, no focus drift", no camera moves while speaking | Manual QA: face was blurry; new clips are sharp at 1, 4 and 8 s |
| Documentary clip prompts | `Total duration`, `SHOT 1 (0-3s)` blocks | One flowing present-tense paragraph with "Hard cut to…"; no timestamps | 4.0 prompt guidance (no timestamps or bullets); all cuts rendered |
| Documentary audio | Generated with sound, volume set to 0 on the timeline | **Video Only (No Sound)**; no mute step | Silent clips have no audio track |
| People in scenes | One shared costume for all workers | **People lock**: every person has own age, face, build, hair and garment | Manual QA: workers looked like twins in identical clothes; fixed in all scenes |
| Keyframe checks | Inspect keyframes | Also painted dates, counts, twin people, face texture; regenerate once | Eiffel D4 painted "1887"; "exactly four" made it worse |
| Clip length | about 5 s per scene | 5–7 s; 7–8 s for several people or actions | 5 s with four people was static; 7 s with one cut moved |
| Timeline | Drag, mute, cut | Right-click Add to Timeline, **Auto Align Clips**, exact narration start, Cut, Delete | Worked in the run; dropped audio lands at a random time |
| Project safety | Not mentioned | **Save Project As** before any edit | Plain Save overwrites the last loaded project |
| Concurrency | Not mentioned | About three video jobs at once; wait and retry | Seen in tests |
| Delivery | "Stop after export" | Real-status delivery message, ledger, resume block, troubleshooting table | Playbook house style |

Unchanged: the four intake questions and defaults, the history + construction story structure, narration generated once and never edited, the watercolor style lock, the clothing, movement, equipment and architecture locks, the final cut at the audio's right edge, save and export without download, the visible browser, no sharing, no routine playback.

### Not yet verified
- The production server (labels, voice IDs, the CloneVoice integration).
- Vertical 9:16 end to end; films longer than 60 seconds; other topics.
- Whether right-click **Properties / Resize and move** sets an exact audio start time (the run set it through the timeline model, not the visible UI).
- A listening review of pronunciation and voice match.

Evidence: the Eiffel Tower dev run and fix pass (`examples/eiffel-tower.md`) and the image-to-video / text-to-video tests of 2026-12-19.
