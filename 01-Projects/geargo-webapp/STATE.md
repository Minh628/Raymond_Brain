---
type: project-state
project: "geargo-webapp"
track: "general"
workspace: "~/Desktop/GearGo_Webapp"
extra_workspaces: ""
knowledge_tags: "dotnet, react, playwright, security, n8n, rag, postgres, ui-design"
status: active
phase: "Chatbot Hybrid Live Verified (6/6 PASS, 2 Workflow Fixes Uncommitted)"
updated: 2026-12-25
index: "[[INDEX]]"
---

# STATE — geargo-webapp

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `Chatbot Hybrid Live Verified | main | HEAD: dd9bbb2 | Git dirty=2 (2 file JSON n8n đã sửa & test live PASS, chưa commit)`
- **Mạch phiên trước:** Đã nâng cấp container `geargo-n8n` (project `n8n`, `--env-file .env`) để nạp `GEARGO_BACKEND_URL`, tắt workflow cũ, import/publish 2 workflow Hybrid mới (`RqS4z3hZWUCFupX5`, `Jz08XQpWlP19yjo8`) và khởi chạy Backend daemon cổng `5000`. Khi test live phát hiện và sửa dứt điểm **4 lỗi thực tế** trong 2 file JSON (`2 insertions, 2 deletions`): (1) `workflow_rag_ingest_geargo.json` dùng `await this.helpers.getBinaryDataBuffer(idx, 'data')` thay base64 trực tiếp (n8n v2.49 filesystem binary); (2) `workflow_chatbot_rag_gemini.json` khớp `category` với `prep.categories` thật trước khi gửi Backend (fix S1); (3) dọn keyword chung cho `newest_products` (fix S3); (4) `clampMoney(null)` thêm guard `null/undefined/''` vì `Number(null) === 0` làm lọc `maxPrice <= 0` → 0 sản phẩm.
- **Verified:** `PASS (re-ingest POST /webhook/geargo-rag-reingest: 401 no-key & 200 upserted=21 [ChinhSach:3, DanhMucSanPham:12, OfficialFaq:6] all 768d, SanPham=0; internal/catalog-search: 401 no-key & 200 live DB; Live Hybrid 6/6 PASS: S1=1 card, S2=1 card [chat_history], S3=4 cards, S4=RAG policy/FAQ [retry lần 2 PASS sau 1 lần fallback tức thời], S5=safe refusal, S6=past_date blocked)`
- **Exact Resume Point:** `integrations/n8n/workflow_chatbot_rag_gemini.json` [`L137`] + `integrations/n8n/workflow_rag_ingest_geargo.json` [`L184`] — Review/commit & push 2 file JSON đã fix live (`git diff --stat` = 2 files, +2/-2), tùy chọn dọn các workflow cũ inactive trong `geargo-n8n`; hoặc chuyển sang Parking Lot (`ADMIN-REINGEST-UI`).
- **Active Queue (Solo P0 → P2):**
  - `[x]` `TASK-01 [P0]` Backend Live Catalog Query — DoD: `dotnet test` 245/245 PASS
  - `[x]` `TASK-02 [P0]` n8n Hybrid Chat Workflow — DoD: JSON valid, 0 hardcode model (`INV-04`), Static Audit PASS
  - `[x]` `TASK-03 [P0]` n8n RAG Ingest gọn (3 nguồn 768d, dọn `SanPham`) — DoD: `docker compose config -q` PASS, `upserted=21` 768d
  - `[x]` `TASK-04 [P1]` Frontend `AbortController` timeout + Vitest + Playwright headless — DoD: Vitest 54/54 + Build + Playwright 10/10 PASS
  - `[x]` `LIVE-E2E [P1]` Nghiệm thu live Docker n8n + PGVector + `GEMINI_API_KEY` + sửa 4 lỗi thật (`OfficialFaq`, `category`, `newest`, `clampMoney(null)`) — DoD: 6/6 kịch bản live PASS
  - `[ ]` `COMMIT-N8N-FIX [P0]` Commit & push 2 file JSON n8n đã sửa (`workflow_chatbot_rag_gemini.json`, `workflow_rag_ingest_geargo.json`) — DoD: Git sạch `dirty=0`
  - `[ ]` `ADMIN-REINGEST-UI [P2]` (Parking Lot) Thêm nút "Đồng bộ tri thức AI" gọi `POST /api/chatbot/reingest` trên trang quản trị Chính sách — DoD: Admin bấm đồng bộ thấy trạng thái Loading/Success/Error rõ ràng
- **In-Flight:** 2 file uncommitted: `integrations/n8n/workflow_chatbot_rag_gemini.json` (+1/-1), `integrations/n8n/workflow_rag_ingest_geargo.json` (+1/-1). GearGo Backend daemon đang chạy cổng `5000` (có thể tắt khi kết thúc ca); container `geargo-n8n` (active: `RqS4z3hZWUCFupX5`, `Jz08XQpWlP19yjo8`) & `geargo-pgvector` đang chạy.
- **Recent Symbols / Interfaces:** `clampMoney` (null/undefined/'' guard), `matchedCategory` (match `prep.categories` bỏ dấu), `effectiveKeyword` (strip generic `newest_products` keywords), `this.helpers.getBinaryDataBuffer(idx, 'data')` (n8n v2.49 binary read).
- **Micro-Decisions (trong ca):** (1) Recreate `geargo-n8n` đúng project `n8n` với `--env-file .env` để giữ nguyên volumes & credentials; (2) Sửa slot normalization ở n8n thay vì nới lỏng `ChatbotCatalogFilterCore.cs` để giữ contract Backend chặt chẽ; (3) Không xóa workflow cũ inactive trong `geargo-n8n` tự động khi user chưa yêu cầu.
- **Ngõ cụt (Cấm lặp):** Không dùng `Buffer.from(item.binary.data.data, 'base64')` trên n8n v2.49 (`filesystem-v2` storage); không để `clampMoney(null)` gọi `Number(null)` (`=== 0`); không dùng `>/dev/null` trong PowerShell (dùng `| Out-Null`); khi chạy `docker compose` nhớ truyền `-p n8n --env-file .env` để không tạo volume trống mới; đợi log `Editor is now accessible` + vài giây trước khi bắn webhook sau `docker restart geargo-n8n`.
- **Blocker:** Không có (6/6 kịch bản live đã PASS). Lưu ý nhỏ: **S4** có 1 lần dính câu fallback mặc định khi gọi sát liền sau restart do timeout/rate-limit tức thời, gọi lại PASS ngay.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `integrations/n8n/workflow_chatbot_rag_gemini.json` [`L120-L150`] — `Validate & Clamp Intent Slots` đã fix `clampMoney(null)`, `matchedCategory`, `effectiveKeyword`.
  - `integrations/n8n/workflow_rag_ingest_geargo.json` [`L175-L235`] — `Sanitize & Chunk Corpus` đã fix `getBinaryDataBuffer` cho `OfficialFaq`.
  - `backend/Helpers/ChatbotCatalogFilterCore.cs` [`L1-L150`] — Pure Core bỏ dấu tiếng Việt, quy đổi ngày VN 08:00–18:00 và API key hằng thời gian.
  - `backend/Controllers/Common/ChatbotController.cs` [`L1-L107`] — 3 endpoint `/messages`, `/internal/catalog-search`, `/reingest`.
  - `integrations/n8n/README.md` [`L1-L72`] — Hướng dẫn khởi chạy Docker n8n & cấu hình `.env`.

## 1. Mục tiêu, Stack & Lệnh Nhanh
- **Mục tiêu:** Nâng cấp Chatbot AI GearGo sang **Hybrid (Live DB Query + PGVector RAG Chính sách/FAQ)** đảm bảo realtime giá/tồn kho/sản phẩm mới, fail-closed bảo mật và đồng bộ timeout 3 tầng.
- **Stack:** Backend `.NET 10` (EF Core 9 + PostgreSQL `UseNpgsql`, xUnit) | Frontend `React 19` + `Vite 8` + `Tailwind CSS 4` + `Vitest 5` + `react-router` v7 | E2E `Playwright` (`tests/playwright/`) | Automation `n8n` + `pgvector/pgvector:pg16` + Google Gemini.
- **Lệnh:** Backend `dotnet build backend/GearGo.csproj` | xUnit `dotnet test backend/test/GearGo.Tests/GearGo.Tests.csproj` | FE `Push-Location frontend; npx vitest run --maxWorkers=4; npm run build; Pop-Location` | Playwright `Push-Location tests/playwright; npx playwright test backend/chatbot_security_smoke.spec.ts --project=backend`.

## 2. Bản đồ Nguồn chân lý (Append-Only — CHỈ CỘNG DỒN, CẤM XÓA)

### `track: general`
| Hạng mục | TT | Tệp nguồn chân lý |
| :--- | :--- | :--- |
| **Plan v2 (Combo + Img + Router v7 + Chatbot RAG)** | ✅ | `docs/plans/PLAN_combo_category_img_router_chatbot.md` |
| **Plan UI Redesign — Alpine Fieldcraft (2 Đợt)** | ✅ | `docs/plans/PLAN_ui_redesign_alpine_fieldcraft.md` |
| **Design System GearGo (Snow Peak Editorial trong React)** | ✅ | `frontend/src/styles/tokens.css`, `frontend/src/styles/editorial-overrides.css`, `frontend/DESIGN.md` |
| **UI Prototype — Snow Peak Editorial (Tham chiếu cục bộ)** | ✅ | `prototype/PROTOTYPE_NOTES.md`, `prototype/css/tokens.css` |
| **Tổng quan repo & n8n** | 🔄 | `README.md`, `integrations/n8n/README.md` |
| **Kiến trúc & Test Suite** | 🔄 | `tests/playwright/playwright.config.ts`, `backend/Program.cs` |

## 3. Bất biến & Quy tắc Lõi (1 dòng/mục)
- `INV-01`: Database chính là **PostgreSQL (`UseNpgsql`)** (`backend/Program.cs`); đã dọn sạch tham chiếu SQL Server (`893261d`, `2644d82`).
- `INV-02`: Giữ nguyên luồng **n8n Email** (`workflow_gui_email.json`, `EmailNotificationAdapter`) & **Payments**; cấm thêm lại cờ `VITE_USE_MOCK` vào `.env`/CI/docs.
- `INV-03`: **8 chốt `/security-hunt` (`SEC-01`–`SEC-08`)** là bắt buộc: chuẩn hóa NFKC/strip invisible Unicode (`SEC-01`), render plain-text không `dangerouslySetInnerHTML`/markdown image (`SEC-02`), RAG chỉ ingest nguồn Admin tin cậy — CẤM `DanhGia` (`SEC-03`), `pgvector` không mở host `ports:` (`SEC-04`), không trả raw `sources`/chunks (`SEC-05`), upload `categories` buộc quyền `DanhMuc_Quan` (`SEC-06`), `/uploads/` có `X-Content-Type-Options: nosniff` (`SEC-07`), rate-limit `20 req/min` + max `1 in-flight/sessionId` + timeout đồng bộ không giữ DB transaction (`SEC-08`).
- `INV-04`: Cấm hardcode tên model Gemini trong code/workflow JSON; luôn đọc từ `.env` (`GEMINI_MODEL`, `GEMINI_EMBEDDING_MODEL`).
- `INV-05`: Mọi task xong phải có verify thực tế bằng xUnit / Vitest / Playwright, cấm `test.skip` và giữ nguyên selector Playwright 71 UCs (*Zero-Behavior-Change*).

## 4. Quyết định Kiến trúc & Phương án Loại bỏ
- **Chọn:** Hybrid Chatbot — Live DB Query read-only qua Backend API (tái dùng `KhaDungService`, lọc giá `decimal`, không dấu tiếng Việt ở C#, fail-closed API key) + PGVector RAG chỉ cho `ChinhSach`/`OfficialFaq`/`DanhMucSanPham` (`gemini-embedding-001` 768d) + `chat_history` trên PGVector (6 lượt, TTL 24h) + đồng bộ timeout `FE 35s > BE 30s > n8n <= 25s`.
- **Loại bỏ:** Đưa `SAN_PHAM` vào RAG tĩnh; để LLM sinh SQL trực tiếp; nâng cấp SMTP/Email trong đợt này (`Out-of-Scope`).

## 5. Bẫy Kỹ thuật & Gotchas (Tỉa nếu > 30 ngày / đã fix)
- **Case thư mục DTO:** `backend/Models/DTOs/Giothue/GioThueRequest.cs` có chữ `t` thường (`Giothue`).
- **Policy quyền động & Multipart Playwright:** `PermissionPolicyProvider` dùng tiền tố `perm:` (`perm:DanhMuc.Quan`, `perm:ChinhSach.Quan`); `tests/playwright/playwright.config.ts` gắn sẵn `Content-Type: application/json` trên project `backend`.
- **Cô lập Vitest khỏi `frontend/.env`:** Đã fix bằng `envDir: "./test"` trong `frontend/vitest.config.ts`.
- **Transient HttpClient vs Rate-Limiter State:** `AddHttpClient<TInterface, TImpl>()` tạo Transient instance nên mọi state rate-limit / in-flight lock bắt buộc tách sang Singleton (`ChatbotRateLimiter`).
- **n8n Merge & Respond Webhook:** Luồng có nhánh IF điều kiện cần phát marker rỗng ở nhánh False để `Merge` không bị treo; `Respond to Webhook` ở workflow ingest phải đặt sau điều kiện `triggeredByWebhook` để `Schedule/Manual` không lỗi.

## 6. Liên kết nhanh
- WorkLog: [[01-Projects/geargo-webapp/WorkLog/2026-12-25|2026-12-25]] | [[01-Projects/geargo-webapp/WorkLog/2026-12-20|2026-12-20]] | Mục lục: [[INDEX]]
