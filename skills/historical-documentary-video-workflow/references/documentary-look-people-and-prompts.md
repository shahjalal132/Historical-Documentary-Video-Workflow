# Documentary look, people and prompts

A working guide for writing the prompts in `PLAYBOOK.md` Sections 3, 4 and 6. Everything here was verified in the dev-server run and its manual-QA fix pass (2026-12-19). Copy-ready finished prompts are in `../../../examples/eiffel-tower.md`.

## Prompt skeletons

**Presenter image** (`Image Type: Human`, Creative mode OFF, Auto-enhance OFF; use `Use Character` for presenter scenes):
`Ordinary everyday handheld smartphone photograph taken with a 24 mm wide phone camera by a friend standing a few feet away at [location]. [Exactly one man, the 25-year-old presenter from the reference: short dark brown hair, faint stubble, crisp plain white formal cotton button-front dress shirt (top button open, natural fabric bunching), charcoal trousers]. He stands [where] at the [left/right] third of the frame, framed from [mid-thigh/waist] up, [closed mouth, relaxed friendly expression, natural hands]. Crucially authentic smartphone optics: deep depth of field so [landmark with full geometry] remains sharply detailed with NO fake creamy portrait bokeh. Natural daylight exposure with slightly imperfect shadows, completely unretouched human skin with visible pores, faint eye lines, slight natural asymmetry, stray hairs and zero studio polish. Never waxy, glossy, airbrushed or plastic. Looks like a real unedited location photo.`

**Presenter video:** `[Shot], camera locked off on a tripod. Use the supplied image as the opening frame; this is real documentary camera footage, not animation. The presenter … says in a warm, friendly American voice, "[line]" His lips and jaw move in natural sync with each word, he blinks naturally, [one gesture], and finishes with [closing expression]. His face stays tack-sharp and in focus in every frame, with the same real skin texture as the opening image: visible pores, fine lines, stubble hairs, matte skin, no smoothing, no motion blur and no focus drift. [VOICE ANCHOR in one sentence]. [What stays still]. Quiet [ambience]. No music, no on-screen text.`

**Scene image:** `[STYLE LOCK] Landscape frame. [Period and place]: [setting]. [Person 1 with age, build, face, full garment, action]. [Person 2 …]. They differ in age, height, build, face, hair and clothing; no two people look alike. [Tools, materials, background]. Each person's garment cut, fabric, colors, footwear and accessories stay their own throughout. The paper margin is completely blank: no writing, no numbers, no dates, no signatures, no captions or labels anywhere in the picture.`

**Scene video:** `Use the supplied image as the opening frame. [Period, place], painted in antique watercolor and ink. [Shot type and camera]: [named person] [concrete action with tool, load, destination]. Hard cut to [shot type]: [another person or detail, visible progress]. [Hard cut to … for the third shot.] Each keeps their own face, hair and clothing; they never swap clothes or faces and no other people appear. [Landmark shape stays the same.] Natural continuous body movement, shifting weight, moving fabric and coordinated purposeful labor. The painted watercolor medium, ink linework and paper grain stay the same in every shot. No dialogue, no on-screen text, captions, logos or watermarks.`

## What went wrong in the first run, and the fix

| Defect found in manual QA | Cause | Fix now in the playbook |
|---|---|---|
| Presenter looked plastic / fake portrait bokeh | "50 mm cinematic DSLR, soft directional light" with `Photorealistic (Cinematic)` | Locked V4 style: `Image Type: Human`, Creative mode OFF, 24 mm handheld smartphone deep-DOF prompt with NO fake creamy bokeh and unretouched daylight skin |
| Presenter face blurry in the clip | The video step softens faces; one clip had a slow push-in | Locked-off camera, "tack-sharp … no smoothing, no motion blur and no focus drift", no camera moves while speaking |
| Workers looked like twins in identical clothes | One shared outfit line for the whole group, no individual faces | The people lock: own age, face, build, hair and garment for each person; "no two people look alike"; name each by traits in the video |
| A date painted in a keyframe | The image prompt began with a year ("1887, …") | Write the period inside the sentence ("in the 1880s"); blank-margin line |
| Wrong number of leg stumps | "exactly four … in total" in a crowded background | Describe one foundation clearly; don't count |
| Riveting scene barely moved | Four people, three actions in 5 s with two cuts | 7 s with one cut; give crowded scenes 7–8 s |

## Keyframe inspection checklist (full size, before animating)
- Right era, costumes, tools, transport and construction stage; no finished monument behind an early platform.
- Each person looks different and keeps their own clothes.
- No painted dates, signatures, captions or text; no extra limbs or objects.
- Landmark geometry correct.
- Presenter images: one man only, identity matches the sheet, pores and lines visible, face sharp.
Regenerate once if it fails. If the second image is worse, keep the better and note it in the ledger.

## Locks to repeat
- **Voice anchor** in every speaking clip (exact text in `PLAYBOOK.md` 3a).
- **Style lock** at the start of every image prompt; one sentence at the end of every video prompt.
- **Costume** description per person in every prompt, ending with the unchanged-garments line.
- **Architecture** geometry whenever the landmark appears.
- **Equipment** described precisely; never "crane".

## Pronunciation
Names and places can be mispronounced in the presenter's speech and in the narration. Prefer short lines; after generating, check the result when you can. If it is wrong, respell phonetically inside the quoted line and regenerate that clip once (or regenerate the whole narration once with the respelled name). In the dev run "Eiffel" was transcribed "Eif Tower" in both versions of intro A: this is still an open question for review.
