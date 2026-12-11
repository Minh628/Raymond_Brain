---
type: project-state
project: "xeplichhocphan"
track: "quick-ship"
workspace: "~/Desktop/DuAnXepLich"
status: active
phase: "Xuất 1 CSV & Xuất hết CSV vào output_TKB/ + Fast-fix 7 vấn đề UI/UX (PASS 100%, chưa commit)"
updated: 2026-12-11
index: "[[INDEX]]"
---

# STATE — xeplichhocphan (Công Cụ Xếp TKB & Tra Cứu SGU)

<!-- L1 Memory (Mục tiêu 80–150 dòng, trần cứng <= 200 dòng). Bản đồ Nguồn chân lý CHỈ CỘNG DỒN, CẤM XÓA. -->

## 0. Biên bản Bàn giao Ca (Shift Handoff — Đọc đầu tiên)
- **Đang ở:** Nhánh `main` (`HEAD: f793707`, working tree có 22 tệp đã sửa chưa commit + 2 video bằng chứng gitignored).
- **Ca trước đã làm & Kiểm chứng:** Bổ sung tính năng **Xuất 1 CSV** & **Xuất hết (N)** ghi thẳng vào `output_TKB/` qua `POST /api/local/export-csv` (`Save-ExportCsvFiles` validate regex + canonical path chống traversal, giữ đúng 1 UTF-8 BOM cho Excel, dọn `thoikhoabieu_*.csv` cũ khi `clearOld=true` và bảo toàn `xem_tkb.html`), chia batch `200` file/request trên `main.js` kèm hộp xác nhận khi `> 200` lịch và fallback tải `thoikhoabieu_tat_ca.csv` khi mở `file://` | **Verified:** `PASS` (`node --check` 18/18 JS, `node --test tests/characterization_solver.test.js` 9/9, `tests/bridge_http.test.ps1` 34/34, Playwright E2E 7/7 + video `tests/evidence/videos/fix/20261211_fix_export_csv_output_tkb.webm`).
- **Ngõ cụt đã thử (Cấm lặp lại):** Không gửi quá 200 file CSV/request tới `ConvertFrom-Json` trên PowerShell 5.1 (tránh vượt giới hạn 2MB mặc định); không xóa file cũ trong `output_TKB/` trước khi validate toàn bộ payload (tránh mất dữ liệu khi request lỗi); không để trùng 2 ký tự UTF-8 BOM khi ghi file từ chuỗi đã có `\uFEFF`.
- **Việc đầu tiên ca sau làm + DoD:** Commit/push 22 tệp đã sửa (nếu người dùng đồng ý), sau đó mở `mo_web.bat` test thực tế **Xuất 1 CSV** / **Xuất hết** vào `output_TKB/` và mở thử bằng Excel → **Xong khi:** `git status` sạch và người dùng xác nhận file CSV mở chuẩn tiếng Việt trên Excel.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `scripts/bridge/LocalStore.ps1` & `scripts/bridge/ApiRouter.ps1` [rg: `Save-ExportCsvFiles|/api/local/export-csv`] — nếu chỉnh logic xuất/dọn file trong `output_TKB/`.
  - `web/js/solver/CsvExporter.js` & `web/js/main.js` [rg: `exportCurrentCsv|exportAllCsv|buildMergedCsv`] — nếu chỉnh định dạng CSV hoặc batch size.
  - `web/js/solver/FilterCriteria.js` & `web/js/models/NhomLop.js` [rg: `parseSlotRules|violatesSlotRules`] — nếu mở rộng cú pháp lọc tiết/buổi.
  - `web/js/ui/TimetableView.js` & `web/js/ui/CourseSidebarView.js` [rg: `buildCourseColorMap|clearGhost`] — nếu chỉnh bảng màu môn hoặc danh sách nhóm sidebar.
- **Đang chờ / Blocker:** Chờ người dùng xác nhận commit & push Git cho 22 tệp vừa sửa.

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
