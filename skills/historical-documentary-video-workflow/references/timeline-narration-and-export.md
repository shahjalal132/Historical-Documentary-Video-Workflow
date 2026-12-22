# Narration, timeline and export

A working guide for `SYSTEM_PROMPT.md` Sections 5 and 7. Verified on the VideoExpress dev server on 2026-12-19 unless marked.

## Narration (once, then locked)
1. Write the script for the time after the intro (130–150 words per minute). Both history and construction must be in it.
2. **Import Media Text to Speech → Text to Speech Integration → CloneVoice.ai.** Category **System** → voice **Ethan Sterling** → keep **Boost Similarity v4.0 (Beta)** on → paste the script → **Import Speech**.
3. The audio is saved in **Media Library → My AI Audio** (a list of audio cards named after the script's opening words). Pause any autoplay. Read the duration from the details or the timeline without playing it. The Eiffel Tower narration (90 words) was 37.6 s, about 144 words per minute.
4. The panel needs the user's CloneVoice key in their VideoExpress profile. If it asks for it, or the voice is missing, ask the user. Never type a key. The fallback is generating in app.clonevoice.ai and importing through My CloneVoice.ai Audio.
5. A built-in text-to-speech voice (for example an Azure voice such as Christopher) is also available in the same dialog but is not the documentary voice. A take made that way is not used: leave it in the library, do not delete it, and do not place it on the timeline.
6. Never regenerate, trim, split, stretch or speed-change the narration to fit the video. If a name is mispronounced, regenerate the whole narration once with the name respelled phonetically.

## Intro endpoint
Two 10-second intro clips measure **10.125 s each**, so the intro ends at **20.25 s**. Use the measured sum for the narration start, not 20.0.

## Timeline
1. Make sure this production has its own project (Save Project As, done right after the first clip if the editor was empty), then open **Media Library → My AI Videos**.
2. Right-click each clip in story order (intro A, intro B, scene 1…N) → **Add to Timeline**. Clips are appended to the upper track (track 1).
3. Click the track's **Auto Align Clips** to close any gaps (the clips butt end to end).
4. Open **My AI Audio**, drag the narration onto the lower track (track 2), then set its start to the intro endpoint. In the dev run the dropped audio landed at 15.5 s and was moved to 20.25 s; with the visible UI use zoom and snapping, or right-click → **Properties / Resize and move** (not verified that it takes an exact value), and confirm the left edge by zooming in.
5. Documentary clips were generated with Video Only, so they have no audio track: nothing to mute. The intro clips keep their speech; the narration is untouched.
6. The narration's right edge = the film's end. Example: start 20.25 s + 37.642 s duration = 57.892 s.

## Cut only the excess
1. If the video track extends past the audio's right edge, zoom in on the end of the audio and put the playhead exactly on that edge.
2. Select only the last video clip that crosses it (audio unselected), click **Cut** (scissors), then right-click the new right-hand chunk → **Delete**.
3. The exported film in the dev run measured 57.887 s for a 57.892 s audio end. Do not add a closing pause.
4. If the video already ends at the audio edge, skip the cut. If the last clip is too short, add coverage; never shorten the audio.

## Save and export
1. **Save** (the project already has its name). Wait for "Project is successfully saved."
2. **Export Video** → keep File name, Quality High, Resolution FullHD, Format mp4 → **Create**. For Vertical 9:16 keep the matching ratio.
3. A toast reports the queue position. The film appears in **My Videos** within a few minutes (1920×1080 for Landscape). Do not download unless asked.
4. If the Progress box shows, click **Close**, never Stop; check **My Videos** after a minute before exporting again.

## Checks before delivering (do not play the media)
- Every clip shows completed and belongs to this production.
- Timeline order is intro A, intro B, scenes in narration order; no gaps; narration starts at the measured intro end; the video ends at the audio edge.
- Export listed in My Videos; report its duration only if the app shows it.
- Say plainly that playback, pronunciation and lip-sync were not checked if you did not check them.
