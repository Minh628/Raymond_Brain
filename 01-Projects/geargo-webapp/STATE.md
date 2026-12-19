---
type: project-state
project: "geargo-webapp"
track: "general"
workspace: "~/Desktop/GearGo_Webapp"
extra_workspaces: ""
knowledge_tags: "dotnet, react, playwright, security, n8n, rag, postgres"
status: active
phase: "TASK-01 [P0] Done (5f7b8b1) — Ready for TASK-02 [P0]"
updated: 2026-12-19
index: "[[INDEX]]"
---

# STATE — geargo-webapp

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `TASK-01 [P0] Done | main | HEAD: 5f7b8b1 (đã push origin/main) | Git dirty (189 file Document/Report/appsettings cũ có sẵn trước phiên, giữ ngoài commit)`
- **Mạch phiên trước:** Đã triển khai trọn vẹn `TASK-01 [P0]` theo `/dev-core feature-build` + `/dev-core test-code`: tạo Pure Core `ImageUrlValidator.cs` (allowlist `/images/`, `/uploads/`, `https://` public; chặn XSS/SSRF/Path Traversal), thêm `DanhMucSanPham.HinhAnh` + Npgsql Migration `20261219100529_AddHinhAnhToDanhMucSanPham`, siết `TepTinController` kiểm quyền `perm:DanhMuc.Quan` (`SEC-06`) và `Program.cs` gắn `X-Content-Type-Options: nosniff` cho `/uploads/` (`SEC-07`), sửa 3 Seeders tự vá prefix `frontend/public/` + `storage.geargo.vn` & backfill ảnh 8 danh mục, xây UI upload/URL + preview trong `CategoryForm.tsx`, thumbnail ở `CategoriesTab.tsx` và ưu tiên ảnh DB ở `LandingCategoriesFeatured.tsx`, chạy `graphify update .` và push `5f7b8b1`.
- **Verified:** `PASS (dotnet test GearGo.Tests: 201/201; vite build: 2.00s; vitest formatters.test.ts: 4/4; Playwright TASK-01 API Security Smoke + E2E Video UI: 6/6, 0 console error, 0 5xx, video 6.3 MB tại tests/evidence/videos/feature/20261219_task01_category_product_images.webm)`
- **Exact Resume Point:** `docs/plans/PLAN_combo_category_img_router_chatbot.md` [`TASK-02`] — Bắt đầu `TASK-02 [P0]` theo `/dev-core refactor` + `/dev-core test-code` (di chuyển `ThemBoDoAsync` từ `TuVanAIService.GioHang.cs` sang `GioThueService.cs` + endpoint `POST /api/gio-thue/them-bo-do`, xóa sạch Tư vấn AI cũ BE/FE/2 workflow Gemini nhưng giữ nguyên n8n Email & Payments, đồng bộ xUnit & Playwright `backend/phan_he_02*`); lệnh kiểm đầu tiên: `dotnet build backend/GearGo.csproj`.
- **Active Queue (Solo P0 → P1 → P2):**
  - `[x]` `TASK-01 [P0]` Ảnh danh mục (`hinh_anh` Npgsql Migration + Upload/URL Admin + Landing) & sửa ảnh vỡ SP (`SP-SAC-001`, `SP-COMBO-001`) + `SEC-06/07` (`5f7b8b1`)
  - `[/]` `TASK-02 [P0]` Xóa toàn bộ Tư vấn AI cũ (giữ nguyên n8n Email & Payments) + thêm `POST /api/gio-thue/them-bo-do` (atomic stock check, `409`) + sync xUnit & Playwright `backend/phan_he_02*` → **DoD:** `dotnet build` & `dotnet test` xanh, `/api/tu-van/bo-do` trả `404`, `POST /api/gio-thue/them-bo-do` pass Playwright PH2 + email n8n nguyên vẹn
  - `[ ]` `TASK-03 [P0]` Refactor toàn bộ FE sang `react-router` v7 Declarative Mode (xóa `react-router-dom`, `routeMap.ts`, `CustomerPortal.tsx`, `AppContext.page/setPage`; đổi nav `Tư vấn AI` → `Combo` `/combos`, xóa `/ai-advisor`) + Playwright `routing_react_router_v7.spec.ts`
  - `[ ]` `TASK-04 [P0]` Xây trang `/combos` 2 khối (Combo kho thật + Preset tùy chỉnh khớp danh mục PostgreSQL) + thêm trọn bộ vào giỏ + update Playwright `frontend/phan_he_02*`
  - `[ ]` `TASK-05 [P1]` Backend Proxy Chatbot (`POST /api/chatbot/messages`, `PromptInjectionGuard`, allowlist `productIds`, `SEC-01/02/05/08`) + n8n 2-workflow RAG (`pgvector:pg16` internal-only `SEC-04`, dynamic `GEMINI_MODEL` & `GEMINI_EMBEDDING_MODEL`, 4 nguồn tin cậy `SEC-03`) + xUnit & Playwright security smoke
  - `[ ]` `TASK-06 [P1]` Floating Chat Widget (`PublicLayout`, plain text + Quick Replies + Product Cards, `localStorage` `sessionId`, fallback `/combos`) + Vitest & Playwright E2E Video (`1440×900` & `375px`)
  - `[ ]` `TASK-07 [P2]` Dọn `.cp-ai-*` CSS, sync `capture_71_ucs.mjs`, README, `graphify update .`, full regression xUnit + Vitest + Playwright
- **In-Flight:** Không có code sửa dở (189 file Document/Report/appsettings cũ trong working tree giữ nguyên ngoài phạm vi).
- **Recent Symbols / Interfaces:** `ImageUrlValidator.TryNormalizeAndValidate`, `DanhMucSanPham.HinhAnh`, `DanhMucResponse.HinhAnh`, `TaoDanhMucRequest.HinhAnh`, `TepTinController(IWebHostEnvironment, IAuthorizationService)` (`thuMuc=categories` + `perm:DanhMuc.Quan`), `catalogApi.uploadCategoryImage(file)`, `UploadFolder` (+ `"categories"`), `Category.image`.
- **Micro-Decisions (trong ca):** (1) Giữ nguyên n8n Email & Payments, chỉ xóa AI Advisor + 2 workflow Gemini cũ; (2) Xóa hẳn `/ai-advisor` (không redirect, rơi về `/`); (3) Kiểm quyền `perm:DanhMuc.Quan` ở `TepTinController` chạy TRƯỚC `FileValidator` để tránh validation oracle; (4) `CategoryForm` chuẩn hóa `toRelativeAssetUrl` cả lúc load lẫn lúc submit để tránh gửi `http://localhost:5000/uploads/...` bị `ImageUrlValidator` chặn; (5) Đưa `tests/evidence/videos/` vào `.gitignore`; (6) Kiểm thử bắt buộc dùng Playwright (API + E2E + Video UI + Security Smoke), 0 `test.skip`.
- **Ngõ cụt (Cấm lặp):** Tên project backend là `backend/GearGo.csproj` (không phải `GearGo.Backend.csproj`). Policy quyền động dùng prefix `perm:` (`perm:DanhMuc.Quan`, không phải `"DanhMuc_Quan"`). Trong Playwright `backend`, `playwright.config.ts` set sẵn `extraHTTPHeaders: { "Content-Type": "application/json" }` nên upload multipart PHẢI dùng `fetch` + `FormData` (nếu không sẽ nhận `415`). Không tìm `GioThueController` ở `Controllers/Rental/` (đúng là `backend/Controllers/Order/GioThueController.cs`).
- **Blocker:** Không có.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `docs/plans/PLAN_combo_category_img_router_chatbot.md` [`TASK-02`] — File checklist, contract `POST /api/gio-thue/them-bo-do` và ca test `TASK-02`.
  - `backend/Services/Implements/NoiDung/TuVanAIService.GioHang.cs` [`L1-L150`] — Logic thêm bộ đồ + kiểm tra tồn kho cần di chuyển sang `GioThueService`.
  - `backend/Models/DTOs/Giothue/GioThueRequest.cs` [`L1-L100`] — Thêm `ThemBoDoRequest` & `DongThemBoDoRequest`.
  - `backend/Services/Implements/DonThue/GioThueService.cs` [`L1-L150`] — Cài đặt `ThemBoDoAsync`.
  - `backend/Controllers/Order/GioThueController.cs` [`L1-L120`] — Thêm endpoint `[HttpPost("them-bo-do")]`.

## 1. Mục tiêu, Stack & Lệnh Nhanh
- **Mục tiêu:** Thay thế màn Tư vấn AI cũ bằng trang Combo (`/combos`), bổ sung ảnh danh mục & sửa ảnh sản phẩm bị lỗi, chuẩn hóa toàn bộ FE sang `react-router` v7, và tích hợp Floating AI Chatbot Widget kết nối Backend Proxy → n8n 2-workflow RAG (`pgvector` + Gemini) đạt chuẩn bảo mật `/security-hunt`.
- **Stack:** Backend `.NET` (EF Core + PostgreSQL `UseNpgsql`, xUnit) | Frontend `React 19` + `Vite 8` + `Vitest 5` + `react-router` v7 | E2E `Playwright` (`tests/playwright/`) | Automation `n8n` + `pgvector/pgvector:pg16` + Google Gemini.
- **Lệnh:** Backend `dotnet build backend/GearGo.csproj` | xUnit `dotnet test backend/test/GearGo.Tests/GearGo.Tests.csproj` | FE `npm --prefix frontend run build` & `npm --prefix frontend test` | Playwright `npx --prefix tests/playwright playwright test`.

## 2. Bản đồ Nguồn chân lý (Append-Only — CHỈ CỘNG DỒN, CẤM XÓA)

### `track: general`
| Hạng mục | TT | Tệp nguồn chân lý |
| :--- | :--- | :--- |
| **Plan v2 (Combo + Img + Router v7 + Chatbot RAG)** | ✅ | `docs/plans/PLAN_combo_category_img_router_chatbot.md` |
| **Tổng quan repo & n8n** | 🔄 | `README.md`, `integrations/n8n/README.md` |
| **Kiến trúc & Test Suite** | 🔄 | `tests/playwright/playwright.config.ts`, `backend/Program.cs` |

## 3. Bất biến & Quy tắc Lõi (1 dòng/mục)
- `INV-01`: Database chính là **PostgreSQL (`UseNpgsql`)** (`backend/Program.cs`), không sửa `docker-compose.yml` gốc (SQL Server).
- `INV-02`: Giữ nguyên luồng **n8n Email** (`workflow_gui_email.json`, `EmailNotificationAdapter`) & **Payments** khi dọn AI Advisor cũ.
- `INV-03`: **8 chốt `/security-hunt` (`SEC-01`–`SEC-08`)** là bắt buộc: chuẩn hóa NFKC/strip invisible Unicode (`SEC-01`), render plain-text không `dangerouslySetInnerHTML`/markdown image (`SEC-02`), RAG chỉ ingest 4 nguồn Admin tin cậy — CẤM ingest `DanhGia` (`SEC-03`), `pgvector` không mở host `ports:` (`SEC-04`), không trả raw `sources`/chunks (`SEC-05`), upload `categories` buộc quyền `DanhMuc_Quan` (`SEC-06`), `/uploads/` có `X-Content-Type-Options: nosniff` (`SEC-07`), rate-limit `20 req/min` + max `1 in-flight/sessionId` + `20s` timeout không giữ DB transaction (`SEC-08`).
- `INV-04`: Cấm hardcode tên model Gemini; luôn đọc từ `.env` (`GEMINI_MODEL`, `GEMINI_EMBEDDING_MODEL`).
- `INV-05`: Mọi task xong phải có verify thực tế bằng xUnit / Vitest / Playwright (API + E2E + Video UI), cấm `test.skip` và `waitForTimeout` mù.

## 4. Quyết định Kiến trúc & Phương án Loại bỏ
- **Chọn:** Backend Proxy mỏng (`POST /api/chatbot/messages`) gọi n8n Webhook + allowlist `productIds` từ DB thật; `react-router` v7 Declarative Mode; Preset Combo trên FE khớp động theo keyword danh mục PostgreSQL.
- **Loại bỏ:** Không để FE gọi thẳng n8n Webhook (lộ key/CORS/mất guardrail); không tạo bảng DB riêng cho Combo hay lịch sử chat PostgreSQL; không dùng React Router Framework Mode/SSR; không cho Chatbot gọi API ghi hoặc tra đơn cá nhân (tránh IDOR/Excessive Agency).
- **Delta Ripple:** Khi xóa `/api/tu-van/*` ở `TASK-02`, phải cập nhật đồng bộ `PhanHe2_TraCuuTuVanAITests.cs`, `tests/playwright/backend/phan_he_02*`, `tests/playwright/frontend/phan_he_02*` và `capture_71_ucs.mjs`.

## 5. Bẫy Kỹ thuật & Gotchas (Tỉa nếu > 30 ngày / đã fix)
- **Tên danh mục Preset không khớp PostgreSQL:** `aiSuggestionHelpers.ts` cũ so sánh bằng `===` với `"Lều trại"`, `"Đèn"`... trong khi DB seed là `"Lều & Bạt dã ngoại"`, `"Bàn ghế & Đèn cắm trại"` → phải khớp keyword chuẩn hóa ở `TASK-04`.
- **Case thư mục DTO:** `backend/Models/DTOs/Giothue/GioThueRequest.cs` có chữ `t` thường (`Giothue`), chú ý khi import/tạo file trên hệ thống phân biệt hoa-thường.
- **Policy quyền động & Multipart Playwright:** `PermissionPolicyProvider` dùng tiền tố `perm:` (`perm:DanhMuc.Quan`); `tests/playwright/playwright.config.ts` gắn sẵn `Content-Type: application/json` trên project `backend`, nên test upload multipart phải dùng `fetch` + `FormData`.
- **Vitest bị ảnh hưởng bởi `frontend/.env`:** Khi `VITE_API_URL` bật trong `.env`, 2 spec Vitest cũ (`apiClientAndMappers.test.ts`, `phanHe6To10.test.tsx`) kỳ vọng chế độ mock sẽ fail nếu không chạy với `VITE_USE_MOCK=true`.

## 6. Liên kết nhanh
- WorkLog: [[01-Projects/geargo-webapp/WorkLog/2026-12-19|2026-12-19]] | Mục lục: [[INDEX]]
