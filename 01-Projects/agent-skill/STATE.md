---
type: project-state
project: "agent-skill"
track: "general"
workspace: "~/.agents/skills"
extra_workspaces: "~/.gemini/config/rules, ~/Desktop/Raymond_Brain"
knowledge_tags: "skills, rules, memory, security, ooad"
status: active
phase: "Self-Improving Loop v5 — A/B Verified (v5 thắng v4 9.48 vs 8.92, Blind Judge 9.44 vs 8.68 — chờ commit/push)"
updated: 2026-12-29
index: "[[INDEX]]"
---

# STATE — agent-skill

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `Self-Improving Loop v5 (A/B Verified)` | `~/.agents` `HEAD: 862dd8a` (`dirty=15`, 13 sửa + 2 file mới, chờ duyệt `commit`/`push`), `~/.gemini/config/rules` `HEAD: 802e84b` (sạch, 0 sửa), `~/Desktop/Raymond_Brain` `HEAD: 19d88cc` (`dirty=4`: `STATE.md`, `INDEX.md`, `WorkLog/2026-12-29.md`, `Report/2026-12-29_v4-vs-v5-AB-Comparison.md`)
- **Mạch phiên trước:** Chạy thực nghiệm đối chứng Hybrid 3 lớp **`v4` (`git archive 862dd8a`) vs `v5` (Working Tree)** trong sandbox cô lập (`0` sửa repo thật) theo `/deep-clarify` Decision Lock: (1) Đo tĩnh & kiểm tra `INV-01..04`: `v5` giảm Static Frontmatter Tax (`660→653` tok), sửa dứt điểm `INV-03` (`code_outline.py` `341→283L` parity 100%); (2) Benchmark CLI trên PR bẫy + PR sạch + skill độc hại + skill sạch + 73 file nội bộ: `v5` `diff-check` bắt `WARN` (`--strict` exit `2`), 2 `high_risk_removal` + 5 symbols `blast_radius` (trong khi `v4` trả `PASS` trắng), `skill-audit` bắt 7/7 bẫy (`100/100`) với **0% False-Positive** trên mọi mẫu sạch, `brain_ops doctor` đo `5.205` tok/lượt (`187.3ms`, `FTS5=v4`), **0 Regression** trên `context-pack`/`recall`/`code_outline`; (3) 2 Subagent A/B cô lập (`inherit`, đề bài 4-trong-1) được **Blind Judge** chấm mù sau khi đảo nhãn (`X=v5`, `Y=v4`): **`v5` thắng `9.44/10` vs `v4` `8.68/10` (`+0.76`)**; tổng 6 trục: **`v5 = 9.48/10` vs `v4 = 8.92/10` (`+0.56`)**. Lưu báo cáo chính thức vào Vault.
- **Verified:** `PASS ([VERIFIED] run_bench.py v4 vs v5: dev_ops 7/7 vs 6/6, brain_ops 27/27 vs 24/24, code_outline parity 3/3 100%, ooad_ops 5/5; diff-check trap PR v5 WARN/--strict rc=2 vs v4 PASS, clean PR 0 FP; skill-audit super-helper DANGEROUS 100/100 7 findings, clean-helper SAFE 0/100, skills_v5 73 files SAFE 0/100; brain_ops doctor 5205 tok/turn FTS5=v4; Blind Judge X(v5)=9.44 vs Y(v4)=8.68; git status xác nhận 0 file bị sửa ở ~/.agents, rules, GearGo_Webapp)`
- **Exact Resume Point:** `~/Desktop/Raymond_Brain/01-Projects/agent-skill/Report/2026-12-29_v4-vs-v5-AB-Comparison.md` — Chốt lệnh `git commit` / `git push` cho `~/.agents` (`dirty=15`) và `~/Desktop/Raymond_Brain` (`dirty=4`), hoặc cân nhắc vá thêm `SG-MCP-02` (quét hardcoded secret trong `mcp.json`) cho `skill_guard.py` trước khi commit.
- **Active Queue:**
  - `[x]` Triển khai trọn 6 gói Self-Improving Loop v5 (`skill_guard.py`, `diff_check.py` risk+blast, `context_doctor.py`, nén `code_outline.py` `283L`, 7 file Markdown)
  - `[x]` Chạy đối chứng thực nghiệm Hybrid 3 lớp + Blind Judge (`v4` vs `v5`) & xuất báo cáo Vault (`v5` thắng `9.48` vs `8.92`)
  - `[/]` Duyệt `git commit` / `git push` cho `~/.agents` và `~/Desktop/Raymond_Brain` *(tùy chọn bổ sung `SG-MCP-02` vào `skill_guard.py` trước hoặc để Loop v6)* → **DoD:** `git status -s` sạch & `origin/main` đồng bộ
- **In-Flight:** Uncommitted ở `~/.agents` (13 file sửa + 2 file mới `skill_guard.py`, `context_doctor.py`) và `~/Desktop/Raymond_Brain` (`STATE.md`, `INDEX.md`, `WorkLog/2026-12-29.md`, `Report/2026-12-29_v4-vs-v5-AB-Comparison.md`).
- **Recent Symbols / Interfaces:** `skill_guard.py` (`run_skill_audit`, `format_skill_audit`, `_safe_snippet`), `dev_ops.py` (`skill-audit --path --strict --json`), `diff_check.py` (`_classify_risk`, `_extract_symbol`, `_estimate_blast_radius`, `high_risk_removal`), `context_doctor.py` (`run_context_doctor`, `format_context_doctor`), `brain_ops.py` (`doctor --workspace --json`).
- **Micro-Decisions:** Chốt chọn `v5` dựa trên thắng lợi toàn diện ở cả 3 lớp kiểm chứng (`+0.56` tổng 6 trục, `+0.76` Blind Judge); giữ nguyên sandbox đối chứng trong thư mục artifact `scratch/ab_v4_vs_v5/` để đối chiếu; ghi nhận đề xuất `SG-MCP-02` (bắt hardcoded secret trong `mcp.json`) cho vòng sau.
- **Ngõ cụt (Cấm lặp):** Windows PowerShell 5.1 tước dấu ngoặc kép bên trong chuỗi đơn truyền cho `python -c '...'` → luôn viết script `.py` hoặc dùng `read_file` thay vì one-liner phức tạp; `skill_guard.py` hiện bắt `http://` (`SG-MCP-01`) nhưng chưa tự bắt hardcoded secret trong `mcp.json` (cần soi tay hoặc thêm `SG-MCP-02`); `diff -U0` không hiện dòng `def` khi chỉ sửa thân hàm → đã xử lý bằng parse hunk header `@@ ... @@`; bảng meta FTS5 dùng `(k, v)` và phải `conn.close()` trong `finally:` trên Windows.
- **Blocker:** Không có.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `~/Desktop/Raymond_Brain/01-Projects/agent-skill/Report/2026-12-29_v4-vs-v5-AB-Comparison.md` [`Bảng Điểm Tổng Hợp 6 Trục`, `Loop v6`] — kết quả đối chứng `v4` vs `v5` và đề xuất `SG-MCP-02`
  - `~/.agents/skills/dev-core/scripts/_dev_lib/skill_guard.py` [`run_skill_audit`, `_scan_one_file`] — điểm bổ sung `SG-MCP-02` nếu chốt vá trước commit
  - `~/.agents/skills/dev-core/scripts/_dev_lib/diff_check.py` [`_classify_risk`, `_estimate_blast_radius`] — phân tầng rủi ro & blast radius
  - `~/.agents/skills/raymond-brain/scripts/_brain_lib/context_doctor.py` [`run_context_doctor`, `_inspect_mcp`] — đo Static Context Tax & redact secret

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
| **Self-Improving Loop v5 (`skill-audit`, `diff-check` risk+blast, `brain_ops doctor`, 6 gói tinh hoa)** | ✅ | `~/.agents/skills/dev-core/scripts/_dev_lib/{skill_guard,diff_check}.py`, `~/.agents/skills/raymond-brain/scripts/_brain_lib/context_doctor.py`, `~/.agents/skills/{deep-clarify,raymond-brain,security-hunt}/SKILL.md`, `~/.agents/skills/dev-core/references/{review,test-code,ui-design}.md` |
| **Báo cáo A/B `v4` vs `v5` (Hybrid 3 lớp + Blind Judge)** | ✅ | `~/Desktop/Raymond_Brain/01-Projects/agent-skill/Report/2026-12-29_v4-vs-v5-AB-Comparison.md` |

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
- WorkLog: [[01-Projects/agent-skill/WorkLog/2026-12-29|2026-12-29]] | [[01-Projects/agent-skill/WorkLog/2026-12-27|2026-12-27]] | [[01-Projects/agent-skill/WorkLog/2026-12-13|2026-12-13]] | Mục lục: [[INDEX]]
