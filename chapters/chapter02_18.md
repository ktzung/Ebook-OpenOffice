# Bài 2.18: AutoFilter cơ bản & Advanced Filter nâng cao

---

## PHẦN A: STORYTELLING

### "Lọc 1000 đơn hàng 'Hà Nội' + 'Đã giao' — filter 30 phút!"

Em Mai — nhân viên operations — cần lọc 1000 đơn hàng: "Khu vực = Hà Nội" VÀ "Trạng thái = Đã giao". Chị dùng AutoFilter, filter Khu vực trước, rồi filter Trạng thái — được! Nhưng muốn lưu filter để dùng lại thì phải设置 lại từ đầu!

Giải pháp: **Advanced Filter** — lưu filter criteria, dùng lại nhiều lần.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Filter 1000 đơn hàng — 设置 lại từ đầu |
| **Prerequisites** | Bài 2.17 |
| **Outcomes** | AutoFilter, Advanced Filter, Filter criteria |

### AutoFilter vs Advanced Filter

```
┌─────────────────────────────────────────────────────────────┐
│           AUTOFILTER vs ADVANCED FILTER                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  AUTOFILTER:                                                │
│  → Data → Filter → AutoFilter                              │
│  → Hiện dropdown trên header                               │
│  → Chọn giá trị cần filter                                │
│  → Nhanh, đơn giản                                         │
│  → KHÔNG lưu được filter criteria                          │
│                                                             │
│  ADVANCED FILTER:                                            │
│  → Data → Filter → Advanced Filter                         │
│  → Tạo bảng criteria riêng                                │
│  → Lưu được filter criteria                                │
│  → Filter OR phức tạp                                      │
│  → Copy kết quả ra location khác                          │
│                                                             │
│  FILTER CRITERIA:                                            │
│  ┌──────────┬──────────┬──────────┐                        │
│  │ Khu vực  │ Trạng thái│ >Doanh thu│                      │
│  ├──────────┼──────────┼──────────┤                        │
│  │ Hà Nội  │ Đã giao  │ 1000000  │                        │
│  │ TP.HCM  │          │          │ ← OR: Hà Nội hoặc TP   │
│  └──────────┴──────────┴──────────┘                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| AutoFilter | Data → Filter → AutoFilter | — |
| Advanced Filter | Data → Filter → Advanced Filter | — |
| Clear Filter | Data → Filter → Hide All Filter | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: AutoFilter**

```
1. Chọn data (bao gồm header)
2. Data → Filter → AutoFilter
3. Hiện dropdown trên header
4. Click dropdown "Khu vực" → Chọn "Hà Nội"
5. Data được filter!
```

**Bước 2: Filter nhiều cột**

```
1. Filter "Khu vực" → "Hà Nội"
2. Filter "Trạng thái" → "Đã giao"
3. Kết quả: Chỉ hiện đơn Hà Nội + Đã giao
```

**Bước 3: Clear Filter**

```
1. Data → Filter → Hide All Filter
2. Hoặc: Click dropdown → "All"
```

**Bước 4: Advanced Filter — Tạo criteria**

```
1. Tạo bảng criteria (ngoài data):
   F1: Khu vực, G1: Trạng thái
   F2: Hà Nội
   F3: TP.HCM
2. Data → Filter → Advanced Filter
3. List range: A1:D1000
4. Criteria range: F1:G3
5. OK
```

**Bước 5: Advanced Filter — Copy ra location khác**

```
1. Data → Advanced Filter
2. Copy to another location ✅
3. Copy to: H1
4. Kết quả: Filter được copy ra cột H
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         FILTER CHEAT SHEET                                  │
├─────────────────────────────────────────────────────────────┤
│  AUTOFILTER:      Data → Filter → AutoFilter              │
│  ADVANCED:        Data → Filter → Advanced Filter         │
│  CLEAR:           Data → Filter → Hide All                │
│                                                             │
│  ADVANCED FILTER CRITERIA:                                  │
│  → Cùng hàng = AND                                         │
│  → Khác hàng = OR                                          │
│  → VD: Hà Nội + Đã giao = AND (cùng hàng)               │
│  → VD: Hà Nội / TP.HCM = OR (khác hàng)                 │
│                                                             │
│  ✅ AutoFilter cho filter nhanh                            │
│  ✅ Advanced Filter cho filter phức tạp + lưu criteria    │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Advanced Filter criteria: **Cùng hàng = AND, Khác hàng = OR**. Đây là quy tắc quan trọng nhất!

### 📋 CheatSheet Phím tắt Bài 2.18

| Phím tắt | Hành động |
|---|---|
| `Data → Filter` | AutoFilter/Advanced Filter |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Filter 1000 đơn hàng 'Hà Nội' + 'Đã giao' — filter 30 phút? Hôm nay mình sẽ hướng dẫn **AutoFilter & Advanced Filter** — filter nhanh và lưu criteria!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | AutoFilter → Dropdown | "AutoFilter cơ bản" |
| 0:50 | Filter 2 cột | "Filter nhiều cột" |
| 1:10 | Advanced Filter → Criteria | "Advanced Filter" |
| 1:30 | OR criteria | "Filter OR" |
| 1:50 | Copy to location | "Copy kết quả" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Pivot Table (DataPilot)** — kéo thả ra báo cáo. Like & Subscribe!"

---
*Bài 2.18: AutoFilter & Advanced Filter — ROADMAP OpenOffice*
