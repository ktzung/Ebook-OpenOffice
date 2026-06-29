# Bài 2.5: Định dạng có điều kiện (Conditional Formatting) — Tô màu cảnh báo deadline

---

## PHẦN A: STORYTELLING

### "Deadline 30 dự án, không biết dự án nào sắp hết hạn!"

Em Phong — nhân viên PM — quản lý 30 dự án trên Calc. Cột "Hạn chót" chứa ngày deadline. Mỗi tuần, Phong phải ngồi check từng dòng xem dự án nào sắp hết hạn. Mất 30 phút!

Mình hướng dẫn: "Dùng **Conditional Formatting** — tô màu tự động: đỏ nếu quá hạn, vàng nếu còn 7 ngày, xanh nếu còn an toàn. Chỉ cần nhìn màu là biết ngay!"

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | 30 deadline, check tay mất 30 phút |
| **Prerequisites** | Bài 2.1-2.4 |
| **Outcomes** | Conditional Formatting: Color Scale, Data Bar, Icon Set, Custom formula |

### Conditional Formatting Types

```
┌─────────────────────────────────────────────────────────────┐
│           CONDITIONAL FORMATTING TYPES                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  COLOR SCALE:                                               │
│  🔴 < 50   🟡 50-80   🟢 > 80                            │
│  → Gradient màu từ thấp đến cao                           │
│                                                             │
│  DATA BAR:                                                  │
│  ████████░░░░  80%                                         │
│  █████░░░░░░░  50%                                         │
│  → Thanh bar hiển thị tỷ lệ                               │
│                                                             │
│  ICON SET:                                                  │
│  🟢 90-100  🟡 70-89  🔴 < 70                             │
│  → Biểu tượng theo giá trị                                │
│                                                             │
│  CUSTOM FORMULA:                                            │
│  → =AND(A1>0, A1<7) → Còn dưới 7 ngày                   │
│  → =A1<TODAY() → Quá hạn                                  │
│  → Linh hoạt nhất                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Conditional Formatting | Format → Conditional Formatting | — |
| Color Scale | Format → Conditional → Color Scale | — |
| Data Bar | Format → Conditional → Data Bar | — |
| Icon Set | Format → Conditional → Icon Set | — |
| Custom Formula | Format → Conditional → Formula | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tô màu theo giá trị**

```
1. Chọn cột "Điểm đánh giá" (C2:C50)
2. Format → Conditional Formatting
3. Condition 1: Value < 50 → Background: Red
4. Add Condition: Value >= 50 AND Value < 80 → Background: Yellow
5. Add Condition: Value >= 80 → Background: Green
6. OK
```

**Bước 2: Tô màu theo deadline**

```
1. Chọn cột "Hạn chót" (D2:D50)
2. Format → Conditional → Custom Formula
3. Formula: =D2<TODAY()
4. Background: Red → Quá hạn!
5. Add: =AND(D2>=TODAY(), D2-TODAY()<=7)
6. Background: Yellow → Còn 7 ngày!
7. Add: =D2-TODAY()>7
8. Background: Green → Còn an toàn
```

**Bước 3: Data Bar**

```
1. Chọn cột "Doanh thu"
2. Format → Conditional → Data Bar
3. Color: Blue
4. OK → Ô có số lớn → thanh bar dài hơn
```

**Bước 4: Icon Set**

```
1. Chọn cột "Đánh giá"
2. Format → Conditional → Icon Set
3. Chọn: 3 Arrows (Colored)
4. OK → Icon ↑ ↓ hiển thị theo giá trị
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         CONDITIONAL FORMATTING CHEAT SHEET                  │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┬───────────────────────────────────────┐  │
│  │ Type         │ Sử dụng cho                           │  │
│  ├──────────────┼───────────────────────────────────────┤  │
│  │ Color Scale  │ Nhiệt đồ, bảng số liệu              │  │
│  │ Data Bar     │ So sánh nhanh giá trị                │  │
│  │ Icon Set     │ Đánh giá, xếp hạng                   │  │
│  │ Custom       │ Condition phức tạp (AND, OR, IF)     │  │
│  └──────────────┴───────────────────────────────────────┘  │
│                                                             │
│  DEADLINE COLOR:                                            │
│  🔴 Quá hạn:     =A1<TODAY()                             │
│  🟡 Còn 7 ngày:  =AND(A1>=TODAY(), A1-TODAY()<=7)       │
│  🟢 Còn an toàn: =A1-TODAY()>7                           │
│                                                             │
│  ✅ Dùng Custom Formula cho condition phức tạp             │
│  ✅ Tô màu TRƯỚC khi có dữ liệu — tự động cập nhật      │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Conditional Formatting hoạt động **tự động** — khi dữ liệu thay đổi, màu sắc tự cập nhật. Không cần check thủ công!

### 📋 CheatSheet Phím tắt Bài 2.5

| Phím tắt | Hành động |
|---|---|
| `Format → Conditional` | Mở Conditional Formatting |
| `TODAY()` | Ngày hiện tại trong formula |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn quản lý 30 deadline, check tay mất 30 phút? Hôm nay mình sẽ hướng dẫn **Conditional Formatting** — tô màu tự động: đỏ quá hạn, vàng sắp hết hạn, xanh an toàn!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Conditional → 3 colors | "Tô màu theo giá trị" |
| 0:50 | Custom: =A1<TODAY() | "Tô đỏ nếu quá hạn" |
| 1:10 | Custom: =AND(...) | "Tô vàng nếu còn 7 ngày" |
| 1:30 | Data Bar | "Thanh bar trực quan" |
| 1:50 | Icon Set | "Biểu tượng đánh giá" |

### 👋 Outro

> "Kết thúc Giai đoạn 2.1! Bài tiếp theo, mình sẽ bắt đầu **Giai đoạn 2.2: Các hàm xử lý chuỗi**. Like & Subscribe!"

---
*Bài 2.5: Conditional Formatting — ROADMAP OpenOffice*
