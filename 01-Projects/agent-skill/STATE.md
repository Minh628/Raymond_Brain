---
type: project-state
project: "agent-skill"
track: "general"
workspace: "~/.agents/skills"
extra_workspaces: "~/.gemini/config/rules, ~/Desktop/Raymond_Brain"
knowledge_tags: "skills, rules, memory, security, ooad"
status: active
phase: "Self-Improving Loop v4 (strict_project FTS5 v4 0-leak/0-FP, _brain_lib <=300L, repo-map 2-stage + diff-check --base, dream-prep newest-first — chờ review diff)"
updated: 2026-12-27
index: "[[INDEX]]"
---

# STATE — agent-skill

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `Self-Improving Loop v4` | `~/.agents` `HEAD: d1e4741` (`dirty=9`, chờ review diff & commit), `~/.gemini/config/rules` `HEAD: 802e84b` (sạch, 0 sửa), `~/Desktop/Raymond_Brain` `HEAD: e7f7659` (`end` v4 chưa commit), `~/.gemini/config/hooks/brain_hooks.py` (ngoài Git, đã đồng bộ 12/12 PASS), `GearGo_Webapp` sạch (0 sửa)
- **Mạch phiên trước:** Chạy trọn 1 vòng Weekly Self-Improving Loop v4 đo thật Trước/Sau + `/deep-clarify` (tra cứu 27/12/2026: SQLite FTS5 strict project scoping, deterministic PR diff gates, Aider repo-map ranking) triển khai 3 gói + tách `_brain_lib/` `<= 300L`: (1) `raymond-brain` + `brain_hooks.py`: thêm `strict_project=True` (Hook + CLI `--project`, kèm `--all-projects` ở CLI) diệt 3/10 vụ rò dự án chéo & FP chat thường; sửa `_split_markdown_chunks` chỉ gắn `deadend` đúng đầu bullet (`DREAM_DEADEND_LINE_RE`) tránh `Mạch phiên trước` bị gán oan; tách tầng `worklog_deadend` (`FTS_SCHEMA_VER="4"`) + xếp hạng theo `(len(tech_hits), score)` trong `brain_hooks.py` diệt Wrong-Hit (`Assert.DoesNotContain`/`u200B` thắng `INV-05`); bổ sung stopwords chat Việt; (2) `dev-core`: 2-stage pre-filter + giảm syscall NTFS (`to_posix`, lọc `suffix` trước `stat`) tăng tốc `repo-map --query` `-41%` đến `-67%` (`Chatbot` `2557→834ms`, `DonThue` `2271→985ms`) + đẩy `Controller`/`Service` lên đầu trước `Seeder`/`DTO`; thêm `diff-check --base <git-ref>` audit commit/PR khi working tree sạch (`HEAD~3..HEAD`: `453ms`, 23 files); (3) `dream-prep` + nợ `<= 300L`: đảo WorkLog/Phiên mới→cũ (hết sót 4 gotcha n8n `2026-12-25`), bóc prefix thừa + cắt trọn từ, tích hợp `STALE_REFS`, chống đúp basename `SKILL.md`; tách `brain_memory.py` (`609→45L`) & `brain_ops.py` (`714→267L`) vào `_brain_lib/` (8/8 file `<= 267L`, 0 `file_too_long`).
- **Verified:** `PASS (code_outline.py --self-test PASS 205ms; dev_ops.py self-test 6/6 PASS 3915ms; brain_ops.py self-test 24/24 PASS 1527ms; brain_hooks.py --self-test 12/12 PASS 444ms; Auto-Recall bench 16/16: Core TP=6/6 FN=0/6 TN=4/4 FP=0/4 + Stress TP=2/2 TN=4/4 FP=0/4, Cross-Project Leaks=0, Wrong-Hits=0; git-guard ~/.agents 0 blocker; diff-check ~/.agents 0 file_too_long trên raymond-brain)`
- **Exact Resume Point:** `~/.agents` (`git -C ~/.agents status -s` & `git -C ~/.agents diff --stat`) — Chờ user review diff toàn bộ 9 thay đổi ở `~/.agents` (+ `~/Desktop/Raymond_Brain`) rồi mới `git commit`/`git push`.
- **Active Queue:**
  - `[x]` Vòng Self-Improving Loop v4 (Gói 1: `strict_project` FTS5 v4 & anti-Wrong-Hit/FP; Gói 2: `repo-map` 2-stage + `diff-check --base`; Gói 3: `dream-prep` newest-first + `STALE_REFS`)
  - `[x]` Dọn dứt điểm nợ `INV-03`: tách `brain_memory.py` (`609→45L`) & `brain_ops.py` (`714→267L`) vào `_brain_lib/` (8/8 file `<= 267L`, 0 vỡ API caller)
  - `[/]` Chờ user review diff & xác nhận `git commit` / `git push` cho `~/.agents` và `~/Desktop/Raymond_Brain` → **DoD:** `git status -s` sạch & `origin/main` đồng bộ
- **In-Flight:** Uncommitted ở `~/.agents` (8 file sửa + thư mục mới `skills/raymond-brain/scripts/_brain_lib/` gồm 6 file `<= 222L`), `~/Desktop/Raymond_Brain` (`STATE.md`, `WorkLog/2026-12-27.md`, `INDEX.md`), và `~/.gemini/config/hooks/brain_hooks.py` (ngoài Git).
- **Recent Symbols / Interfaces:** `_brain_lib/{__init__,fts_index,fts_recall,dream_stale,state_ops,self_test}.py` (`FTS_SCHEMA_VER="4"`, `strict_project`, `worklog_deadend`, `_dedupe_session_files`, `_clean_truncate`), `brain_ops.py` (`--all-projects`, `STALE_REFS` trong `cmd_dream_prep`), `brain_hooks.py` (`wl_dead_hits` + multi-tech dominance), `code_outline.py` (`extract_outline(path, text=None)`), `repo_map.py` (`_layer_priority_delta`, 2-stage pre-filter), `diff_check.py` (`run_diff_check(..., base_ref="")`, `--base`), `_dev_lib/__init__.py` (fast `to_posix` + suffix-before-stat).
- **Micro-Decisions:** Cả Hook lẫn CLI `recall --project` mặc định cô lập chặt `strict_project=True` (kèm `--all-projects` ở CLI); tách `_brain_lib/` giữ façade mỏng re-export đủ symbol để 0 phá caller; giữ nguyên `graphify-first.md` (18L), `GearGo_Webapp/.graphifyignore` (`backend/Models/`) và 0 phình `SKILL.md`/Rules.
- **Ngõ cụt (Cấm lặp):** `recall_memory` chỉ dùng `p_boost=0.85` khiến `agent-skill`/`trading-indicator` rò sang `geargo-webapp` → bắt buộc `strict_project=True` (chỉ dự án hiện tại + `02-Knowledge/`); kiểm `"ngõ cụt" in clean.lower()` gắn nhầm `Mạch phiên trước` thành `deadend` → luôn khớp đầu bullet `DREAM_DEADEND_LINE_RE`; `dream-prep` duyệt cũ→mới cắt `[:8]` làm mất 100% gotcha mới nhất → luôn duyệt ngược mới→cũ; `to_posix` gọi `.resolve()` lặp trên mỗi file làm chậm NTFS → dùng `relative_to` trước.
- **Blocker:** Không có.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `~/.agents/skills/raymond-brain/scripts/_brain_lib/fts_recall.py` [`recall_memory`] — FTS5 v4 `strict_project` & ranking
  - `~/.agents/skills/raymond-brain/scripts/_brain_lib/dream_stale.py` [`build_dream_prep`, `DREAM_DEADEND_PREFIX_RE`] — newest-first & `STALE_REFS`
  - `~/.gemini/config/hooks/brain_hooks.py` [`handle_pre_invocation`] — Auto-Recall `strict_project` + multi-tech dominance
  - `~/.agents/skills/dev-core/scripts/_dev_lib/repo_map.py` [`build_repo_map`, `_layer_priority_delta`] — 2-stage pre-filter & core ranking
  - `~/.agents/skills/dev-core/scripts/_dev_lib/diff_check.py` [`run_diff_check`] — hỗ trợ `--base <git-ref>`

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
| **Intelligence Loop v1 (`diff-check`, `repo-map`, `brain_hooks`)** | ✅ | `~/.agents/skills/dev-core/scripts/_dev_lib/{diff_check,repo_map}.py`, `~/.agents/skills/raymond-brain/scripts/brain_memory.py`, `~/.gemini/config/hooks/brain_hooks.py` |
| **Self-Improving Loop v4 (`_brain_lib/` <=300L, FTS5 v4, `diff-check --base`)** | ✅ | `~/.agents/skills/raymond-brain/scripts/_brain_lib/{__init__,fts_index,fts_recall,dream_stale,state_ops,self_test}.py`, `~/.agents/skills/dev-core/scripts/_dev_lib/{__init__,repo_map,diff_check}.py` |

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
