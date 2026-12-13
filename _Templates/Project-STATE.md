---
type: project-state
project: "<TenDuAn>"
track: "ooad-sdlc" # ooad-sdlc | quick-ship | ai-eval-lab | general
workspace: "<DuongDanWorkspace>"
extra_workspaces: "" # Tùy chọn cho dự án đa repo, VD: "~/repo-b, ~/repo-c"
knowledge_tags: "" # Tùy chọn nối với 02-Knowledge/, VD: "dotnet, security, playwright"
status: active
phase: "Pha 0"
updated: YYYY-MM-DD
index: "[[INDEX]]"
---

# STATE — <TenDuAn>

<!-- Mục tiêu 100–200 dòng (trần cứng <= 260). Cấm nhồi raw schema/log/diff dài. Auto-Dream: xóa mâu thuẫn & tỉa Gotchas > 30 ngày khi `end`. -->

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `<Pha | nhánh | HEAD: <short-hash> | Git sạch/dirty>` *(ghi đủ HEAD cho cả extra_workspaces nếu có)*
- **Mạch phiên trước:** `<2–4 câu cụ thể: vừa sửa file/hàm nào, vì sao chọn cách đó, kết quả thực tế>`
- **Verified:** `<PASS (<lệnh thật + kết quả>) / CHƯA TEST / FAIL (<lỗi cụ thể>)>`
- **Exact Resume Point:** `<file>` [`<symbol/Lxx>`] — `<hành động đầu tiên + lệnh chạy/test đầu tiên>`
- **Active Queue (3–8 bước; >10 tách `QUEUE.md`):**
  - `[x]` `<bước vừa xong>`
  - `[/]` `<bước đang/sắp làm>` → **DoD:** `<tiêu chí kiểm chứng>`
  - `[ ]` `<bước kế tiếp>`
- **In-Flight:** `Không có` *(hoặc file sửa dở uncommitted, giả thuyết debug hiện tại, test đang fail)*
- **Recent Symbols / Interfaces:** `Không có` *(hàm/class/endpoint/config vừa tạo hoặc vừa đổi chữ ký trong ca)*
- **Micro-Decisions (trong ca):** `Không có` *(2–6 quyết định nhỏ / sở thích vừa chốt để ca sau không hỏi lại)*
- **Ngõ cụt (Cấm lặp):** `Không có`
- **Blocker:** `Không có`
- **Ca sau PHẢI đọc trước (L1.5):**
  - `<file>` [`<symbol/rg/Lxx-Lyy>`] — `<đọc để làm gì>` *(1–5 mục, `<= 150 dòng/file`)*

## 1. Mục tiêu, Stack & Lệnh Nhanh
- **Mục tiêu:** ...
- **Stack:** ...
- **Lệnh:** Dev `...` | Build/Lint `...` | Test/Eval `...`

## 2. Bản đồ Nguồn chân lý (Append-Only — CHỈ CỘNG DỒN, CẤM XÓA)
<!-- Khởi tạo dự án mới: giữ ĐÚNG 1 bảng theo track, XÓA các bảng còn lại: -->

### `track: ooad-sdlc` (Pha 0 → 8)
| Pha | TT | Tệp nguồn chân lý |
| :--- | :--- | :--- |
| **0–1. Nghiệp vụ** | ⬜ | `docs/DAC_TA_NGHIEP_VU.md` |
| **2a–2b. BFD & UC** | ⬜ | `docs/diagrams/bfd/`, `docs/diagrams/usecases/DAC_TA_USE_CASES.md` |
| **3a–3b. Data & Seq** | ⬜ | `docs/diagrams/{erd,rdm,class,sequences}/` |
| **3c–3d. UI & Proto** | ⬜ | `docs/diagrams/ui-spec/UI_SPEC.md`, `prototype/` |
| **4–8. Arch/Plan/Rel** | ⬜ | `docs/ADRs.md`, `docs/API_CONTRACT.md`, `docs/plans/`, `tests/` |

### `track: quick-ship`
| Hạng mục | TT | Tệp nguồn chân lý |
| :--- | :--- | :--- |
| **Mini Spec** | ⬜ | `docs/MINI_SPEC.md` (`<= 80 dòng`) |
| **Code & UI** | ⬜ | `src/` (`core/`/`adapters/`/`ui/`), `README.md` |

### `track: ai-eval-lab`
| Hạng mục | TT | Tệp nguồn chân lý |
| :--- | :--- | :--- |
| **Pipeline Spec** | ⬜ | `docs/PIPELINE_SPEC.md` (I/O, DAG, Kill-Switch) |
| **Prompts & Data** | ⬜ | `prompts/`, `datasets/{golden,fixtures}/` |
| **Eval Baseline** | ⬜ | `reports/eval_baseline.json` |

### `track: general`
| Hạng mục | TT | Tệp nguồn chân lý |
| :--- | :--- | :--- |
| **Tổng quan** | ⬜ | `README.md`, `docs/` |

## 3. Bất biến & Quy tắc Lõi (1 dòng/mục)
- `INV-01`: ...

## 4. Quyết định Kiến trúc & Phương án Loại bỏ
- **Chọn:** ...
- **Loại bỏ:** ... *(Lý do: ...)*
- **Delta Ripple:** ...

## 5. Bẫy Kỹ thuật & Gotchas (Tỉa nếu > 30 ngày / đã fix)
- ...

## 6. Liên kết nhanh
- WorkLog: [[01-Projects/<TenDuAn>/WorkLog/YYYY-MM-DD|YYYY-MM-DD]] | Mục lục: [[INDEX]]
