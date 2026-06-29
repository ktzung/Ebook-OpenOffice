# Bài 2.13: Hàm tổng có điều kiện SUMIF, SUMIFS — Tổng hợp chi phí, doanh thu

---

## PHẦN A: STORYTELLING

### "Tính tổng doanh thu 'Hà Nội' trong tháng 6 — gõ tay 30 phút!"

Em Mai — nhân viên finance — có bảng 1000 giao dịch. Sếp hỏi: "Tổng doanh thu khu vực Hà Nội trong tháng 6 là bao nhiêu?" Mai sort, filter, copy sang sheet mới, SUM... 30 phút!

Giải pháp: **SUMIFS()** — tính tổng theo NHIỀU điều kiện trong 1 công thức.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Tổng doanh thu theo điều kiện — gõ tay 30 phút |
| **Prerequisites** | Bài 2.12 |
| **Outcomes** | Thành thạo SUMIF, SUMIFS, AVERAGEIF |

### SUMIF vs SUMIFS

```
┌─────────────────────────────────────────────────────────────┐
│           SUMIF vs SUMIFS                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SUMIF(range, criteria, sum_range): 1 điều kiện           │
│  → =SUMIF(B1:B100, "Hà Nội", C1:C100)                   │
│  → Tổng C WHERE B = "Hà Nội"                             │
│                                                             │
│  SUMIFS(sum_range, r1,c1, r2,c2,...): NHIỀU điều kiện     │
│  → =SUMIFS(D1:D100, B1:B100,"HN", C1:C100,">=06/2026")  │
│  → Tổng D WHERE B="HN" AND C>=tháng 6                    │
│                                                             │
│  LƯU Ý: SUMIFS() tham số ĐẦU TIÊN là sum_range!         │
│  SUMIF() tham số ĐẦU TIÊN là range!                       │
│                                                             │
│  AVERAGEIF/AVERAGEIFS: Tính trung bình theo điều kiện     │
│  → =AVERAGEIF(B1:B100,"Hà Nội",D1:D100)                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| SUMIF | =SUMIF(range,crit,sum_range) | Tổng 1 điều kiện |
| SUMIFS | =SUMIFS(sum_range,r1,c1,r2,c2) | Tổng N điều kiện |
| AVERAGEIF | =AVERAGEIF(range,crit,avg_range) | TB 1 điều kiện |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: SUMIF — Tổng theo 1 điều kiện**

```
1. B1:B100: Khu vực, C1:C100: Doanh thu
2. =SUMIF(B1:B100, "Hà Nội", C1:C100)
3. Kết quả: Tổng doanh thu Hà Nội
```

**Bước 2: SUMIFS — Tổng theo nhiều điều kiện**

```
1. =SUMIFS(D1:D100, B1:B100,"Hà Nội", C1:C100,"Đã giao")
2. Kết quả: Tổng doanh thu Hà Nội ĐÃ GIAO
```

**Bước 3: SUMIFS với ngày**

```
1. =SUMIFS(D1:D100, B1:B100,"Hà Nội", E1:E100,">="&DATE(2026,6,1), E1:E100,"<="&DATE(2026,6,30))
2. Kết quả: Tổng doanh thu Hà Nội trong tháng 6/2026
```

**Bước 4: AVERAGEIF — Trung bình theo điều kiện**

```
1. =AVERAGEIF(B1:B100,"Hà Nội",D1:D100)
2. Kết quả: Doanh thu trung bình Hà Nội
```

**Bước 5: Tổng hợp báo cáo**

```
1. Tạo bảng tóm tắt:
   Hà Nội:    =SUMIF(B:B,"Hà Nội",D:D)
   TP.HCM:     =SUMIF(B:B,"TP.HCM",D:D)
   Đà Nẵng:    =SUMIF(B:B,"Đà Nẵng",D:D)
   Tổng cộng:  =SUM(D:D)
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         SUMIF vs SUMIFS CHEAT SHEET                         │
├─────────────────────────────────────────────────────────────┤
│  SUMIF(range,crit,sum_range) → 1 điều kiện                │
│  SUMIFS(sum_range,r1,c1,r2,c2) → NHIỀU điều kiện          │
│                                                             │
│  LƯU Ý QUAN TRỌNG:                                         │
│  → SUMIF: range ĐẦU, sum_range SAU                       │
│  → SUMIFS: sum_range ĐẦU, range+crit SAU                 │
│                                                             │
│  ỨNG DỤNG:                                                  │
│  → Tổng doanh thu theo khu vực                            │
│  → Tổng chi phí theo tháng/năm                           │
│  → Doanh thu trung bình theo sản phẩm                    │
│                                                             │
│  ✅ Dùng SUMIFS thay vì SUMIF khi cần >1 điều kiện       │
│  ✅ Dùng "&" để nối giá trị với điều kiện ngày          │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Để SUMIFS với ngày, dùng **DATE(2026,6,1)** thay vì gõ "01/06/2026". DATE() tránh lỗi format ngày!

### 📋 CheatSheet Phím tắt Bài 2.13

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `SUMIF` | =SUMIF(range,crit,sum) | Tổng 1 điều kiện |
| `SUMIFS` | =SUMIFS(sum,r1,c1,r2,c2) | Tổng nhiều điều kiện |
| `AVERAGEIF` | =AVERAGEIF(range,crit,avg) | TB 1 điều kiện |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Tính tổng doanh thu 'Hà Nội' tháng 6 — sort, filter, SUM 30 phút? Đủ rồi! Hôm nay mình sẽ hướng dẫn **SUMIF, SUMIFS** — tính tổng theo điều kiện trong 1 công thức!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =SUMIF(B:B,"HN",D:D) | "Tổng theo 1 điều kiện" |
| 0:50 | =SUMIFS(D:D,B:B,"HN",C:C,"Đã giao") | "Tổng theo nhiều điều kiện" |
| 1:10 | =SUMIFS + DATE() | "Tổng theo tháng" |
| 1:30 | =AVERAGEIF | "Trung bình theo điều kiện" |
| 1:50 | Báo cáo tóm tắt | "Tạo bảng tổng hợp" |

### 👋 Outro

> "Kết thúc Giai đoạn 2.3! Bài tiếp theo, mình sẽ bắt đầu **Giai đoạn 2.4: VLOOKUP & HLOOKUP**. Like & Subscribe!"

---
*Bài 2.13: SUMIF/SUMIFS — ROADMAP OpenOffice*
