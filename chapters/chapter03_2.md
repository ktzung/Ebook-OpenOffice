# BÀI 10: Công Thức & Hàm Trong Calc

---

## 1. STORYTELLING: "Tính Tiền Lương 500 Nhân Viên, Hàm IF Không Chịu Hoạt Động"

Em Quỳnh — nhân viên HR tại công ty sản xuất — kể: "Sếp giao em tính lương 500 nhân viên. Điều kiện: lương cơ bản × hệ số chức vụ + phụ cấp. Nếu nhân viên mới (dưới 1 năm) thì không có phụ cấp. Em viết hàm IF trong Calc:

`=IF(B2<1, "Mới", "Cũ")`

Kết quả? Cột hiển thị toàn "Mới" dù nhiều người đã làm 5 năm. Em check lại dữ liệu — cột B chứa số năm nhưng format là TEXT, không phải NUMBER. Calc so sánh text với number → kết quả sai!"

Quỳnh đã gặp lỗi phổ biến nhất: **dữ liệu sai định dạng**. Khi cột B chứa text "5" thay vì number 5, hàm IF không so sánh đúng.

Mình chỉ cho Quỳnh cách: (1) Chuyển format sang Number, (2) Dùng VALUE() để chuyển text thành number, (3) Viết hàm IF đúng cách.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Công Thức & Hàm Trong Calc |
| Đối tượng | Nhân viên văn phòng, Kế toán |
| Độ khó | ⭐⭐⭐ (Trung bình) |
| Thời gian học | 90 phút |
| Tiên quyết | Bài 9 |
| Từ khóa | SUM, AVERAGE, COUNT, MAX, MIN, IF, VLOOKUP, HLOOKUP, COUNTIF, SUMIF, Nested IF |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **SUM/AVERAGE/COUNT/MAX/MIN** = Hàm thống kê cơ bản
2. **IF** = Hàm điều kiện: `=IF(condition, value_if_true, value_if_false)`
3. **VLOOKUP** = Tìm kiếm theo cột: `=VLOOKUP(lookup_value, range, col_index, [match])`
4. **COUNTIF/SUMIF** = Đếm/Tính tổng theo điều kiện
5. **Nested IF** = IF lồng nhau cho nhiều điều kiện

### ASCII Art: Hàm Phổ Biến

```
┌─────────────────────────────────────────────────────────────────┐
│              CALC COMMON FUNCTIONS                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  THỐNG KÊ CƠ BẢN:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  =SUM(A1:A10)       → Tổng                             │   │
│  │  =AVERAGE(A1:A10)   → Trung bình                       │   │
│  │  =COUNT(A1:A10)     → Đếm ô có số                     │   │
│  │  =MAX(A1:A10)       → Giá trị lớn nhất                │   │
│  │  =MIN(A1:A10)       → Giá trị nhỏ nhất                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ĐIỀU KIỆN:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  =IF(A1>10, "Lớn", "Nhỏ")                             │   │
│  │  → Nếu A1 > 10 thì "Lớn", ngược lại "Nhỏ"            │   │
│  │                                                         │   │
│  │  =IF(AND(A1>0, A1<100), "Hợp lệ", "Sai")             │   │
│  │  → AND: cả hai điều kiện phải đúng                    │   │
│  │                                                         │   │
│  │  =IF(OR(A1>50, B1>50), "Đạt", "Chưa đạt")            │   │
│  │  → OR: ít nhất một điều kiện đúng                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TÌM KIẾM:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  =VLOOKUP("Nguyễn A", A1:C10, 2, FALSE)              │   │
│  │  → Tìm "Nguyễn A" trong cột A                        │   │
│  │  → Trả về giá trị cột B (index 2)                    │   │
│  │  → FALSE = exact match                                │   │
│  │                                                         │   │
│  │  =HLOOKUP("Tháng 1", A1:Z2, 3, FALSE)                │   │
│  │  → Tìm theo hàng thay vì cột                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  THEO ĐIỀU KIỆN:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  =COUNTIF(A1:A10, ">50")     → Đếm ô > 50            │   │
│  │  =SUMIF(A1:A10, ">50", B1:B10) → Tổng ô > 50        │   │
│  │  =AVERAGEIF(A1:A10, ">50")   → Trung bình ô > 50     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Hàm Thống Kê Cơ Bản

**Tạo dữ liệu điểm thi:**
```
       │    A         │    B         │    C         │    D
  ─────┼──────────────┼──────────────┼──────────────┼──────────────
   1   │  Họ Tên      │  Toán        │  Lý          │  Hóa
   2   │  Nguyễn A    │  8.5         │  7.0         │  9.0
   3   │  Trần B      │  6.0         │  8.5         │  7.5
   4   │  Lê C        │  9.0         │  9.0         │  8.0
   5   │  Phạm D      │  7.5         │  6.0         │  6.5
   6   │  Hoàng E     │  8.0         │  7.5         │  8.5
```

**Viết hàm:**
```
1. Tổng Toán:      =SUM(B2:B6)         → 39.0
2. Trung bình Lý:  =AVERAGE(C2:C6)     → 7.6
3. Đếm số học sinh: =COUNT(B2:B6)      → 5
4. Điểm cao nhất:  =MAX(B2:D6)         → 9.0
5. Điểm thấp nhất: =MIN(B2:D6)         → 6.0
```

### Bài tập 2: Hàm IF

**Xếp loại học lực:**
```
       │    E
  ─────┼──────────────
   1   │  Xếp Loại
   2   │  =IF(B2>=8.0, "Giỏi", IF(B2>=6.5, "Khá", IF(B2>=5.0, "ĐTB", "Yếu")))
```

**Giải thích Nested IF:**
```
=IF(B2>=8.0, "Giỏi",                           ← Nếu Toán >= 8.0 → "Giỏi"
    IF(B2>=6.5, "Khá",                          ← Nếu Toán >= 6.5 → "Khá"
        IF(B2>=5.0, "ĐTB",                      ← Nếu Toán >= 5.0 → "ĐTB"
            "Yếu")))                            ← Ngược lại → "Yếu"
```

### Bài tập 3: Hàm VLOOKUP

**Tạo bảng tra cứu lương:**
```
Bảng lương:
       │    F         │    G
  ─────┼──────────────┼──────────────
   1   │  Chức Vụ     │  Hệ Số
   2   │  Nhân Viên   │  1.0
   3   │  Tổ Trưởng   │  1.3
   4   │  Phó Trưởng  │  1.5
   5   │  Trưởng Phòng│  1.8

Tra cứu:
=VLOOKUP("Tổ Trưởng", F2:G5, 2, FALSE) → 1.3
```

**Giải thích:**
```
=VLOOKUP(
  "Tổ Trưởng",    ← Giá trị cần tìm
  F2:G5,          ← Phạm vi tìm kiếm
  2,              ← Trả về giá trị cột thứ 2
  FALSE           ← Exact match (không approximate)
)
```

### Bài tập 4: COUNTIF & SUMIF

```
1. COUNTIF(B2:B6, ">=8.0") → Đếm số học sinh Toán >= 8.0
2. SUMIF(B2:B6, ">=8.0", B2:B6) → Tổng điểm Toán >= 8.0
3. COUNTIF(B2:B6, "Giỏi") → Đếm số học sinh xếp "Giỏi"
```

### Bài tập 5: Các Hàm Khác

```
1. =ROUND(3.14159, 2)           → 3.14
2. =ABS(-100)                   → 100
3. =CONCATENATE("A", " ", "B")  → "A B" (hoặc "A" & " " & "B")
4. =LEFT("Hello", 3)            → "Hel"
5. =RIGHT("Hello", 2)           → "lo"
6. =LEN("Hello")                → 5
7. =UPPER("hello")              → "HELLO"
8. =LOWER("HELLO")              → "hello"
9. =NOW()                       → Ngày giờ hiện tại
10. =TODAY()                    → Ngày hiện tại
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Hàm IF Mastery

```
┌─────────────────────────────────────────────────────────────┐
│              HÀM IF MASTERY                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  IF CƠ BẢN:                                                │
│  =IF(condition, true_value, false_value)                   │
│                                                             │
│  IF LỒNG NHAU (Nested):                                     │
│  =IF(cond1, val1, IF(cond2, val2, IF(cond3, val3, val4)))│
│                                                             │
│  IF + AND:                                                  │
│  =IF(AND(cond1, cond2), true_val, false_val)              │
│  → Cả hai điều kiện phải đúng                             │
│                                                             │
│  IF + OR:                                                   │
│  =IF(OR(cond1, cond2), true_val, false_val)               │
│  → Ít nhất một điều kiện đúng                             │
│                                                             │
│  VÍ DỤ THỰC TẾ:                                            │
│  =IF(AND(A1>=5, B1>=5, C1>=5), "Đạt", "Chưa đạt")       │
│  → Toán >= 5 VÀ Lý >= 5 VÀ Hóa >= 5 → "Đạt"             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### VLOOKUP Cheat Sheet

```
┌─────────────────────────────────────────────────────────────┐
│              VLOOKUP CHEAT SHEET                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CẤU TRÚC:                                                  │
│  =VLOOKUP(lookup_value, table_array, col_index, [match])  │
│                                                             │
│  THAM SỐ:                                                   │
│  lookup_value: Giá trị cần tìm                             │
│  table_array: Phạm vi bảng (phải sắp xếp nếu approximate)│
│  col_index: Số cột trả về (bắt đầu từ 1)                  │
│  match: FALSE = Exact, TRUE = Approximate (mặc định)      │
│                                                             │
│  LỖI PHỔ BIẾN:                                              │
│  #N/A → Không tìm thấy giá trị                            │
│  → Kiểm tra lại lookup_value                               │
│  → Đảm bảo cột lookup là cột đầu tiên                    │
│                                                             │
│  VÍ DỤ:                                                     │
│  =VLOOKUP(E2, $A$2:$C$100, 3, FALSE)                     │
│  → Tìm E2 trong cột A, trả về giá trị cột C              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn cần tính lương 500 nhân viên, viết hàm IF nhưng kết quả toàn sai? Hoặc dùng VLOOKUP nhưng gặp lỗi #N/A? Hôm nay mình sẽ hướng dẫn bạn các hàm phổ biến nhất trong Calc — từ SUM cơ bản đến VLOOKUP nâng cao."

### Concept (3 phút)
- Thống kê: SUM, AVERAGE, COUNT, MAX, MIN
- Điều kiện: IF, Nested IF, AND, OR
- Tìm kiếm: VLOOKUP, HLOOKUP
- Theo điều kiện: COUNTIF, SUMIF, AVERAGEIF
- String: CONCATENATE, LEFT, RIGHT, LEN
- Date: NOW(), TODAY()

### Live Demo (5 phút)
1. Tạo bảng điểm thi 5 học sinh
2. SUM, AVERAGE, COUNT, MAX, MIN
3. Xếp loại với Nested IF
4. Bảng tra cứu lương với VLOOKUP
5. COUNTIF, SUMIF
6. CONCATENATE, LEFT, RIGHT

### Pro-Tip (30 giây)
"Mẹo: Khi dùng VLOOKUP, luôn dùng absolute reference cho table_array: `$A$2:$C$100` thay vì `A2:C100`. Nếu không, khi copy công thức sang ô khác, bảng reference sẽ bị trượt và kết quả sai!"

### Outro (30 giây)
"Vậy là bạn đã掌握 các hàm phổ biến nhất trong Calc. Bài tiếp theo, mình sẽ hướng dẫn Biểu đồ và Pivot Table — cách trực quan hóa dữ liệu. Like & Subscribe!"

---
*Bài 10: Công Thức & Hàm Trong Calc — Giáo Trình OpenOffice Toàn Diện*
