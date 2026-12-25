---
type: project-state
project: "trading-indicator"
track: "general"
workspace: "~/Desktop/Hàng Ngon/trading/indicator"
extra_workspaces: ""
knowledge_tags: "pinescript, tradingview, mtf"
status: active
phase: "Nâng cấp HTF.txt (EMA Touch + Anti-Chop) đã chạy live trên TradingView 0 lỗi"
updated: 2026-12-23
index: "[[INDEX]]"
---

# STATE — trading-indicator

## 0. Shift Capsule (Đọc đầu tiên — 20–35 dòng)
- **Đang ở:** `HTF.txt v2 (EMA Touch + Anti-Chop) | main | HEAD: 6a2f430 | Git dirty (M HTF.txt +60/-9; M "trading session.txt" 2+/2- có sẵn)`
- **Mạch phiên trước:** Phỏng vấn đa vòng (`/deep-clarify`) + `search_web` tối ưu phương pháp `15m → 5m` EMA 20/50 pullback + S/R + phiên Á/Âu/Mỹ. Quyết định **xóa `HTF_MTF.txt`** (bảng chữ rườm rà làm chậm ra quyết định), nâng cấp trực tiếp `HTF.txt` (725 dòng, Pine v6) thêm báo chạm/sát EMA 20/50 (`0.25 ATR`) + lọc Anti-Chop (`|E20-E50| ≥ 0.5 ATR` & Slope `3` nến HTF cùng hướng, làm mờ nhãn `#6B7280`) + dùng `time_close` chuẩn từ `request.security()` (giữ 1 call/khung) + cache `lastTouch`. Đã mở kiểm tra live trên TradingView (`OANDA:XAUUSD`, `15m`): compile 0 lỗi, countdown `(09:40)` khớp giờ `16:50:23 UTC+7`, nhãn `1H` tự chuyển xám `#6B7280` khi E20↑/E50↓ (Anti-Chop hoạt động đúng).
- **Verified:** `PASS (verify_htf.py: 725 lines, ()=540/540 []=13/13 {}=0/0, 0 tab, request.security=1, tuple=9, plots=2, 10 simulation cases + ringPos bounds; live TradingView OANDA:XAUUSD 15m compile 0 lỗi, Settings hiện đủ nhóm EMA TOUCH & ANTI-CHOP 14/0.25/0.5/3, nhãn 1H xám #6B7280 đúng Chop, countdown (09:40) khớp UTC+7)` *(chưa kiểm live trạng thái nến trend sạch chạm E20/E50/cả 2)*.
- **Exact Resume Point:** `HTF.txt` [`method updateLive`, L529-L640] — Khi mở lại: xóa bản `HTF EMA` cũ đang ẩn trên legend TradingView, sau đó quyết định có tinh chỉnh UI nhỏ (**mờ luôn countdown `(09:40)` khi Chop** & **đổi màu countdown đồng bộ khi chạm EMA**) để tín hiệu rõ mắt hơn hay giữ nguyên, và có commit `HTF.txt` lên Git hay chưa.
- **Active Queue (3–8 bước):**
  - `[x]` Phỏng vấn `/deep-clarify` + tra cứu phương pháp `15m → 5m` EMA 20/50 pullback (Trigger 5m, Phiên/News/Rollover, Quản lý vốn `1%`/`R`)
  - `[x]` Xóa `HTF_MTF.txt` (untracked)
  - `[x]` Cập nhật `HTF.txt` (EMA Touch + Anti-Chop + `time_close` + `lastTouch` cache) & PASS `verify_htf.py`
  - `[x]` Kiểm chứng compile & chạy live trên TradingView (`OANDA:XAUUSD` `15m`) → 0 lỗi, Chop hoạt động đúng
  - `[ ]` Xóa bản `HTF EMA` cũ (đang ẩn) trên legend TradingView & test thêm cặp có trend sạch (`5m`/`US30`) → **DoD:** thấy rõ viền dày `2px` + nhãn `E20` xanh / `E50` vàng / `cả 2` cam
  - `[ ]` Cân nhắc tinh chỉnh UI Chop (mờ cả countdown khi Chop + đồng bộ màu countdown khi chạm EMA) nếu thấy xám `#6B7280` còn chìm
  - `[ ]` Quyết định commit `HTF.txt` (tách riêng khỏi `trading session.txt`)
- **In-Flight:** `M HTF.txt` (`+60/-9`, chưa commit); `M "trading session.txt"` (`+2/-2` có sẵn từ trước, chưa chạm). Trên TradingView layout `Vô danh` đang còn 1 instance `HTF EMA` cũ (ẩn mắt) phía trên bản mới.
- **Recent Symbols / Interfaces:** `GRP_TCH` (`i_tOn`, `i_tAtrLen`, `i_tAtrMult`, `i_tBothCol`, `i_cOn`, `i_cGapAtr`, `i_cSlopeLb`, `i_cDimCol`), `HTFCache.liveAtr`, `PanelSlot.lastTouch`, `fetchHTF` (tuple 9 phần tử gồm `ta.atr(i_tAtrLen)` & `time_close`), `updateLive()` (khối Anti-Chop + touch highlight).
- **Micro-Decisions (trong ca):**
  - Phương pháp thực chiến: **Trend + Trendline + S/R + `15m → 5m` EMA 20/50 pullback**; CẤM FVG, bảng chữ, auto-trendline, tự vẽ S/R/tia ngang lên chart chính.
  - Giữ tách riêng `trading session.txt` (không gộp vào `HTF.txt`).
  - Báo chạm/sát theo `0.25 × ATR(14)` (`0.0` = chạm cứng); màu: `E20` = `ema1Color` (`#2962FF`), `E50` = `ema2Color` (`#FFEB3B`), cả 2 = `#FF9800`, giữ nguyên màu thân nến xanh/đỏ.
  - Anti-Chop mặc định bật: `|e1 - e2| ≥ 0.5 × ATR` + Slope cùng hướng so với nến HTF lùi `3` nến trong `HTFCache` (0 thêm `request.security()`); khi Chop không báo chạm giả và làm mờ nhãn `#6B7280`.
  - Giữ nguyên preset `HTF 1..6`, `halfW`, `pad`, `spC`, `spH` gốc của `HTF.txt`.
- **Ngõ cụt (Cấm lặp):** Cấm nhồi bảng chữ dashboard như `HTF_MTF.txt` (đã xóa) vì làm chậm đọc chart. Cấm vẽ S/R hay đường EMA HTF đè chart chính. Đừng đánh giá `HTF.txt` chưa chạy chỉ vì không thấy chữ mới — trên `15m` khi `4H`/`D` tắt chỉ hiện `1H`, và màu `#6B7280` cạnh countdown vàng dễ gây hiểu nhầm là không đổi.
- **Blocker:** Không có.
- **Ca sau PHẢI đọc trước (L1.5):**
  - `HTF.txt` [`GRP_TCH`, L67-L76] — Bộ input EMA Touch & Anti-Chop.
  - `HTF.txt` [`fetchHTF`, L333-L355] — Tuple 9 phần tử `request.security()` (`liveAtr` + `time_close`).
  - `HTF.txt` [`method updateLive`, L529-L640] — Nơi tinh chỉnh màu/border chạm EMA, Anti-Chop & countdown khi Chop.

## 1. Mục tiêu, Stack & Lệnh Nhanh
- **Mục tiêu:** Panel nến HTF siêu sạch giúp đọc đa khung `15m → 5m` trong 1 giây không cần nhảy khung, lọc Chop và báo chạm/sát EMA 20/50 ngay trong panel.
- **Stack:** TradingView Pine Script v6 (`indicator`, `overlay=true`).
- **Lệnh:** Kiểm tĩnh `python <scratch>/verify_htf.py` | Test live: TradingView Pine Editor → Save / Add to chart.

## 2. Bản đồ Nguồn chân lý (Append-Only — CHỈ CỘNG DỒN, CẤM XÓA)
### `track: general`
| Hạng mục | TT | Tệp nguồn chân lý |
| :--- | :--- | :--- |
| **Gốc đối chiếu** | ✅ | `HTF.txt` (v2: 725 dòng, EMA Touch + Anti-Chop, chạy live 0 lỗi trên TradingView) |
| **Bản nâng cấp MTF** | ✅ | `HTF_MTF.txt` *(đã loại bỏ & xóa trong Phiên 2 vì bảng chữ gây chậm)* |
| **Session indicator** | ⬜ | `trading session.txt` (giữ tách riêng, đang modified sẵn trước phiên) |

## 3. Bất biến & Quy tắc Lõi (1 dòng/mục)
- `INV-01`: Giữ chart chính sạch tuyệt đối — không bảng chữ, không FVG, không auto-trendline/S/R/EMA HTF đè nến chính.
- `INV-02`: Tái dùng chung 1 hàm `fetchHTF` / `request.security()` cho mỗi khung (tổng ≤ 6/40 calls).
- `INV-03`: Dùng ATR của chính khung HTF để đo sát (`0.25 ATR`) và Anti-Chop (`0.5 ATR`) cho đa cặp.
- `INV-04`: Giữ tách riêng `trading session.txt` khỏi `HTF.txt`.

## 4. Quyết định Kiến trúc & Phương án Loại bỏ
- **Chọn:** Nâng cấp trực tiếp `HTF.txt` với EMA Touch highlight + Anti-Chop (Spacing + Slope từ ring buffer `HTFCache`) + `time_close` chuẩn + `lastTouch` cache.
- **Loại bỏ:** (a) Bảng Dark Heatmap `HTF_MTF.txt` *(rườm rà, làm chậm đọc nến)*; (b) FVG / auto-trendline / tự vẽ S/R *(ngoài phương pháp tối giản của user)*; (c) Đổi preset mặc định `HTF 1..6` *(user muốn giữ nguyên)*; (d) Gộp `trading session.txt`.

## 5. Bẫy Kỹ thuật & Gotchas (Tỉa nếu > 30 ngày / đã fix)
- PowerShell 5.1 dễ lỗi escape dấu nháy khi chạy `python -c` phức tạp — nên chạy script `.py` riêng.
- `Get-Content` trên PowerShell 5.1 có thể hiển thị sai UTF-8 nếu không truyền `-Encoding UTF8` (nên ưu tiên `read_file`).
- Khi `halfW=1` trên panel HTF, `border_width=2` lúc chạm EMA có thể hơi dày tùy theme; nhãn Chop `#6B7280` cạnh countdown vàng `#E1D463` hơi chìm mắt.

## 6. Liên kết nhanh
- WorkLog: [[01-Projects/trading-indicator/WorkLog/2026-12-23|2026-12-23]] | Mục lục: [[INDEX]]
