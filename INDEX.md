# Raymond_Brain — Trung tâm Tri thức & Ngữ cảnh AI

> **Chủ sở hữu:** Raymond | **Định hướng:** Đa mảng (`.NET`, `Fullstack`, `AI Engineer`...)
> **Giao thức v3.1:** `~/.agents/skills/raymond-brain/SKILL.md` | **Verifier & Context Packer đa OS:** `~/.agents/skills/raymond-brain/scripts/brain_ops.py`
> **4 tầng đọc:** `L0` (`INDEX.md`) → `L1` (`STATE.md` khối `0. Shift Capsule` 20–35 dòng) → `brain_ops.py context-pack` (Git multi-repo + `diff --stat` + `Phiên cuối` WorkLog + `QUEUE.md` + `02-Knowledge/` gợi ý) → `L1.5` (`<= 150 dòng/file`) → `L2` (chỉ mở khi cần).

## Dự án đang hoạt động (`01-Projects/`)

| Dự án | Workspace cục bộ | Trạng thái | Tệp trạng thái (L1) |
| :--- | :--- | :--- | :--- |
| **xeplichhocphan** (Công cụ Xếp TKB SGU) | `~/Desktop/DuAnXepLich` | Fix UTF-8 BOM, Đăng xuất header, Lazy Token & Chẩn đoán 0 lịch (`93dc786`, đã push) | [xeplichhocphan STATE](01-Projects/xeplichhocphan/STATE.md) |
| **agent-skill** (Global Rules & Skills v3.1) | `~/.agents/skills` | Đã test A/B Cụm 1 `v2.1` vs `v3.1` (`9.3` vs `8.7`, giảm `-46.06%` bytes đọc), chờ duyệt commit 3 repo | [agent-skill STATE](01-Projects/agent-skill/STATE.md) |
| **geargo-webapp** (GearGo Outdoor Rental) | `~/Desktop/GearGo_Webapp` | Xong `TASK-01 [P0]` (Ảnh danh mục + sửa ảnh vỡ SP + `SEC-06/07`, `5f7b8b1`, đã push), sẵn sàng `TASK-02 [P0]` | [geargo-webapp STATE](01-Projects/geargo-webapp/STATE.md) |

## Kho Tri thức Dùng chung (`02-Knowledge/`)
- Lưu kiến thức tái sử dụng theo chủ đề (`Backend/`, `Frontend/`, `AI/`, `DevOps/`, `Database/`, `System-Design/`...) qua `save note`.

## Dự án đã hoàn thành & Lưu trữ (`03-Archive/`)

| Dự án | Ngày hoàn thành | Tóm tắt | Tệp lưu trữ |
| :--- | :--- | :--- | :--- |
| *(Trống)* | — | — | — |

## Mẫu tài liệu (`_Templates/`)
- `_Templates/` — `Project-STATE` (Shift Capsule v3), `WorkLog-Daily`, `Brainstorm`, `Infrastructure`.

## 5 Lệnh lõi
- **`load [<TenDuAn>]`**: Đọc `L0` + chạy `brain_ops.py context-pack` (Shift Capsule + Git multi-repo + `Phiên cuối` WorkLog) → trả `Shift Brief` (8–11 dòng).
- **`checkpoint [<TenDuAn>]`**: Lưu nhanh giữa phiên dài (`end-prep` → cập nhật nóng `Shift Capsule` → `verify-end`, không tạo block WorkLog mới).
- **`end [<TenDuAn>]`**: Chạy `brain_ops.py end-prep` → cập nhật `Shift Capsule` v3.1 (`HEAD`, `Mạch phiên trước`, `Verified`, `Exact Resume Point`, `Active Queue`, `In-Flight`, `Recent Symbols`, `Micro-Decisions`, `L1.5`) + `Auto-Dream` + nối `WorkLog/` → chạy `brain_ops.py verify-end`.
- **`save note`**: Lưu vào `02-Knowledge/<ChuDe>/`, không chạm `01-Projects/`.
- **`archive <TenDuAn>`**: Đánh dấu `archived`, chuyển sang `03-Archive/<TenDuAn>/` và cập nhật bảng trên.
