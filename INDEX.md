# Raymond_Brain — Trung tâm Tri thức & Ngữ cảnh AI

> **Chủ sở hữu:** Raymond — Người đam mê lập trình  
> **Định hướng:** Linh hoạt đa mảng (`.NET`, `Fullstack`, `AI Engineer` và các công nghệ khác tùy dự án)  
> **Giao thức chuẩn (Đa OS / Tiết kiệm Token):** `~/.agents/skills/raymond-brain/SKILL.md`  
> **Nguyên tắc đọc 4 tầng (Shift Handoff):** `L0` (`INDEX.md`) → `L1` (`01-Projects/<TenDuAn>/STATE.md`, đọc `Biên bản Bàn giao Ca` trước) → `Shift Check` (`git status -s; git log -n 5 --oneline`) → `L1.5` (đúng mục/hàm chỉ định, `<= 150 dòng/tệp`) → chỉ mở `L2` (`WorkLog/`, `Brainstorm/`, `Infrastructure/`, `Report/`, `02-Knowledge/`) khi người dùng yêu cầu.

## Dự án đang hoạt động (`01-Projects/`)

| Dự án | Workspace cục bộ | Trạng thái | Tệp trạng thái (L1) |
| :--- | :--- | :--- | :--- |
| **xeplichhocphan** (Công cụ Xếp TKB SGU) | `~/Desktop/DuAnXepLich` | Fix UTF-8 BOM, Đăng xuất header, Lazy Token & Chẩn đoán 0 lịch (`93dc786`, đã push) | [xeplichhocphan STATE](01-Projects/xeplichhocphan/STATE.md) |
| **agent-skill** (Global Rules & Skills v2.1) | `~/.agents/skills` | Đã chốt v2.1 (`324347f` skills, `cc227ea` rules + `always_on` + hardlink `GEMINI.md`), chưa push remote | [agent-skill STATE](01-Projects/agent-skill/STATE.md) |

## Kho Tri thức Dùng chung (`02-Knowledge/`)
- Lưu kiến thức tái sử dụng theo chủ đề/stack (`Backend/`, `Frontend/`, `AI/`, `DevOps/`, `Database/`, `System-Design/`...). Tự tạo thư mục con khi lưu ghi chú mới qua `save note`.

## Dự án đã hoàn thành & Lưu trữ (`03-Archive/`)

| Dự án | Ngày hoàn thành | Tóm tắt | Tệp lưu trữ |
| :--- | :--- | :--- | :--- |
| *(Trống)* | — | — | — |

## Mẫu tài liệu (`_Templates/`)
- `_Templates/` — Mẫu chuẩn cho `Project-STATE`, `WorkLog-Daily`, `Brainstorm`, `Infrastructure`.

## Quy ước 4 lệnh lõi với AI
- **`load [<TenDuAn>]`** (`load brain`): Đọc `L0 → L1` + `Shift Check` 1 lệnh (`git -C <workspace>`) → trả `Shift Brief` 6–8 dòng (hiển thị sẵn danh sách `L1.5`, không tự đọc `WorkLog/`).
- **`end [<TenDuAn>]`** (`end the session`): Đối chiếu Git thật → cập nhật `Biên bản Bàn giao Ca` (`HEAD`, `Verified`, `Ngõ cụt`, `1 việc + DoD`, `L1.5`) + `STATE.md` (`80–150 dòng`, trần `<= 200`, `Auto-Dream` xóa mâu thuẫn) + `WorkLog/YYYY-MM-DD.md` (`<= 20 dòng/phiên`). Dùng cả trước `/clear` hoặc `/compact`.
- **`save note`** (`end note`): Lưu tri thức dùng chung vào `02-Knowledge/<ChuDe>/`, không chạm `01-Projects/`.
- **`archive <TenDuAn>`**: Chốt `status: archived`, chuyển sang `03-Archive/<TenDuAn>/` và cập nhật bảng Lưu trữ ở trên.
