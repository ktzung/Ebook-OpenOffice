# Bài 2.15: Kết hợp INDEX & MATCH — Vượt qua giới hạn của VLOOKUP

---

## PHẦN A: STORYTELLING

### "VLOOKUP chỉ tra cứu từ trái sang phải — em cần tra từ phải sang trái!"

Em Lan — nhân viên data analysis — cần tra cứu "Tên nhân viên" từ "Mã NV". Nhưng trong bảng tính, cột "Tên" (cột A) nằm TRƯỚC cột "Mã NV" (cột B). VLOOKUP yêu cầu cột lookup phải là cột ĐẦU TIÊN — nên không dùng được!

Giải pháp: **INDEX() + MATCH()** — linh hoạt hơn VLOOKUP, tra cứu được từ mọi hướng.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | VLOOKUP không tra cứu được từ phải sang trái |
| **Prerequisites** | Bài 2.14 |
| **Outcomes** | Thành thạo INDEX+MATCH, so sánh với VLOOKUP |

### INDEX + MATCH = VLOOKUP nâng cao

```
┌─────────────────────────────────────────────────────────────┐
│           INDEX + MATCH                                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  MATCH(lookup_value, lookup_array, [match_type]):           │
│  → Tìm VỊ TRÍ của giá trị trong mảng                     │
│  → =MATCH("NV01", A1:A100, 0) = 5 (vị trí thứ 5)       │
│                                                             │
│  INDEX(array, row_num, [col_num]):                          │
│  → Lấy giá trị TẠI VỊ TRÍ row_num, col_num               │
│  → =INDEX(A1:C100, 5, 2) = Giá trị ở hàng 5, cột 2     │
│                                                             │
│  KẾT HỢP:                                                   │
│  =INDEX(return_range, MATCH(lookup, lookup_range, 0))      │
│                                                             │
│  VÍ DỤ:                                                     │
│  =INDEX(B1:B100, MATCH("NV01", A1:A100, 0))              │
│  → Tìm "NV01" trong A1:A100 → Vị trí 5                   │
│  → Lấy giá trị ở B5 → Kết quả: "Nguyễn Văn A"           │
│                                                             │
│  SO SÁNH VỚI VLOOKUP:                                      │
│  → VLOOKUP: Chỉ tra từ TRÁI sang PHẢI                    │
│  → INDEX+MATCH: Tra từ MỌI HƯỚNG                          │
│  → INDEX+MATCH: Nhanh hơn với bảng lớn                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| MATCH | =MATCH(val,range,0) | Tìm vị trí |
| INDEX | =INDEX(range,row,col) | Lấy giá trị tại vị trí |
| INDEX+MATCH | =INDEX(ret,MATCH(val,lookup,0)) | Tra cứu linh hoạt |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: MATCH — Tìm vị trí**

```
1. A1:A10: "NV01","NV02","NV03"...
2. =MATCH("NV03", A1:A10, 0) = 3
3. Kết quả: "NV03" ở vị trí thứ 3
```

**Bước 2: INDEX — Lấy giá trị tại vị trí**

```
1. B1:B10: "Nguyễn A","Trần B","Lê C"...
2. =INDEX(B1:B10, 3) = "Lê C"
3. Kết quả: Lấy giá trị ở hàng thứ 3
```

**Bước 3: INDEX + MATCH — Tra cứu**

```
1. =INDEX(B1:B100, MATCH("NV03", A1:A100, 0))
2. Kết quả: "Lê C" (tên của NV03)
```

**Bước 4: So sánh VLOOKUP vs INDEX+MATCH**

```
VLOOKUP: =VLOOKUP("NV03", A1:C100, 2, FALSE) → "Lê C"
INDEX+MATCH: =INDEX(B1:B100, MATCH("NV03", A1:A100, 0)) → "Lê C"
→ Cả 2 cho kết quả giống nhau!
```

**Bước 5: INDEX+MATCH 2 chiều (lookup 2 directions)**

```
1. =INDEX(C1:Z100, MATCH("NV03", A1:A100, 0), MATCH("Lương", C1:Z1, 0))
2. Tìm hàng: "NV03" trong A:A
3. Tìm cột: "Lương" trong hàng 1
4. Lấy giao điểm → Kết quả: Lương của NV03
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         INDEX + MATCH CHEAT SHEET                           │
├─────────────────────────────────────────────────────────────┤
│  MATCH(val,range,0) → Tìm vị trí                          │
│  INDEX(range,row,col) → Lấy giá trị tại vị trí           │
│                                                             │
│  INDEX+MATCH = VLOOKUP nâng cao:                           │
│  =INDEX(return, MATCH(lookup, lookup_range, 0))           │
│                                                             │
│  SO SÁNH:                                                   │
│  ┌──────────────┬──────────┬──────────────────────┐       │
│  │              │ VLOOKUP  │ INDEX+MATCH          │       │
│  ├──────────────┼──────────┼──────────────────────┤       │
│  │ Hướng tra    │ Trái→Phải│ Mọi hướng            │       │
│  │ Tốc độ      │ Chậm     │ Nhanh (bảng lớn)    │       │
│  │ Linh hoạt   │ Ít       │ Nhiều                │       │
│  │ Dễ dùng     │ Dễ       │ Trung bình          │       │
│  └──────────────┴──────────┴──────────────────────┘       │
│                                                             │
│  ✅ Dùng INDEX+MATCH khi VLOOKUP không đáp ứng được       │
│  ✅ Dùng MATCH(...,0) cho exact match                      │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** INDEX+MATCH nhanh hơn VLOOKUP với bảng lớn vì MATCH chỉ tìm 1 cột, trong khi VLOOKUP phải scan toàn bộ hàng!

### 📋 CheatSheet Phím tắt Bài 2.15

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `MATCH` | =MATCH(val,range,0) | Tìm vị trí |
| `INDEX` | =INDEX(range,row,col) | Lấy giá trị |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "VLOOKUP chỉ tra từ trái sang phải — bạn cần tra từ phải sang trái? Hôm nay mình sẽ hướng dẫn **INDEX + MATCH** — vượt qua giới hạn của VLOOKUP!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =MATCH("NV03",A:A,0) | "Tìm vị trí" |
| 0:50 | =INDEX(B:B,3) | "Lấy giá trị tại vị trí" |
| 1:10 | =INDEX(B:B,MATCH(...)) | "Kết hợp INDEX+MATCH" |
| 1:30 | So sánh với VLOOKUP | "Cùng kết quả, linh hoạt hơn" |
| 1:50 | INDEX+MATCH 2 chiều | "Lookup 2 directions" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Xử lý lỗi #N/A, #VALUE!** bằng ISNA, ISERROR. Like & Subscribe!"

---
*Bài 2.15: INDEX & MATCH — ROADMAP OpenOffice*
