---
type: project-state
project: "xeplichhocphan"
track: "quick-ship"
workspace: "~/Desktop/DuAnXepLich"
status: active
phase: "Fix UTF-8 BOM Bridge, nút Đăng xuất header, lazy token refresh & chẩn đoán 0 lịch dễ hiểu (93dc786)"
updated: 2026-12-11
index: "[[INDEX]]"
---

# STATE — xeplichhocphan (Công Cụ Xếp TKB & Tra Cứu SGU)

<!-- L1 Memory (Mục tiêu 80–150 dòng, trần cứng <= 200 dòng). Bản đồ Nguồn chân lý CHỈ CỘNG DỒN, CẤM XÓA. -->

## 0. Shift Capsule (Đọc đầu tiên — <= 16 dòng)
- **Đang ở:** Nhánh `main` | `HEAD: 93dc786` | Git sạch (`graphify-out/` đã ẩn qua `~/.gitignore_global`).
- **Ca trước & Verified:** Nâng cấp hạ tầng tra cứu 3 tầng (`Raymond_Brain` + `Graphify` AST 0-token + `rg 16.0.0`), Global Git Hooks (`~/.git-hooks/`), `bootstrap-laptop.ps1`, chạy `graphify update .` (268 nodes, 429 edges, 25 communities) | **Verified:** `PASS (rg --version, Global Hook test có/không graphify-out/, đo đối chiếu query/affected/rg)`.
- **Active Queue:**
  - `[x]` Fix UTF-8 BOM Bridge, Đăng xuất header, Lazy token refresh & chẩn đoán 0 lịch (`93dc786`)
  - `[/]` Test thực tế qua `mo_web.bat` (sai mật khẩu, `Đăng xuất (<MSSV>)`, `JS DKMH`, Xuất CSV vào Excel) → **DoD:** Người dùng xác nhận toàn bộ luồng thật trên cổng SGU chạy mượt
  - `[ ]` Tinh chỉnh bug/UX phát sinh sau test thực tế (nếu có)
- **In-Flight:** Không có (code sạch, chưa sửa thêm code ứng dụng sau `93dc786`).
- **Micro-Decisions:** Không dùng script mặc định của `graphify hook install` cho global hook; giữ 100% Read-Only & 0 build tool.
- **Ngõ cụt (Cấm lặp):** `graphify hook install` mặc định hardcode `_PINNED` Python và tự tạo `graphify-out/` rác ở repo chưa opt-in.
- **Blocker:** Không có.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `web/js/ui/AuthModalController.js` & `scripts/sgu_api_common.ps1` [rg: `setSignedInUser|Invoke-SguPostApi`] — nếu chỉnh đăng nhập/đăng xuất hoặc làm mới token `401`.
  - `web/js/ui/TimetableView.js` & `web/js/solver/ScheduleSolver.js` [rg: `renderDiagnosis|_filterCourses`] — nếu chỉnh chẩn đoán 0 lịch hợp lệ.
  - `scripts/bridge/LocalStore.ps1` & `scripts/bridge/ApiRouter.ps1` [rg: `Save-ExportCsvFiles|/api/sgu/dkmh-login-js`] — nếu chỉnh xuất CSV hoặc tạo lệnh JS DKMH.

## 1. Mục tiêu, Tech Stack & Lệnh Chạy Nhanh
- **Mục tiêu:** Công cụ Web tĩnh + PowerShell Bridge (100% Read-Only) xếp TKB, canh slot trống & tra cứu học phần SGU cho cá nhân và nhóm bạn thân.
- **Stack:** `HTML5 / CSS3 / Vanilla ES6 Class` (`web/`, không build tool, hỗ trợ cả `file://`) + `Windows PowerShell 5.1` Local Bridge (`scripts/web_bridge.ps1` + `scripts/bridge/*.ps1`, bind `127.0.0.1`) + launcher `mo_web.bat`.
- **Lệnh hay dùng (trong `~/Desktop/DuAnXepLich/`):**
  - Chạy Web App (1-click): `mo_web.bat` (hoặc `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/web_bridge.ps1 -NoOpen`)
  - Test tự động: `node --test tests/characterization_solver.test.js` và `powershell -NoProfile -ExecutionPolicy Bypass -File tests/bridge_http.test.ps1`
  - CLI dự phòng rời: `canh_slot.bat`, `tra_cuu_da_dk.bat`, `lay_lenh_dkmh.bat`

## 2. Bản đồ Nguồn chân lý (Append-Only — CHỈ CỘNG DỒN, CẤM XÓA)
| Hạng mục | Trạng thái | Tệp nguồn chân lý trong repo |
| :--- | :--- | :--- |
| **1-Page Spec** | ✅ | `docs/MINI_SPEC.md` (`<= 30 dòng`, khóa phạm vi Web + Bridge) |
| **Core C++ CLI & Solver (v2 cũ)** | 📦 | Đã gỡ `main/`, `xep_lich.exe`, `xep_lich.bat` sau khi port sang Web OOAD |
| **PowerShell API & Watcher** | ✅ | `scripts/sgu_api_common.ps1`, `scripts/fetch_api.ps1`, `scripts/watch_slot.ps1`, `scripts/check_registered.ps1`, `scripts/get_dkmh_login_js.ps1` |
| **PowerShell Web Bridge (Modular)** | ✅ | `scripts/web_bridge.ps1`, `scripts/bridge/{HttpHelpers,LocalStore,ApiRouter}.ps1`, `mo_web.bat` (PASS 34/34) |
| **Web Frontend OOAD (4 phân hệ)** | ✅ | `web/index.html`, `web/css/{tokens,base,planner,timetable,components}.css`, `web/js/{utils,models,solver,api,ui}/*`, `web/js/main.js` (PASS 18/18 JS + 7/7 E2E CSV) |
| **Bộ Test Tự động** | ✅ | `tests/characterization_solver.test.js` (9/9), `tests/bridge_http.test.ps1` (34/34) |
| **Launcher dự phòng & Docs** | ✅ | `canh_slot.bat`, `tra_cuu_da_dk.bat`, `lay_lenh_dkmh.bat`, `README.md` (hướng dẫn chi tiết), `.gitignore` |

## 3. Bất biến / Quy tắc Nghiệp vụ & An toàn Lõi (1 dòng/mục)
- **`GUARD-01` 100% Read-Only:** Tuyệt đối KHÔNG gửi request tự động đăng ký học phần (`auto-enroll`).
- **`GUARD-02` Sàn Rate-Limit Canh Slot:** Khóa cứng sàn `>= 15s` (+ jitter `±3s`) ở `watch_slot.ps1` & `SlotWatcherController.js`, cộng guard `>= 12s` server-side tại `/api/sgu/watch-check` (`ApiRouter.ps1`).
- **`GUARD-03` Localhost-Only Bridge:** `web_bridge.ps1` chỉ bind `http://127.0.0.1:<port>/`, chặn CSRF `Origin` ngoài loopback và chặn path traversal (kể cả prefix bypass) ngoài `web/`.
- **`INV-01` Tương thích ngược `input.txt` & `last_filter.txt`:** Hỗ trợ 10 & 11 cột `input.txt` + đọc/ghi `last_filter.txt` UTF-8 có dấu (Smart Accent Matching: gõ có dấu khớp chính xác dấu, gõ không dấu khớp linh hoạt).
- **`INV-02` Bảo mật Secret & Video:** `token.txt`, `account.txt`, `input.txt`, `last_filter.txt`, `catalog_cache.txt`, `output_TKB/`, `ket_qua_dang_ky.pdf`, `tests/evidence/videos/` nằm trong `.gitignore`.

## 4. Quyết định Kiến trúc, Phương án ĐÃ LOẠI BỎ & Quay lui Thác nước
- **Chọn:** Giao diện **Clean Academic Workspace** (Light-First + Dark Mode), Ma trận Thời gian nghỉ/tránh 2 chiều với cú pháp `t4:4`, `t4:1-3 t4:5-7`, Cơ sở học thống nhất (`↑`/`↓`/`Cấm`), lưu đủ 100% nhóm vào `input.txt` (`Ẩn nhóm đã đầy` chỉ lọc khi hiển thị/xếp lịch), và bảng 10 màu cố định theo mã môn.
- **Quay lui từ v2:** Đã loại bỏ C++17 CLI (`main/`, `xep_lich.exe`) theo yêu cầu người dùng; giữ 3 `.bat` PowerShell rời làm dự phòng.
- **Loại bỏ:** Node.js/React/Vite build step; `<script type="module">` (CORS khi mở `file://`); Auto-enroll; Side-by-Side 2 TKB & xuất ảnh PNG.

## 5. Bẫy Kỹ thuật & Gotchas Đang Hiệu lực
- Windows PowerShell 5.1: dùng `;` thay `&&`/`||`, **bắt buộc lưu file `.ps1` có chuỗi tiếng Việt ở định dạng UTF-8 CÓ BOM** (tránh vỡ dấu JSON), ghi dữ liệu file người dùng bằng UTF-8 không BOM (`Write-Utf8LinesNoBom`), **tuyệt đối không** đưa kết quả `Get-Content` vào `ConvertTo-Json -Depth 10`, và trả mảng bằng `return ,$arrayList`.
- Dữ liệu lịch học SGU tách 2 đợt trước/sau Tết cùng Thứ/Tiết: luôn deduplicate theo `Thu|TietBD|SoTiet` qua `Convert-UniqueTkbSessions` (`LocalStore.ps1`) và `RegisteredViewController.js`.
- Khi test `web_bridge.ps1` tự động, luôn truyền `-NoOpen` và `-RootDir` trỏ vào thư mục scratch để không ghi đè dữ liệu thật.
- Repo đã dựng sẵn `graphify-out/` (AST code-only 0 token) và được Global Git Hook (`~/.git-hooks/`) tự rebuild nền sau mỗi commit; nếu đổi cấu trúc/chữ ký mà chưa commit, chạy `graphify update .` thủ công.

## 6. Liên kết nhanh
- Nhật ký gần nhất: [[01-Projects/xeplichhocphan/WorkLog/2026-12-11|2026-12-11]] | Mục lục: [[INDEX]]
