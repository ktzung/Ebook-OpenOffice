# Bài 2.11: Kết hợp IF + AND, OR — Xử lý điều kiện phức tạp (Tính thưởng KPI)

---

## PHẦN A: STORYTELLING

### "Thưởng KPI: 'Đạt 90 điểm VÀ doanh thu > 1 triệu' — viết IF gì cho đúng?"

Em Lan — nhân viên HR — tính thưởng KPI cho 200 nhân viên. Điều kiện: "Nếu KPI >= 90 VÀ doanh thu > 1 triệu thì thưởng 2 tháng. Nếu KPI >= 70 HOẶC doanh thu > 500K thì thưởng 1 tháng. Nếu không thì không thưởng."

Lan viết IF lồng nhau nhưng kết quả sai — vì không biết dùng **AND()** và **OR()**.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Tính thưởng KPI với điều kiện phức tạp |
| **Prerequisites** | Bài 2.10 |
| **Outcomes** | Kết hợp IF+AND, IF+OR, xử lý đa điều kiện |

### AND vs OR trong IF

```
┌─────────────────────────────────────────────────────────────┐
│           AND vs OR TRONG IF                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  AND(cond1, cond2): TẤT CẢ phải đúng                     │
│  → =AND(8>=8, 1000000>500000) = TRUE                     │
│  → =AND(8>=8, 300000>500000) = FALSE (1 sai → FALSE)    │
│                                                             │
│  OR(cond1, cond2): ÍT NHẤT 1 phải đúng                   │
│  → =OR(7>=8, 1000000>500000) = TRUE (2 đúng → TRUE)     │
│  → =OR(5>=8, 300000>500000) = FALSE (cả 2 sai → FALSE)  │
│                                                             │
│  IF + AND:                                                   │
│  =IF(AND(KPI>=90, DT>1000000), "Thưởng 2T", ...)         │
│                                                             │
│  IF + OR:                                                    │
│  =IF(OR(KPI>=70, DT>500000), "Thưởng 1T", ...)           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Ý nghĩa |
|---|---|---|
| AND | =AND(c1,c2,...) | Tất cả đúng → TRUE |
| OR | =OR(c1,c2,...) | Ít nhất 1 đúng → TRUE |
| IF+AND | =IF(AND(c1,c2),t,f) | Nếu cả 2 đúng |
| IF+OR | =IF(OR(c1,c2),t,f) | Nếu ít nhất 1 đúng |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: AND — Kiểm tra cả 2 điều kiện**

```
1. A1: 95 (KPI), B1: 1200000 (Doanh thu)
2. C1: =IF(AND(A1>=90, B1>1000000), "Thưởng 2 tháng", "Không")
3. Kết quả: "Thưởng 2 tháng" (cả 2 đúng)
```

**Bước 2: OR — Kiểm tra ít nhất 1**

```
1. D1: =IF(OR(A1>=70, B1>500000), "Thưởng 1 tháng", "Không")
2. Kết quả: "Thưởng 1 tháng" (đúng 1 trong 2)
```

**Bước 3: Kết hợp AND + OR**

```
1. E1: =IF(AND(A1>=90, B1>1000000), "Thưởng 2T",
       IF(OR(A1>=70, B1>500000), "Thưởng 1T", "Không thưởng"))
2. Kết quả: "Thưởng 2T"
```

**Bước 4: NOT — Đảo điều kiện**

```
1. F1: =IF(NOT(A1<60), "Đạt", "Chưa đạt")
2. =IF(NOT(FALSE), ...) = IF(TRUE, ...) → "Đạt"
```

**Bước 5: Ứng dụng — Phân quyền**

```
1. A1: "Admin"
2. B1: =IF(OR(A1="Admin", A1="Manager"), "Toàn quyền", IF(A1="User", "Xem", "Không có quyền"))
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         AND vs OR CHEAT SHEET                               │
├─────────────────────────────────────────────────────────────┤
│  AND: TẤT CẢ đúng → TRUE                                  │
│  OR:  Ít nhất 1 đúng → TRUE                               │
│  NOT: Đảo ngược TRUE/FALSE                                │
│                                                             │
│  IF + AND: =IF(AND(c1,c2), "Đúng cả 2", "Sai")           │
│  IF + OR:  =IF(OR(c1,c2), "Đúng ít nhất 1", "Sai cả")   │
│  IF + NOT: =IF(NOT(c1), "Ngược lại", "Bình thường")      │
│                                                             │
│  ỨNG DỤNG:                                                  │
│  → Tính thưởng KPI                                         │
│  → Phân quyền truy cập                                    │
│  → Validate dữ liệu                                       │
│  → Phân loại đa tiêu chí                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Khi viết IF+AND/OR phức tạp, hãy viết **từ ngoài vào trong**: `=IF(AND(...), "Kết quả 1", IF(OR(...), "Kết quả 2", "Kết quả 3"))`. Luôn nhớ **đóng đúng số ngoặc**!

### 📋 CheatSheet Phím tắt Bài 2.11

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `AND` | =AND(c1,c2) | Tất cả đúng |
| `OR` | =OR(c1,c2) | Ít nhất 1 đúng |
| `NOT` | =NOT(cond) | Đảo ngược |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Thưởng KPI: 'Đạt 90 VÀ doanh thu > 1 triệu' — viết IF gì? Hôm nay mình sẽ hướng dẫn **Kết hợp IF + AND/OR** — xử lý điều kiện phức tạp!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =IF(AND(A1>=90,B1>1M),"Thưởng 2T","Không") | "IF + AND" |
| 0:50 | =IF(OR(A1>=70,B1>500K),"Thưởng 1T","Không") | "IF + OR" |
| 1:10 | Kết hợp AND + OR | "Phân loại 3 cấp" |
| 1:30 | =IF(NOT(...)) | "Đảo điều kiện" |
| 1:50 | Ứng dụng phân quyền | "Phân quyền truy cập" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Hàm đếm COUNT, COUNTIF, COUNTIFS**. Like & Subscribe!"

---
*Bài 2.11: IF + AND/OR — ROADMAP OpenOffice*
