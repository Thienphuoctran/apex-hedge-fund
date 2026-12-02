# [BAN 4 — QUANT RISK] BÁO CÁO MA TRẬN TƯƠNG QUAN, ĐỊNH CỠ VỊ THẾ & KIỂM THỬ SỨC CHỊU ĐỰNG (STRESS TEST)
**Ngày kiểm toán**: 2026-12-02  
**Công cụ định lượng**: `scripts/quant_portfolio_engine.py` (v5.0 Audited — 0 Imminent Earnings Violations, Chandelier Stop & ATR Risk-Parity)

---

## 1. Tổng Quan Chỉ Số Rủi Ro Danh Mục (Portfolio Risk Telemetry)
- **Tỷ trọng Cổ phiếu / Tiền mặt (T-Bills ~5%)**: **`60.0% Cổ phiếu` / `40.0% Tiền mặt`**
- **Hệ số Beta Danh mục Tổng hợp (Portfolio Weighted Beta vs S&P 500)**: **`0.39`** *(Thấp hơn đáng kể so với biến động thị trường chung 1.00)*
- **Kiểm soát Cụm Bán dẫn (`NVDA + TSM`)**: **`3.7% NAV`** *(Tuân thủ trần `<= 14.0% NAV`)*
- **Tổng rủi ro danh mục nếu toàn bộ 10 vị thế đồng loạt chạm Stop-Loss `2xATR(14)`**: **`-3.01% NAV`**
- **Số mã bị khóa mua mới do sát lịch BCTC (`0 <= days_to_earnings <= 7`)**: **`1 mã`** (`AVGO`)

---

## 2. Ma Trận Tương Quan Lợi Suất 1 Năm (`Pairwise Return Correlation Matrix`)

| Mã | **`MSFT`** | **`TSM`** | **`JPM`** | **`OXY`** | **`NVDA`** | **`PG`** | **`JNJ`** | **`V`** | **`ABBV`** | **`COST`** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`MSFT`** | `1.00` | 0.18 | 0.13 | -0.11 | 0.21 | -0.09 | -0.14 | 0.22 | -0.08 | -0.07 |
| **`TSM`** | 0.18 | `1.00` | 0.21 | -0.19 | **0.70** | -0.18 | -0.18 | -0.05 | -0.13 | -0.23 |
| **`JPM`** | 0.13 | 0.21 | `1.00` | -0.12 | 0.19 | 0.10 | 0.16 | 0.36 | 0.07 | -0.01 |
| **`OXY`** | -0.11 | -0.19 | -0.12 | `1.00` | -0.13 | -0.16 | 0.01 | -0.11 | 0.01 | 0.05 |
| **`NVDA`** | 0.21 | **0.70** | 0.19 | -0.13 | `1.00` | -0.21 | -0.17 | -0.03 | -0.11 | -0.25 |
| **`PG`** | -0.09 | -0.18 | 0.10 | -0.16 | -0.21 | `1.00` | 0.44 | 0.24 | 0.26 | 0.37 |
| **`JNJ`** | -0.14 | -0.18 | 0.16 | 0.01 | -0.17 | 0.44 | `1.00` | 0.17 | 0.56 | 0.33 |
| **`V`** | 0.22 | -0.05 | 0.36 | -0.11 | -0.03 | 0.24 | 0.17 | `1.00` | 0.23 | 0.25 |
| **`ABBV`** | -0.08 | -0.13 | 0.07 | 0.01 | -0.11 | 0.26 | 0.56 | 0.23 | `1.00` | 0.23 |
| **`COST`** | -0.07 | -0.23 | -0.01 | 0.05 | -0.25 | 0.37 | 0.33 | 0.25 | 0.23 | `1.00` |

---

## 3. Bảng Định Cỡ Vị Thế (`ATR Risk-Parity`), Chandelier Stop & Kiểm Toán Lịch BCTC

| Mã | Ngành | Giá ($) | Stop `2xATR` ($) | Chandelier Trailing ($) | Khoảng cách Stop (%) | Tỷ trọng (% NAV) | Rủi ro tối đa (% NAV) | Điểm IC (/100) | Lịch BCTC (`Earnings Radar`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`PG`** | Consumer Household Staples | $172.02 | **$166.47** | $167.62 | -3.22% | **9.5% NAV** | `-0.31% NAV` | **77/100** | CLEAR (2027-01-22 BMO) |
| **`COST`** | Membership Warehouse Retail | $1077.06 | **$1041.46** | $1079.17 | -3.3% | **9.2% NAV** | `-0.3% NAV` | **76/100** | UPCOMING EARNINGS (8d, AMC) — Lưu ý biến động |
| **`V`** | Global Payment Network | $424.97 | **$407.51** | $420.4 | -4.1% | **7.9% NAV** | `-0.32% NAV` | **80/100** | CLEAR (2027-01-26 AMC) |
| **`JPM`** | Global Diversified Banking | $324.11 | **$309.32** | $341.31 | -4.56% | **6.7% NAV** | `-0.31% NAV` | **83/100** | CLEAR (2027-01-14 BMO) |
| **`ABBV`** | Biotech & Immunology | $284.83 | **$271.1** | $285.82 | -4.82% | **6.7% NAV** | `-0.32% NAV` | **83/100** | CLEAR (2027-02-03 BMO) |
| **`JNJ`** | Pharmaceuticals & MedTech | $265.81 | **$253.39** | $274.73 | -4.68% | **5.9% NAV** | `-0.28% NAV` | **72/100** | CLEAR (2027-01-26 BMO) |
| **`OXY`** | Upstream Oil & Carbon Capture | $55.86 | **$53.01** | $60.51 | -5.1% | **5.4% NAV** | `-0.28% NAV` | **67/100** | CLEAR (2027-02-17 AMC) |
| **`MSFT`** | Enterprise Software & Cloud | $475.46 | **$443.26** | $518.9 | -6.78% | **5.0% NAV** | `-0.34% NAV` | **87/100** | CLEAR (2027-01-27 AMC) |
| **`TSM`** | Global Chip Foundry | $378.32 | **$330.56** | $358.4 | -12.62% | **2.2% NAV** | `-0.28% NAV` | **70/100** | CLEAR (2027-01-14 BMO) |
| **`NVDA`** | Semiconductors & AI | $156.67 | **$128.13** | $174.3 | -18.22% | **1.5% NAV** | `-0.27% NAV` | **68/100** | CLEAR (2027-02-24 AMC) |

### Danh Sách Theo Dõi Tạm Khóa Do Sát Ngày Công Bố BCTC (`Locked Imminent Earnings Watchlist <= 7 Ngày`)
| Mã | Ngành | Giá ($) | Ngày BCTC | Phiên | Số Ngày Còn Lại | Implied Move (±%) | Điểm IC | Lý Do Khóa & Kế Hoạch Hành Động Sau BCTC |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`AVGO`** | Custom AI ASICs & Networking | $341.86 | `2026-12-09` | AMC | **7d** | `±14.5%` | 68/100 | Quan sát phản ứng giá sau BCTC ngày 2026-12-09 trước khi mở vị thế. |

---

## 4. Kiểm Thử Sức Chịu Đựng Danh Mục Trước 3 Cú Sốc Vĩ Mô (`Institutional Stress-Testing`)

| Kịch bản Cú sốc Vĩ mô / Địa chính trị | Giả định S&P 500 | Tác động Dự kiến lên Danh mục | Mức Vượt trội (Alpha Bảo vệ) | Cơ chế Phòng vệ Tự động của Danh mục |
| :--- | :---: | :---: | :---: | :--- |
| **Kịch bản 1: Cú sốc Bán tháo Thị trường (S&P 500 sập -10.0%)**<br>*(Kích hoạt: Khủng hoảng thanh khoản hoặc dữ liệu kinh tế xấu đột biến)* | `-10.0%` | **`-3.73% NAV`** | **`+6.27%`** | Beta danh mục thấp (0.39) + Đệm 40.0% Tiền mặt/T-Bills + Kích hoạt Stop-Loss 2xATR & Chandelier Stop tự động |
| **Kịch bản 2: Cú sốc Lãi suất Fed Diều hâu (US 10Y Yield vọt lên 5.45%)**<br>*(Kích hoạt: PCE/CPI vượt 4.0% buộc Fed tăng lãi suất thêm +25–50 bps)* | `-6.5%` | **`-1.39% NAV`** | **`+5.11%`** | Nhóm Ngân hàng/Tài chính (JPM, V) và 40.0% T-Bills hưởng lợi trực tiếp bù đắp cho nhóm Công nghệ |
| **Kịch bản 3: Cú sốc Giá Dầu Địa chính trị (WTI Crude vọt lên $125/thùng)**<br>*(Kích hoạt: Gián đoạn nghiêm trọng eo biển Hormuz hoặc cơ sở lọc dầu toàn cầu)* | `-5.5%` | **`-0.45% NAV`** | **`+5.05%`** | Vị thế Dầu khí (OXY) và Phòng thủ Thiết yếu/Y tế (PG, JNJ, ABBV, COST) đóng vai trò Natural Hedge bảo vệ NAV |

---

## 5. Phiên Tranh Biện Đối Kháng Đa Tác Tử (`Adversarial Bull vs Bear Debate — CIO Anti-Paralysis Protocol`)
| Mã | Luận Điểm Bảo Vệ Của `Bull Agent` | Phản Biện Đào Bới Rủi Ro Của `Bear Agent` | Phán Quyết Hòa Giải Của `Master CIO` | Điểm Đồng Thuận |
| :--- | :--- | :--- | :--- | :---: |
| **`PG`** | FCF chuẩn hóa đạt +$12.65B USD, tăng trưởng doanh thu +4.0% YoY, giá ($172.02) giữ cấu trúc trên MA200 ($150.64), điểm IC 77/100. | Rủi ro thị trường chung và biến động lãi suất US10Y; không có điểm yếu nội tại BCTC. | **UNANIMOUS_STRONG_APPROVAL (Đồng thuận tuyệt đối Bull & Risk Manager)** | **`92.0/100`** |
| **`COST`** | FCF chuẩn hóa đạt +$6.75B USD, tăng trưởng doanh thu +11.1% YoY, giá ($1077.06) giữ cấu trúc trên MA200 ($981.82), điểm IC 76/100. | CẢNH BÁO ĐỊNH GIÁ/ĐÀ TĂNG: Định giá Fwd P/E cao (43.01x) — Cần tránh mua đuổi giá xanh. | **APPROVED_WITH_60_40_SPLIT (Bác bỏ Veto định giá • Duyệt giải ngân chia nhịp 60/40 Limit Pullback)** | **`84.5/100`** |
| **`V`** | FCF chuẩn hóa đạt +$20.98B USD, tăng trưởng doanh thu +13.2% YoY, giá ($424.97) giữ cấu trúc trên MA200 ($352.07), điểm IC 80/100. | Rủi ro thị trường chung và biến động lãi suất US10Y; không có điểm yếu nội tại BCTC. | **UNANIMOUS_STRONG_APPROVAL (Đồng thuận tuyệt đối Bull & Risk Manager)** | **`92.0/100`** |
| **`JPM`** | FCF chuẩn hóa đạt +$0.0B USD, tăng trưởng doanh thu +10.2% YoY, giá ($324.11) giữ cấu trúc trên MA200 ($325.4), điểm IC 83/100. | Rủi ro thị trường chung và biến động lãi suất US10Y; không có điểm yếu nội tại BCTC. | **UNANIMOUS_STRONG_APPROVAL (Đồng thuận tuyệt đối Bull & Risk Manager)** | **`92.0/100`** |
| **`ABBV`** | FCF chuẩn hóa đạt +$17.69B USD, tăng trưởng doanh thu +10.3% YoY, giá ($284.83) giữ cấu trúc trên MA200 ($244.46), điểm IC 83/100. | Rủi ro thị trường chung và biến động lãi suất US10Y; không có điểm yếu nội tại BCTC. | **UNANIMOUS_STRONG_APPROVAL (Đồng thuận tuyệt đối Bull & Risk Manager)** | **`92.0/100`** |
| **`JNJ`** | FCF chuẩn hóa đạt +$18.5B USD, tăng trưởng doanh thu +5.9% YoY, giá ($265.81) giữ cấu trúc trên MA200 ($251.76), điểm IC 72/100. | Rủi ro thị trường chung và biến động lãi suất US10Y; không có điểm yếu nội tại BCTC. | **UNANIMOUS_STRONG_APPROVAL (Đồng thuận tuyệt đối Bull & Risk Manager)** | **`92.0/100`** |
| **`OXY`** | FCF chuẩn hóa đạt +$4.91B USD, tăng trưởng doanh thu +19.0% YoY, giá ($55.86) giữ cấu trúc trên MA200 ($57.25), điểm IC 67/100. | Rủi ro thị trường chung và biến động lãi suất US10Y; không có điểm yếu nội tại BCTC. | **UNANIMOUS_STRONG_APPROVAL (Đồng thuận tuyệt đối Bull & Risk Manager)** | **`92.0/100`** |
| **`MSFT`** | FCF chuẩn hóa đạt +$2.99B USD, tăng trưởng doanh thu +18.8% YoY, giá ($475.46) giữ cấu trúc trên MA200 ($446.13), điểm IC 87/100. | Rủi ro thị trường chung và biến động lãi suất US10Y; không có điểm yếu nội tại BCTC. | **UNANIMOUS_STRONG_APPROVAL (Đồng thuận tuyệt đối Bull & Risk Manager)** | **`92.0/100`** |
| **`TSM`** | FCF chuẩn hóa đạt +$31.59B USD, tăng trưởng doanh thu +50.9% YoY, giá ($378.32) giữ cấu trúc trên MA200 ($403.45), điểm IC 70/100. | Rủi ro thị trường chung và biến động lãi suất US10Y; không có điểm yếu nội tại BCTC. | **UNANIMOUS_STRONG_APPROVAL (Đồng thuận tuyệt đối Bull & Risk Manager)** | **`92.0/100`** |
| **`NVDA`** | FCF chuẩn hóa đạt +$99.24B USD, tăng trưởng doanh thu +103.2% YoY, giá ($156.67) giữ cấu trúc trên MA200 ($202.37), điểm IC 68/100. | VI PHẠM CẤU TRÚC: Gãy cấu trúc MA200 ($156.67 < $202.37) | **ABSOLUTE_VETO (Từ chối giải ngân do vi phạm lằn ranh đỏ cấu trúc)** | **`35.0/100`** |
