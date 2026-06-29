# Bài 2.9: Nhóm hàm Toán học & Làm tròn SUM, ROUND, INT, MOD

---

## PHẦN A: STORYTELLING

### "Tính tổng 1000 ô, SUM cho kết quả '1.23E+12' — sếp không hiểu!"

Em Tâm — nhân viên finance — tính tổng doanh thu 1000 giao dịch. Công thức `=SUM(A1:A1000)` cho kết quả `1.23E+12`. Sếp mở ra nói: "Cái này là bao nhiêu? Không có dấu phẩy?"

Nguyên nhân: Tâm chưa format ô kết quả. Nhưng cũng cần biết cách dùng **ROUND()** để làm tròn, **INT()** để lấy phần nguyên, **MOD()** để lấy phần dư.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | SUM cho kết quả scientific notation |
| **Prerequisites** | Bài 2.1-2.8 |
| **Outcomes** | Thành thạo SUM, ROUND, INT, MOD, SUMPRODUCT |

### 5 hàm toán học phổ biến

```
┌─────────────────────────────────────────────────────────────┐
│           5 HÀM TOÁN HỌC PHỔ BIẾN                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SUM(range): Tổng                                          │
│  → =SUM(A1:A100) = Tổng 100 ô                            │
│                                                             │
│  ROUND(number, digits): Làm tròn                           │
│  → =ROUND(3.14159, 2) = 3.14                              │
│  → =ROUND(3.14159, 0) = 3                                 │
│                                                             │
│  INT(number): Lấy phần nguyên                              │
│  → =INT(3.99) = 3                                         │
│  → =INT(-3.99) = -4                                       │
│                                                             │
│  MOD(number, divisor): Lấy phần dư                        │
│  → =MOD(10, 3) = 1                                        │
│  → =MOD(10, 2) = 0 (chia hết)                             │
│                                                             │
│  SUMPRODUCT(array1, array2): Tổng tích                     │
│  → =SUMPRODUCT(A1:A10, B1:B10)                            │
│  → = A1*B1 + A2*B2 + ... + A10*B10                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Kết quả |
|---|---|---|
| SUM | =SUM(A1:A10) | Tổng |
| ROUND | =ROUND(3.14159, 2) | 3.14 |
| INT | =INT(3.99) | 3 |
| MOD | =MOD(10, 3) | 1 |
| SUMPRODUCT | =SUMPRODUCT(A1:A10,B1:B10) | Tổng tích |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: SUM — Tính tổng**

```
1. A1:A100: Dữ liệu doanh thu
2. A101: =SUM(A1:A100)
3. Kết quả: Tổng doanh thu
```

**Bước 2: ROUND — Làm tròn**

```
1. A1: 3.14159
2. B1: =ROUND(A1, 2) → 3.14
3. C1: =ROUND(A1, 0) → 3
4. D1: =ROUND(A1, -1) → 0 (làm tròn đến hàng chục)
```

**Bước 3: INT — Lấy phần nguyên**

```
1. A1: 3.99
2. B1: =INT(A1) → 3
3. A2: -3.99
4. B2: =INT(A2) → -4 (lấy phần nguyên âm)
```

**Bước 4: MOD — Lấy phần dư**

```
1. A1: 10
2. B1: =MOD(A1, 3) → 1 (10 = 3×3 + 1)
3. Ứng dụng: Kiểm tra số chẵn/lẻ: =IF(MOD(A1,2)=0, "Chẵn", "Lẻ")
```

**Bước 5: SUMPRODUCT — Tổng tích**

```
1. A1:A10: Số lượng
2. B1:B10: Đơn giá
3. C1: =SUMPRODUCT(A1:A10, B1:B10) → Tổng tiền = Σ(SL × ĐG)
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         HÀM TOÁN HỌC CHEAT SHEET                           │
├─────────────────────────────────────────────────────────────┤
│  SUM(range)           → Tổng                               │
│  ROUND(num, digits)   → Làm tròn                           │
│  INT(num)             → Phần nguyên                        │
│  MOD(num, div)        → Phần dư                            │
│  SUMPRODUCT(a1,a2)    → Tổng tích                          │
│                                                             │
│  ỨNG DỤNG:                                                  │
│  → Kiểm tra chẵn/lẻ: =IF(MOD(A1,2)=0,"Chẵn","Lẻ")     │
│  → Làm tròn tiền: =ROUND(A1, -3) (làm tròn đến 1000)     │
│  → Tổng tích SL×ĐG: =SUMPRODUCT(SL, ĐG)                  │
│                                                             │
│  ✅ Luôn dùng Format Cells cho ô SUM kết quả              │
│  ✅ ROUND() tốt hơn INT() khi cần làm tròn                │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** **SUMPRODUCT()** thay thế được SUMIFS phức tạp! Ví dụ: Tổng tiền where Khu vực="HN": `=SUMPRODUCT((A2:A100="HN")*B2:B100*C2:C100)`

### 📋 CheatSheet Phím tắt Bài 2.9

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `SUM` | =SUM(range) | Tổng |
| `ROUND` | =ROUND(num,d) | Làm tròn |
| `INT` | =INT(num) | Phần nguyên |
| `MOD` | =MOD(num,div) | Phần dư |
| `SUMPRODUCT` | =SUMPRODUCT(a1,a2) | Tổng tích |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "SUM cho kết quả '1.23E+12'? Sếp không hiểu? Hôm nay mình sẽ hướng dẫn SUM, ROUND, INT, MOD — 4 hàm toán học cần thiết nhất trong Calc."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =SUM(A1:A100) | "Tính tổng" |
| 0:50 | =ROUND(3.14159, 2) | "Làm tròn 2 chữ số" |
| 1:10 | =INT(3.99) | "Lấy phần nguyên" |
| 1:30 | =MOD(10,3) | "Lấy phần dư" |
| 1:50 | =SUMPRODUCT(SL,ĐG) | "Tổng tiền = Σ(SL×ĐG)" |

### 👋 Outro

> "Kết thúc Giai đoạn 2.2! Bài tiếp theo, mình sẽ bắt đầu **Giai đoạn 2.3: Hàm Logic IF**. Like & Subscribe!"

---
*Bài 2.9: Nhóm hàm Toán học — ROADMAP OpenOffice*
