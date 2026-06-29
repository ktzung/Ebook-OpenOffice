# Bài 2.8: Hàm Ngày tháng TODAY, DAY, MONTH, YEAR, NETWORKDAYS — Tính công, tính tuổi

---

## PHẦN A: STORYTELLING

### "Tính tuổi nhân viên cho 500 người — calculator 2 tiếng!"

Em Mai — nhân viên HR — nhận danh sách 500 nhân viên với cột "Ngày sinh". Sếp yêu cầu: "Thêm cột 'Tuổi' và cột 'Số ngày còn làm việc đến nghỉ hưu (60 tuổi)'." Mai mở calculator, tính từng người... 2 tiếng!

Giải pháp: Dùng **YEAR()**, **MONTH()**, **DAY()** để tính tuổi, và **NETWORKDAYS()** để tính số ngày làm việc.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Tính tuổi 500 nhân viên — calculator 2 tiếng |
| **Prerequisites** | Bài 2.6, 2.7 |
| **Outcomes** | Thành thạo hàm ngày tháng, tính tuổi, tính số ngày làm việc |

### 6 hàm ngày tháng phổ biến

```
┌─────────────────────────────────────────────────────────────┐
│           6 HÀM NGÀY THÁNG PHỔ BIẾN                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TODAY(): Ngày hiện tại                                    │
│  → =TODAY() = 29/06/2026                                  │
│                                                             │
│  NOW(): Ngày giờ hiện tại                                  │
│  → =NOW() = 29/06/2026 14:30                              │
│                                                             │
│  DAY(date): Lấy ngày                                      │
│  → =DAY("29/06/2026") = 29                                │
│                                                             │
│  MONTH(date): Lấy tháng                                   │
│  → =MONTH("29/06/2026") = 6                               │
│                                                             │
│  YEAR(date): Lấy năm                                      │
│  → =YEAR("29/06/2026") = 2026                             │
│                                                             │
│  NETWORKDAYS(start, end): Số ngày làm việc                 │
│  → =NETWORKDAYS("29/06/2026","31/12/2026") = 140         │
│  → Tự động bỏ thứ 7, chủ nhật                           │
│                                                             │
│  TÍNH TUỔI:                                                 │
│  =YEAR(TODAY())-YEAR(A1)                                   │
│  → (Nếu chưa qua生日 thì -1)                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Kết quả |
|---|---|---|
| TODAY | =TODAY() | 29/06/2026 |
| DAY | =DAY(A1) | 29 |
| MONTH | =MONTH(A1) | 6 |
| YEAR | =YEAR(A1) | 2026 |
| NETWORKDAYS | =NETWORKDAYS(A1,B1) | Số ngày làm việc |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tính tuổi nhân viên**

```
1. A1: "15/03/1990" (Ngày sinh)
2. B1: =YEAR(TODAY())-YEAR(A1)
3. Kết quả: 36 (tuổi)
4. chính xác hơn: =DATEDIF(A1,TODAY(),"Y")
```

**Bước 2: Tính số ngày còn làm việc đến nghỉ hưu**

```
1. C1: =NETWORKDAYS(TODAY(), DATE(YEAR(TODAY())+60- YEAR(A1), MONTH(A1), DAY(A1)))
2. Kết quả: Số ngày làm việc còn lại
```

**Bước 3: Tính số ngày còn lại đến deadline**

```
1. D1: "31/12/2026" (Deadline)
2. E1: =D1-TODAY()
3. Kết quả: Số ngày còn lại
```

**Bước 4: Tính số ngày trong tháng**

```
1. F1: =DAY(EOMONTH(TODAY(), 0))
2. Kết quả: Số ngày trong tháng hiện tại
```

**Bước 5: Tính quý hiện tại**

```
1. G1: =ROUNDUP(MONTH(TODAY())/3, 0)
2. Kết quả: Quý 2 (tháng 6)
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         HÀM NGÀY THÁNG CHEAT SHEET                         │
├─────────────────────────────────────────────────────────────┤
│  TODAY()          → Ngày hiện tại                          │
│  NOW()            → Ngày giờ hiện tại                      │
│  DAY(date)        → Lấy ngày                               │
│  MONTH(date)      → Lấy tháng                              │
│  YEAR(date)       → Lấy năm                                │
│  NETWORKDAYS(s,e) → Số ngày làm việc (bỏ T7, CN)         │
│  DATEDIF(s,e,"Y") → Số năm giữa 2 ngày                   │
│  EOMONTH(d,n)     → Ngày cuối cùng của tháng sau n tháng │
│                                                             │
│  TÍNH TUỔI: =DATEDIF(ngày_sinh, TODAY(), "Y")            │
│  TÍNH NGÀY LÀM VIỆC: =NETWORKDAYS(start, end)            │
│                                                             │
│  ✅ Dùng DATEDIF thay vì YEAR-TODAY cho chính xác        │
│  ✅ NETWORKDAYS tự động bỏ T7, CN                        │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** **DATEDIF(start, end, "Y")** tính số năm chính xác giữa 2 ngày — chính xác hơn YEAR()-YEAR() vì nó check cả tháng/ngày!

### 📋 CheatSheet Phím tắt Bài 2.8

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `TODAY` | =TODAY() | Ngày hiện tại |
| `DAY` | =DAY(date) | Lấy ngày |
| `MONTH` | =MONTH(date) | Lấy tháng |
| `YEAR` | =YEAR(date) | Lấy năm |
| `NETWORKDAYS` | =NETWORKDAYS(s,e) | Ngày làm việc |
| `DATEDIF` | =DATEDIF(s,e,"Y") | Số năm |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Tính tuổi 500 nhân viên bằng calculator? Mất 2 tiếng! Hôm nay mình sẽ hướng dẫn **Hàm Ngày tháng** — YEAR, MONTH, DAY, NETWORKDAYS — tính tuổi, tính ngày làm việc tự động!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =YEAR(TODAY())-YEAR(A1) | "Tính tuổi đơn giản" |
| 0:50 | =DATEDIF(A1,TODAY(),"Y") | "Tính tuổi chính xác" |
| 1:10 | =NETWORKDAYS(TODAY(),deadline) | "Tính ngày làm việc" |
| 1:30 | =D1-TODAY() | "Tính ngày còn lại" |
| 1:50 | =ROUNDUP(MONTH(TODAY())/3,0) | "Tính quý hiện tại" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Nhóm hàm Toán học** — SUM, ROUND, INT, MOD. Like & Subscribe!"

---
*Bài 2.8: Hàm Ngày tháng — ROADMAP OpenOffice*
