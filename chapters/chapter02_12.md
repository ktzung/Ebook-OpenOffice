# Bài 2.12: Hàm đếm COUNT, COUNTA, COUNTBLANK & COUNTIF, COUNTIFS

---

## PHẦN A: STORYTELLING

### "Đếm có bao nhiêu đơn hàng 'Đã giao' ở Hà Nội — đếm tay 30 phút!"

Em Phong — nhân viên sales — có bảng 1000 đơn hàng. Sếp hỏi: "Có bao nhiêu đơn 'Đã giao' ở khu vực 'Hà Nội'?" Phong ngồi sort, filter, đếm tay... 30 phút!

Giải pháp: Dùng **COUNTIFS()** — đếm theo NHIỀU điều kiện.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Đếm theo điều kiện — đếm tay 30 phút |
| **Prerequisites** | Bài 2.10, 2.11 |
| **Outcomes** | Thành thạo COUNT, COUNTA, COUNTBLANK, COUNTIF, COUNTIFS |

### 5 hàm đếm

```
┌─────────────────────────────────────────────────────────────┐
│           5 HÀM ĐẾM                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  COUNT(range): Đếm ô CÓ SỐ                               │
│  → =COUNT(A1:A10) = 7 (7 ô có số)                        │
│                                                             │
│  COUNTA(range): Đếm ô KHÔNG TRỐNG                        │
│  → =COUNTA(A1:A10) = 9 (9 ô có dữ liệu)                 │
│                                                             │
│  COUNTBLANK(range): Đếm ô TRỐNG                           │
│  → =COUNTBLANK(A1:A10) = 1 (1 ô trống)                   │
│                                                             │
│  COUNTIF(range, criteria): Đếm theo 1 điều kiện           │
│  → =COUNTIF(B1:B100, "Hà Nội") = 150                     │
│                                                             │
│  COUNTIFS(range1,c1,range2,c2): Đếm theo NHIỀU điều kiện │
│  → =COUNTIFS(B1:B100,"HN", C1:C100,"Đã giao") = 80      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Kết quả |
|---|---|---|
| COUNT | =COUNT(A1:A10) | Đếm ô có số |
| COUNTA | =COUNTA(A1:A10) | Đếm ô không trống |
| COUNTBLANK | =COUNTBLANK(A1:A10) | Đếm ô trống |
| COUNTIF | =COUNTIF(range,crit) | Đếm theo 1 điều kiện |
| COUNTIFS | =COUNTIFS(r1,c1,r2,c2) | Đếm theo nhiều điều kiện |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: COUNT — Đếm ô có số**

```
1. A1:A10: 10, "", 20, "abc", 30, "", 40, "", 50, ""
2. =COUNT(A1:A10) = 5 (5 ô có số)
```

**Bước 2: COUNTA — Đếm ô không trống**

```
1. =COUNTA(A1:A10) = 7 (5 số + 2 text)
```

**Bước 3: COUNTBLANK — Đếm ô trống**

```
1. =COUNTBLANK(A1:A10) = 3
```

**Bước 4: COUNTIF — Đếm theo 1 điều kiện**

```
1. B1:B100: Khu vực
2. =COUNTIF(B1:B100, "Hà Nội") = 150
```

**Bước 5: COUNTIFS — Đếm theo nhiều điều kiện**

```
1. =COUNTIFS(B1:B100,"Hà Nội", C1:C100,"Đã giao") = 80
2. =COUNTIFS(B1:B100,"Hà Nội", C1:C100,"Đã giao", D1:D100,">1000000") = 20
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         HÀM ĐẾM CHEAT SHEET                                │
├─────────────────────────────────────────────────────────────┤
│  COUNT(range)        → Đếm ô có số                        │
│  COUNTA(range)       → Đếm ô không trống                  │
│  COUNTBLANK(range)   → Đếm ô trống                        │
│  COUNTIF(range,crit) → Đếm theo 1 điều kiện               │
│  COUNTIFS(r1,c1,r2,c2) → Đếm theo NHIỀU điều kiện       │
│                                                             │
│  ỨNG DỤNG:                                                  │
│  → Đếm đơn hàng theo trạng thái                           │
│  → Đếm nhân viên theo phòng ban                           │
│  → Đếm sản phẩm tồn kho < 10                             │
│                                                             │
│  ✅ COUNTIF/IDS tự động bỏ ô trống khi đếm              │
│  ✅ Dùng "" hoặc "<>" để đếm ô trống/không trống        │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Để đếm ô trống trong COUNTIF: `=COUNTIF(A1:A100,"")`. Để đếm ô KHÔNG trống: `=COUNTIF(A1:A100,"<>")`

### 📋 CheatSheet Phím tắt Bài 2.12

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `COUNT` | =COUNT(range) | Đếm ô có số |
| `COUNTA` | =COUNTA(range) | Đếm ô không trống |
| `COUNTBLANK` | =COUNTBLANK(range) | Đếm ô trống |
| `COUNTIF` | =COUNTIF(range,crit) | Đếm theo 1 điều kiện |
| `COUNTIFS` | =COUNTIFS(r1,c1,r2,c2) | Đếm theo nhiều điều kiện |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Đếm có bao nhiêu đơn 'Đã giao' ở 'Hà Nội' — đếm tay 30 phút? Đủ rồi! Hôm nay mình sẽ hướng dẫn **COUNT, COUNTIF, COUNTIFS** — đếm tự động!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =COUNT(A1:A10) | "Đếm ô có số" |
| 0:50 | =COUNTIF(B:B,"Hà Nội") | "Đếm theo 1 điều kiện" |
| 1:10 | =COUNTIFS(B:B,"HN",C:C,"Đã giao") | "Đếm theo nhiều điều kiện" |
| 1:30 | =COUNTIF(A:A,"<>") | "Đếm ô không trống" |
| 1:50 | Ứng dụng thực tế | "Đếm đơn hàng theo trạng thái" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **SUMIF, SUMIFS** — tính tổng theo điều kiện. Like & Subscribe!"

---
*Bài 2.12: Hàm đếm COUNT/COUNTIF/COUNTIFS — ROADMAP OpenOffice*
