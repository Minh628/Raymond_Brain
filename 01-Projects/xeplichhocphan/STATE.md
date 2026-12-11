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

## 0. Biên bản Bàn giao Ca (Shift Handoff — Đọc đầu tiên)
- **Đang ở:** Nhánh `main` (`HEAD: 93dc786`, working tree sạch — đã commit & push).
- **Ca trước đã làm & Kiểm chứng:** Khôi phục UTF-8 BOM cho `web_bridge.ps1`, `ApiRouter.ps1`, `LocalStore.ps1` (sửa lỗi vỡ font `"Sai MSSV hoáº·c..."` trên PS 5.1); đổi nút header sang `Đăng xuất (<MSSV>)` xóa sạch `token.txt` + `account.txt` khi bấm; giữ cơ chế lazy refresh token khi gặp `401` (không polling 10p); xác nhận `/api/sgu/dkmh-login-js` luôn ép gọi `thongtindaotao` lấy `localStorage` mới từ `account.txt`; viết lại chẩn đoán 0 lịch (`TimetableView.renderDiagnosis`) sang tiếng Việt tự nhiên + gợi ý đúng bộ lọc đang chặn | **Verified:** `PASS` (`node --check` 3/3 JS, `node --test tests/characterization_solver.test.js` 9/9, `tests/bridge_http.test.ps1` 35/35, Playwright E2E + video `tests/evidence/videos/fix/20261211_fix_auth_utf8_logout_keepalive.webm`).
- **Ngõ cụt đã thử (Cấm lặp lại):** Không dùng timer keep-alive 10 phút gọi `/api/auth/refresh` liên tục gây tốn request thừa; không lưu file `.ps1` có chuỗi tiếng Việt thiếu UTF-8 BOM.
- **Việc đầu tiên ca sau làm + DoD:** Mở `mo_web.bat` test thực tế đăng nhập sai mật khẩu, bấm `Đăng xuất (<MSSV>)`, tạo lệnh `JS DKMH` và test Xuất CSV vào Excel → **Xong khi:** Người dùng xác nhận toàn bộ luồng thật trên cổng SGU chạy mượt.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `web/js/ui/AuthModalController.js` & `scripts/sgu_api_common.ps1` [rg: `setSignedInUser|Invoke-SguPostApi`] — nếu chỉnh luồng đăng nhập/đăng xuất hoặc làm mới token khi `401`.
  - `web/js/ui/TimetableView.js` & `web/js/solver/ScheduleSolver.js` [rg: `renderDiagnosis|_filterCourses`] — nếu chỉnh thông báo chẩn đoán không có lịch hợp lệ.
  - `scripts/bridge/LocalStore.ps1` & `scripts/bridge/ApiRouter.ps1` [rg: `Save-ExportCsvFiles|/api/sgu/dkmh-login-js`] — nếu chỉnh xuất CSV hoặc tạo lệnh JS DKMH.
- **Đang chờ / Blocker:** Không có.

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

## 6. Liên kết nhanh
- Nhật ký gần nhất: [[01-Projects/xeplichhocphan/WorkLog/2026-12-11|2026-12-11]] | Mục lục: [[INDEX]]
