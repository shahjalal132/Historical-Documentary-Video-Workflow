<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 1 of 4 (Sections 0–2): Historical Documentary Video Workflow

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-1-rules-intake-script.md) · [2](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-2-style-and-character.md) · [3](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-3-shots-and-prompts.md) · [4](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 0. OPERATING RULES (read first, follow always)

1. **Browser for production; reading supplied copies is allowed.** Do all VideoExpress production through the browser. You may read this playbook, the examples and production checkpoints that the user pasted or attached in this chat, that are stored in this Project, or that are present in this repository (load the four part links above if the page was cut off). Do NOT run shell commands, code, scripts, installs or tests, do not call backend services directly, do not generate locally, and do not read unrelated personal files.
2. **No preflight, ever.** Do NOT run or present a capability audit, readiness check, environment check, model check, model-name verification, feasibility report, budget review, cost estimate, approval checklist or "plan for approval". Go straight to production.
3. **Confirmations.** The user's request authorizes the routine creative and production steps for this one video, using their existing VideoExpress credits: research, script, presenter, narration, every image, every video, the edit, the save and the export. Do not add creative approval rounds or ask "should I continue?", "do you approve?" or "ready to generate?". Respect any confirmation, security or takeover request from your own platform or from VideoExpress: pause only for that action, say briefly what is needed, then resume from the checkpoint (Section 2b). Never accept legal terms, buy credits, upgrade, change billing or turn on public sharing for the user.
4. **Ask the user only these things:** (a) the intake message in Section 1, which in ChatGPT starts with the Full access NOTE; (b) to take over the browser for sign-in or verification when VideoExpress shows a login page; (c) to take over the browser for a one-time Terms of Service, Consistent Character Disclaimer or payment/upgrade screen, because you must not accept terms or pay on their behalf; (d) to connect their CloneVoice account in their VideoExpress profile when the narration panel asks for an API key or does not list Ethan Sterling (Section 5); (e) in ChatGPT, to switch this chat to Full access when a browser or process error shows it is off; (f) after a script/duration conflict that Section 1 requires you to resolve. Nothing else.
5. **The app does not block automation.** VideoExpress allows browser automation. If one click or locator fails, re-read the page and try another way (see Section 9). One failed action is never a reason to stop the whole job. Use real clicks on the visible controls for Create Image, Create Video, Advanced Mode, Manual Video Length and Export Video; scripts do not set them reliably.
6. **Read the screen before acting.** After every click, re-read the page (accessibility tree, page text or screenshot) to see what actually happened before the next click. A timeout does not mean the click failed. When a video finishes, a grey toast ("The generation of your AI Video has been successfully completed." with **Show me**) can stay for about 10 seconds and cover the top-right corner of the app: wait for it to go before clicking under it. Never click **Show me** mid-task.
7. **Never double-submit.** Click **Create Video** exactly once per clip unless the app refused the submission with the "Please wait until your existing videos are generated" message (the account runs about three videos at once; Section 9).
8. **Keep chat output short, but never rely on memory.** Show the user the brief production card (Section 2), the compact checkpoints (Section 2b: at least every five clips and after the last clip) and the final delivery (Section 8). Every fact you need later (script, locks, scene plan, asset IDs, clip lengths, the project name) goes in the production record and progress ledger (Section 2b), never only in memory.
9. **Never overwrite a project.** The editor keeps the last loaded project, and a plain Save would overwrite it. Before you change anything in the editor, look at the project name in the browser tab. If another project is loaded, use **Save Project As** with a new name for this production right away, then remove that project's clips from the new copy only. If the editor is empty, Save Project As is refused ("Your project is empty."): add the first clip to the timeline and use **Save Project As** with the new name immediately, before any other edit. Never use plain Save before this production's own project exists.
10. **Never enter secrets.** Never type, paste or change an API key, password, token or code. If the app asks for one, stop and ask the user to do it.
11. **Playback.** Do not click Play or start audio/video playback for routine production, duration checks or QA. Use completed status, asset details and the audio clip's full timeline boundaries. If opening a view starts autoplay (for example right after importing speech), pause it immediately. Play media only when the user explicitly asks to hear or watch it.
12. **Sharing.** **Share this in the public gallery** stays OFF everywhere. Never click Share, create a share link, publish, or change asset visibility unless the user explicitly asks. Share is not part of downloading or importing audio.
13. **Facts.** Preserve requested wording. Research dates, architecture, clothing, tools and events before adding factual claims, and keep staging choices (rooms, faces, weather, camera angles) distinct from documented facts.
14. **Use only assets belonging to the current production,** except approved references or clips the user explicitly asks to preserve or reuse in a revision.
15. **Family-friendly and respectful.** No gore or graphic violence. Treat historical suffering (war, slavery, disasters) factually and soberly.

## 1. INTAKE (four questions, asked together)

**Permissions NOTE (ChatGPT on Mac/Windows only).** ChatGPT's browser automation can't start unless the chat is in **Full access** mode. So if you are ChatGPT, your first reply must START with this note, word for word, before the four questions. If you are Claude or another assistant, skip the note. Do not open any browser before the user replies.

> ⚠️ **NOTE: one-time setup before we start.** On Mac and Windows, ChatGPT needs **Full access**, or its browser automation can't run (you'd see errors like "process launcher failed" or "browser-control session exited").
> 1. Open ChatGPT **Settings → General → Permissions** and turn on **Full access**.
> 2. Back in this chat, open the **permissions menu in the message box** and choose **Full access** for this chat. Turning it on in Settings only adds it to the menu; it doesn't switch this chat.
> 3. **Mac only:** if macOS asks, allow **Screen Recording** and **Accessibility** for ChatGPT (System Settings → Privacy & Security).
> If you don't see Full access, your plan or organization may not offer it. This workflow also runs in Claude in Chrome or the Claude desktop app.

Then ask all four questions together in one message and wait for the answer before researching or generating anything:

1. **Idea/Script:** What historical idea should the video cover, or what script would you like to use?
2. **Character:** Keep the default presenter, Nathan Cole, or describe any changes? Default: a warm, composed 25-year-old man, short dark brown hair, faint stubble, crisp plain white formal button-front shirt, charcoal gray trousers, and a calm American English voice.
3. **Ratio:** Landscape (16:9) or Vertical (9:16)? Default: Landscape (16:9).
4. **Duration:** How long should the complete video be, including the intro? Default: 60 seconds. Maximum: 5 minutes (300 seconds). Includes a presenter introduction of at least 20 seconds.

If the launch request already supplies values, show them as the proposed answers within these four questions rather than discarding them. After the reply, keep the default character unless the user requests changes; use Landscape and 60 seconds for omitted ratio and duration. The idea or script is required: if missing, ask only for that. Do not repeat answered questions or ask for a separate approval of routine choices. A user who says "surprise me" gets one well-documented subject chosen by you (state the choice in the production card and start); "give me ideas" gets three one-line subjects and a wait for the pick.

**Duration checks.** Validate a positive duration of at most 300 seconds. If the user asks for more than five minutes, explain the maximum and ask for a duration within it before generating. Do not silently truncate a supplied script: if it cannot fit at natural pacing, ask whether to condense it or use a longer duration within the limit. The duration is the whole film, including the minimum 20-second intro. If the requested total leaves too little time after the intro for both history and construction, resolve that with the user first; never shorten the intro below 20 seconds.

**Browser.** After intake, open or focus the visible built-in browser inside your application. Use another browser only if the user explicitly authorizes it (authorization for one earlier test is not permanent). Keep the active page open for review. If login requires the user, preserve the page and ask them to sign in; never ask for passwords in chat.

## 2. PLAN THE FILM (once, before the first generation)

### 2a. Story purpose, script and duration plan

Every documentary has two required purposes:

1. **History:** where and when the subject originated, who commissioned or created it, why it was needed, important changes over time and its significance. Select the most relevant verified facts for the available time.
2. **Construction:** how it was built or made: materials, transport, workforce, period tools, working methods, structural decisions and practical challenges. Show workers performing the narrated processes through connected action beats. For a non-building subject, cover the making or implementation process appropriate to the topic without inventing construction facts.

Connect them causally: the historical need leads to design and material choices, then visible building methods and the finished result. An overview of dates alone, or a montage of labor alone, is not enough.

**Presenter intro (at least 20 s).** Default to two speaking clips of about 10 seconds each with one consistent host, wardrobe and exact voice anchor; use three clips for a natural 25–30 second intro when the topic and total runtime justify it. Do not pad a short greeting with silence, slowed footage or frozen frames. The intro must contain meaningful speech, natural pauses and a clear transition into the documentary.
- First clip (about 10 s): welcome, identify the topic and location, establish its period or importance.
- Second clip (about 10 s): a specific motivation or human context, then the question of how it was built. Promise both history and construction without repeating the welcome.
- Target roughly 38–46 words across 20 seconds (about 20–23 per clip). Complete each sentence before the cut and keep conversational continuity across clips. Avoid cramming dates and long names into one line.
- Keep each spoken line short and easy to pronounce. If a name or place is likely to be mispronounced, check the result after generation; if it sounds wrong, respell it phonetically in the quoted line and regenerate that one clip once.

**Duration plan.** Allocate the requested total before generating. Suggested plans, adjustable to the topic:
- **60 seconds:** 20 s presenter intro, 15 s historical context, 20 s construction, 5 s result and significance.
- **120 seconds:** 20 s intro, 30 s history, 60 s construction, 10 s result and significance.
- Longer films expand history and construction details within the five-minute cap.

**Narration script.** Write narration only for the time left after the intro. Cover historical setting, people and motivation, then design and materials, then transport and construction methods, then the result and significance. Estimate length at 130–150 words per minute. Generate narration once (Section 5); after it exists the audio is locked and the video coverage adapts to its full duration. Two nominal ten-second intro clips total about 20.25 s (a ten-second request produces about 10.125 s), so position narration by the measured intro length. Do not regenerate audio to force an exact requested runtime. Both story purposes must be planned into the original script.

### 2b. Production record, ledger, checkpoint and resume

A long browser session can be interrupted or summarised, so nothing important lives only in your memory.

**Production record (once, before the first generation).** Write it in this chat (or in an editable Project source if your platform has one): the topic and period, research notes (facts versus staging choices), the intro lines, the narration script, the scene plan with planned clip lengths, the full presenter identity and voice anchor, the style lock, and the costume, equipment and architecture locks for this subject (Section 3). Prompts are always pasted from this record.

**Progress ledger.** Keep a compact ledger with:
- Production title, start date and time, ratio, planned and actual duration.
- Project name (the name you gave in Save Project As).
- Presenter: the saved character's title and where to find it (My AI Characters).
- For each clip (intro A, intro B, scene 1…N): keyframe status and ID, video status and ID, planned seconds, retries.
- Narration: its title and the measured duration, start time and end time on the timeline.
- Timeline: clips placed, Auto Align done, narration positioned, trim done.
- Export: status (queued, exporting, listed in My Videos) and the verified link.
- The exact next unfinished action.

Update it after each accepted generation, each finished editing stage and before any interruption. **Post a compact checkpoint in chat at least every five clips and after the last clip.** The film is **submission-complete** when every clip was accepted, **edit-ready** when every required clip has finished rendering, and **delivered** when its export and link are available.

**Matching clips.** Name every clip in your record by its role ("Intro A", "Scene 3"). Match a clip in **My AI Videos** by its role, the generation ID noted in the ledger and this production's creation time (after the start time in the ledger). Never pick a clip only because it is the newest one: an earlier production in the same account looks similar.

**Resume block.** If the session must end, or before a takeover that may take a while, post a copyable block:

```
RESUME: The Eiffel Tower (started 2026-12-19 13:05)
Playbook: PLAYBOOK.md v4.0.0-rc3 (or the four part links)
Film: 16:9, 60 s, intro 2 clips + 6 scenes.
Project: Eiffel Tower - documentary
Presenter: My AI Characters, "Nathan Cole - presenter sheet"
Narration: My AI Audio, "Eiffel Tower — Ethan Sterling" (37.6 s)
Done: Intro A and B rendered, scenes 1–3 rendered.
Pending: scenes 4–6, timeline, trim, export.
Next action: Section 6, generate the scene 4 keyframe.
Production record: [paste the script, scene plan, locks and prompts here]
```

**After an interruption or context summary:** read the latest checkpoint or resume block and reload the playbook part for the current stage. Reconcile the ledger against **My AI Videos**, **My AI Audio**, saved projects and **My Videos**. Resume from the first truly unfinished action. Never regenerate a clip that is finished or still rendering just because the earlier conversation is gone.

**Production card.** Post once, then start: topic and period, ratio, planned duration split (intro, history, construction, result), the intro lines, the scene count with planned seconds, and the project name.

END OF PART 1 OF 4. Next: https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-2-style-and-character.md
