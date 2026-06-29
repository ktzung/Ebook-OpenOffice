# Bài 2.14: Làm chủ VLOOKUP & HLOOKUP — Tra cứu dữ liệu chéo bảng

---

## PHẦN A: STORYTELLING

### "Tra cứu lương 500 nhân viên — mở 2 sheet, Ctrl+F từng người!"

Em Hùng — nhân viên HR — có 2 sheet: Sheet1 = "Danh sách NV" (Mã NV, Tên), Sheet2 = "Bảng lương" (Mã NV, Lương cơ bản). Sếp yêu cầu: "Gộp 2 sheet lại — thêm cột Lương vào Sheet1." Hùng mở 2 sheet, Ctrl+F từng mã NV, copy lương... 500 lần!

Giải pháp: **VLOOKUP()** — tự động tra cứu dữ liệu từ sheet khác.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Tra cứu 500 nhân viên — Ctrl+F 500 lần |
| **Prerequisites** | Bài 2.1-2.13 |
| **Outcomes** | Thành thạo VLOOKUP, HLOOKUP, lỗi phổ biến |

### VLOOKUP vs HLOOKUP

```
┌─────────────────────────────────────────────────────────────┐
│           VLOOKUP vs HLOOKUP                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  VLOOKUP (Vertical): Tra cứu theo CỘT                     │
│  =VLOOKUP(lookup_value, table, col_index, [match])        │
│                                                             │
│  ┌──────┬──────────┬──────────┐                            │
│  │ MãNV │ Tên      │ Lương    │ ← Header                  │
│  ├──────┼──────────┼──────────┤                            │
│  │ NV01 │ Nguyễn A │ 10M      │ ← Lookup trong cột này    │
│  │ NV02 │ Trần B   │ 12M      │    Trả về cột khác       │
│  │ NV03 │ Lê C     │ 15M      │                            │
│  └──────┴──────────┴──────────┘                            │
│                                                             │
│  HLOOKUP (Horizontal): Tra cứu theo HÀNG                   │
│  =HLOOKUP(lookup_value, table, row_index, [match])        │
│                                                             │
│  ┌──────┬──────┬──────┬──────┐                             │
│  │ MãNV │ NV01 │ NV02 │ NV03 │ ← Lookup trong hàng này   │
│  ├──────┼──────┼──────┼──────┤                             │
│  │ Tên  │ A    │ B    │ C    │    Trả về hàng khác       │
│  │ Lương│ 10M  │ 12M  │ 15M  │                            │
│  └──────┴──────┴──────┴──────┘                             │
│                                                             │
│  MATCH TYPE:                                                │
│  → FALSE (0): Exact match (chính xác) → Khuyến nghị      │
│  → TRUE (1): Approximate match (xấp xỉ)                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| VLOOKUP | =VLOOKUP(val,table,col,match) | Tra cứu dọc |
| HLOOKUP | =HLOOKUP(val,table,row,match) | Tra cứu ngang |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: VLOOKUP cơ bản**

```
Sheet1 (Danh sách NV):
A1: MãNV, B1: Tên
A2: NV01, B2: Nguyễn A
A3: NV02, B3: Trần B

Sheet2 (Bảng lương):
A1: MãNV, B1: Lương
A2: NV01, B2: 10000000
A3: NV02, B3: 12000000

Sheet1 C2: =VLOOKUP(A2, Sheet2.$A$2:$B$100, 2, FALSE)
→ Kết quả: 10000000
```

**Bước 2: Giải thích từng tham số**

```
=VLOOKUP(
  A2,                          ← Giá trị cần tìm (NV01)
  Sheet2.$A$2:$B$100,         ← Phạm vi tìm kiếm
  2,                           ← Trả về cột thứ 2 (Lương)
  FALSE                        ← Exact match (chính xác)
)
```

**Bước 3: Copy VLOOKUP cho 500 dòng**

```
1. Copy C2 → Paste xuống C500
2. Kết quả: Tất cả 500 nhân viên có lương!
```

**Bước 4: Lỗi #N/A và cách khắc phục**

```
Lỗi #N/A: Không tìm thấy giá trị
→ Kiểm tra: lookup_value có trong table không?
→ Kiểm tra: Kiểu dữ liệu (text vs number)?
→ Dùng IFERROR: =IFERROR(VLOOKUP(...), "Không tìm thấy")
```

**Bước 5: VLOOKUP với sheet khác**

```
=VLOOKUP(A2, 'Sheet2'.$A$2:$B$100, 2, FALSE)
→ Luôn dùng $ cho table array khi copy
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         VLOOKUP CHEAT SHEET                                 │
├─────────────────────────────────────────────────────────────┤
│  =VLOOKUP(lookup_value, table_array, col_index, [match])  │
│                                                             │
│  THAM SỐ:                                                   │
│  → lookup_value: Giá trị cần tìm                         │
│  → table_array: Phạm vi bảng (col đầu = lookup)         │
│  → col_index: Số cột trả về (bắt đầu từ 1)              │
│  → match: FALSE = Exact, TRUE = Approximate               │
│                                                             │
│  LỖI PHỔ BIẾN:                                              │
│  → #N/A: Không tìm thấy → Check lookup_value             │
│  → #VALUE!: col_index sai → Check số cột                 │
│  → Kết quả sai: Check match type (TRUE vs FALSE)         │
│                                                             │
│  ✅ LUÔN dùng FALSE (exact match)                         │
│  ✅ LUÔN dùng $ cho table_array khi copy                 │
│  ✅ Dùng IFERROR để xử lý lỗi                            │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Khi dùng VLOOKUP, LUÔN dùng **FALSE** (exact match). TRUE (approximate match) sẽ cho kết quả sai nếu dữ liệu không được sắp xếp!

### 📋 CheatSheet Phím tắt Bài 2.14

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `VLOOKUP` | =VLOOKUP(val,table,col,FALSE) | Tra cứu dọc |
| `HLOOKUP` | =HLOOKUP(val,table,row,FALSE) | Tra cứu ngang |
| `IFERROR` | =IFERROR(formula,"Lỗi") | Xử lý lỗi |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Tra cứu lương 500 nhân viên — Ctrl+F 500 lần? Đủ rồi! Hôm nay mình sẽ hướng dẫn **VLOOKUP** — tra cứu dữ liệu tự động!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =VLOOKUP(A2,Sheet2!A:B,2,FALSE) | "VLOOKUP cơ bản" |
| 0:50 | Giải thích 4 tham số | "Lookup, Table, Column, Match" |
| 1:10 | Copy → 500 dòng | "Áp dụng cho 500 NV" |
| 1:30 | Lỗi #N/A → IFERROR | "Xử lý lỗi" |
| 1:50 | VLOOKUP sheet khác | "Tra cứu cross-sheet" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **INDEX & MATCH** — vượt qua giới hạn của VLOOKUP. Like & Subscribe!"

---
*Bài 2.14: VLOOKUP & HLOOKUP — ROADMAP OpenOffice*
