# Historical Documentary Video Workflow: VideoExpress 4.0 (v4.0.0-rc3)

**Name a historical subject and get back a documentary that explains its history and how it was built: a realistic presenter introduction, then animated antique-watercolor scenes with Ethan Sterling narration, exported as a finished video.**

Your AI agent does the rest inside [VideoExpress](https://app.videoexpress.ai/). It researches the subject, writes the script and the scene plan, makes a realistic presenter and saves him as a reusable character, generates two speaking intro clips with one consistent voice, creates the narration with the CloneVoice integration, makes every watercolor keyframe and animated clip (a different face and outfit for every person on screen), assembles the timeline, cuts the video exactly at the end of the narration and exports it. No audits and no approval rounds for routine creative steps: one reply from you, one finished video back.

> **Status: release candidate (v4.0.0-rc3, 2026-12-22).** Rewritten for VideoExpress 4.0. Tested on the **dev server only** (`The Eiffel Tower`, 57.9 s; `The Panama Canal`, 124.36 s; `The Brooklyn Bridge`, 195.10 s; plus a 10-variation image-model presenter test on 2026-12-22 selecting **Broadcast TV ENG PBS/BBC**). Production is the default URL (`https://app.videoexpress.ai/`) and has not been checked yet. See [CHANGELOG.md](CHANGELOG.md) for what changed and what is not yet verified.

**Community page:** Historical Documentary Video Workflow (see [docs/community-entry.md](docs/community-entry.md))

## Quick start (3 minutes)

1. **Sign in** to https://app.videoexpress.ai/ and make sure your **CloneVoice account is connected in your profile** (you add the key yourself; the agent never types keys).
2. Open a **new chat that can control a browser** (details in [CHATGPT_SETUP.md](CHATGPT_SETUP.md) and [docs/troubleshooting.md](docs/troubleshooting.md)):
   - **ChatGPT desktop app, Mac or Windows (recommended for ChatGPT):** pick **Work** and use the app's **built-in browser**. First set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu. Without it the browser automation can't start. The prompt's first message walks you through this.
   - **ChatGPT web or mobile:** pick **Work** and ask ChatGPT to use its **cloud browser**. It has its own session, so you take over the browser to sign in to VideoExpress there.
   - **ChatGPT Project:** add [PLAYBOOK.md](PLAYBOOK.md) as a Project source and the short loader from [CHATGPT_SETUP.md](CHATGPT_SETUP.md) as the Project instructions.
   - **Codex with browser control:** open this repo and ask it to follow PLAYBOOK.md.
   - **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser.
3. **Paste the short prompt** from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) (everything below the line). It tells the AI to open the full [PLAYBOOK.md](PLAYBOOK.md) from this public repo in its browser. No GitHub login is needed. If the page comes back cut off, the AI loads the same playbook in four parts (see Files below).
4. **Answer the four questions** (or fill in the lines at the end of the prompt):

   | Question | Default |
   |---|---|
   | Idea/Script | A historical topic, or your own script ("surprise me" picks one, "give me ideas" offers three) |
   | Character | Nathan Cole, a fictional 25-year-old presenter in a white formal shirt with a calm American English voice |
   | Ratio | Landscape 16:9; Vertical 9:16 is also supported |
   | Duration | 60 seconds total including the intro, up to 5 minutes |

   Example: `Idea: the history of medieval London Bridge and how it was built. Character: default. Ratio: Landscape. Duration: 120 seconds.`
5. **Wait.** The agent researches, makes the presenter, the narration and every scene, assembles and trims the timeline, saves the project under its own name and exports. It posts a short checkpoint at least every five clips and after the last clip, so a stopped session can be resumed. It ends with the film's real status. It does not download the video.

Routine creative and production steps need no approval from you. The agent comes back to you only if VideoExpress needs you to sign in, accept its one-time Terms or the Consistent Character disclaimer, connect CloneVoice, or top up credits, or if your AI assistant itself asks you to confirm an action or take over the browser. For those, take over, do it yourself and hand control back; never type a password or code into the chat. The agent never accepts terms, buys credits, upgrades, changes billing or turns on public sharing for you.

## How it works

| Stage | What the agent does in VideoExpress |
|---|---|
| Plan | Research (facts versus staging choices), two-part story (history, then construction), intro lines, narration script, scene plan with planned seconds, locks, project name (**Save Project As** under a new name, never overwriting) |
| Presenter | A realistic character sheet (real-photograph wording, Creative mode off) is saved with **Save character**. Each scene uses **Use Character**. Faces are checked at full size for real skin texture |
| Intro | Two 10-second speaking clips (at least 20 s) with one voice anchor, a locked-off camera and a sharp face. The host speaks natively |
| Narration | **Import Media → Text to Speech Integration → CloneVoice.ai**, category System, Ethan Sterling, generated once and never edited |
| Scenes | Keyframe first (2D, Creative mode, watercolor style lock, a different person for everyone), inspected at full size, then an animated clip (**Video Only**, 5–8 s) written as one multi-shot paragraph with hard cuts |
| Look | Antique watercolor and ink on rag paper, with clothing, movement, equipment and architecture locks, and rules against painted dates and counted backgrounds |
| Edit | Clips added in order with **Add to Timeline**, **Auto Align Clips**, narration set to the exact intro endpoint, one **Cut** at the narration's right edge, excess deleted |
| Save and export | **Save**, **Export Video** (High, FullHD, mp4), **Create**, then listed in **My Videos**. Not downloaded |
| Checkpoints | A ledger in the chat (clips, asset IDs, seconds, retries, timeline state, export), posted at least every five clips and after the last clip |

## Files

| File | Use it for |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | **The prompt to paste.** Short, and loads PLAYBOOK.md from GitHub. Also what goes on the community page |
| [PLAYBOOK.md](PLAYBOOK.md) | **The full instructions** the AI reads from GitHub (or from a Project source). Its last line is the END OF PLAYBOOK marker. Edit this to update every user at once |
| `playbook/` part files | The same playbook in four parts, for when the full page comes back cut off: [part 1](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-1-rules-intake-script.md) (Sections 0–2), [part 2](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-2-style-and-character.md) (3–4), [part 3](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-3-shots-and-prompts.md) (5–6), [part 4](https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md) (7–9) |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | **ChatGPT:** the four routes (desktop built-in browser, cloud browser, Project, Codex), the Full access setting, the Project loader and where each prompt goes |
| [PROMPT_COMPACT.md](PROMPT_COMPACT.md) | About 11,000 characters: a backup reference file next to PLAYBOOK.md in a Project, or a paste when GitHub is unreachable. Too long for Custom Instructions, and not guaranteed to fit Project instructions |
| [examples/eiffel-tower.md](examples/eiffel-tower.md) | A complete production, every prompt written out: "The Eiffel Tower", Landscape, 60 s, 2 intro clips and 6 scenes |
| [skills/historical-documentary-video-workflow/](skills/historical-documentary-video-workflow/) | Agent Skill version with the VideoExpress UI map, the look/people/prompt guide and the narration/timeline/export guide |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Auto-loaded by Codex / Claude Code: read the instructions, run nothing, do the work in the browser |
| [docs/troubleshooting.md](docs/troubleshooting.md) | How to run it in each assistant, plus symptom → fix |
| [docs/community-entry.md](docs/community-entry.md) | Copy-ready text for the DualUp community page |
| [CHANGELOG.md](CHANGELOG.md) | What changed from the previous workflow and what is not yet verified |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | How to put this version into the GitHub repo |

## Make a ChatGPT Project or Claude Project (optional)
Add [PLAYBOOK.md](PLAYBOOK.md) as a Project file (source) and put the short loader from [CHATGPT_SETUP.md](CHATGPT_SETUP.md) in the Project instructions. Then every new chat in the Project can read the full playbook and resume an unfinished production from its checkpoint. [PROMPT_COMPACT.md](PROMPT_COMPACT.md) can sit next to it as a backup file. Don't put either full prompt in ChatGPT's Custom Instructions. (Custom GPTs are being retired; use a Project instead.)

## Good to know
- Each image and video generation uses your VideoExpress credits. A 60 s documentary is about 8 keyframes plus 8 videos, a sheet, the narration and a few retries.
- VideoExpress runs about three videos at once. The agent waits and retries when it is told to wait, and stops after four tries without progress. If your credits run out mid-job, it stops generating, waits for pending renders, edits and exports what has rendered, and tells you which clips are missing.
- The narration is generated once and never edited. The film ends exactly where the narration ends, so the final length is the measured intro plus the narration and can differ slightly from the requested duration.
- Generated visuals and voices can still drift a little. The saved presenter character, the voice anchor, the style lock and the per-person descriptions keep that to a minimum, but review the result (especially how names are pronounced) before you publish.
- Exports stay in **My Videos** for up to 50 days. Your presenter stays in **My AI Characters**, ready for your next documentary. Nothing is ever shared to the public gallery.
- **Live checks.** The app steps were checked in a full run on the VideoExpress **dev** server on 2026-12-19 and in a fix pass the same day (realistic presenter, sharp face, distinct people). Not yet verified: the production server, Vertical 9:16 end to end, films longer than 60 seconds, and a listening review of name pronunciation. See [CHANGELOG.md](CHANGELOG.md).
