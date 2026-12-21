# Cambridge early birds ad workflow

This fork adapts Christmas Mini Dramas for a 16:9 landscape advertisement for a new online Cambridge early birds class. Start with [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md).

Copy the prompt below its divider into a browser-capable assistant. Provide the class facts and any approved assets, then review the script and storyboard. The assistant can use VideoExpress to create scenes, select Landscape 16:9, assemble, preview and export.

The upstream playbook and other documents are retained as technical references and still describe Christmas and 9:16. The adapted system prompt overrides those defaults. This repository is a workflow, not a finished video.

---

## Upstream README (historical reference)

# Christmas Mini Dramas: VideoExpress Workflow v2.1.0

**Upload one photo of yourself, name a story, and get back a Christmas 3D cartoon mini drama starring you. Want another look? Ask for Realistic, Anime, Comic book, Watercolor, 2D cartoon or any style you can describe.**

Your AI agent does the rest inside [VideoExpress](https://app.videoexpress.ai/). It converts your photo into a character in your chosen style (a feature-film-quality 3D cartoon by default; other styles on request) that keeps your likeness, keeps that character the same in every shot, writes a fast hook-first story with heart, gives every character a voice designed in words (no cloning, no uploads), and dresses the whole thing for Christmas unless you pick another theme. Then it generates every shot, cuts the dead air on the timeline and exports a 1080×1920 MP4 for TikTok, Reels and Shorts. No audits and no approval rounds for routine creative steps: one reply from you, one finished video back.

![Christmas Mini Dramas](assets/thumbnail/thumbnail-1200x630.png)

**Community page:** [Christmas Mini Dramas Workflow](https://community.dualup.com/@videoexpress/workflows/christmas-mini-dramas-workflow) (page coming soon)

## Quick start (3 minutes)

1. **Sign in** to https://app.videoexpress.ai/.
2. **Upload your photo:** one clear, front-facing, head-and-shoulders photo (good light, no filter, one face). In VideoExpress: **Media Library** (right sidebar) → **My Media** → **Images** → **Upload file** → **+ Add files**, set **Media name** to `STAR - photo`, click **Upload files**.
   *By uploading it you confirm it's you, or an adult who agreed to it. No photos of children, celebrities or public figures.*
3. Open a **new chat that can control a browser** (details in [CHATGPT_SETUP.md](CHATGPT_SETUP.md) and [docs/troubleshooting.md](docs/troubleshooting.md)):
   - **ChatGPT desktop app, Mac or Windows (recommended for ChatGPT):** pick **Work** and use the app's **built-in browser**. First set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu. Without it the browser automation can't start. The prompt's first message walks you through this.
   - **ChatGPT web or mobile:** pick **Work** and ask ChatGPT to use its **cloud browser**. It has its own session, so you take over the browser to sign in to VideoExpress there.
   - **ChatGPT Project:** add [PLAYBOOK.md](PLAYBOOK.md) as a Project source and the short loader from [CHATGPT_SETUP.md](CHATGPT_SETUP.md) as the Project instructions.
   - **Codex with browser control:** open this repo and ask it to follow PLAYBOOK.md.
   - **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser.
4. **Paste the short prompt** from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) (everything below the line, about 5,100 characters). It tells the AI to open the full [PLAYBOOK.md](PLAYBOOK.md) from this public repo in its browser. No GitHub login is needed. If the page comes back cut off, the AI loads the same playbook in four parts (see Files below).
5. **Answer the one question** (or fill in the lines at the end of the prompt):
   - **Your photo:** say it's uploaded as `STAR - photo`, and give your character's name if you like
   - **Story:** e.g. "My grandma swaps my handmade gift with the fancy one". "Surprise me" picks one premise and starts; "give me ideas" offers three one-line premises and waits for your pick
   - *(optional)* **Style:** 3D cartoon unless you name another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, or any look: claymation, line art…)
   - *(optional)* **Theme:** Christmas unless you name another (Halloween, summer, space, "no theme"…)
   - *(optional)* **Co-star:** a second adult's photo, uploaded the same way as `COSTAR - photo`, and who they are to you
   - *(optional)* **Length:** default 45 seconds (30–90 s)
6. **Wait.** The agent turns your photo into a character in your style, produces every shot, trims, saves and exports, then sends you the video's real status and download link. It posts a short checkpoint in the chat at least every five shots and after the last shot, so a stopped session can be resumed.

Routine creative and production steps need no approval from you. The agent comes back to you only if it can't find your photo, if VideoExpress needs you to sign in, accept its one-time Terms or the Consistent Character disclaimer, or top up credits, or if your AI assistant itself asks you to confirm an action or take over the browser. For those, take over, do it yourself and hand control back; never type a password or code into the chat. The agent never accepts terms, buys credits, upgrades, changes billing or turns on public sharing for you.

## How it works

| Stage | What the agent does in VideoExpress |
|---|---|
| Style | 3D cartoon by default. On request: Realistic, Anime, Comic book, Watercolor, Line art, 2D cartoon or any look you describe. One style for the whole drama |
| Photo → character | **Stylize Character** turns your photo into your style (**Style: 3D Pixar** for 3D cartoon; Anime, Comic Book, Watercolor or Line Art presets for those looks). 2D cartoon and other looks use **Smart Edit**; Realistic skips the restyle and uses your photo itself. Then a clean chest-up **character anchor** is made in *Create Video From Prompt* (framed from mid-chest up, with no trousers or shoes in its prompt, so close-ups stay close). The anchor is the reference for every shot |
| Look | The style's **Image Type** (3D cartoon: **Image Type: 3D**), then **Use Creative mode** on for every style, and the same style text in every image prompt (3D cartoon: a premium animated feature-film look, "3D Pixar-style" in the prompts) |
| Theme | Christmas by default (sets, wardrobe, props, light, sounds). Any other theme on request |
| Story | Hook first, then want, escalation, low point, twist, a heart beat and a comic button |
| Voices | Designed in words inside each video prompt, the same description every time. No cloning, no uploads, no music |
| Shots | Image first, then video. 4 s clips (5 s with dialogue), motion from frame 1, your character in the reference slot, public gallery off |
| Caption check | Every spoken clip is played or scrubbed for letters the video model drew into the frame; a clip with a garbled caption is regenerated once with a "heard only, never shown" line |
| Edit | **New** project from the **≡** menu at the top right, canvas set to **Vertical 9:16**, clips placed in order on track 1 with **Auto Align Clips** |
| **Dead-air trim** | Every frozen or silent head and tail cut out (pixels per second measured from a clip of known length), gaps closed |
| Save and export | **Save** (a new project asks for its name) as `[Title] – Mini Drama`, exported at High / FullHD 1080×1920 / MP4 with **Create** in the export dialog, with the link from **My Videos** |
| Checkpoints | A progress ledger in the chat (production title and start date, every shot's status and generation ID, next step), posted at least every five shots and after the last shot |

## Files

| File | Use it for |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | **The prompt to paste.** Short, and loads PLAYBOOK.md from GitHub. Also what goes on the community page |
| [PLAYBOOK.md](PLAYBOOK.md) | **The full instructions** the AI reads from GitHub (or from a Project source). Its last line is the END OF PLAYBOOK marker. Edit this to update every user at once |
| `playbook/` part files | The same playbook in four parts, for when the full page comes back cut off: [part 1](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-1-rules-intake-script.md) (Sections 0–2), [part 2](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-2-style-and-character.md) (3–4), [part 3](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-3-shots-and-prompts.md) (5–6), [part 4](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md) (7–9) |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | **ChatGPT:** the four routes (desktop built-in browser, cloud browser, Project, Codex), the Full access setting, the Project loader and where each prompt goes |
| [PROMPT_COMPACT.md](PROMPT_COMPACT.md) | About 13,000 characters: a backup reference file next to PLAYBOOK.md in a Project, or a paste when GitHub is unreachable. Too long for Custom Instructions, and not guaranteed to fit Project instructions |
| [examples/christmas-the-wrong-gift.md](examples/christmas-the-wrong-gift.md) | Complete storyboard, every prompt written out: "The Wrong Gift", 3D cartoon, Christmas, 45 s |
| [examples/christmas-snowed-in.md](examples/christmas-snowed-in.md) | Complete storyboard, every prompt written out: "Snowed In", Anime, Christmas, 30 s, two photos (star and co-star) |
| [skills/christmas-mini-dramas/](skills/christmas-mini-dramas/) | Agent Skill version with the VideoExpress UI map, the pacing/trim guide and the look-and-voice guide (every style row) |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Auto-loaded by Codex / Claude Code: read the instructions, run nothing, do the work in the browser |
| [docs/troubleshooting.md](docs/troubleshooting.md) | How to run it in each assistant, plus symptom → fix |
| [docs/community-entry.md](docs/community-entry.md) | Copy-ready text for the DualUp community page |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | How to put v2.1.0 into the GitHub repo |

## Make a ChatGPT Project or Claude Project (optional)
Add [PLAYBOOK.md](PLAYBOOK.md) as a Project file (source) and put the short loader from [CHATGPT_SETUP.md](CHATGPT_SETUP.md) in the Project instructions. Then every new chat in the Project can read the full playbook and resume an unfinished production from its checkpoint. [PROMPT_COMPACT.md](PROMPT_COMPACT.md) can sit next to it as a backup file. Don't put either full prompt in ChatGPT's Custom Instructions, and don't put your photo in the Project's files: upload it to VideoExpress as `STAR - photo`. (Custom GPTs are being retired; use a Project instead.)

## Good to know
- Each image and video generation uses your VideoExpress credits. A 45 s drama is about 15 shot images plus 15 videos, plus 3–5 character images and a few retries.
- VideoExpress renders up to 5 videos in parallel. The agent waits and retries when the cap is hit, and stops after four tries without progress. If your credits run out mid-job, it stops generating, waits for pending renders, edits and exports what has rendered, and tells you which shots are missing.
- AI can still drift a little: the likeness, a face between shots, or a voice between clips. The character anchor, the verbatim Character Bible and the verbatim voice description keep that to a minimum.
- Exports stay in **My Videos** for up to 50 days.
- Your photo and your character stay in your own VideoExpress Media Library (**My AI Images**), ready for your next drama. The project is saved as "[Title] – Mini Drama". Nothing is ever shared to the public gallery, and voices are never cloned.
- **Live checks.** The app steps were checked in a small full run in the live app on 2026-12-18 (a 3D cartoon test, two shots, in 9:16 and 16:9, from character anchor to saved projects and exports). Not yet verified live: a full-length 45-second drama, the Realistic and other non-3D styles, a co-star in the second reference slot, and a real uploaded photo (the test used an AI-generated portrait). See [CHANGELOG.md](CHANGELOG.md).

See [CHANGELOG.md](CHANGELOG.md) for what changed in v2.1.0.
