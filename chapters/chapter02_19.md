# Bài 2.19: DataPilot (Pivot Table) Cơ bản — Kéo thả ra báo cáo

---

## PHẦN A: STORYTELLING

### "Tổng hợp doanh thu 1000 dòng theo 'Khu vực' + 'Tháng' — pivot 5 phút!"

Em Tâm — nhân viên data analysis — có bảng 1000 giao dịch. Sếp yêu cầu: "Tạo báo cáo tổng hợp: Doanh thu theo Khu vực và Tháng." Tâm mở Calc, tạo bảng tóm tắt thủ công... 30 phút!

Giải pháp: **DataPilot (Pivot Table)** — kéo thả để tạo báo cáo trong 5 phút!

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Tổng hợp 1000 dòng theo 2 cột — thủ công 30 phút |
| **Prerequisites** | Bài 2.1-2.18 |
| **Outcomes** | Tạo DataPilot, kéo thả fields, tạo báo cáo tổng hợp |

### DataPilot Components

```
┌─────────────────────────────────────────────────────────────┐
│           DATAPILOT COMPONENTS                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  ROW FIELDS (Hàng):                                 │   │
│  │  → Nhóm dữ liệu theo chiều dọc                    │   │
│  │  → VD: Khu vực (Hà Nội, TP.HCM, Đà Nẵng)         │   │
│  │                                                     │   │
│  │  COLUMN FIELDS (Cột):                               │   │
│  │  → Nhóm dữ liệu theo chiều ngang                  │   │
│  │  → VD: Tháng (Tháng 1, Tháng 2, Tháng 3)         │   │
│  │                                                     │   │
│  │  DATA FIELDS (Dữ liệu):                             │   │
│  │  → Giá trị cần tổng hợp                            │   │
│  │  → VD: Sum of Doanh thu, Count of Đơn hàng        │   │
│  │                                                     │   │
│  │  FILTER (Bộ lọc):                                   │   │
│  │  → Lọc dữ liệu trước khi hiển thị                │   │
│  │  → VD: Chỉ xem "Sản phẩm A"                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  KẾT QUẢ:                                                   │
│  ┌────────────┬──────────┬──────────┬──────────┬────────┐  │
│  │            │ Tháng 1  │ Tháng 2  │ Tháng 3  │ Tổng   │  │
│  ├────────────┼──────────┼──────────┼──────────┼────────┤  │
│  │ Hà Nội    │ 500M     │ 600M     │ 700M     │ 1,800M │  │
│  │ TP.HCM    │ 800M     │ 900M     │ 1,000M   │ 2,700M │  │
│  │ Đà Nẵng   │ 300M     │ 350M     │ 400M     │ 1,050M │  │
│  ├────────────┼──────────┼──────────┼──────────┼────────┤  │
│  │ Tổng      │ 1,600M   │ 1,850M   │ 2,100M   │ 5,550M │  │
│  └────────────┴──────────┴──────────┴──────────┴────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Insert DataPilot | Data → DataPilot → Start | — |
| Refresh | Right-click → Refresh | `F9` |
| Group By | Right-click → Group | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tạo DataPilot**

```
1. Chọn data (bao gồm header)
2. Data → DataPilot → Start
3. Source: Current Selection → Start
4. Hiện dialog DataPilot
```

**Bước 2: Kéo thả fields**

```
1. Kéo "Khu vực" → Row Fields (hàng)
2. Kéo "Tháng" → Column Fields (cột)
3. Kéo "Doanh thu" → Data Fields (Sum)
4. OK
```

**Bước 3: Kết quả**

```
→ Bảng tổng hợp tự động tạo!
→ Mỗi ô = Tổng doanh thu theo Khu vực × Tháng
```

**Bước 4: Thêm Filter**

```
1. Double-click DataPilot → Edit
2. Kéo "Sản phẩm" → Filter
3. OK → Hiện dropdown filter trên DataPilot
4. Chọn "Sản phẩm A" → Chỉ hiện data sản phẩm A
```

**Bước 5: Refresh DataPilot**

```
1. Right-click DataPilot → Refresh
2. Hoặc: F9
3. DataPilot cập nhật khi data thay đổi
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         DATAPILOT CHEAT SHEET                               │
├─────────────────────────────────────────────────────────────┤
│  INSERT:         Data → DataPilot → Start                  │
│  ROW FIELDS:     Nhóm theo hàng (VD: Khu vực)            │
│  COLUMN FIELDS:  Nhóm theo cột (VD: Tháng)               │
│  DATA FIELDS:    Tổng hợp (Sum, Count, Average)           │
│  FILTER:         Lọc dữ liệu (VD: Sản phẩm)              │
│  REFRESH:        Right-click → Refresh (F9)               │
│                                                             │
│  ✅ Kéo thả thay vì viết công thức SUMIFS thủ công       │
│  ✅ Luôn Refresh khi data thay đổi                        │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** DataPilot có thể Group By Date (tháng/quý/năm) — Right-click ô ngày → Group → Chọn Months/Quarters/Years!

### 📋 CheatSheet Phím tắt Bài 2.19

| Phím tắt | Hành động |
|---|---|
| `Data → DataPilot` | Tạo DataPilot |
| `F9` | Refresh DataPilot |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Tổng hợp 1000 dòng theo 'Khu vực' + 'Tháng' — thủ công 30 phút? Đủ rồi! Hôm nay mình sẽ hướng dẫn **DataPilot (Pivot Table)** — kéo thả ra báo cáo trong 5 phút!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Data → DataPilot → Start | "Tạo DataPilot" |
| 0:50 | Kéo thả: Row, Column, Data | "Kéo fields vào vị trí" |
| 1:10 | Kết quả bảng tổng hợp | "Xem báo cáo tự động" |
| 1:30 | Thêm Filter | "Lọc theo sản phẩm" |
| 1:50 | Group By Date | "Nhóm theo tháng/quý" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **DataPilot nâng cao** — Group By, tính toán thêm. Like & Subscribe!"

---
*Bài 2.19: DataPilot Cơ bản — ROADMAP OpenOffice*
