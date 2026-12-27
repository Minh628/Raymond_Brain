---
type: project-state
project: "agent-skill"
track: "general"
workspace: "~/.agents/skills"
extra_workspaces: "~/.gemini/config/rules, ~/Desktop/Raymond_Brain"
knowledge_tags: "skills, rules, memory, security, ooad"
status: active
phase: "Self-Improving Loop v3 (TS generic/hook outline, FTS5 v3 anti-wrong-hit & slash-FP=0, Context-Rot burst guard, pushed 4 repos)"
updated: 2026-12-27
index: "[[INDEX]]"
---

# STATE — agent-skill

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `Self-Improving Loop v3` | `~/.agents` `HEAD: d1e4741` (pushed, sạch), `~/.gemini/config/rules` `HEAD: 802e84b` (pushed, sạch), `GearGo_Webapp` `.graphifyignore` `HEAD: f5c0a0c` (pushed), `~/Desktop/Raymond_Brain` `HEAD: 4544e5c` (chuẩn bị commit & push `end`)
- **Mạch phiên trước:** Chạy 1 vòng Weekly Self-Improving Loop v3 đo thật Trước/Sau + `/deep-clarify` (tra GitHub 27/12/2026: `RTK`, `mcp-server-bm25-code-search`, Aider AST repo-map) diệt triệt để các lỗi im lặng & báo sai trên 3 trụ cột 0-dep Python stdlib: (1) `dev-core` (`code_outline.py`, `git_guard.py`): bắt TS generic `function request<T>` (`apiClient.ts` 11→13 symbols), fix inline return brace `Promise<{...}>` (`requestBlob` `L200-L203`→`L200-L249`), chặn `type ...;` ngó dòng kế (`ProductDetailLoadStatus` `L9-L18`→`L9`), diệt báo oan `[method] useEffect` ở `code_outline` & `repo-map`, bắt thêm `useCallback` (`sendMessage`/`resetSession`) & `export const apiClient = {`, và fix `git_guard.py` không chặn file đang xóa (`D`) khi dọn rác `.pyc`; (2) `raymond-brain` (`brain_memory.py` FTS5 v3, `brain_ops.py`) & `brain_hooks.py`: loại slash command (`/deep-clarify`, `/quick-ship`, `/dev-core` → FP 3/3→0/3), loại tên dự án (`geargo`) khỏi `_is_tech_token` boost + tách chunk riêng cho dòng `Ngõ cụt` WorkLog + trích matched-line snippet (diệt Wrong-Hit `MSB3027` & `375px` — từ sai ngữ cảnh sang 100% trúng dòng `Ngõ cụt`), siết prefix match (`len >= 6` hoặc tech token — chặn `"tràn"`→`"transaction"`), làm sạch `dream-prep` (lọc đầu bullet `Ngõ cụt/Gotcha`, bỏ `STATE.md`/`INDEX.md`), và thêm chốt `turns >= 4` cho `STEP_THRESHOLDS (120/220)` ở Context-Rot Guard; (3) `graphify-first.md`: bổ sung hướng xử lý `Ambiguous`/property noise (`+2/-2` dòng, giữ nguyên `[XÁC NHẬN RULE]` và `backend/Models/`), gỡ track `.pyc` cũ khỏi `~/.agents` và push sạch cả 4 repo theo yêu cầu user.
- **Verified:** `PASS (code_outline.py --self-test PASS 197ms; dev_ops.py self-test 6/6 PASS 1787ms; brain_ops.py self-test 19/19 PASS 1714ms; brain_hooks.py --self-test 10/10 PASS 620ms; Auto-Recall bench 16/16: Core TP=6/6 TN=4/4 FP=0/4 + Stress TP=2/2 TN=4/4 FP=0/4, 0 Wrong-Hit; Context-Rot heavy burst turn 2-3 = 0 false trigger; git-guard 0 blocker trên 4/4 repo)`
- **Exact Resume Point:** Toàn bộ 4 repo đã sạch & push lên `origin/main` (`~/.agents@d1e4741`, `rules@802e84b`, `GearGo_Webapp@f5c0a0c`, `Raymond_Brain`). Mục kế tiếp tùy chọn là nợ kỹ thuật tách `brain_memory.py` (609L) & `brain_ops.py` (714L) xuống `<= 300L` hoặc chạy chu kỳ Self-Improving Loop tuần sau.
- **Active Queue:**
  - `[x]` Vòng Self-Improving Loop v2 & v3 đo thật Trước/Sau trên 3 trụ cột (`dev-core`, `raymond-brain` + `brain_hooks.py`, `graphify`)
  - `[x]` Gỡ `.pyc` khỏi Git index, chạy `git-guard --all` (0 blocker), commit & push sạch 4 repo (`GearGo_Webapp`, `~/.agents`, `~/.gemini/config/rules`, `~/Desktop/Raymond_Brain`)
  - `[ ]` (Tùy chọn nợ kỹ thuật) Tách nhỏ `brain_memory.py` (609L) & `brain_ops.py` (714L) xuống `<= 300L` khi có đợt refactor tiếp theo → **DoD:** `diff-check` 0 `file_too_long` và 19/19 `self-test` PASS
- **In-Flight:** Không có (cả 4 repo sạch & đã đẩy `origin/main`; `~/.gemini/config/hooks/brain_hooks.py` ngoài Git đã đồng bộ và 10/10 PASS).
- **Recent Symbols / Interfaces:** `code_outline.py` (`_find_paren_block_end`, `_find_brace_block_end` inline-return-brace safe, `TS_JS_PATTERNS` `hook`/`obj`/generic `fn`), `git_guard.py` (bỏ qua dòng `D` khi `--all`), `brain_memory.py` (`FTS_SCHEMA_VER="3"`, `SLASH_CMD_RE`, `DREAM_META_FILES`, `DREAM_DEADEND_LINE_RE`, `_project_stop_tokens`, `_extract_best_snippet`), `brain_hooks.py` (`MIN_TURNS_FOR_STEP_GUARD=4`).
- **Micro-Decisions:** Giữ nguyên `backend/Models/` trong `GearGo_Webapp/.graphifyignore` và xử lý `Ambiguous` bằng luật ở `graphify-first.md`; gắn chốt `turns >= 4` cho `STEP_THRESHOLDS`; đẩy nợ tách file `brain_memory.py`/`brain_ops.py` sang đợt riêng; luôn giữ nguyên tắc "script làm kính lúp high-precision, thà TN im lặng còn hơn FP/Wrong-Hit".
- **Ngõ cụt (Cấm lặp):** `_split_markdown_chunks` cắt `sec[:900]` trên `WorkLog` làm mất hẳn dòng `Ngõ cụt` nằm cuối phiên → luôn tách riêng dòng `Ngõ cụt` WorkLog thành chunk độc lập; prefix match `len>=4` khiến `"tràn"` (`tran`) khớp nhầm `"transaction"` → chỉ cho prefix với từ `>= 6` ký tự hoặc tech token; tên dự án CamelCase (`GearGo`) không được tính là `tech_hits` kẻo chặn fallback mã lỗi thật (`MSB3027`); `_build_signature_candidate` không dừng tại `=>` khiến `useEffect(() => {` ăn sang dòng dưới và bị bắt thành `[method]`.
- **Blocker:** Không có.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `~/.agents/skills/dev-core/scripts/code_outline.py` [`_find_brace_block_end`, `_build_signature_candidate`, `outline_brace_lang`] — parser TS/C# v3
  - `~/.agents/skills/dev-core/scripts/_dev_lib/git_guard.py` [`run_git_guard`] — pre-flight guard (bỏ qua file xóa `D`)
  - `~/.agents/skills/raymond-brain/scripts/brain_memory.py` [`_split_markdown_chunks`, `sanitize_fts_query`, `_extract_best_snippet`, `recall_memory`, `build_dream_prep`] — FTS5 v3 anti-wrong-hit
  - `~/.gemini/config/hooks/brain_hooks.py` [`handle_pre_invocation`, `MIN_TURNS_FOR_STEP_GUARD`] — Context-Rot burst guard & Auto-Recall
  - `~/.gemini/config/rules/graphify-first.md` [`L1-L18`] — định tuyến 3 tầng + fallback `Ambiguous`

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
