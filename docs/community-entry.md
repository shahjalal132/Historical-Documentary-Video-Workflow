# Historical Documentary Video Workflow

**Slug:** `historical-documentary-video-workflow`
**Creator:** @videoexpress
**Version:** 4.0.0-rc2 · 2026-12-21 (release candidate; tested on a pre-release server)
**Tools:** VideoExpress 4.0 · CloneVoice · ChatGPT (desktop app built-in browser, or cloud browser) · Codex with browser control · Claude (Claude in Chrome / desktop app built-in browser)
**Tags:** historical documentary, how it was built, architecture, watercolor, presenter, narration, consistent character, 16:9, 9:16, AI video, browser automation
**Thumbnail:** `assets/thumbnail/thumbnail-1200x630.png` (to be added)

## Short description

Name a historical subject and your AI makes a documentary about its history and how it was built: a realistic presenter introduction, Ethan Sterling narration and animated antique-watercolor scenes in which every person looks different. It researches, writes the script, makes every clip in VideoExpress, cuts the film exactly at the end of the narration and exports it.

## What you get

- A finished documentary (default 60 s, up to 5 minutes), exported as **FullHD mp4** (Landscape 16:9 by default, Vertical 9:16 on request)
- A **presenter intro of at least 20 seconds**: a realistic, sharp-faced host, saved as a character, speaking two clips with one consistent voice
- **Narration** by Ethan Sterling through the CloneVoice integration, generated once and never edited
- **History and construction:** who, when and why, then materials, tools, transport and building methods shown through connected worker actions
- **Antique watercolor and ink scenes** with period-correct clothing, tools and architecture, and a different face and outfit for every person
- A saved, editable VideoExpress project and your presenter saved for the next documentary

## Before you start

- A **VideoExpress account**, signed in at https://app.videoexpress.ai/
- Your **CloneVoice account connected** in your VideoExpress profile (you add the key yourself; the AI never types keys)
- A **chat that can operate a browser**: the **ChatGPT desktop app** (Mac or Windows; pick **Work** where Chat and Work are separate tabs; built-in browser; recommended), ChatGPT on the web with its **cloud browser** (sign in to VideoExpress inside that browser), **Codex** with browser control (open the repo and ask it to follow PLAYBOOK.md), or **Claude** (Claude in Chrome or the desktop app's built-in browser)
- **ChatGPT on Mac/Windows: Full access.** ChatGPT **Settings → General → Permissions** → **Full access**, then choose Full access in the chat's permissions menu. The prompt's first message walks you through this.

## Steps

1. **Connect CloneVoice** in your VideoExpress profile and sign in to https://app.videoexpress.ai/.
2. **Open a new chat that can operate a browser** (ChatGPT desktop: a Work chat) and **paste the short system prompt below.** It tells the AI to open the full playbook from the public GitHub repo, or its four parts if the page comes back cut off. No GitHub login is needed.
3. **Answer its four questions:** the idea or script, the presenter (default Nathan Cole, 25, white formal shirt), the ratio and the total duration. Or fill in the lines at the bottom of the prompt before you send it.
4. **That's it.** The AI researches the subject, makes the presenter, the narration and every scene, assembles and trims the timeline, saves the project under its own name and exports it, posting a progress checkpoint along the way so a stopped session can resume. It asks you to take over the browser only to sign in, verify, or click a one-time Terms or Consistent Character disclaimer, and it pauses for any confirmation your AI app itself requires.
5. **Get the film** from **My Videos** in VideoExpress (hosted for up to 50 days). The AI does not download it.

## System prompt (copy this)

Copy everything below the line in `SYSTEM_PROMPT.md` of this repo:
https://github.com/shahjalal132/Historical-Documentary-Video-Workflow/blob/main/SYSTEM_PROMPT.md

## Notes

- The narration is generated once and locked; the film ends where the narration ends, so the final length can differ a little from the requested duration.
- Generated visuals and voices can still drift a little, and a name can be mispronounced. Review the result before you publish it.
- Your presenter and the exported film stay in your own VideoExpress account. Nothing is shared to the public gallery.
- This version was tested on the dev server only; production checks are pending.

## Links

- Repository: https://github.com/shahjalal132/Historical-Documentary-Video-Workflow
- Playbook: https://raw.githubusercontent.com/shahjalal132/Historical-Documentary-Video-Workflow/main/PLAYBOOK.md
