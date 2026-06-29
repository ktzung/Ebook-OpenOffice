# Bài 2.10: Tư duy Logic với hàm IF cơ bản và IF lồng nhau

---

## PHẦN A: STORYTELLING

### "Xếp loại nhân viên: 'Nếu điểm >= 8 thì Giỏi, nếu >= 6 thì Khá...' — viết 500 dòng tay!"

Em Hùng — nhân viên HR — có bảng đánh giá 500 nhân viên. Sếp yêu cầu: "Thêm cột 'Xếp loại': >=8 Giỏi, >=6 Khá, >=5 Trung bình, <5 Yếu." Hùng ngồi tính từng dòng... 2 tiếng!

Giải pháp: Dùng **IF()** — hàm logic tự động phân loại.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Xếp loại 500 nhân viên — gõ tay 2 tiếng |
| **Prerequisites** | Bài 2.1-2.9 |
| **Outcomes** | Thành thạo IF cơ bản, IF lồng nhau (Nested IF) |

### IF Function — Cơ chế

```
┌─────────────────────────────────────────────────────────────┐
│           HÀM IF — CƠ CHẾ                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CÚ PHÁP: =IF(condition, value_if_true, value_if_false)   │
│                                                             │
│  VÍ DỤ:                                                     │
│  A1: 8.5                                                   │
│  =IF(A1>=8, "Giỏi", "Khá")                               │
│  → 8.5 >= 8 = TRUE → "Giỏi"                               │
│                                                             │
│  IF LỒNG NHAU (Nested IF):                                 │
│  =IF(A1>=8, "Giỏi",                                       │
│    IF(A1>=6, "Khá",                                       │
│      IF(A1>=5, "Trung bình", "Yếu")))                    │
│                                                             │
│  LOGIC FLOW:                                                │
│  A1=8.5 → >=8? YES → "Giỏi"                               │
│  A1=7.0 → >=8? NO → >=6? YES → "Khá"                     │
│  A1=5.5 → >=8? NO → >=6? NO → >=5? YES → "Trung bình"   │
│  A1=4.0 → >=8? NO → >=6? NO → >=5? NO → "Yếu"          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Ví dụ |
|---|---|---|
| IF | =IF(cond, true, false) | =IF(A1>=8,"Giỏi","Khá") |
| Nested IF | =IF(c1,t1,IF(c2,t2,t3)) | Phân loại điểm |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: IF cơ bản**

```
1. A1: 8.5 (Điểm)
2. B1: =IF(A1>=8, "Đạt", "Chưa đạt")
3. Kết quả: "Đạt"
```

**Bước 2: Nested IF — Xếp loại**

```
1. C1: =IF(A1>=8, "Giỏi", IF(A1>=6, "Khá", IF(A1>=5, "Trung bình", "Yếu")))
2. A1=8.5 → "Giỏi"
3. A1=7.0 → "Khá"
4. A1=5.5 → "Trung bình"
5. A1=4.0 → "Yếu"
```

**Bước 3: IF + Text**

```
1. A1: "Nam"
2. B1: =IF(A1="Nam", "Anh", "Chị")
3. Kết quả: "Anh"
```

**Bước 4: IF + Số 0**

```
1. A1: 0
2. B1: =IF(A1=0, "Chưa có dữ liệu", A1)
3. Kết quả: "Chưa có dữ liệu"
```

**Bước 5: Ứng dụng — Tính thưởng KPI**

```
1. A1: 95 (Điểm KPI)
2. B1: =IF(A1>=90, "Thưởng 2 tháng", IF(A1>=70, "Thưởng 1 tháng", "Không thưởng"))
3. Kết quả: "Thưởng 2 tháng"
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         HÀM IF CHEAT SHEET                                  │
├─────────────────────────────────────────────────────────────┤
│  =IF(condition, value_true, value_false)                   │
│                                                             │
│  NESTED IF:                                                 │
│  =IF(c1,t1, IF(c2,t2, IF(c3,t3, t4)))                    │
│                                                             │
│  SO SÁNH:                                                   │
│  =  (bằng)    <> (khác)                                   │
│  >  (lớn hơn) <  (nhỏ hơn)                               │
│  >= (lớn hơn hoặc bằng) <= (nhỏ hơn hoặc bằng)           │
│                                                             │
│  ✅ Tối đa 7 IF lồng nhau (giới hạn Calc)                │
│  ✅ Dùng AND/OR cho condition phức tạp                     │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Nếu cần >3 IF lồng nhau, hãy nghĩ đến **VLOOKUP** hoặc **CHOOSE** — ngắn gọn hơn nhiều!

### 📋 CheatSheet Phím tắt Bài 2.10

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `IF` | =IF(cond,true,false) | Điều kiện đơn giản |
| `AND` | =AND(c1,c2) | Tất cả đúng |
| `OR` | =OR(c1,c2) | Ít nhất 1 đúng |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Xếp loại 500 nhân viên — gõ tay 2 tiếng? Đủ rồi! Hôm nay mình sẽ hướng dẫn **Hàm IF** — IF cơ bản và IF lồng nhau — phân loại tự động!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =IF(A1>=8,"Đạt","Chưa đạt") | "IF cơ bản" |
| 0:50 | Nested IF: 4 cấp | "IF lồng nhau — phân loại điểm" |
| 1:10 | =IF(A1="Nam","Anh","Chị") | "IF với text" |
| 1:30 | =IF(A1=0,"Chưa có",A1) | "IF với số 0" |
| 1:50 | Ứng dụng KPI | "Tính thưởng KPI" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Kết hợp IF + AND, OR** — xử lý điều kiện phức tạp. Like & Subscribe!"

---
*Bài 2.10: Hàm IF cơ bản — ROADMAP OpenOffice*
