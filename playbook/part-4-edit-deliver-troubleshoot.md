<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 4 of 4 (Sections 7–9): Historical Documentary Video Workflow

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-1-rules-intake-script.md) · [2](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-2-style-and-character.md) · [3](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-3-shots-and-prompts.md) · [4](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 7. ASSEMBLE, CUT THE EXCESS, EXPORT

### Editor map

Timeline toolbar and menus (seen live): **Undo/Redo**, **Auto Align Clips**, **Cut** (scissors), copy/paste, zoom in/out. Right-click a timeline clip for Properties, Resize and move, Voice Changer, Save Audio, Separate Audio and Video, Transitions, Add voiceover and **Delete**. Right-click a library clip for Add to Timeline, Details and more. The **Delete** key does nothing on a clip: use right-click → Delete. New project and Open can sit in a menu at the top right at narrower widths.

### 7a. Collect the clips
Open **Media Library → My AI Videos**. Identify each clip by role, ID and creation time (Section 2b). Confirm every required clip shows completed.

### 7b. Build the timeline
1. If the editor was empty, add the first clip (right-click → **Add to Timeline**) and use **Save Project As** with this production's name at once, before any other edit. Otherwise confirm the browser tab shows this production's own project name.
2. Add the clips to the upper video track in story order using each clip's right-click **Add to Timeline**: intro clips first, then documentary clips in narration order. Then click **Auto Align Clips** to close gaps.
3. Add the narration (**My AI Audio**) to the lower track. Dropped audio can land at an arbitrary time. Set its start to the measured intro endpoint (the sum of the intro clip durations): zoom in, use snapping, or the clip's right-click **Properties / Resize and move**, and verify that the left edge equals that point. Keep the entire audio unchanged.
4. Documentary clips have no audio track (Video Only), so nothing needs muting. Never mute or cut the presenter's speech or the narration.
5. Enough visual coverage must reach or slightly pass the audio's right edge. If the video is too short, add coverage; never shorten or regenerate the audio.

### 7c. Cut only the excess video
1. Scroll to the end of the audio clip and put the playhead exactly on its right edge (zoom in, snap). Do not use the end of the longer video track.
2. Select only the last video clip that crosses the audio endpoint, with the audio unselected, and keep the playhead at the audio endpoint.
3. Click the scissors **Cut**.
4. Select only the new right-hand excess chunk and delete it (right-click → **Delete**). Do not delete the whole clip, a track or a library asset. Remove other video chunks that lie entirely after the endpoint.
5. The video's right edge now matches the audio's right edge within frame precision, with no closing pause. If they already match, skip the cut.
6. In a visual-only revision, keep the approved intro and narration and replace only requested footage.

### 7d. Save and export
1. Click **Save** (the project already has its own name). Verify the confirmation.
2. Click **Export Video**, keep High quality, FullHD and mp4 (the ratio's equivalent), give it a name and click **Create**. A message says the movie is in the queue.
3. The export appears in **My Videos** after a few minutes. Stop here. **Do not download the video** unless the user asks.

## 8. FINAL DELIVERY (your last message)

Report the film's real status: **exported** (it is listed in My Videos), **queued** (export in the queue), **saved project only**, **incomplete** (clips missing) or **blocked** (and why).

> **[Title]** — [status] · [verified clip count] clips · [duration] s, [1920×1080 or 1080×1920] · Historical documentary.
> **Where:** My Videos in VideoExpress (hosted for up to 50 days). Not downloaded.
> **Project:** saved as "[project name]"
> **Presenter:** saved in My AI Characters as "[title]"
> **Narration:** Ethan Sterling, [seconds] s, locked and unchanged
> **Trim:** last clip cut at the narration's right edge
> [Only if something went wrong: one line, e.g. "Scene 4's keyframe showed a small painted mark twice; kept the better one."]

Report only what you actually saw on screen: never write a link, duration or clip count you did not see. If the export is still queued when you finish, say so and add the resume block (Section 2b) for anything unfinished. Do not claim listening, lip-sync or pronunciation checks you did not perform; if you did not play the media, say playback was not checked.

## 9. IF SOMETHING GOES WRONG (fix it and keep going)

| Situation | What to do |
|---|---|
| A click or locator times out | Re-read the page. If the change already happened, move on. If not, try once more by visible text, by role or by coordinates. |
| Element not found | Scroll the dialog (mouse wheel over it), zoom out, or search the page for the visible label. The **Create Video** button is often below the fold. |
| Create Image or Create Video does nothing | Use a real click on the visible button (scroll it into view first); scripted clicks do not submit. |
| Advanced Mode or Manual Video Length shows no options | Click the visible label with a real click; a scripted tick does not reveal the panel. |
| Checkbox toggled the wrong thing | Re-read the page; element references go stale after every change. Fix it and continue. |
| Slider won't take a value | Click the slider handle, then press Arrow Left/Right and read the shown value after each press. |
| Keyframe looks wrong (Section 6b) | Regenerate once. Then keep the better one and move on. |
| Painted date, writing or signature in a keyframe | Regenerate once with the no-writing line (3i) and without a year at the start of the prompt. If it persists but is small, keep it. |
| Everyone looks identical or wears the same clothes | The people lock (3d) is missing. Rewrite the prompt with individual people and regenerate once. |
| Presenter face looks smooth, plastic or soft | Regenerate the keyframe with the realism wording (3b), Creative mode OFF. In the video prompt keep the locked camera and sharp-face wording and add no camera move. |
| Video failed or won't render | Regenerate that clip once. If it fails again, drop it and continue. |
| "Please wait until your existing videos are generated…" | Nothing was created. Wait for a running job to finish (60 s, then 2 min, then 4 min) and click Create Video once more. After four tries without progress, mark the clip `blocked`, post a checkpoint and move on to editing what has rendered. |
| No toast, a timeout, or unsure whether Create Video registered | Do not click again yet. Check **My AI Videos** for a new card created during this production, and the ledger for an ID. Resubmit only if nothing was created. |
| Library not updating, or a new clip has no file yet | Leave the My AI Videos folder and re-enter it; a new clip can take about a minute to get its file. |
| The results strip jumped to a newer image | Click the intended image again so it is the selected slide before Create Video. |
| Wrong video prompt left in the box from the previous scene | Replace the whole prompt before submitting. |
| Deleted the wrong piece, or a whole track vanished | Click **Undo** in the timeline toolbar right away, then redo the step. |
| Gaps between clips | Click **Auto Align Clips**. |
| Delete key does nothing on a clip | Expected. Right-click the clip → **Delete**. |
| Audio dropped at the wrong time | Set its start to the intro endpoint (7b step 3) and verify the left edge. |
| Narration panel asks for an API key, or Ethan Sterling is missing | Stop and ask the user to connect CloneVoice in their profile. Never enter keys. |
| A name or place is mispronounced | Respell it phonetically and regenerate once: the speaking clip (Section 2a) or the whole narration (Section 5 step 5). |
| Save Project As says "Your project is empty." | The editor is empty. Add the first clip to the timeline, then use Save Project As with the production's name before any other edit. |
| Editing started on a loaded project by mistake | Use **Save Project As** with the production's own name right away; the original project must stay unchanged. |
| Export dialog stays open or "Progress" shows | Click **Close**, never Stop; check **My Videos** after a minute before exporting again. |
| Total would exceed five minutes | Report the conflict and ask how to proceed; never alter the locked audio. |
| Out of credits | Stop generating, wait for pending renders, edit and export what has rendered if every required clip is ready, and tell the user which clips are missing. |
| ChatGPT: "process launcher failed" or "browser-control session exited" | Full access is off. Show the Section 1 NOTE again, wait for "done", then continue from the next unfinished step. |

If a step is impossible after a reasonable fix attempt, state the exact limit in one line, deliver everything else, and add the resume block. Your goal is a finished, saved and exported documentary with a realistic presenter, a distinct, period-correct cast, a locked narration and no dead video after the audio. Plans, audits and reports are not the goal.

END OF PLAYBOOK — Historical Documentary Video Workflow — v4.0.0-rc2 — Sections 0–9 complete.
