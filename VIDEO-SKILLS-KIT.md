# VIDEO SKILLS KIT: reinstall the complete "Clips của Thiên" (Thien style) video-editing skill set

> **For the agent (Claude Code, Codex, Cursor…):** this is an install file. Read all of it, then **do all of section 3
> yourself** without asking the user to type commands. **Reply to the user in Vietnamese**, briefly.
> The `<!-- FILE: … -->` blocks at the end are source code and docs to recreate **verbatim**.
> Terms used here are defined in the embedded `vedit/house/GLOSSARY.md`.
>
> Packed on 2026-12-01 from the original machine (Windows 10, Claude Code). Regenerate with
> `python ~/.claude/skills/vedit/house/make_kit.py`.
>
> **Licence:** the house files and the Thien style guide are © 2026 Lục Việt Linh, MIT licence
> (`vedit/house/LICENSE`, embedded below). Third-party skills keep their own licences.

## 1. What the kit contains

| Component | Source | Role |
|---|---|---|
| **vedit** (base skill, MIT, Angelito P. Decatoria III) | `https://github.com/onetwothird/vedit` @ `605a3a99ddd138c1a7cab28f20ead216d5a77a6a` | EDL + ffmpeg video editor: Whisper, cuts, ASS captions, overlays, music |
| **vedit/house** (own work, MIT, Lục Việt Linh) | embedded in this file | The Thien-style process: `pipeline.py`, `layout.py` (layout guard: no overlapping text / text on faces), `qa.py` (checks real output frames), `sfxlib.py` (29 synthesized sounds), `polish.py`, `gfx.py`, `lofi.py`, PLAYBOOK, GLOSSARY, template, example |
| **vedit/styles/thien-talking-head-vn.md** (own work, MIT, Lục Việt Linh) | embedded | Style guide analysed from the reference video |
| **vedit-local.patch** (own work) | embedded | Patches `scripts/captions.py`, `edl.py`, `render.py`: text overlays gain font/xy/pop/outline/shadow/fade/layer, image overlays gain xy/pop, the `whip` transition gains `after_clips` |
| **effects** | `https://github.com/Vibha-Ramprakash/claude-video-effects` @ `60840acc7e126a5e34068276a23e912ec4c8c34c` | 51 face-tracking effects (YuNet + MediaPipe): orbit, spotlight, liquid-glass-graph, lean-in, checklist… |
| **mrtkeyword** | `https://github.com/Phucanh-MRT/mrtkeyword` @ `6b5da2607dbf4686a9cd52f56d712c079fe33f0c` | Automatic A→Z editing with Remotion, 62 keyword effects, captions, SFX, cover image, post caption |
| **agent-desktop** | npm `agent-desktop@1.3.1` + skill from `https://github.com/vercel-labs/agent-desktop` @ `ce2ddf07226346818de2a1c6bae9869cfad142df` | Drives desktop apps (CapCut, Explorer, dialogs) through the accessibility tree: JSON + refs instead of screenshots |

Clone only these four sources. Before running a repo's code, skim it to make sure it sends no data out.
In the checked versions the three video repos only call ffmpeg/ffprobe, Whisper and Remotion locally; the network is
used only at install time to download libraries and models.

## 2. User preferences (apply by default, do not ask again)

- **Video:** vertical **9:16, 1080×1920, 30 fps**, framing follows the speaker.
- **Length:** **1–2 min** (target 90–100 s). Only the best content, told as a story, starting with a **hook**.
- **Small file, still good-looking:** H.264 CRF 21, preset slow, ~6 Mbps.
- **Vietnamese:** Whisper `--language vi`, model `large-v3-turbo` (faster and more accurate than `medium` on CPU).
  Fix caption spelling, especially names.
- **Review:** **no draft review**. The agent checks with contact sheets and exports the final directly.
- **Folders:** finished videos go to their own OUT folder (original machine: `E:\AI Builder\Claude Edit Video`), named
  `<Name>_9x16.mp4` with a `.srt`. Never touch other files in OUT.
- **Clean-up:** when done, report the path, length before/after, file size and what was chosen. Once the final video
  exists and QA passed, **delete the work folder** with `pipeline.py done WORK` (do not ask).
- **Choose skills before working (Step 0 in the PLAYBOOK):** list the installed skills, pick the **smallest set** that
  fits the request, tell the user in 1–2 lines what is used and not used, then start.
  - Do not bring every skill in.
  - Default: only the Thien-style pipeline (vedit).
  - `effects`, `mrtkeyword`, `polish.py` (`_Motion` variant), CapCut/`agent-desktop` only when the user asks or names them.
- **CapCut:** only when the user asks. Drive it with `agent-desktop`; use screenshot computer use only where there are no
  refs, because it is slow and token-heavy. Never buy Pro items, untick cloud sync, never share online.
- **Language:** reply in Vietnamese; docs and code comments are in English.

## 3. Install steps (the agent does them)

### 3.0 Choose folders and check the machine
- Let `SK` be the agent's skills folder:
  - Claude Code: `~/.claude/skills`;
  - Codex: `~/.agents/skills`;
  - other tools: a fixed folder, then point the tool's instructions at each `SKILL.md`.
- Choose three folders, preferring the drive with the most free space (~10 GB needed):
  - `MODELS` for models and venvs (original machine: `E:/vedit-models`);
  - `WORK` for work folders (original machine: `E:/vedit-work`);
  - `OUT` for finished videos (original machine: `E:/AI Builder/Claude Edit Video`).
  - If unclear, ask the user **one question**: where should finished videos be saved.
- Set persistent environment variables (Windows: `setx`; Mac/Linux: `~/.zshrc` or `~/.bashrc`):
  `VEDIT_MODELS=MODELS`, `VEDIT_WORK=WORK`, `VEDIT_OUT=OUT`, `PYTHONUTF8=1`.
  - If the system drive is full, also set for heavy commands `TMP=TEMP=WORK/tmp`, `HF_HOME=MODELS/hf`,
    `PIP_CACHE_DIR=MODELS/pip-cache`, `npm_config_cache=MODELS/npm-cache`.
  - Emoji on Mac/Linux: set `VEDIT_EMOJI_FONT` (Mac: `/System/Library/Fonts/Apple Color Emoji.ttc`).
- Required software (install if missing):
  - Windows: `winget install Gyan.FFmpeg Git.Git Python.Python.3.11 OpenJS.NodeJS.LTS`;
  - Mac: `brew install ffmpeg git python@3.11 node`.
  - Python ≥ 3.10 and Node ≥ 18 (Node is for mrtkeyword and YouTube downloads).

### 3.1 vedit + house style
```bash
git clone https://github.com/onetwothird/vedit.git "$SK/vedit"
cd "$SK/vedit" && git checkout 605a3a99ddd138c1a7cab28f20ead216d5a77a6a
python -m pip install -e ".[all]"        # or: python -m pip install -r requirements.txt
python -m pip install "yt-dlp[default]"   # YouTube/TikTok/Facebook links (pipeline.py fetch; YouTube needs Node.js)
```
1. Extract every `<!-- FILE: vedit/... -->` block at the end of this file to `"$SK/vedit/..."`, verbatim. The
   extraction script is in section 5.
2. Apply the patch inside the vedit folder:
   - run `git apply house/vedit-local.patch`;
   - keep the patched copies: `mkdir -p house/patched && cp scripts/{captions,edl,render}.py house/patched/`.
   - If `git apply` fails because the repo changed: read the patch and apply it by hand. It is short; each hunk states its intent.
3. Insert this paragraph into `"$SK/vedit/SKILL.md"`, just below the intro (before "## Pick the workflow"):
   > **House style (this user):** for Vietnamese talking-head videos, follow `SKILL/styles/thien-talking-head-vn.md` (tight jump cuts with alternating zoom, Anton yellow section headers, center keyword pop-ups with icons, Montserrat white captions with yellow active word, infographic for numbers, quiet lo-fi + pop/whoosh SFX). Read it before editing; analyze with `--language vi`. **Workflow for this user's videos: follow `SKILL/house/PLAYBOOK.md`** (one `project.json` per video, run by `house/pipeline.py`: new → analyze → plan → all → check → done). Terms: `SKILL/house/GLOSSARY.md`.
4. Download the Whisper model in advance:
   ```bash
   python "$SK/vedit/scripts/vedit.py" doctor
   python -c "from faster_whisper import WhisperModel; WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')"
   ```
   Run the second command with `HF_HOME=MODELS/hf`. (If mrtkeyword is installed, its copy can be linked instead.)
5. Open `house/PLAYBOOK.md` and update the "This machine" section for the new machine (drives, folders, GPU).

### 3.2 effects
```bash
git clone https://github.com/Vibha-Ramprakash/claude-video-effects.git "$SK/effects"
cd "$SK/effects" && git checkout 60840acc7e126a5e34068276a23e912ec4c8c34c && rm -rf .git
```
- **Mac/Linux:** run `bash scripts/setup.sh` and wait for `READY`.
- **Windows:**
  ```bash
  python -m venv MODELS/effects-venv
  MODELS/effects-venv/Scripts/python -m pip install -r requirements.txt
  ```
  Then create a junction: `mklink /J "%SK%\effects\.venv" "MODELS\effects-venv"`.
- Insert a "## This machine — read first" section at the top of effects' `SKILL.md` (just below the title) saying:
  - **use this skill only when Step 0 in the PLAYBOOK selects it** (the user names it or asks for that kind of job); never add it to every video;
  - the venv's python path; the venv is installed, so do not re-run setup.sh;
  - always `export PYTHONUTF8=1` (Windows raises cp1252 errors without it);
  - take word timings from vedit's transcript (`vi`/`large-v3-turbo`) instead of `words.py`;
  - **apply effects to the clean cut without text**, only 2–4 effects per 1–2 min video;
  - general rules: `vedit/house/PLAYBOOK.md`.

### 3.3 mrtkeyword
```bash
git clone https://github.com/Phucanh-MRT/mrtkeyword.git MODELS/mrtkeyword-pkg
cd MODELS/mrtkeyword-pkg && git checkout 6b5da2607dbf4686a9cd52f56d712c079fe33f0c
```
- **Windows with a roomy system drive:** run `CAI-DAT.bat` (Vietnamese for "install"). It installs and links the skill
  into Claude Code and Codex.
- **Full system drive, or Mac:** do it by hand as on the original machine. `SKM = MODELS/mrtkeyword-pkg/mrtkeyword`.
  1. Create the venv and install libraries:
     ```bash
     python -m venv SKM/tools/.venv
     SKM/tools/.venv/Scripts/python -m pip install faster-whisper soundfile numpy "opencv-python-headless<5"
     ```
     On Mac use `bin/python` instead of `Scripts/python`.
  2. Install torch:
     - no GPU, or an old GPU such as GTX 10xx: `pip install torch --index-url https://download.pytorch.org/whl/cpu`;
     - a recent NVIDIA GPU: use the `cu126` index.
  3. Person-matting model: download `https://github.com/PeterL1n/RobustVideoMatting/releases/download/v1.0.0/rvm_mobilenetv3_fp32.torchscript` to `SKM/tools/models/rvm/`.
  4. Whisper: run `WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')` with `HF_HOME=SKM/tools/models/hf`.
  5. Remotion: in `SKM/template` run `npm install --no-audit --no-fund`, then `npx remotion browser ensure`.
  6. Link the skill:
     - Windows: `mklink /J "%SK%\mrtkeyword" "SKM"`;
     - Mac: `ln -s SKM "$SK/mrtkeyword"`.
- Insert into `SKM/SKILL.md`, just before "## Quy trình" (Workflow), a section "## This machine — read first" with:
  - **use this skill only when Step 0 in the PLAYBOOK selects it** (the user names it or asks for that kind of job); never add it to every video;
  - the package path, and that `CAI-DAT.bat` must not be re-run after a manual install;
  - env vars when running: `PYTHONUTF8`, `TMP`, `npm_config_cache`;
  - folders: projects in WORK; finished files copied to `OUT/<Name>_9x16_MRT.mp4` with `_cover.png` and `_caption.md`;
  - measured CPU speed: transcription ~4 min for the first 25 s (model load included); render ~7× the video length;
  - choosing the best parts: the skill **does not choose**. The agent reads the transcript, picks parts for 1–2 min and
    removes the rest with `prep_input.py --remove-words a-b,c-d`. Alternative: cut a clean 9:16 with vedit and run with `--no-cut`;
  - general rules: `vedit/house/PLAYBOOK.md`.

### 3.4 agent-desktop (driving CapCut and desktop apps)
```bash
mkdir -p MODELS/agent-desktop && cd MODELS/agent-desktop && npm install --no-audit --no-fund agent-desktop@1.3.1
```
- The npm package ships binaries for every OS with `.sha256` files. The postinstall script only downloads from the
  vercel-labs GitHub release and verifies checksums.
- Windows:
  - copy `node_modules/agent-desktop/bin/agent-desktop-win32-x64.exe` to `MODELS/agent-desktop/agent-desktop.exe` and
    check the sha256 against the `.sha256` file;
  - no permission grant needed.
- Mac:
  - use `node_modules/.bin/agent-desktop`, or `brew install agent-desktop`;
  - run `agent-desktop permissions --guide` to grant Accessibility (the user clicks the grant).
- Get the skill:
  ```bash
  git clone --depth 1 https://github.com/vercel-labs/agent-desktop.git TMP/ad
  cd TMP/ad && git fetch --depth 1 origin ce2ddf07226346818de2a1c6bae9869cfad142df && git checkout ce2ddf07226346818de2a1c6bae9869cfad142df
  ```
  Copy `skills/agent-desktop` and the platform skill (`skills/agent-desktop-windows`, `-macos` or `-linux`) into `$SK/`.
  Alternative: `agent-desktop skills get desktop` and `skills get platform` print the matching guides.
- Insert a "## This machine — read first" section at the top of `$SK/agent-desktop/SKILL.md` with:
  - **use this skill only when Step 0 in the PLAYBOOK selects it** (the user names it or asks for that kind of job); never add it to every video;
  - the binary path;
  - headless by default; `type`, `right-click`, `double-click` need `--headed`, so prefer `set-value`;
  - a minimised window needs `restore` first;
  - Electron/CEF apps need `--timeout-ms`; CapCut 9.9 exposes no UIA tree, so agent-desktop only launches/restores/closes
    it and work inside CapCut uses computer use;
  - **prefer agent-desktop over screenshot computer use** for CapCut and dialogs; use screenshots only for timeline/canvas parts without refs.
- Check: `agent-desktop status` and `agent-desktop list-windows`.

### 3.4b fast-anything (speeding up code projects; optional for video)
- Repo github.com/EL4CTEO/fast-anything, commit `53161c9c9351e90c8fff2fcd8eb2bc31b0b79ef0`, CLI v0.9.0 (newest on npm at packing time).
- Install the CLI: in `E:/dev-tools/fast-anything` run `npm i @el4cteo/fast-anything@0.9.0`.
- Copy `skills/fast-anything/SKILL.md` to `~/.claude/skills/fast-anything/` and add a "This machine" section with the
  exe path and "use proactively in any project when something is slow".
- Install Rust only when a port is really needed (ask the user first). Install it on E: with the GNU toolchain.
- Method:
  1. `scan` with a real workload;
  2. cheapest fix first (numpy, scipy, caching…);
  3. prove identical output by replaying recorded calls;
  4. report before/after for the whole app.

### 3.5 Memory
- Save the preferences in section 2 to the tool's long-term memory:
  - Claude Code: memory or CLAUDE.md;
  - Codex: AGENTS.md.
- Add one line: "Video editing → read `~/.claude/skills/vedit/house/PLAYBOOK.md` first and do Step 0 (choose the
  fitting skills, not all of them)."

### 3.6 Verify, then report to the user
1. `python "$SK/vedit/house/pipeline.py"` prints its help.
2. `python "$SK/vedit/house/polish.py" -h` runs; `python "$SK/vedit/house/sfxlib.py" --list` prints 29 sounds.
   If the fonts differ from the original machine, re-run the libass calibration (described at the top of `layout.py`)
   and adjust `ASS_EM / GLYPH_DY / GLYPH_HALF` if needed.
3. effects: `PYTHONUTF8=1 <venv python> "$SK/effects/scripts/fx.py" --help`.
4. mrtkeyword: `<venv python> SKM/scripts/suggest.py -h`.
5. If a sample video is available, run 10–20 s through each skill and give the user the output paths.
6. Tell the user (in Vietnamese): what was installed, where, how much disk it uses, and any command that still fails.

## 4. Skill summary (quick read; details in the PLAYBOOK and style guide below)

### 4.0 Choose skills first
See the "Step 0" table at the top of the PLAYBOOK (embedded below). Use only the skills each job needs.

### 4.1 Default process for one talking-head video
Run `pipeline.py` in the order `new → analyze → (write project.json) → plan → all (runs qa) → check → done`:
- Read the whole transcript, choose `ranges` in story order with the hook first, ~90–100 s in total.
- Split into `sections` (yellow headers); one `keywords` entry every ~4–5 s; `pills` for spoken lists; `cards` for numbers.
- For clips marked `NO FACE`, look at the frame and set `crop`; blurry hand close-ups go into `no_zoom`.
- `plan` removes fillers (ờ, ừm, a lone "à", stutters) and pauses over 0.25 s; extra words to remove go in `drop`.
- `build` runs the layout guard R1–R8:
  - one keyword at a time;
  - nothing over the header, captions, pills or face;
  - fits 80 % of the width;
  - keeps the bottom 16 % free for TikTok UI;
  - sounds ≥ 0.3 s apart.
  Results in `layout_report.txt`.
- Each keyword gets a meaning SFX automatically (money → cash, health → heartbeat, risk → alarm…). Ambience is declared in `ambience`.
- `qa` must PASS, then check the contact sheet by eye: face not cut, captions spelled right. Then `done` deletes the work folder.

### 4.2 Order when the user wants many effects
1. Cut a clean 9:16 version without text.
2. Add effects with **effects** (2–4).
3. Add header, keywords, captions and music with vedit.
4. If the user wants: `polish.py` for the `_Motion` version: whip at section changes, slow push-in, shake on keywords, progress bar.

### 4.2b Long video / link → several shorts (method learned from AutoClip)
- For a link run `pipeline.py fetch URL Name`.
- Read the transcript and follow 4 steps:
  1. an outline that covers all content;
  2. cut points at natural boundaries (20–60 s per short);
  3. score 0–1 on four criteria: information value, emotion, shareability, completeness;
  4. take the 3–5 best segments, one project each.
- Each short gets `_publish.md`: faithful, non-clickbait titles ≤ 60 characters; caption and hashtags; thumbnail.
- Install the AutoClip app only if the user wants its GUI and has an API key: `claude mcp add autoclip -- uvx autoclip-mcp`.

### 4.3 mrtkeyword as the alternative
Use it when the user wants the "TikTok keyword" look (orange background, Montserrat Black) or has only a voice file.
Never mix the two text systems in one video.

### 4.4 Thien style values
| Element | Value |
|---|---|
| Header | Anton 150, yellow `#FFD400` |
| Keyword | Anton 215 (the guard shrinks it if needed), yellow; blue `#1E90FF` for contrast; 3D emoji on the right; just below the captions |
| Captions | Montserrat ExtraBold, white, spoken word in yellow, 2–3 words at a time |
| Alternating zoom | 1.0 ↔ 1.15 |
| Section change | white flash + whoosh + low impact |
| Keyword SFX | meaning SFX (sfxlib); pills = rising bubbles |
| Pacing | pauses ≤ 0.25 s, fillers removed |
| Music | synthesized lo-fi, volume 0.09, ducking |
| Colour | contrast 1.06, saturation 1.12 |
| Loudness | −14 LUFS |

## 5. File extraction script (run after saving this .md on the new machine)
```python
import re, sys, pathlib
md = pathlib.Path(sys.argv[1]).read_text(encoding="utf-8")
root = pathlib.Path(sys.argv[2]).expanduser()          # = SK (skills folder)
for path, body in re.findall(r"(?m)^<!-- FILE: ([^\n]+?) -->\n`{5}[a-z]*\n(.*?)\n`{5}$", md, re.S):
    dst = root / path
    dst.parent.mkdir(parents=True, exist_ok=True)
    dst.write_text(body + "\n", encoding="utf-8")
    print("wrote", dst)
```
Save it as `extract.py` and run `python extract.py VIDEO-SKILLS-KIT.md ~/.claude/skills` **after** cloning vedit in step 3.1.

---

## 6. Embedded files (recreate verbatim)


### `vedit/house/PLAYBOOK.md`
<!-- FILE: vedit/house/PLAYBOOK.md -->
`````markdown
# Playbook: editing this user's talking-head videos in the Thien style

Standard process, first derived from the first edit (DSCF8085 → `Ca-phe-Honey_9x16.mp4`, rated 98 % by the user).
Visual spec (colours, fonts, layout): `../styles/thien-talking-head-vn.md`. This file says **how to do it**.
Terms are defined in `GLOSSARY.md`. **Reply to the user in Vietnamese**; these docs are in English for any agent.

## Step 0: choose skills BEFORE any work (mandatory for every video job)
Do not bring every installed skill into the job. Choose the **smallest set** that meets the request.
1. **List the installed skills**: `ls ~/.claude/skills`, and compare with the skill list the system reports. Skills may
   have been added or removed; do not rely on memory.
2. **Read the request and settle three things**:
   - input: raw footage, a voice file, photos plus a script, or an already exported video;
   - output: one 1–2 min highlight, several shorts, cut/subtitles only, or a livelier version of an existing video;
   - whether the user named a skill, an effect, CapCut, or said "sinh động" (lively) / "nhiều hiệu ứng" (many effects).
3. **Pick from the table**:

| Request | Use | Do not use (unless the user asks) |
|---|---|---|
| Talking-head footage → 1–2 min video (**default**) | `vedit` + `house/pipeline.py` (Thien style) | effects, mrtkeyword, polish.py, CapCut/agent-desktop |
| As above, plus effects or "livelier" | pipeline + `effects` (2–4 effects, on the clean cut) | mrtkeyword |
| Exported video, wants more motion, no CapCut | `polish.py` | rebuilding from scratch |
| "TikTok keyword" style, an effect per sentence, or only a voice file | `mrtkeyword` alone (for long input, pick the best ideas down to 1–2 min) | Thien-style text/headers |
| User mentions CapCut or another desktop app | `agent-desktop`; screenshot computer use only where there are no refs | |
| Named explicitly (`/effects orbit`, `/mrtkeyword`, "use vedit") | exactly that skill | the rest |
| Long video / podcast / livestream / **YouTube link** → several shorts | `pipeline.py fetch` (for a link) + "Long video → several shorts" below; each short built with the pipeline | AutoClip app (only if the user wants its GUI and has an API key) |
| Photos + script, AI voice | vedit story mode (D) | |
| Only cut silences or add quick subtitles | `vedit auto` / `autocut` | everything else |

4. **Tell the user in 1–2 lines, then start**, e.g. "Dùng: vedit (style Thiên). Không dùng effects/mrtkeyword vì bạn
   không yêu cầu thêm hiệu ứng." (Using: vedit, Thien style. Not using effects/mrtkeyword because no effects were asked.)
   Ask back (one question) only when two very different directions are possible and the request does not decide.
5. **Variants** (`_Motion`, `_CapCut`, `_MRT`) only when the user asks. You may **suggest** them at the end of the report.

## Mandatory rules: layout, pacing, sound (added 2026-11-29, apply to EVERY video)
Why: BaoHiem-KOC v1 had two overlapping keywords ("YÊU THƯƠNG" and "BẢO VỆ" 1 s apart) and a keyword over the chin.
The pipeline **applies these rules itself**:
- `layout.py` runs inside `build` and logs every decision to `layout_report.txt`.
- `qa.py` (`pipeline.py qa`) re-checks them on real frames of the exported video.
- Never switch these off. Read both reports before delivering.

**Text layout (layout.py, R1–R8)**
- **R1 · One keyword at a time.**
  - If the previous keyword is still on screen when the next starts, the previous one is shortened to end 0.12 s before.
  - If that leaves it under 1 s, **the later keyword is dropped**.
  - When writing `keywords`: ≥ 2.5 s apart; for a rapid list use `pills` instead of many keywords.
- **R2 · No overlap.** A keyword must not share a band with:
  - the header;
  - the caption band;
  - visible pills;
  - the **face box** (hair to chin, from `plan`, mapped through crop and zoom).

  Candidate positions, in order: the keyword's own `y` → just below captions → just above captions → below the header
  (above the head) → 0.785 → 0.53. At each position the size steps down 15 px, to 150. No room anywhere → keyword dropped.
- **R3 · Fits the frame.**
  - Big text (or the small line, whichever is wider) + emoji ≤ 80 % of the width, measured with the real Anton font.
  - Size shrinks to 140. Still too wide → dropped; shorten the text (e.g. "KẾ HOẠCH TÀI CHÍNH" → "TÀI CHÍNH").
  - The emoji is placed from the measured text width and never covers text.
  - Headers also shrink if they overflow.
- **R4 · Captions:** one position for the whole video, chosen from 0.33 / 0.24 / 0.40 to overlap the face least.
- **R5 · Header vs face:** a clip whose zoom pushes the hair into the header is not zoomed.
- **R6 · Pills:** below the caption band, inside the safe zone, in reading order.
  - Too few rows → rolling: a new pill enters, the oldest leaves, the rest move up.
  - A keyword just before the pills is shortened to make room.
- **R7 · Sound:** SFX at least 0.30 s apart. Priority: section change > keyword meaning SFX > pop/bubble.
- **R8 · TikTok/Reels/Shorts safe zone:** nothing below 84 % of the height or right of 90 % of the width (caption text,
  like and comment buttons).
- **Text geometry:**
  - Calibrated by real libass renders:
    - Anton `\fs` → width = PIL width × 0.60;
    - accented glyphs span −0.37 … +0.43 × font size around the anchor.
  - If the font changes, recalibrate with the `calib` script described in `layout.py`.
  - Face box: Haar box (brow → chin), widened 25 % up for hair, 3 % down.
  - Captions may touch the bottom 2 % of the face box; keywords may not.
- Writing `project.json`:
  - **do not set `y` on keywords** unless there is a reason; let the guard choose;
  - big text ≤ 12 characters (longer text gets smaller);
  - small line ≤ 20 characters.
- **Always finish with your own eyes**: run `qa`, then `check`, and read the images. QA catches overlaps, text on faces
  and UI-zone violations; your eyes catch the rest.

**Pacing and filler removal (`plan`)**
- Removed automatically:
  - fillers: ờ, ơ, ừ, ừm, ờm, ậm, um, uh…;
  - "à / thì / kiểu" when standing alone between two pauses;
  - stutters (same word twice in a row, "là là");
  - words listed in `"drop": [word_index, ...]`.

  `plan` prints what it removed. Words held longer than 0.9 s get a "⚠ kéo dài" (held too long) warning: check whether
  to add them to `drop`.
- Pauses are cut to at most **0.25 s** (`style.max_pause`). Pieces further apart than that are never merged.
- Next to a removed filler, tight `pad` (0.03 / 0.05 s) so the sound does not leak back. Pieces under 1 s keep the
  previous framing and zoom, to avoid jitter.

**Illustrative sound (`sfxlib.py`, 29 sounds, synthesized so there are no copyright issues)**
- **Section change:** whoosh + low impact. **Opening:** impact.
- **Pills:** bubble1 → bubble3, rising. **Keyword:** small pop + **meaning SFX**, chosen from the emoji or word:
  - 💰 / tiền (money) → cash;
  - ❤️ / sức khỏe (health) → heartbeat;
  - ⚠️ / rủi ro (risk) → alarm;
  - ⚡ / bất ngờ (surprise) → glitch;
  - 🥇 / ưu tiên (priority) → sparkle;
  - ✅ / an tâm (peace of mind) → success;
  - 😥 / quên (forget) → fail;
  - 🤔 / ? → question;
  - hôm nay (today) → tick;
  - 📊 / kế hoạch (plan) → typing / riser;
  - 🏡 / gia đình (family) → chime;
  - 🤝 / nền tảng (foundation) → thud;
  - ☂️ / bảo vệ (protect) → impact.
- Override per keyword with `"sfx": "<name>"`, `"sfx_volume"`. List: `python house/sfxlib.py --list`.
- **Ambience:** `"ambience": [{"from": word, "to": word, "type": "rain|wind|birds|ocean|clock|heart", "volume": 0.15}]`
  (max 12 s, with fades). Keywords with 🌧️ ❄️ 🌊 🌳 get a short ambience automatically.
- The sound dictionaries (`EMOJI_SFX`, `WORD_SFX`) are at the end of `sfxlib.py`; teach new words there.

## User defaults (do not ask again)
- **9:16, 1080×1920, 30 fps**, framing always follows the main speaker.
- **1–2 min** (target ~90–100 s), only the strongest content, told as a story with a hook.
- **Small file, good quality**: H.264 CRF 21, preset slow (~6 Mbps, ~70 MB for 1:37).
- Save to **`OUT/<Name>_9x16.mp4`** (+ `.srt`) — on the original machine `E:\AI Builder\Claude Edit Video`. Never touch other
  files in that folder.
- **No draft review**: check with contact sheets yourself, then export the final directly.
- **Delete the work folder when done** (user rule, 2026-12-01): once the final video exists, QA passed and the contact
  sheet was checked → `python pipeline.py done WORK`. It deletes `WORK/<Name>`, including any source copied or
  downloaded into it; the user's original files elsewhere are never touched. Do not ask again. To change the video
  later, rebuild from the original (analyze takes ~1 min). For `polish.py`/CapCut variants run `done` after the last
  step. If the user says "giữ lại" (keep it) for a video, do not run it.

## This machine
- **Drive C: is nearly full (~2 GB)**: keep everything on E:. Models in `E:/vedit-models` (`VEDIT_MODELS`), work
  folders in `E:/vedit-work/<Name>`. When running Whisper set `TMP=TEMP=E:/vedit-work/tmp`, `HF_HOME=E:/vedit-models/hf`.
- Python printing Vietnamese fails with cp1252 → scripts call `sys.stdout.reconfigure(encoding="utf-8")`; otherwise
  set `PYTHONUTF8=1`.
- Paths with Vietnamese accents (e.g. `CLIPS CỦA THIÊN.mp4`): use glob or Python, not a direct `cp`.

## Steps (CLI: `python ~/.claude/skills/vedit/house/pipeline.py ...`)

1. **`new SRC.mp4 Name`** → creates `WORK/Name/project.json` from the template.
2. **`analyze Name`** → Whisper `vi` / `large-v3-turbo` (measured 2026-11-29 on 58 s: 1.5× faster than medium,
   word error rate 4.7 % vs 5.5 %). The model is `E:/vedit-models/large-v3-turbo` (a junction to mrtkeyword's copy).
   **Read all of** `src.edit/transcript.main.txt` and look at 1–2 `frames/overview_*.jpg`.
3. **Write `project.json`** (full example: `examples/ca-phe-honey.project.json`):
   - `fix`: `{word_index: "correct text"}` fixes Whisper errors (wrong accents, misheard words, names like "Honey").
     Only words inside the chosen ranges matter (they become captions).
   - `ranges`: `[first_word, last_word]` spans **in story order** (reordering the source is allowed).
     The first range is the **hook**: the most intriguing question or idea, even if it is at the end of the source.
     Total ~90–100 s of speech. Each range must hold whole sentences; never cut mid-idea.
   - `sections`: one header per big idea; `from` = first word of that section (usually the start of a range).
     The first section has `sub` (white sub-line). Section changes get a flash + whoosh automatically.
   - `keywords`: one every ~4–5 s. `w` = word index when it is said, `big` 1–3 words in CAPITALS, `small` the line
     above, `icon` an emoji, `color` `"blue"` for contrast / negation / water-cold ideas, otherwise yellow.
     Numbers get their own very big keyword (`"size": 250–260`); long text smaller (`"size": 180–190`).
     Do not set `y` (the guard chooses); ≥ 2.5 s apart; optional `sfx` (a sound name from sfxlib).
   - `pills`: when the speaker lists things (morning/noon/evening, pros/cons). `items: [[w, "Text", "emoji"]]`,
     `until` = word where the list ends.
   - `cards` (optional): full-screen infographic for number comparisons.
4. **`plan Name`** → prints the final clip list (clip number, time, cx, face found or not).
   A clip marked `NO FACE` (hand close-up, product, landscape shot) **must be looked at**; set `crop`:
   `{"clip_number": [cx, cy]}`; close-ups that blur when zoomed go into `no_zoom`.
   To see a source frame: `vedit frames SRC --at T --grid` (each grid line = 0.1).
5. **`all Name`** → build EDL → graphics/SFX/music → render → qa. Build warns if the length is outside 60–120 s.
   5b. Fix loop: `build` → `assets` → `render --draft` → `qa`; when clean, `render` (final, slow) once.
6. **`qa Name`** (runs at the end of `all`) → must print `QA PASS`; on FAIL read `qa_report.txt`, fix, rebuild.
   Also read `layout_report.txt` (which keywords were moved, shortened or dropped). If the guard dropped a keyword that
   carries a key message, remove a less important neighbour instead and rebuild.
   **`check Name 1 4 13 20 35 ...`** → ~12 time points (hook, every header, every pill, every `crop` clip),
   **read** the contact sheet and check:
   - the face is not cut off (especially at zoom 1.15);
   - no text on the face, nothing over the edges;
   - icons sit next to their keyword;
   - captions are spelled correctly.
   Edit `project.json` → re-run `build`/`assets`/`render` (unchanged clips are cached).
7. Report to the user (in Vietnamese):
   - path of the mp4/srt, length before/after, file size;
   - what was chosen and why (short bullets);
   - then run `pipeline.py done WORK` (delete the work folder) and say how many MB were freed.

## Long video / link → several shorts (method learned from AutoClip, 2026-11-29)
AutoClip (github.com/zhouxiaoka/autoclip, MIT) is an open-source OpusClip alternative.
- **The app is not installed**, because:
  - it needs an AI API key or Ollama (this machine is CPU-only);
  - the stack is heavy (FastAPI, Celery, Redis);
  - its templates are Chinese-style, unlike the Thien style.
- Install it only if the user wants to click through its GUI or has an API key:
  - app: the `-setup.exe` in the repo's Releases;
  - or MCP: `claude mcp add autoclip -- uvx autoclip-mcp`.
- The agent **does its "brain" part itself** on the transcript, in 5 steps:

1. **Get the source**: link → `pipeline.py fetch URL Name` (yt-dlp, ≤ 1080p, link saved in `source_url.txt`).
   A file → `new`. Then `analyze`.
2. **Outline that covers everything**:
   - Read the whole transcript and split it into topics.
   - Cover ≥ 95 % of the valuable content, including the first 10–15 min and the last 5–10 min.
   - Collect stray points under "minor points".
   - Each topic is one clear change of subject; merge duplicates.
3. **Cut points**:
   - Start at the first substantive sentence; skip greetings and transitions.
   - End at the last sentence of the idea; **do not include the following summary or transition**.
   - Cut at natural boundaries ("nói đến…" (speaking of…), "nhưng…" (but…), "tóm lại…" (in short…),
     "vậy nên…" (so…)). Never mid-sentence or mid-argument.
   - TikTok/Reels shorts 20–60 s (max 90). YouTube "topic" cuts 1.5–6 min.
4. **Score** each candidate 0–1 on four criteria:
   - **information value**: own perspective, density of ideas;
   - **emotion**: curiosity, empathy, surprise; a clear stance;
   - **shareability**: a quotable line, sparks discussion, easy to share;
   - **completeness**: has a beginning and an end, works without context.

   Add a one-sentence reason (15–30 words). Take the 3–5 best; show the user the score table, rejected ones included.
5. **Each short = one project** (`Name-1`, `Name-2`…), built in the Thien style. The pipeline already has the layout
   guard, QA, filler removal and SFX.
   - The hook is the strongest line of that segment.
   - Export `OUT/<Name>-<n>_9x16.mp4`.

**Publish kit per short**: `<Name>-<n>_publish.md` next to the video.
- **Titles**:
  - one main title + 2 alternatives, ≤ 60 characters;
  - **faithful to the content, no clickbait** (no "SỐC" (SHOCK), "không tin nổi" (unbelievable));
  - state the best line, the strongest emotion or the most useful information.
- **Caption**: 2 hook lines + summary + call to action, 5–8 Vietnamese and English hashtags, credit the source if from a link.
- **Thumbnail**: `vedit thumbs` picks the most expressive frame + 3–5 words.
- TikTok/Reels/Shorts share the 9:16 version. Long YouTube versions stay 16:9.

**Copyright**: video from someone else's link is used only if the user owns the rights or the channel; always credit
the source in the caption.

## Lessons from the first edit (already built into the pipeline; do not undo)
- Cut clips at punctuation, merge pieces < 1.2 s: avoids sentences chopped mid-way.
- Text sizes that read well on a phone: header Anton **150**, keyword **215**, pill scale **0.8**.
  The first version was ~1.4× smaller and the user found it too small.
- The face detector misses hand / coffee-bean close-ups → wrong crop; always check `NO FACE` clips.
- Zoom 1.15 on hand close-ups is blurry → `no_zoom`.
- The face gets cut when `crop_x` is near the edge (e.g. 0.63) → pull it back to ~0.5.
- Music: synthesized lo-fi (`lofi.py`, no copyright issues), volume 0.09 + ducking; colour contrast 1.06 / saturation 1.12.

## Files
| File | Role |
|---|---|
| `pipeline.py` | CLI for the steps above |
| `project.template.json` | template + default style values (`style`: header_size, keyword_size, pill_scale, zoom, music_volume, crf) |
| `examples/ca-phe-honey.project.json` | complete example from the first video |
| `gfx.py` | draws 3D emoji, pills, chips, flash, infographic cards (Pillow, Segoe UI Emoji) |
| `lofi.py` | synthesized lo-fi music bed |
| `layout.py` | layout guard against overlapping text / text on faces / overflow (R1–R8), called by `build` → `layout_report.txt` |
| `qa.py` | layout QA on real frames of the exported video (`pipeline.py qa`) → `qa_report.txt` |
| `sfxlib.py` | 29 synthesized sounds + emoji/word → sound tables (`--list`) |
| `polish.py` | motion pass on an exported video (whip, push-in, shake, progress bar) |
| `make_kit.py` | writes the portable kit `VIDEO-SKILLS-KIT.md` |
| `GLOSSARY.md` | the terms used in these docs |
| `LICENSE` | MIT licence for the house files and the Thien style guide |
| `../scripts/captions.py`, `../scripts/render.py` | patched: text overlays accept `font/xy/pop/outline/shadow/fade/layer`, image overlays accept `xy/pop`. Patched copies are in `patched/`; after reinstalling vedit from GitHub, copy them over `scripts/` (or apply `vedit-local.patch`) |

## Pipeline speed (measured with the fast-anything method, 2026-11-29, 52 s video, 8-thread CPU, GTX 1050)
Baseline: analyze (Whisper) 100 s, plan 10 s, build 0.5 s, assets 1 s, render 95 s (27 s clip renders + 67 s final
pass), qa 12 s.
- **Render:**
  - In the final pass the filter chain (overlays, ASS, audio) takes only ~19 s; **the rest is x264 `slow`**.
  - Against a lossless reference:

    | Preset | Time | Size | SSIM |
    |---|---|---|---|
    | `slow` | 62 s | 17.7 MB | 0.9903 |
    | `medium` | 49 s | 18.8 MB | 0.9904 |
    | `veryfast` | 27 s | 16.1 MB | 0.9892 |

  - Therefore:
    - **fix loops use `render --draft`** (36 s);
    - **the delivered video uses `render`** (`slow`, smallest file, as the user wants);
    - **before `polish.py` use `render --hq`** (veryfast CRF 14), because polish re-encodes.
- **NVENC (GPU)** is not usable: ffmpeg 9 needs NVIDIA driver ≥ 610, the machine has 560. Updating the driver is the
  user's decision, and GTX 1050 NVENC quality is worse than x264.
- **Whisper:** switched to `large-v3-turbo`: 1.5× faster and more accurate.
- **plan / qa:** frames read with OpenCV instead of one ffmpeg process per frame (10.4 → 7.9 s; 11.9 → 10.1 s).
  Face boxes differ ≤ 2 %; layout and QA results identical.
- **sfxlib.lowpass:** scipy plus an exact block solution, ~30× faster; all 29 WAVs sample-identical.
- **Not worth doing further:**
  - build and assets are under 1 s;
  - the rest is ffmpeg, libass and Whisper, already native code;
  - no pure-Python function is worth porting to Rust.

## Adding effects in CapCut (tried 2026-11-26, CapCut 9.8, driven by computer use)
1. Find section changes (white flash) with signalstats YAVG > 190, then cut the exported video into `partN.mp4`
   (CRF 14) in `E:/vedit-work/capcut`.
2. CapCut often starts minimised with no visible window: request access to both `CapCut` and `capcut.exe`. If still
   hidden, use PowerShell `ShowWindow(handle, 3)`.
3. Inside CapCut (Vietnamese UI labels in quotes):
   - New project → "Nhập" (Import) → From device → type the file names in File name → drag all parts to the timeline.
   - Transition: search "Kéo vào" (Pull in, free), drag onto the joins, then "Tất cả" (Apply to all).
   - Effects: "Mở dần" (Fade open) at 0 s, "Tuyết lóe sáng" (Snow flash) at the start of the last part.
   - **Avoid items with the purple diamond (Pro).**
4. Export:
   - set the name and folder to `E:/AI Builder/Claude Edit Video` (folder via the dialog);
   - **untick "Đồng bộ video đã xuất vào không gian"** (sync export to cloud space);
   - after export, close the TikTok/YouTube share popup; never share.
5. The default bitrate "Được đề xuất" (Recommended) gives ~10 Mbps (121 MB for 1:37). Lower it for a smaller file.

## A livelier video without CapCut: `polish.py` (approved 2026-11-27)
`python house/polish.py IN.mp4 OUT.mp4` runs on an exported video. One ffmpeg pass, same audio and length, ~3 min for 1:37.
- Finds section changes (white flash) and keyword moments (big yellow/blue text in the middle) itself. Override with
  `--cuts` / `--hits`.
- Adds:
  - whip (alternating left/right slide + 0.3 s motion blur) at section changes;
  - slow push-in 1.00 → 1.06 within each section;
  - 0.3 s decaying shake when a keyword appears;
  - a yellow progress bar at the top edge.
- Smaller file than the input: 65 MB vs 73 MB at CRF 21.
- Only when the user wants a livelier version (see Step 0): export `<Name>_9x16_Motion.mp4`.
- Better when the source still exists: `"transition": {"type": "whip", "duration": 0.3, "after_clips": [...]}` in the
  EDL (patched vedit) together with `zoom: {from, to}`, so text does not blur or shake with the video.

## effects skill (`~/.claude/skills/effects`, installed 2026-11-27)
51 face-tracking effects (orbit, spotlight, liquid-glass-graph, lean-in, checklist, messages, led-sign…), which can sit
behind the speaker's head.
- Run: `PYTHONUTF8=1 ~/.claude/skills/effects/.venv/Scripts/python.exe ~/.claude/skills/effects/scripts/fx.py --plan plan.json IN.mp4 OUT.mp4`.
  Preview first with `--still t1,t2` and read the images. ~1 min per 10 s of video.
- **Correct order**: clean 9:16 cut (no text) → effects → vedit adds header, keywords, captions, music → `polish.py`.
  Applied to a video that already has text, the effects cover the text.
- Lessons:
  - Text behind the head (`backdrop-word`, `spotlight`) needs space above the head; a face near the top edge cuts the text.
  - `liquid-glass-graph` always draws a rising line; use it only for increasing numbers.
- Good fits for the Thien style:
  - `liquid-glass-graph` / `over-the-shoulder-zoom` for numbers;
  - `checklist` / `apple-toggles` for lists (instead of pills);
  - `lean-in` for emphasis;
  - `messages` for audience questions;
  - `led-sign` for the hook.
- Only 2–4 effects per video, 1.5–4 s each.

## mrtkeyword skill (`/mrtkeyword`, installed 2026-11-27, by Phúc Anh MRT)
Automatic A→Z editing with Remotion: transcribe → cut stumbles → split into 3.5–9 s segments → one keyword effect per
segment (62 coded effects: text-behind, locked-on, glass-counter, task-list, check-stamp, messages, led-sign,
cta-circle…) → captions, SFX, cover image, FB/TikTok caption.
Machine notes are at the top of `~/.claude/skills/mrtkeyword/SKILL.md` (env vars, E: folders, CPU speed).
- **When**: the user wants "many effects, TikTok keyword style", or has only a voice file, or says `/mrtkeyword`,
  "dựng video này" (build this video). The default Thien style still uses the vedit pipeline.
- **Its own style** (orange background, white/yellow Montserrat Black with navy outline, 2–4-word captions) differs from
  the Thien style (yellow Anton headers). Never mix the two text systems in one video; borrow single effects only.
- **Input must be clean (no burned-in text)**: on a video with text, its effects cover the text and face detection
  drifts (seen when tested on Ca-phe-Honey).
- **1–2 min highlights**: the skill does not choose the best parts → choose them and use `--remove-words`, or cut first
  with vedit and run with `--no-cut`.
- Plan file `work/plan.json`: a cue = the word as Whisper heard it (even misspelled); `fix` corrects captions (e.g.
  "đặt"→"đạt", "ấm"→"ẩm", "sưng muối"→"sương muối"). 6–10 keywords/min, ≥ 3 layouts, no immediate repeats. After
  `build_data` always run `sfx_plan` and remove events until no "quá dày" (too dense) ⚠ remains.
- After render, `polish.py --no-bar` can add whip/shake, but usually it is lively enough already.
- Test output: `E:/vedit-work/mrt-test/mrt-test.mp4` (24 s, locked-on + glass-counter + check-stamp) — may have been deleted.

## Driving desktop apps (CapCut…) with agent-desktop (installed 2026-11-27)
`E:/vedit-models/agent-desktop/agent-desktop.exe` (Vercel Labs, v1.3.1) reads an app's accessibility tree → JSON with a
`ref` per control, then click/set-value by ref. **Much cheaper than screenshot computer use**, and headless (no mouse).
- Loop: `snapshot --app CapCut.exe -i --compact` (heavy apps: `--skeleton` first, then `--root <ref>`) → `click '<ref>'`
  → snapshot again to verify.
- A ref is valid only for the snapshot it came from; after UI changes take a new snapshot. Minimised window →
  `restore --app CapCut.exe` first.
- **Tested 2026-11-29 on CapCut 9.9: CapCut's UI (self-drawn Qt/Lynx) exposes NO UIA tree**: a snapshot shows one
  `window` node, even with `--timeout-ms 30000`. So agent-desktop is only used to `launch` / `list-windows` / `restore` /
  `close-app` CapCut; work inside CapCut uses computer use (screenshots). `launch` needs a Windows path:
  `launch 'C:\Users\Admin\AppData\Local\CapCut\Apps\<ver>\CapCut.exe' --activate`.
- Cheaper than screenshots for "does CapCut have feature X?": grep the UI strings in
  `%LOCALAPPDATA%/CapCut/Apps/<ver>/Resources/po/vi-VN.po` (or `en.po`).
- The CapCut rules above still apply (avoid Pro, untick cloud sync, never share).

## Packing for another machine
`python house/make_kit.py` → `OUT/VIDEO-SKILLS-KIT.md`: one self-contained .md (3 repos pinned to commits + all house
files, style guide and patch embedded verbatim + user preferences + install steps). Give that file to an agent on the
new machine and it reinstalls everything. **After editing any house/style file, run make_kit.py again.**

## Gaze correction / changing clothes (researched 2026-11-29)
- **Gaze to camera**: CapCut 9.9 PC has **"Giao tiếp bằng ánh mắt"** (Eye contact). It applies to the main person only,
  may report "applied partially", and needs a clearly visible face. No skill in vedit/effects/mrtkeyword can do this.
  Do it in CapCut first (computer use, only when the user asks), export, then edit in the Thien style.
- **Changing clothes in an existing video**: CapCut cannot (its "clothes" feature generates model photos/videos from
  product images). It needs an AI video service (Runway Aleph, Luma Modify, Kling) per short segment; this machine has
  too little GPU for the open-source option (Wan VACE).

## Lessons from phone-shot vertical video (BaoHiem-KOC, 2026-11-29)
- **CapCut eye contact works** (CapCut 9.9, labelled **Free**): "Nhập" (Import) → drag to timeline → select the clip →
  Video › "Cơ bản" (Basic) → scroll down, tick "Giao tiếp bằng ánh mắt" (~20 s for 58 s) → "Xuất" (Export) (untick
  cloud sync, close the share popup). Output is 1080×1920 with the same length as the source → reuse the source
  transcript and only point `src` at the corrected file. A new project shows "Dung lượng ổ đĩa không đủ" (not enough
  disk space; C: is full) → click "Tiếp tục" (Continue). The Export button is just left of the minimise button: take a
  full-scale screenshot before clicking.
- **Vertical sources**: `plan` now detects faces at 360×640 (it used to force 640×360 → NO FACE on every clip).
- **Close-up face in the middle of the frame**: a keyword at y 0.53 covered the chin/mouth. Since 2026-11-29 the layout
  guard handles this (R2/R6); no manual `y` / `y0` needed.
- **Dark/grey video**: `project.json` accepts `"color"` (overrides contrast/saturation/brightness/gamma). Approved values:
  `{"contrast":1.05,"saturation":1.18,"brightness":0.02,"gamma":1.12}`; test first with ffmpeg `eq` on one frame.
- **polish.py when keywords are not in the middle band**: auto-detection misses → take the times from `edl.json`
  (flash.png `at+0.06` = cuts, sfx/pop.wav `at` = hits) and pass `--cuts/--hits`.
- Short viral videos (< 60 s): keep almost all content, move the strongest call to action up as the hook; the build
  warning "outside 1-2 min" can be ignored.
- **Re-exporting the eye-contact version (2026-11-29)**: the CapCut project (e.g. "1129") keeps the eye-contact effect
  after the work folder is deleted; put the source file back at its old path, open the project → Export. In the
  export dialog, switch off "Xóa hình mờ" (labelled Pro) or the export does not start. While CapCut is open it locks
  the source and the exported file (`mv` fails): `cp` them, then `agent-desktop close-app CapCut.exe`.
`````


### `vedit/house/GLOSSARY.md`
<!-- FILE: vedit/house/GLOSSARY.md -->
`````markdown
# Glossary: terms used in the house video docs

Every house document (`PLAYBOOK.md`, `KIT_HEADER.md`, `../styles/thien-talking-head-vn.md`) uses these terms with exactly
these meanings. One term per thing. Vietnamese words in the docs are either content (subtitle text, filler words,
UI labels of Vietnamese-language apps) or the original name of something; each is glossed in English where it appears.

## People and places

| Term | Meaning |
|---|---|
| **user** | The person the videos are made for. Speaks Vietnamese. **Always reply to the user in Vietnamese**, in plain words. |
| **agent** | The AI coding agent running these tools (Claude Code, Codex, Cursor, ...). |
| **house** | The folder `vedit/house/`: this user's own pipeline, rules and docs on top of the third-party `vedit` skill. |
| **Thien style** | The default visual style, analysed from the reference video "Clips của Thiên" (Thien's Clips). Spec: `../styles/thien-talking-head-vn.md`. |
| **MODELS** | Folder for models, virtual environments and caches. Env var `VEDIT_MODELS`. Original machine: `E:/vedit-models`. |
| **WORK** | Folder holding one **work folder** per video. Env var `VEDIT_WORK`. Original machine: `E:/vedit-work`. |
| **work folder** | `WORK/<Name>/`: everything for one video (copied source, transcript, `project.json`, render cache, graphics, sounds). Deleted with `pipeline.py done` once the final video exists. |
| **OUT** | Folder for finished videos. Env var `VEDIT_OUT`. Original machine: `E:/AI Builder/Claude Edit Video`. |
| **SK** | The agent's skills folder (Claude Code: `~/.claude/skills`; Codex: `~/.agents/skills`). |

## Pipeline objects

| Term | Meaning |
|---|---|
| **pipeline** | `house/pipeline.py`, the CLI that runs all steps for one video. |
| **step** | One pipeline command: `new`, `fetch`, `analyze`, `plan`, `build`, `assets`, `render`, `qa`, `check`, `done` (`all` = plan → build → assets → render → qa). |
| **source** | The input video (`src` in `project.json`). |
| **transcript** | Whisper output with numbered words: `src.edit/transcript.main.txt`. |
| **word index** | The number of a word in the transcript (`#120`). Most `project.json` fields point at word indices. |
| **project.json** | The per-video edit plan written by the agent: ranges, sections, keywords, pills, fixes, style overrides. |
| **range** | `[first_word, last_word]`: a span of speech kept in the final video. Ranges are listed in story order. |
| **clip** | A piece of a range after `plan` splits it at sentence ends, removed words and long pauses (~3 s each). |
| **EDL** | Edit decision list, `edl.json`: the clips and overlays that `vedit` renders with ffmpeg. |
| **hook** | The first 0–3 s: the strongest question or claim, placed first even if it comes late in the source. |
| **section** | One topic of the video. Shown as a **header**. |
| **header** | Yellow Anton title at the top of the frame for the whole section. |
| **keyword** | A big pop-up word or phrase (1–3 words, upper case) with a small line above it and an emoji/icon beside it, shown 1.5–3 s while the speaker says it. |
| **small line** | The short white line above a keyword (`small` in `project.json`). |
| **pills** | Rounded dark list items with a yellow border, used when the speaker lists things. |
| **card** | Full-screen infographic for numbers and comparisons. |
| **captions** | Karaoke subtitles: white Montserrat, the spoken word highlighted yellow. Also exported as `.srt`. |
| **filler** | A hesitation sound or empty word that `plan` removes (Vietnamese: ờ, ơ, ừ, ừm, ờm, ậm, um, uh; "à / thì / kiểu" when standing alone). |
| **stutter** | The same word said twice in a row ("là là"); `plan` keeps one. |
| **pause** | Silence between words. Kept at most **0.25 s** (`style.max_pause`). |
| **punch-in / zoom** | Alternating scale between clips (1.0 ↔ 1.15) to hide jump cuts. |
| **crop_x / cx** | Horizontal centre of the 9:16 crop, 0–1 of the source width. |
| **face box** | Haar-cascade face rectangle (brow to chin), widened 25 % up for hair and 3 % down. |
| **NO FACE clip** | A clip where face detection found nothing (hand close-up, product shot): the agent must look at the frame and set `crop`. |
| **flash** | Short white flash (~0.2 s) plus whoosh at a section change. |
| **SFX** | Short sound effects, synthesized by `sfxlib.py` (29 sounds, no copyright issues). |
| **meaning SFX** | The sound chosen for a keyword from its emoji or word (money → cash, health → heartbeat, risk → alarm, ...). |
| **ambience** | A quiet background sound bed (rain, wind, birds, ocean, clock, heart), max 12 s. |
| **music bed** | Synthesized lo-fi music (`lofi.py`), volume ~0.09 with ducking under speech. |

## Checks and outputs

| Term | Meaning |
|---|---|
| **layout guard** | `layout.py`, run inside `build`: rules R1–R8 that stop overlapping text, text on faces and text off-screen. Writes `layout_report.txt`. |
| **R1 … R8** | The layout rules, defined in `PLAYBOOK.md` › "Mandatory rules". |
| **safe zone** | The area not covered by TikTok/Reels/Shorts UI: above 84 % of the height and left of 90 % of the width. |
| **QA** | `qa.py` (`pipeline.py qa`): checks real frames of the rendered video for text-on-text, image-on-text, text-on-face and safe-zone violations. Must print `QA PASS`. |
| **contact sheet** | A grid of output frames at chosen times (`pipeline.py check WORK t1 t2 ...`). The agent reads it as an image: the visual check. |
| **render modes** | `render --draft` (x264 veryfast, for fix loops), `render` (final, x264 slow, smallest file), `render --hq` (veryfast CRF 14, input for `polish.py`). |
| **final video** | `OUT/<Name>_9x16.mp4` plus `<Name>_9x16.srt`. Variants: `_Motion` (polish.py), `_CapCut`, `_MRT` (mrtkeyword). |
| **publish kit** | `<Name>_publish.md` next to a short: titles, caption, hashtags, thumbnail. |
| **Step 0** | Skill selection before any video job (`PLAYBOOK.md` › "Step 0"). Called "Bước 0" in older notes and in the user's words. |
| **kit** | `VIDEO-SKILLS-KIT.md`: one self-contained file that reinstalls everything on another machine (`make_kit.py`). |

## Other skills

| Term | Meaning |
|---|---|
| **vedit** | Third-party base skill (MIT, Angelito P. Decatoria III): EDL renderer, Whisper, captions. |
| **effects** | Third-party skill: 51 face-tracking effects. |
| **mrtkeyword** | Third-party skill (Phúc Anh MRT): Remotion-based auto editor, 62 keyword effects, its own orange style. |
| **agent-desktop** | Third-party CLI (Vercel Labs) that drives desktop apps through the accessibility tree. CapCut 9.9 exposes no tree, so it is only used to launch, restore and close CapCut. |
| **computer use** | Screenshot-and-click control of the desktop. Used inside CapCut. |
| **CapCut eye contact** | CapCut's free "Giao tiếp bằng ánh mắt" (Eye contact) feature that redirects the speaker's gaze to the camera. |
| **fast-anything** | Speed method/skill: measure, fix only the hot 5 %, prove identical output. |
`````


### `vedit/house/LICENSE`
<!-- FILE: vedit/house/LICENSE -->
`````text
MIT License

Copyright (c) 2026 Lục Việt Linh

Scope: the files in this folder (vedit/house/: pipeline.py, layout.py, qa.py, sfxlib.py, polish.py, gfx.py, lofi.py,
make_kit.py, PLAYBOOK.md, GLOSSARY.md, KIT_HEADER.md, project.template.json, examples/, vedit-local.patch) and
vedit/styles/thien-talking-head-vn.md. The base skill "vedit" (Copyright (c) 2026 Angelito P. Decatoria III, MIT) and
the other third-party skills (effects, mrtkeyword, agent-desktop, fast-anything) keep their own licences.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
`````


### `vedit/styles/thien-talking-head-vn.md`
<!-- FILE: vedit/styles/thien-talking-head-vn.md -->
`````markdown
# Style: "Clips của Thiên" (Thien style) — Vietnamese vertical talking head, dense motion text

Analysed from the reference video `CLIPS CỦA THIÊN.mp4` (1080×1920, 30 fps, 1:55, −14 LUFS). Default style when this
user sends a talking-head video to edit. Terms: `../house/GLOSSARY.md`. How to build it: `../house/PLAYBOOK.md`.
On-screen text is Vietnamese; English glosses are in brackets.

## 1. Format and pacing
- **9:16, 1080×1920, 30 fps.** One person talking straight to the camera (phone/webcam), seated at a desk, office background.
- **Very tight cuts:** no pause > 0.45 s; most gaps between sentences 0.12–0.3 s. Speech rate ~3.8 words/s.
  → `pad: [0.05, 0.10]`, pauses cut to ≤ 0.25 s, all fillers ("ờ, ừm") and stumbled/repeated sentences removed (keep the last take).
- **Jump cut every ~3 s** (36 cuts / 115 s). Each cut **alternates the zoom**: 1.0 ↔ 1.15–1.25 (strong punch-in, face
  ~45 % of the frame). Occasionally a slight zoom out (0.95–1.0) for variety.
- **Section changes** (new topic, e.g. "Giá bán thế nào?" [What's the price?]) use a short **white flash** (~0.2 s) + whoosh.

## 2. Text system (3 layers; there is always text on screen)
| Layer | Position | Font / colour | Behaviour |
|---|---|---|---|
| **Header** (section title) | top, ~5–12 % of the height | Anton (bold condensed), **yellow #FFD400**, thick black outline + shadow | Stays for the whole section, changes with the topic. Hook: a 2-line question ("SKILL EDIT VIDEO / LẤY Ở ĐÂU?" [where to get them?]) + 1 small white Montserrat sub-line ("Share free cho tất cả mọi người" [free for everyone]) |
| **Keyword pop-up** | chest height, **never over the face or captions** (the layout guard chooses the position) | Small white Anton line above ("CÓ CÁI" [there is], "TIẾP TỤC" [continue]) + **big keyword** in yellow Anton (or **blue #1E90FF** for contrast/emphasis: "GIỮ NGUYÊN" [keep as is], "NGƯNG DRAMA" [stop the drama], "= KHÔNG THƯƠNG MẠI" [= non-commercial]) | Pop scale-in, on screen 1.5–3 s exactly when the word is said, with **one 3D emoji/icon** on the right (🚀 upgrade, 🔒 keep, 💸 costs money, 🎁 free, 📁 skill pack, ✂️ edit) |
| **Captions** | ~60 % of the height (middle-low, just below the keyword) | Montserrat ExtraBold, **white**, lower case, thin black outline/shadow; **the spoken word highlighted yellow #FFD400** | 2–3 words at a time, word-by-word karaoke, no background box |

Rule: numbers get their own very large keyword ("51", "8 SKILL", "= 1399").

## 3. Supporting graphics (graphic b-roll, no outside footage)
- **Chips/cards**: rounded, dark navy with a yellow border, small label "SKILL" + a name ("Edit A-Z", "Short dọc"
  [vertical shorts], "Hiệu ứng" [effects]), appearing one by one (stagger ~0.4 s) during lists.
- **Platform logos** (TikTok, YouTube, Facebook, Instagram) pop in one by one as they are named.
- **Phone profile mock-up + "LINK SKILL FREE" button** on the left when saying "link ở bio" (link in bio) + keyword "LINK Ở BIO".
- **Small polaroid photos** of objects (microphone "MIC"), emotion **memes/stickers** (a begging cat for "thông cảm một
  xíu nha" [bear with me]), a red strike-through icon for negations ("ngưng drama").
- **Pill bullet lists** (dark with yellow border): "Gói Claude Max" [Claude Max plan], "Mua phông chữ" [buy fonts].
- **Full-screen infographic** for comparisons/numbers: dark navy background (#0D1117) with a faint grid, yellow Anton
  title, bars (grey = reference, yellow = the product, green = the option), each bar sliding in as it is mentioned;
  in/out with a ~0.5 s cross-dissolve over the speaker.

## 4. Sound
- Final loudness **−14 LUFS**, clear compressed voice.
- **Very quiet lo-fi/chill music** (measured −20 to −30 dB in the gaps) → `music.volume ≈ 0.08–0.12`, ducking on.
- **SFX**: whoosh at section changes and when big graphics fly in, a small pop when a keyword/icon appears (many SFX, all quiet).
- **Meaning SFX** (added 2026-11-29): each keyword gets one sound matching its meaning (money → ka-ching, health →
  heartbeat, risk → alarm, surprise → glitch, number one → sparkle); section change = whoosh + low impact; pills =
  rising bubbles; optional ambience (rain, wind, birds, ocean, clock). Never two sounds within 0.3 s.
- **Never**: two keywords at once, text on the face, text on captions, an emoji on text, text over the frame edge (see
  PLAYBOOK "Mandatory rules").

## 5. Content structure
1. **Hook 0–3 s**: a big question in the header + a benefit sub-line ("Share free…"), graphics from 0.5 s.
2. Body split into **sections by idea**, each with its own header ("BỘ RIÊNG 12 SKILL" [a separate pack of 12 skills],
   "BỘ 51 SKILL EDIT VIDEO" [51 video-editing skills], "GIÁ BÁN THẾ NÀO?" [what's the price?]).
3. A call to action in the middle ("LINK Ở BIO" [link in bio]); the end is a thank-you + channel direction
   ("SINH VIÊN · CỘNG ĐỒNG" [students · community]).

## 6. Building it with vedit
Works as is:
```json
"output": {"aspect": "9:16", "width": 1080, "height": 1920, "fps": 30},
"pad": [0.05, 0.10],
"captions": {"enabled": true, "style": "pop", "max_words": 3, "font": "Montserrat",
             "color": "#FFFFFF", "highlight": "#FFD400", "uppercase": false,
             "position": "middle", "hide_fillers": true, "srt": true},
"audio": {"normalize": true, "target_lufs": -14, "voice_polish": true,
          "music": {"path": "<lofi.mp3>", "volume": 0.1, "duck": true}},
"transition": {"type": "none"}
```
- Alternate clips `"zoom": 1.0` / `"zoom": 1.2` (`"punchin": false`), `focus` on the face.
- Header = `text` overlay, position `top`, colour `#FFD400`, lasting the whole section; keyword = `text` overlay `center`.
- Icons/logos/mock-ups = `image` overlay `pip` (transparent PNG) + `audio` overlay pop.wav (made with `vedit sfx`).
- Infographic = a separate PNG/MP4 rendered with Pillow, then a `video`/`image` overlay `full`.
- Fonts: **Anton** and **Montserrat ExtraBold** have full Vietnamese diacritics. Do NOT use Bebas Neue / Poppins /
  Archivo (missing diacritics).

vedit has been patched (text overlays accept font/xy/pop/outline, image overlays accept xy/pop) and the whole process
is packaged as `house/pipeline.py`. **Step by step: `house/PLAYBOOK.md`.**
`````


### `vedit/house/pipeline.py`
<!-- FILE: vedit/house/pipeline.py -->
`````python
"""House pipeline — "Clips của Thiên" style, 9:16 talking-head highlights.

One work folder per video (default E:/vedit-work/<name>), driven by <work>/project.json.

  python pipeline.py new  SRC.mp4 NAME        # make work folder + project.json template
  python pipeline.py fetch URL NAME           # download a link (yt-dlp, <=1080p) then same as new
  python pipeline.py analyze WORK             # whisper (vi, large-v3-turbo) -> WORK/src.edit/transcript.main.txt  (READ IT)
  python pipeline.py plan    WORK             # fix words, split ranges into ~3 s clips, find face -> clips.json
  python pipeline.py build   WORK             # clips.json + project.json -> edl.json + gfx_spec.json
  python pipeline.py assets  WORK             # graphics PNGs, sfx, lo-fi music bed
  python pipeline.py render  WORK [--draft|--hq]  # final mp4 + srt (--draft: fast encode for QA loops,
                                                #  --hq: near-lossless intermediate before polish.py)
  python pipeline.py all     WORK             # plan -> build -> assets -> render
  python pipeline.py check   WORK  T1 T2 ...  # contact sheet of the output at given seconds (Read it)
  python pipeline.py qa      WORK             # layout QA on real output frames: text-vs-text, text-vs-face (qa.py)
  python pipeline.py done    WORK             # LAST STEP, always: final video exists + QA PASS -> delete WORK
                                                #  (user rule 2026-12-01; run after the visual check)

Layout guard (layout.py) runs inside build: rules R1-R7 -> WORK/layout_report.txt. Sounds: sfxlib.py (29, synthesized).

Full how-to: house/PLAYBOOK.md. Style rules: styles/thien-talking-head-vn.md.
"""
import json
import os
import subprocess
import sys
from pathlib import Path

sys.stdout.reconfigure(encoding="utf-8")
HOUSE = Path(__file__).resolve().parent
SKILL = HOUSE.parent
VEDIT = [sys.executable, str(SKILL / "scripts/vedit.py")]
os.environ.setdefault("VEDIT_MODELS", "E:/vedit-models")  # C: is nearly full — keep models on E:
WORK_ROOT = Path(os.environ.get("VEDIT_WORK", "E:/vedit-work"))
OUT_DIR = os.environ.get("VEDIT_OUT", "E:/AI Builder/Claude Edit Video")  # finished videos go here

YEL, BLUE = "#FFD400", "#2E9BFF"
MAX_PAUSE = 0.25  # longest pause kept inside a clip (s); project style.max_pause overrides
# hesitation sounds Whisper writes for Vietnamese speakers (always cut) / only when standing alone between pauses
FILLERS_VI = {"ờ", "ơ", "ừ", "ừm", "ờm", "ơm", "ậm", "ầm", "ừa", "hừm", "hmm", "hm", "um", "umm", "uh", "uhm", "erm",
              "ah", "eh", "ê", "ớ", "ờờ", "ừmm", "à à"}
FILLERS_SOFT_VI = {"à", "thì", "kiểu"}  # cut only when said alone between two pauses (> 0.15 s each side)


def norm(text):
    return "".join(ch for ch in text.lower().strip() if ch.isalnum() or ch == " ").strip()
CW = (1080 * 9 / 16) / 1920  # 9:16 crop width as a fraction of a 16:9 source width


def load(wd):
    p = Path(wd) / "project.json"
    return json.loads(p.read_text(encoding="utf-8"))


def run(cmd, **kw):
    print("$", " ".join(map(str, cmd)))
    subprocess.run([str(c) for c in cmd], check=True, **kw)


# ---------------------------------------------------------------- fetch (link -> local mp4), learned from AutoClip
def cmd_fetch(url, name):
    """Download a YouTube / TikTok / Facebook / Bilibili link (yt-dlp) to WORK/src.mp4 (<=1080p) and make the project."""
    wd = WORK_ROOT / name
    wd.mkdir(parents=True, exist_ok=True)
    out = wd / "src.mp4"
    if not out.exists():
        run([sys.executable, "-m", "yt_dlp", "--js-runtimes", "node", "-f", "bv*[height<=1080][ext=mp4]+ba[ext=m4a]/b[height<=1080]/b",
             "--merge-output-format", "mp4", "--no-playlist", "-o", str(out), url])
    (wd / "source_url.txt").write_text(url, encoding="utf-8")  # keep the link for credits in the publish kit
    return cmd_new(out, name)


# ---------------------------------------------------------------- new
def cmd_new(src, name):
    wd = WORK_ROOT / name
    wd.mkdir(parents=True, exist_ok=True)
    tpl = json.loads((HOUSE / "project.template.json").read_text(encoding="utf-8"))
    tpl["src"] = str(Path(src).resolve()).replace("\\", "/")
    tpl["out"] = f"{OUT_DIR}/{name}_9x16.mp4"
    p = wd / "project.json"
    if p.exists():
        print("exists, not overwritten:", p)
    else:
        p.write_text(json.dumps(tpl, ensure_ascii=False, indent=1), encoding="utf-8")
        print("wrote", p)
    return wd


# ---------------------------------------------------------------- analyze
def cmd_analyze(wd):
    pj = load(wd)
    run(VEDIT + ["analyze", pj["src"], "--names", "main", "--language", pj.get("language", "vi"),
                 "--model", pj.get("model", "large-v3-turbo"), "--out", Path(wd) / "src.edit"])
    print("\nNow READ", Path(wd) / "src.edit/transcript.main.txt", "and the frames/overview_*.jpg sheets.")


# ---------------------------------------------------------------- plan
def cmd_plan(wd):
    import cv2
    import numpy as np
    sys.path.insert(0, str(HOUSE))
    import layout

    wd = Path(wd)
    pj = load(wd)
    tj = wd / "src.edit/transcript.main.json"
    t = json.loads(tj.read_text(encoding="utf-8"))
    ws = t["words"]
    for i, v in pj.get("fix", {}).items():  # word-index -> corrected text (whisper mistakes)
        ws[int(i)]["text"] = v
    tj.write_text(json.dumps(t, ensure_ascii=False), encoding="utf-8")

    # RULE "nhịp": drop hesitations before cutting — Vietnamese/English filler sounds ("ờ", "ừm", "à"...),
    # stutters (same word said twice in a row), empty words (fix -> "") and anything listed in project "drop".
    max_pause = float(pj.get("style", {}).get("max_pause", MAX_PAUSE))
    skip, why = set(int(i) for i in pj.get("drop", [])), {}
    for i, w in enumerate(ws):
        n = norm(w["text"])
        if not n:
            skip.add(i), why.setdefault(i, "empty")
        elif n in FILLERS_VI or w.get("filler") == "hard":
            skip.add(i), why.setdefault(i, "filler")
        elif n in FILLERS_SOFT_VI and (i == 0 or ws[i]["start"] - ws[i - 1]["end"] > 0.15) and \
                (i + 1 >= len(ws) or ws[i + 1]["start"] - ws[i]["end"] > 0.15):
            skip.add(i), why.setdefault(i, "filler (standing alone)")
        elif i + 1 < len(ws) and n == norm(ws[i + 1]["text"]) and len(n) <= 6 and \
                ws[i + 1]["start"] - w["end"] < 0.6:
            skip.add(i), why.setdefault(i, "stutter")
    for i in sorted(skip):
        if i in why and any(a <= i <= b for a, b in pj["ranges"]):
            print(f"  drop #{i} '{ws[i]['text']}' ({why[i]})")
    # words with empty text (fix -> "") still carry audio: keep them in place but never start/end a clip on them
    silent_text = {i for i in skip if why.get(i) == "empty"}
    skip -= silent_text
    (wd / "dropped.json").write_text(json.dumps(sorted(skip)), encoding="utf-8")

    # split each chosen range into short jump-cut clips: at pauses > max_pause (default 0.25 s), around dropped
    # words, at punctuation once > 2.2 s, hard cap 5.5 s. Long held words (> 0.9 s) are reported.
    clips = []
    for a, b in pj["ranges"]:
        cur = None
        for i in range(a, b + 1):
            if i in skip:
                if cur is not None:
                    clips.append([cur, i - 1])
                cur = None
                continue
            if cur is None:
                cur = i
                continue
            gap = ws[i]["start"] - ws[i - 1]["end"]
            span = ws[i - 1]["end"] - ws[cur]["start"]
            punct = ws[i - 1]["text"][-1:] in ".,?!"
            if gap > max_pause or (span > 2.2 and punct) or (span > 4.2 and gap > 0.1) or span > 5.5:
                clips.append([cur, i - 1])
                cur = i
        if cur is not None:
            clips.append([cur, b])
        for i in range(a, b + 1):
            d = ws[i]["end"] - ws[i]["start"]
            if i not in skip and d > 0.9 and len(norm(ws[i]["text"])) <= 4:
                print(f"  ⚠ #{i} '{ws[i]['text']}' held {d:.1f}s (may hide an 'ờ' filler) -> consider 'drop'")

    face = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_frontalface_default.xml")
    prof = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_profileface.xml")
    W, H = 640, 360  # analysis size keeps the source aspect (vertical phone clips too)
    dims = subprocess.run(["ffprobe", "-v", "error", "-select_streams", "v:0", "-show_entries", "stream=width,height",
                           "-of", "csv=p=0", pj["src"]], capture_output=True, text=True).stdout.strip().split(",")
    if len(dims) == 2 and int(dims[1]) > int(dims[0]):
        W, H = 360, 640

    cap = cv2.VideoCapture(pj["src"])  # one decoder for all samples (was one ffmpeg process per frame: ~8 s)

    def frame(ts):
        cap.set(cv2.CAP_PROP_POS_MSEC, ts * 1000)
        ok, img = cap.read()
        if not ok:
            return None
        return cv2.resize(cv2.cvtColor(img, cv2.COLOR_BGR2GRAY), (W, H), interpolation=cv2.INTER_AREA)

    out, last = [], (0.5, 0.35)
    for k, (a, b) in enumerate(clips):
        s, e = ws[a]["start"], ws[b]["end"]
        pts = []
        for j in range(4):
            img = frame(s + (e - s) * (j + 0.5) / 4)
            if img is None:
                continue
            fs = list(face.detectMultiScale(img, 1.1, 5, minSize=(22, 22)))
            if not len(fs):
                fs = list(prof.detectMultiScale(img, 1.1, 5, minSize=(22, 22)))
                fs += [(W - x - w, y, w, h) for x, y, w, h in
                       prof.detectMultiScale(cv2.flip(img, 1), 1.1, 5, minSize=(22, 22))]
            if len(fs):
                x, y, w, h = max(fs, key=lambda f: f[2] * f[3])
                pts.append(((x + w / 2) / W, (y + h / 2) / H, x / W, y / H, (x + w) / W, (y + h) / H))
        if pts:
            med = [float(np.median([p[j] for p in pts])) for j in range(6)]
            last = (med[0], med[1])
            # face box in SOURCE fractions, widened to hair (top) and chin/neck (bottom): text must stay off it
            box = list(layout.widen_face(med[2], med[3], med[4], med[5]))  # Haar = brow..chin
        out.append({"words": [a, b], "start": s, "end": e, "cx": round(last[0], 3), "cy": round(last[1], 3),
                    "found": bool(pts), "fbox": [round(v, 3) for v in box] if pts else (out[-1]["fbox"] if out else None)})
    (wd / "clips.json").write_text(json.dumps(out, indent=1), encoding="utf-8")
    merged = merge_short(out, max_pause)
    print("final clip numbers (use these in project.json 'crop' / 'no_zoom'):")
    for k, c in enumerate(merged):
        print(f"{k:3d} #{c['words'][0]}-{c['words'][1]} {c['start']:.1f}-{c['end']:.1f}s cx={c['cx']} "
              f"{'face' if c['found'] else 'NO FACE -> check crop'}  "
              + " ".join(w["text"] for w in ws[c["words"][0]:c["words"][1] + 1]))
    print("total speech", round(sum(c["end"] - c["start"] for c in merged), 1), "s in", len(merged), "clips")


def merge_short(raw, max_pause=None):
    """Merge fragments < 1.2 s into the previous clip when the words are contiguous AND the pause between them is
    short (merging across a long pause would put the pause back)."""
    max_pause = MAX_PAUSE if max_pause is None else max_pause
    clips = []
    for c in raw:
        if clips and c["end"] - c["start"] < 1.2 and c["words"][0] == clips[-1]["words"][1] + 1                 and c["start"] - clips[-1]["end"] <= max_pause:
            clips[-1]["words"][1] = c["words"][1]
            clips[-1]["end"] = c["end"]
            clips[-1]["found"] = clips[-1]["found"] or c["found"]
        else:
            clips.append(dict(c, words=list(c["words"])))
    return clips


# ---------------------------------------------------------------- build
def cmd_build(wd):
    sys.path.insert(0, str(SKILL / "scripts"))
    sys.path.insert(0, str(HOUSE))
    from edl import Timeline
    import layout
    import sfxlib

    wd = Path(wd)
    pj = load(wd)
    st = {**json.loads((HOUSE / "project.template.json").read_text(encoding="utf-8"))["style"], **pj.get("style", {})}
    clips = merge_short(json.loads((wd / "clips.json").read_text(encoding="utf-8")), st.get("max_pause"))
    crop = {int(k): v for k, v in pj.get("crop", {}).items()}  # clip -> [cx, cy] manual framing (hands, products)
    no_zoom = set(pj.get("no_zoom", []))
    dropped = set(json.loads((wd / "dropped.json").read_text())) if (wd / "dropped.json").exists() else set()
    edl_clips, z_prev, flip = [], 1.0, 0
    for k, c in enumerate(clips):
        cx = crop[k][0] if k in crop else c["cx"]
        cx = min(max(cx, CW / 2), 1 - CW / 2)
        # punch-in alternates only on clips >= 1 s; a short piece left by a pause/filler cut keeps the framing
        if c["end"] - c["start"] >= 1.0 or k == 0:
            z = 1.0 if (flip % 2 == 0) else st["zoom"]
            flip += 1
        else:
            z = z_prev
        if k in no_zoom:
            z = 1.0
        z_prev = z
        e = {"src": "main", "words": c["words"], "crop_x": round(cx, 3), "zoom": z, "punchin": False}
        if z > 1:  # keep the face in the upper third of the zoomed window
            fy = crop[k][1] if k in crop else c["cy"] + 0.3
            e["focus"] = [round(cx, 3), round(min(max(fy, 0.435), 0.565), 3)]
        # tight handles next to a removed 'ờ/ừm' or stutter, so none of it leaks back in
        if c["words"][0] - 1 in dropped or c["words"][1] + 1 in dropped:
            e["pad"] = [0.03 if c["words"][0] - 1 in dropped else 0.06,
                        0.05 if c["words"][1] + 1 in dropped else 0.12]
        edl_clips.append(e)

    edl = {
        "sources": {"main": {"path": pj["src"], "transcript": "src.edit/transcript.main.json"}},
        "output": {"path": pj["out"], "aspect": "9:16", "width": 1080, "height": 1920, "fps": 30,
                   "crf": st["crf"], "preset": "slow"},
        "fit": "crop",
        "pad": [0.06, 0.12],
        "captions": {"enabled": True, "style": "pop", "max_words": 3, "font": "Montserrat", "color": "#FFFFFF",
                     "highlight": YEL, "uppercase": False, "position": 0.33, "hide_fillers": True, "srt": True},
        "audio": {"normalize": True, "target_lufs": -14, "voice_polish": True, "denoise": pj.get("denoise", False),
                  "music": {"path": "sfx/lofi.wav", "volume": st["music_volume"], "duck": True, "fade_in": 0.5,
                            "fade_out": 2}},
        "color": {"contrast": 1.06, "saturation": 1.12, "brightness": 0.01, **pj.get("color", {})},
        "clips": edl_clips,
        "overlays": [],
    }
    (wd / "edl.json").write_text(json.dumps(edl, ensure_ascii=False, indent=1), encoding="utf-8")
    tl = Timeline(wd / "edl.json")
    D = tl.duration
    ov, gfx, sfx_ev = edl["overlays"], {}, []
    rep = layout.Report()

    def T(w):
        return tl.anchor({"word": ["main", w]})

    def sound(name, at, vol, prio):
        sfx_ev.append({"type": "audio", "path": f"sfx/{name}.wav", "at": round(max(0, at), 3), "volume": vol,
                       "prio": prio})

    # ---- geometry for the layout guard (rules R1-R7 in layout.py / PLAYBOOK "Mandatory rules")
    sw, sh = layout.src_dims(pj["src"])
    secs = pj.get("sections", [])
    starts = [0.0 if i == 0 else T(s["from"]) for i, s in enumerate(secs)]
    cstarts = [T(c["words"][0]) for c in clips]
    cstarts = [0.0 if t is None else t for t in cstarts]
    spans = [(cstarts[k], cstarts[k + 1] if k + 1 < len(clips) else D) for k in range(len(clips))]
    layout.header_face_check(edl_clips, clips, secs, starts, spans, sw, sh, D, rep)
    faces = [layout.face_out(e, c.get("fbox"), sw, sh) for e, c in zip(edl_clips, clips)]
    cap_pos = layout.choose_caption_pos(faces, rep, st.get("caption_pos", 0.33))
    edl["captions"]["position"] = cap_pos

    def flash(w):
        t = T(w) - 0.06
        gfx["flash"] = {"kind": "flash"}
        ov.append({"type": "image", "path": "gfx/flash.png", "at": max(0, t), "duration": 0.28, "mode": "full",
                   "fade": 0.12, "opacity": 0.9})
        sound("whoosh", t - 0.15, 0.55, 3)
        sound("impact", t + 0.32, 0.3, 3)

    # section headers: top, Anton yellow; each runs until the next section starts; flash + whoosh + low hit between
    for i, s in enumerate(secs):
        t0, t1 = starts[i], (starts[i + 1] if i + 1 < len(secs) else D)
        y = 0.06
        for ln in s["title"]:
            hs = st["header_size"]
            while hs > 100 and layout.text_w(ln, hs) > 0.92:  # R3 for headers too
                hs -= 5
            ov.append({"type": "text", "text": ln, "at": t0, "duration": t1 - t0, "xy": [0.5, y], "font": "Anton",
                       "size": hs, "color": YEL, "outline": 7, "shadow": 4, "bold": False,
                       "fade": [120, 120], "layer": 3})
            y += 0.085
        if s.get("sub"):
            ov.append({"type": "text", "text": s["sub"], "at": t0, "duration": t1 - t0, "xy": [0.5, y - 0.02],
                       "font": "Montserrat", "size": 54, "color": "#FFFFFF", "outline": 4, "shadow": 2,
                       "fade": [120, 120], "layer": 3})
        if i == 0:
            sound("impact", 0.05, 0.4, 3)
        else:
            flash(s["from"])

    # pill lists first (they reserve their band): under the caption band by default, one by one, rising bubbles
    pill_boxes = []
    c0, c1 = layout.caption_band(cap_pos)
    for pl in pj.get("pills", []):
        t_end = T(pl["until"]) + 0.8
        step = pl.get("step", 0.06)
        n = len(pl["items"])
        # R6: under the captions inside the safe zone; as many rows as fit (at least 1). More items than rows ->
        # rolling list: the newest pill takes the slot of the oldest, which leaves.
        y0 = pl.get("y0", round(c1 + 0.04, 3))
        rows = max(1, min(n, int((layout.SAFE_BOTTOM - 0.028 - y0) / step + 1e-6) + 1))
        if rows < n:
            rep.add(f"R6 pills: room for only {rows} rows below the captions -> rolling ({n} items)")
        times = [T(w) for w, _, _ in pl["items"]]
        pill_boxes.append((times[0], t_end, y0 - 0.035, y0 + step * (rows - 1) + 0.035))
        names = []
        for k, (w, text, icon) in enumerate(pl["items"]):
            names.append(f"pill_{len(gfx)}")
            gfx[names[-1]] = {"kind": "pill", "text": text, "icon": icon, "w": 620}
            sound(f"bubble{min(k + 1, 3)}", times[k], 0.45, 1)
        # one overlay per (pill, interval): reading order is kept — when a new item arrives and the list is full,
        # the oldest leaves and the rest move up one row (only a NEW pill pops in)
        bounds = times + [t_end]
        for j in range(n):
            first = max(0, j - rows + 1)
            for k in range(first, j + 1):
                a0, a1 = round(bounds[j], 3), round(bounds[j + 1], 3)
                ov.append({"type": "image", "path": f"gfx/{names[k]}.png", "at": a0, "duration": round(a1 - a0, 3),
                           "mode": "pip", "xy": [0.5, round(y0 + (k - first) * step, 4)], "scale": st["pill_scale"],
                           "pop": k == j, "fade": 0.0})  # no fade: segments join seamlessly

    # keyword pop-ups placed by the layout guard: small white line above, big yellow/blue word, emoji beside it
    for kw in layout.place_keywords(pj.get("keywords", []), T, spans, faces, secs, starts, D, cap_pos,
                                    pill_boxes, rep, st["keyword_size"]):
        t, dur, y, size = kw["t"], kw["dur"], kw["y"], kw["size"]
        color = BLUE if kw.get("color") == "blue" else (kw.get("color") or YEL)
        if color == "yellow":
            color = YEL
        if kw.get("small"):
            ov.append({"type": "text", "text": kw["small"], "at": t, "duration": dur,
                       "xy": [kw["x_text"], layout.small_y(y, size)],
                       "font": "Anton", "size": layout.SMALL_SIZE, "color": "#FFFFFF", "outline": 5, "shadow": 3, "bold": False,
                       "pop": True, "fade": [0, 150], "layer": 4})
        ov.append({"type": "text", "text": kw["big"], "at": t, "duration": dur, "xy": [kw["x_text"], y],
                   "font": "Anton", "size": size, "color": color, "outline": 8, "shadow": 4, "bold": False,
                   "pop": True, "fade": [0, 150], "layer": 4})
        if kw.get("icon"):
            name = f"ico_{len(gfx)}"
            gfx[name] = {"kind": "emoji", "ch": kw["icon"], "size": 200, "tilt": 8}
            ov.append({"type": "image", "path": f"gfx/{name}.png", "at": t + 0.1, "duration": dur - 0.1,
                       "mode": "pip", "xy": [kw["x_icon"], kw["y_icon"]], "scale": layout.EMOJI_W, "pop": True,
                       "fade": 0.12})
        s_name = kw.get("sfx", sfxlib.auto_sfx(kw["big"], kw.get("small", ""), kw.get("icon", "")))
        if not s_name or s_name.startswith("amb_") or s_name not in sfxlib.SOUNDS:
            sound("pop", t, 0.35, 1)  # plain pop only when there is no sound that illustrates the word
        if s_name and s_name in sfxlib.SOUNDS:
            if s_name.startswith("amb_"):
                sfx_ev.append({"type": "audio", "path": f"sfx/{s_name}.wav", "at": round(t, 3), "volume": 0.18,
                               "duration": round(max(dur, 2.5), 2), "prio": 0})
            else:
                sound(s_name, t + 0.04, kw.get("sfx_volume", 0.5), 2)

    # ambience beds the editor asks for: {"from": word, "to": word, "type": "rain|wind|birds|ocean|clock|heart"}
    for am in pj.get("ambience", []):
        t0, t1 = T(am["from"]), T(am["to"])
        if t0 is None or t1 is None:
            continue
        sfx_ev.append({"type": "audio", "path": f"sfx/amb_{am['type']}.wav", "at": round(t0, 3),
                       "duration": round(min(t1 - t0, 12.0), 2), "volume": am.get("volume", 0.15), "prio": 0})

    # full-screen infographic cards for numbers/comparisons: {"w", "dur", "title", "rows":[{label,value,frac,color}]}
    for cd in pj.get("cards", []):
        name = f"card_{len(gfx)}"
        gfx[name] = {"kind": "card", "title": cd["title"], "rows": cd["rows"]}
        t = T(cd["w"])
        ov.append({"type": "image", "path": f"gfx/{name}.png", "at": t, "duration": cd.get("dur", 3.0),
                   "mode": "full", "fade": 0.2})
        sound("ding", t, 0.5, 2)

    beds = [e for e in sfx_ev if e["prio"] == 0]
    for e in beds + layout.thin_sfx([e for e in sfx_ev if e["prio"] > 0], rep):
        e = dict(e)
        e.pop("prio")
        ov.append(e)
    (wd / "layout_report.txt").write_text("\n".join(rep) or "(no conflicts)", encoding="utf-8")
    print(f"layout: {len(rep)} adjustments -> {wd / 'layout_report.txt'}")
    (wd / "gfx_spec.json").write_text(json.dumps(gfx, ensure_ascii=False, indent=1), encoding="utf-8")
    (wd / "edl.json").write_text(json.dumps(edl, ensure_ascii=False, indent=1), encoding="utf-8")
    print(f"{len(edl_clips)} clips, duration {D:.1f}s, {len(ov)} overlays, {len(gfx)} graphics")
    lo, hi = pj.get("target_len", [60, 120])
    if not lo <= D <= hi:
        print(f"WARNING: duration {D:.0f}s is outside {lo}-{hi}s — adjust 'ranges' (or set target_len).")
    return D


# ---------------------------------------------------------------- assets / render / check
def cmd_assets(wd):
    wd = Path(wd)
    run([sys.executable, HOUSE / "gfx.py", wd / "gfx_spec.json", wd / "gfx"])
    run([sys.executable, HOUSE / "sfxlib.py", wd / "sfx"])  # 29 synthesized sounds + ambience beds
    edl = json.loads((wd / "edl.json").read_text(encoding="utf-8"))
    secs = 150  # music bed longer than any 1-2 min edit
    if not (wd / "sfx/lofi.wav").exists():
        run([sys.executable, HOUSE / "lofi.py", wd / "sfx/lofi.wav", secs])
    assert edl["clips"]


def cmd_render(wd, mode="final"):
    """final: preset from project (slow, smallest file). draft: x264 veryfast, ~2.3x faster encode, for QA loops
    (measured 2026-11-29: SSIM 0.9892 vs 0.9903, file not bigger). hq: veryfast CRF 14, an intermediate for
    polish.py, which re-encodes anyway (avoids a second lossy generation and ~35 s)."""
    wd = Path(wd)
    edl_name = "edl.json"
    if mode != "final":
        edl = json.loads((wd / "edl.json").read_text(encoding="utf-8"))
        edl["output"]["preset"] = "veryfast"
        if mode == "hq":
            edl["output"]["crf"] = 14
        edl_name = f"edl.{mode}.json"
        (wd / edl_name).write_text(json.dumps(edl, ensure_ascii=False, indent=1), encoding="utf-8")
    run(VEDIT + ["render", edl_name], cwd=wd)
    out = load(wd)["out"]
    r = subprocess.run(["ffprobe", "-v", "error", "-show_entries", "format=duration,size", "-of", "csv=p=0", out],
                       capture_output=True, text=True).stdout.strip()
    print("output:", out, r)


def cmd_check(wd, times):
    wd = Path(wd)
    run(VEDIT + ["frames", load(wd)["out"], "--at", *times, "--out", wd / "check"])
    print("Read the sheet(s) in", wd / "check")


def cmd_qa(wd):
    """Layout QA on the rendered video (qa.py): text-vs-text and text-vs-face on real frames."""
    r = subprocess.run([sys.executable, HOUSE / "qa.py", wd])
    if r.returncode:
        print("QA FAIL -> fix project.json (y / dur / drop a keyword), then build + assets + render again. Details:", Path(wd) / "qa_report.txt")


def cmd_done(wd):
    """User rule (2026-12-01): once the final video exists, delete the whole work folder.
    Safety: only folders inside WORK_ROOT; the output must exist outside the folder, be non-empty,
    and the last QA must have passed. Source files outside the folder are never touched."""
    import shutil
    wd = Path(wd).resolve()
    root = WORK_ROOT.resolve()
    if wd == root or root not in wd.parents:
        sys.exit(f"done: {wd} is not inside {root} -> not deleted")
    out = Path(load(wd)["out"]).resolve()
    if wd in out.parents:
        sys.exit(f"done: the final video {out} is inside the work folder -> not deleted")
    if not out.exists() or out.stat().st_size < 100_000:
        sys.exit(f"done: no final video at {out} -> not deleted")
    rep = wd / "qa_report.txt"
    if not rep.exists() or not rep.read_text(encoding="utf-8").startswith("QA PASS"):
        sys.exit("done: QA has not passed -> not deleted (run pipeline.py qa first)")
    size = sum(f.stat().st_size for f in wd.rglob("*") if f.is_file())
    shutil.rmtree(wd)
    print(f"done: deleted {wd} ({size / 1e6:.0f} MB). Final video kept at {out}")


def main():
    a = sys.argv[1:]
    if not a or a[0] in ("-h", "--help"):
        print(__doc__)
        return
    c = a[0]
    if c == "new":
        cmd_new(a[1], a[2])
        return
    if c == "fetch":
        cmd_fetch(a[1], a[2])
        return
    wd = Path(a[1]) if Path(a[1]).is_absolute() or Path(a[1]).exists() else WORK_ROOT / a[1]
    if c == "check":
        cmd_check(wd, a[2:])
    elif c == "all":
        cmd_plan(wd), cmd_build(wd), cmd_assets(wd), cmd_render(wd), cmd_qa(wd)
    elif c == "render":
        cmd_render(wd, "draft" if "--draft" in a else ("hq" if "--hq" in a else "final"))
    else:
        {"done": cmd_done, "analyze": cmd_analyze, "plan": cmd_plan, "build": cmd_build, "assets": cmd_assets, "qa": cmd_qa}[c](wd)


if __name__ == "__main__":
    main()
`````


### `vedit/house/polish.py`
<!-- FILE: vedit/house/polish.py -->
`````python
"""Motion polish for a FINISHED vertical video (text already burned in) — no CapCut needed.

  python polish.py IN.mp4 OUT.mp4 [--cuts 2.1,23.2,...] [--hits 5.1,9.8,...] [--no-bar] [--dry]

Adds, all in one ffmpeg pass (audio copied untouched, length unchanged):
  * whip transitions at section changes: slide left/right + directional motion blur (~0.3 s)
  * slow push-in inside every section (1.00 -> 1.06), so the picture is never static
  * short decaying camera shake when a big keyword pops in
  * thin yellow progress bar along the top edge
Section changes are auto-detected from the house-style white flashes, keyword pops from the big yellow/blue
text appearing in the centre band; override either with --cuts / --hits (seconds).
"""
import argparse
import json
import subprocess
import sys

import numpy as np

sys.stdout.reconfigure(encoding="utf-8")
YEL = "0xFFD400"


def probe(path):
    r = subprocess.run(["ffprobe", "-v", "error", "-select_streams", "v:0", "-show_entries",
                        "stream=width,height,r_frame_rate:format=duration", "-of", "json", path],
                       capture_output=True, text=True)
    j = json.loads(r.stdout)
    s = j["streams"][0]
    n, d = s["r_frame_rate"].split("/")
    return s["width"], s["height"], float(n) / float(d), float(j["format"]["duration"])


def frames(path, vf, w, h, fps):
    """Decode small RGB frames through a filter -> array (N, h, w, 3)."""
    raw = subprocess.run(["ffmpeg", "-v", "error", "-i", path, "-vf", f"{vf},fps={fps},scale={w}:{h}",
                          "-f", "rawvideo", "-pix_fmt", "rgb24", "-"], capture_output=True).stdout
    return np.frombuffer(raw, np.uint8).reshape(-1, h, w, 3)


def detect(path, fps):
    f = frames(path, "null", 36, 64, fps).astype(np.int16)
    t = np.arange(len(f)) / fps
    # white flashes: whole frame very bright
    bright = f.mean(axis=(1, 2, 3))
    cuts, last = [], -9
    for i in np.where(bright > 190)[0]:
        if t[i] - last > 1.0 and t[i] > 0.5:
            cuts.append(round(float(t[i]), 3))
        last = t[i]
    # keyword pops: big yellow / blue text in the centre band (y 46-58 %), captions sit lower
    band = frames(path, "crop=iw:ih*0.12:0:ih*0.46", 90, 24, fps).astype(np.int16)
    R, G, B = band[..., 0], band[..., 1], band[..., 2]
    yel = (R > 200) & (G > 165) & (B < 90)
    blu = (R < 100) & (G > 110) & (G < 200) & (B > 210)
    frac = (yel | blu).mean(axis=(1, 2))
    hits, on, off_since = [], False, 0
    for i, v in enumerate(frac):
        if not on and v > 0.035 and i - off_since > 0.3 * fps:
            hits.append(round(i / fps, 3))
            on = True
        elif on and v < 0.01:
            on, off_since = False, i
    hits = [h for h in hits if all(abs(h - c) > 0.4 for c in cuts)]
    return cuts, hits


def build(path, out, cuts, hits, bar=True, crf=21):
    W, H, F, D = probe(path)
    WHIP, PUSH, AMP = 0.15, 0.06, 12  # half-length of a whip (s), push-in amount, shake amplitude (px)
    bounds = [0.0] + cuts + [D]
    fc = []
    for i in range(len(bounds) - 1):
        a, b = bounds[i], bounds[i + 1]
        d = b - a
        zw = f"trunc({W}*(1+{PUSH}*t/{d:.3f})/2)*2"
        zh = f"trunc({H}*(1+{PUSH}*t/{d:.3f})/2)*2"
        ch = (f"[0:v]trim=start={a:.4f}:end={b:.4f},setpts=PTS-STARTPTS,"
              f"scale=w='{zw}':h='{zh}':eval=frame:flags=bicubic,crop={W}:{H},setsar=1")
        if i > 0:
            ch += f",tpad=start_mode=clone:start_duration={WHIP}"
        if i < len(bounds) - 2:
            ch += f",tpad=stop_mode=clone:stop_duration={WHIP}"
        fc.append(ch + f",fps={F:g},settb=1/{round(F)},setpts=PTS-STARTPTS[p{i}]")
    cur = "p0"
    for i, c in enumerate(cuts):
        name = "slideleft" if i % 2 == 0 else "slideright"
        fc.append(f"[{cur}][p{i + 1}]xfade=transition={name}:duration={2 * WHIP}:offset={c - WHIP:.4f}[x{i}]")
        cur = f"x{i}"
    on = "+".join(f"between(t,{c - WHIP:.3f},{c + WHIP:.3f})" for c in cuts) or "0"
    fc.append(f"[{cur}]dblur=angle=0:radius={round(W * 0.035)}:enable='{on}'[wh]")
    # shake: decaying wobble for 0.3 s after each keyword pop
    sx = "+".join(f"if(between(t,{h:.3f},{h + 0.3:.3f}),exp(-(t-{h:.3f})*10)*sin((t-{h:.3f})*75),0)"
                  for h in hits) or "0"
    sy = sx.replace("sin(", "cos(")
    mx, my = round(W * 0.015), round(H * 0.015)
    fc.append(f"[wh]scale={W + 2 * mx}:{H + 2 * my},crop={W}:{H}:x='{mx}+{AMP}*({sx})':y='{my}+{AMP}*({sy})'[sh]")
    if bar:
        fc.append(f"[sh]drawbox=x=0:y=0:w=iw:h=10:color=black@0.35:t=fill[bg]")
        fc.append(f"color=c={YEL}:s={W}x10:r={F:g}:d={D:.3f}[bar]")
        fc.append(f"[bg][bar]overlay=x='-w+W*t/{D:.3f}':y=0:shortest=1[v]")
    else:
        fc.append("[sh]null[v]")
    graph = ";".join(fc)
    cmd = ["ffmpeg", "-y", "-v", "error", "-stats", "-i", path, "-filter_complex", graph, "-map", "[v]", "-map", "0:a?",
           "-c:v", "libx264", "-crf", str(crf), "-preset", "slow", "-pix_fmt", "yuv420p", "-c:a", "copy",
           "-movflags", "+faststart", out]
    return cmd


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("inp")
    ap.add_argument("out")
    ap.add_argument("--cuts")
    ap.add_argument("--hits")
    ap.add_argument("--no-bar", action="store_true")
    ap.add_argument("--crf", type=int, default=21)
    ap.add_argument("--dry", action="store_true")
    a = ap.parse_args()
    cuts, hits = detect(a.inp, 30) if not (a.cuts and a.hits) else ([], [])
    if a.cuts:
        cuts = [float(x) for x in a.cuts.split(",")]
    if a.hits:
        hits = [float(x) for x in a.hits.split(",")]
    print("section cuts:", cuts)
    print(f"keyword hits ({len(hits)}):", hits)
    cmd = build(a.inp, a.out, cuts, hits, not a.no_bar, a.crf)
    if a.dry:
        return
    subprocess.run(cmd, check=True)
    print("wrote", a.out)


if __name__ == "__main__":
    main()
`````


### `vedit/house/gfx.py`
<!-- FILE: vedit/house/gfx.py -->
`````python
"""Graphics for the "Clips của Thiên" house style: emoji icons, chips, pills, flash, infographic cards.

python gfx.py spec.json [OUT_DIR]  -> writes every PNG listed in spec.json into OUT_DIR (default: next to spec, gfx/)
"""
import json
import os
import sys
from pathlib import Path

from PIL import Image, ImageDraw, ImageFilter, ImageFont

FONTS = Path(__file__).resolve().parents[1] / "fonts"  # vedit/fonts
ANTON = str(FONTS / "Anton-Regular.ttf")
MONT = str(FONTS / "Montserrat-ExtraBold.ttf")
EMOJI = os.environ.get("VEDIT_EMOJI_FONT", "C:/Windows/Fonts/seguiemj.ttf")  # Mac: /System/Library/Fonts/Apple Color Emoji.ttc (size 160), Linux: NotoColorEmoji.ttf
YEL, BLUE, NAVY, WHITE = (255, 212, 0), (30, 144, 255), (16, 22, 38), (255, 255, 255)


def shadowed(im, r=10, off=(0, 8), alpha=150):
    """Soft drop shadow under an RGBA image (padding added)."""
    pad = r * 3
    W, H = im.width + 2 * pad, im.height + 2 * pad
    sh = Image.new("RGBA", (W, H), (0, 0, 0, 0))
    a = im.split()[3].point(lambda v: v * alpha // 255)
    sh.paste((0, 0, 0, 255), (pad + off[0], pad + off[1]), a)
    sh = sh.filter(ImageFilter.GaussianBlur(r))
    sh.alpha_composite(im, (pad, pad))
    return sh


def emoji(ch, size=220, tilt=0):
    f = ImageFont.truetype(EMOJI, 109)
    im = Image.new("RGBA", (180, 160), (0, 0, 0, 0))
    ImageDraw.Draw(im).text((10, 10), ch, font=f, embedded_color=True)
    im = im.crop(im.getbbox())
    s = size / max(im.size)
    im = im.resize((round(im.width * s), round(im.height * s)), Image.LANCZOS)
    if tilt:
        im = im.rotate(tilt, expand=True, resample=Image.BICUBIC)
    return shadowed(im)


def chip(label, text, icon=None, w=430, h=120):
    """Rounded navy card, yellow border, small 'SKILL' tag on top-left."""
    im = Image.new("RGBA", (w + 20, h + 40), (0, 0, 0, 0))
    d = ImageDraw.Draw(im)
    d.rounded_rectangle((10, 30, 10 + w, 30 + h), 22, fill=NAVY, outline=YEL, width=6)
    ft = ImageFont.truetype(MONT, 26)
    tw = d.textlength(label, font=ft)
    d.rounded_rectangle((26, 12, 26 + tw + 24, 52), 10, fill=YEL)
    d.text((38, 15), label, font=ft, fill=NAVY)
    fm = ImageFont.truetype(MONT, 46)
    d.text((36, 30 + h // 2), text, font=fm, fill=WHITE, anchor="lm")
    if icon:
        e = emoji(icon, 70)
        im.alpha_composite(e, (w - e.width + 20, 30 + (h - e.height) // 2))
    return shadowed(im, 8, (0, 6))


def pill(text, icon=None, w=640):
    im = Image.new("RGBA", (w, 96), (0, 0, 0, 0))
    d = ImageDraw.Draw(im)
    d.rounded_rectangle((4, 4, w - 4, 92), 26, fill=(16, 22, 38, 235), outline=YEL, width=5)
    x = 30
    if icon:
        e = emoji(icon, 56)
        im.alpha_composite(e, (x - 18, 48 - e.height // 2))
        x += 70
    d.text((x, 48), text, font=ImageFont.truetype(MONT, 42), fill=WHITE, anchor="lm")
    return shadowed(im, 8, (0, 6))


def flash(W=1080, H=1920):
    return Image.new("RGBA", (W, H), (255, 255, 255, 255))


def card(title, rows, W=1080, H=1920, header=None):
    """Full-screen dark infographic. rows: [{"label", "value", "frac", "color"}] drawn as bars."""
    im = Image.new("RGBA", (W, H), (13, 17, 23, 255))
    d = ImageDraw.Draw(im)
    for x in range(0, W, 60):
        d.line((x, 0, x, H), fill=(26, 32, 42), width=1)
    for y in range(0, H, 60):
        d.line((0, y, W, y), fill=(26, 32, 42), width=1)
    y = 300
    fa = ImageFont.truetype(ANTON, 120)
    d.text((W // 2, y), title, font=fa, fill=YEL, anchor="mm", stroke_width=6, stroke_fill=(0, 0, 0))
    y += 170
    fl, fv = ImageFont.truetype(ANTON, 64), ImageFont.truetype(ANTON, 58)
    cols = {"gray": (110, 118, 140), "yellow": YEL, "green": (80, 230, 120), "blue": BLUE, "red": (240, 70, 70)}
    for r in rows:
        d.text((90, y), r["label"], font=fl, fill=WHITE)
        y += 95
        bw = round((W - 180) * r.get("frac", 1))
        d.rounded_rectangle((90, y, 90 + bw, y + 90), 18, fill=cols.get(r.get("color", "yellow"), YEL))
        if r.get("value"):
            inside = r.get("inside", bw > 500)
            tx = 120 if inside else 90 + bw + 30
            d.text((tx, y + 45), r["value"], font=fv, fill=(13, 17, 23) if inside else WHITE, anchor="lm")
        y += 150
    return im


def main():
    spec_path = Path(sys.argv[1])
    spec = json.loads(spec_path.read_text(encoding="utf-8"))
    OUT = Path(sys.argv[2]) if len(sys.argv) > 2 else spec_path.parent / "gfx"
    OUT.mkdir(parents=True, exist_ok=True)
    for name, s in spec.items():
        kind = s.pop("kind")
        im = {"emoji": emoji, "chip": chip, "pill": pill, "flash": flash, "card": card}[kind](**s)
        im.save(OUT / f"{name}.png")
        print(name, im.size)


if __name__ == "__main__":
    main()
`````


### `vedit/house/lofi.py`
<!-- FILE: vedit/house/lofi.py -->
`````python
"""Royalty-free soft lo-fi bed, synthesized: Fmaj7-Em7-Dm7-Cmaj7 electric-piano chords, soft kick, hats, vinyl hiss.
python lofi.py out.wav [seconds]"""
import sys
import wave

import numpy as np

SR = 44100
BPM = 82
beat = 60 / BPM
dur = float(sys.argv[2]) if len(sys.argv) > 2 else 150
n = int(SR * dur)
rng = np.random.default_rng(7)
mix = np.zeros(n)


def note(f, length, vol):
    t = np.arange(int(SR * length)) / SR
    env = np.exp(-t * 1.6) * (1 - np.exp(-t * 60))
    tone = np.sin(2 * np.pi * f * t) + 0.35 * np.sin(2 * np.pi * 2 * f * t) * np.exp(-t * 4) \
        + 0.12 * np.sin(2 * np.pi * 3 * f * t) * np.exp(-t * 6)
    trem = 1 + 0.08 * np.sin(2 * np.pi * 4.5 * t)
    return tone * env * trem * vol


def add(sig, at):
    i = int(at * SR)
    if i >= n:
        return
    j = min(n, i + len(sig))
    mix[i:j] += sig[: j - i]


mid = lambda m: 440 * 2 ** ((m - 69) / 12)
chords = [[53, 57, 60, 64], [52, 55, 59, 62], [50, 53, 57, 60], [48, 52, 55, 59]]
bar = beat * 4
t = 0.0
k = 0
while t < dur:
    ch = chords[k % 4]
    for hit in (0, 2.5):
        for i, m in enumerate(ch):
            add(note(mid(m), bar, 0.09), t + hit * beat + i * 0.012)
    add(note(mid(ch[0] - 12), bar, 0.16), t)
    for b in range(4):
        bt = t + b * beat
        if b in (0, 2):
            tt = np.arange(int(SR * 0.35)) / SR
            add(np.sin(2 * np.pi * (50 + 60 * np.exp(-tt * 30)) * tt) * np.exp(-tt * 9) * 0.45, bt)
        if b in (1, 3):
            tt = np.arange(int(SR * 0.2)) / SR
            add(rng.normal(0, 1, len(tt)) * np.exp(-tt * 25) * 0.08, bt)
        for h in (0, 0.5):
            tt = np.arange(int(SR * 0.05)) / SR
            hh = np.diff(rng.normal(0, 1, len(tt) + 1)) * np.exp(-tt * 90) * 0.03
            add(hh, bt + h * beat + (0.03 if h else 0))
    t += bar
    k += 1

mix += rng.normal(0, 0.004, n)
# gentle low-pass (one-pole) for the lo-fi warmth
y = np.empty_like(mix)
a = 0.25
acc = 0.0
for i in range(0, n, SR):
    seg = mix[i:i + SR]
    out = np.empty_like(seg)
    for j, v in enumerate(seg):
        acc += a * (v - acc)
        out[j] = acc
    y[i:i + SR] = out
y = y / np.max(np.abs(y)) * 0.6
st = np.stack([y, np.roll(y, 220)], 1)
with wave.open(sys.argv[1], "wb") as w:
    w.setnchannels(2)
    w.setsampwidth(2)
    w.setframerate(SR)
    w.writeframes((st * 32767).astype(np.int16).tobytes())
print("ok", dur)
`````


### `vedit/house/layout.py`
<!-- FILE: vedit/house/layout.py -->
`````python
"""Layout guard for the house pipeline: no text on top of other text, no text on the speaker's face, no SFX pile-ups.

Used by pipeline.py build. Every decision is written to WORK/layout_report.txt so you can see what moved/was dropped.
All positions are fractions of the 1080x1920 frame; text xy = centre of the text.

RULES (also in PLAYBOOK "Mandatory rules" — keep both in sync):
  R1  One keyword on screen at a time. A keyword that would still be showing when the next starts is shortened to end
      0.12 s before it; if that leaves < 1.0 s, the LATER keyword is dropped (report says which).
  R2  A keyword never shares a band with: the header block, the caption band, a pill stack that is on screen,
      or the speaker's face box (hair -> chin, from plan's face detection, mapped through crop + zoom).
      It tries its own "y", then just below the captions, just above them, under the header, 0.785, 0.53,
      0.86; none free -> dropped.
  R8  Platform safe zone: nothing below 84 % of the height or right of 90 % (TikTok/Reels UI).
  R3  Text must fit: the big word + emoji must fit 80% of the width (centred -> ends before x 0.90) (measured with the real Anton font);
      size shrinks down to 140 px, then it is dropped. The emoji is placed from the measured width (never on letters).
  R4  Captions: one band for the whole video, chosen from 0.33 / 0.24 / 0.40 (distance from bottom) so it hits the
      fewest face boxes. Keywords then avoid it (R2).
  R5  Header vs face: if a zoomed clip pushes the face into the header block, that clip is not zoomed.
  R6  Pills are never shown together with a keyword in the same band; they are placed under the caption band.
  R7  SFX: at most one effect per 0.30 s; priority section(3) > semantic keyword sound(2) > pop/bubble(1).
"""
import subprocess
from pathlib import Path

from PIL import ImageFont

W, H = 1080, 1920
FONTS = Path(__file__).resolve().parents[1] / "fonts"
ANTON = str(FONTS / "Anton-Regular.ttf")
EMOJI_W = 0.17  # emoji pip scale (fraction of width) as passed to the renderer (PNG incl. shadow padding)
EMOJI_VIS = 0.135  # visible emoji width/height (fraction of width) at that scale
CAPTION_PX = round(W * 0.085)  # captions.py size for vertical pop style
# libass geometry, calibrated by rendering Anton through vedit's ass filter (house/calib, 2026-11-29):
# width = PIL width at 0.60 x fs; with \an5 the glyphs incl. Vietnamese marks (Ấ, Ộ, Ệ, Ủ) span -0.37 fs .. +0.43 fs
# around the \pos point -> centre +0.03 fs, half-height 0.40 fs (outline included).
ASS_EM, GLYPH_DY, GLYPH_HALF = 0.60, 0.03, 0.41
CAPTION_CHIN_TOL = 0.02  # thin caption line may touch the bottom 2 % of the chin box (keywords may not)
_fonts = {}


def src_dims(path):
    out = subprocess.run(["ffprobe", "-v", "error", "-select_streams", "v:0", "-show_entries", "stream=width,height",
                          "-of", "csv=p=0", str(path)], capture_output=True, text=True).stdout.strip().split(",")
    return int(out[0]), int(out[1])


def text_w(text, size, font=ANTON):
    """Rendered width (libass \\fs = size) of text as a fraction of the frame width, outline included."""
    px = max(8, round(size * ASS_EM))
    key = (font, px)
    if key not in _fonts:
        _fonts[key] = ImageFont.truetype(font, px)
    return (_fonts[key].getlength(text) + 16) / W


def glyph_band(y, size):
    """Visible vertical extent (top, bottom) of a text overlay drawn at xy y with \\fs = size."""
    c = y + GLYPH_DY * size / H
    return c - GLYPH_HALF * size / H, c + GLYPH_HALF * size / H


def face_out(e, fbox, sw, sh):
    """Face box (source fractions) -> output-frame fractions, using the same crop/zoom maths as render.py."""
    if not fbox:
        return None
    r = W / H
    cw, ch = (sh * r, sh) if sw / sh > r else (sw, sw / r)
    cx_c, cy_c = e.get("crop_x", 0.5), e.get("crop_y", 0.5)
    z = e.get("zoom", 1.0)
    if isinstance(z, (int, float)) and z > 1:
        fx, fy = e.get("focus", [cx_c, cy_c])
        cw, ch, cx_c, cy_c = cw / z, ch / z, fx, fy
    cx = min(max(0, cx_c * sw - cw / 2), sw - cw)
    cy = min(max(0, cy_c * sh - ch / 2), sh - ch)
    x0, y0, x1, y1 = fbox
    b = [(x0 * sw - cx) / cw, (y0 * sh - cy) / ch, (x1 * sw - cx) / cw, (y1 * sh - cy) / ch]
    return [max(0, b[0]), max(0, b[1]), min(1, b[2]), min(1, b[3])]


def caption_band(pos):
    """Caption text band (top, bottom) for a 'position' = distance of the baseline from the bottom."""
    base = 1 - pos
    return base - CAPTION_PX * 0.95 / H, base + 0.014


def header_bottom(sec, size=150):
    y_last = 0.06 + 0.085 * (len(sec["title"]) - 1)
    b = glyph_band(y_last, size)[1]
    if sec.get("sub"):
        b = max(b, glyph_band(y_last + 0.085 - 0.02, 54)[1])
    return b


SMALL_SIZE, SMALL_GAP = 80, 0.012  # small white line: Anton 88, its glyphs end SMALL_GAP above the big word's
# platform safe zone (TikTok / Reels / Shorts UI covers the bottom ~18 % and a button column on the right)
SAFE_TOP, SAFE_BOTTOM, SAFE_RIGHT = 0.035, 0.84, 0.90  # keep the bottom ~300 px free


def small_y(y, size):
    """xy y of the small line so its glyphs sit SMALL_GAP above the big word's glyphs."""
    big_top = glyph_band(y, size)[0]
    return round(big_top - SMALL_GAP - (GLYPH_DY + GLYPH_HALF) * SMALL_SIZE / H, 4)


FACE_TOP, FACE_BOTTOM = 0.25, 0.03  # Haar box (brow..chin) widened by this x its height: hair / chin tip


def widen_face(x0, y0, x1, y1):
    h, w = y1 - y0, x1 - x0
    return x0 - 0.08 * w, y0 - FACE_TOP * h, x1 + 0.08 * w, y1 + FACE_BOTTOM * h


def kw_box(y, size, small, icon=True):
    """Vertical extent of a keyword block (small line above the big word, emoji centred on the big word)."""
    top, bot = glyph_band(y, size)
    if icon:
        c = (top + bot) / 2
        top, bot = min(top, c - EMOJI_VIS * W / H / 2), max(bot, c + EMOJI_VIS * W / H / 2)
    if small:
        top = min(top, glyph_band(small_y(y, size), SMALL_SIZE)[0])
    return top - 0.006, bot + 0.006


def y_for_top(top, size, small, icon=True):
    """xy y that puts the top of the keyword block at `top`."""
    t0, _ = kw_box(0.5, size, small, icon)
    return round(0.5 + (top - t0), 4)


def y_for_bottom(bottom, size, small, icon=True):
    _, b0 = kw_box(0.5, size, small, icon)
    return round(0.5 + (bottom - b0), 4)


def overlap(a0, a1, b0, b1, pad=0.0):
    return a0 < b1 + pad and b0 < a1 + pad


class Report(list):
    def add(self, msg):
        self.append(msg)
        print("  [layout]", msg)


def choose_caption_pos(faces, rep, prefer=0.33):
    best = None
    for pos in (prefer, 0.40, 0.24):  # 0.24 would push keywords into the platform UI zone
        c0, c1 = caption_band(pos)
        hits = sum(1 for f in faces if f and overlap(c0 + CAPTION_CHIN_TOL, c1, f[1], f[3]))
        if best is None or hits < best[1]:
            best = (pos, hits)
        if hits == 0:
            break
    if best[0] != prefer:
        rep.add(f"R4 captions moved to position {best[0]} (over the face in {best[1]} clips)")
    elif best[1]:
        rep.add(f"R4 captions still touch the face in {best[1]} clips (no better position)")
    return best[0]


def place_keywords(kws, T, clip_spans, faces, sections, sec_starts, D, cap_pos, pills, rep, default_size=215):
    """kws: project keywords. T(word) -> output time. clip_spans: [(t0, t1)] per edl clip; faces: output face boxes.
    pills: list of (t0, t1, y0, y1). Returns list of placed keywords with final y, size, dur, x positions."""
    c0, c1 = caption_band(cap_pos)
    items = []
    for kw in kws:
        t = T(kw["w"])
        if t is None:
            rep.add(f"dropped keyword '{kw['big']}': word #{kw['w']} is not in the cut")
            continue
        items.append(dict(kw, t=t, dur=float(kw.get("dur", 2.2)), size=int(kw.get("size", default_size))))
    items.sort(key=lambda k: k["t"])

    # R1 — one keyword at a time
    kept = []
    for k in items:
        if kept and kept[-1]["t"] + kept[-1]["dur"] + 0.12 > k["t"]:
            room = k["t"] - kept[-1]["t"] - 0.12
            if room >= 1.0:
                rep.add(f"R1 shortened '{kept[-1]['big']}' {kept[-1]['dur']:.1f}s -> {room:.1f}s (makes room for '{k['big']}')")
                kept[-1]["dur"] = room
            else:
                rep.add(f"R1 dropped '{k['big']}' (only {k['t'] - kept[-1]['t']:.1f}s after '{kept[-1]['big']}')")
                continue
        kept.append(k)

    def header_at(t0, t1):
        b = 0.0
        for i, s in enumerate(sections):
            s0, s1 = sec_starts[i], (sec_starts[i + 1] if i + 1 < len(sections) else D)
            if overlap(t0, t1, s0, s1):
                b = max(b, header_bottom(s))
        return b

    def faces_at(t0, t1):
        return [f for (a, b), f in zip(clip_spans, faces) if f and overlap(t0, t1, a, b)]

    placed = []
    for k in kept:
        for p0, _, _, _ in pills:  # a keyword that starts before a pill list ends just before it (R6)
            if k["t"] < p0 < k["t"] + k["dur"] + 0.12 and p0 - k["t"] - 0.12 >= 1.0:
                rep.add(f"R6 shortened '{k['big']}' {k['dur']:.1f}s -> {p0 - k['t'] - 0.12:.1f}s (makes room for pills)")
                k["dur"] = p0 - k["t"] - 0.12
        t0, t1 = k["t"], k["t"] + k["dur"]
        # R3 — fit the width (big word + gap + emoji <= 90 %)
        size = k["size"]
        icon_w = EMOJI_VIS if k.get("icon") else 0
        fit = 2 * (SAFE_RIGHT - 0.5)  # centred group must end before the right-hand button column
        while size > 140 and text_w(k["big"], size) + (icon_w + 0.02 if icon_w else 0) > fit:
            size -= 5
        if text_w(k["big"], size) + (icon_w + 0.02 if icon_w else 0) > fit:
            rep.add(f"R3 dropped '{k['big']}': too long for one line (shorten the text)")
            continue
        if size != k["size"]:
            rep.add(f"R3 '{k['big']}' size {k['size']} -> {size} to fit the frame")
        hb = header_at(t0, t1)
        fs = faces_at(t0, t1)
        ps = [p for p in pills if overlap(t0, t1, p[0], p[1])]
        small = k.get("small")
        ic = bool(k.get("icon"))
        found, why_not, size0 = None, [], size
        # try the wanted size first, then smaller in 15 px steps down to 150 before giving up
        for sz in [size0] + list(range(size0 - 15, 149, -15)):
            tries = [k["y"]] if "y" in k else []
            # below the captions, above the captions, under the header (over the head), then legacy spots
            tries += [y_for_top(c1 + 0.012, sz, small, ic), y_for_bottom(c0 - 0.012, sz, small, ic),
                      y_for_top(hb + 0.02, sz, small, ic), 0.785, 0.53]
            for y in tries:
                b0, b1 = kw_box(y, sz, small, ic)
                reason = None
                if b0 < hb + 0.01:
                    reason = "header"
                elif b1 > SAFE_BOTTOM:
                    reason = "platform UI zone (below 84%)"
                elif overlap(b0, b1, c0, c1):
                    reason = "captions"
                elif any(overlap(b0, b1, f[1], f[3]) for f in fs):
                    reason = "face"
                elif any(overlap(b0, b1, p[2], p[3], 0.01) for p in ps):
                    reason = "pill"
                if reason is None:
                    found = (y, sz)
                    break
                if sz == size0:
                    why_not.append(f"{round(y, 3)}:{reason}")
            if found:
                break
        if not found:
            rep.add(f"R2 dropped '{k['big']}': no free space ({', '.join(why_not)})")
            continue
        y, size = found
        if size != size0:
            rep.add(f"R2 '{k['big']}' size {size0} -> {size} to fit a free gap")
        if why_not and "y" in k:
            rep.add(f"R2 '{k['big']}' moved y {k['y']} -> {y} (blocked by {why_not[0].split(':')[1]})")
        y = round(y, 4)
        # the emoji goes right of the WIDER of the two lines, so it never covers the small line either
        tw = max(text_w(k["big"], size), text_w(k.get("small") or "", SMALL_SIZE) if k.get("small") else 0)
        group = tw + (icon_w + 0.02 if icon_w else 0)
        if group > fit:
            rep.add(f"R3 dropped '{k['big']}': small line '{k.get('small')}' is too wide for the frame")
            continue
        x_text = 0.5 - group / 2 + tw / 2
        x_icon = 0.5 - group / 2 + tw + 0.02 + icon_w / 2
        icon_y = sum(glyph_band(y, size)) / 2  # emoji centred on the visible letters
        placed.append(dict(k, y=y, size=size, x_text=round(x_text, 4), x_icon=round(x_icon, 4),
                           y_icon=round(icon_y, 4)))
    return placed


def header_face_check(edl_clips, clips, sections, sec_starts, clip_spans, sw, sh, D, rep):
    """R5 — un-zoom clips whose face reaches into the header."""
    for k, (e, c) in enumerate(zip(edl_clips, clips)):
        z = e.get("zoom", 1.0)
        if not (isinstance(z, (int, float)) and z > 1) or not c.get("fbox"):
            continue
        a, b = clip_spans[k]
        hb = 0
        for i, s in enumerate(sections):
            s0, s1 = sec_starts[i], (sec_starts[i + 1] if i + 1 < len(sections) else D)
            if overlap(a, b, s0, s1):
                hb = max(hb, header_bottom(s))
        f = face_out(e, c["fbox"], sw, sh)
        if f and f[1] < hb - 0.01:
            e["zoom"] = 1.0
            e.pop("focus", None)
            rep.add(f"R5 clip {k}: zoom pushes hair/face into the header -> no zoom")


def thin_sfx(events, rep, gap=0.30):
    """R7 — events: dicts with at, prio, path, volume. Keeps the highest priority within each 0.30 s window."""
    out = []
    for ev in sorted(events, key=lambda e: (-e["prio"], e["at"])):
        if all(abs(ev["at"] - o["at"]) >= gap for o in out):
            out.append(ev)
        else:
            rep.add(f"R7 dropped sound {Path(ev['path']).stem} @{ev['at']:.2f}s (too close to another sound)")
    return sorted(out, key=lambda e: e["at"])
`````


### `vedit/house/qa.py`
<!-- FILE: vedit/house/qa.py -->
`````python
"""QA on a rendered house-style video: checks the layout rules on the REAL output frames.

  python qa.py WORK            (WORK = E:/vedit-work/<name>; reads edl.json + the output mp4)

  A  text-vs-text: any two text overlays (header, sub, keyword, small line) on screen at the same time whose boxes
     overlap -> FAIL. Captions are checked against every keyword/pill band too.
  B  text-vs-face: at the start (+0.35 s) of every keyword/pill, a frame of the output is grabbed, the face found
     (OpenCV), widened to hair/chin, and compared with the text box -> FAIL if they overlap.
Exit code 1 when anything fails, so pipeline.py `qa` can stop a bad export. Report: WORK/qa_report.txt
"""
import json
import subprocess
import sys
from pathlib import Path

import cv2
import numpy as np

sys.stdout.reconfigure(encoding="utf-8")
sys.path.insert(0, str(Path(__file__).resolve().parent))
import layout  # noqa: E402

W, H = 1080, 1920


def text_box(o):
    """(x0, y0, x1, y1) in frame fractions of a text overlay (xy = centre)."""
    x, y = o["xy"]
    size = o.get("size", 60)
    font = layout.ANTON if o.get("font", "Anton") == "Anton" else str(layout.FONTS / "Montserrat-ExtraBold.ttf")
    w = layout.text_w(o["text"], size, font)
    y0, y1 = layout.glyph_band(y, size)
    return x - w / 2, y0, x + w / 2, y1


def img_box(o):
    """Visible box of a pip image: emoji (ico_*) ~EMOJI_VIS square, pill (pill_*) ~0.53 x 0.055 at scale 0.8."""
    x, y = o["xy"]
    if "pill_" in o["path"]:
        w, h = 0.66 * o.get("scale", 0.8), 0.07 * o.get("scale", 0.8)
    else:
        w = layout.EMOJI_VIS * o.get("scale", layout.EMOJI_W) / layout.EMOJI_W
        h = w * W / H
    return x - w / 2, y - h / 2, x + w / 2, y + h / 2


def inter(a, b, pad=0.0):
    return a[0] < b[2] + pad and b[0] < a[2] + pad and a[1] < b[3] + pad and b[1] < a[3] + pad


_caps = {}


def frame(path, t, w=360, h=640):
    """One OpenCV decoder per file, seeking per sample (was one ffmpeg process per frame)."""
    cap = _caps.setdefault(str(path), cv2.VideoCapture(str(path)))
    cap.set(cv2.CAP_PROP_POS_MSEC, t * 1000)
    ok, img = cap.read()
    if not ok:
        return None
    return cv2.resize(cv2.cvtColor(img, cv2.COLOR_BGR2GRAY), (w, h), interpolation=cv2.INTER_AREA)


def main(wd):
    wd = Path(wd)
    edl = json.loads((wd / "edl.json").read_text(encoding="utf-8"))
    out = Path(edl["output"]["path"])
    ov = edl["overlays"]
    texts = [o for o in ov if o.get("type") == "text"]
    fails, notes = [], []

    # A — text vs text (same time, overlapping boxes)
    for i, a in enumerate(texts):
        for b in texts[i + 1:]:
            if a["at"] < b["at"] + b["duration"] and b["at"] < a["at"] + a["duration"]:
                if inter(text_box(a), text_box(b)):
                    fails.append(f"A text over text @{max(a['at'], b['at']):.2f}s: '{a['text']}' x '{b['text']}'")
    imgs = [o for o in ov if o.get("type") == "image" and o.get("mode") == "pip"]
    for i, a in enumerate(imgs):
        for b in imgs[i + 1:] + texts:
            if b.get("path") == a.get("path"):
                continue  # same pill, consecutive segments
            if a["at"] < b["at"] + b["duration"] - 0.01 and b["at"] < a["at"] + a["duration"] - 0.01:
                bb = img_box(b) if b.get("type") == "image" else text_box(b)
                if inter(img_box(a), bb, -0.004):
                    nb = b.get("text") or Path(b["path"]).stem
                    fails.append(f"A image over text/image @{max(a['at'], b['at']):.2f}s: {Path(a['path']).stem} x '{nb}'")
    for o in texts + imgs:  # R8 platform safe zone
        b = text_box(o) if o.get("type") == "text" else img_box(o)
        if b[3] > layout.SAFE_BOTTOM + 0.005 or b[2] > layout.SAFE_RIGHT + 0.03:
            nm = o.get("text") or Path(o["path"]).stem
            fails.append(f"A outside the TikTok/Reels safe zone @{o['at']:.2f}s: '{nm}' (bottom {b[3]:.2f}, right {b[2]:.2f})")
    cap = edl.get("captions", {})
    c0, c1 = layout.caption_band(cap.get("position", 0.33))
    for o in texts:
        if o.get("layer") == 4:
            b = text_box(o)
            if b[1] < c1 and c0 < b[3]:
                fails.append(f"A keyword over the caption band @{o['at']:.2f}s: '{o['text']}'")

    # B — text vs real face in the output frames
    face = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_frontalface_default.xml")
    checks = [o for o in texts if o.get("layer") == 4] + [o for o in ov if o.get("type") == "image" and
                                                            "pill_" in o.get("path", "")]
    for o in checks:
        t = o["at"] + 0.35
        img = frame(out, t)
        if img is None:
            continue
        fs = face.detectMultiScale(img, 1.1, 5, minSize=(30, 30))
        if not len(fs):
            notes.append(f"@{t:.2f}s no face found (skipped)")
            continue
        x, y, w, h = max(fs, key=lambda f: f[2] * f[3])
        fb = layout.widen_face(x / 360, y / 640, (x + w) / 360, (y + h) / 640)
        tb = text_box(o) if o.get("type") == "text" else img_box(o)
        if inter(tb, fb):
            name = o.get("text") or Path(o["path"]).stem
            fails.append(f"B text over face @{t:.2f}s: '{name}' (text y {tb[1]:.2f}-{tb[3]:.2f}, face y {fb[1]:.2f}-{fb[3]:.2f})")

    rep = ["QA " + ("FAIL" if fails else "PASS") + f" — {len(checks)} keyword/pill, {len(texts)} text"] + fails + notes
    (wd / "qa_report.txt").write_text("\n".join(rep), encoding="utf-8")
    print("\n".join(rep[: 1 + len(fails)]))
    return 1 if fails else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1]))
`````


### `vedit/house/sfxlib.py`
<!-- FILE: vedit/house/sfxlib.py -->
`````python
"""Royalty-free sound effects + ambience beds for the house pipeline, synthesized with numpy (no samples, no licences).

  python sfxlib.py OUT_DIR [--force]      -> writes every sound below as OUT_DIR/<name>.wav
  python sfxlib.py --list                 -> names + what they are for

Picking sounds automatically: `auto_sfx(big_text, small_text, icon)` maps a keyword to a sound name using the
Vietnamese word lists and emoji table at the bottom (`LEXICON`). Edit that table to teach it new words.
"""
import sys
import wave
from pathlib import Path

import numpy as np

SR = 44100
RNG = np.random.default_rng(11)


# ------------------------------------------------------------------ helpers
def t_(d):
    return np.arange(int(SR * d)) / SR


def env(d, a=0.005, r=None, k=6.0):
    """Attack a seconds, then exponential decay (rate k) — or linear release over r seconds."""
    t = t_(d)
    e = np.minimum(1, t / max(a, 1e-4))
    return e * (np.exp(-t * k) if r is None else np.clip((d - t) / r, 0, 1))


def tone(f, d, k=6.0, a=0.004, harm=((1, 1),)):
    t = t_(d)
    y = sum(amp * np.sin(2 * np.pi * f * m * t) for m, amp in harm)
    return y * env(d, a, k=k)


def sweep(f0, f1, d, k=0.0, a=0.004):
    t = t_(d)
    f = f0 * (f1 / f0) ** (t / d)
    return np.sin(2 * np.pi * np.cumsum(f) / SR) * env(d, a, k=k) * np.clip((d - t) / 0.03, 0, 1)


def noise(d):
    return RNG.standard_normal(int(SR * d))


def lowpass(x, fc):
    """One-pole low-pass y[n] = (1-a) x[n] + a y[n-1], a = exp(-2 pi fc / SR); fc may be a number or an array.

    Hot path found with fast-anything scan (2026-11-29): the per-sample Python loop was ~60 % of the run.
    Constant fc -> scipy lfilter (C); time-varying fc -> exact block solution y = P * (prev + cumsum(b x / P)).
    Replayed against the old loop on 444 recorded calls: max relative difference 4e-16, ~30x faster.
    """
    x = np.asarray(x, float)
    fc_arr = np.asarray(fc, float)
    if fc_arr.ndim == 0:
        a = float(np.exp(-2 * np.pi * fc_arr / SR))
        try:
            from scipy.signal import lfilter
            return lfilter([1 - a], [1, -a], x)
        except ImportError:
            fc_arr = np.full(x.shape, float(fc_arr))
    a = np.exp(-2 * np.pi * np.broadcast_to(fc_arr, x.shape) / SR)
    bx = (1 - a) * x
    y = np.empty_like(x)
    amin = float(a.min()) if len(a) else 0.5
    B = int(min(4096, max(16, 250 / max(-np.log10(max(amin, 1e-300)), 1e-3))))  # keep P above ~1e-250
    prev = 0.0
    for s in range(0, len(x), B):
        P = np.cumprod(a[s:s + B])
        y[s:s + B] = P * (prev + np.cumsum(bx[s:s + B] / P))
        prev = y[min(s + B, len(x)) - 1]
    return y


def highpass(x, fc):
    return x - lowpass(x, fc)


def mix(*parts):
    n = max(len(p) for _, p in parts)
    out = np.zeros(n)
    for at, p in parts:
        i = int(at * SR)
        out[i:i + len(p)] += p[: max(0, n - i)]
    return out


def pad_to(x, d):
    n = int(SR * d)
    return np.pad(x, (0, max(0, n - len(x))))[:n]


# ------------------------------------------------------------------ one-shots
def whoosh(d=0.45):
    t = t_(d)
    fc = 300 + 4500 * np.sin(np.pi * t / d) ** 2
    y = highpass(lowpass(noise(d), fc), 120)
    return y * np.sin(np.pi * np.clip(t / d, 0, 1)) ** 1.6


def swoosh_short(d=0.22):
    t = t_(d)
    y = highpass(lowpass(noise(d), 900 + 6000 * (t / d)), 400)
    return y * np.sin(np.pi * t / d) ** 2


def pop(d=0.12):
    t = t_(d)
    f = 900 * np.exp(-t * 25) + 250
    return np.sin(2 * np.pi * np.cumsum(f) / SR) * np.exp(-t * 35) * np.minimum(1, t / 0.002)


def bubble(f0=500, d=0.14):
    return sweep(f0, f0 * 2.2, d, k=22)


def ding(d=0.9):
    return tone(1318.5, d, 5, harm=((1, 1), (2.01, .45), (3.0, .2)))


def impact(d=0.7):
    """Low boom for section changes and big reveals."""
    t = t_(d)
    body = np.sin(2 * np.pi * np.cumsum(70 * np.exp(-t * 4) + 38) / SR) * np.exp(-t * 5)
    hit = lowpass(noise(d), 1800) * np.exp(-t * 30)
    return body + 0.5 * hit


def riser(d=0.9):
    t = t_(d)
    y = highpass(lowpass(noise(d), 400 + 7000 * (t / d) ** 2), 200) * (t / d) ** 1.5
    return y + 0.25 * sweep(200, 1200, d) * (t / d)


def cash(d=0.8):
    """'Ka-ching': two bright bell hits + coin rattle."""
    bell = lambda f: tone(f, 0.7, 6, harm=((1, 1), (2.76, .5), (5.4, .25)))  # noqa: E731
    rattle = highpass(noise(0.18), 3000) * env(0.18, 0.002, k=25) * 0.5
    return pad_to(mix((0, rattle), (0.05, bell(2093)), (0.16, bell(2637))), d)


def heartbeat(d=0.9):
    beat = lambda: lowpass(sweep(90, 45, 0.16, k=18), 300)  # noqa: E731
    return pad_to(mix((0, beat()), (0.22, 0.7 * beat())), d)


def alarm(d=0.7):
    """Warning: three short square-ish beeps."""
    b = lambda: np.tanh(3 * tone(880, 0.12, 2, a=0.002))  # noqa: E731
    return pad_to(mix((0, b()), (0.2, b()), (0.4, b())), d)


def sparkle(d=1.0):
    notes = [2093, 2637, 3136, 4186, 3520]
    return pad_to(mix(*[(i * 0.07, 0.6 * tone(f, 0.5, 9, harm=((1, 1), (2, .3)))) for i, f in enumerate(notes)]), d)


def success(d=0.6):
    return pad_to(mix((0, tone(784, 0.3, 8, harm=((1, 1), (2, .3)))), (0.12, tone(1175, 0.45, 7, harm=((1, 1), (2, .3))))), d)


def fail(d=0.6):
    buzz = lambda f, dd: np.tanh(2.5 * tone(f, dd, 4))  # noqa: E731
    return pad_to(mix((0, buzz(330, 0.2)), (0.2, buzz(247, 0.32))), d)


def question(d=0.5):
    """Rising 'hmm?' two-tone for questions."""
    return pad_to(mix((0, tone(523, 0.2, 10)), (0.15, sweep(659, 988, 0.3, k=5))), d)


def click(d=0.06):
    return highpass(noise(d), 2000) * env(d, 0.0005, k=120)


def tick(d=0.5):
    return pad_to(mix((0, click()), (0.25, 0.7 * click())), d)


def shutter(d=0.35):
    c = lambda: highpass(noise(0.05), 1500) * env(0.05, 0.0005, k=90)  # noqa: E731
    return pad_to(mix((0, c()), (0.09, 0.8 * c())), d)


def glitch(d=0.35):
    t = t_(d)
    sq = np.sign(np.sin(2 * np.pi * (200 + 1500 * (RNG.random(len(t)) > 0.97).cumsum() % 900) * t))
    return 0.6 * sq * (RNG.random(len(t)) > 0.3) * env(d, 0.002, k=8)


def type_keys(d=0.7):
    return pad_to(mix(*[(i * 0.09 + RNG.random() * 0.03, 0.8 * click()) for i in range(7)]), d)


def chime_soft(d=1.2):
    return pad_to(mix((0, tone(1047, 1.0, 3)), (0.18, 0.7 * tone(1319, 1.0, 3)), (0.36, 0.6 * tone(1568, 0.9, 3))), d)


def thud(d=0.4):
    t = t_(d)
    return lowpass(np.sin(2 * np.pi * np.cumsum(120 * np.exp(-t * 15) + 50) / SR) * np.exp(-t * 14), 500)


# ------------------------------------------------------------------ ambience beds (12 s, faded in/out)
def amb_rain(d=12.0):
    x = lowpass(highpass(noise(d), 600), 6000)
    drops = np.zeros(int(SR * d))
    for p in RNG.integers(0, len(drops) - 2000, int(d * 30)):
        drops[p:p + 400] += highpass(noise(400 / SR), 2500) * np.exp(-np.arange(400) / 60) * RNG.random()
    return 0.6 * x + drops


def amb_wind(d=12.0):
    t = t_(d)
    fc = 300 + 500 * (0.5 + 0.5 * np.sin(2 * np.pi * t / 3.7)) * (0.6 + 0.4 * np.sin(2 * np.pi * t / 1.3))
    return lowpass(noise(d), fc)


def amb_birds(d=12.0):
    out = 0.05 * lowpass(noise(d), 800)
    parts = [(0, out)]
    for _ in range(int(d * 1.5)):
        f0 = RNG.uniform(2500, 4200)
        chirp = mix(*[(j * 0.09, sweep(f0, f0 * RNG.uniform(1.2, 1.6), 0.07, k=20))
                      for j in range(RNG.integers(2, 5))])
        parts.append((RNG.uniform(0, d - 0.5), 0.5 * chirp))
    return pad_to(mix(*parts), d)


def amb_ocean(d=12.0):
    t = t_(d)
    swell = (0.5 + 0.5 * np.sin(2 * np.pi * t / 4.0 - np.pi / 2)) ** 2
    return lowpass(noise(d), 300 + 1500 * swell) * (0.3 + swell)


def amb_clock(d=12.0):
    return pad_to(mix(*[(i * 0.5, (1 if i % 2 == 0 else 0.7) * click()) for i in range(int(d * 2))]), d)


def amb_heart(d=12.0):
    return pad_to(mix(*[(i * 0.85, heartbeat()) for i in range(int(d / 0.85))]), d)


SOUNDS = {
    "whoosh": (whoosh, "section change / white flash"), "swoosh": (swoosh_short, "text slides in, fast zoom"),
    "pop": (pop, "keyword appears (default)"), "bubble1": (lambda: bubble(450), "1st pill"),
    "bubble2": (lambda: bubble(560), "2nd pill"), "bubble3": (lambda: bubble(700), "3rd+ pill"),
    "ding": (ding, "card / numbers"), "impact": (impact, "opening, big title, reveal"),
    "riser": (riser, "build-up before a key point / growth"), "cash": (cash, "money, price, earning, finance"),
    "heartbeat": (heartbeat, "health, heart, love, suspense"), "alarm": (alarm, "risk, warning, danger"),
    "sparkle": (sparkle, "number one, great, beautiful, priority, secret"), "success": (success, "correct, done, peace of mind, join"),
    "fail": (fail, "wrong, no, lost, forget"), "question": (question, "question, curiosity"),
    "click": (click, "click, choose"), "tick": (tick, "time, today, now"), "shutter": (shutter, "photo, shoot"),
    "glitch": (glitch, "surprise, shock, error"), "typing": (type_keys, "typing, writing, plan"),
    "chime": (chime_soft, "family, peace, gentle"), "thud": (thud, "heavy, foundation, solid"),
    "amb_rain": (amb_rain, "ambience: rain"), "amb_wind": (amb_wind, "ambience: wind, cold, mist"),
    "amb_birds": (amb_birds, "ambience: nature, garden, early morning"), "amb_ocean": (amb_ocean, "ambience: sea"),
    "amb_clock": (amb_clock, "ambience: ticking clock (waiting, time)"),
    "amb_heart": (amb_heart, "ambience: heartbeat (suspense, health)"),
}

# keyword -> sound. First match wins: emoji table, then words in BIG text, then in small text.
EMOJI_SFX = {
    "💰": "cash", "💵": "cash", "💸": "cash", "🪙": "cash", "📈": "riser", "📊": "typing", "❤️": "heartbeat",
    "💖": "heartbeat", "💓": "heartbeat", "🫀": "heartbeat", "⚠️": "alarm", "🚨": "alarm", "⛔": "alarm",
    "⚡": "glitch", "😱": "glitch", "🤯": "glitch", "✅": "success", "👍": "success", "😌": "success",
    "❌": "fail", "😥": "fail", "😢": "fail", "🥇": "sparkle", "🏆": "sparkle", "✨": "sparkle", "🌟": "sparkle",
    "🤔": "question", "❓": "question", "⏰": "tick", "⏳": "tick", "📸": "shutter", "🏡": "chime", "👪": "chime",
    "🤝": "thud", "🛡️": "impact", "☂️": "impact", "🔥": "impact", "🌧️": "amb_rain", "⛈️": "amb_rain",
    "❄️": "amb_wind", "🌊": "amb_ocean", "🌳": "amb_birds", "☕": "chime",
}
WORD_SFX = [
    (("TIỀN", "GIÁ", "TÀI CHÍNH", "LỢI NHUẬN", "THU NHẬP", "TRIỆU", "TỶ", "ĐỒNG"), "cash"),
    (("SỨC KHỎE", "TIM", "YÊU THƯƠNG", "HỒI HỘP"), "heartbeat"),
    (("RỦI RO", "CẢNH BÁO", "NGUY HIỂM", "CẨN THẬN", "ĐỪNG"), "alarm"),
    (("BẤT NGỜ", "SỐC", "KHÔNG NGỜ"), "glitch"),
    (("SỐ 1", "TỐT NHẤT", "ƯU TIÊN", "TUYỆT", "BÍ MẬT", "ĐẶC BIỆT"), "sparkle"),
    (("AN TÂM", "THAM GIA", "XONG", "ĐÚNG", "THÀNH CÔNG", "ĐỦ"), "success"),
    (("QUÊN", "SAI", "MẤT", "KHÔNG CÓ", "THẤT BẠI"), "fail"),
    (("?",), "question"),
    (("HÔM NAY", "NGAY", "THỜI GIAN", "PHÚT", "GIỜ"), "tick"),
    (("TĂNG", "KẾ HOẠCH", "PHÁT TRIỂN", "TƯƠNG LAI"), "riser"),
    (("GIA ĐÌNH", "BÌNH AN", "NGƯỜI THÂN"), "chime"),
    (("NỀN TẢNG", "ĐIỂM TỰA", "VỮNG"), "thud"),
    (("BẢO VỆ", "NÓNG", "MẠNH"), "impact"),
]


def auto_sfx(big, small="", icon=""):
    if icon and icon in EMOJI_SFX:
        return EMOJI_SFX[icon]
    for text in (big or "", small or ""):
        up = text.upper()
        for words, name in WORD_SFX:
            if any(w in up for w in words):
                return name
    return None


def save(path, x, rms_db=-18.0):
    """Level-match every sound (RMS of the loud part = rms_db dBFS, soft-limited peaks) so volumes in the
    EDL mean the same thing for every effect. Ambience beds are made 6 dB quieter."""
    x = np.asarray(x, float)
    x = x - x.mean()
    loud = np.sort(np.abs(x))[int(len(x) * 0.6):]  # ignore the silent tail when measuring
    rms = np.sqrt(np.mean(loud ** 2)) + 1e-9
    x = x * (10 ** (rms_db / 20) / rms)
    x = np.tanh(x * 1.2) / np.tanh(1.2)  # soft limiter, peaks stay below 0 dBFS
    st = np.repeat((x * 32767).astype(np.int16)[:, None], 2, 1)
    with wave.open(str(path), "wb") as w:
        w.setnchannels(2), w.setsampwidth(2), w.setframerate(SR), w.writeframes(st.tobytes())


def make_all(out, names=None, force=False):
    out = Path(out)
    out.mkdir(parents=True, exist_ok=True)
    for name in names or SOUNDS:
        p = out / f"{name}.wav"
        if force or not p.exists():
            x = SOUNDS[name][0]()
            if name.startswith("amb_"):  # 0.6 s fade in/out so a bed can start/stop anywhere without a click
                f = np.minimum(1, np.minimum(np.arange(len(x)), np.arange(len(x))[::-1]) / (0.6 * SR))
                x = x * f
            save(p, x, -24.0 if name.startswith("amb_") else -18.0)
    return out


if __name__ == "__main__":
    a = sys.argv[1:]
    if not a or a[0] == "--list":
        for k, (_, why) in SOUNDS.items():
            print(f"{k:11s} {why}")
    else:
        make_all(a[0], force="--force" in a)
        print("wrote", len(SOUNDS), "sounds to", a[0])
`````


### `vedit/house/project.template.json`
<!-- FILE: vedit/house/project.template.json -->
`````json
{
 "_help": "Fill after reading src.edit/transcript.main.txt. Word numbers = #N in the transcript. See PLAYBOOK.md.",
 "src": "",
 "out": "",
 "language": "vi",
 "model": "large-v3-turbo",
 "denoise": false,
 "fix": {
  "_example_123": "đúng"
 },
 "ranges": [
  [
   0,
   0
  ]
 ],
 "crop": {},
 "no_zoom": [],
 "sections": [
  {
   "title": [
    "TIÊU ĐỀ HOOK",
    "DÒNG 2"
   ],
   "sub": "Phụ đề ngắn",
   "from": 0
  }
 ],
 "keywords": [
  {
   "w": 0,
   "big": "TỪ KHÓA",
   "small": "DÒNG NHỎ",
   "icon": "☕",
   "color": "yellow",
   "dur": 2.2
  }
 ],
 "pills": [],
 "cards": [],
 "style": {
  "header_size": 150,
  "keyword_size": 215,
  "pill_scale": 0.8,
  "zoom": 1.15,
  "music_volume": 0.09,
  "crf": 21
 }
}
`````


### `vedit/house/examples/ca-phe-honey.project.json`
<!-- FILE: vedit/house/examples/ca-phe-honey.project.json -->
`````json
{
 "src": "C:/Users/Admin/Downloads/DSCF8085.MP4",
 "out": "E:/AI Builder/Claude Edit Video/Ca-phe-Honey_9x16.mp4",
 "language": "vi",
 "model": "medium",
 "denoise": false,
 "fix": {
  "54": "phơi",
  "65": "nước",
  "71": "muối",
  "132": "hơn",
  "142": "C.",
  "143": "cả",
  "377": "bất",
  "378": "chợt.",
  "389": "thu",
  "398": "nay",
  "399": "mát",
  "401": "Trưa",
  "452": "bất",
  "453": "chợt,",
  "257": "đạt",
  "270": "đạt",
  "610": "Khi",
  "645": "đông",
  "602": "Honey,",
  "670": "Honey.",
  "277": "-15"
 },
 "ranges": [
  [
   597,
   604
  ],
  [
   47,
   76
  ],
  [
   102,
   148
  ],
  [
   361,
   454
  ],
  [
   241,
   264
  ],
  [
   270,
   278
  ],
  [
   610,
   679
  ],
  [
   769,
   794
  ],
  [
   817,
   872
  ]
 ],
 "crop": {
  "15": [
   0.48,
   0.435
  ],
  "16": [
   0.56,
   0.6
  ],
  "17": [
   0.57,
   0.62
  ],
  "18": [
   0.5,
   0.6
  ]
 },
 "no_zoom": [
  17
 ],
 "sections": [
  {
   "title": [
    "CÀ PHÊ HONEY",
    "LÀ GÌ?"
   ],
   "sub": "Bí mật nhà kính phơi cà phê Tây Nguyên",
   "from": 597
  },
  {
   "title": [
    "NHÀ KÍNH PHƠI CÀ PHÊ"
   ],
   "from": 47
  },
  {
   "title": [
    "TÂY NGUYÊN",
    "1 NGÀY 4 MÙA"
   ],
   "from": 361
  },
  {
   "title": [
    "PHƠI 5 NẮNG"
   ],
   "from": 241
  },
  {
   "title": [
    "VÌ SAO GỌI LÀ HONEY?"
   ],
   "from": 610
  },
  {
   "title": [
    "HƯƠNG VỊ CÀ PHÊ HONEY"
   ],
   "from": 769
  }
 ],
 "keywords": [
  {
   "w": 51,
   "big": "PHƠI CÀ PHÊ",
   "small": "NHÀ KÍNH",
   "icon": "☕",
   "color": "yellow",
   "dur": 2.2
  },
  {
   "w": 64,
   "big": "NƯỚC MƯA",
   "small": "KHÔNG DÍNH",
   "icon": "🌧️",
   "color": "blue",
   "dur": 1.6
  },
  {
   "w": 70,
   "big": "SƯƠNG MUỐI",
   "small": "BAN ĐÊM",
   "icon": "❄️",
   "color": "blue",
   "dur": 2.0
  },
  {
   "w": 110,
   "big": "KHÁC HẲN",
   "small": "BÊN TRONG NHÀ KÍNH",
   "icon": "🏠",
   "color": "yellow",
   "dur": 2.4
  },
  {
   "w": 139,
   "big": "+5°C",
   "small": "NÓNG HƠN BÊN NGOÀI",
   "icon": "🌡️",
   "color": "yellow",
   "dur": 2.6,
   "size": 260
  },
  {
   "w": 147,
   "big": "NÓNG!",
   "icon": "🔥",
   "color": "yellow",
   "dur": 1.4,
   "size": 235
  },
  {
   "w": 370,
   "big": "MƯA BẤT CHỢT",
   "small": "CÓ NHỮNG CƠN",
   "icon": "⛈️",
   "color": "blue",
   "dur": 2.2
  },
  {
   "w": 381,
   "big": "4 MÙA",
   "small": "1 NGÀY",
   "icon": "🌦️",
   "color": "yellow",
   "dur": 1.6,
   "size": 250
  },
  {
   "w": 431,
   "big": "CHỐNG SƯƠNG MUỐI",
   "small": "NHÀ LƯỚI",
   "icon": "🛡️",
   "color": "blue",
   "dur": 2.6,
   "size": 180
  },
  {
   "w": 446,
   "big": "TRÁNH MƯA",
   "icon": "☂️",
   "color": "yellow",
   "dur": 2.0
  },
  {
   "w": 252,
   "big": "5 NẮNG",
   "small": "ĐÃ PHƠI",
   "icon": "☀️",
   "color": "yellow",
   "dur": 2.2,
   "size": 250
  },
  {
   "w": 259,
   "big": "ĐỦ KHÔ",
   "icon": "✅",
   "color": "yellow",
   "dur": 1.8
  },
  {
   "w": 272,
   "big": "13 - 15%",
   "small": "ĐỘ ẨM",
   "icon": "💧",
   "color": "yellow",
   "dur": 2.6,
   "size": 250
  },
  {
   "w": 623,
   "big": "LỚP NHẦY",
   "small": "GIỮ LẠI",
   "icon": "🍯",
   "color": "yellow",
   "dur": 2.0
  },
  {
   "w": 631,
   "big": "+ ĐƯỜNG",
   "small": "MỘT LỚP",
   "icon": "🍬",
   "color": "yellow",
   "dur": 2.4
  },
  {
   "w": 645,
   "big": "ĐÔNG KẾT",
   "small": "BÊN NGOÀI",
   "icon": "🧊",
   "color": "blue",
   "dur": 1.8
  },
  {
   "w": 657,
   "big": "MÀU ĐẶC TRƯNG",
   "small": "TẠO RA",
   "icon": "🎨",
   "color": "yellow",
   "dur": 2.6,
   "size": 190
  },
  {
   "w": 673,
   "big": "KHÔNG CÓ",
   "small": "PHƯƠNG PHÁP KHÁC",
   "icon": "❌",
   "color": "blue",
   "dur": 1.8
  },
  {
   "w": 790,
   "big": "VỊ NGỌT",
   "small": "GIỮ ĐƯỢC",
   "icon": "🍯",
   "color": "yellow",
   "dur": 2.0,
   "size": 235
  },
  {
   "w": 870,
   "big": "QUYẾN RŨ",
   "small": "RẤT LÀ",
   "icon": "😍",
   "color": "yellow",
   "dur": 1.8,
   "size": 235
  }
 ],
 "pills": [
  {
   "items": [
    [
     397,
     "Sáng: mát mẻ",
     "🌤️"
    ],
    [
     401,
     "Trưa: rất nắng",
     "☀️"
    ],
    [
     408,
     "Chiều: mưa",
     "🌧️"
    ],
    [
     414,
     "Tối: lạnh",
     "🥶"
    ]
   ],
   "until": 421
  },
  {
   "items": [
    [
     829,
     "Không chát",
     "❌"
    ],
    [
     840,
     "Không đắng gắt",
     "❌"
    ],
    [
     851,
     "Ngọt hậu",
     "✅"
    ],
    [
     854,
     "Chua nhẹ",
     "✅"
    ],
    [
     861,
     "Hương trái cây",
     "🍓"
    ]
   ],
   "until": 867,
   "y0": 0.22,
   "step": 0.07
  }
 ],
 "cards": [],
 "style": {}
}
`````


### `vedit/house/vedit-local.patch`
<!-- FILE: vedit/house/vedit-local.patch -->
`````diff
diff --git a/scripts/captions.py b/scripts/captions.py
index 0a86b55..264396a 100644
--- a/scripts/captions.py
+++ b/scripts/captions.py
@@ -375,15 +375,29 @@ Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
         end = start + float(ov.get("duration", 3))
         st = {"title": "Title", "top": "Title", "lower-third": "Lower", "lower": "Lower"}.get(ov.get("position", "top"),
                                                                                                "Title")
-        tags = r"{\fad(200,200)"
-        if ov.get("position") == "center":
+        fi, fo = (int(v) for v in ov.get("fade", [200, 200]))
+        tags = r"{\fad(" + f"{fi},{fo}" + ")"
+        if ov.get("xy"):  # [x, y] as fractions of the frame: the centre of the text
+            tags += r"\an5\pos(" + f"{round(W * ov['xy'][0])},{round(H * ov['xy'][1])}" + ")"
+        elif ov.get("position") == "center":
             tags += r"\an5\pos(" + f"{W // 2},{H // 2}" + ")"
+        if ov.get("font"):
+            tags += r"\fn" + ov["font"]
         if ov.get("color"):
             tags += r"\c" + hex_to_ass(ov["color"])
         if ov.get("size"):
             tags += r"\fs" + str(int(ov["size"]))
+        if ov.get("outline") is not None:
+            tags += r"\bord" + str(ov["outline"])
+        if ov.get("shadow") is not None:
+            tags += r"\shad" + str(ov["shadow"]) + r"\4c&H000000&\4a&H40&"
+        if ov.get("bold") is not None:
+            tags += r"\b" + ("1" if ov["bold"] else "0")
+        if ov.get("pop"):  # scale in with a small overshoot, like a CapCut "pop" text animation
+            tags += r"\fscx40\fscy40\t(0,120,\fscx112\fscy112)\t(120,200,\fscx100\fscy100)"
         tags += "}"
-        events.append(f"Dialogue: 1,{ass_time(start)},{ass_time(end)},{st},,0,0,0,,{tags}{esc(ov['text'])}")
+        events.append(f"Dialogue: {int(ov.get('layer', 1))},{ass_time(start)},{ass_time(end)},{st},,0,0,0,,"
+                      f"{tags}{esc(ov['text'])}")
     return head + "\n".join(events) + "\n", srt, cfg
 
 
diff --git a/scripts/edl.py b/scripts/edl.py
index 184ad23..9e12fc7 100644
--- a/scripts/edl.py
+++ b/scripts/edl.py
@@ -60,7 +60,10 @@ def transition_of(edl: dict) -> dict:
     lo, hi = TRANSITION_RANGE
     if isinstance(d, bool) or not isinstance(d, (int, float)) or not lo <= d <= hi:
         raise ValueError(f"transition duration must be a number from {lo} to {hi}")
-    return {"type": kind, "duration": float(d)}
+    out = {"type": kind, "duration": float(d)}
+    if raw.get("after_clips") is not None:  # only the cuts after these clip positions get the transition
+        out["after_clips"] = [int(k) for k in raw["after_clips"]]
+    return out
 
 
 def clip_span(tin: float, tout: float, speed: float, fps: int | float) -> tuple[float, float]:
diff --git a/scripts/render.py b/scripts/render.py
index 0db4031..28d413b 100644
--- a/scripts/render.py
+++ b/scripts/render.py
@@ -128,7 +128,10 @@ def plan_transitions(tl: Timeline) -> list[dict]:
     if tr["type"] == "none":
         return []
     cuts = []
+    only = set(tr["after_clips"]) if tr.get("after_clips") is not None else None
     for k in range(len(tl.clips) - 1):
+        if only is not None and k not in only:
+            continue
         a, b = tl.clips[k], tl.clips[k + 1]
         frames = int(min(tr["duration"] / 2, a["dur"] / 2, b["dur"] / 2) * F + 1e-6)
         if frames < 1:
@@ -387,8 +390,15 @@ def final_pass(tl: Timeline, segs: list[Path], ass: Path | None, out: Path, prev
             pw = even(OW * float(ov.get("scale", 0.35)))
             sc = f"scale={pw}:-2"
             m = round(OW * 0.04)
-            xy = {"top-right": f"W-w-{m}:{m}", "top-left": f"{m}:{m}", "bottom-left": f"{m}:H-h-{m}",
-                  "bottom-right": f"W-w-{m}:H-h-{m}", "center": "(W-w)/2:(H-h)/2"}[ov.get("position", "top-right")]
+            if ov.get("xy"):  # [x, y] fractions of the frame: the centre of the image
+                cx, cy = round(OW * ov["xy"][0]), round(OH * ov["xy"][1])
+                xy = f"{cx}-w/2:{cy}-h/2"
+            else:
+                xy = {"top-right": f"W-w-{m}:{m}", "top-left": f"{m}:{m}", "bottom-left": f"{m}:H-h-{m}",
+                      "bottom-right": f"W-w-{m}:H-h-{m}", "center": "(W-w)/2:(H-h)/2"}[ov.get("position", "top-right")]
+            if ov.get("pop"):  # scale in from 40% with a small overshoot over 0.2 s
+                k1 = "if(lt(t,0.12),0.4+0.72*t/0.12,if(lt(t,0.2),1.12-0.12*(t-0.12)/0.08,1))"
+                sc = f"scale=w='trunc({pw}*({k1})/2)*2':h=-2:eval=frame"
         fade = float(ov.get("fade", 0.25))
         op = float(ov.get("opacity", 1.0))
         ch = f"[{n_in}:v]{sc},setsar=1,format=yuva420p"
`````


### `vedit/house/KIT_HEADER.md`
<!-- FILE: vedit/house/KIT_HEADER.md -->
`````markdown
# VIDEO SKILLS KIT: reinstall the complete "Clips của Thiên" (Thien style) video-editing skill set

> **For the agent (Claude Code, Codex, Cursor…):** this is an install file. Read all of it, then **do all of section 3
> yourself** without asking the user to type commands. **Reply to the user in Vietnamese**, briefly.
> The `<!-- FILE: … -->` blocks at the end are source code and docs to recreate **verbatim**.
> Terms used here are defined in the embedded `vedit/house/GLOSSARY.md`.
>
> Packed on {DATE} from the original machine (Windows 10, Claude Code). Regenerate with
> `python ~/.claude/skills/vedit/house/make_kit.py`.
>
> **Licence:** the house files and the Thien style guide are © 2026 Lục Việt Linh, MIT licence
> (`vedit/house/LICENSE`, embedded below). Third-party skills keep their own licences.

## 1. What the kit contains

| Component | Source | Role |
|---|---|---|
| **vedit** (base skill, MIT, Angelito P. Decatoria III) | `https://github.com/onetwothird/vedit` @ `605a3a99ddd138c1a7cab28f20ead216d5a77a6a` | EDL + ffmpeg video editor: Whisper, cuts, ASS captions, overlays, music |
| **vedit/house** (own work, MIT, Lục Việt Linh) | embedded in this file | The Thien-style process: `pipeline.py`, `layout.py` (layout guard: no overlapping text / text on faces), `qa.py` (checks real output frames), `sfxlib.py` (29 synthesized sounds), `polish.py`, `gfx.py`, `lofi.py`, PLAYBOOK, GLOSSARY, template, example |
| **vedit/styles/thien-talking-head-vn.md** (own work, MIT, Lục Việt Linh) | embedded | Style guide analysed from the reference video |
| **vedit-local.patch** (own work) | embedded | Patches `scripts/captions.py`, `edl.py`, `render.py`: text overlays gain font/xy/pop/outline/shadow/fade/layer, image overlays gain xy/pop, the `whip` transition gains `after_clips` |
| **effects** | `https://github.com/Vibha-Ramprakash/claude-video-effects` @ `60840acc7e126a5e34068276a23e912ec4c8c34c` | 51 face-tracking effects (YuNet + MediaPipe): orbit, spotlight, liquid-glass-graph, lean-in, checklist… |
| **mrtkeyword** | `https://github.com/Phucanh-MRT/mrtkeyword` @ `6b5da2607dbf4686a9cd52f56d712c079fe33f0c` | Automatic A→Z editing with Remotion, 62 keyword effects, captions, SFX, cover image, post caption |
| **agent-desktop** | npm `agent-desktop@1.3.1` + skill from `https://github.com/vercel-labs/agent-desktop` @ `ce2ddf07226346818de2a1c6bae9869cfad142df` | Drives desktop apps (CapCut, Explorer, dialogs) through the accessibility tree: JSON + refs instead of screenshots |

Clone only these four sources. Before running a repo's code, skim it to make sure it sends no data out.
In the checked versions the three video repos only call ffmpeg/ffprobe, Whisper and Remotion locally; the network is
used only at install time to download libraries and models.

## 2. User preferences (apply by default, do not ask again)

- **Video:** vertical **9:16, 1080×1920, 30 fps**, framing follows the speaker.
- **Length:** **1–2 min** (target 90–100 s). Only the best content, told as a story, starting with a **hook**.
- **Small file, still good-looking:** H.264 CRF 21, preset slow, ~6 Mbps.
- **Vietnamese:** Whisper `--language vi`, model `large-v3-turbo` (faster and more accurate than `medium` on CPU).
  Fix caption spelling, especially names.
- **Review:** **no draft review**. The agent checks with contact sheets and exports the final directly.
- **Folders:** finished videos go to their own OUT folder (original machine: `E:\AI Builder\Claude Edit Video`), named
  `<Name>_9x16.mp4` with a `.srt`. Never touch other files in OUT.
- **Clean-up:** when done, report the path, length before/after, file size and what was chosen. Once the final video
  exists and QA passed, **delete the work folder** with `pipeline.py done WORK` (do not ask).
- **Choose skills before working (Step 0 in the PLAYBOOK):** list the installed skills, pick the **smallest set** that
  fits the request, tell the user in 1–2 lines what is used and not used, then start.
  - Do not bring every skill in.
  - Default: only the Thien-style pipeline (vedit).
  - `effects`, `mrtkeyword`, `polish.py` (`_Motion` variant), CapCut/`agent-desktop` only when the user asks or names them.
- **CapCut:** only when the user asks. Drive it with `agent-desktop`; use screenshot computer use only where there are no
  refs, because it is slow and token-heavy. Never buy Pro items, untick cloud sync, never share online.
- **Language:** reply in Vietnamese; docs and code comments are in English.

## 3. Install steps (the agent does them)

### 3.0 Choose folders and check the machine
- Let `SK` be the agent's skills folder:
  - Claude Code: `~/.claude/skills`;
  - Codex: `~/.agents/skills`;
  - other tools: a fixed folder, then point the tool's instructions at each `SKILL.md`.
- Choose three folders, preferring the drive with the most free space (~10 GB needed):
  - `MODELS` for models and venvs (original machine: `E:/vedit-models`);
  - `WORK` for work folders (original machine: `E:/vedit-work`);
  - `OUT` for finished videos (original machine: `E:/AI Builder/Claude Edit Video`).
  - If unclear, ask the user **one question**: where should finished videos be saved.
- Set persistent environment variables (Windows: `setx`; Mac/Linux: `~/.zshrc` or `~/.bashrc`):
  `VEDIT_MODELS=MODELS`, `VEDIT_WORK=WORK`, `VEDIT_OUT=OUT`, `PYTHONUTF8=1`.
  - If the system drive is full, also set for heavy commands `TMP=TEMP=WORK/tmp`, `HF_HOME=MODELS/hf`,
    `PIP_CACHE_DIR=MODELS/pip-cache`, `npm_config_cache=MODELS/npm-cache`.
  - Emoji on Mac/Linux: set `VEDIT_EMOJI_FONT` (Mac: `/System/Library/Fonts/Apple Color Emoji.ttc`).
- Required software (install if missing):
  - Windows: `winget install Gyan.FFmpeg Git.Git Python.Python.3.11 OpenJS.NodeJS.LTS`;
  - Mac: `brew install ffmpeg git python@3.11 node`.
  - Python ≥ 3.10 and Node ≥ 18 (Node is for mrtkeyword and YouTube downloads).

### 3.1 vedit + house style
```bash
git clone https://github.com/onetwothird/vedit.git "$SK/vedit"
cd "$SK/vedit" && git checkout 605a3a99ddd138c1a7cab28f20ead216d5a77a6a
python -m pip install -e ".[all]"        # or: python -m pip install -r requirements.txt
python -m pip install "yt-dlp[default]"   # YouTube/TikTok/Facebook links (pipeline.py fetch; YouTube needs Node.js)
```
1. Extract every `<!-- FILE: vedit/... -->` block at the end of this file to `"$SK/vedit/..."`, verbatim. The
   extraction script is in section 5.
2. Apply the patch inside the vedit folder:
   - run `git apply house/vedit-local.patch`;
   - keep the patched copies: `mkdir -p house/patched && cp scripts/{captions,edl,render}.py house/patched/`.
   - If `git apply` fails because the repo changed: read the patch and apply it by hand. It is short; each hunk states its intent.
3. Insert this paragraph into `"$SK/vedit/SKILL.md"`, just below the intro (before "## Pick the workflow"):
   > **House style (this user):** for Vietnamese talking-head videos, follow `SKILL/styles/thien-talking-head-vn.md` (tight jump cuts with alternating zoom, Anton yellow section headers, center keyword pop-ups with icons, Montserrat white captions with yellow active word, infographic for numbers, quiet lo-fi + pop/whoosh SFX). Read it before editing; analyze with `--language vi`. **Workflow for this user's videos: follow `SKILL/house/PLAYBOOK.md`** (one `project.json` per video, run by `house/pipeline.py`: new → analyze → plan → all → check → done). Terms: `SKILL/house/GLOSSARY.md`.
4. Download the Whisper model in advance:
   ```bash
   python "$SK/vedit/scripts/vedit.py" doctor
   python -c "from faster_whisper import WhisperModel; WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')"
   ```
   Run the second command with `HF_HOME=MODELS/hf`. (If mrtkeyword is installed, its copy can be linked instead.)
5. Open `house/PLAYBOOK.md` and update the "This machine" section for the new machine (drives, folders, GPU).

### 3.2 effects
```bash
git clone https://github.com/Vibha-Ramprakash/claude-video-effects.git "$SK/effects"
cd "$SK/effects" && git checkout 60840acc7e126a5e34068276a23e912ec4c8c34c && rm -rf .git
```
- **Mac/Linux:** run `bash scripts/setup.sh` and wait for `READY`.
- **Windows:**
  ```bash
  python -m venv MODELS/effects-venv
  MODELS/effects-venv/Scripts/python -m pip install -r requirements.txt
  ```
  Then create a junction: `mklink /J "%SK%\effects\.venv" "MODELS\effects-venv"`.
- Insert a "## This machine — read first" section at the top of effects' `SKILL.md` (just below the title) saying:
  - **use this skill only when Step 0 in the PLAYBOOK selects it** (the user names it or asks for that kind of job); never add it to every video;
  - the venv's python path; the venv is installed, so do not re-run setup.sh;
  - always `export PYTHONUTF8=1` (Windows raises cp1252 errors without it);
  - take word timings from vedit's transcript (`vi`/`large-v3-turbo`) instead of `words.py`;
  - **apply effects to the clean cut without text**, only 2–4 effects per 1–2 min video;
  - general rules: `vedit/house/PLAYBOOK.md`.

### 3.3 mrtkeyword
```bash
git clone https://github.com/Phucanh-MRT/mrtkeyword.git MODELS/mrtkeyword-pkg
cd MODELS/mrtkeyword-pkg && git checkout 6b5da2607dbf4686a9cd52f56d712c079fe33f0c
```
- **Windows with a roomy system drive:** run `CAI-DAT.bat` (Vietnamese for "install"). It installs and links the skill
  into Claude Code and Codex.
- **Full system drive, or Mac:** do it by hand as on the original machine. `SKM = MODELS/mrtkeyword-pkg/mrtkeyword`.
  1. Create the venv and install libraries:
     ```bash
     python -m venv SKM/tools/.venv
     SKM/tools/.venv/Scripts/python -m pip install faster-whisper soundfile numpy "opencv-python-headless<5"
     ```
     On Mac use `bin/python` instead of `Scripts/python`.
  2. Install torch:
     - no GPU, or an old GPU such as GTX 10xx: `pip install torch --index-url https://download.pytorch.org/whl/cpu`;
     - a recent NVIDIA GPU: use the `cu126` index.
  3. Person-matting model: download `https://github.com/PeterL1n/RobustVideoMatting/releases/download/v1.0.0/rvm_mobilenetv3_fp32.torchscript` to `SKM/tools/models/rvm/`.
  4. Whisper: run `WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')` with `HF_HOME=SKM/tools/models/hf`.
  5. Remotion: in `SKM/template` run `npm install --no-audit --no-fund`, then `npx remotion browser ensure`.
  6. Link the skill:
     - Windows: `mklink /J "%SK%\mrtkeyword" "SKM"`;
     - Mac: `ln -s SKM "$SK/mrtkeyword"`.
- Insert into `SKM/SKILL.md`, just before "## Quy trình" (Workflow), a section "## This machine — read first" with:
  - **use this skill only when Step 0 in the PLAYBOOK selects it** (the user names it or asks for that kind of job); never add it to every video;
  - the package path, and that `CAI-DAT.bat` must not be re-run after a manual install;
  - env vars when running: `PYTHONUTF8`, `TMP`, `npm_config_cache`;
  - folders: projects in WORK; finished files copied to `OUT/<Name>_9x16_MRT.mp4` with `_cover.png` and `_caption.md`;
  - measured CPU speed: transcription ~4 min for the first 25 s (model load included); render ~7× the video length;
  - choosing the best parts: the skill **does not choose**. The agent reads the transcript, picks parts for 1–2 min and
    removes the rest with `prep_input.py --remove-words a-b,c-d`. Alternative: cut a clean 9:16 with vedit and run with `--no-cut`;
  - general rules: `vedit/house/PLAYBOOK.md`.

### 3.4 agent-desktop (driving CapCut and desktop apps)
```bash
mkdir -p MODELS/agent-desktop && cd MODELS/agent-desktop && npm install --no-audit --no-fund agent-desktop@1.3.1
```
- The npm package ships binaries for every OS with `.sha256` files. The postinstall script only downloads from the
  vercel-labs GitHub release and verifies checksums.
- Windows:
  - copy `node_modules/agent-desktop/bin/agent-desktop-win32-x64.exe` to `MODELS/agent-desktop/agent-desktop.exe` and
    check the sha256 against the `.sha256` file;
  - no permission grant needed.
- Mac:
  - use `node_modules/.bin/agent-desktop`, or `brew install agent-desktop`;
  - run `agent-desktop permissions --guide` to grant Accessibility (the user clicks the grant).
- Get the skill:
  ```bash
  git clone --depth 1 https://github.com/vercel-labs/agent-desktop.git TMP/ad
  cd TMP/ad && git fetch --depth 1 origin ce2ddf07226346818de2a1c6bae9869cfad142df && git checkout ce2ddf07226346818de2a1c6bae9869cfad142df
  ```
  Copy `skills/agent-desktop` and the platform skill (`skills/agent-desktop-windows`, `-macos` or `-linux`) into `$SK/`.
  Alternative: `agent-desktop skills get desktop` and `skills get platform` print the matching guides.
- Insert a "## This machine — read first" section at the top of `$SK/agent-desktop/SKILL.md` with:
  - **use this skill only when Step 0 in the PLAYBOOK selects it** (the user names it or asks for that kind of job); never add it to every video;
  - the binary path;
  - headless by default; `type`, `right-click`, `double-click` need `--headed`, so prefer `set-value`;
  - a minimised window needs `restore` first;
  - Electron/CEF apps need `--timeout-ms`; CapCut 9.9 exposes no UIA tree, so agent-desktop only launches/restores/closes
    it and work inside CapCut uses computer use;
  - **prefer agent-desktop over screenshot computer use** for CapCut and dialogs; use screenshots only for timeline/canvas parts without refs.
- Check: `agent-desktop status` and `agent-desktop list-windows`.

### 3.4b fast-anything (speeding up code projects; optional for video)
- Repo github.com/EL4CTEO/fast-anything, commit `53161c9c9351e90c8fff2fcd8eb2bc31b0b79ef0`, CLI v0.9.0 (newest on npm at packing time).
- Install the CLI: in `E:/dev-tools/fast-anything` run `npm i @el4cteo/fast-anything@0.9.0`.
- Copy `skills/fast-anything/SKILL.md` to `~/.claude/skills/fast-anything/` and add a "This machine" section with the
  exe path and "use proactively in any project when something is slow".
- Install Rust only when a port is really needed (ask the user first). Install it on E: with the GNU toolchain.
- Method:
  1. `scan` with a real workload;
  2. cheapest fix first (numpy, scipy, caching…);
  3. prove identical output by replaying recorded calls;
  4. report before/after for the whole app.

### 3.5 Memory
- Save the preferences in section 2 to the tool's long-term memory:
  - Claude Code: memory or CLAUDE.md;
  - Codex: AGENTS.md.
- Add one line: "Video editing → read `~/.claude/skills/vedit/house/PLAYBOOK.md` first and do Step 0 (choose the
  fitting skills, not all of them)."

### 3.6 Verify, then report to the user
1. `python "$SK/vedit/house/pipeline.py"` prints its help.
2. `python "$SK/vedit/house/polish.py" -h` runs; `python "$SK/vedit/house/sfxlib.py" --list` prints 29 sounds.
   If the fonts differ from the original machine, re-run the libass calibration (described at the top of `layout.py`)
   and adjust `ASS_EM / GLYPH_DY / GLYPH_HALF` if needed.
3. effects: `PYTHONUTF8=1 <venv python> "$SK/effects/scripts/fx.py" --help`.
4. mrtkeyword: `<venv python> SKM/scripts/suggest.py -h`.
5. If a sample video is available, run 10–20 s through each skill and give the user the output paths.
6. Tell the user (in Vietnamese): what was installed, where, how much disk it uses, and any command that still fails.

## 4. Skill summary (quick read; details in the PLAYBOOK and style guide below)

### 4.0 Choose skills first
See the "Step 0" table at the top of the PLAYBOOK (embedded below). Use only the skills each job needs.

### 4.1 Default process for one talking-head video
Run `pipeline.py` in the order `new → analyze → (write project.json) → plan → all (runs qa) → check → done`:
- Read the whole transcript, choose `ranges` in story order with the hook first, ~90–100 s in total.
- Split into `sections` (yellow headers); one `keywords` entry every ~4–5 s; `pills` for spoken lists; `cards` for numbers.
- For clips marked `NO FACE`, look at the frame and set `crop`; blurry hand close-ups go into `no_zoom`.
- `plan` removes fillers (ờ, ừm, a lone "à", stutters) and pauses over 0.25 s; extra words to remove go in `drop`.
- `build` runs the layout guard R1–R8:
  - one keyword at a time;
  - nothing over the header, captions, pills or face;
  - fits 80 % of the width;
  - keeps the bottom 16 % free for TikTok UI;
  - sounds ≥ 0.3 s apart.
  Results in `layout_report.txt`.
- Each keyword gets a meaning SFX automatically (money → cash, health → heartbeat, risk → alarm…). Ambience is declared in `ambience`.
- `qa` must PASS, then check the contact sheet by eye: face not cut, captions spelled right. Then `done` deletes the work folder.

### 4.2 Order when the user wants many effects
1. Cut a clean 9:16 version without text.
2. Add effects with **effects** (2–4).
3. Add header, keywords, captions and music with vedit.
4. If the user wants: `polish.py` for the `_Motion` version: whip at section changes, slow push-in, shake on keywords, progress bar.

### 4.2b Long video / link → several shorts (method learned from AutoClip)
- For a link run `pipeline.py fetch URL Name`.
- Read the transcript and follow 4 steps:
  1. an outline that covers all content;
  2. cut points at natural boundaries (20–60 s per short);
  3. score 0–1 on four criteria: information value, emotion, shareability, completeness;
  4. take the 3–5 best segments, one project each.
- Each short gets `_publish.md`: faithful, non-clickbait titles ≤ 60 characters; caption and hashtags; thumbnail.
- Install the AutoClip app only if the user wants its GUI and has an API key: `claude mcp add autoclip -- uvx autoclip-mcp`.

### 4.3 mrtkeyword as the alternative
Use it when the user wants the "TikTok keyword" look (orange background, Montserrat Black) or has only a voice file.
Never mix the two text systems in one video.

### 4.4 Thien style values
| Element | Value |
|---|---|
| Header | Anton 150, yellow `#FFD400` |
| Keyword | Anton 215 (the guard shrinks it if needed), yellow; blue `#1E90FF` for contrast; 3D emoji on the right; just below the captions |
| Captions | Montserrat ExtraBold, white, spoken word in yellow, 2–3 words at a time |
| Alternating zoom | 1.0 ↔ 1.15 |
| Section change | white flash + whoosh + low impact |
| Keyword SFX | meaning SFX (sfxlib); pills = rising bubbles |
| Pacing | pauses ≤ 0.25 s, fillers removed |
| Music | synthesized lo-fi, volume 0.09, ducking |
| Colour | contrast 1.06, saturation 1.12 |
| Loudness | −14 LUFS |

## 5. File extraction script (run after saving this .md on the new machine)
```python
import re, sys, pathlib
md = pathlib.Path(sys.argv[1]).read_text(encoding="utf-8")
root = pathlib.Path(sys.argv[2]).expanduser()          # = SK (skills folder)
for path, body in re.findall(r"(?m)^<!-- FILE: ([^\n]+?) -->\n`{5}[a-z]*\n(.*?)\n`{5}$", md, re.S):
    dst = root / path
    dst.parent.mkdir(parents=True, exist_ok=True)
    dst.write_text(body + "\n", encoding="utf-8")
    print("wrote", dst)
```
Save it as `extract.py` and run `python extract.py VIDEO-SKILLS-KIT.md ~/.claude/skills` **after** cloning vedit in step 3.1.

---

## 6. Embedded files (recreate verbatim)
`````


### `vedit/house/make_kit.py`
<!-- FILE: vedit/house/make_kit.py -->
`````python
"""Rebuild VIDEO-SKILLS-KIT.md: one self-contained file another agent can use to reinstall every video skill.

  python make_kit.py [OUT.md]      (default: $VEDIT_OUT/VIDEO-SKILLS-KIT.md)

Header text lives in KIT_HEADER.md; the house files below are embedded verbatim. Run again after changing any of them.
"""
import datetime
import os
import sys
from pathlib import Path

F = "`" * 5  # fence
HOUSE = Path(__file__).resolve().parent
SKILLS = HOUSE.parents[1]  # ~/.claude/skills
FILES = [  # (path under the skills folder, fence language)
    ("vedit/house/PLAYBOOK.md", "markdown"),
    ("vedit/house/GLOSSARY.md", "markdown"),
    ("vedit/house/LICENSE", "text"),
    ("vedit/styles/thien-talking-head-vn.md", "markdown"),
    ("vedit/house/pipeline.py", "python"),
    ("vedit/house/polish.py", "python"),
    ("vedit/house/gfx.py", "python"),
    ("vedit/house/lofi.py", "python"),
    ("vedit/house/layout.py", "python"),
    ("vedit/house/qa.py", "python"),
    ("vedit/house/sfxlib.py", "python"),
    ("vedit/house/project.template.json", "json"),
    ("vedit/house/examples/ca-phe-honey.project.json", "json"),
    ("vedit/house/vedit-local.patch", "diff"),
    ("vedit/house/KIT_HEADER.md", "markdown"),
    ("vedit/house/make_kit.py", "python"),
]


def main():
    out = Path(sys.argv[1] if len(sys.argv) > 1 else Path(os.environ.get("VEDIT_OUT", "E:/AI Builder/Claude Edit Video")) / "VIDEO-SKILLS-KIT.md")
    head = (HOUSE / "KIT_HEADER.md").read_text(encoding="utf-8").replace("{DATE}", datetime.date.today().isoformat())
    parts = [head]
    for rel, lang in FILES:
        body = (SKILLS / rel).read_text(encoding="utf-8").rstrip("\n")
        assert F not in body, rel
        parts.append(f"\n### `{rel}`\n<!-- FILE: {rel} -->\n{F}{lang}\n{body}\n{F}\n")
    out.write_text("\n".join(parts), encoding="utf-8")
    print(f"wrote {out} ({out.stat().st_size // 1024} KB, {len(FILES)} files)")


if __name__ == "__main__":
    main()
`````
