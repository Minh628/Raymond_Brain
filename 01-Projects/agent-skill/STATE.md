---
type: project-state
project: "agent-skill"
track: "general"
workspace: "~/.agents/skills"
extra_workspaces: "~/.gemini/config/rules, ~/Desktop/Raymond_Brain"
knowledge_tags: "skills, rules, memory, security, ooad"
status: active
phase: "v3.1 Cluster 1 A/B Verified — Ready for Commit Approval"
updated: 2026-12-13
index: "[[INDEX]]"
---

# STATE — agent-skill

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `v3.1 Cluster 1 A/B Verified` | `~/.agents` `HEAD: 324347f` (dirty), `~/.gemini/config/rules` `HEAD: cc227ea` (dirty), `~/Desktop/Raymond_Brain` `HEAD: 57775f1` (dirty)
- **Mạch phiên trước:** Đã dựng sandbox cô lập hoàn toàn cho `v2.1` (`HEAD`) vs `v3.1` (working tree), chạy `/grill-me` + `/deep-clarify` chốt Decision Lock, rồi chạy 2 subagent thực chiến song song trọn gói 7 pha `ooad-sdlc` (`myskill` + `deep-clarify` + `ooad-sdlc` + `5 Global Rules`) cho bài toán Coworking Space đa chi nhánh. Đã xuất báo cáo so sánh Cụm 1 vào Artifact và `Report/2026-12-13_v2.1-vs-v3.1-Cluster1-AB-Comparison.md`, sau đó dừng theo lệnh user (bỏ qua Cụm 2 và Cụm 3).
- **Verified:** `PASS (Cluster 1 A/B Audit: cả v2.1 và v3.1 đều sinh 70 file & 0 lỗi BFD/UC/RDM/Đa OS; v3.1 giảm -46.06% bytes ngữ cảnh đọc thực tế: 116.200 bytes vs 215.431 bytes, nhanh hơn ~3 phút; điểm 6 trục: v3.1 9.3/10 vs v2.1 8.7/10)`
- **Exact Resume Point:** Phiên tiếp theo chỉ cần user duyệt **commit (và push nếu muốn) 3 repo** (`~/.agents`, `~/.gemini/config/rules`, `~/Desktop/Raymond_Brain`) hoặc mở tiếp Cụm 2 & Cụm 3 nếu muốn test nốt `dev-core`/`quick-ship`/`ai-eval-lab`/`security-hunt`.
- **Active Queue:**
  - `[x]` So sánh thực nghiệm Cụm 1 (`v2.1` vs `v3.1`: `myskill` + `deep-clarify` + `ooad-sdlc` 7 pha + 5 Rules) & xuất báo cáo
  - `[/]` User xem báo cáo Cụm 1 và chốt duyệt commit 3 repo (hoặc yêu cầu chạy tiếp Cụm 2/3) → **DoD:** Nhận xác nhận commit từ user
  - `[ ]` Commit & (khi user yêu cầu) push 3 repo (`~/.agents`, `~/.gemini/config/rules`, `~/Desktop/Raymond_Brain`)
- **In-Flight:** Toàn bộ v3.1 đang ở working tree (chưa commit/push); sandbox A/B còn nguyên tại artifact `scratch/ab_test/` nếu cần chạy tiếp Cụm 2/3.
- **Recent Symbols / Interfaces:** `Report/2026-12-13_v2.1-vs-v3.1-Cluster1-AB-Comparison.md`, `scratch/ab_test/{setup_sandboxes.py,audit_cluster1.py}`.
- **Micro-Decisions:** Dùng cùng model `inherit` + User Simulator cố định đa lượt cho công bằng; tách `ooad-sdlc/references/templates/` chứng minh giữ nguyên 100% chất lượng 70 file mà tiết kiệm `~26.1K` tokens đọc.
- **Ngõ cụt (Cấm lặp):** Không hardlink `GEMINI.md` vào `rules/`; PowerShell non-TTY chạy `rg` luôn truyền `.`; không dùng bộ đếm thô `activate == deactivate` cho PlantUML `alt/else` đóng `DB` theo từng nhánh.
- **Blocker:** Chờ user duyệt commit 3 repo (hoặc lệnh chạy tiếp Cụm 2/3).
- **Ca sau PHẢI đọc trước (L1.5):**
  - `~/Desktop/Raymond_Brain/01-Projects/agent-skill/Report/2026-12-13_v2.1-vs-v3.1-Cluster1-AB-Comparison.md` — kết quả A/B Cụm 1
  - `~/.agents/skills/raymond-brain/SKILL.md` [Mục 1–4] — giao thức v3.1
  - `~/.agents/skills/raymond-brain/scripts/brain_ops.py` [`cmd_shift_check`, `validate_state_text`] — verifier đa OS
  - `~/.gemini/GEMINI.md` [Mục 5–6] — Hiến pháp toàn cục & phân vai 4 rules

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
- WorkLog: [[01-Projects/agent-skill/WorkLog/2026-12-13|2026-12-13]] | Mục lục: [[INDEX]]
