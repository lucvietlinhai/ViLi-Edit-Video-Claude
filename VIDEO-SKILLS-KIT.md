# VIDEO SKILLS KIT: cài lại toàn bộ bộ kỹ năng edit video "Clips của Thiên"

> **Gửi cho agent (Claude Code, Codex, Cursor…):** đây là file cài đặt. Đọc hết file, rồi **tự làm toàn bộ mục 3**
> mà không bắt user gõ lệnh. Trả lời user bằng tiếng Việt, ngắn gọn.
> Các khối `<!-- FILE: … -->` ở cuối file là mã nguồn và tài liệu cần tạo lại **nguyên văn**.
>
> Đóng gói ngày 2026-12-01 từ máy gốc (Windows 10, Claude Code). Kit này tự tạo lại được bằng
> `python ~/.claude/skills/vedit/house/make_kit.py`.

## 1. Kit này gồm gì

| Thành phần | Nguồn | Vai trò |
|---|---|---|
| **vedit** (skill gốc) | `https://github.com/onetwothird/vedit` @ `605a3a99ddd138c1a7cab28f20ead216d5a77a6a` | Bộ dựng video bằng EDL và ffmpeg: whisper, cắt, phụ đề ASS, overlay, nhạc |
| **vedit/house** (tự viết) | nhúng trong file này | Quy trình và style "Clips của Thiên": `pipeline.py`, `layout.py` (chống chữ chồng/đè mặt), `qa.py` (kiểm tra trên khung hình thật), `sfxlib.py` (29 âm thanh tự tổng hợp), `polish.py`, `gfx.py`, `lofi.py`, PLAYBOOK, template, ví dụ |
| **vedit/styles/thien-talking-head-vn.md** (tự viết) | nhúng | Style guide phân tích từ video mẫu |
| **vedit-local.patch** (tự viết) | nhúng | Vá `scripts/captions.py`, `edl.py`, `render.py`. Text overlay nhận thêm font/xy/pop/outline/shadow/fade/layer, image overlay nhận xy/pop, transition `whip` có thêm `after_clips` |
| **effects** | `https://github.com/Vibha-Ramprakash/claude-video-effects` @ `60840acc7e126a5e34068276a23e912ec4c8c34c` | 51 hiệu ứng bám mặt (YuNet + MediaPipe): orbit, spotlight, liquid-glass-graph, lean-in, checklist… |
| **mrtkeyword** | `https://github.com/Phucanh-MRT/mrtkeyword` @ `6b5da2607dbf4686a9cd52f56d712c079fe33f0c` | Dựng tự động A→Z bằng Remotion, 62 hiệu ứng "keyword", phụ đề, SFX, ảnh bìa, caption |
| **agent-desktop** | npm `agent-desktop@1.3.1` + skill từ `https://github.com/vercel-labs/agent-desktop` @ `ce2ddf07226346818de2a1c6bae9869cfad142df` | Điều khiển app desktop (CapCut, Explorer, hộp thoại) qua cây accessibility: JSON + ref, không cần ảnh chụp |

Chỉ clone đúng 4 nguồn trên. Trước khi chạy mã của repo, đọc nhanh để chắc nó không gửi dữ liệu ra ngoài.
Ở bản đã kiểm, cả 3 repo video chỉ gọi ffmpeg/ffprobe, Whisper, Remotion trên máy; mạng chỉ dùng lúc cài để tải thư viện và model.

## 2. Sở thích của user (áp dụng mặc định, không hỏi lại)

- **Video:** dọc **9:16, 1080×1920, 30fps**, khung luôn bám người nói.
- **Độ dài:** **1–2 phút** (mục tiêu 90–100 s). Chỉ lấy nội dung hay nhất, kể thành chuyện, mở đầu bằng **hook**.
- **Dung lượng nhỏ mà vẫn đẹp:** H.264 CRF 21, preset slow, khoảng 6 Mbps.
- **Tiếng Việt:** whisper `--language vi`, model `large-v3-turbo` (nhanh và đúng hơn `medium` trên CPU). Sửa chính tả phụ đề, nhất là tên riêng.
- **Duyệt:** **không cần bản nháp**. Agent tự kiểm bằng contact sheet rồi xuất bản cuối luôn.
- **Thư mục:** thành phẩm vào thư mục OUT riêng (máy gốc: `E:\Claude Edit Video`), đặt tên `<Ten>_9x16.mp4` kèm `.srt`. Không đụng các file khác trong OUT.
- **Dọn dẹp:** làm xong thì báo đường dẫn, độ dài trước/sau, dung lượng, các phần đã chọn. Có video kết quả + QA PASS thì **tự xoá thư mục làm việc** bằng `pipeline.py done WORK` (không hỏi lại).
- **Chọn skill trước khi làm (Bước 0 trong PLAYBOOK):** liệt kê skill đang có, chọn **bộ nhỏ nhất** hợp với yêu cầu, báo user 1–2 dòng "dùng gì, không dùng gì", rồi làm luôn.
  - Không đem mọi skill vào dùng.
  - Mặc định: chỉ pipeline "Clips của Thiên" (vedit).
  - `effects`, `mrtkeyword`, `polish.py` (bản `_Motion`), CapCut/`agent-desktop` chỉ dùng khi user yêu cầu hoặc gọi tên.
- **CapCut:** chỉ dùng khi user yêu cầu. Điều khiển bằng `agent-desktop`, phần không có ref mới dùng computer use (ảnh chụp), vì cách này chậm và tốn token. Không mua mục Pro, bỏ tick đồng bộ cloud, không chia sẻ lên mạng.

## 3. Các bước cài (agent tự làm)

### 3.0 Chọn thư mục và kiểm tra máy
- Gọi `SK` là thư mục skills của công cụ:
  - Claude Code: `~/.claude/skills`;
  - Codex: `~/.agents/skills`;
  - công cụ khác: một thư mục cố định, rồi trỏ hướng dẫn của công cụ tới các `SKILL.md`.
- Chọn 3 thư mục, ưu tiên ổ còn nhiều chỗ (cần khoảng 10 GB):
  - `MODELS` cho model và venv (máy gốc: `E:/vedit-models`);
  - `WORK` cho file làm việc (máy gốc: `E:/vedit-work`);
  - `OUT` cho thành phẩm (máy gốc: `E:/Claude Edit Video`).
  - Không rõ thì hỏi user **một câu**: muốn lưu video thành phẩm ở đâu.
- Đặt biến môi trường lâu dài (Windows: `setx`; Mac/Linux: `~/.zshrc` hoặc `~/.bashrc`):
  `VEDIT_MODELS=MODELS`, `VEDIT_WORK=WORK`, `VEDIT_OUT=OUT`, `PYTHONUTF8=1`.
  - Nếu ổ hệ thống đầy, khi chạy lệnh nặng đặt thêm `TMP=TEMP=WORK/tmp`, `HF_HOME=MODELS/hf`, `PIP_CACHE_DIR=MODELS/pip-cache`, `npm_config_cache=MODELS/npm-cache`.
  - Emoji trên Mac/Linux: đặt `VEDIT_EMOJI_FONT` (Mac: `/System/Library/Fonts/Apple Color Emoji.ttc`).
- Phần mềm cần có (thiếu thì tự cài):
  - Windows: `winget install Gyan.FFmpeg Git.Git Python.Python.3.11 OpenJS.NodeJS.LTS`;
  - Mac: `brew install ffmpeg git python@3.11 node`.
  - Cần Python ≥ 3.10 và Node ≥ 18. Node chỉ dùng cho mrtkeyword.

### 3.1 vedit + house style
```bash
git clone https://github.com/onetwothird/vedit.git "$SK/vedit"
cd "$SK/vedit" && git checkout 605a3a99ddd138c1a7cab28f20ead216d5a77a6a
python -m pip install -e ".[all]"        # hoặc: python -m pip install -r requirements.txt
python -m pip install "yt-dlp[default]"   # nhận link YouTube/TikTok/Facebook (pipeline.py fetch; cần Node.js cho YouTube)
```
1. Tách mọi khối `<!-- FILE: vedit/... -->` ở cuối file này ra `"$SK/vedit/..."`, giữ nguyên văn. Có thể dùng script tách ở mục 5.
2. Áp bản vá trong thư mục vedit:
   - chạy `git apply house/vedit-local.patch`;
   - lưu bản đã vá: `mkdir -p house/patched && cp scripts/{captions,edl,render}.py house/patched/`.
   - Nếu `git apply` lỗi vì repo đã đổi: đọc patch và sửa tay. Patch ngắn, mỗi hunk có ghi ý định.
3. Chèn đoạn sau vào `"$SK/vedit/SKILL.md"`, ngay dưới đoạn mở đầu (trước "## Pick the workflow"):
   > **House style (this user):** for Vietnamese talking-head videos, follow `SKILL/styles/thien-talking-head-vn.md` (tight jump cuts with alternating zoom, Anton yellow section headers, center keyword pop-ups with icons, Montserrat white captions with yellow active word, infographic for numbers, quiet lo-fi + pop/whoosh SFX). Read it before editing; analyze with `--language vi`. **Workflow for this user's videos: follow `SKILL/house/PLAYBOOK.md`** (one `project.json` per video, run by `house/pipeline.py`: new → analyze → plan → all → check).
4. Tải trước model whisper:
   ```bash
   python "$SK/vedit/scripts/vedit.py" doctor
   python -c "from faster_whisper import WhisperModel; WhisperModel('medium', device='cpu', compute_type='int8')"
   ```
   Lệnh thứ hai chạy với `HF_HOME=MODELS/hf`.
5. Mở `house/PLAYBOOK.md`, sửa mục "Lưu ý máy này" theo máy mới (ổ đĩa, thư mục, GPU).

### 3.2 effects
```bash
git clone https://github.com/Vibha-Ramprakash/claude-video-effects.git "$SK/effects"
cd "$SK/effects" && git checkout 60840acc7e126a5e34068276a23e912ec4c8c34c && rm -rf .git
```
- **Mac/Linux:** chạy `bash scripts/setup.sh`, chờ in ra `READY`.
- **Windows:**
  ```bash
  python -m venv MODELS/effects-venv
  MODELS/effects-venv/Scripts/python -m pip install -r requirements.txt
  ```
  Sau đó tạo junction: `mklink /J "%SK%\effects\.venv" "MODELS\effects-venv"`.
- Chèn vào đầu `SKILL.md` của effects (ngay dưới tiêu đề) một mục "## This machine — read first". Mục này ghi:
  - **chỉ dùng skill này khi Bước 0 trong PLAYBOOK chọn nó** (user gọi tên hoặc yêu cầu đúng loại việc), không tự thêm vào mọi video;
  - đường dẫn python của venv; venv đã cài nên đừng chạy lại setup.sh;
  - luôn `export PYTHONUTF8=1` (Windows báo lỗi cp1252 nếu thiếu);
  - lấy thời điểm từng từ bằng transcript của vedit (`vi`/`medium`) thay vì `words.py`;
  - **áp effects lên bản cắt sạch chưa in chữ**, chỉ 2–4 hiệu ứng cho mỗi video 1–2 phút;
  - quy tắc chung xem `vedit/house/PLAYBOOK.md`.

### 3.3 mrtkeyword
```bash
git clone https://github.com/Phucanh-MRT/mrtkeyword.git MODELS/mrtkeyword-pkg
cd MODELS/mrtkeyword-pkg && git checkout 6b5da2607dbf4686a9cd52f56d712c079fe33f0c
```
- **Windows, ổ hệ thống còn nhiều chỗ:** chạy `CAI-DAT.bat`. File này tự cài và tự gắn skill vào Claude Code lẫn Codex.
- **Ổ hệ thống đầy, hoặc Mac:** làm tay như máy gốc. `SKM = MODELS/mrtkeyword-pkg/mrtkeyword`.
  1. Tạo venv và cài thư viện:
     ```bash
     python -m venv SKM/tools/.venv
     SKM/tools/.venv/Scripts/python -m pip install faster-whisper soundfile numpy "opencv-python-headless<5"
     ```
     Mac dùng đường dẫn `bin/python` thay cho `Scripts/python`.
  2. Cài torch:
     - không có GPU, hoặc GPU đời cũ như GTX 10xx: `pip install torch --index-url https://download.pytorch.org/whl/cpu`;
     - có NVIDIA đời mới: dùng index `cu126`.
  3. Tải model tách người: tải `https://github.com/PeterL1n/RobustVideoMatting/releases/download/v1.0.0/rvm_mobilenetv3_fp32.torchscript` về `SKM/tools/models/rvm/`.
  4. Tải Whisper: chạy `WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')` với `HF_HOME=SKM/tools/models/hf`.
  5. Cài Remotion: trong `SKM/template` chạy `npm install --no-audit --no-fund`, rồi `npx remotion browser ensure`.
  6. Gắn skill:
     - Windows: `mklink /J "%SK%\mrtkeyword" "SKM"`;
     - Mac: `ln -s SKM "$SK/mrtkeyword"`.
- Chèn vào `SKM/SKILL.md`, ngay trước "## Quy trình", mục "## Máy này — đọc trước" với các ý sau:
  - **chỉ dùng skill này khi Bước 0 trong PLAYBOOK chọn nó** (user gọi tên hoặc yêu cầu đúng loại việc), không tự thêm vào mọi video;
  - Đường dẫn gói, và ghi rõ đừng chạy lại `CAI-DAT.bat` nếu đã cài tay.
  - Biến env khi chạy: `PYTHONUTF8`, `TMP`, `npm_config_cache`.
  - Thư mục: dự án ở `OUT = WORK`; thành phẩm chép vào `OUT/<Ten>_9x16_MRT.mp4` cùng `_cover.png` và `_caption.md`.
  - Tốc độ đo được trên CPU: nghe lời khoảng 4 phút cho 25 s đầu (kể cả nạp model); render khoảng 7× thời lượng video.
  - Chọn đoạn hay: skill **không tự chọn**. Agent đọc transcript, chọn đoạn hay để ra 1–2 phút, rồi bỏ phần còn lại bằng `prep_input.py --remove-words a-b,c-d`. Cách khác: cắt bản 9:16 sạch bằng vedit rồi chạy với `--no-cut`.
  - Quy tắc chung xem `vedit/house/PLAYBOOK.md`.

### 3.4 agent-desktop (điều khiển CapCut và app desktop)
```bash
mkdir -p MODELS/agent-desktop && cd MODELS/agent-desktop && npm install --no-audit --no-fund agent-desktop@1.3.1
```
- Gói npm chứa sẵn file chạy cho mọi hệ điều hành, kèm file `.sha256`. Script postinstall chỉ tải từ GitHub release của vercel-labs và có kiểm checksum.
- Windows:
  - chép `node_modules/agent-desktop/bin/agent-desktop-win32-x64.exe` thành `MODELS/agent-desktop/agent-desktop.exe`, kiểm sha256 khớp file `.sha256`;
  - không cần cấp quyền.
- Mac:
  - dùng `node_modules/.bin/agent-desktop`, hoặc `brew install agent-desktop`;
  - chạy `agent-desktop permissions --guide` để cấp quyền Accessibility (user tự bấm cấp).
- Lấy skill:
  ```bash
  git clone --depth 1 https://github.com/vercel-labs/agent-desktop.git TMP/ad
  cd TMP/ad && git fetch --depth 1 origin ce2ddf07226346818de2a1c6bae9869cfad142df && git checkout ce2ddf07226346818de2a1c6bae9869cfad142df
  ```
  Chép `skills/agent-desktop` và skill nền tảng (`skills/agent-desktop-windows`, `-macos` hoặc `-linux`) vào `$SK/`.
  Cách khác: `agent-desktop skills get desktop` và `skills get platform` in ra hướng dẫn đúng phiên bản.
- Chèn vào đầu `$SK/agent-desktop/SKILL.md` mục "## This machine — read first" với các ý:
  - **chỉ dùng skill này khi Bước 0 trong PLAYBOOK chọn nó** (user gọi tên hoặc yêu cầu đúng loại việc), không tự thêm vào mọi video;
  - đường dẫn file chạy;
  - mặc định headless; `type`, `right-click`, `double-click` cần `--headed`, nên ưu tiên `set-value`;
  - cửa sổ đang thu nhỏ thì chạy `restore` trước;
  - app Electron/CEF thì thêm `--timeout-ms`; riêng CapCut 9.9 không mở cây UIA, nên agent-desktop chỉ dùng để launch/restore, còn bên trong CapCut dùng computer use;
  - **ưu tiên agent-desktop hơn computer use bằng ảnh** cho CapCut và hộp thoại. Phần timeline/canvas không có ref thì mới dùng ảnh chụp.
- Kiểm tra: chạy `agent-desktop status` và `agent-desktop list-windows`.

### 3.4b fast-anything (tăng tốc dự án code; không bắt buộc cho video)
- Repo github.com/EL4CTEO/fast-anything, commit `c3e3dc5b5530ae158509b1208bafce6bc8d97643`, CLI v0.9.0.
- Cài CLI: trong `E:/dev-tools/fast-anything` chạy `npm i @el4cteo/fast-anything@0.9.0`.
- Chép `skills/fast-anything/SKILL.md` vào `~/.claude/skills/fast-anything/`, rồi thêm mục "This machine" ghi đường dẫn exe.
- Rust chỉ cài khi thật sự cần port (hỏi user trước). Cài lên E: với toolchain GNU.
- Phương pháp:
  1. `scan` với tải thật;
  2. sửa rẻ trước (numpy, scipy, cache…);
  3. chứng minh kết quả giống hệt bằng cách chạy lại các lần gọi đã ghi;
  4. báo trước/sau cho toàn app.

### 3.5 Ghi nhớ
- Lưu sở thích ở mục 2 vào bộ nhớ lâu dài của công cụ:
  - Claude Code: memory hoặc CLAUDE.md;
  - Codex: AGENTS.md.
- Ghi kèm một dòng: "Edit video → đọc `~/.claude/skills/vedit/house/PLAYBOOK.md` trước, làm Bước 0 (chọn skill phù hợp, không dùng hết)."

### 3.6 Kiểm tra rồi báo user
1. `python "$SK/vedit/house/pipeline.py"` in ra phần hướng dẫn.
2. `python "$SK/vedit/house/polish.py" -h` chạy được; `python "$SK/vedit/house/sfxlib.py" --list` in ra 29 âm.
   Font khác máy gốc thì chạy lại phép hiệu chỉnh libass (mô tả đầu `layout.py`) và sửa `ASS_EM / GLYPH_DY / GLYPH_HALF` nếu lệch.
3. Kiểm tra effects: `PYTHONUTF8=1 <venv python> "$SK/effects/scripts/fx.py" --help`.
4. Kiểm tra mrtkeyword: `<venv python> SKM/scripts/suggest.py -h`.
5. Có video mẫu thì chạy thử 10–20 s mỗi skill, rồi báo user đường dẫn kết quả.
6. Báo user: đã cài gì, ở đâu, chiếm bao nhiêu dung lượng, và lệnh nào còn lỗi (nếu có).

## 4. Tóm tắt kỹ năng (đọc nhanh; chi tiết nằm trong PLAYBOOK và style guide bên dưới)

### 4.0 Chọn skill trước
Xem bảng "Bước 0" ở đầu PLAYBOOK (nhúng bên dưới). Mỗi việc chỉ dùng skill cần thiết.

### 4.1 Quy trình mặc định cho một video quay người nói
Chạy với `pipeline.py` theo thứ tự `new → analyze → (viết project.json) → plan → all (tự chạy qa) → check`:
- Đọc hết transcript, chọn `ranges` theo thứ tự kể chuyện, hook đặt lên đầu, tổng khoảng 90–100 s.
- Chia video thành `sections` (header vàng); khoảng 4–5 s lại có một `keywords`; dùng `pills` khi người nói liệt kê; dùng `cards` cho số liệu.
- Clip nào ghi `NO FACE` thì xem frame rồi điền `crop`; cảnh cận tay bị mờ thì thêm vào `no_zoom`.
- `plan` tự cắt tiếng ậm ừ (ờ, ừm, à đứng riêng, từ lặp) và khoảng lặng trên 0,25 s; từ cần bỏ thêm thì ghi vào `drop`.
- `build` chạy layout guard R1–R8:
  - mỗi lúc chỉ 1 keyword;
  - không đè tiêu đề, phụ đề, pills hay mặt;
  - vừa 80% bề ngang;
  - chừa 16% đáy cho UI TikTok;
  - âm thanh cách nhau ≥ 0,3 s.
  Kết quả ghi ở `layout_report.txt`.
- Mỗi keyword tự có âm minh họa theo nghĩa (tiền → cash, sức khỏe → heartbeat, rủi ro → alarm…). Âm nền ngoại cảnh khai báo trong `ambience`.
- `qa` phải ra PASS, sau đó xem contact sheet bằng mắt: mặt không bị cắt, phụ đề đúng chính tả.

### 4.2 Thứ tự khi user muốn nhiều hiệu ứng
1. Cắt bản 9:16 sạch, chưa có chữ.
2. Thêm hiệu ứng bằng **effects** (2–4 cái).
3. Dùng vedit thêm header, keyword, phụ đề, nhạc.
4. Nếu user muốn: chạy `polish.py` để ra bản `_Motion`: whip ở chuyển đoạn, push-in chậm, rung khi keyword hiện, thanh tiến trình.

### 4.2b Video dài / link → nhiều short (phương pháp học từ AutoClip)
- Link thì chạy `pipeline.py fetch URL Ten`.
- Đọc transcript và làm theo 4 bước:
  1. dàn ý phủ kín nội dung;
  2. cắt mốc ở ranh giới tự nhiên (20–60 s mỗi short);
  3. chấm điểm 0–1 theo 4 tiêu chí: giá trị thông tin, cảm xúc, khả năng lan truyền, trọn vẹn;
  4. chọn 3–5 đoạn điểm cao nhất, mỗi đoạn là một project.
- Mỗi short kèm `_publish.md`: tiêu đề bám nội dung, không giật tít, ≤ 60 ký tự; caption và hashtag; ảnh bìa.
- App AutoClip chỉ cài khi user muốn tự bấm giao diện và có API key: `claude mcp add autoclip -- uvx autoclip-mcp`.

### 4.3 Dùng mrtkeyword thay thế
Dùng khi user muốn kiểu "TikTok keyword" (nền cam, Montserrat Black), hoặc chỉ có file giọng đọc. Không trộn chữ của hai hệ style trong cùng một video.

### 4.4 Thông số style Thiên
| Thành phần | Thông số |
|---|---|
| Header | Anton 150, vàng `#FFD400` |
| Keyword | Anton 215 (layout tự giảm nếu thiếu chỗ), vàng; xanh `#1E90FF` cho ý trái ngược; emoji 3D bên phải; ngay dưới phụ đề |
| Phụ đề | Montserrat ExtraBold, trắng, từ đang nói tô vàng, 2–3 từ mỗi lần |
| Zoom xen kẽ | 1.0 ↔ 1.15 |
| Chuyển đoạn | flash trắng + whoosh + impact trầm |
| SFX keyword | âm theo nghĩa (sfxlib), pill = bubble cao dần |
| Nhịp | khoảng lặng ≤ 0,25 s, cắt ậm ừ |
| Nhạc nền | lo-fi tự tổng hợp, volume 0.09, có ducking |
| Màu | contrast 1.06, saturation 1.12 |
| Âm lượng | −14 LUFS |

## 5. Script tách file (agent chạy sau khi lưu file .md này xuống máy)
```python
import re, sys, pathlib
md = pathlib.Path(sys.argv[1]).read_text(encoding="utf-8")
root = pathlib.Path(sys.argv[2]).expanduser()          # = SK (thư mục skills)
for path, body in re.findall(r"(?m)^<!-- FILE: ([^\n]+?) -->\n`{5}[a-z]*\n(.*?)\n`{5}$", md, re.S):
    dst = root / path
    dst.parent.mkdir(parents=True, exist_ok=True)
    dst.write_text(body + "\n", encoding="utf-8")
    print("wrote", dst)
```
Lưu script thành `extract.py` rồi chạy `python extract.py VIDEO-SKILLS-KIT.md ~/.claude/skills` **sau** khi clone vedit ở bước 3.1.

---

## 6. File nhúng (tạo lại nguyên văn)


### `vedit/house/PLAYBOOK.md`
<!-- FILE: vedit/house/PLAYBOOK.md -->
`````markdown
# Playbook: edit video talking-head của user theo style "Clips của Thiên"

Quy trình chuẩn rút ra từ lần edit đầu tiên (DSCF8085 → `Ca-phe-Honey_9x16.mp4`, user chấm 98%).
Style (màu, font, bố cục) xem `../styles/thien-talking-head-vn.md`. File này nói **làm thế nào**.

## Bước 0: chọn skill TRƯỚC khi làm (bắt buộc, mọi việc edit video)
Không đem mọi skill đang có vào dùng. Chọn **bộ nhỏ nhất** đáp ứng đúng yêu cầu.
1. **Xem skill đang có**: `ls ~/.claude/skills`, đối chiếu với danh sách skill hệ thống đang báo. Skill có thể đã được thêm hoặc bớt, nên không đoán theo trí nhớ.
2. **Đọc yêu cầu và xác định 3 điều**:
   - đầu vào: video quay thô, file giọng, ảnh kèm kịch bản, hay video đã xuất xong;
   - đầu ra: highlight 1–2 phút, nhiều short, chỉ cắt/phụ đề, hay làm video sẵn có sinh động hơn;
   - user có nhắc tên skill, hiệu ứng, CapCut, hay chữ "sinh động", "nhiều hiệu ứng" không.
3. **Chọn theo bảng**:

| Yêu cầu | Dùng | Không dùng (trừ khi user xin) |
|---|---|---|
| Video quay người nói → video 1–2 phút (**mặc định**) | `vedit` + `house/pipeline.py` (style Thiên) | effects, mrtkeyword, polish.py, CapCut/agent-desktop |
| Như trên, user muốn thêm hiệu ứng hoặc "sinh động hơn" | vedit pipeline + `effects` (2–4 hiệu ứng, áp lên bản cắt sạch) | mrtkeyword |
| Video đã xuất, muốn động hơn, không dùng CapCut | `polish.py` | dựng lại từ đầu |
| "Kiểu TikTok keyword", hiệu ứng từng câu, hoặc chỉ có file giọng đọc | `mrtkeyword` (một mình; video dài thì tự chọn ý hay để còn 1–2 phút) | chữ/header của style Thiên |
| User nhắc CapCut hoặc một app desktop | `agent-desktop`; computer use ảnh chụp chỉ cho phần không có ref | |
| Gọi đích danh (`/effects orbit`, `/mrtkeyword`, "dùng vedit") | đúng skill đó | phần còn lại |
| Video dài / podcast / livestream / **link YouTube** → nhiều short | `pipeline.py fetch` (nếu là link) + quy trình "Video dài → nhiều short" bên dưới, mỗi short dựng bằng pipeline | app AutoClip (chỉ khi user muốn tự bấm và có API key) |
| Ảnh + kịch bản, giọng AI | vedit story mode (D) | |
| Chỉ cắt khoảng lặng hoặc thêm phụ đề nhanh | `vedit auto` / `autocut` | mọi thứ khác |

4. **Báo user 1–2 dòng rồi làm luôn**, ví dụ: "Dùng: vedit (style Thiên). Không dùng effects/mrtkeyword vì bạn không yêu cầu thêm hiệu ứng."
   Chỉ hỏi lại (1 câu) khi có 2 hướng khác hẳn nhau và yêu cầu không cho biết nên chọn hướng nào.
5. **Bản phụ** (bản `_Motion`, `_CapCut`, `_MRT`) chỉ làm khi user xin. Có thể **gợi ý** ở cuối báo cáo, không tự làm.

## Quy tắc bắt buộc: bố cục, nhịp, âm thanh (thêm 2026-11-29, áp cho MỌI video)
Lý do: bản BaoHiem-KOC v1 có hai keyword chồng lên nhau ("YÊU THƯƠNG" và "BẢO VỆ" cách nhau 1 giây) và keyword đè cằm.
Pipeline **tự áp các quy tắc này**:
- `layout.py` chạy trong `build`, ghi lại các quyết định vào `layout_report.txt`.
- `qa.py` (`pipeline.py qa`) kiểm tra lại trên khung hình thật của video đã xuất.
- Không tắt hai bước này. Đọc báo cáo trước khi giao video.

**Bố cục chữ (layout.py: R1–R7)**
- **R1 · Mỗi lúc một keyword.**
  - Keyword trước còn hiện khi keyword sau tới thì keyword trước được rút ngắn, kết thúc 0,12 giây trước keyword sau.
  - Nếu còn dưới 1 giây thì **bỏ keyword sau**.
  - Khi viết `keywords`: cách nhau ≥ 2,5 giây; ý dồn dập thì dùng `pills` thay vì nhiều keyword.
- **R2 · Không đè.** Keyword không được nằm chung dải với:
  - tiêu đề;
  - dải phụ đề;
  - pills đang hiện;
  - **khung mặt** (từ tóc đến cằm, lấy từ bước `plan`, tính qua crop và zoom).

  Thứ tự vị trí thử: `y` riêng của keyword → ngay dưới phụ đề → ngay trên phụ đề → dưới tiêu đề (trên đầu) → 0,785 → 0,53.
  Ở mỗi vị trí, cỡ chữ được giảm dần 15 px, tới 150. Hết chỗ thì bỏ keyword.
- **R3 · Vừa khung.**
  - Chữ to (hoặc dòng nhỏ, lấy dòng rộng hơn) + emoji ≤ 80% bề ngang, đo bằng font Anton thật.
  - Cỡ chữ tự giảm tới 140. Vẫn tràn thì bỏ, cần rút chữ, ví dụ "KẾ HOẠCH TÀI CHÍNH" thành "TÀI CHÍNH".
  - Emoji đặt theo bề rộng chữ đo được, không bao giờ đè lên chữ.
  - Tiêu đề cũng tự giảm cỡ nếu tràn.
- **R4 · Phụ đề:** dùng một vị trí cho cả video, chọn trong 0,33 / 0,24 / 0,40 sao cho ít đè mặt nhất.
- **R5 · Tiêu đề và mặt:** clip zoom làm tóc chạm tiêu đề thì clip đó không zoom.
- **R6 · Pills:** nằm dưới dải phụ đề, trong vùng an toàn, xếp theo thứ tự đọc.
  - Không đủ dòng thì chạy cuốn chiếu: ô mới vào, ô cũ nhất ra, các ô còn lại dịch lên.
  - Keyword hiện ngay trước pills được rút ngắn để nhường chỗ.
- **R8 · Vùng an toàn TikTok/Reels/Shorts:** không gì nằm dưới 84% chiều cao, hay quá 90% bề ngang về bên phải (chỗ mô tả và nút tim, bình luận).
- **Hình học chữ:**
  - Đã hiệu chỉnh bằng cách render thật qua libass:
    - Anton `\fs` → bề rộng = PIL × 0,60;
    - chữ có dấu chiếm từ -0,37 đến +0,43 lần cỡ chữ quanh điểm neo.
  - Nếu đổi font thì đo lại bằng script `calib` (mô tả trong `layout.py`).
  - Khung mặt: hộp Haar (trán → cằm), nới 25% lên trên cho tóc, 3% xuống dưới.
  - Phụ đề được chạm 2% đáy khung mặt; keyword thì không.
- **R7 · Âm thanh:** cách nhau ít nhất 0,30 giây. Ưu tiên chuyển đoạn > âm theo nghĩa của keyword > pop/bubble.
- Viết `project.json`:
  - **không đặt `y` cho keyword** trừ khi có lý do; để guard tự chọn;
  - chữ to ≤ 12 ký tự (dài hơn sẽ bị thu nhỏ);
  - dòng nhỏ ≤ 20 ký tự.
- **Kiểm tra cuối luôn bằng mắt**: chạy `qa` rồi `check`, đọc ảnh. QA bắt được chữ chồng, đè mặt, ra vùng UI; mắt bắt được phần còn lại.

**Nhịp nói, cắt ậm ừ (`plan`)**
- Tự bỏ:
  - tiếng ậm ừ: ờ, ơ, ừ, ừm, ờm, ậm, um, uh…;
  - "à / thì / kiểu" khi đứng riêng giữa hai khoảng lặng;
  - từ lặp liền nhau ("là là");
  - từ ghi trong `"drop": [số_từ]`.

  `plan` in ra danh sách đã bỏ. Những từ bị kéo dài trên 0,9 giây được cảnh báo "⚠ kéo dài" và cần xem có thêm vào `drop` không.
- Khoảng lặng giữ lại tối đa **0,25 giây** (`style.max_pause`). Không gộp lại hai mảnh cách nhau quá khoảng này.
- Cạnh chỗ vừa cắt ậm ừ, dùng `pad` hẹp (0,03 / 0,05 giây) để tiếng không lọt lại. Mảnh dưới 1 giây giữ nguyên khung, không đổi zoom, để khỏi giật.

**Âm thanh minh họa (`sfxlib.py`, 29 âm, tự tổng hợp nên không vướng bản quyền)**
- **Chuyển đoạn:** whoosh + impact trầm. **Mở đầu:** impact.
- **Pills:** bubble1 → bubble3, cao dần. **Keyword:** pop nhỏ + **âm theo nghĩa**, tự chọn theo emoji hoặc từ:
  - 💰 / tiền → cash;
  - ❤️ / sức khỏe → heartbeat;
  - ⚠️ / rủi ro → alarm;
  - ⚡ / bất ngờ → glitch;
  - 🥇 / ưu tiên → sparkle;
  - ✅ / an tâm → success;
  - 😥 / quên → fail;
  - 🤔 / ? → question;
  - hôm nay → tick;
  - 📊 / kế hoạch → typing / riser;
  - 🏡 / gia đình → chime;
  - 🤝 / nền tảng → thud;
  - ☂️ / bảo vệ → impact.
- Ghi đè bằng `"sfx": "<tên>"`, `"sfx_volume"`. Xem danh sách: `python house/sfxlib.py --list`.
- **Âm nền ngoại cảnh:** `"ambience": [{"from": từ, "to": từ, "type": "rain|wind|birds|ocean|clock|heart", "volume": 0.15}]` (tối đa 12 giây, có fade). Keyword có emoji 🌧️ ❄️ 🌊 🌳 thì tự thêm âm nền ngắn.
- Từ điển chọn âm (`EMOJI_SFX`, `WORD_SFX`) nằm cuối `sfxlib.py`; dạy thêm từ mới ở đó.

## Yêu cầu mặc định của user (không cần hỏi lại)
- **9:16 1080×1920 30fps**, khung luôn bám người nói chính.
- **1–2 phút** (mục tiêu ~90–100s), chỉ lấy nội dung nổi bật nhất, kể thành một câu chuyện có hook.
- **Dung lượng nhỏ, chất lượng tốt**: H.264 CRF 21, preset slow (~6 Mbps, ~70 MB cho 1:37).
- Lưu vào **`E:\Claude Edit Video\<Tên>_9x16.mp4`** (+ `.srt`). Không đụng file khác trong thư mục đó.
- **Không cần duyệt bản nháp**: tự kiểm tra bằng contact sheet rồi xuất bản cuối luôn.
- **Xong là xoá thư mục làm việc** (user dặn 2026-12-01): khi video kết quả đã có, QA PASS và đã xem contact sheet → `python pipeline.py done WORK` (tự xoá `E:/vedit-work/<tên>`, kể cả file nguồn đã copy/tải về trong đó; file gốc của user ở chỗ khác không bị đụng). Không hỏi lại. Muốn sửa sau thì dựng lại từ file gốc (analyze ~1 phút). Bản `polish.py`/CapCut: chạy `done` sau khi bước cuối xong. Nếu user dặn "giữ lại" cho video đó thì không chạy.

## Lưu ý máy này
- Ổ **C: gần đầy (~2 GB)**: mọi thứ để trên E:. Model ở `E:/vedit-models` (`VEDIT_MODELS`), thư mục làm việc
  `E:/vedit-work/<tên>`. Khi chạy whisper, đặt `TMP=TEMP=E:/vedit-work/tmp`, `HF_HOME=E:/vedit-models/hf`.
- Python in tiếng Việt bị lỗi cp1252 → script đã có `sys.stdout.reconfigure(encoding="utf-8")`.
- Đường dẫn có dấu (vd `CLIPS CỦA THIÊN.mp4`): dùng glob hoặc Python, đừng `cp` trực tiếp.

## Các bước (CLI: `python ~/.claude/skills/vedit/house/pipeline.py ...`)

1. **`new SRC.mp4 Ten-Video`** → tạo `E:/vedit-work/Ten-Video/project.json` từ template.
2. **`analyze Ten-Video`** → whisper `vi`/`large-v3-turbo` (đo 2026-11-29 trên 58 s: nhanh hơn medium 1,5×, sai chữ 4,7% so với 5,5%). Model nằm ở `E:/vedit-models/large-v3-turbo` (junction tới bản của mrtkeyword).
   **Đọc hết** `src.edit/transcript.main.txt` + xem 1–2 tấm `frames/overview_*.jpg`.
3. **Viết `project.json`** (mẫu đầy đủ: `examples/ca-phe-honey.project.json`):
   - `fix`: `{số_từ: "chữ đúng"}` sửa lỗi whisper (dấu sai, từ nghe nhầm, tên riêng như "Honey").
     Chỉ cần sửa từ nằm trong đoạn được chọn (vì nó lên phụ đề).
   - `ranges`: các đoạn `[từ_đầu, từ_cuối]` **theo thứ tự kể chuyện** (được phép đảo thứ tự gốc).
     Đoạn đầu là **hook**: câu hỏi/ý tò mò nhất, kể cả khi nó nằm cuối video gốc.
     Cộng lại ~90–100s lời nói. Mỗi đoạn phải trọn câu, không cắt giữa ý.
   - `sections`: header vàng trên cùng, mỗi ý lớn một cái, `from` = từ bắt đầu đoạn đó (thường trùng đầu một range).
     Section đầu có `sub` (dòng phụ trắng). Giữa các section tự có flash trắng + whoosh.
   - `keywords`: 1 cái mỗi ~4–5s. `w` = số từ lúc nói, `big` 1–3 chữ IN HOA, `small` dòng nhỏ phía trên,
     `icon` emoji, `color` `"blue"` cho ý trái ngược / phủ định / nước-lạnh, còn lại vàng.
     Số liệu tách riêng thật to (`"size": 250–260`), chữ dài thì giảm (`"size": 180–190`).
     Không đặt `y` (layout guard tự chọn); cách nhau ≥ 2,5 giây; tuỳ chọn `sfx` (tên âm trong sfxlib).
   - `pills`: khi người nói liệt kê (sáng/trưa/chiều/tối, ưu/nhược). `items: [[w, "Text", "emoji"]]`, `until` = từ kết thúc.
   - `cards` (tuỳ chọn): infographic toàn màn hình cho so sánh số liệu.
4. **`plan Ten-Video`** → in danh sách clip cuối cùng (số clip, thời gian, cx, có/không thấy mặt).
   Clip ghi `NO FACE` (cận tay, sản phẩm, quay ngang) thì **phải xem frame** và điền `crop`:
   `{"số_clip": [cx, cy]}`; clip cận cảnh mà zoom bị mờ thì thêm vào `no_zoom`.
   Muốn xem frame nguồn: `vedit frames SRC --at T --grid` (mỗi vạch = 0.1).
5. **`all Ten-Video`** → build EDL → đồ hoạ/sfx/nhạc → render. Build báo cảnh báo nếu ngoài 60–120s.
5b. Vòng sửa lỗi: `build` → `assets` → `render --draft` → `qa`; xong thì `render` (bản cuối, slow) một lần.
6. **`qa Ten-Video`** (tự chạy cuối `all`) → phải ra `QA PASS`; FAIL thì đọc `qa_report.txt`, sửa, build lại.
   Đọc thêm `layout_report.txt` (keyword nào bị dời, rút ngắn hoặc bỏ).
   **`check Ten-Video 1 4 13 20 35 ...`** → chọn ~12 mốc (hook, mỗi header, mỗi pill, các clip `crop`),
   **Read** contact sheet và kiểm tra:
   - mặt không bị cắt (nhất là khi zoom 1.15)
   - chữ không đè mặt, không tràn mép
   - icon nằm cạnh keyword
   - phụ đề đúng chính tả
   Sửa `project.json` → chạy lại `build`/`assets`/`render` (clip cũ được cache).
7. Báo user:
   - đường dẫn mp4/srt, độ dài trước/sau, dung lượng;
   - các phần đã chọn và lý do (gạch đầu dòng ngắn);
   - rồi chạy `pipeline.py done WORK` (xoá thư mục làm việc) và báo đã dọn bao nhiêu MB.

## Video dài / link → nhiều short (phương pháp học từ AutoClip, 2026-11-29)
AutoClip (github.com/zhouxiaoka/autoclip, MIT) là bản mã nguồn mở thay cho OpusClip.
- **Không cài app**, vì:
  - cần API key AI hoặc Ollama (máy này chỉ có CPU);
  - bộ cài nặng (FastAPI, Celery, Redis);
  - template kiểu Trung Quốc, khác style Thiên.
- Chỉ cài khi user muốn tự bấm giao diện hoặc có API key:
  - app: file `-setup.exe` ở mục Releases của repo;
  - hoặc qua MCP: `claude mcp add autoclip -- uvx autoclip-mcp`.
- Mình **tự làm phần não của nó** trên transcript, theo 5 bước:

1. **Lấy nguồn**: link → `pipeline.py fetch URL Ten` (yt-dlp, ≤ 1080p, lưu link vào `source_url.txt`). File thì dùng `new`. Sau đó chạy `analyze`.
2. **Dàn ý phủ kín**:
   - Đọc hết transcript, chia thành các chủ đề.
   - Phủ ≥ 95% nội dung có giá trị, kể cả 10–15 phút đầu và 5–10 phút cuối.
   - Ý lẻ gom vào mục "ý phụ".
   - Mỗi chủ đề là một lần đổi ý rõ ràng; ý trùng thì gộp.
3. **Cắt mốc**:
   - Bắt đầu ở câu nói chính đầu tiên, bỏ câu chào và câu chuyển ý.
   - Kết thúc ở câu cuối của ý, **không kéo thêm câu tổng kết hay chuyển đoạn phía sau**.
   - Cắt ở ranh giới tự nhiên, ví dụ "nói đến…", "nhưng…", "tóm lại…", "vậy nên…". Không cắt giữa câu, giữa lập luận.
   - Short TikTok/Reels dài 20–60 giây (tối đa 90). Bản "chủ đề" cho YouTube dài 1,5–6 phút.
4. **Chấm điểm** mỗi đoạn từ 0 đến 1 theo 4 tiêu chí:
   - **giá trị thông tin**: góc nhìn riêng, mật độ ý;
   - **cảm xúc**: gây tò mò, đồng cảm, bất ngờ; quan điểm rõ;
   - **khả năng lan truyền**: có câu "đắt", dễ bàn tán, dễ chia sẻ;
   - **trọn vẹn**: có đầu có cuối, xem không cần ngữ cảnh.

   Kèm 1 câu lý do 15–30 chữ. Lấy 3–5 đoạn điểm cao nhất; báo user bảng điểm, có cả đoạn bị loại.
5. **Mỗi short = một project** (`Ten-1`, `Ten-2`…), dựng theo style Thiên. Pipeline đã có layout guard, QA, cắt ậm ừ và SFX.
   - Hook là câu mạnh nhất của chính đoạn đó.
   - Xuất `E:/Claude Edit Video/<Ten>-<n>_9x16.mp4`.

**Gói đăng bài cho mỗi short**: file `<Ten>-<n>_publish.md`, đặt cạnh video.
- **Tiêu đề**:
  - 1 tiêu đề chính + 2 phương án, ≤ 60 ký tự;
  - **bám sát nội dung, không giật tít** (không "SỐC", "không tin nổi");
  - nêu ý đắt nhất, cảm xúc mạnh nhất hoặc thông tin có giá trị nhất.
- **Caption**: 2 dòng hook + tóm ý + kêu gọi hành động, 5–8 hashtag tiếng Việt và tiếng Anh, ghi nguồn nếu lấy từ link.
- **Ảnh bìa**: `vedit thumbs` lấy khung biểu cảm nhất + chữ 3–5 từ.
- Nền tảng TikTok/Reels/Shorts: dùng chung bản 9:16. Bản YouTube dài để 16:9.

**Bản quyền**: video lấy từ link của người khác chỉ dùng khi user có quyền hoặc là chủ kênh; luôn ghi nguồn trong caption.

## Bài học từ lần đầu (đã gắn sẵn vào pipeline, đừng làm ngược)
- Cắt clip theo dấu câu, gộp mảnh < 1.2s: tránh câu bị chặt giữa chừng.
- Kích thước chữ đọc tốt trên điện thoại: header Anton **150**, keyword **215**, pill scale **0.8**.
  Bản đầu nhỏ hơn ~1.4× và user thấy nhỏ.
- Bộ dò mặt bỏ sót cảnh cận tay/hạt cà phê → crop sai; luôn kiểm tra các clip `NO FACE`.
- Zoom 1.15 trên cảnh cận tay bị mờ → `no_zoom`.
- Mặt bị cắt khi `crop_x` lệch mép (vd 0.63) → kéo về ~0.5.
- Nhạc: lo-fi tự tổng hợp (`lofi.py`, không vướng bản quyền), volume 0.09 + ducking; màu contrast 1.06 / saturation 1.12.

## Các file
| File | Vai trò |
|---|---|
| `pipeline.py` | CLI các bước ở trên |
| `project.template.json` | template + giá trị style mặc định (`style`: header_size, keyword_size, pill_scale, zoom, music_volume, crf) |
| `examples/ca-phe-honey.project.json` | ví dụ hoàn chỉnh của video đầu tiên |
| `gfx.py` | vẽ emoji 3D, pill, chip, flash, infographic card (Pillow, font Segoe UI Emoji) |
| `lofi.py` | nhạc nền lo-fi tổng hợp |
| `layout.py` | chống chữ chồng / đè mặt / tràn khung (R1–R7), gọi trong `build` → `layout_report.txt` |
| `qa.py` | kiểm tra bố cục trên khung hình thật của video xuất (`pipeline.py qa`) → `qa_report.txt` |
| `sfxlib.py` | 29 âm thanh tổng hợp + bảng chọn âm theo emoji/từ (`--list`) |
| `../scripts/captions.py`, `../scripts/render.py` | đã vá: text overlay nhận `font/xy/pop/outline/shadow/fade/layer`, image overlay nhận `xy/pop` — bản đã vá lưu ở `patched/`; nếu cài lại vedit từ GitHub thì chép 2 file này đè vào `scripts/` |

## Tốc độ pipeline (đo bằng phương pháp fast-anything, 2026-11-29, video 52 s, CPU 8 luồng, GTX 1050)
Số đo: analyze (Whisper) 100 s, plan 10 s, build 0,5 s, assets 1 s, render 95 s (dựng đoạn 27 s + lượt ghép cuối 67 s), qa 12 s.
- **Render:**
  - Trong lượt ghép cuối, chuỗi bộ lọc (overlay, ASS, âm thanh) chỉ mất khoảng 19 s; **phần còn lại là x264 `slow`**.
  - So với bản gốc không nén mất dữ liệu:

    | Preset | Thời gian | Dung lượng | SSIM |
    |---|---|---|---|
    | `slow` | 62 s | 17,7 MB | 0,9903 |
    | `medium` | 49 s | 18,8 MB | 0,9904 |
    | `veryfast` | 27 s | 16,1 MB | 0,9892 |

  - Vì vậy:
    - **vòng QA dùng `render --draft`** (36 s);
    - **bản giao dùng `render`** (`slow`, file nhỏ nhất, như user muốn);
    - **trước `polish.py` dùng `render --hq`** (veryfast CRF 14), vì polish nén lại lần nữa.
- **NVENC (GPU)** chưa dùng được: ffmpeg 9 cần driver NVIDIA ≥ 610, máy đang có 560. Cập nhật driver là việc của user, và NVENC của GTX 1050 cho chất lượng kém hơn x264.
- **Whisper:** chuyển sang `large-v3-turbo`, nhanh hơn 1,5× và đúng hơn.
- **plan / qa:** đọc khung bằng OpenCV thay vì mỗi khung một tiến trình ffmpeg (10,4 → 7,9 s; 11,9 → 10,1 s). Khung mặt lệch ≤ 2%, bố cục và QA giống hệt.
- **sfxlib.lowpass:** chuyển sang scipy cộng lời giải theo khối, nhanh khoảng 30×, 29 file WAV giống hệt từng mẫu.
- **Không đáng làm tiếp:**
  - build và assets đã dưới 1 s;
  - phần còn lại là ffmpeg, libass, Whisper, đều đã là mã máy;
  - không có hàm Python thuần nào đáng chuyển sang Rust.

## Thêm hiệu ứng bằng CapCut (đã thử 2026-11-26, CapCut 9.8, điều khiển bằng computer use)
1. Tìm chỗ chuyển đoạn (flash trắng) bằng signalstats YAVG > 190, rồi cắt video đã xuất thành `partN.mp4` (CRF 14) ở `E:/vedit-work/capcut`.
2. CapCut thường bị thu nhỏ, không hiện cửa sổ: xin quyền cả `CapCut` lẫn `capcut.exe`. Nếu vẫn không thấy, dùng PowerShell ShowWindow(handle, 3) để hiện lại.
3. Thao tác trong CapCut:
   - Tạo dự án → Nhập → Từ thiết bị → gõ tên các file vào ô File name → kéo cả nhóm part xuống timeline.
   - Chuyển cảnh: tìm "Kéo vào" (miễn phí), kéo vào điểm nối, rồi bấm "Tất cả".
   - Hiệu ứng: "Mở dần" ở giây 0, "Tuyết lóe sáng" ở đầu đoạn cuối.
   - **Tránh mục có kim cương tím (Pro).**
4. Xuất:
   - đổi tên và thư mục sang `E:/Claude Edit Video` (thư mục chọn bằng hộp thoại);
   - **bỏ tick "Đồng bộ video đã xuất vào không gian"** (cloud);
   - sau khi xuất, đóng popup chia sẻ TikTok/YouTube, không chia sẻ.
5. Bitrate mặc định "Được đề xuất" ra khoảng 10 Mbps (121 MB cho 1:37). Muốn file nhỏ thì hạ bitrate trong hộp xuất.

## Làm video "sinh động" hơn mà không cần CapCut: `polish.py` (đã duyệt 2026-11-27)
`python house/polish.py IN.mp4 OUT.mp4` chạy trên video đã xuất. Một lần ffmpeg, giữ nguyên tiếng và độ dài, mất khoảng 3 phút cho 1:37.
- Tự tìm chỗ chuyển đoạn (flash trắng) và lúc keyword hiện (chữ vàng/xanh to ở giữa). Có thể ghi đè bằng `--cuts`/`--hits`.
- Hiệu ứng thêm vào:
  - whip (trượt trái/phải xen kẽ + mờ chuyển động 0.3s) ở chuyển đoạn;
  - push-in chậm 1.00→1.06 trong mỗi đoạn;
  - rung tắt dần 0.3s khi keyword hiện;
  - thanh tiến trình vàng ở mép trên.
- File nhỏ hơn bản gốc: 65 MB so với 73 MB ở CRF 21.
- Chỉ làm khi user muốn bản sinh động hơn (xem Bước 0): xuất `<Tên>_9x16_Motion.mp4`.
- Nếu còn file gốc thì tốt hơn: dùng `"transition": {"type": "whip", "duration": 0.3, "after_clips": [...]}` trong EDL (đã vá vedit) cùng `zoom: {from, to}` để chữ không bị mờ/rung theo.

## Hiệu ứng effects skill (`~/.claude/skills/effects`, cài 2026-11-27)
51 hiệu ứng bám mặt người nói (orbit, spotlight, liquid-glass-graph, lean-in, checklist, messages, led-sign…), có thể nằm sau đầu người nói.
- Chạy: `PYTHONUTF8=1 ~/.claude/skills/effects/.venv/Scripts/python.exe ~/.claude/skills/effects/scripts/fx.py --plan plan.json IN.mp4 OUT.mp4`.
  Kiểm tra trước bằng `--still t1,t2` rồi Read ảnh. Khoảng 1 phút cho mỗi 10 giây video.
- **Thứ tự đúng**: cắt clip 9:16 sạch (chưa chữ) → effects → vedit thêm header, keyword, phụ đề, nhạc → `polish.py`.
  Áp lên video đã in chữ thì hiệu ứng đè lên chữ.
- Bài học từ lần thử:
  - Chữ sau đầu (`backdrop-word`, `spotlight`) cần chừa khoảng trống trên đầu. Mặt sát mép trên thì chữ bị cắt.
  - `liquid-glass-graph` luôn vẽ đường đi lên, nên chỉ dùng cho số tăng.
- Hợp style "Clips của Thiên":
  - `liquid-glass-graph` / `over-the-shoulder-zoom` cho số liệu;
  - `checklist` / `apple-toggles` cho liệt kê (thay pill);
  - `lean-in` cho từ nhấn mạnh;
  - `messages` cho câu hỏi khán giả;
  - `led-sign` cho hook.
- Chỉ 2–4 hiệu ứng mỗi video; mỗi cái 1,5–4 giây.

## Skill mrtkeyword (`/mrtkeyword`, cài 2026-11-27, Phúc Anh MRT)
Dựng tự động từ A→Z bằng Remotion: nghe lời → cắt vấp → chia đoạn 3,5–9 s → mỗi đoạn một "keyword" hiệu ứng (62 cái có code: text-behind, locked-on, glass-counter, task-list, check-stamp, messages, led-sign, cta-circle…) → phụ đề, SFX, ảnh bìa, caption FB/TikTok.
Hướng dẫn máy này nằm đầu `~/.claude/skills/mrtkeyword/SKILL.md` (env, thư mục E:, tốc độ CPU).
- **Khi nào dùng**: user muốn video "nhiều hiệu ứng, kiểu TikTok keyword", hoặc chỉ có file giọng đọc, hoặc nói `/mrtkeyword`, "dựng video này". Mặc định "Clips của Thiên" vẫn dùng vedit pipeline.
- **Phong cách riêng** (nền cam, Montserrat Black trắng/vàng viền navy, phụ đề 2–4 chữ) khác style Thiên (header Anton vàng). Không trộn chữ của 2 hệ trên cùng một video; muốn mượn hiệu ứng thì mượn từng keyword.
- **Đầu vào phải sạch (chưa in chữ)**: video đã có chữ thì hiệu ứng đè lên và bộ dò mặt bị lệch (đã thấy khi thử trên Ca-phe-Honey).
- **Highlight 1–2 phút**: skill không tự chọn ý hay → tự chọn rồi `--remove-words`, hoặc cắt trước bằng vedit rồi `--no-cut`.
- Kế hoạch `work/plan.json`: cue = từ Whisper nghe được (kể cả sai chính tả), `fix` sửa phụ đề (vd "đặt"→"đạt", "ấm"→"ẩm", "sưng muối"→"sương muối"). 6–10 keyword/phút, ≥ 3 layout, không lặp liền. Sau `build_data` luôn chạy `sfx_plan` và bỏ event đến khi hết ⚠ "quá dày".
- Sau render có thể chạy thêm `polish.py --no-bar` nếu muốn whip/shake, nhưng thường không cần (đã đủ động).
- Bản thử: `E:/vedit-work/mrt-test/mrt-test.mp4` (24 s, locked-on + glass-counter + check-stamp).

## Điều khiển app desktop (CapCut…) bằng agent-desktop (cài 2026-11-27)
`E:/vedit-models/agent-desktop/agent-desktop.exe` (Vercel Labs, v1.3.1) đọc cây accessibility của app → JSON có `ref` cho từng nút, rồi click/set-value theo ref. **Rẻ hơn nhiều so với computer use bằng ảnh chụp**, không chiếm chuột (headless).
- Vòng lặp: `snapshot --app CapCut.exe -i --compact` (app nặng: `--skeleton` trước rồi `--root <ref>`) → `click '<ref>'` → snapshot lại để kiểm.
- Ref chỉ dùng cho snapshot vừa lấy; UI đổi thì snapshot mới. Cửa sổ thu nhỏ → `restore --app CapCut.exe` trước.
- **Đã thử 2026-11-29 trên CapCut 9.9: giao diện CapCut (Qt/Lynx tự vẽ) KHÔNG mở cây UIA**: snapshot chỉ thấy 1 node `window`, kể cả với `--timeout-ms 30000`. Vì vậy agent-desktop chỉ dùng để `launch` / `list-windows` / `restore` CapCut; thao tác bên trong CapCut phải dùng computer use (ảnh). `launch` cần path kiểu Windows: `launch 'C:\Users\Admin\AppData\Local\CapCut\Apps\<ver>\CapCut.exe' --activate`.
- Mẹo rẻ hơn chụp ảnh: muốn biết CapCut có tính năng nào không thì grep chuỗi giao diện trong `%LOCALAPPDATA%/CapCut/Apps/<ver>/Resources/po/vi-VN.po` (hoặc `en.po`).
- Quy tắc CapCut ở mục trên vẫn giữ (tránh Pro, bỏ tick đồng bộ cloud, không chia sẻ).

## Đóng gói sang máy khác
`python house/make_kit.py` → `E:\Claude Edit Video\VIDEO-SKILLS-KIT.md`: một file .md tự chứa (link 3 repo đã ghim commit + toàn bộ file house, style, patch nhúng nguyên văn + sở thích user + các bước cài). Gửi file đó cho agent trên máy mới là nó tự cài lại. **Sửa bất kỳ file house/style nào thì chạy lại make_kit.py.**

## Chỉnh ánh mắt / thay trang phục (tra 2026-11-29)
- **Chỉnh hướng nhìn về máy quay**: CapCut 9.9 PC có sẵn tính năng **"Giao tiếp bằng ánh mắt"** (Eye contact). Nó chỉ áp cho nhân vật chính, có thể chỉ "áp dụng một phần", và cần thấy rõ mặt. Không skill nào trong vedit/effects/mrtkeyword làm được việc này. Làm trong CapCut trước (bằng computer use, chỉ khi user yêu cầu), xuất ra rồi mới edit style Thiên.
- **Thay trang phục trong video có sẵn**: CapCut không có tính năng này (tính năng "quần áo" của CapCut là tạo ảnh/video người mẫu từ ảnh sản phẩm). Cần dịch vụ AI tạo video (Runway Aleph, Luma Modify, Kling) cho từng đoạn ngắn; máy này không đủ GPU để chạy bản mã nguồn mở (Wan VACE).

## Bài học video quay dọc bằng điện thoại (BaoHiem-KOC, 2026-11-29)
- **Chỉnh ánh mắt CapCut đã chạy thật** (CapCut 9.9, nhãn **Free**): Nhập → kéo xuống timeline → chọn clip → Video › Cơ bản → cuộn xuống tích "Giao tiếp bằng ánh mắt" (~20 s cho 58 s) → Xuất (bỏ tick đồng bộ không gian, đóng popup chia sẻ). Xuất ra 1080×1920, cùng độ dài với gốc → dùng luôn transcript của bản gốc, chỉ đổi `src` sang file đã chỉnh. Tạo dự án mới hiện cảnh báo "Dung lượng ổ đĩa không đủ" (C: đầy) → bấm Tiếp tục. Nút Xuất nằm ngay trái nút thu nhỏ: chụp ảnh full-scale trước khi bấm.
- **Nguồn dọc**: `plan` giờ tự dò mặt ở 360×640 (trước đây ép 640×360 → báo NO FACE mọi clip).
- **Mặt cận, nằm giữa khung**: keyword y 0.53 đè cằm/miệng. Từ 2026-11-29 layout guard tự xử lý (R2/R6), không cần đặt `y` / `y0` bằng tay nữa.
- **Video tối/xám**: `project.json` nhận `"color"` (ghi đè contrast/saturation/brightness/gamma). Mức đã duyệt: `{"contrast":1.05,"saturation":1.18,"brightness":0.02,"gamma":1.12}`; thử trước bằng ffmpeg `eq` trên 1 khung.
- **polish.py khi keyword không ở dải giữa**: tự dò sẽ trượt → lấy mốc từ `edl.json` (flash.png `at+0.06` = cuts, sfx/pop.wav `at` = hits) và truyền `--cuts/--hits`.
- Video ngắn viral (< 60 s): giữ gần hết nội dung, đưa câu kêu gọi mạnh nhất lên làm hook; cảnh báo "outside 1-2 min" của build có thể bỏ qua.
- **Xuất lại bản chỉnh ánh mắt (2026-11-29)**: dự án CapCut (vd "1129") vẫn giữ hiệu ứng eye contact sau khi thư mục làm việc bị xoá; chỉ cần đặt lại file nguồn đúng đường dẫn cũ rồi mở dự án → Xuất. Trong hộp Xuất, tắt "Xóa hình mờ" (nhãn Pro) thì mới xuất được. Khi CapCut còn mở, nó khoá file nguồn và file xuất (không `mv` được): `cp` ra rồi `agent-desktop close-app CapCut.exe`.
`````


### `vedit/styles/thien-talking-head-vn.md`
<!-- FILE: vedit/styles/thien-talking-head-vn.md -->
`````markdown
# Style: "Clips của Thiên" — talking-head dọc tiếng Việt, motion-text dày đặc

Phân tích từ video mẫu `CLIPS CỦA THIÊN.mp4` (1080×1920, 30fps, 1:55, −14 LUFS). Dùng làm style mặc định khi
user này gửi video talking-head để edit.

## 1. Định dạng & nhịp
- **9:16, 1080×1920, 30fps.** Một người nói thẳng vào camera (điện thoại/webcam), ngồi bàn, nền phòng làm việc.
- **Cắt cực sát:** không còn khoảng lặng nào > 0.45s; đa số khoảng nghỉ giữa câu 0.12–0.3s. Tốc độ ~3.8 từ/giây.
  → `pad: [0.05, 0.10]`, cắt pause xuống ≤ 0.25s, bỏ hết "ờ, ừm", câu nói vấp/lặp (giữ take sau cùng).
- **Jump cut ~3s/lần** (36 cut / 115s). Mỗi cut **đổi mức zoom xen kẽ**: 1.0 ↔ 1.15–1.25 (punch-in mạnh, mặt to
  chiếm ~45% khung). Thỉnh thoảng zoom nhẹ ra (0.95–1.0) để thay đổi.
- **Chuyển đoạn lớn** (đổi chủ đề, ví dụ "Giá bán thế nào?") dùng **flash trắng** ngắn (~0.2s) + whoosh.

## 2. Hệ thống chữ (3 tầng, luôn có chữ trên màn hình)
| Tầng | Vị trí | Font / màu | Hành vi |
|---|---|---|---|
| **Tiêu đề đoạn (header)** | trên cùng, ~5–12% chiều cao | Anton (condensed đậm), **vàng #FFD400**, viền đen dày + bóng | Đứng yên suốt cả đoạn, đổi khi sang ý mới. Hook: 2 dòng câu hỏi ("SKILL EDIT VIDEO / LẤY Ở ĐÂU?") + 1 dòng phụ trắng nhỏ Montserrat ("Share free cho tất cả mọi người") |
| **Keyword pop-up** | ngang ngực, **không đè mặt/phụ đề** (máy tự chọn: 78% → 53% → 86% → 30%) | Dòng nhỏ trắng Anton ở trên ("CÓ CÁI", "TIẾP TỤC") + **từ khoá to** Anton vàng (hoặc **xanh dương #1E90FF** cho ý trái ngược/nhấn mạnh: "GIỮ NGUYÊN", "NGƯNG DRAMA", "= KHÔNG THƯƠNG MẠI") | Pop scale-in, hiện 1.5–3s đúng lúc nói từ đó, kèm **1 icon/emoji 3D** bên phải (🚀 nâng cấp, 🔒 giữ nguyên, 💸 tốn phí, 🎁 free, 📁 bộ skill, ✂️ edit) |
| **Phụ đề (captions)** | ~60% chiều cao (giữa-dưới, ngay dưới keyword) | Montserrat ExtraBold, **trắng**, chữ thường, viền/bóng đen mảnh; **từ đang nói tô vàng #FFD400** | 2–3 từ/lần, karaoke từng từ, không nền hộp |

Quy tắc: số liệu và con số được tách thành keyword riêng cực to ("51", "8 SKILL", "= 1399").

## 3. Đồ hoạ phụ (b-roll đồ hoạ, không dùng footage ngoài)
- **Chip/thẻ** bo góc nền xanh đen viền vàng, nhãn nhỏ "SKILL" + tên ("Edit A-Z", "Short dọc", "Hiệu ứng"),
  xuất hiện lần lượt (stagger ~0.4s) khi liệt kê.
- **Logo nền tảng** (TikTok, YouTube, Facebook, Instagram) pop từng cái theo lời nói.
- **Mockup điện thoại profile + nút "LINK SKILL FREE"** góc trái khi nói "link ở bio" + keyword "LINK Ở BIO".
- **Ảnh polaroid nhỏ** minh hoạ đồ vật (micro "MIC"), **meme/sticker** cảm xúc (mèo cầu xin khi "thông cảm một xíu nha"),
  icon gạch chéo đỏ cho phủ định ("ngưng drama").
- **Danh sách gạch đầu dòng dạng pill** (nền tối viền vàng): "Gói Claude Max", "Mua phông chữ".
- **Infographic toàn màn hình** cho so sánh/số liệu: nền xanh đen (#0D1117) lưới mờ, tiêu đề Anton vàng, các thanh
  bar (xám = mốc so sánh, vàng = sản phẩm, xanh lá = phương án), mỗi thanh trượt vào theo lời nói; vào/ra bằng
  cross-dissolve qua mặt người nói (~0.5s).

## 4. Âm thanh
- Loudness cuối **−14 LUFS**, giọng rõ, có nén.
- **Nhạc nền lo-fi/chill rất nhỏ** (khoảng lặng giữa câu đo được −20 đến −30 dB) → `music.volume ≈ 0.08–0.12`, ducking bật.
- **SFX**: whoosh ở chuyển đoạn / khi đồ hoạ lớn bay vào, pop nhỏ khi keyword/icon hiện (nhiều SFX nhưng nhỏ).
- **SFX theo nghĩa** (bổ sung 2026-11-29): mỗi keyword kèm 1 âm minh hoạ đúng nghĩa (tiền → ka-ching, sức khỏe → nhịp tim,
  rủi ro → còi báo, bất ngờ → glitch, số 1 → lấp lánh), chuyển đoạn = whoosh + impact trầm, pill = bubble cao dần;
  có thể thêm âm nền ngoại cảnh (mưa, gió, chim, biển, đồng hồ). Không 2 âm trong 0,3 s.
- **Không bao giờ**: 2 keyword cùng lúc, chữ đè mặt, chữ đè phụ đề, emoji đè chữ, chữ tràn mép (xem PLAYBOOK "Quy tắc bắt buộc").

## 5. Cấu trúc nội dung
1. **Hook 0–3s**: câu hỏi lớn ở header + dòng lợi ích phụ ("Share free…"), đồ hoạ xuất hiện ngay từ giây 0.5.
2. Thân bài chia **đoạn theo ý**, mỗi đoạn có header riêng ("BỘ RIÊNG 12 SKILL", "BỘ 51 SKILL EDIT VIDEO", "GIÁ BÁN THẾ NÀO?").
3. CTA lồng giữa bài ("LINK Ở BIO"), cuối bài là cảm ơn + định hướng kênh ("SINH VIÊN · CỘNG ĐỒNG").

## 6. Cách dựng bằng vedit
Bản làm được ngay:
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
- Clip xen kẽ `"zoom": 1.0` / `"zoom": 1.2` (`"punchin": false`), `focus` vào mặt.
- Header = overlay `text` position `top`, color `#FFD400`, kéo dài cả đoạn; keyword = overlay `text` `center`.
- Icon/logo/mockup = overlay `image` `pip` (PNG nền trong) + overlay `audio` pop.wav (tạo bằng `vedit sfx`).
- Infographic = render PNG/MP4 riêng (Pillow) rồi overlay `video`/`image` `full`.
- Font: **Anton** và **Montserrat ExtraBold** có đủ dấu tiếng Việt. KHÔNG dùng Bebas Neue / Poppins / Archivo (thiếu dấu).

Đã vá vedit (text overlay có font/xy/pop/outline, image overlay có xy/pop) và đóng gói toàn bộ quy trình thành
`house/pipeline.py`. **Cách làm từng bước: `house/PLAYBOOK.md`.**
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
OUT_DIR = os.environ.get("VEDIT_OUT", "E:/Claude Edit Video")  # finished videos go here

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
            skip.add(i), why.setdefault(i, "rỗng")
        elif n in FILLERS_VI or w.get("filler") == "hard":
            skip.add(i), why.setdefault(i, "ậm ừ")
        elif n in FILLERS_SOFT_VI and (i == 0 or ws[i]["start"] - ws[i - 1]["end"] > 0.15) and \
                (i + 1 >= len(ws) or ws[i + 1]["start"] - ws[i]["end"] > 0.15):
            skip.add(i), why.setdefault(i, "ậm ừ (đứng riêng)")
        elif i + 1 < len(ws) and n == norm(ws[i + 1]["text"]) and len(n) <= 6 and \
                ws[i + 1]["start"] - w["end"] < 0.6:
            skip.add(i), why.setdefault(i, "lặp từ")
    for i in sorted(skip):
        if i in why and any(a <= i <= b for a, b in pj["ranges"]):
            print(f"  bỏ #{i} '{ws[i]['text']}' ({why[i]})")
    # words with empty text (fix -> "") still carry audio: keep them in place but never start/end a clip on them
    silent_text = {i for i in skip if why.get(i) == "rỗng"}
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
                print(f"  ⚠ #{i} '{ws[i]['text']}' kéo dài {d:.1f}s (có thể là 'ờ' dính chữ) -> cân nhắc 'drop'")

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

    # ---- geometry for the layout guard (rules R1-R7 in layout.py / PLAYBOOK "Quy tắc bố cục")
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
            rep.add(f"R6 pills: chỉ đủ chỗ {rows} dòng dưới phụ đề -> chạy cuốn chiếu ({n} mục)")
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
    (wd / "layout_report.txt").write_text("\n".join(rep) or "(không có xung đột)", encoding="utf-8")
    print(f"layout: {len(rep)} điều chỉnh -> {wd / 'layout_report.txt'}")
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
        print("QA FAIL -> sửa project.json (y / dur / bỏ keyword) rồi build+assets+render lại. Chi tiết:", Path(wd) / "qa_report.txt")


def cmd_done(wd):
    """User rule (2026-12-01): once the final video exists, delete the whole work folder.
    Safety: only folders inside WORK_ROOT; the output must exist outside the folder, be non-empty,
    and the last QA must have passed. Source files outside the folder are never touched."""
    import shutil
    wd = Path(wd).resolve()
    root = WORK_ROOT.resolve()
    if wd == root or root not in wd.parents:
        sys.exit(f"done: {wd} không nằm trong {root} -> không xoá")
    out = Path(load(wd)["out"]).resolve()
    if wd in out.parents:
        sys.exit(f"done: video kết quả {out} nằm trong thư mục làm việc -> không xoá")
    if not out.exists() or out.stat().st_size < 100_000:
        sys.exit(f"done: chưa có video kết quả {out} -> không xoá")
    rep = wd / "qa_report.txt"
    if not rep.exists() or not rep.read_text(encoding="utf-8").startswith("QA PASS"):
        sys.exit("done: QA chưa PASS -> không xoá (chạy pipeline.py qa trước)")
    size = sum(f.stat().st_size for f in wd.rglob("*") if f.is_file())
    shutil.rmtree(wd)
    print(f"done: đã xoá {wd} ({size / 1e6:.0f} MB). Kết quả giữ ở {out}")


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

RULES (also in PLAYBOOK "Quy tắc bố cục" — keep both in sync):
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
        rep.add(f"R4 phụ đề dời sang position {best[0]} (đè mặt {best[1]} clip)")
    elif best[1]:
        rep.add(f"R4 phụ đề vẫn chạm mặt ở {best[1]} clip (không vị trí nào tốt hơn)")
    return best[0]


def place_keywords(kws, T, clip_spans, faces, sections, sec_starts, D, cap_pos, pills, rep, default_size=215):
    """kws: project keywords. T(word) -> output time. clip_spans: [(t0, t1)] per edl clip; faces: output face boxes.
    pills: list of (t0, t1, y0, y1). Returns list of placed keywords with final y, size, dur, x positions."""
    c0, c1 = caption_band(cap_pos)
    items = []
    for kw in kws:
        t = T(kw["w"])
        if t is None:
            rep.add(f"bỏ keyword '{kw['big']}': từ #{kw['w']} không có trong bản cắt")
            continue
        items.append(dict(kw, t=t, dur=float(kw.get("dur", 2.2)), size=int(kw.get("size", default_size))))
    items.sort(key=lambda k: k["t"])

    # R1 — one keyword at a time
    kept = []
    for k in items:
        if kept and kept[-1]["t"] + kept[-1]["dur"] + 0.12 > k["t"]:
            room = k["t"] - kept[-1]["t"] - 0.12
            if room >= 1.0:
                rep.add(f"R1 rút '{kept[-1]['big']}' {kept[-1]['dur']:.1f}s -> {room:.1f}s (nhường '{k['big']}')")
                kept[-1]["dur"] = room
            else:
                rep.add(f"R1 bỏ '{k['big']}' (cách '{kept[-1]['big']}' chỉ {k['t'] - kept[-1]['t']:.1f}s)")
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
                rep.add(f"R6 rút '{k['big']}' {k['dur']:.1f}s -> {p0 - k['t'] - 0.12:.1f}s (nhường pills)")
                k["dur"] = p0 - k["t"] - 0.12
        t0, t1 = k["t"], k["t"] + k["dur"]
        # R3 — fit the width (big word + gap + emoji <= 90 %)
        size = k["size"]
        icon_w = EMOJI_VIS if k.get("icon") else 0
        fit = 2 * (SAFE_RIGHT - 0.5)  # centred group must end before the right-hand button column
        while size > 140 and text_w(k["big"], size) + (icon_w + 0.02 if icon_w else 0) > fit:
            size -= 5
        if text_w(k["big"], size) + (icon_w + 0.02 if icon_w else 0) > fit:
            rep.add(f"R3 bỏ '{k['big']}': quá dài cho 1 dòng (rút gọn chữ)")
            continue
        if size != k["size"]:
            rep.add(f"R3 '{k['big']}' cỡ {k['size']} -> {size} cho vừa khung")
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
                    reason = "tiêu đề"
                elif b1 > SAFE_BOTTOM:
                    reason = "vùng UI nền tảng (dưới 84%)"
                elif overlap(b0, b1, c0, c1):
                    reason = "phụ đề"
                elif any(overlap(b0, b1, f[1], f[3]) for f in fs):
                    reason = "mặt"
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
            rep.add(f"R2 bỏ '{k['big']}': không còn chỗ trống ({', '.join(why_not)})")
            continue
        y, size = found
        if size != size0:
            rep.add(f"R2 '{k['big']}' giảm cỡ {size0} -> {size} để lọt khe trống")
        if why_not and "y" in k:
            rep.add(f"R2 '{k['big']}' dời y {k['y']} -> {y} (vướng {why_not[0].split(':')[1]})")
        y = round(y, 4)
        # the emoji goes right of the WIDER of the two lines, so it never covers the small line either
        tw = max(text_w(k["big"], size), text_w(k.get("small") or "", SMALL_SIZE) if k.get("small") else 0)
        group = tw + (icon_w + 0.02 if icon_w else 0)
        if group > fit:
            rep.add(f"R3 bỏ '{k['big']}': dòng nhỏ '{k.get('small')}' quá dài cho khung")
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
            rep.add(f"R5 clip {k}: zoom làm tóc/mặt chạm tiêu đề -> bỏ zoom")


def thin_sfx(events, rep, gap=0.30):
    """R7 — events: dicts with at, prio, path, volume. Keeps the highest priority within each 0.30 s window."""
    out = []
    for ev in sorted(events, key=lambda e: (-e["prio"], e["at"])):
        if all(abs(ev["at"] - o["at"]) >= gap for o in out):
            out.append(ev)
        else:
            rep.add(f"R7 bỏ âm {Path(ev['path']).stem} @{ev['at']:.2f}s (quá sát âm khác)")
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
                    fails.append(f"A chữ chồng chữ @{max(a['at'], b['at']):.2f}s: '{a['text']}' x '{b['text']}'")
    imgs = [o for o in ov if o.get("type") == "image" and o.get("mode") == "pip"]
    for i, a in enumerate(imgs):
        for b in imgs[i + 1:] + texts:
            if b.get("path") == a.get("path"):
                continue  # same pill, consecutive segments
            if a["at"] < b["at"] + b["duration"] - 0.01 and b["at"] < a["at"] + a["duration"] - 0.01:
                bb = img_box(b) if b.get("type") == "image" else text_box(b)
                if inter(img_box(a), bb, -0.004):
                    nb = b.get("text") or Path(b["path"]).stem
                    fails.append(f"A hình đè chữ/hình @{max(a['at'], b['at']):.2f}s: {Path(a['path']).stem} x '{nb}'")
    for o in texts + imgs:  # R8 platform safe zone
        b = text_box(o) if o.get("type") == "text" else img_box(o)
        if b[3] > layout.SAFE_BOTTOM + 0.005 or b[2] > layout.SAFE_RIGHT + 0.03:
            nm = o.get("text") or Path(o["path"]).stem
            fails.append(f"A ra ngoài vùng an toàn TikTok/Reels @{o['at']:.2f}s: '{nm}' (đáy {b[3]:.2f}, phải {b[2]:.2f})")
    cap = edl.get("captions", {})
    c0, c1 = layout.caption_band(cap.get("position", 0.33))
    for o in texts:
        if o.get("layer") == 4:
            b = text_box(o)
            if b[1] < c1 and c0 < b[3]:
                fails.append(f"A keyword đè dải phụ đề @{o['at']:.2f}s: '{o['text']}'")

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
            notes.append(f"@{t:.2f}s không thấy mặt (bỏ qua)")
            continue
        x, y, w, h = max(fs, key=lambda f: f[2] * f[3])
        fb = layout.widen_face(x / 360, y / 640, (x + w) / 360, (y + h) / 640)
        tb = text_box(o) if o.get("type") == "text" else img_box(o)
        if inter(tb, fb):
            name = o.get("text") or Path(o["path"]).stem
            fails.append(f"B chữ đè mặt @{t:.2f}s: '{name}' (chữ y {tb[1]:.2f}-{tb[3]:.2f}, mặt y {fb[1]:.2f}-{fb[3]:.2f})")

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
    "whoosh": (whoosh, "chuyển đoạn / flash trắng"), "swoosh": (swoosh_short, "chữ trượt vào, zoom nhanh"),
    "pop": (pop, "keyword hiện (mặc định)"), "bubble1": (lambda: bubble(450), "pill thứ 1"),
    "bubble2": (lambda: bubble(560), "pill thứ 2"), "bubble3": (lambda: bubble(700), "pill thứ 3+"),
    "ding": (ding, "card / số liệu"), "impact": (impact, "mở đầu, tiêu đề lớn, tiết lộ"),
    "riser": (riser, "dồn lên trước ý quan trọng / tăng trưởng"), "cash": (cash, "tiền, giá, kiếm tiền, tài chính"),
    "heartbeat": (heartbeat, "sức khỏe, tim, yêu thương, hồi hộp"), "alarm": (alarm, "rủi ro, cảnh báo, nguy hiểm"),
    "sparkle": (sparkle, "số 1, tuyệt vời, đẹp, ưu tiên, bí mật"), "success": (success, "đúng, xong, an tâm, tham gia"),
    "fail": (fail, "sai, không, mất, quên"), "question": (question, "câu hỏi, tò mò"),
    "click": (click, "bấm, chọn"), "tick": (tick, "thời gian, hôm nay, ngay"), "shutter": (shutter, "ảnh, chụp"),
    "glitch": (glitch, "bất ngờ, sốc, lỗi"), "typing": (type_keys, "gõ, viết, kế hoạch"),
    "chime": (chime_soft, "gia đình, bình an, nhẹ nhàng"), "thud": (thud, "nặng, nền tảng, chắc chắn"),
    "amb_rain": (amb_rain, "nền: mưa"), "amb_wind": (amb_wind, "nền: gió, lạnh, sương"),
    "amb_birds": (amb_birds, "nền: thiên nhiên, vườn, sáng sớm"), "amb_ocean": (amb_ocean, "nền: biển"),
    "amb_clock": (amb_clock, "nền: đồng hồ tích tắc (chờ đợi, thời gian)"),
    "amb_heart": (amb_heart, "nền: nhịp tim (hồi hộp, sức khỏe)"),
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
 "out": "E:/Claude Edit Video/Ca-phe-Honey_9x16.mp4",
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
# VIDEO SKILLS KIT: cài lại toàn bộ bộ kỹ năng edit video "Clips của Thiên"

> **Gửi cho agent (Claude Code, Codex, Cursor…):** đây là file cài đặt. Đọc hết file, rồi **tự làm toàn bộ mục 3**
> mà không bắt user gõ lệnh. Trả lời user bằng tiếng Việt, ngắn gọn.
> Các khối `<!-- FILE: … -->` ở cuối file là mã nguồn và tài liệu cần tạo lại **nguyên văn**.
>
> Đóng gói ngày {DATE} từ máy gốc (Windows 10, Claude Code). Kit này tự tạo lại được bằng
> `python ~/.claude/skills/vedit/house/make_kit.py`.

## 1. Kit này gồm gì

| Thành phần | Nguồn | Vai trò |
|---|---|---|
| **vedit** (skill gốc) | `https://github.com/onetwothird/vedit` @ `605a3a99ddd138c1a7cab28f20ead216d5a77a6a` | Bộ dựng video bằng EDL và ffmpeg: whisper, cắt, phụ đề ASS, overlay, nhạc |
| **vedit/house** (tự viết) | nhúng trong file này | Quy trình và style "Clips của Thiên": `pipeline.py`, `layout.py` (chống chữ chồng/đè mặt), `qa.py` (kiểm tra trên khung hình thật), `sfxlib.py` (29 âm thanh tự tổng hợp), `polish.py`, `gfx.py`, `lofi.py`, PLAYBOOK, template, ví dụ |
| **vedit/styles/thien-talking-head-vn.md** (tự viết) | nhúng | Style guide phân tích từ video mẫu |
| **vedit-local.patch** (tự viết) | nhúng | Vá `scripts/captions.py`, `edl.py`, `render.py`. Text overlay nhận thêm font/xy/pop/outline/shadow/fade/layer, image overlay nhận xy/pop, transition `whip` có thêm `after_clips` |
| **effects** | `https://github.com/Vibha-Ramprakash/claude-video-effects` @ `60840acc7e126a5e34068276a23e912ec4c8c34c` | 51 hiệu ứng bám mặt (YuNet + MediaPipe): orbit, spotlight, liquid-glass-graph, lean-in, checklist… |
| **mrtkeyword** | `https://github.com/Phucanh-MRT/mrtkeyword` @ `6b5da2607dbf4686a9cd52f56d712c079fe33f0c` | Dựng tự động A→Z bằng Remotion, 62 hiệu ứng "keyword", phụ đề, SFX, ảnh bìa, caption |
| **agent-desktop** | npm `agent-desktop@1.3.1` + skill từ `https://github.com/vercel-labs/agent-desktop` @ `ce2ddf07226346818de2a1c6bae9869cfad142df` | Điều khiển app desktop (CapCut, Explorer, hộp thoại) qua cây accessibility: JSON + ref, không cần ảnh chụp |

Chỉ clone đúng 4 nguồn trên. Trước khi chạy mã của repo, đọc nhanh để chắc nó không gửi dữ liệu ra ngoài.
Ở bản đã kiểm, cả 3 repo video chỉ gọi ffmpeg/ffprobe, Whisper, Remotion trên máy; mạng chỉ dùng lúc cài để tải thư viện và model.

## 2. Sở thích của user (áp dụng mặc định, không hỏi lại)

- **Video:** dọc **9:16, 1080×1920, 30fps**, khung luôn bám người nói.
- **Độ dài:** **1–2 phút** (mục tiêu 90–100 s). Chỉ lấy nội dung hay nhất, kể thành chuyện, mở đầu bằng **hook**.
- **Dung lượng nhỏ mà vẫn đẹp:** H.264 CRF 21, preset slow, khoảng 6 Mbps.
- **Tiếng Việt:** whisper `--language vi`, model `large-v3-turbo` (nhanh và đúng hơn `medium` trên CPU). Sửa chính tả phụ đề, nhất là tên riêng.
- **Duyệt:** **không cần bản nháp**. Agent tự kiểm bằng contact sheet rồi xuất bản cuối luôn.
- **Thư mục:** thành phẩm vào thư mục OUT riêng (máy gốc: `E:\Claude Edit Video`), đặt tên `<Ten>_9x16.mp4` kèm `.srt`. Không đụng các file khác trong OUT.
- **Dọn dẹp:** làm xong thì báo đường dẫn, độ dài trước/sau, dung lượng, các phần đã chọn. Có video kết quả + QA PASS thì **tự xoá thư mục làm việc** bằng `pipeline.py done WORK` (không hỏi lại).
- **Chọn skill trước khi làm (Bước 0 trong PLAYBOOK):** liệt kê skill đang có, chọn **bộ nhỏ nhất** hợp với yêu cầu, báo user 1–2 dòng "dùng gì, không dùng gì", rồi làm luôn.
  - Không đem mọi skill vào dùng.
  - Mặc định: chỉ pipeline "Clips của Thiên" (vedit).
  - `effects`, `mrtkeyword`, `polish.py` (bản `_Motion`), CapCut/`agent-desktop` chỉ dùng khi user yêu cầu hoặc gọi tên.
- **CapCut:** chỉ dùng khi user yêu cầu. Điều khiển bằng `agent-desktop`, phần không có ref mới dùng computer use (ảnh chụp), vì cách này chậm và tốn token. Không mua mục Pro, bỏ tick đồng bộ cloud, không chia sẻ lên mạng.

## 3. Các bước cài (agent tự làm)

### 3.0 Chọn thư mục và kiểm tra máy
- Gọi `SK` là thư mục skills của công cụ:
  - Claude Code: `~/.claude/skills`;
  - Codex: `~/.agents/skills`;
  - công cụ khác: một thư mục cố định, rồi trỏ hướng dẫn của công cụ tới các `SKILL.md`.
- Chọn 3 thư mục, ưu tiên ổ còn nhiều chỗ (cần khoảng 10 GB):
  - `MODELS` cho model và venv (máy gốc: `E:/vedit-models`);
  - `WORK` cho file làm việc (máy gốc: `E:/vedit-work`);
  - `OUT` cho thành phẩm (máy gốc: `E:/Claude Edit Video`).
  - Không rõ thì hỏi user **một câu**: muốn lưu video thành phẩm ở đâu.
- Đặt biến môi trường lâu dài (Windows: `setx`; Mac/Linux: `~/.zshrc` hoặc `~/.bashrc`):
  `VEDIT_MODELS=MODELS`, `VEDIT_WORK=WORK`, `VEDIT_OUT=OUT`, `PYTHONUTF8=1`.
  - Nếu ổ hệ thống đầy, khi chạy lệnh nặng đặt thêm `TMP=TEMP=WORK/tmp`, `HF_HOME=MODELS/hf`, `PIP_CACHE_DIR=MODELS/pip-cache`, `npm_config_cache=MODELS/npm-cache`.
  - Emoji trên Mac/Linux: đặt `VEDIT_EMOJI_FONT` (Mac: `/System/Library/Fonts/Apple Color Emoji.ttc`).
- Phần mềm cần có (thiếu thì tự cài):
  - Windows: `winget install Gyan.FFmpeg Git.Git Python.Python.3.11 OpenJS.NodeJS.LTS`;
  - Mac: `brew install ffmpeg git python@3.11 node`.
  - Cần Python ≥ 3.10 và Node ≥ 18. Node chỉ dùng cho mrtkeyword.

### 3.1 vedit + house style
```bash
git clone https://github.com/onetwothird/vedit.git "$SK/vedit"
cd "$SK/vedit" && git checkout 605a3a99ddd138c1a7cab28f20ead216d5a77a6a
python -m pip install -e ".[all]"        # hoặc: python -m pip install -r requirements.txt
python -m pip install "yt-dlp[default]"   # nhận link YouTube/TikTok/Facebook (pipeline.py fetch; cần Node.js cho YouTube)
```
1. Tách mọi khối `<!-- FILE: vedit/... -->` ở cuối file này ra `"$SK/vedit/..."`, giữ nguyên văn. Có thể dùng script tách ở mục 5.
2. Áp bản vá trong thư mục vedit:
   - chạy `git apply house/vedit-local.patch`;
   - lưu bản đã vá: `mkdir -p house/patched && cp scripts/{captions,edl,render}.py house/patched/`.
   - Nếu `git apply` lỗi vì repo đã đổi: đọc patch và sửa tay. Patch ngắn, mỗi hunk có ghi ý định.
3. Chèn đoạn sau vào `"$SK/vedit/SKILL.md"`, ngay dưới đoạn mở đầu (trước "## Pick the workflow"):
   > **House style (this user):** for Vietnamese talking-head videos, follow `SKILL/styles/thien-talking-head-vn.md` (tight jump cuts with alternating zoom, Anton yellow section headers, center keyword pop-ups with icons, Montserrat white captions with yellow active word, infographic for numbers, quiet lo-fi + pop/whoosh SFX). Read it before editing; analyze with `--language vi`. **Workflow for this user's videos: follow `SKILL/house/PLAYBOOK.md`** (one `project.json` per video, run by `house/pipeline.py`: new → analyze → plan → all → check).
4. Tải trước model whisper:
   ```bash
   python "$SK/vedit/scripts/vedit.py" doctor
   python -c "from faster_whisper import WhisperModel; WhisperModel('medium', device='cpu', compute_type='int8')"
   ```
   Lệnh thứ hai chạy với `HF_HOME=MODELS/hf`.
5. Mở `house/PLAYBOOK.md`, sửa mục "Lưu ý máy này" theo máy mới (ổ đĩa, thư mục, GPU).

### 3.2 effects
```bash
git clone https://github.com/Vibha-Ramprakash/claude-video-effects.git "$SK/effects"
cd "$SK/effects" && git checkout 60840acc7e126a5e34068276a23e912ec4c8c34c && rm -rf .git
```
- **Mac/Linux:** chạy `bash scripts/setup.sh`, chờ in ra `READY`.
- **Windows:**
  ```bash
  python -m venv MODELS/effects-venv
  MODELS/effects-venv/Scripts/python -m pip install -r requirements.txt
  ```
  Sau đó tạo junction: `mklink /J "%SK%\effects\.venv" "MODELS\effects-venv"`.
- Chèn vào đầu `SKILL.md` của effects (ngay dưới tiêu đề) một mục "## This machine — read first". Mục này ghi:
  - **chỉ dùng skill này khi Bước 0 trong PLAYBOOK chọn nó** (user gọi tên hoặc yêu cầu đúng loại việc), không tự thêm vào mọi video;
  - đường dẫn python của venv; venv đã cài nên đừng chạy lại setup.sh;
  - luôn `export PYTHONUTF8=1` (Windows báo lỗi cp1252 nếu thiếu);
  - lấy thời điểm từng từ bằng transcript của vedit (`vi`/`medium`) thay vì `words.py`;
  - **áp effects lên bản cắt sạch chưa in chữ**, chỉ 2–4 hiệu ứng cho mỗi video 1–2 phút;
  - quy tắc chung xem `vedit/house/PLAYBOOK.md`.

### 3.3 mrtkeyword
```bash
git clone https://github.com/Phucanh-MRT/mrtkeyword.git MODELS/mrtkeyword-pkg
cd MODELS/mrtkeyword-pkg && git checkout 6b5da2607dbf4686a9cd52f56d712c079fe33f0c
```
- **Windows, ổ hệ thống còn nhiều chỗ:** chạy `CAI-DAT.bat`. File này tự cài và tự gắn skill vào Claude Code lẫn Codex.
- **Ổ hệ thống đầy, hoặc Mac:** làm tay như máy gốc. `SKM = MODELS/mrtkeyword-pkg/mrtkeyword`.
  1. Tạo venv và cài thư viện:
     ```bash
     python -m venv SKM/tools/.venv
     SKM/tools/.venv/Scripts/python -m pip install faster-whisper soundfile numpy "opencv-python-headless<5"
     ```
     Mac dùng đường dẫn `bin/python` thay cho `Scripts/python`.
  2. Cài torch:
     - không có GPU, hoặc GPU đời cũ như GTX 10xx: `pip install torch --index-url https://download.pytorch.org/whl/cpu`;
     - có NVIDIA đời mới: dùng index `cu126`.
  3. Tải model tách người: tải `https://github.com/PeterL1n/RobustVideoMatting/releases/download/v1.0.0/rvm_mobilenetv3_fp32.torchscript` về `SKM/tools/models/rvm/`.
  4. Tải Whisper: chạy `WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')` với `HF_HOME=SKM/tools/models/hf`.
  5. Cài Remotion: trong `SKM/template` chạy `npm install --no-audit --no-fund`, rồi `npx remotion browser ensure`.
  6. Gắn skill:
     - Windows: `mklink /J "%SK%\mrtkeyword" "SKM"`;
     - Mac: `ln -s SKM "$SK/mrtkeyword"`.
- Chèn vào `SKM/SKILL.md`, ngay trước "## Quy trình", mục "## Máy này — đọc trước" với các ý sau:
  - **chỉ dùng skill này khi Bước 0 trong PLAYBOOK chọn nó** (user gọi tên hoặc yêu cầu đúng loại việc), không tự thêm vào mọi video;
  - Đường dẫn gói, và ghi rõ đừng chạy lại `CAI-DAT.bat` nếu đã cài tay.
  - Biến env khi chạy: `PYTHONUTF8`, `TMP`, `npm_config_cache`.
  - Thư mục: dự án ở `OUT = WORK`; thành phẩm chép vào `OUT/<Ten>_9x16_MRT.mp4` cùng `_cover.png` và `_caption.md`.
  - Tốc độ đo được trên CPU: nghe lời khoảng 4 phút cho 25 s đầu (kể cả nạp model); render khoảng 7× thời lượng video.
  - Chọn đoạn hay: skill **không tự chọn**. Agent đọc transcript, chọn đoạn hay để ra 1–2 phút, rồi bỏ phần còn lại bằng `prep_input.py --remove-words a-b,c-d`. Cách khác: cắt bản 9:16 sạch bằng vedit rồi chạy với `--no-cut`.
  - Quy tắc chung xem `vedit/house/PLAYBOOK.md`.

### 3.4 agent-desktop (điều khiển CapCut và app desktop)
```bash
mkdir -p MODELS/agent-desktop && cd MODELS/agent-desktop && npm install --no-audit --no-fund agent-desktop@1.3.1
```
- Gói npm chứa sẵn file chạy cho mọi hệ điều hành, kèm file `.sha256`. Script postinstall chỉ tải từ GitHub release của vercel-labs và có kiểm checksum.
- Windows:
  - chép `node_modules/agent-desktop/bin/agent-desktop-win32-x64.exe` thành `MODELS/agent-desktop/agent-desktop.exe`, kiểm sha256 khớp file `.sha256`;
  - không cần cấp quyền.
- Mac:
  - dùng `node_modules/.bin/agent-desktop`, hoặc `brew install agent-desktop`;
  - chạy `agent-desktop permissions --guide` để cấp quyền Accessibility (user tự bấm cấp).
- Lấy skill:
  ```bash
  git clone --depth 1 https://github.com/vercel-labs/agent-desktop.git TMP/ad
  cd TMP/ad && git fetch --depth 1 origin ce2ddf07226346818de2a1c6bae9869cfad142df && git checkout ce2ddf07226346818de2a1c6bae9869cfad142df
  ```
  Chép `skills/agent-desktop` và skill nền tảng (`skills/agent-desktop-windows`, `-macos` hoặc `-linux`) vào `$SK/`.
  Cách khác: `agent-desktop skills get desktop` và `skills get platform` in ra hướng dẫn đúng phiên bản.
- Chèn vào đầu `$SK/agent-desktop/SKILL.md` mục "## This machine — read first" với các ý:
  - **chỉ dùng skill này khi Bước 0 trong PLAYBOOK chọn nó** (user gọi tên hoặc yêu cầu đúng loại việc), không tự thêm vào mọi video;
  - đường dẫn file chạy;
  - mặc định headless; `type`, `right-click`, `double-click` cần `--headed`, nên ưu tiên `set-value`;
  - cửa sổ đang thu nhỏ thì chạy `restore` trước;
  - app Electron/CEF thì thêm `--timeout-ms`; riêng CapCut 9.9 không mở cây UIA, nên agent-desktop chỉ dùng để launch/restore, còn bên trong CapCut dùng computer use;
  - **ưu tiên agent-desktop hơn computer use bằng ảnh** cho CapCut và hộp thoại. Phần timeline/canvas không có ref thì mới dùng ảnh chụp.
- Kiểm tra: chạy `agent-desktop status` và `agent-desktop list-windows`.

### 3.4b fast-anything (tăng tốc dự án code; không bắt buộc cho video)
- Repo github.com/EL4CTEO/fast-anything, commit `c3e3dc5b5530ae158509b1208bafce6bc8d97643`, CLI v0.9.0.
- Cài CLI: trong `E:/dev-tools/fast-anything` chạy `npm i @el4cteo/fast-anything@0.9.0`.
- Chép `skills/fast-anything/SKILL.md` vào `~/.claude/skills/fast-anything/`, rồi thêm mục "This machine" ghi đường dẫn exe.
- Rust chỉ cài khi thật sự cần port (hỏi user trước). Cài lên E: với toolchain GNU.
- Phương pháp:
  1. `scan` với tải thật;
  2. sửa rẻ trước (numpy, scipy, cache…);
  3. chứng minh kết quả giống hệt bằng cách chạy lại các lần gọi đã ghi;
  4. báo trước/sau cho toàn app.

### 3.5 Ghi nhớ
- Lưu sở thích ở mục 2 vào bộ nhớ lâu dài của công cụ:
  - Claude Code: memory hoặc CLAUDE.md;
  - Codex: AGENTS.md.
- Ghi kèm một dòng: "Edit video → đọc `~/.claude/skills/vedit/house/PLAYBOOK.md` trước, làm Bước 0 (chọn skill phù hợp, không dùng hết)."

### 3.6 Kiểm tra rồi báo user
1. `python "$SK/vedit/house/pipeline.py"` in ra phần hướng dẫn.
2. `python "$SK/vedit/house/polish.py" -h` chạy được; `python "$SK/vedit/house/sfxlib.py" --list` in ra 29 âm.
   Font khác máy gốc thì chạy lại phép hiệu chỉnh libass (mô tả đầu `layout.py`) và sửa `ASS_EM / GLYPH_DY / GLYPH_HALF` nếu lệch.
3. Kiểm tra effects: `PYTHONUTF8=1 <venv python> "$SK/effects/scripts/fx.py" --help`.
4. Kiểm tra mrtkeyword: `<venv python> SKM/scripts/suggest.py -h`.
5. Có video mẫu thì chạy thử 10–20 s mỗi skill, rồi báo user đường dẫn kết quả.
6. Báo user: đã cài gì, ở đâu, chiếm bao nhiêu dung lượng, và lệnh nào còn lỗi (nếu có).

## 4. Tóm tắt kỹ năng (đọc nhanh; chi tiết nằm trong PLAYBOOK và style guide bên dưới)

### 4.0 Chọn skill trước
Xem bảng "Bước 0" ở đầu PLAYBOOK (nhúng bên dưới). Mỗi việc chỉ dùng skill cần thiết.

### 4.1 Quy trình mặc định cho một video quay người nói
Chạy với `pipeline.py` theo thứ tự `new → analyze → (viết project.json) → plan → all (tự chạy qa) → check`:
- Đọc hết transcript, chọn `ranges` theo thứ tự kể chuyện, hook đặt lên đầu, tổng khoảng 90–100 s.
- Chia video thành `sections` (header vàng); khoảng 4–5 s lại có một `keywords`; dùng `pills` khi người nói liệt kê; dùng `cards` cho số liệu.
- Clip nào ghi `NO FACE` thì xem frame rồi điền `crop`; cảnh cận tay bị mờ thì thêm vào `no_zoom`.
- `plan` tự cắt tiếng ậm ừ (ờ, ừm, à đứng riêng, từ lặp) và khoảng lặng trên 0,25 s; từ cần bỏ thêm thì ghi vào `drop`.
- `build` chạy layout guard R1–R8:
  - mỗi lúc chỉ 1 keyword;
  - không đè tiêu đề, phụ đề, pills hay mặt;
  - vừa 80% bề ngang;
  - chừa 16% đáy cho UI TikTok;
  - âm thanh cách nhau ≥ 0,3 s.
  Kết quả ghi ở `layout_report.txt`.
- Mỗi keyword tự có âm minh họa theo nghĩa (tiền → cash, sức khỏe → heartbeat, rủi ro → alarm…). Âm nền ngoại cảnh khai báo trong `ambience`.
- `qa` phải ra PASS, sau đó xem contact sheet bằng mắt: mặt không bị cắt, phụ đề đúng chính tả.

### 4.2 Thứ tự khi user muốn nhiều hiệu ứng
1. Cắt bản 9:16 sạch, chưa có chữ.
2. Thêm hiệu ứng bằng **effects** (2–4 cái).
3. Dùng vedit thêm header, keyword, phụ đề, nhạc.
4. Nếu user muốn: chạy `polish.py` để ra bản `_Motion`: whip ở chuyển đoạn, push-in chậm, rung khi keyword hiện, thanh tiến trình.

### 4.2b Video dài / link → nhiều short (phương pháp học từ AutoClip)
- Link thì chạy `pipeline.py fetch URL Ten`.
- Đọc transcript và làm theo 4 bước:
  1. dàn ý phủ kín nội dung;
  2. cắt mốc ở ranh giới tự nhiên (20–60 s mỗi short);
  3. chấm điểm 0–1 theo 4 tiêu chí: giá trị thông tin, cảm xúc, khả năng lan truyền, trọn vẹn;
  4. chọn 3–5 đoạn điểm cao nhất, mỗi đoạn là một project.
- Mỗi short kèm `_publish.md`: tiêu đề bám nội dung, không giật tít, ≤ 60 ký tự; caption và hashtag; ảnh bìa.
- App AutoClip chỉ cài khi user muốn tự bấm giao diện và có API key: `claude mcp add autoclip -- uvx autoclip-mcp`.

### 4.3 Dùng mrtkeyword thay thế
Dùng khi user muốn kiểu "TikTok keyword" (nền cam, Montserrat Black), hoặc chỉ có file giọng đọc. Không trộn chữ của hai hệ style trong cùng một video.

### 4.4 Thông số style Thiên
| Thành phần | Thông số |
|---|---|
| Header | Anton 150, vàng `#FFD400` |
| Keyword | Anton 215 (layout tự giảm nếu thiếu chỗ), vàng; xanh `#1E90FF` cho ý trái ngược; emoji 3D bên phải; ngay dưới phụ đề |
| Phụ đề | Montserrat ExtraBold, trắng, từ đang nói tô vàng, 2–3 từ mỗi lần |
| Zoom xen kẽ | 1.0 ↔ 1.15 |
| Chuyển đoạn | flash trắng + whoosh + impact trầm |
| SFX keyword | âm theo nghĩa (sfxlib), pill = bubble cao dần |
| Nhịp | khoảng lặng ≤ 0,25 s, cắt ậm ừ |
| Nhạc nền | lo-fi tự tổng hợp, volume 0.09, có ducking |
| Màu | contrast 1.06, saturation 1.12 |
| Âm lượng | −14 LUFS |

## 5. Script tách file (agent chạy sau khi lưu file .md này xuống máy)
```python
import re, sys, pathlib
md = pathlib.Path(sys.argv[1]).read_text(encoding="utf-8")
root = pathlib.Path(sys.argv[2]).expanduser()          # = SK (thư mục skills)
for path, body in re.findall(r"(?m)^<!-- FILE: ([^\n]+?) -->\n`{5}[a-z]*\n(.*?)\n`{5}$", md, re.S):
    dst = root / path
    dst.parent.mkdir(parents=True, exist_ok=True)
    dst.write_text(body + "\n", encoding="utf-8")
    print("wrote", dst)
```
Lưu script thành `extract.py` rồi chạy `python extract.py VIDEO-SKILLS-KIT.md ~/.claude/skills` **sau** khi clone vedit ở bước 3.1.

---

## 6. File nhúng (tạo lại nguyên văn)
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
    out = Path(sys.argv[1] if len(sys.argv) > 1 else Path(os.environ.get("VEDIT_OUT", "E:/Claude Edit Video")) / "VIDEO-SKILLS-KIT.md")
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
