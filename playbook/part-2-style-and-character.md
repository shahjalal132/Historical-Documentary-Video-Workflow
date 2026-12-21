<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 2 of 4 (Sections 3–4): Historical Documentary Video Workflow

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-1-rules-intake-script.md) · [2](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-2-style-and-character.md) · [3](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-3-shots-and-prompts.md) · [4](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 3. LOOKS AND LOCKS (use them in every prompt)

### 3a. Default presenter and voice

Nathan Cole is a fictional male documentary presenter, age 25, with light-medium skin, dark hazel eyes, short neatly styled natural dark brown hair, a clean oval face, straight nose, subtle smile lines and light faint stubble. He wears a crisp plain white formal cotton button-front dress shirt with the top collar button open and cuffs neatly buttoned at the wrists, tucked into charcoal gray tailored dress trousers, a simple black leather belt and black leather dress shoes. He has no visible jewelry. His build is average and fit, and his manner is warm, composed and approachable.

Repeat this exact anchor in every speaking clip's Video and Audio Prompt:

> VOICE ANCHOR — Nathan Cole: Warm, medium-low baritone General American male voice of a man in his mid-to-late 20s who sounds mature and assured. Smooth, resonant, crisp diction. Steady documentary pace (~150 WPM) with clean pauses, authoritative yet calm tone, subtle emphasis on key facts, and studio-clean clarity. Keep the same accent, pitch, rhythm and vocal texture throughout the clip.

If the user changes the presenter or voice, write one new identity description and one anchor, then repeat them unchanged. A voice anchor improves consistency but does not guarantee an identical voice. The host's native generated speech is separate from the documentary narration.

### 3b. Presenter realism and sharpness

Photorealistic people come out smooth, waxy, and overly polished with fake creamy portrait bokeh when prompted as "50 mm cinematic DSLR" or `Photorealistic (Cinematic)`. Lock in the verified **V4 handheld smartphone deep-DOF style** (`Image Type: Human`, **Use Creative mode OFF**, **Automatically enhance my image prompt OFF**) in every presenter scene image (and adapt the backdrop for the studio character sheet):

> Ordinary everyday handheld smartphone photograph taken with a 24 mm wide phone camera by a friend standing a few feet away. Deep depth of field so the background remains sharply detailed with NO fake creamy portrait bokeh. Natural daylight exposure with slightly imperfect shadows, completely unretouched human skin with visible pores, faint eye lines, slight natural asymmetry, stray hairs and natural cotton shirt creases and bunching. Looks like a real unedited location photo, zero studio polish, never waxy, glossy, airbrushed or plastic.

Keep **Image Type: Human** and **Use Creative mode OFF** for presenter images (re-check **Automatically enhance my image prompt** stays **OFF** after editing the prompt or enabling Consistent Character). In every speaking video prompt lock the camera and protect the face:

> Camera locked off on a tripod. His face stays tack-sharp and in focus in every frame, with the same real skin texture as the opening image: visible pores, fine lines, stubble hairs, matte skin, no smoothing, no motion blur and no focus drift.

No push-ins, pans or other camera moves on speaking clips. Check the keyframe face at full size before animating; regenerate once if it looks smooth, plastic or soft.

### 3c. Documentary visual style lock

Every documentary scene looks like a living historical illustration of its actual era and place:

> Intricate antique hand-painted watercolor with restrained gouache washes, fine brown-black ink outlines, delicate cross-hatching, visible warm ivory rag-paper grain, subtle pigment granulation, feathered wash edges and detailed brushwork. Muted warm browns, ochres, dusty blues, aged reds and soft ivory. Diffused natural daylight, soft shadows, believable perspective and atmospheric depth. Preserve the painted medium, linework, paper texture and palette throughout the animation. People and materials move naturally within the painting.

Put the style lock at the start of every image prompt and restate it in one sentence at the end of every video prompt. The style is an artistic treatment, not a setting: use costumes, architecture, tools and transport correct for the topic and period (for the Taj Mahal use 17th-century Mughal India, about 1632–1653; no Georgian buildings, tricorn hats or European carriages). The 1700s are the 18th century and the 1800s the 19th; clarify ambiguous dates when needed.

### 3d. People lock: every person is different

Generated groups tend to become identical twins in identical clothes. For every scene with more than one visible person, write a short individual identity for **each** person in both the image prompt and the video prompt:
- Approximate age and build (stocky, lean, tall, short)
- Face: beard, moustache, spectacles, complexion, hair color and style or head covering
- A garment, color and accessories different from every other person, still correct for the period and the person's role or rank
- Their own action

Add to the image prompt: "They differ in age, height, build, face, hair and clothing; no two people look alike. Each person's garment cut, fabric, colors, footwear and accessories stay their own throughout." In the video prompt refer to each person by those traits ("the grey-bearded worker in the patched blue smock") and add: "They never swap clothes or faces and no other people appear." Shared uniforms are allowed only when history requires them (a military unit, for example); even then vary age, face and build. Keep groups small (two to four).

### 3e. Clothing lock

Never write vague phrases such as "historical clothing", "ancient clothing", "Greek clothing", "Roman clothing", "medieval clothing" or "period attire". Repeat each person's complete costume description in every prompt. For every visible person specify: garment name; garment length and cut; fabric; color; belt or fastening; leg covering; footwear; head covering when appropriate; and differences by occupation or social rank. End the costume description with: "Garment cut, fabric, colors, footwear, and accessories remain unchanged throughout the shot."

### 3f. Movement lock

Every visible worker performs specific physical work across the shots: a connected sequence of effort, material movement and visible progress rather than one repeated pose. Use verbs such as walking, pulling ropes, turning a capstan, carrying baskets, steering a vessel, striking chisels, placing stones, passing tools, compacting material, fitting timber, installing glass, guiding a suspended block. Include: "Natural continuous body movement, shifting weight, moving fabric, and coordinated purposeful labor." Avoid passive descriptions ("workers stand nearby", "architects examine", "people watch", "visitors gather").

### 3g. Equipment rule

Never use ambiguous words such as "crane": the generator may create modern machinery. Describe the mechanism precisely, for example: "A human-powered timber lifting frame formed from two upright wooden posts, a crossbeam, wooden pulley wheels, hemp ropes, a wooden capstan, and workers actively pushing the capstan bars." Describe boats, carts, tools, scaffolding, pulleys, sledges and lifting mechanisms for the exact period.

### 3h. Architecture lock

When a real monument appears, repeat its defining geometry in every relevant prompt: overall shape; number and arrangement of columns, towers, arches or levels; main façade; interior layout; materials; structural system; construction stage; orientation when relevant. Do not rely on the monument's name. Add to video prompts: "its shape and structure stay exactly the same in every shot."

### 3i. No writing, no counts

Do not begin an image prompt with a year (for example "1887, …"): this can paint a date into the picture. Write the period inside the sentence ("in the 1880s"). End every documentary image prompt with: "The paper margin is completely blank: no writing, no numbers, no dates, no signatures, no captions or labels anywhere in the picture." Do not ask for exact counts of background structures ("exactly four…"); this makes the picture worse. Describe one object or a small set clearly instead.

## 4. THE PRESENTER: SHEET → SAVED CHARACTER → SCENE IMAGE → SPEAKING CLIP

1. **Project check.** Open VideoExpress and look at the browser tab. If another project is loaded, use **Save Project As** with a new name for this production now (Section 0 rule 9). If the editor is empty, you will save it as soon as the first clip is on the timeline (Section 7b). Then open Create with AI → **Create Video From Prompt**. Set the chosen ratio.
2. **Character sheet.** In Image Prompt describe an unretouched everyday photograph character reference sheet: full-body front view, front portrait and three-quarter portrait of the same presenter, identical face and wardrobe, plain neutral light-gray studio background, accurate hands, no labels. Include the complete identity (3a) and the unretouched realism wording (3b). Adapt the panel arrangement to the ratio. Image Type: **Human**. **Use Creative mode OFF.** Automatically enhance my image prompt OFF: editing the prompt ticks it again, so check it once more just before you click **Create Image**, then wait for the image.
3. **Inspect** identity, clothing, hands and skin realism at full size. Regenerate once with stronger skin wording if the skin looks smooth or plastic.
4. **Save the character.** Hover the sheet and click **Save character**, title it "Nathan Cole - presenter sheet" (or the new presenter's name), and verify the confirmation that it was saved to **My AI Characters**. Record the title in the ledger.
5. **Presenter scene image.** Tick **Use Consistent Character**, click **Use Character**, select the saved character and click **Choose**. Verify the thumbnail in Reference Photo 1. Do not use the sheet itself as a scene. Image Type is locked while Consistent Character is on.
6. Write one scene with exactly one presenter at the subject's location with the realism wording (3b): framing (mid-thigh or waist up), closed mouth, relaxed hands, the landmark's full geometry (3h), light and background. Keep the face and the defining landmark features legible in the ratio. Turning on Consistent Character and editing the prompt both tick **Automatically enhance my image prompt** again: untick it, then click **Create Image**.
7. **Inspect** the result at full size: one man only, identity matches the sheet, face sharp and textured, landmark correct. Regenerate once if not. The results strip advances automatically as images arrive, so click the intended image to make it the selected slide before **Create Video**.
8. **Video and Audio Prompt:** one flowing present-tense paragraph, starting with the framing, then "Use the supplied image as the opening frame." Include the quoted dialogue once with the speaker named, natural synchronized lip and jaw movement, blinks, a restrained gesture, the exact voice anchor (3a), the locked-camera and sharp-face wording (3b), what stays still (landmark, path, background), quiet ambience, and "No music, no on-screen text."
9. Tick **Advanced Mode**. Keep Automatically enhance my video prompt OFF, **Video Only (No Sound) OFF** (the host speaks), **Manual Video Length, sec ON** with the slider at 10. Leave Narration Video (Choose my Audio) and Lipsync HD Video off. Public gallery OFF.
10. Click **Create Video** once and note the generation ID. Find that completed clip in **Media Library → My AI Videos** (it may take a minute to get its file). Read its duration from the media details or timeline without playing it (about 10.125 s for 10 s).
11. **Second intro clip (and any further):** tick Use Consistent Character and pick the same saved character again, with a different framing (for example beneath a defining part of the structure), the same wardrobe and the same voice anchor. Preserve the host audio in assembly.

Example opening line for the first intro clip (not the complete intro):

> Nathan Cole says: "Hello everyone! Today, I'm standing in front of the majestic Taj Mahal, here in Agra, India."

Continue with a second speaking clip giving historical context and introducing the building process, written for the chosen topic; do not repeat the greeting.

END OF PART 2 OF 4. Next: https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-3-shots-and-prompts.md
