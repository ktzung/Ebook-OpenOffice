# Bài 2.7: Hàm chuẩn hóa văn bản TRIM, UPPER, LOWER, PROPER, CONCATENATE

---

## PHẦN A: STORYTELLING

### "Dữ liệu họ tên: '  nguyễn văn a  ', 'NGUYỄN VĂN A', 'nguyễn Văn A' — loạn hết!"

Em Phong — nhân viên data entry — nhập 500 tên nhân viên. Có người gõ "  nguyễn văn a  " (có space thừa), có người gõ "NGUYỄN VĂN A" (in hoa hết), có người gõ "nguyễn Văn A" (viết hoa lộn xộn). Pivot Table hiển thị 500 dòng khác nhau cho cùng 1 tên!

Giải pháp: Dùng **TRIM()** xóa space thừa, **PROPER()** chuẩn hóa viết hoa, **CONCATENATE()** ghép tên.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Dữ liệu họ tên loạn, 500 dòng cho 1 tên |
| **Prerequisites** | Bài 2.6 |
| **Outcomes** | Thành thạo TRIM, UPPER, LOWER, PROPER, CONCATENATE |

### 5 hàm chuẩn hóa

```
┌─────────────────────────────────────────────────────────────┐
│           5 HÀM CHUẨN HÓA VĂN BẢN                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TRIM(text): Xóa space thừa                               │
│  → TRIM("  nguyễn  ") = "nguyễn"                         │
│                                                             │
│  UPPER(text): In hoa toàn bộ                              │
│  → UPPER("nguyễn") = "NGUYỄN"                             │
│                                                             │
│  LOWER(text): In thường toàn bộ                           │
│  → LOWER("NGUYỄN") = "nguyễn"                             │
│                                                             │
│  PROPER(text): Viết hoa chữ đầu mỗi từ                    │
│  → PROPER("nguyễn văn a") = "Nguyễn Văn A"               │
│                                                             │
│  CONCATENATE(text1, text2, ...): Ghép chuỗi               │
│  → CONCATENATE("Nguyễn", " ", "Văn A") = "Nguyễn Văn A" │
│  → Hoặc dùng &: ="Nguyễn" & " " & "Văn A"               │
│                                                             │
│  KẾT HỢP:                                                   │
│  =PROPER(TRIM("  nguyễn văn a  "))                        │
│  → "Nguyễn Văn A"                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Kết quả |
|---|---|---|
| TRIM | =TRIM("  a b  ") | "a b" |
| UPPER | =LOWER("Nguyễn") | "NGUYỄN" |
| LOWER | =LOWER("NGUYỄN") | "nguyễn" |
| PROPER | =PROPER("nguyễn văn a") | "Nguyễn Văn A" |
| CONCATENATE | =CONCATENATE("A"," ","B") | "A B" |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: TRIM — Xóa space thừa**

```
1. A1: "  nguyễn  văn  a  "
2. B1: =TRIM(A1)
3. Kết quả: "nguyễn văn a"
```

**Bước 2: PROPER — Chuẩn hóa viết hoa**

```
1. C1: =PROPER(B1)
2. Kết quả: "Nguyễn Văn A"
```

**Bước 3: CONCATENATE — Ghép tên**

```
1. A1: "Nguyễn", B1: "Văn", C1: "A"
2. D1: =CONCATENATE(A1, " ", B1, " ", C1)
3. Kết quả: "Nguyễn Văn A"
4. Hoặc: =A1 & " " & B1 & " " & C1
```

**Bước 4: Kết hợp — Chuẩn hóa toàn bộ**

```
1. E1: =PROPER(TRIM(A1))
2. Kết quả: "Nguyễn Văn A" (dù input có space thừa hay in hoa)
3. Copy E1 → E500 → Chuẩn hóa 500 tên!
```

**Bước 5: Tách họ tên từ FullName**

```
1. A1: "Nguyễn Văn A"
2. Họ: =LEFT(A1, FIND(" ",A1)-1)
3. Tên đệm + tên: =MID(A1, FIND(" ",A1)+1, LEN(A1))
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         HÀM CHUẨN HÓA CHEAT SHEET                          │
├─────────────────────────────────────────────────────────────┤
│  TRIM(text)      → Xóa space thừa                         │
│  UPPER(text)     → In hoa toàn bộ                         │
│  LOWER(text)     → In thường toàn bộ                      │
│  PROPER(text)    → Viết hoa chữ đầu mỗi từ               │
│  CONCATENATE()   → Ghép chuỗi                             │
│  &               → Ghép chuỗi (shortcut)                  │
│                                                             │
│  KẾT HỢP HAY DÙNG:                                         │
│  =PROPER(TRIM(A1))        → Chuẩn hóa tên                 │
│  =UPPER(TRIM(A1))         → In hoa + xóa space           │
│  =A1 & "@" & B1           → Ghép email                    │
│                                                             │
│  ✅ LUÔN dùng TRIM trước khi xử lý text                  │
│  ✅ Dùng PROPER cho họ tên, UPPER cho mã                   │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Dùng **&** thay vì CONCATENATE — ngắn gọn hơn! Ví dụ: `=A1&" "&B1` thay vì `=CONCATENATE(A1," ",B1)`

### 📋 CheatSheet Phím tắt Bài 2.7

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `TRIM` | TRIM(text) | Xóa space thừa |
| `UPPER` | UPPER(text) | In hoa |
| `LOWER` | LOWER(text) | In thường |
| `PROPER` | PROPER(text) | Viết hoa chữ đầu |
| `CONCATENATE` | CONCATENATE(t1,t2) | Ghép chuỗi |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Dữ liệu họ tên: '  nguyễn  ', 'NGUYỄN', 'nguyễn' — 500 dòng loạn hết? Hôm nay mình sẽ hướng dẫn TRIM, UPPER, LOWER, PROPER — chuẩn hóa văn bản tự động!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =TRIM(A1) | "Xóa space thừa" |
| 0:50 | =PROPER(A1) | "Chuẩn hóa viết hoa" |
| 1:10 | =A1&" "&B1 | "Gép tên bằng &" |
| 1:30 | =PROPER(TRIM(A1)) | "Kết hợp: chuẩn hóa hoàn hảo" |
| 1:50 | Copy → 500 dòng | "Áp dụng cho 500 tên" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Hàm Ngày tháng** — TODAY, DAY, MONTH, YEAR, NETWORKDAYS. Like & Subscribe!"

---
*Bài 2.7: Hàm chuẩn hóa văn bản — ROADMAP OpenOffice*
