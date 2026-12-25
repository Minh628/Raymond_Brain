---
type: project-state
project: "geargo-webapp"
track: "general"
workspace: "~/Desktop/GearGo_Webapp"
extra_workspaces: ""
knowledge_tags: "dotnet, react, playwright, security, n8n, rag, postgres, ui-design"
status: active
phase: "Chatbot Hybrid Complete (TASK-01..04 Verified & Pushed)"
updated: 2026-12-25
index: "[[INDEX]]"
---

# STATE — geargo-webapp

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `Chatbot Hybrid Complete | main | HEAD: dd9bbb2 | Git sạch (dirty=0, đã push origin/main)`
- **Mạch phiên trước:** Hoàn tất trọn bộ 4 task (`TASK-01..04`) nâng cấp Chatbot GearGo sang kiến trúc **Hybrid (Live DB Query qua Backend API + PGVector RAG Chính sách/FAQ)** theo `/dev-core feature-build` và xác minh bằng xUnit, Vitest, Vite build, Docker Compose và Playwright headless. Đã sửa thêm 2 bẫy thực tế khi test: (1) `GioThueBoDoTests.cs` cứng ngày `2026-12-24` (đã qua) → đổi sang `DateTime.UtcNow.Date.AddDays(...)`; (2) ca rate-limit trong `chatbot_security_smoke.spec.ts` chạy tuần tự vượt 60s khi n8n tắt trên Windows → đổi sang burst 22 request với `sessionId` tách biệt. Đã push `GearGo_Webapp` lên `origin/main` (`dd9bbb2`).
- **Verified:** `PASS (dotnet test GearGo.Tests: 245/245; frontend vitest: 54/54 & vite build: 0 errors; docker compose config -q: exit 0; Playwright headless CI=true: chatbot_security_smoke 6/6 & chatbot_widget_e2e 4/4 + video 6.8MB)`
- **Exact Resume Point:** `integrations/n8n/docker-compose.n8n.yml` [`L1-L101`] + `integrations/n8n/README.md` [`L1-L72`] — Khi có Docker n8n + `GEMINI_API_KEY`, re-import 2 workflow JSON mới và chạy live smoke `docker compose -f integrations/n8n/docker-compose.n8n.yml up -d` + `POST /api/chatbot/reingest` để nghiệm thu 6 kịch bản live LLM; hoặc bắt đầu tính năng Parking Lot (nút Admin UI "Đồng bộ tri thức AI" / nâng cấp SMTP Email).
- **Active Queue (Solo P0 → P2):**
  - `[x]` `TASK-01 [P0]` Backend Live Catalog Query (`ChatbotCatalogFilterCore` + `ChatbotCatalogService` tái dùng `KhaDungService` + fail-closed `POST /api/chatbot/internal/catalog-search` + `ChatbotRateLimiter` cleanup + timeout `30s` + `POST /api/chatbot/reingest` & hook sau-Tx `ChinhSachService`) — DoD: `dotnet test` 245/245 PASS
  - `[x]` `TASK-02 [P0]` n8n Hybrid Chat Workflow (`workflow_chatbot_rag_gemini.json`: fail-closed `401`, PGVector `chat_history` 6 lượt/24h, Gemini Intent `responseSchema` temp `0` + ngày VN, 2 nhánh song song có marker False cho Merge, Final Answer grounded) — DoD: JSON valid, 0 hardcode model (`INV-04`), Static Audit PASS
  - `[x]` `TASK-03 [P0]` n8n RAG Ingest gọn (`workflow_rag_ingest_geargo.json`: tách `Init PGVector Schema`, bỏ `SAN_PHAM`, `gemini-embedding-001` 768d, dọn stale rows, Webhook re-ingest fail-closed + `docker-compose.n8n.yml`/`.env.example`/`README.md`) — DoD: `docker compose config -q` PASS, 0 `SAN_PHAM`/`DANH_GIA`
  - `[x]` `TASK-04 [P1]` Frontend `AbortController` timeout (`apiClient.ts` 15s / `chatbotApi.ts` 35s) + `apiClientTimeout.test.ts` + cập nhật Playwright `chatbot_security_smoke.spec.ts` & chạy headless — DoD: Vitest 54/54 + Build + Playwright 10/10 PASS
  - `[ ]` `LIVE-E2E [P1]` Nghiệm thu 6 kịch bản live khi bật Docker n8n + PGVector + `GEMINI_API_KEY` (re-import 2 workflow JSON, chạy re-ingest tạo bảng `chat_history` & `rag_documents` 768d) — DoD: 6/6 kịch bản live trả đúng giá/tồn kho/chính sách
  - `[ ]` `ADMIN-REINGEST-UI [P2]` (Parking Lot) Thêm nút "Đồng bộ tri thức AI" gọi `POST /api/chatbot/reingest` trên trang quản trị Chính sách — DoD: Admin bấm đồng bộ thấy trạng thái Loading/Success/Error rõ ràng
- **In-Flight:** Không có (repo sạch `dirty=0` tại `dd9bbb2`).
- **Recent Symbols / Interfaces:** `ChatbotCatalogFilterCore` (`NormalizeVietnamese`, `ResolveVietnamRentalWindow`, `FilterAndSortProducts`, `IsApiKeyAuthorized`), `IChatbotCatalogService`/`ChatbotCatalogService.TimKiemRealtimeAsync`, `IChatbotProxyService.KichHoatReingestAsync`, `ChatbotRateLimiter.TrackedActorCount`, `POST /api/chatbot/internal/catalog-search`, `POST /api/chatbot/reingest`, `apiClient` (`ApiRequestOptions`, `DEFAULT_TIMEOUT_MS=15000`, `REQUEST_TIMEOUT 408`), `sendChatMessage` (`timeoutMs: 35_000`).
- **Micro-Decisions (trong ca):** (1) Giữ `ChatbotCatalogFilterCore.cs` (285 dòng) & `ChatbotProxyService.cs` (291 dòng) dưới trần 300 dòng; (2) `ChatbotProxyService` gửi kèm `categories` hiển thị sang n8n để bước Intent bám tên danh mục thật; (3) Khi `fromDate/toDate` nằm trong quá khứ (`past_date`), `ChatbotCatalogService` trả rỗng + `dateWarning` và không gọi `KhaDungService`; (4) Chống hang n8n `Merge` bằng node `Skip Live Catalog` / `Skip Policy RAG` ở nhánh False và `alwaysOutputData: true` + `onError: continueRegularOutput` trên các node PGVector; (5) Ca rate-limit Playwright burst 22 request với `sessionId` tách biệt để test đúng cửa sổ 20 req/phút kể cả khi n8n tắt trên Windows.
- **Ngõ cụt (Cấm lặp):** Không chạy `dotnet test` song song với Playwright `--project=frontend`; luôn chạy Vitest từ `frontend/`; không hardcode ngày tương lai cố định trong test (dùng `DateTime.UtcNow.Date.AddDays(...)`); không chạy vòng lặp tuần tự 25 req chat khi n8n tắt trên Windows (`localhost:5678` TCP refuse ~4s/req làm trượt cửa sổ 60s); không dùng `text-embedding-004` hay chuỗi model cứng trong workflow JSON (`INV-04`).
- **Blocker:** Chưa chạy 6 kịch bản live LLM vì môi trường hiện tại chưa bật container n8n (`localhost:5678`) và chưa cấu hình `GEMINI_API_KEY` thật.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `backend/Helpers/ChatbotCatalogFilterCore.cs` [`L1-L150`] — Pure Core bỏ dấu tiếng Việt, quy đổi ngày VN 08:00–18:00 và xác thực API key hằng thời gian.
  - `backend/Services/Implements/NoiDung/ChatbotCatalogService.cs` [`L1-L144`] — Live DB query tái dùng `IKhaDungService` cho Chatbot Hybrid.
  - `backend/Controllers/Common/ChatbotController.cs` [`L1-L107`] — 3 endpoint `/messages`, `/internal/catalog-search` (fail-closed) và `/reingest` (`ChinhSach_Quan`).
  - `integrations/n8n/workflow_chatbot_rag_gemini.json` [`L1-L150`] — Đồ thị Hybrid Chat (Intent JSON Schema + Live API + PGVector RAG + `chat_history`).
  - `integrations/n8n/workflow_rag_ingest_geargo.json` [`L1-L150`] — Workflow Ingest 3 nguồn 768d + Webhook re-ingest fail-closed + dọn stale rows.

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
