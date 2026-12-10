---
type: project-state
project: "xeplichhocphan"
track: "quick-ship"
workspace: "~/Desktop/DuAnXepLich"
status: active
phase: "Đã push v2 lên main (bf47d85 — sẵn sàng test live API SGU)"
updated: 2026-12-10
index: "[[INDEX]]"
---

# STATE — xeplichhocphan (Công Cụ Xếp TKB & Tra Cứu SGU)

<!-- L1 Memory (Mục tiêu 80–150 dòng, trần cứng <= 200 dòng). Bản đồ Nguồn chân lý CHỈ CỘNG DỒN, CẤM XÓA. -->

## 0. Biên bản Bàn giao Ca (Shift Handoff — Đọc đầu tiên)
- **Đang ở:** Nhánh `main` sạch (`HEAD: bf47d85`, đã push lên `origin/main`).
- **Ca trước đã làm & Kiểm chứng:** Commit & push trọn bộ nâng cấp v2 (`bf47d85`, 17 tệp: Menu hợp nhất, Smart Course Picker, Bộ lọc & chẩn đoán, Slot Watcher Read-Only `>= 15s`, `xem_tkb.html` Copy & TC) và kiểm thử lạnh giao thức `Raymond_Brain` | **Verified:** `PASS` (0 secret leak, `git status` sạch, v2 18/18 test + build 0 warning, Cold-Start Shift test 6/6 PASS).
- **Ngõ cụt đã thử (Cấm lặp lại):** Không trộn `cin >>` với `getline` trong `main/main.cpp` (gây nuốt `\n` khi quay vòng menu); không ghi file PowerShell kèm UTF-8 BOM (làm C++ đọc lệch ký tự đầu dòng — luôn dùng `Write-Utf8LinesNoBom`).
- **Việc đầu tiên ca sau làm + DoD:** Chạy thử `xep_lich.exe` trực tiếp với tài khoản SGU thật (chọn môn thông minh & canh slot) → **Xong khi:** xác nhận chạy thật mượt không lỗi parse/API SGU (hoặc khoanh vùng được bug live để vá).
- **Ca sau PHẢI đọc trước (L1.5):** `docs/MINI_SPEC.md` [toàn file, `<= 50 dòng`] — khóa phạm vi & Non-Goals; nếu phát sinh lỗi khi test thật mới mở lát cắt `<= 150 dòng` bằng `rg`: `main/main.cpp` [`rg: smartCoursePicker|runMainMenu`], `main/solver/ScheduleSolver.cpp` [`rg: Filter|diagnose`], hoặc `scripts/watch_slot.ps1` [`rg: Resolve-SafeInterval|MinIntervalSec`].
- **Đang chờ / Blocker:** Không có (chưa đối chiếu live API SGU trên tài khoản thật).

## 1. Mục tiêu, Tech Stack & Lệnh Chạy Nhanh
- **Mục tiêu:** Công cụ CLI cục bộ Windows (100% Read-Only) xếp thời khóa biểu & canh slot trống học phần SGU cho cá nhân và nhóm bạn thân.
- **Stack:** `C++17` (`g++` MSYS2 UCRT64 → `xep_lich.exe`) + `Windows PowerShell 5.1` (`scripts/*.ps1`) + HTML tĩnh (`output_TKB/xem_tkb.html`).
- **Lệnh hay dùng (trong `~/Desktop/DuAnXepLich/`):**
  - Build & Run: `xep_lich.bat` (hoặc `g++ -std=c++17 -Wall -Wextra -Imain -finput-charset=UTF-8 -fexec-charset=UTF-8 main/main.cpp main/api/SchoolApiClient.cpp main/solver/ScheduleSolver.cpp main/solver/HtmlExporter.cpp main/models/Schedule.cpp main/models/NhomLop.cpp main/models/Session.cpp -o xep_lich.exe`)
  - Chạy nhanh lẻ: `xep_lich.exe`, `canh_slot.bat`, `tra_cuu_da_dk.bat`, `lay_lenh_dkmh.bat`

## 2. Bản đồ Nguồn chân lý (Append-Only — CHỈ CỘNG DỒN, CẤM XÓA)
| Hạng mục | Trạng thái | Tệp nguồn chân lý trong repo |
| :--- | :--- | :--- |
| **1-Page Spec** | ✅ | `docs/MINI_SPEC.md` (`<= 50 dòng`, khóa Non-Goals) |
| **Core C++ CLI & Solver** | ✅ | `main/main.cpp`, `main/api/SchoolApiClient.{h,cpp}`, `main/models/`, `main/solver/` |
| **PowerShell API & Watcher** | ✅ | `scripts/sgu_api_common.ps1`, `scripts/fetch_api.ps1`, `scripts/watch_slot.ps1`, `scripts/check_registered.ps1`, `scripts/get_dkmh_login_js.ps1` |
| **Launcher & Docs** | ✅ | `xep_lich.bat`, `canh_slot.bat`, `tra_cuu_da_dk.bat`, `lay_lenh_dkmh.bat`, `README.md` |

## 3. Bất biến / Quy tắc Nghiệp vụ & An toàn Lõi (1 dòng/mục)
- **`GUARD-01` 100% Read-Only:** Tuyệt đối KHÔNG gửi request tự động đăng ký học phần (auto-enroll) để tránh vi phạm & bị ban tài khoản.
- **`GUARD-02` Sàn Rate-Limit Canh Slot:** `scripts/watch_slot.ps1` khóa cứng sàn `>= 15s` (+ random jitter `±3s`), chỉ gửi 1 request `w-locdsnhomto` / chu kỳ cho toàn bộ danh sách canh.
- **`INV-01` Tương thích ngược `input.txt`:** Hỗ trợ song song định dạng cũ (10 cột) và mới (11 cột thêm `SoTC`), giữ nguyên các file `.bat` cũ.
- **`INV-02` Bảo mật Secret:** `token.txt`, `account.txt`, `input.txt`, `last_filter.txt`, `catalog_cache.txt`, `output_TKB/`, `ket_qua_dang_ky.pdf`, `xep_lich.exe` bắt buộc nằm trong `.gitignore`.

## 4. Quyết định Kiến trúc, Phương án ĐÃ LOẠI BỎ & Quay lui Thác nước
- **Chọn:** Giữ native C++17 + PowerShell + `xem_tkb.html` tĩnh; gộp menu chính trong `xep_lich.exe`; ưu tiên API `dkmh.sgu.edu.vn` realtime với fallback `thongtindaotao.sgu.edu.vn` qua hàm dùng chung `Invoke-SguDkmhGroupsApi`.
- **Loại bỏ:** Web App/Server cục bộ (user chốt tập trung tính năng CLI thay vì web); Auto-enroll (rủi ro ban tài khoản); Xuất PNG/`.ics`/ghép lịch đã ĐK (ngoài phạm vi v2); Dự án `Bookstore` (đã xóa sạch khỏi workspace & `Raymond_Brain` theo yêu cầu).

## 5. Bẫy Kỹ thuật & Gotchas Đang Hiệu lực
- Windows PowerShell 5.1: dùng `;` thay `&&`/`||`, chú ý encoding UTF-8 không BOM (`Write-Utf8LinesNoBom`) khi ghi file từ PowerShell sang C++.
- Trong C++ `main.cpp`, luôn dùng `getline` (không trộn `cin >>`) để tránh nuốt ký tự `\n` khi quay vòng Menu chính.
- Đặt biến môi trường `NO_AUTO_OPEN=1` khi chạy test CLI tự động để không bật trình duyệt mở `xem_tkb.html`.

## 6. Liên kết nhanh
- Nhật ký gần nhất: [[01-Projects/xeplichhocphan/WorkLog/2026-12-10|2026-12-10]] | Mục lục: [[INDEX]]
