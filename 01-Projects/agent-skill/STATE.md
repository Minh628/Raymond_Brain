---
type: project-state
project: "agent-skill"
track: "general"
workspace: "~/.agents/skills"
extra_workspaces: "~/.gemini/config/rules, ~/Desktop/Raymond_Brain"
knowledge_tags: "skills, rules, memory, security, ooad"
status: active
phase: "CPU Scripts v1 Shipped (dev-core & ooad-sdlc)"
updated: 2026-12-27
index: "[[INDEX]]"
---

# STATE — agent-skill

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `CPU Scripts v1 Shipped (dev-core & ooad-sdlc)` | `~/.agents` `HEAD: 7d32551` (clean, pushed), `~/.gemini/config/rules` `HEAD: aecbd80` (clean, synced), `~/Desktop/Raymond_Brain` `HEAD: 2fac271` (chờ commit `end`)
- **Mạch phiên trước:** Đã kiểm toán 10 skill trong `~/.agents/skills/` và phỏng vấn `/deep-clarify full` chốt chiến lược đẩy tác vụ tất định sang **Python 3 stdlib 0-dep (Read-Only + Template Renderer)**. Đã xây dựng trọn bộ `dev_ops.py` (`_dev_lib/`: `repo-scan`, `debt`, `git-guard` tự redact secret, `test-digest`, `self-test`) và `ooad_ops.py` (`_ooad_lib/`: `audit`, `parity-uc`, `parity-data`, `parity-seq` cân bằng nhánh `alt/else` + BCE, `render` stdout/`--out` chống ghi đè, `self-test`), nối vào 9 file `SKILL.md`/`references/` (dùng `<skill-dir>/scripts/...` kèm fallback thủ công theo `INV-02`), thêm `.gitignore` cho `~/.agents` và push lên `raymond_skills`.
- **Verified:** `PASS (dev_ops.py self-test 4/4 PASS; ooad_ops.py self-test 5/5 PASS; chạy Read-Only thực tế trên GearGo_Webapp 894 file + dogfood git-guard trên ~/.agents 0 blocker; mọi module 60–194 dòng <= 300 dòng)`
- **Exact Resume Point:** Nếu mở rộng tiếp sang đợt 2, mở `~/.agents/skills/ai-eval-lab/SKILL.md` [Mục 1–4] hoặc `~/.agents/skills/tech-harvard-cv/SKILL.md` để áp dụng cùng pattern CLI mỏng + `_lib/` 0-dep; kiểm tra nhanh hiện trạng bằng `python ~/.agents/skills/dev-core/scripts/dev_ops.py self-test`.
- **Active Queue:**
  - `[x]` Xây dựng bộ CPU scripts 0-dep cho `dev-core` (`dev_ops.py` + `_dev_lib/`) và `ooad-sdlc` (`ooad_ops.py` + `_ooad_lib/`)
  - `[x]` Gắn lệnh gọi script + fallback vào `SKILL.md`/`references/`, chạy `self-test` & kiểm thử Read-Only thực tế, commit + push `raymond_skills`
  - `[ ]` (Tùy chọn Đợt 2) Xây CPU scripts cho `ai-eval-lab`, `tech-harvard-cv` (JSON → HTML A4) hoặc `quick-ship` → **DoD:** Có `self-test` PASS & 0 regression
- **In-Flight:** Không có (toàn bộ `raymond_skills` đã commit `7d32551` & push; `raymond_rules` sạch tại `aecbd80`).
- **Recent Symbols / Interfaces:** `dev_ops.py` (`scan_repo`, `scan_debt`, `run_git_guard`, `digest_tests`), `ooad_ops.py` (`run_audit`, `check_uc_parity`, `check_data_parity`, `check_seq_parity`, `render_template`).
- **Micro-Decisions:** Chọn Python 3 stdlib 0-dep (khớp `brain_ops.py`/`code_outline.py`); trần 300 dòng/file là trần mềm (tách theo trách nhiệm vào `_dev_lib/` & `_ooad_lib/`); output mặc định compact text ít token + cờ `--json`; `render` mặc định in `stdout`, `--out` cấm ghi đè file đã tồn tại; `repo-scan` loại trừ file auto-generated (`Migrations/`, `*.Designer.cs`, `*.min.*`).
- **Ngõ cụt (Cấm lặp):** Python 3.15 `argparse` kiểm `help=` ngay lúc `add_parser` nên dấu `%` trong chuỗi help bắt buộc thoát thành `%%`; regex `FLOAT` tiền tệ tránh dùng `\b` sát `_` (như `total_payable`) mà dùng `[A-Za-z0-9_]*`.
- **Blocker:** Không có.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `~/.agents/skills/dev-core/scripts/dev_ops.py` [`build_parser`, `main`] — CLI router `dev-core`
  - `~/.agents/skills/ooad-sdlc/scripts/ooad_ops.py` [`build_parser`, `main`] — CLI router `ooad-sdlc`
  - `~/.agents/skills/dev-core/SKILL.md` [Mục 1–4] — quy chuẩn nối script `dev-core`
  - `~/.agents/skills/ooad-sdlc/SKILL.md` [Mục 1–2] — quy chuẩn nối script `ooad-sdlc`

## 1. Mục tiêu, Stack & Lệnh Nhanh
- **Mục tiêu:** Hệ sinh thái Global Rules + Agent Skills đa AI/IDE giàu ngữ cảnh thực chiến (không nén thiếu thông tin), độc lập 100%, nối phiên mượt mà (`Raymond_Brain` v3.1), code sạch & UI có bản sắc.
- **Phạm vi:** `~/.gemini/GEMINI.md`, `~/.gemini/config/rules/*.md`, `~/.agents/skills/*`, `~/Desktop/Raymond_Brain/`.
- **Lệnh kiểm chứng:**
  - `python ~/.agents/skills/raymond-brain/scripts/brain_ops.py self-test`
  - `python ~/.agents/skills/raymond-brain/scripts/brain_ops.py context-pack --project agent-skill`
  - `python ~/.agents/skills/raymond-brain/scripts/brain_ops.py verify-end --project agent-skill`

## 2. Bản đồ Nguồn chân lý (Append-Only — CHỈ CỘNG DỒN, CẤM XÓA)
| Hạng mục | TT | Tệp nguồn chân lý |
| :--- | :--- | :--- |
| **5 Global Rules v3.1** | ✅ | `~/.gemini/GEMINI.md`, `~/.gemini/config/rules/{ponytail,graphify-first,raymond-brain,security-standards}.md`, `GEMINI.md.bak` |
| **Dev Core v3.1** | ✅ | `~/.agents/skills/dev-core/{SKILL.md,references/*.md}` |
| **Quick Ship v3.1 + UI Studio** | ✅ | `~/.agents/skills/quick-ship/{SKILL.md,references/ui-studio.md}` |
| **AI Eval Lab v3.1 + Patterns** | ✅ | `~/.agents/skills/ai-eval-lab/{SKILL.md,references/*.md}` |
| **Router & Core Skills v3.1** | ✅ | `~/.agents/skills/{myskill,ooad-sdlc,deep-clarify,security-hunt,raymond-brain,tech-harvard-cv}/SKILL.md` |
| **OOAD References & Templates v3.1** | ✅ | `~/.agents/skills/ooad-sdlc/references/*.md`, `~/.agents/skills/ooad-sdlc/references/templates/*.md` |
| **Raymond_Brain v3.1 & Vault** | ✅ | `~/.agents/skills/raymond-brain/scripts/brain_ops.py`, `~/Desktop/Raymond_Brain/_Templates/*.md`, `INDEX.md` |
| **Báo cáo A/B Cụm 1 (v2.1 vs v3.1)** | ✅ | `~/Desktop/Raymond_Brain/01-Projects/agent-skill/Report/2026-12-13_v2.1-vs-v3.1-Cluster1-AB-Comparison.md` |
| **CPU Scripts `dev-core` & `ooad-sdlc`** | ✅ | `~/.agents/skills/dev-core/scripts/{dev_ops.py,_dev_lib/*.py}`, `~/.agents/skills/ooad-sdlc/scripts/{ooad_ops.py,_ooad_lib/*.py}` |

## 3. Bất biến & Quy tắc Lõi (1 dòng/mục)
- `INV-01`: Giữ 5 file Rules tách riêng bằng tiếng Việt, 0% trùng lặp (0 hardlink `rules/GEMINI.md`); dòng `ĐÃ XONG RULE GLOBAL [...] ĐẠI CA MINH` chỉ ở 4 file `~/.gemini/config/rules/`, riêng `raymond-brain.md` chỉ in khi chạy lệnh Vault.
- `INV-02`: Mọi skill trong `~/.agents/skills/` độc lập 100% (0 hardcode `~/.agents/skills/`, 0 path chéo `quick-ship/references/ui-studio.md` ngoài `quick-ship/`), Soft Hooks tối đa 1–2 skill/lượt.
- `INV-03`: Trần file code/CSS `≤ 250–300 dòng`; tác vụ nhỏ `≤ 150–200 dòng` ít logic giữ gọn 1–2 file có hàm pure ở trên; Video Evidence bắt buộc cho màn mới/tương tác/bug hành vi UI.
- `INV-04`: `security-hunt/SKILL.md` tuyệt đối không có ngoại lệ bỏ qua Scope Lock (0 chuỗi `fast mode`/`tự quyết`).

## 4. Quyết định Kiến trúc & Phương án Loại bỏ
- **Chọn:** Progressive Disclosure 2 tầng cho `ooad-sdlc` (đọc file pha ở bước phỏng vấn; chỉ mở 1 trong 4 file `references/templates/*.md` nguyên văn từ Bản 1 **sau Decision Lock**); `Raymond_Brain` v3.1 giàu ngữ cảnh (`Shift Capsule` 20–35 dòng, `context-pack` tự trích `Phiên cuối` WorkLog + multi-repo `extra_workspaces` + `end-prep` + `checkpoint`).
- **Loại bỏ:** Nén cực đoan kiểu Bản 2 làm mất template 1-shot và mạch phiên; đếm chuỗi `activate == deactivate` thô trên PlantUML `alt/else`; hardcode path tuyệt đối trong skill.

## 5. Bẫy Kỹ thuật & Gotchas
- Trên Windows PowerShell non-TTY, chạy `rg` không truyền đường dẫn `.` sẽ chờ stdin vô hạn → luôn truyền `.` hoặc tên file cụ thể.
- Repo Git gốc của skills là `~/.agents` (nên trích Bản 1 bằng `git show HEAD:skills/<path>`).
- Plugin `figma` + `chrome-devtools-plugin` chiếm ~4.5K tokens đầu phiên khi bật; phiên không dùng có thể tắt tạm trong UI Plugins.

## 6. Liên kết nhanh
- WorkLog: [[01-Projects/agent-skill/WorkLog/2026-12-27|2026-12-27]] | [[01-Projects/agent-skill/WorkLog/2026-12-13|2026-12-13]] | Mục lục: [[INDEX]]
