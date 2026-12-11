---
type: project-state
project: "agent-skill"
track: "general"
workspace: "~/.agents/skills"
status: active
phase: "v2.1 Conflict-Free & Live A/B Verified"
updated: 2026-12-11
index: "[[INDEX]]"
---

# STATE — agent-skill

## 0. Biên bản Bàn giao Ca (Shift Handoff — <= 10 dòng, Đọc đầu tiên)
- **Đang ở:** `v2.1 Conflict-Free & Committed` | `~/.agents` `HEAD: 324347f`, `~/.gemini/config/rules` `HEAD: cc227ea` (đã khôi phục `trigger: always_on` cho 4 rules & hardlink `GEMINI.md`; Vault `_Templates/` đã đồng bộ v2.1)
- **Ca trước đã làm & Kiểm chứng:** Audit toàn bộ 5 Rules + 8 Skills + `ooad-sdlc/references/` + Vault `_Templates`, chốt 5 nhánh `/grill-me` và xử lý sạch 18/18 nhóm xung đột/hard-coupling (17 file) + chạy Live A/B 2 subagents cô lập | **Verified:** `PASS: audit_compare.py (0/18 issues, 0 broken links, 4/4 Rules INV-01 intact) & score_bench_ab.py (v2.1: 3/3 PASS, -13.9% skill tokens, -10.4% events vs v2.0: 2/3 PASS, 1/3 BLOCKED)`
- **Ngõ cụt đã thử (Cấm lặp lại):** Không sửa `graphify/SKILL.md`; không gộp/đổi ngôn ngữ 4 file Rules trong `~/.gemini/config/rules/`; không để `dev-core` thay thế `ai-eval-lab/references/code-patterns.md`.
- **Việc đầu tiên ca sau làm + DoD:** Push 3 repo (`~/.agents`, `~/.gemini/config/rules`, `~/Desktop/Raymond_Brain`) lên remote (nếu muốn) và test quay Video Evidence trên dự án có browser live → **Xong khi:** `git status` sạch và có Video Evidence chạy trên trình duyệt thật.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `~/.gemini/GEMINI.md` [Mục 6] — nắm ngưỡng ưu tiên `ponytail.md` (≤ 150–200 dòng) vs tách tầng `core/adapters/ui`
  - `~/.agents/skills/myskill/SKILL.md` [Mục 2] — nắm ma trận vòng đời `quick-ship` (Ngày 1) → `dev-core` (Ngày 2+) → `ooad-sdlc` và `ai-eval-lab`
  - `~/.agents/skills/dev-core/references/test-code.md` [Mục 3] — nắm phân ngưỡng Video Evidence cho UI
- **Đang chờ / Blocker:** Chưa push 3 repo lên GitHub; chưa có `.gitattributes`; chưa quay Video Evidence thực tế trên trình duyệt live.

## 1. Mục tiêu, Tech Stack & Lệnh Chạy Nhanh
- **Mục tiêu:** Hệ sinh thái Global Rules + Agent Skills (Antigravity / đa AI/IDE) gọn token, độc lập 100%, code chuẩn kiến trúc sạch (0 God-file) và UI có bản sắc.
- **Phạm vi:** `~/.gemini/GEMINI.md`, `~/.gemini/config/rules/*.md`, `~/.agents/skills/*`.
- **Lệnh kiểm chứng hay dùng:**
  - Git check: `git -C ~/.agents/skills status -s; git -C ~/.agents/skills log -n 3 --oneline`

## 2. Bản đồ Nguồn chân lý (Append-Only — CHỈ CỘNG DỒN, CẤM XÓA)

### `track: general`
| Hạng mục | Trạng thái | Tệp nguồn chân lý |
| :--- | :--- | :--- |
| **5 Global Rules** | ✅ | `~/.gemini/GEMINI.md`, `~/.gemini/config/rules/{ponytail,graphify-first,raymond-brain,security-standards}.md` |
| **Dev Core v2** | ✅ | `~/.agents/skills/dev-core/{SKILL.md,references/*.md}` |
| **Quick Ship v2 + UI Studio** | ✅ | `~/.agents/skills/quick-ship/{SKILL.md,references/ui-studio.md}` |
| **AI Eval Lab v2 + Patterns** | ✅ | `~/.agents/skills/ai-eval-lab/{SKILL.md,references/{pipeline-spec,code-patterns,eval-loop}.md}` |
| **Router & Core Skills** | ✅ | `~/.agents/skills/{myskill,ooad-sdlc,deep-clarify,security-hunt,raymond-brain}/SKILL.md` |
| **OOAD References v2.1 & Vault Templates** | ✅ | `~/.agents/skills/ooad-sdlc/references/{sprint-plan,test-verify,release-defense,ui-prototype}.md`, `~/Desktop/Raymond_Brain/_Templates/{Project-STATE,WorkLog-Daily}.md` |

## 3. Bất biến / Quy tắc Lõi (1 dòng/mục)
- `INV-01`: Giữ 5 file Rules tách riêng bằng tiếng Việt, 0% trùng lặp; dòng xác nhận `ĐÃ XONG RULE GLOBAL [...] ĐẠI CA MINH` chỉ nằm ở 4 file trong `~/.gemini/config/rules/`.
- `INV-02`: Mọi skill trong `~/.agents/skills/` tự chạy độc lập 100% (0 hardcoded `~/.agents/vendor` hay `ponytail.md`, 0 dòng xác nhận cá nhân), phối hợp qua Soft Hooks tối đa 1–2 skill/lượt.
- `INV-03`: Trần file code/CSS `<= 250–300 dòng`; tác vụ nhỏ `<= 150–200 dòng` ít logic giữ gọn 1–2 file có hàm pure ở trên (`ponytail`), lớn hơn tách `core/`/`adapters/`/`ui/`; Video Evidence bắt buộc cho màn mới/luồng tương tác/bug hành vi UI (miễn sửa copy/CSS tĩnh nhỏ).

## 4. Quyết định Kiến trúc & Phương án ĐÃ LOẠI BỎ
- **Chọn:** Soft Composable Hooks 100% portable; vòng đời `quick-ship` (Ngày 1) → `dev-core` (Ngày 2+ đọc `MINI_SPEC.md`) → `ooad-sdlc`; `ai-eval-lab` luôn dùng `code-patterns.md`; tách profile `video: 'on'` (`tests/evidence/videos/suite/`) vs CI `retain-on-failure`.
- **Loại bỏ:** Tắt/cắt skill plugin Figma & Chrome DevTools; gỡ 6 skill `ponytail*`; ép `quick-ship` gọi `feature-build` ngay Ngày 1; ép quay Video cho sửa 1 dòng CSS tĩnh.

## 5. Bẫy Kỹ thuật & Gotchas Đang Hiệu lực
- Plugin `figma` + `chrome-devtools-plugin` chiếm ~4.5K tokens đầu phiên khi bật; nếu phiên không dùng Figma/DevTools có thể tự tắt tạm trong UI Plugins.
- Repo Git gốc là `~/.agents` (chưa có `.gitattributes`, Windows cảnh báo `LF -> CRLF` khi diff).

## 6. Liên kết nhanh
- Nhật ký gần nhất: [[01-Projects/agent-skill/WorkLog/2026-12-11|2026-12-11]] | Mục lục: [[INDEX]]
