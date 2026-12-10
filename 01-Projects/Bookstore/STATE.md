---
type: project-state
project: "Bookstore"
workspace: "Chưa tách repo (tạm trong ~/Desktop/DuAnXepLich)"
status: active
updated: 2026-12-10
---

# STATE — Bookstore (Hệ thống bán sách trực tuyến)

## 1. Mục tiêu & Phạm vi
- **Đề tài:** Xây dựng hệ thống quản lý và bán sách giấy trực tuyến theo đầu sách & mã ấn bản (`ISBN`), gồm **8 phân hệ khóa cứng (`PH1..PH8`)**.
- **Quy trình:** Theo `myskill` Spec-Driven Development.

## 2. Đã hoàn thành gần nhất & Tệp nguồn chân lý
- Hoàn thành **Pha 0–1 (Domain Discovery):** `docs/DAC_TA_NGHIEP_VU.md` (benchmark Fahasa & Tiki Trading, bất biến `INV-01..04`).
- Hoàn thành **Pha 2 (BFD & Use Cases):** `docs/DAC_TA_USE_CASES.md` và sơ đồ trong `docs/diagrams/` (`BFD_Overview.mmd`, `BFD_Detail_*.mmd`, `UC_PH*.mmd`).

## 3. Quyết định & Phương án ĐÃ LOẠI BỎ
- **Chọn:** Quản lý tồn kho nguyên tử theo `ISBN`, tách COD và thanh toán online (giữ tồn có TTL), đổi/trả có kiểm tra QC trong 7 ngày.
- **Loại bỏ:** Sàn đa nhà bán (Marketplace 3P), đa chi nhánh O2O, ví điểm thưởng phức tạp nhiều hạng thẻ, giao siêu tốc 2h.

## 4. Vướng mắc / Câu hỏi mở
- Chưa có.

## 5. Bước tiếp theo ngay lập tức
- [ ] Mở phiên chat mới, chạy `/myskill erd-sequence-ui` (Pha 3: thiết kế ERD, Sequence Diagram, Class & UI) dựa trên `docs/DAC_TA_NGHIEP_VU.md` và `docs/DAC_TA_USE_CASES.md`.

## 6. Liên kết nhanh
- Nhật ký gần nhất: [[01-Projects/Bookstore/WorkLog/2026-12-10|2026-12-10]]
- Mục lục tổng: [[INDEX]]
