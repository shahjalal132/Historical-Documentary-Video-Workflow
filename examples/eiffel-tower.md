# Example production: The Eiffel Tower

> **Made with v4.0.0-rc1.** It uses the earlier presenter (Daniel Reed) and the earlier presenter photo wording. For rc2, use Nathan Cole and the Section 3a/3b identity, voice anchor and smartphone realism wording from `SYSTEM_PROMPT.md`; the scene, people, narration and timeline prompts still apply.

A complete production built exactly to `SYSTEM_PROMPT.md`, from the dev-server run of 2026-12-19 and its fix pass. These are the **final** prompts (after manual QA fixed the plastic presenter, the blurry face, the twin workers and the painted dates). Copy the shape, not the facts: rewrite the identity, period, people and actions for your own subject.

Dev-server numbers: 2 intro clips (10.125 s each) + 6 scenes, narration 37.6 s, export 57.9 s, 1920×1080. Not yet checked on production.

## Intake and plan

| Item | Value |
|---|---|
| Idea | The Eiffel Tower: why it was built (1889 World's Fair) and how (prefabricated wrought iron, hot riveting) |
| Character | Default Daniel Reed |
| Ratio / duration | Landscape 16:9 / 60 s (20 s intro + about 40 s narration) |
| Project name | `Eiffel Tower - v4 historical doc test v2` (Save Project As first) |
| Presenter character | My AI Characters: "Daniel Reed - presenter sheet v2 realistic" |
| Narration | CloneVoice integration, System, Ethan Sterling, Boost Similarity on, 37.6 s |

**Facts used:** built for the 1889 Exposition Universelle (centenary of the Revolution); competition opened 1886; Gustave Eiffel's company; foundations began January 1887; completed 31 March 1889; about 18,000 wrought-iron parts prefabricated at Levallois-Perret to a tenth of a millimetre; about 2.5 million rivets; parts carried by horse-drawn wagon to the Champ de Mars; four legs on masonry foundations; riveting teams of four; 300 m, the world's tallest structure until 1930. **Staging choices (not facts):** the rooms, faces, weather and camera angles.

**Intro lines**
- A: "Hello everyone! I'm standing beneath the Eiffel Tower in Paris, an iron giant that once shocked the whole city."
- B: "It was built for the 1889 World's Fair, and it rose in barely two years. So why was it built, and how?"

**Narration (generated once, locked)**
> In 1886, France wanted a showpiece for the 1889 World's Fair, a hundred years after the Revolution. Gustave Eiffel's engineers proposed a three-hundred-metre tower of wrought iron. In a workshop outside Paris, eighteen thousand parts were drawn and cut to a tenth of a millimetre. Horse-drawn wagons carried them to the Champ de Mars, where four legs rose from stone foundations. Teams of four drove red-hot rivets, two and a half million in all. In March 1889, after just over two years, the tallest structure in the world stood complete.

**Scene plan (planned seconds → actual)**

| Scene | Narration beat | Planned | Actual clip |
|---|---|---|---|
| 1 office plan | showpiece for the World's Fair | 7 s | 7.29 s |
| 2 drafting | engineers proposed the tower | 5 s | 5.17 s |
| 3 workshop | parts drawn and cut to a tenth of a millimetre | 6 s | 6.58 s |
| 4 wagons and foundations | wagons carried them; four legs rose | 5 s | 5.17 s |
| 5 riveting | teams of four drove rivets | 7 s | 7.29 s |
| 6 tower complete | stood complete | 7 s (trimmed to the audio edge) | 6.15 s on the timeline |

**Settings recap:** sheet and presenter images: Photorealistic (Cinematic), Creative mode OFF, enhancer OFF; presenter scenes with Use Consistent Character + Use Character. Intro videos: Advanced Mode ON, enhancer OFF, Video Only OFF, Manual Video Length 10. Scene images: 2D, Creative mode ON, enhancer OFF, Consistent Character OFF. Scene videos: Advanced Mode ON, enhancer OFF, Video Only ON, Manual Video Length per scene. Public gallery OFF everywhere.

**Timeline:** intro A 0–10.125 s, intro B 10.125–20.25 s, then scenes 1–6 aligned with Auto Align Clips; narration at 20.25 s; last clip cut at 57.892 s; Save; Export Video (High, FullHD, mp4).

---

## Character sheet

```text
Real photograph, not a render or illustration: a character reference sheet on a plain neutral light-gray studio backdrop, landscape layout with three views of the same man side by side: a full-body front view on the left, a front head-and-shoulders portrait in the middle, and a three-quarter head-and-shoulders portrait on the right. He is a fictional documentary presenter, age 42, with light-medium skin, hazel eyes, short neatly combed dark brown hair with slight gray at the temples, a defined oval face, straight nose, natural smile lines and neat short dark stubble. He wears a plain navy blue linen button-front shirt with the collar open and sleeves neatly rolled to just below his elbows, tucked into sand-colored tailored chinos with a simple brown leather belt, and brown leather casual shoes. No jewelry. Average fit build, warm, composed expression with a closed mouth. Shot on a full-frame camera with a 50 mm lens and soft directional window light from one side. True-to-life skin with visible pores, fine lines at the eyes and forehead, faint uneven tone and slight redness on the nose and cheeks, small natural asymmetries, individual stubble hairs and a few stray hairs; matte skin, real linen creases and wrinkles. Unretouched documentary photo look, never waxy, glossy, airbrushed or plastic. Identical face, hair and wardrobe in all three views, accurate relaxed hands, no text or labels.
```

Then hover the sheet → **Save character** → "Daniel Reed - presenter sheet v2 realistic".

## Intro A

Image prompt (Use Consistent Character + Use Character):

```text
Real photograph, not a render: a candid documentary still in landscape frame. Exactly one man, the presenter from the reference: age 42, short neatly combed dark brown hair with gray temples, neat short stubble, plain navy blue linen shirt with the collar open and sleeves rolled below the elbows, tucked into sand-colored chinos with a brown leather belt. He stands on the wide gravel path of the Champ de Mars in Paris at the left third of the frame, framed from mid-thigh up, facing the camera with a closed mouth, a calm friendly expression and relaxed hands at his sides. Behind him on the right, the Eiffel Tower rises fully visible: a square-based wrought-iron lattice tower with four curved splayed legs meeting at a first platform joined by decorative arches, tapering to a second platform and a slender top, open criss-cross dark reddish-brown ironwork. Green lawns and rows of trees line the path. Shot on a full-frame camera with a 50 mm lens in soft late-afternoon daylight. True-to-life skin with visible pores, fine lines at the eyes, faint uneven tone, individual stubble hairs and matte skin; real linen creases. Unretouched documentary photo look, never waxy, glossy, airbrushed or plastic.
```

Video and Audio Prompt (10 s):

```text
Medium shot, camera locked off on a tripod. Use the supplied image as the opening frame; this is real handheld-free documentary camera footage, not animation. The presenter in the navy linen shirt looks into the camera, smiles warmly and says in a warm, friendly American voice, "Hello everyone! I'm standing beneath the Eiffel Tower in Paris, an iron giant that once shocked the whole city." His lips and jaw move in natural sync with each word, he blinks naturally, lifts one open hand in a small welcoming gesture toward the tower, then lowers it and finishes with a relaxed closed-mouth smile. His face stays tack-sharp and in focus in every frame, with the same real skin texture as the opening image: visible pores, fine lines, stubble hairs, matte skin, no smoothing, no motion blur and no focus drift. He is an adult American man in his early forties speaking English with a natural General American accent, a warm medium-low pitch, smooth forward resonance, crisp consonants and polished diction, calm and friendly documentary delivery with steady pacing and brief phrase pauses; the same accent, pitch, tone and vocal character throughout. The tower, the gravel path and the trees stay still and keep their shape; only his face, his hand and a light breeze in the leaves move. Quiet outdoor ambience with a faint distant city murmur. No music, no on-screen text.
```

## Intro B

Image prompt (Use Consistent Character + Use Character):

```text
Real photograph, not a render: a candid documentary still in landscape frame. Exactly one man, the presenter from the reference: age 42, short neatly combed dark brown hair with gray temples, neat short stubble, plain navy blue linen shirt with the collar open and sleeves rolled below the elbows, tucked into sand-colored chinos with a brown leather belt. He stands at the right third of the frame beneath one of the Eiffel Tower's huge curved legs, framed from the waist up, turned slightly toward the camera with a closed mouth, a thoughtful friendly expression and relaxed hands. Behind and above him on the left, the massive riveted wrought-iron lattice of the leg curves upward from its pale stone base, dense criss-cross dark reddish-brown girders and visible rows of rivet heads. Shot on a full-frame camera with a 50 mm lens in soft late-afternoon daylight, face in sharp focus. True-to-life skin with visible pores, fine lines at the eyes, faint uneven tone, individual stubble hairs and matte skin; real linen creases. Unretouched documentary photo look, never waxy, glossy, airbrushed or plastic.
```

Video and Audio Prompt (10 s, no push-in):

```text
Medium close shot, camera locked off on a tripod. Use the supplied image as the opening frame; this is real documentary camera footage, not animation. The presenter in the navy linen shirt glances up at the iron leg beside him, turns back to the camera and says in a warm, friendly American voice, "It was built for the 1889 World's Fair, and it rose in barely two years. So why was it built, and how?" His lips and jaw move in natural sync with each word, he blinks naturally, raises his eyebrows slightly on the question, and finishes with a curious closed-mouth smile. His face stays tack-sharp and in focus in every frame, with the same real skin texture as the opening image: visible pores, fine lines, stubble hairs, matte skin, no smoothing, no motion blur and no focus drift. He is an adult American man in his early forties speaking English with a natural General American accent, a warm medium-low pitch, smooth forward resonance, crisp consonants and polished diction, calm and friendly documentary delivery with steady pacing and brief phrase pauses; the same accent, pitch, tone and vocal character throughout. The iron lattice and stone base stay still and keep their shape; only he moves. Quiet outdoor ambience with a faint distant city murmur. No music, no on-screen text.
```

## Scene style prefix (starts every scene image prompt)

```text
Intricate antique hand-painted watercolor illustration with restrained gouache washes, fine brown-black ink outlines, delicate cross-hatching, visible warm ivory rag-paper grain, subtle pigment granulation, feathered wash edges and detailed brushwork; muted warm browns, ochres, dusty blues, aged reds and soft ivory; diffused daylight, soft shadows, believable perspective and atmospheric depth. Landscape frame.
```

Every scene image prompt below = this prefix + the scene text. Scenes 1–4 end with the no-writing line: `No writing, numbers, dates, signatures or labels anywhere in the picture.` (scene 4 uses the stronger "paper margin is completely blank" form after the first attempt painted a date).

## Scene 1: the exposition office (7 s)

Image scene text:

```text
Paris, 1886: inside a high-ceilinged office with tall windows showing grey Paris rooftops, two clearly different exposition officials stand at a long oak table. On the left, a tall thin man of about sixty with white mutton-chop whiskers and a bald crown, in a long black frock coat, a black waistcoat with a gold watch chain, a white high collar and a black cravat, unrolls a large hand-drawn site plan of the empty Champ de Mars parade ground beside the River Seine. On the right, a short stout clean-shaven man of about thirty-five with thick wavy auburn hair and round spectacles, in a dark brown tweed jacket, a mustard waistcoat, a striped silk tie and light grey trousers, leans in, pointing at the open centre of the plan. They differ in age, height, build, face, hair and clothing; no two people look alike. Brass paperweights, an inkwell and rolled drawings on the table. Each man's garment cut, fabric, colors, footwear and accessories stay his own throughout. No writing, numbers, dates, signatures or labels anywhere in the picture.
```

Video prompt:

```text
Use the supplied image as the opening frame. Paris, 1886, an exposition office painted in antique watercolor and ink. Medium shot, camera static: the tall white-whiskered official in the black frock coat finishes unrolling the large site plan across the oak table and sets a brass paperweight on each near corner while the short auburn-haired man in spectacles and the mustard waistcoat leans in. Hard cut to a high-angle close shot over the table: the spectacled man's finger traces the long open rectangle of the Champ de Mars on the plan, then taps its centre twice. Hard cut to a low side medium shot: both men straighten up, look at each other and nod, the tall man gesturing toward the window and the city beyond. The tall man keeps his white whiskers, black frock coat and gold watch chain; the short man keeps his spectacles, auburn hair, brown tweed jacket and mustard waistcoat. They never swap clothes or faces and no other people appear. Natural continuous body movement, shifting weight and moving fabric. The painted watercolor medium, ink linework and paper grain stay the same in every shot. No dialogue, no on-screen text, captions, logos or watermarks.
```

## Scene 2: the drawing office (5 s)

Image scene text:

```text
Paris, 1886: a bright engineering drawing office. Two clearly different engineers work at a tilted wooden drafting table under a window. On the left, a lean man of about fifty with a high forehead, a long grey goatee and wire-rimmed pince-nez, in a charcoal wool frock coat, a dark waistcoat and a black necktie, draws a long straight line with a pen and a wooden T-square. On the right, a sturdy young man of about twenty-eight with a thick black moustache and slicked-back black hair, in a dark green jacket with sleeves rolled to the elbow over a white shirt, a patterned burgundy waistcoat and a loose bow tie, holds dividers against the drawing. A large sheet on the table shows a precise ink elevation drawing of a very tall iron lattice tower with four curved splayed legs meeting at a first platform, tapering to a slender top. They differ in age, build, face, hair and clothing; no two people look alike. Each man's garment cut, fabric, colors, footwear and accessories stay his own throughout. No writing, numbers, dates, signatures or labels anywhere in the picture.
```

Video prompt:

```text
Use the supplied image as the opening frame. Paris, 1886, an engineering drawing office painted in antique watercolor and ink. Medium shot, camera static: the grey-goateed engineer in the pince-nez and charcoal frock coat slides the wooden T-square down the drafting table and draws a long straight ink line up one curved leg of the tower elevation. Hard cut to a close shot of the sheet: the black-moustached young engineer in the green jacket and burgundy waistcoat steps the brass dividers across the tower's height, marking measurements with small pencil ticks. Hard cut to a slightly wider shot: both engineers lean back and study the finished tall tower drawing, the older man tapping its top with the pen. Each keeps his own face, hair, spectacles and clothing; they never swap clothes or faces and no other people appear. Natural continuous body movement, coordinated purposeful work. The painted watercolor medium, ink linework and paper grain stay the same in every shot. No dialogue, no on-screen text, captions, logos or watermarks.
```

## Scene 3: the workshop (6 s)

Image scene text:

```text
1887, an ironworks workshop outside Paris with a high timber roof and skylights: two clearly different ironworkers at a heavy iron workbench. On the left, a stocky grey-bearded man of about fifty-five, broad nose and weathered ruddy face, in a faded pale-blue patched work smock with sleeves pushed up, a dark brown leather apron, brown corduroy trousers and a flat brown wool cap, measures a long flat wrought-iron plate with a steel rule and calipers. On the right, a lean clean-shaven young man of about twenty with a thin face and dark curly hair, bareheaded, in a collarless off-white linen shirt with rolled sleeves, a dark grey wool waistcoat, black trousers held by braces and a short canvas apron, turns the crank handle of a cast-iron hand-operated drill press, drilling a rivet hole. They differ in age, face, build, hair and clothing; no two people look alike. Behind them, stacks of identical riveted iron girders and lattice sections lie on timber trestles. Each man's garment cut, fabric, colors, footwear and accessories stay his own throughout. No writing, numbers, dates, signatures or labels anywhere in the picture.
```

(This scene opened with a year and came out clean; the safer form for a new production is "in the 1880s", see system prompt Section 3i.)

Video prompt:

```text
Use the supplied image as the opening frame. 1887, an ironworks workshop painted in antique watercolor and ink. Medium side shot, camera static: the older grey-bearded worker in the faded patched blue smock and flat brown cap lays the steel rule along the iron plate, closes the calipers on its edge and makes a small chalk mark. Hard cut to a close shot of the drill press: the young curly-haired worker in the off-white shirt and dark grey waistcoat turns the crank handle in steady circles, the drill bit sinks into the marked spot and tiny curls of iron fall away. Hard cut to a wider three-quarter shot: the two men lift the drilled plate together and carry it two steps to the stack of lattice sections on the trestles, setting it down on top. The older man keeps his grey beard, ruddy face, patched blue smock, leather apron and brown cap; the young man stays bareheaded and clean-shaven with dark curly hair, the off-white shirt, grey waistcoat and canvas apron. They never swap clothes or faces and no other people appear. Natural continuous body movement, shifting weight, moving fabric and coordinated purposeful labor. The painted watercolor medium, ink linework and paper grain stay the same in every shot. No dialogue, no on-screen text, captions, logos or watermarks.
```

## Scene 4: wagons and foundations (5 s)

Image scene text (the first attempt began with a year and painted "1887"; this wording came out clean):

```text
The Champ de Mars in Paris in the 1880s: two heavy draught horses pull a long wooden wagon loaded with dark iron lattice girders along a dirt track. Two clearly different men are with the wagon. The driver, a stocky grey-moustached man of about fifty in a faded brown corduroy jacket, a red neckerchief and a battered brown felt hat, walks beside the horses holding the reins. Behind the wagon, a tall lanky clean-shaven young man of about twenty in a pale blue cotton shirt with rolled sleeves, a black waistcoat and a flat grey cap rests a hand on the girders. They differ in age, height, build, face, hair and clothing; no two people look alike. In the background across the open ground, a big pale stone foundation block with timber scaffolding and the first short angled stump of an iron tower leg. No finished tower anywhere. Each man's garment cut, fabric, colors, footwear and accessories stay his own throughout. The paper margin is completely blank: no writing, no numbers, no dates, no signatures, no captions or labels anywhere in the picture.
```

Video prompt (the keyframe showed the driver riding the near horse, so the prompt matches it):

```text
Use the supplied image as the opening frame. 1887, the Champ de Mars, painted in antique watercolor and ink. Wide side tracking shot: the two draught horses lean into their harness and pull the loaded wagon forward along the dirt track, wheels turning and the iron girders shifting slightly as the grey-moustached driver in the brown corduroy jacket, red neckerchief and brown felt hat sits astride the near horse holding the reins. Hard cut to a low medium shot at the wagon's tail: the tall young man in the pale blue shirt and black waistcoat slides one girder off the back and carries it on his shoulder toward the stone foundation. Hard cut to a wide shot of the site: the large stone foundation with its short iron leg stump and timber scaffolding, small figures moving along it. The tower is only begun; no finished tower appears. The rider keeps his grey moustache, brown corduroy jacket, red neckerchief and felt hat; the young man keeps his pale blue shirt, black waistcoat and grey cap. They never swap clothes or faces and no other people come into close view. Natural continuous body movement and coordinated purposeful labor. The painted watercolor medium, ink linework and paper grain stay the same in every shot. No dialogue, no on-screen text, captions, logos or watermarks.
```

## Scene 5: the riveting team (7 s)

Image scene text:

```text
1888, high on a timber working platform inside the iron lattice of the rising tower, a riveting team of four clearly different men. The heater, a short wiry man of about sixty with a white walrus moustache, in a soot-stained grey smock and a black peaked cap, holds a glowing orange rivet in long tongs over a small portable coal forge. The holder-on, a tall heavy-set man of about forty with a full black beard, in a rust-red flannel shirt with rolled sleeves and a long leather apron, bareheaded, braces a heavy iron dolly bar against the back of a girder joint. The snap man, a slim pale man of about thirty with a narrow face and a light brown moustache, in a dark navy wool jacket and a flat checked cap, sets a cupped snap tool on the rivet head. The striker, a broad-shouldered young man of about twenty-two, clean-shaven with sunburned cheeks, in an undyed cream canvas shirt, a brown waistcoat and a knotted red neckerchief, swings a short sledgehammer. They differ in age, height, build, face, hair and clothing; no two people look alike. Iron girders and rivet rows surround them, Paris rooftops far below. Each man's garment cut, fabric, colors, footwear and accessories stay his own throughout. No writing, numbers, dates, signatures or labels anywhere in the picture.
```

Video prompt (7 s, one cut):

```text
Use the supplied image as the opening frame. 1888, a timber platform high inside the iron lattice, painted in antique watercolor and ink. Medium shot, camera static: the old heater with the white walrus moustache and black peaked cap lifts the glowing orange rivet from the coal forge with long tongs and pushes it into the girder joint, while the black-bearded holder-on in the rust-red shirt braces the heavy dolly bar behind it and the slim snap man in the navy jacket and checked cap sets the cupped snap tool on the rivet head. Hard cut to a low side close shot of the joint: the young clean-shaven striker with the red neckerchief swings the short sledgehammer down onto the snap tool in three firm strokes, sparks flick away, and the rivet head flattens and dims from orange to dark red. Each of the four men keeps his own face, age, hair and clothing in both shots; they never swap clothes or faces and no other people appear. Natural continuous body movement, shifting weight, moving fabric and coordinated purposeful labor. The painted watercolor medium, ink linework and paper grain stay the same in every shot. No dialogue, no on-screen text, captions, logos or watermarks.
```

## Scene 6: the tower complete (7 s, trimmed to the audio edge)

Image scene text:

```text
Paris, spring 1889: the Eiffel Tower: a square-based wrought-iron lattice tower with four curved splayed legs on stone foundations meeting at a first platform joined by decorative arches, tapering to a second platform and a slender top with a small lantern, open criss-cross dark reddish-brown ironwork, completed and standing tall over the Champ de Mars under a pale blue sky, small French tricolour flags fluttering from its top and platforms. In the foreground, visitors in 1889 dress stroll on a wide gravel promenade: women in long bustled walking dresses in dusty blue and aged red with small hats, men in dark frock coats and top hats. Garment cut, fabric, colors, footwear and accessories remain unchanged throughout the shot. No writing, numbers, dates, signatures or labels anywhere in the picture.
```

Video prompt:

```text
Use the supplied image as the opening frame. Paris, spring 1889, painted in antique watercolor and ink. Wide shot, camera slowly tilts up from the strolling visitors on the gravel promenade toward the completed tower's first platform. Hard cut to a low-angle medium shot beneath one curved leg: a couple in 1889 dress stops and looks up, the woman lifting her gloved hand to shade her eyes. Hard cut to a wide shot from farther back: the whole tower stands complete and still against the sky while small tricolour flags flutter at its top and platforms and visitors keep walking. the Eiffel Tower: a square-based wrought-iron lattice tower with four curved splayed legs on stone foundations meeting at a first platform joined by decorative arches, tapering to a second platform and a slender top with a small lantern, open criss-cross dark reddish-brown ironwork; its shape and four legs stay exactly the same in every shot. Women wear long bustled walking dresses in dusty blue and aged red with small hats; men wear dark frock coats and top hats. Garment cut, fabric, colors, footwear and accessories remain unchanged throughout the shot. The painted watercolor medium, ink linework and paper grain stay the same in every shot. No dialogue, no on-screen text, captions, logos or watermarks.
```

## Ledger at the end of the run

| Item | Status | Notes |
|---|---|---|
| Production | The Eiffel Tower · 2026-12-19 | 16:9 · 60 s · 2 intro clips + 6 scenes |
| Presenter | done | My AI Characters: "Daniel Reed - presenter sheet v2 realistic" |
| Intro A, B | rendered | 10.125 s each; face sharp; "Eiffel" transcribed "Eif" (listen) |
| Narration | done | Ethan Sterling, 37.6 s, locked |
| Scenes 1–6 | rendered | 7.29 / 5.17 / 6.58 / 5.17 / 7.29 / 7.29 s · scene 4 first keyframe painted a date, regenerated |
| Timeline | done | auto-aligned; narration at 20.25 s; last clip cut at 57.892 s |
| Export | listed in My Videos | 57.887 s, 1920×1080 |

Notes from this run are in the repo's `CHANGELOG.md`.
