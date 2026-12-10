---
type: project-state
project: "xeplichhocphan"
track: "quick-ship"
workspace: "~/Desktop/DuAnXepLich"
status: active
phase: "Hoàn tất refactor OOAD (Web JS/CSS + PS Bridge) + Smart Accent tiếng Việt có dấu (đã push f793707, PASS 100%)"
updated: 2026-12-10
index: "[[INDEX]]"
---

# STATE — xeplichhocphan (Công Cụ Xếp TKB & Tra Cứu SGU)

<!-- L1 Memory (Mục tiêu 80–150 dòng, trần cứng <= 200 dòng). Bản đồ Nguồn chân lý CHỈ CỘNG DỒN, CẤM XÓA. -->

## 0. Biên bản Bàn giao Ca (Shift Handoff — Đọc đầu tiên)
- **Đang ở:** Nhánh `main` (`HEAD: f793707`, đã `git push origin main`, working tree clean).
- **Ca trước đã làm & Kiểm chứng:** Refactor toàn bộ dự án sang kiến trúc OOAD chuẩn (`web/js/{utils,models,solver,api,ui,main}`, tách `web/css/` thành 5 file, tách `scripts/web_bridge.ps1` sang `scripts/bridge/{HttpHelpers,LocalStore,ApiRouter}.ps1` + fix UTF-8 BOM), nâng cấp lọc giảng viên & tìm môn hỗ trợ tiếng Việt có dấu (Smart Accent Matching), viết chi tiết `README.md` và push `f793707` | **Verified:** `PASS` (`node --check` 18/18 JS, `node --test tests/characterization_solver.test.js` 6/6, `tests/bridge_http.test.ps1` 22/22 gồm 9/9 PS1 AST + UTF-8 + CSRF/Traversal/Rate-limit, Playwright E2E 12/12 + video `tests/evidence/videos/refactor/20261210_refactor_ooad_studio.webm` gồm Desktop/F5/Ghost/Popover/4 Tab/Dark/Mobile/Offline `file://`).
- **Ngõ cụt đã thử (Cấm lặp lại):** Không dùng `<script type="module">` (vướng CORS khi mở `file://`); không truyền `Get-Content` vào `ConvertTo-Json -Depth 10` trong PS 5.1; không lưu `.ps1` có chuỗi tiếng Việt thiếu UTF-8 BOM (PS 5.1 sẽ làm vỡ dấu JSON trả về).
- **Việc đầu tiên ca sau làm + DoD:** Dùng thực tế qua `mo_web.bat` với tài khoản SGU thật (chọn môn, lọc giảng viên tiếng Việt có dấu, canh slot) hoặc triển khai tính năng mở rộng nếu người dùng yêu cầu → **Xong khi:** người dùng xác nhận luồng thực tế trơn tru hoặc chốt yêu cầu mới.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `docs/MINI_SPEC.md` [toàn file, `<= 25 dòng`] — phạm vi Web tĩnh + Bridge & Non-Goals.
  - `web/js/solver/ScheduleSolver.js` & `web/js/utils/StringUtils.js` [rg: `solve|smartIncludes`] — nếu chỉnh thuật toán xếp lịch hoặc Smart Accent Matching.
  - `scripts/bridge/ApiRouter.ps1` [rg: `Handle-ApiRequest|Handle-SguProxyRoute`] — nếu thêm/sửa endpoint Bridge.
  - `web/js/main.js` [rg: `runSolver|renderActiveSolution`] — nếu chỉnh luồng điều phối UI.
- **Đang chờ / Blocker:** Không có blocker; sản phẩm đã sẵn sàng sử dụng & đã push GitHub.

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
| **PowerShell Web Bridge (Modular)** | ✅ | `scripts/web_bridge.ps1`, `scripts/bridge/{HttpHelpers,LocalStore,ApiRouter}.ps1`, `mo_web.bat` (PASS 22/22) |
| **Web Frontend OOAD (4 phân hệ)** | ✅ | `web/index.html`, `web/css/{tokens,base,planner,timetable,components}.css`, `web/js/{utils,models,solver,api,ui}/*`, `web/js/main.js` (PASS 18/18 JS + 12/12 E2E) |
| **Bộ Test Tự động** | ✅ | `tests/characterization_solver.test.js` (6/6), `tests/bridge_http.test.ps1` (22/22) |
| **Launcher dự phòng & Docs** | ✅ | `canh_slot.bat`, `tra_cuu_da_dk.bat`, `lay_lenh_dkmh.bat`, `README.md` (hướng dẫn chi tiết), `.gitignore` |

## 3. Bất biến / Quy tắc Nghiệp vụ & An toàn Lõi (1 dòng/mục)
- **`GUARD-01` 100% Read-Only:** Tuyệt đối KHÔNG gửi request tự động đăng ký học phần (`auto-enroll`).
- **`GUARD-02` Sàn Rate-Limit Canh Slot:** Khóa cứng sàn `>= 15s` (+ jitter `±3s`) ở `watch_slot.ps1` & `SlotWatcherController.js`, cộng guard `>= 12s` server-side tại `/api/sgu/watch-check` (`ApiRouter.ps1`).
- **`GUARD-03` Localhost-Only Bridge:** `web_bridge.ps1` chỉ bind `http://127.0.0.1:<port>/`, chặn CSRF `Origin` ngoài loopback và chặn path traversal (kể cả prefix bypass) ngoài `web/`.
- **`INV-01` Tương thích ngược `input.txt` & `last_filter.txt`:** Hỗ trợ 10 & 11 cột `input.txt` + đọc/ghi `last_filter.txt` UTF-8 có dấu (Smart Accent Matching: gõ có dấu khớp chính xác dấu, gõ không dấu khớp linh hoạt).
- **`INV-02` Bảo mật Secret & Video:** `token.txt`, `account.txt`, `input.txt`, `last_filter.txt`, `catalog_cache.txt`, `output_TKB/`, `ket_qua_dang_ky.pdf`, `tests/evidence/videos/` nằm trong `.gitignore`.

## 4. Quyết định Kiến trúc, Phương án ĐÃ LOẠI BỎ & Quay lui Thác nước
- **Chọn:** Kiến trúc OOAD ES6 Class nạp qua `<script defer>` (giữ 100% Offline `file://` + 0 build tool), CSS chia 5 file theo vai trò, PowerShell Bridge chia 3 module trong `scripts/bridge/`, và Smart Accent Matching cho lọc giảng viên & tìm môn.
- **Quay lui từ v2:** Đã loại bỏ C++17 CLI (`main/`, `xep_lich.exe`) theo yêu cầu người dùng; giữ 3 `.bat` PowerShell rời làm dự phòng.
- **Loại bỏ:** Node.js/React/Vite build step; `<script type="module">` (CORS khi mở `file://`); Auto-enroll; Side-by-Side 2 TKB & xuất ảnh PNG.

## 5. Bẫy Kỹ thuật & Gotchas Đang Hiệu lực
- Windows PowerShell 5.1: dùng `;` thay `&&`/`||`, **bắt buộc lưu file `.ps1` có chuỗi tiếng Việt ở định dạng UTF-8 CÓ BOM** (tránh vỡ dấu JSON), ghi dữ liệu file người dùng bằng UTF-8 không BOM (`Write-Utf8LinesNoBom`), **tuyệt đối không** đưa kết quả `Get-Content` vào `ConvertTo-Json -Depth 10`, và trả mảng bằng `return ,$arrayList`.
- Dữ liệu lịch học SGU tách 2 đợt trước/sau Tết cùng Thứ/Tiết: luôn deduplicate theo `Thu|TietBD|SoTiet` qua `Convert-UniqueTkbSessions` (`LocalStore.ps1`) và `RegisteredViewController.js`.
- Khi test `web_bridge.ps1` tự động, luôn truyền `-NoOpen` và `-RootDir` trỏ vào thư mục scratch để không ghi đè dữ liệu thật.

## 6. Liên kết nhanh
- Nhật ký gần nhất: [[01-Projects/xeplichhocphan/WorkLog/2026-12-10|2026-12-10]] | Mục lục: [[INDEX]]
