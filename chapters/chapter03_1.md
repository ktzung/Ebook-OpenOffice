# BÀI 9: Calc Cơ Bản — Nhập Liệu & Định Dạng Ô

---

## 1. STORYTELLING: "Thất Nghiệp Vì Gõ Sai Công Thức Excel"

Em Việt — nhân viên kế toán mới vào làm tại công ty xuất nhập khẩu — kể: "Ngày đầu tiên, sếp giao em file Excel (hồi đó em tưởng Calc cũng giống Excel). Em nhập dữ liệu, viết công thức SUM. Kết quả? Em gõ `=SUM(A1:A10` mà quên đóng ngoặc. Calc hiển thị lỗi `#NAME?`. Em hoảng, tưởng mình phá hủy file."

Thực tế, lỗi `#NAME?` không phải do thiếu ngoặc — mà do em gõ sai tên hàm. Trong Calc, hàm SUM viết hoa chữ S, U, M. Nếu em gõ `=sum(...)` (chữ thường), Calc vẫn nhận vì OpenOffice không phân biệt hoa/thường. Nhưng nếu em gõ `=SUMM(...)` (thêm M), thì sẽ lỗi.

Bài này sẽ hướng dẫn bạn cách **nhập liệu và định dạng ô** trong Calc — "Excel miễn phí" mạnh mẽ.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Calc Cơ Bản — Nhập Liệu & Định Dạng Ô |
| Đối tượng | Nhân viên văn phòng, Sinh viên |
| Độ khó | ⭐⭐ (Cơ bản) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 1, 2 |
| Từ khóa | Cell, Row, Column, Formula, Function, Format, Number, Alignment, Border, Fill Color |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Cell** = Ô = Giao điểm của Row (hàng) và Column (cột)
2. **Reference** = A1, B2, C3... (Cột + Hàng)
3. **Formula** = Bắt đầu bằng `=` (VD: `=A1+B1`, `=SUM(A1:A10)`)
4. **Number Format** = Số, Tiền tệ, Ngày tháng, Phần trăm
5. **Cell Format** = Font, Border, Fill Color, Alignment

### ASCII Art: Calc Interface

```
┌─────────────────────────────────────────────────────────────────┐
│                    CALC INTERFACE                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [A1] ──○────────────────────────────────────────────────────   │
│  │     Name Box    │  fx =SUM(A1:A10)   │  ← Formula Bar     │
│  ├────┬────────┬────────┬────────┬────────┬────────┐           │
│  │    │   A    │   B    │   C    │   D    │   E    │           │
│  ├────┼────────┼────────┼────────┼────────┼────────┤           │
│  │ 1  │  100   │  200   │ =A1+B1 │  300   │        │ ← Row 1  │
│  ├────┼────────┼────────┼────────┼────────┼────────┤           │
│  │ 2  │  400   │  500   │ =A2+B2 │  900   │        │ ← Row 2  │
│  ├────┼────────┼────────┼────────┼────────┼────────┤           │
│  │ 3  │  700   │  800   │ =A3+B3 │ 1500   │        │ ← Row 3  │
│  ├────┼────────┼────────┼────────┼────────┼────────┤           │
│  │ 4  │ =SUM  │        │        │        │        │ ← Row 4  │
│  │    │(A1:A3) │        │        │        │        │           │
│  ├────┼────────┼────────┼────────┼────────┼────────┤           │
│  │... │        │        │        │        │        │           │
│  └────┴────────┴────────┴────────┴────────┴────────┘           │
│  │ Sheet1 │ Sheet2 │ Sheet3 │        +                        │ ← Tabs
│                                                                 │
│  A1 = Column A, Row 1                                          │
│  B2 = Column B, Row 2                                          │
│  C1 = =A1+B1 → Kết quả: 300                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Nhập Liệu Cơ Bản

**Tạo bảng doanh thu:**
```
1. Mở Calc
2. Nhập dữ liệu:

       │    A         │    B         │    C         │    D
  ─────┼──────────────┼──────────────┼──────────────┼──────────────
   1   │  Tháng       │  Doanh Thu   │  Chi Phí     │  Lợi Nhuận
   2   │  Tháng 1     │  50000000    │  30000000    │
   3   │  Tháng 2     │  65000000    │  35000000    │
   4   │  Tháng 3     │  80000000    │  40000000    │
   5   │  Tháng 4     │  72000000    │  38000000    │
   6   │  Tháng 5     │  90000000    │  45000000    │
```

**Nhập liệu:**
```
- Click vào ô A1 → Gõ "Tháng" → Enter (chuyển xuống A2)
- Gõ "Doanh Thu" ở B1 → Tab (chuyển sang C1)
- Tiếp tục nhập dữ liệu
- Tab = sang phải, Enter = xuống dưới
```

### Bài tập 2: Viết Công Thức

```
1. Click vào D2
2. Gõ: =B2-C2
3. Enter → Kết quả: 20000000
4. Kéo fill handle (chấm vuông góc dưới phải) từ D2 xuống D6
5. Công thức tự động copy và thay đổi reference!
```

**SUM tổng:**
```
1. Click vào B7
2. Gõ: =SUM(B2:B6)
3. Enter → Kết quả: 357000000
```

### Bài tập 3: Định Dạng Số

**Định dạng Tiền tệ:**
```
1. Chọn B2:D6
2. Format → Cells → Tab "Numbers"
3. Category: Currency
4. Symbol: ₫ (VND) hoặc $ (USD)
5. OK
6. Quan sát: 50000000 → 50,000,000 ₫
```

**Định dạng Phần trăm:**
```
1. Tạo cột mới E: "Tỷ lệ Lợi nhuận"
2. E2: =D2/B2
3. Format → Cells → Tab "Numbers" → Percentage
4. OK → 0.4 → 40%
```

### Bài tập 4: Định Dạng Ô

**Thay đổi Font & Alignment:**
```
1. Chọn A1:D1 (header row)
2. Format → Character: Arial, 12pt, Bold
3. Format → Alignment: Center
4. Format → Cells → Borders: All Borders
5. Format → Cells → Background: Light Blue
```

**Conditional Formatting:**
```
1. Chọn D2:D6
2. Format → Conditional Formatting
3. Condition: "Value" > 30000000
4. Background: Light Green
5. OK
6. Quan sát: Ô có lợi nhuận > 30 triệu hiển thị màu xanh
```

### Bài tập 5: Resize Row & Column

```
1. Click vào header cột A
2. Right-click → Column Width → 20cm
3. (Hoặc) Double-click border giữa A và B → Auto-fit
4. Click vào header row 1
5. Right-click → Row Height → 1.5cm
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Calc Shortcuts

| Shortcut | Hành động | Shortcut | Hành động |
|---|---|---|---|
| `Ctrl+;` | Chèn ngày hiện tại | `Ctrl+Shift+;` | Chèn giờ hiện tại |
| `Ctrl+D` | Copy cell ở trên | `Ctrl+R` | Copy cell ở trái |
| `F2` | Chỉnh sửa cell | `Esc` | Hủy chỉnh sửa |
| `Ctrl+C` | Copy | `Ctrl+V` | Paste |
| `Ctrl+Z` | Undo | `Ctrl+Y` | Redo |
| `Ctrl+1` | Format Cells | `Ctrl+B` | Bold |
| `F4` | Absolute reference ($) | `Ctrl+Shift+Enter` | Array formula |

### Cell Reference Types

```
┌──────────────────┬───────────────────────────────────────┐
│ Loại Reference   │ Ví dụ & Ý Nghĩa                       │
├──────────────────┼───────────────────────────────────────┤
│ Relative         │ A1 → Tự thay đổi khi copy            │
│ Absolute         │ $A$1 → Cố định hàng và cột           │
│ Mixed (Cột)      │ $A1 → Cố định cột A, hàng thay đổi  │
│ Mixed (Hàng)     │ A$1 → Cố định hàng 1, cột thay đổi  │
└──────────────────┴───────────────────────────────────────┘

Ví dụ:
  =A1+B1     → Kéo xuống → =A2+B2, =A3+B3, ...
  =$A$1+B1   → Kéo xuống → =$A$1+B2, =$A$1+B3, ...
  =$A1+B$1   → Kéo xuống → =$A2+B$1, =$A3+B$1, ...
```

### Best Practices

```
✅ NÊN:
  → Dùng $ cho absolute reference khi cần cố định
  → Format số từ đầu (tiền tệ, phần trăm)
  → Dùng fill handle để copy công thức nhanh
  → Đặt tên range thay vì hardcode ô (Insert → Names)
  → Tạo header row với font/border/color khác biệt

❌ KHÔNG nên:
  → Gõ số thủ công thay vì dùng công thức
  → Bỏ qua việc format số (50000000 vs 50,000,000)
  → Dùng absolute reference khi không cần
  → Không đặt tên cho các ô quan trọng
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn mới dùng Calc (Excel miễn phí) và gặp lỗi #NAME? hay #VALUE!? Đừng hoảng! Hôm nay mình sẽ hướng dẫn bạn cách nhập liệu, viết công thức, và định dạng ô trong Calc — từ cơ bản đến chuyên nghiệp."

### Concept (2 phút)
- Cell, Row, Column: Ô, Hàng, Cột
- Reference: A1, B2, C3
- Formula: =A1+B1, =SUM(A1:A10)
- Number Format: Tiền tệ, Phần trăm, Ngày tháng
- Cell Format: Font, Border, Fill Color, Alignment
- Conditional Formatting: Định dạng theo điều kiện

### Live Demo (4 phút)
1. Mở Calc → Tạo bảng doanh thu
2. Viết công thức: =B2-C2 → Kéo fill handle
3. SUM: =SUM(B2:B6)
4. Format: Currency ₫ → Percentage → Conditional Format
5. Resize row/column → Auto-fit
6. Bold header → Background color → Borders

### Pro-Tip (30 giây)
"Mẹo: Nhấn F4 khi đang viết công thức để chuyển đổi giữa relative, absolute, và mixed reference. Ví dụ: Gõ =A1 → F4 → =$A$1 → F4 → =A$1 → F4 → =$A1 → F4 → =A1. Rất tiện lợi!"

### Outro (30 giây)
"Vậy là bạn đã biết cách nhập liệu, viết công thức, và định dạng ô trong Calc. Bài tiếp theo, mình sẽ hướng dẫn các hàm phổ biến nhất: SUM, VLOOKUP, IF, COUNTIF... Like & Subscribe!"

---
*Bài 9: Calc Cơ Bản — Giáo Trình OpenOffice Toàn Diện*
