# Bài 2.16: Xử lý lỗi công thức #N/A, #VALUE! bằng ISNA và ISERROR

---

## PHẦN A: STORYTELLING

### "Bảng tính 1000 dòng, '#N/A'出现 200 lần — sếp không chịu được!"

Em Hùng — nhân viên finance — dùng VLOOKUP tra cứu 1000 dòng. Có 200 dòng trả về "#N/A" (không tìm thấy). Sếp mở bảng tính, thấy đầy #N/A, nói: "Em ơi, bảng tính này nhìn乱 lắm! Phải xử lý lỗi đi!"

Giải pháp: Dùng **IFERROR()** hoặc **ISNA()** để thay thế #N/A bằng "Không tìm thấy" hoặc giá trị mặc định.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | 200 dòng #N/A trong bảng tính |
| **Prerequisites** | Bài 2.14, 2.15 |
| **Outcomes** | Xử lý lỗi #N/A, #VALUE!, #REF!, #DIV/0! bằng IFERROR, ISNA, ISERROR |

### Các loại lỗi phổ biến

```
┌─────────────────────────────────────────────────────────────┐
│           CÁC LOẠI LỖI PHỔ BIẾN                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  #N/A:         Không tìm thấy giá trị                     │
│  → VLOOKUP không tìm thấy lookup_value                    │
│                                                             │
│  #VALUE!:      Sai kiểu dữ liệu                           │
│  → SUM("abc") hoặc ="abc"+1                               │
│                                                             │
│  #REF!:        Tham chiếu ô không hợp lệ                  │
│  → Xóa cột/hàng mà công thức đang tham chiếu             │
│                                                             │
│  #DIV/0!:      Chia cho 0                                  │
│  → =10/0 hoặc =A1/B1 (với B1=0)                          │
│                                                             │
│  #NAME?:       Không nhận diện hàm                         │
│  → Gõ sai tên hàm: =SUMM(A1:A10)                         │
│                                                             │
│  #NULL!:       Tham chiếu giao điểm không hợp lệ          │
│  → =SUM(A1:A10 B1:B10) (thiếu dấu :)                     │
│                                                             │
│  CÁCH XỬ LÝ:                                                │
│  → IFERROR(formula, value_if_error)                        │
│  → ISERROR(formula) → TRUE nếu có lỗi                     │
│  → ISNA(formula) → TRUE nếu là #N/A                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| IFERROR | =IFERROR(formula, value) | Thay lỗi bằng giá trị |
| ISERROR | =ISERROR(formula) | TRUE nếu có lỗi |
| ISNA | =ISNA(formula) | TRUE nếu là #N/A |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: IFERROR — Xử lý lỗi đơn giản**

```
1. A1: =VLOOKUP("NV99", Sheet2!A:B, 2, FALSE) → #N/A
2. B1: =IFERROR(A1, "Không tìm thấy")
3. Kết quả: "Không tìm thấy"
```

**Bước 2: IFERROR + VLOOKUP**

```
1. =IFERROR(VLOOKUP(A2, Sheet2!A:B, 2, FALSE), "Không có dữ liệu")
2. Nếu VLOOKUP lỗi → "Không có dữ liệu"
3. Nếu VLOOKUP đúng → Kết quả VLOOKUP
```

**Bước 3: ISERROR + IF**

```
1. =IF(ISERROR(A1), "Lỗi", A1*2)
2. Nếu A1 lỗi → "Lỗi"
3. Nếu A1 đúng → A1*2
```

**Bước 4: ISNA — Chỉ bắt lỗi #N/A**

```
1. =IF(ISNA(A1), "Không tìm thấy", A1)
2. Chỉ bắt lỗi #N/A, các lỗi khác vẫn hiển thị
```

**Bước 5: Xử lý #DIV/0!**

```
1. A1: 10, B1: 0
2. =IFERROR(A1/B1, 0)
3. Kết quả: 0 (thay vì #DIV/0!)
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         XỬ LÝ LỖI CHEAT SHEET                              │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┬───────────────────────────────────────────┐  │
│  │ Lỗi     │ Nguyên nhân                               │  │
│  ├──────────┼───────────────────────────────────────────┤  │
│  │ #N/A     │ Không tìm thấy (VLOOKUP)                 │  │
│  │ #VALUE!  │ Sai kiểu dữ liệu                         │  │
│  │ #REF!    │ Tham chiếu ô không hợp lệ                │  │
│  │ #DIV/0!  │ Chia cho 0                               │  │
│  │ #NAME?   │ Sai tên hàm                              │  │
│  │ #NULL!   │ Tham chiếu giao điểm sai                 │  │
│  └──────────┴───────────────────────────────────────────┘  │
│                                                             │
│  CÁCH XỬ LÝ:                                                │
│  → IFERROR(formula, "Giá trị khi lỗi")                   │
│  → =IFERROR(VLOOKUP(...), "Không tìm thấy")              │
│  → =IF(ISERROR(A1), "Lỗi", A1*2)                         │
│                                                             │
│  ✅ LUÔN dùng IFERROR cho VLOOKUP                         │
│  ✅ Dùng ISNA khi chỉ muốn bắt #N/A                       │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** **IFERROR** là hàm ngắn gọn nhất để xử lý lỗi. Chỉ cần bọc công thức gốc trong IFERROR: `=IFERROR(cong_thuc_goc, "giá trị khi lỗi")`

### 📋 CheatSheet Phím tắt Bài 2.16

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `IFERROR` | =IFERROR(formula, value) | Xử lý mọi lỗi |
| `ISERROR` | =ISERROR(formula) | Kiểm tra lỗi |
| `ISNA` | =ISNA(formula) | Kiểm tra #N/A |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bảng tính 1000 dòng, '#N/A' 200 lần? Sếp không chịu được? Hôm nay mình sẽ hướng dẫn **IFERROR, ISNA, ISERROR** — xử lý lỗi công thức!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | VLOOKUP → #N/A | "VLOOKUP trả về lỗi" |
| 0:50 | =IFERROR(VLOOKUP(...),"Không tìm thấy") | "IFERROR xử lý lỗi" |
| 1:10 | =IF(ISERROR(A1),"Lỗi",A1*2) | "ISERROR + IF" |
| 1:30 | =IF(ISNA(A1),"Không có",A1) | "ISNA chỉ bắt #N/A" |
| 1:50 | #DIV/0! → IFERROR | "Xử lý chia cho 0" |

### 👋 Outro

> "Kết thúc Giai đoạn 2.4! Bài tiếp theo, mình sẽ bắt đầu **Giai đoạn 2.5: Sort, Filter, Pivot Table, Charts**. Like & Subscribe!"

---
*Bài 2.16: Xử lý lỗi công thức — ROADMAP OpenOffice*
