---
type: project-state
project: "<TenDuAn>"
track: "ooad-sdlc" # ooad-sdlc | quick-ship | ai-eval-lab | general
workspace: "<DuongDanWorkspace>"
status: active
phase: "Pha 0"
updated: YYYY-MM-DD
index: "[[INDEX]]"
---

# STATE — <TenDuAn>

<!-- Trần mục tiêu 80–150 dòng (trần cứng <= 200 dòng). KHÔNG nhồi raw schema/Use Case/log dài — chỉ giữ tín hiệu lõi + đường dẫn gốc. Tự tỉa Gotchas > 30 ngày / đã sửa khi chạy end. -->

## 0. Biên bản Bàn giao Ca (Shift Handoff — <= 10 dòng, Đọc đầu tiên)
- **Đang ở:** `<Pha / Nhánh / HEAD: <short-hash> / Tình trạng Git>`
- **Ca trước đã làm & Kiểm chứng:** `<việc xong>` | **Verified:** `<PASS: lệnh / CHƯA TEST / FAIL: lỗi>`
- **Ngõ cụt đã thử (Cấm lặp lại):** `Không có` *(hoặc `Đã thử X nhưng hỏng vì Y`)*
- **Việc đầu tiên ca sau làm + DoD:** `<đúng 1 mục tiêu kế tiếp>` → **Xong khi:** `<tiêu chí kiểm chứng>`
- **Ca sau PHẢI đọc trước (L1.5):** `<file> [<mục/rg/hàm>] — <đọc để làm gì>` *(1–4 mục, `<= 150 dòng/tệp`)*
- **Đang chờ / Blocker:** `Không có` *(hoặc Gate / lỗi chặn / việc kế tiếp `[ ]`)*

## 1. Mục tiêu, Tech Stack & Lệnh Chạy Nhanh
- **Mục tiêu:** ...
- **Stack:** ...
- **Lệnh hay dùng:**
  - Dev: `...`
  - Build / Lint: `...`
  - Test / Eval: `...`

## 2. Bản đồ Nguồn chân lý (Append-Only — CHỈ CỘNG DỒN, CẤM XÓA)
<!-- Khi khởi tạo dự án mới, chỉ giữ ĐÚNG 1 bảng theo track và XÓA các bảng không dùng: -->

### `track: ooad-sdlc` (Pha 0 → 8)
| Pha | Trạng thái | Tệp nguồn chân lý trong repo (`docs/` / `prototype/`) |
| :--- | :--- | :--- |
| **0–1. Nghiệp vụ** | ⬜ | `docs/DAC_TA_NGHIEP_VU.md` |
| **2a. BFD** | ⬜ | `docs/diagrams/bfd/` |
| **2b. Use Case** | ⬜ | `docs/diagrams/usecases/DAC_TA_USE_CASES.md`, `puml/` |
| **3a. ERD/RDM/Class** | ⬜ | `docs/diagrams/erd/`, `rdm/`, `class/` |
| **3b. Sequence** | ⬜ | `docs/diagrams/sequences/SEQUENCE_INDEX.md`, `PH*/` |
| **3c. UI Spec** | ⬜ | `docs/diagrams/ui-spec/UI_SPEC.md`, `Wireflow.mmd` |
| **3d. UI Prototype** | ⬜ | `prototype/` *(hoặc link Figma)* |
| **4. Architecture** | ⬜ | `docs/ADRs.md`, `docs/API_CONTRACT.md` |
| **5–8. Plan/Test/Rel** | ⬜ | `docs/plans/`, `tests/` *(Pha 6 dùng `dev-core`)* |

### `track: quick-ship`
| Hạng mục | Trạng thái | Tệp nguồn chân lý trong repo |
| :--- | :--- | :--- |
| **Mini Spec & Blueprint** | ⬜ | `docs/MINI_SPEC.md` (`<= 80 dòng`, OOAD Lite + Non-Goals) |
| **Code, UI Studio & Deploy** | ⬜ | `src/` (`core/`/`adapters/`/`ui/`), `README.md` *(Ngày 2+ dùng `dev-core`)* |

### `track: ai-eval-lab`
| Hạng mục | Trạng thái | Tệp nguồn chân lý trong repo |
| :--- | :--- | :--- |
| **Pipeline & Guardrails** | ⬜ | `docs/PIPELINE_SPEC.md` (I/O Contract, DAG, Kill-Switch) |
| **Prompts, Golden & Fixtures** | ⬜ | `prompts/`, `datasets/golden/`, `datasets/fixtures/` (Record-Replay) |
| **Baseline & Eval** | ⬜ | `reports/eval_baseline.json` (Baseline: `...` \| Latest: `...`) |

### `track: general`
| Hạng mục | Trạng thái | Tệp nguồn chân lý trong repo |
| :--- | :--- | :--- |
| **Tổng quan & Kiến trúc** | ⬜ | `README.md`, `docs/` |

## 3. Bất biến / Quy tắc Nghiệp vụ & An toàn Lõi (1 dòng/mục)
- `INV-01` / `Guardrail`: ...

## 4. Quyết định Kiến trúc, Phương án ĐÃ LOẠI BỎ & Quay lui Thác nước
- **Chọn:** ...
- **Loại bỏ:** ... *(Lý do: ...)*
- **Delta Ripple (nếu có):** ...

## 5. Bẫy Kỹ thuật & Gotchas Đang Hiệu lực (Tự tỉa nếu > 30 ngày / đã fix)
- ...

## 6. Liên kết nhanh
- Nhật ký gần nhất: [[01-Projects/<TenDuAn>/WorkLog/YYYY-MM-DD|YYYY-MM-DD]] | Mục lục: [[INDEX]]
