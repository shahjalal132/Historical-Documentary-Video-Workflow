# Troubleshooting

## Why browser-only
This workflow is a prompt package, not software. Agents that try to run commands, scripts or tests in a sandbox crash their browser runtime. The only tool needed is the browser, and the AI makes everything inside the VideoExpress web app.

## How to run it so this never happens
Use a chat that can operate a browser, give it the short prompt from `SYSTEM_PROMPT.md`, and answer the four intake questions.

### ChatGPT desktop app, built-in browser (recommended for ChatGPT)
Mac or Windows. Settings → General → Permissions → **Full access**, then pick Full access in the chat's permissions menu. Pick **Work**, open the built-in browser, sign in to https://app.videoexpress.ai/, paste the prompt. Allow GitHub and VideoExpress when asked.

### ChatGPT web or mobile, cloud browser
Pick **Work** where available and ask for its cloud browser. It has its own session: take over the browser to sign in to VideoExpress, then hand control back.

### ChatGPT Project
Add `PLAYBOOK.md` as a Project source and the short loader from `CHATGPT_SETUP.md` as the Project instructions. Start each documentary as a new chat in the Project.

### Codex
Open the repo in a session with browser control and say: `Follow PLAYBOOK.md and make my documentary.` `AGENTS.md` loads automatically.

### Claude
Claude in Chrome, or the Claude desktop app's built-in browser. `CLAUDE.md` loads in Claude Code.

### Compact version
When GitHub is unreachable, paste `PROMPT_COMPACT.md` (about 11,000 characters) into the chat, or attach it to a Project next to `PLAYBOOK.md`.

## Symptom → fix

### Setup and browser

| Symptom | Fix |
|---|---|
| "process launcher failed", "browser-control session exited" (ChatGPT) | Full access is off for this chat. Turn it on (Settings, then the chat's permissions menu), reply `done`; the AI continues from its last checkpoint. |
| ChatGPT sees the browser but clicks do nothing (Mac) | Allow Screen Recording and Accessibility for ChatGPT in System Settings → Privacy & Security, restart ChatGPT. |
| The playbook page comes back cut off (no END OF PLAYBOOK line) | Tell it to load the four part links listed at the top of `PLAYBOOK.md`, or attach `PLAYBOOK.md` to the chat. |
| It can't reach GitHub | Attach `PLAYBOOK.md` or `PROMPT_COMPACT.md` to the chat or Project and say: `Read the attached file and follow it.` |
| It stops to ask you something | If it is a sign-in, verification, Terms, disclaimer or platform confirmation, do that one action yourself and say: `Done. Continue from your last checkpoint.` |
| VideoExpress shows a sign-in page | Take over the browser, sign in yourself, hand control back. Never paste a password into the chat. |
| A session stopped partway | Paste the last checkpoint or resume block and say `Resume this production from the checkpoint.` It checks My AI Videos, My AI Audio, saved projects and My Videos before making anything again. |

### Narration

| Symptom | Fix |
|---|---|
| The narration panel asks for an API key, or Ethan Sterling isn't listed | Connect your CloneVoice account in your VideoExpress profile yourself (and export the voice in the CloneVoice app if needed). The AI never enters keys. |
| The narration autoplays after import | Normal; the AI pauses it. |
| A name is mispronounced in the narration | Tell the AI which word. It regenerates the whole narration once with the word respelled phonetically. |
| The film is a few seconds longer or shorter than requested | Expected: the film is the measured intro plus the locked narration. |

### Presenter and scenes

| Symptom | Fix |
|---|---|
| The presenter looks smooth or plastic | The AI regenerates once with the realism wording and Creative mode off. Ask it to redo the presenter sheet if it still looks wrong; then re-run the speaking clips from the new character. |
| The presenter's face is soft or blurry in the clip | Ask for that clip again: locked-off camera, "tack-sharp, no smoothing, no focus drift", no camera moves. |
| A name sounds wrong in the presenter's speech | The AI respells it phonetically in the quoted line and regenerates that one clip. |
| Everyone in a scene looks identical or wears the same clothes | The people lock was missed. Ask it to rewrite that scene with an individual age, face, build and garment for each person, and regenerate it once. |
| A date, signature or caption is painted in a keyframe | Regenerate once with the blank-margin line and no year at the start of the prompt. A small mark can be kept. |
| A scene barely moves | The scene had too many people or actions for its length. Regenerate with 7–8 s or fewer actions and one cut. |
| Wrong era, costume or monument shape | Regenerate that scene with the full costume, equipment and architecture lock text. |
| "Please wait until your existing videos are generated…" | Nothing was created. The AI waits (60 s, 2 min, 4 min) and retries once per wait; after four tries it marks the clip blocked and continues. |
| The wrong image went into a video | The results strip jumps to the newest image. The AI clicks the intended image before Create Video; ask it to redo that clip. |

### Edit and export

| Symptom | Fix |
|---|---|
| The narration starts at the wrong time | Set its start to the measured intro endpoint (20.25 s for two 10 s clips) and verify the left edge. |
| Gaps between clips | Click **Auto Align Clips** on the track. |
| The Delete key does nothing | Expected: right-click the clip → **Delete**. |
| Cut or delete removed the wrong thing | Click **Undo** in the timeline toolbar at once and redo the step. |
| The project looks different from what you saved | The editor keeps the last project loaded. The workflow always uses Save Project As with a new name before any other edit (after the first clip when the editor is empty); if an older project was changed by mistake, reopen it from **Open**. |
| The export isn't in My Videos yet | It can take a few minutes; reopen **My Videos**. If a Progress box shows, close it (never Stop). |
| You wanted a download | The AI doesn't download. Use the download icon next to the film in **My Videos**. |
