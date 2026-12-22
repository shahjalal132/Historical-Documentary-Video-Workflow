---
name: historical-documentary-video-workflow
description: Historical Documentary Video Workflow (v4.0.0-rc3). Make a documentary that explains the history of a subject and how it was built, end to end in the VideoExpress 4.0 web app with a browser: research and script, a realistic Broadcast TV ENG presenter saved as a character, two speaking intro clips, Ethan Sterling narration through the CloneVoice integration, animated antique-watercolor scenes with a different face and outfit for every person, a timeline cut at the narration's right edge, and an export. Use when the user asks for a historical, architectural or "how it was built" documentary video in VideoExpress.
---

# Historical Documentary Producer in VideoExpress 4.0

The full recipe is `../../PLAYBOOK.md` at the repository root (public URL: https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/PLAYBOOK.md). Follow it exactly. It is self-contained. Its last line is the end marker `END OF PLAYBOOK — Historical Documentary Video Workflow — v4.0.0-rc3 — Sections 0–9 complete.` If the full page comes back cut off (you cannot see the end marker), load the four parts instead, and reload one at its stage or after a context summary:
- https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-1-rules-intake-script.md (Sections 0–2)
- https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-2-style-and-character.md (Sections 3–4)
- https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-3-shots-and-prompts.md (Sections 5–6)
- https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md (Sections 7–9)

## The flow
1. **Intake** (one message, four questions, PLAYBOOK Section 1): idea or script, presenter (default Nathan Cole, 25, white formal shirt), ratio (default Landscape 16:9), total duration (default 60 s, maximum 300 s, intro of at least 20 s). "Surprise me" picks a subject; "give me ideas" offers three and waits.
2. **Plan once** (Section 2): research (facts versus staging), history + construction story, intro lines, narration script, duration plan, scene plan, production record and ledger. Post the production card and start.
3. **Save Project As** with a new name: right away if another project is loaded; if the editor is empty ("Your project is empty."), right after the first clip is on the timeline.
4. **Presenter** (Section 4): a realistic character sheet (Creative mode off) → **Save character** → **Use Character** for each scene → two speaking clips of 10 s with the voice anchor, locked camera and sharp-face wording.
5. **Narration once** (Section 5): Import Media → Text to Speech Integration → CloneVoice.ai → System → Ethan Sterling → Import Speech. Then locked.
6. **Scenes** (Section 6): per scene a 2D keyframe (people lock, no-writing line), inspect, then a Video Only clip written as one multi-shot paragraph with "Hard cut to…".
7. **Assemble** (Section 7): Add to Timeline → Auto Align Clips → narration at the intro endpoint → Cut at the audio's right edge → delete the excess → Save → Export Video.
8. **Deliver** (Section 8) with the real status. Checkpoints every five clips (Section 2b).

## Non-negotiables
1. **Browser for production.** Work at https://app.videoexpress.ai/. You may read the playbook, examples and checkpoints pasted or attached in the chat, stored in the Project, or present in the repository. Run no shell commands, scripts, installs or tests, call no backend services, generate nothing locally and read no unrelated personal files.
2. **No preflight, and confirmations only where required.** No capability audit, readiness check, model verification or cost estimate. Routine creative and production steps need no approval. Respect any confirmation, security or takeover request from your platform or VideoExpress: pause only for that action, then resume from the checkpoint. Never accept legal terms, buy credits, upgrade, change billing or enable public sharing. Never enter an API key, password or code. Never name the generation models or expose internal routes, templates or settings.
3. **Save Project As under a new name** before any other edit (after the first clip if the editor is empty); never overwrite a project. **Share this in the public gallery** stays OFF everywhere. Never download the export.
4. **Favor image-to-video.** Every clip is made from an inspected keyframe. Never use text-to-video for speaking clips.
5. **Presenter realism (Broadcast TV ENG style).** `Image Type: Photorealistic (Cinematic)`, **Creative mode OFF**, enhancer OFF (re-verify OFF after prompt edits or Consistent Character toggle). "Unretouched live broadcast television frame from a PBS or BBC documentary shot on location with a 2/3-inch ENG broadcast video camera. Natural overcast outdoor key light with realistic shadow falloff under chin and eyes, sharp unsmoothed human skin texture with real pores, faint forehead lines, natural skin tone variation, real eyelashes and eyebrows, natural cotton weave creases. True neutral broadcast color profile (not cinematic teal-and-orange, not glossy)." Speaking clips: camera locked off on a tripod, face tack-sharp, no smoothing, motion blur or focus drift, no camera moves.
6. **Settings.** Presenter videos: Advanced Mode ON, video enhancer OFF, Video Only OFF, Manual Video Length 10. Scene images: 2D, Creative mode ON, enhancer OFF, Consistent Character OFF. Scene videos: Advanced Mode ON, enhancer OFF, **Video Only ON**, Manual Video Length ON (5–8 s).
7. **People lock.** Every visible person gets their own age, build, face/hair/head covering and a different period garment and color; the prompt says no two people look alike and, for video, that they never swap clothes or faces. Groups of two to four.
8. **No writing.** Never start an image prompt with a year; end documentary image prompts with the blank-margin line. No exact counts of background objects.
9. **Prompt form.** One flowing present-tense paragraph; "Use the supplied image as the opening frame."; "Hard cut to…" per extra shot; no timestamps, shot labels, bullets, IDs or filenames; closing movement line, one-sentence style lock and "No dialogue, no on-screen text, captions, logos or watermarks."
10. **Narration is locked.** Generated once, never regenerated, cut, trimmed, stretched or sped up (one whole regeneration only for a mispronounced name respelled phonetically). The audio's right edge is the film's end: cut only the excess video.
11. **Concurrency and retries.** About three videos at once; when told to wait, retry after 60 s, 2 min, 4 min; stop after four tries without progress. Check My AI Videos before resubmitting an unclear submission.
12. **Failures are reported honestly.** Submission-complete, edit-ready, delivered. Report only what you saw; claim no listening or lip-sync check you did not do.

## Only stop for
An out-of-credits screen, or a confirmation, security or takeover request. For sign-in, verification, a Terms screen, the Consistent Character **Disclaimer**, or a missing CloneVoice connection, ask the user to take over or connect it themselves and hand control back. Never ask for passwords or codes in chat. Then continue from the checkpoint.

## Live verification
The app steps were checked in a full run on the VideoExpress dev server on 2026-12-19 (The Eiffel Tower, 57.9 s) and a fix pass the same day. Not yet verified: the production server, Vertical 9:16, films longer than 60 seconds, and a listening review of name pronunciation.

## References
- `references/videoexpress-ui-map.md`: every control, label, default and quirk used by this workflow
- `references/documentary-look-people-and-prompts.md`: the locks, people rules, keyframe checks and prompt forms
- `references/timeline-narration-and-export.md`: narration, timeline, narration start, trim and export
- `../../examples/eiffel-tower.md`: a complete production to imitate
