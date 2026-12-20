<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 3 of 4 (Sections 5–6): Historical Documentary Video Workflow

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-1-rules-intake-script.md) · [2](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-2-style-and-character.md) · [3](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-3-shots-and-prompts.md) · [4](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 5. NARRATION: GENERATE ONCE, THEN PRESERVE

1. Write the narration (Section 2a) before generating. Check **My AI Audio** for completed narration that belongs to this production and reuse it if found.
2. Only if none exists: open **Import Media Text to Speech → Text to Speech Integration → CloneVoice.ai**. Choose Category **System** and the voice **Ethan Sterling** (use another narrator only if the user asks); keep Boost Similarity on. Paste the narration script and click **Import Speech**. The audio is saved to **My AI Audio**. Do not submit another job while it is processing. Pause any autoplay.
3. If the panel asks for a CloneVoice API key, or Ethan Sterling is not listed, stop and ask the user to connect their CloneVoice account in their VideoExpress profile (and export the voice in the CloneVoice app if needed). Do not enter keys. Only if the user prefers, fall back to creating the narration in https://app.clonevoice.ai/ (named "[Topic] — Ethan Sterling") and importing it through **VideoExpress → My CloneVoice.ai Audio**.
4. Read the completed audio's full duration from the timeline or details without playing it. Record it in the ledger.
5. The completed narration is **fixed**. Do not regenerate, rewrite, shorten, cut, split, trim silence, stretch or change its speed to match the video. Keep the whole asset with its pauses and ending. Another narration generation needs an explicit user request, with one exception: if the user reports a mispronounced name, regenerate the whole narration once with the name respelled phonetically. Timing differences are resolved on the video track.
6. The audio clip's right edge is the final video endpoint. Use that edge, not the last spoken word or a waveform silence boundary. Total runtime is the measured intro duration plus the audio duration. If that exceeds five minutes, report the conflict and ask the user how to proceed without altering the audio.

## 6. DOCUMENTARY SCENES: KEYFRAME → CLIP

### 6a. Plan the scenes

Divide the actual narration at phrase boundaries into chronological scenes, usually five to seven seconds, covering the full narration. Give a scene with several people or several actions seven to eight seconds, or use fewer cuts: five seconds is too short for four people doing three actions. Each scene must depict the narration at that moment: period and location, architecture and construction stage, period tools, people and roles, individual people and full clothing, concrete physical action, restrained camera movement, the style lock and the ratio. Keep timing and asset tracking in the ledger; never paste tracking IDs into generation prompts.

### 6b. Keyframe

In **Create Video From Prompt**: Image Type **2D**, **Use Creative mode ON**, automatic image enhancement OFF, **Use Consistent Character OFF** (historical workers use their own period clothing; never attach the presenter to documentary scenes). Paste the image prompt (style lock first, people lock 3d, no-writing line 3i) and click **Create Image**. Inspect the keyframe at full size before animating:
- the right era, costumes, tools and construction stage (an early platform has no finished monument behind it);
- each person looks different and keeps their own clothes;
- no painted dates, signatures or captions, and sensible counts;
- landmark geometry correct.
Regenerate a defective keyframe once; if the second attempt is worse, keep the better one and note the defect in the ledger.

### 6c. Clip

Select the intended keyframe (click it so it is the selected slide). Paste the video prompt (below). Tick **Advanced Mode**; automatic video enhancement OFF; **Video Only (No Sound) ON**; **Manual Video Length ON** with the planned seconds (the slider supports 3–10; lengths snap to about 0.04 s, so 5 s becomes 5.17 s, 6 s becomes 6.58 s, 7 s becomes 7.29 s). Public gallery OFF. Click **Create Video** once and note the ID. Documentary clips are silent: do not ask for ambience or effects. Make sure the prompt matches the selected image (period, people, task, construction stage) and replace stale text when advancing scenes.

### 6d. Video prompt format (multi-shot)

Write each clip as one flowing present-tense director paragraph: no timestamps, no SHOT labels, no bullet lists, no "Total duration" header.
1. Start with "Use the supplied image as the opening frame." and the period and place.
2. Describe the first shot with its camera, then each following shot introduced by "Hard cut to a (shot type):" with a different camera angle.
3. Keep the same people, wardrobe, tools, materials, construction stage and watercolor treatment across the cuts, and say so (people lock 3d).
4. Use two shots for a five-second clip and three shots for six to ten seconds.
5. Every work shot shows a concrete task and visible progress: hands contacting tools, the load's path, its destination and the result, at achievable speed, with forms, braces and tools consistent between angles.
6. Close with the movement line, the one-sentence style lock and: "No dialogue, no on-screen text, captions, logos or watermarks."

Keep all production metadata out of generation text: no scene codes or titles, UUIDs, reference IDs, filenames, URLs, job IDs or internal notes, and no bracketed metadata blocks. Supply the reference only through the image selector. Write constraints as positive statements of what must stay true.

### Worked example (a construction scene, two shots)

```text
Use the supplied image as the opening frame. Northern Qin frontier around 220 BC, painted in antique watercolor and ink. Medium side tracking shot: the stocky grey-bearded laborer in the faded patched blue tunic carries one loaded woven basket two short steps toward the low open timber form, gripping the rim with both hands, while the lean young laborer in the undyed beige hemp tunic and dark cloth head wrap draws a short leveling board toward himself beside the form. Hard cut to a high-angle close shot into the form: the carrier tips the basket with both hands and a small stream of earth pours into the visible interior while the young man holds his board clear; the basket visibly empties and a small heap forms. Hard cut to a low three-quarter medium shot: the carrier lowers the empty basket and steps back, and the young man lays the board across the new soil and pulls it toward himself, spreading the heap into a shallow even layer. The older man keeps his grey beard, ruddy face and patched blue tunic; the young man keeps his clean-shaven face, beige tunic and head wrap. They never swap clothes or faces and no other people appear. The open form, boards and braces keep their dimensions and positions. Natural continuous body movement, shifting weight, moving fabric and coordinated purposeful labor. The painted watercolor medium, ink linework, warm ivory paper grain and muted palette stay the same in every shot. No dialogue, no on-screen text, captions, logos or watermarks.
```

Adapt subject, details, ratio, clothing and actions to the narration. Cover materials, tools, transport and building methods across the film. For tamping show short firm strokes, then another angle on tool contact and settling soil, then workers stepping along to the next strip. For empty landscape shots use natural environmental movement instead of invented labor. A complete example production is in `examples/`.

END OF PART 3 OF 4. Next: https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md
