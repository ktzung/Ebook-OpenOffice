# Bài 2.2: Định dạng ô (Format Cells) — Custom format số tiền, ngày tháng chuẩn VN

---

## PHẦN A: STORYTELLING

### "Số tiền 50000000 hiển thị thành '50000000' — không có dấu phẩy!"

Em Lan — nhân viên kế toán — tạo bảng tổng hợp chi phí. Cột "Tổng tiền" hiển thị: 50000000, 30000000, 120000000... Sếp mở ra nói: "Không có dấu phẩy phân cách hàng nghìn? Không có ký hiệu tiền tệ? Đọc không nổi!"

Lan cần dùng **Format Cells** để hiển thị: 50,000,000 ₫ thay vì 50000000.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Số tiền không có dấu phẩy, không ký hiệu |
| **Prerequisites** | Bài 2.1 |
| **Outcomes** | Format Cells: Number, Currency, Date, Percentage, Custom format |

### Format Cells Categories

```
┌─────────────────────────────────────────────────────────────┐
│           FORMAT CELLS CATEGORIES                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  GENERAL:       50000000 (mặc định)                       │
│  NUMBER:        50,000,000.00 (dấu phẩy + thập phân)      │
│  CURRENCY:      50,000,000 ₫ (tiền tệ VN)                │
│  ACCOUNTING:    ₫ 50,000,000.00 (căn chỉnh ký hiệu)      │
│  DATE:          29/06/2026 (chuẩn VN)                     │
│  TIME:          14:30:00                                   │
│  PERCENTAGE:    45.00%                                     │
│  SCIENTIFIC:    5.00E+07                                   │
│  FRACTION:      1/2                                        │
│  TEXT:          "50000000" (text, không tính được)         │
│                                                             │
│  CUSTOM FORMAT:                                             │
│  → #,##0        → 50,000,000                              │
│  → #,##0 ₫      → 50,000,000 ₫                           │
│  → 0.00%        → 45.00%                                  │
│  → DD/MM/YYYY   → 29/06/2026                              │
│  → #,##0 "VND"  → 50,000,000 VND                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Format Cells | Format → Cells | `Ctrl+1` |
| Number format | Tab "Numbers" → Category | — |
| Currency VN | Tab "Numbers" → Currency → Symbol: ₫ | — |
| Date format | Tab "Numbers" → Date → Format: DD/MM/YYYY | — |
| Custom format | Tab "Numbers" → Custom | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Format số tiền**

```
1. Chọn cột "Tổng tiền" (drag select)
2. Format → Cells → Tab "Numbers"
3. Category: Currency
4. Symbol: ₫ (VND)
5. Decimal places: 0
6. OK → 50000000 → 50,000,000 ₫
```

**Bước 2: Format phần trăm**

```
1. Chọn cột "Tỷ lệ"
2. Format → Cells → Tab "Numbers"
3. Category: Percentage
4. Decimal places: 2
5. OK → 0.45 → 45.00%
```

**Bước 3: Format ngày tháng**

```
1. Chọn cột "Ngày"
2. Format → Cells → Tab "Numbers"
3. Category: Date
4. Format: DD/MM/YYYY (chuẩn VN)
5. OK → 2026-06-29 → 29/06/2026
```

**Bước 4: Custom format**

```
1. Chọn cột
2. Format → Cells → Tab "Numbers"
3. Category: Custom
4. Format code: #,##0 "VND"
5. OK → 50000000 → 50,000,000 VND
```

**Bước 5: Conditional format + Color**

```
1. Chọn cột "Tổng tiền"
2. Format → Conditional Formatting
3. Condition: Value > 100,000,000
4. Background: Light Green
5. OK → Số > 100 triệu hiển thị màu xanh
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         FORMAT CELLS CHEAT SHEET                            │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┬───────────────────────────────────────┐  │
│  │ Category     │ Format code                           │  │
│  ├──────────────┼───────────────────────────────────────┤  │
│  │ General      │ (mặc định)                            │  │
│  │ Number       │ #,##0.00                               │  │
│  │ Currency     │ #,##0 ₫                                │  │
│  │ Percentage   │ 0.00%                                  │  │
│  │ Date         │ DD/MM/YYYY                             │  │
│  │ Time         │ HH:MM:SS                               │  │
│  │ Custom       │ #,##0 "VND" hoặc DD/MM/YYYY HH:MM     │  │
│  └──────────────┴───────────────────────────────────────┘  │
│                                                             │
│  ✅ Đặt format TRƯỚC khi nhập dữ liệu                    │
│  ✅ Dùng #,##0 cho số tiền (dấu phẩy phân cách)          │
│  ✅ Dùng DD/MM/YYYY cho ngày tháng VN                     │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Để format nhanh, dùng **phím tắt**: Ctrl+1 mở Format Cells. Hoặc dùng toolbar: Click nút "$" (Currency), "%" (Percentage) trên Formatting Bar!

### 📋 CheatSheet Phím tắt Bài 2.2

| Phím tắt | Hành động |
|---|---|
| `Ctrl+1` | Format Cells |
| Click "$" toolbar | Currency format |
| Click "%" toolbar | Percentage format |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Số tiền 50000000 hiển thị không dấu phẩy? Không ký hiệu tiền tệ? Hôm nay mình sẽ hướng dẫn **Format Cells** — cách hiển thị số tiền, ngày tháng chuẩn Việt Nam."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Ctrl+1 → Currency → ₫ | "Format số tiền với dấu ₫" |
| 0:50 | Percentage → 0.00% | "Format phần trăm" |
| 1:10 | Date → DD/MM/YYYY | "Format ngày tháng chuẩn VN" |
| 1:30 | Custom: #,##0 "VND" | "Custom format" |
| 1:50 | Conditional Formatting | "Tô màu theo điều kiện" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Tham chiếu địa chỉ ô** — chìa khóa để không sai công thức. Like & Subscribe!"

---
*Bài 2.2: Format Cells — ROADMAP OpenOffice*
