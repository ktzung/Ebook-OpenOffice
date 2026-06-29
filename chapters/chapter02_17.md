# Bài 2.17: Sắp xếp (Sort) nhiều cấp độ & Tính tổng phụ (Subtotals)

---

## PHẦN A: STORYTELLING

### "Sắp xếp 1000 dòng theo 'Khu vực' rồi 'Ngày' — sort tay 1 tiếng!"

Em Phong — nhân viên sales — có bảng 1000 đơn hàng. Sếp yêu cầu: "Sắp xếp theo Khu vực (tăng dần), rồi theo Ngày (giảm dần)." Phong sort theo Khu vực trước, rồi sort lại theo Ngày — bị mất thứ tự Khu vực!

Giải pháp: Dùng **Sort nhiều cấp độ** — sort theo 2+ cột cùng lúc.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Sort 1000 dòng theo 2 cột — sort tay 1 tiếng |
| **Prerequisites** | Bài 2.1-2.16 |
| **Outcomes** | Sort nhiều cấp độ, Subtotals, AutoFilter |

### Sort & Subtotals

```
┌─────────────────────────────────────────────────────────────┐
│           SORT & SUBTOTALS                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SORT NHIỀU CẤP ĐỘ:                                        │
│  → Sort 1: Khu vực (A-Z)                                  │
│  → Sort 2: Ngày (Mới nhất)                                │
│  → Kết quả: Mỗi khu vực, đơn hàng mới nhất lên đầu      │
│                                                             │
│  SUBTOTALS:                                                  │
│  → Tự động tính tổng theo nhóm                            │
│  → Yêu cầu: Data ĐÃ SẮP XẾP theo cột nhóm!             │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Khu vực   │ Sản phẩm  │ Doanh thu                  │  │
│  ├────────────┼───────────┼────────────────────────────┤  │
│  │  Hà Nội   │ A         │ 50,000,000                 │  │
│  │  Hà Nội   │ B         │ 30,000,000                 │  │
│  │  Hà Nội   │ Subtotal  │ 80,000,000 ← Tổng nhóm    │  │
│  │  TP.HCM   │ A         │ 60,000,000                 │  │
│  │  TP.HCM   │ B         │ 40,000,000                 │  │
│  │  TP.HCM   │ Subtotal  │ 100,000,000 ← Tổng nhóm   │  │
│  │  ─────────┼───────────┼────────────────────────────│  │
│  │  Grand Total            │ 180,000,000               │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Sort | Data → Sort | — |
| Subtotals | Data → Subtotals | — |
| Remove Subtotals | Data → Subtotals → Remove | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Sort 1 cột**

```
1. Chọn data (bao gồm header)
2. Data → Sort
3. Sort by: "Khu vực" → A to Z
4. OK
```

**Bước 2: Sort nhiều cấp độ**

```
1. Data → Sort
2. Sort by: "Khu vực" → A to Z
3. Then by: "Ngày" → Z to A (mới nhất trước)
4. OK
```

**Bước 3: Subtotals**

```
1. Đảm bảo data đã sort theo cột "Khu vực"
2. Data → Subtotals
3. Group by: "Khu vực"
4. Use function: Sum
5. Add subtotal to: "Doanh thu" ✅
6. OK
```

**Bước 4: Subtotals 2 cấp**

```
1. Data → Subtotals
2. Group by: "Khu vực"
3. OK
4. Data → Subtotals
5. Group by: "Sản phẩm"
6. OK → Subtotals 2 cấp!
```

**Bước 5: Xóa Subtotals**

```
1. Data → Subtotals → Remove
2. Hoặc: Data → Subtotals → Clear
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         SORT & SUBTOTALS CHEAT SHEET                        │
├─────────────────────────────────────────────────────────────┤
│  SORT:            Data → Sort → Chọn cột + thứ tự        │
│  SORT NHIỀU CẤP:  Data → Sort → Sort by + Then by        │
│  SUBTOTALS:       Data → Subtotals → Group by + Function   │
│  REMOVE:          Data → Subtotals → Remove               │
│                                                             │
│  ⚠️ SUBTOTALS yêu cầu data ĐÃ SẮP XẾP!                  │
│  ✅ Luôn sort TRƯỚC khi subtotal                           │
│  ✅ Dùng Subtotal thay vì SUM thủ công                    │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Subtotals tạo thêm cột outline bên trái — click +/- để collapse/expand nhóm. Rất tiện cho báo cáo!

### 📋 CheatSheet Phím tắt Bài 2.17

| Phím tắt | Hành động |
|---|---|
| `Data → Sort` | Sắp xếp |
| `Data → Subtotals` | Tính tổng phụ |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Sắp xếp 1000 dòng theo 2 cột — sort tay 1 tiếng? Đủ rồi! Hôm nay mình sẽ hướng dẫn **Sort nhiều cấp độ & Subtotals**!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Data → Sort → 2 cột | "Sort nhiều cấp độ" |
| 0:50 | Data → Subtotals | "Tính tổng phụ" |
| 1:10 | Outline +/- | "Collapse/expand nhóm" |
| 1:30 | Subtotals 2 cấp | "Tổng phụ nhiều cấp" |
| 1:50 | Remove Subtotals | "Xóa subtotal" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **AutoFilter & Advanced Filter**. Like & Subscribe!"

---
*Bài 2.17: Sort & Subtotals — ROADMAP OpenOffice*
