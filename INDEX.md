# Raymond_Brain — Trung tâm Tri thức & Ngữ cảnh AI

> **Chủ sở hữu:** Raymond — Người đam mê lập trình  
> **Định hướng:** Linh hoạt đa mảng (`.NET`, `Fullstack`, `AI Engineer` và các công nghệ khác tùy dự án)  
> **Nguyên tắc đọc (Tiết kiệm Token):** L0 (`INDEX.md`) -> L1 (`01-Projects/<TenDuAn>/STATE.md`) -> chỉ đọc L2 (`WorkLog/`, `Brainstorm/`, `Infrastructure/`, `Report/`, `02-Knowledge/`) khi cần chi tiết.

## Dự án đang hoạt động (`01-Projects/`)

| Dự án | Workspace cục bộ | Trạng thái | Tệp trạng thái (L1) |
| :--- | :--- | :--- | :--- |
| **Bookstore** (Hệ thống bán sách trực tuyến) | Chưa tách repo (tạm trong `~/Desktop/DuAnXepLich`) | Xong Pha 0–2, chuẩn bị Pha 3 (`erd-sequence-ui`) | [Bookstore STATE](01-Projects/Bookstore/STATE.md) |

## Kho Tri thức Dùng chung (`02-Knowledge/`)
- Lưu kiến thức tái sử dụng theo chủ đề hoặc tech stack (ví dụ `Backend/`, `Frontend/`, `AI/`, `DevOps/`, `System-Design/`...). Tự tạo thư mục con khi phát sinh ghi chú mới.

## Dự án đã hoàn thành & Lưu trữ (`03-Archive/`)

| Dự án | Ngày hoàn thành | Tóm tắt | Tệp lưu trữ |
| :--- | :--- | :--- | :--- |
| *(Trống)* | — | — | — |

## Mẫu tài liệu (`_Templates/`)
- `_Templates/` — Mẫu chuẩn cho `STATE`, `WorkLog`, `Brainstorm`, `Infrastructure`.

## Quy ước lệnh nhanh với AI
- **`load [<TenDuAn>]`** (hoặc `load brain`): Đọc `01-Projects/<TenDuAn>/STATE.md` (hỏi xác nhận nếu workspace đang mở khác tên dự án).
- **`end [<TenDuAn>]`** (hoặc `end the session`): Chốt tiến độ dự án vào `STATE.md` (<= 40 dòng) + `WorkLog/YYYY-MM-DD.md` + `[[wikilink]]`. Không dùng cho chat hỏi lặt vặt.
- **`save note`** (hoặc `end note`): Lưu kiến thức dùng chung từ chat lặt vặt vào `02-Knowledge/<ChuDe>/`, không chạm `01-Projects/`.
- **`archive <TenDuAn>`**: Khi hoàn thành/bảo vệ xong đồ án — chốt `status: archived`, chuyển thư mục sang `03-Archive/<TenDuAn>/` và chuyển dòng sang bảng Lưu trữ bên trên.
