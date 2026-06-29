# Bài 2.21: Vẽ biểu đồ (Charts) — Bar, Line, Pie và tùy chỉnh đồ thị

---

## PHẦN A: STORYTELLING

### "Biểu đồ 1000 dòng, sếp cần xem 'Xu hướng doanh thu 12 tháng'!"

Em Lan — nhân viên marketing — có bảng doanh thu 12 tháng. Sếp yêu cầu: "Tạo biểu đồ xu hướng doanh thu." Lan mở Calc,Insert → Chart... Nhưng biểu đồ hiện ra quá nhỏ, màu sắc xấu, không có title!

Mình hướng dẫn: "Em cần tùy chỉnh 4 yếu tố: (1) Chart Type, (2) Data Range, (3) Chart Elements, (4) Format."

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Biểu đồ xấu, sếp không hài lòng |
| **Prerequisites** | Bài 2.1-2.20 |
| **Outcomes** | Tạo Bar, Line, Pie chart, tùy chỉnh Color, Legend, Data Labels |

### Chart Types

```
┌─────────────────────────────────────────────────────────────┐
│           CHART TYPES                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  COLUMN (Cột): So sánh giữa các nhóm                     │
│  ████                                                      │
│  ████████                                                  │
│  ████████████                                              │
│                                                             │
│  LINE (Đường): Xu hướng theo thời gian                    │
│        ╱╲    ╱╲                                            │
│   ╱╲  ╱  ╲╱╱  ╲╱╲                                        │
│                                                             │
│  PIE (Tròn): Tỷ lệ phần trăm                              │
│       ╱████╲                                               │
│     ╱██╱  ╲██╲                                            │
│                                                             │
│  BAR (Thanh): So sánh (tên dài)                           │
│  ████████████████████                                      │
│  ██████████████                                            │
│  ████████                                                  │
│                                                             │
│  KHI NÀO DÙNG GÌ?                                          │
│  → So sánh giá trị: Column/Bar                            │
│  → Xu hướng thời gian: Line                                │
│  → Tỷ lệ phần trăm: Pie                                   │
│  → Phân bố: Histogram                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Insert Chart | Insert → Chart | — |
| Edit Chart | Double-click chart | — |
| Change Type | Right-click → Chart Type | — |
| Add Data Labels | Right-click → Insert Data Labels | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tạo Column Chart**

```
1. Chọn data (A1:B13: Tháng + Doanh thu)
2. Insert → Chart
3. Chọn: Column
4. Next → Data Range:
   - Data series in: Columns ✅
   - First row as label ✅
5. Next → Chart Elements:
   - Title: "Doanh thu 12 tháng"
   - X Axis: "Tháng"
   - Y Axis: "Doanh thu (VNĐ)"
6. Next → Finish
```

**Bước 2: Tạo Line Chart**

```
1. Chọn data
2. Insert → Chart → Line
3. Next → Finish
4. Double-click → Format:
   - Line Color: Red
   - Line Width: 2pt
   - Show Data Points: Yes
```

**Bước 3: Tạo Pie Chart**

```
1. Chọn data
2. Insert → Chart → Pie
3. Next → Finish
4. Double-click → Format:
   - Show Percentage: Yes
   - Explode slice: Kéo 1 slice ra ngoài
```

**Bước 4: Tùy chỉnh Chart**

```
1. Double-click chart → Edit mode
2. Right-click → Insert Data Labels
3. Right-click → Insert Legend
4. Right-click → Format → Colors
5. Click ra ngoài → Thoát edit mode
```

**Bước 5: Tạo Secondary Axis**

```
1. Double-click → Right-click data series
2. Format Data Series → Options
3. Plot on: Secondary Axis ✅
4. OK → Hiện trục phụ bên phải
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         CHART CHEAT SHEET                                   │
├─────────────────────────────────────────────────────────────┤
│  INSERT:         Insert → Chart                            │
│  EDIT:           Double-click chart                        │
│  CHANGE TYPE:    Right-click → Chart Type                  │
│  DATA LABELS:    Right-click → Insert Data Labels          │
│  LEGEND:         Right-click → Insert Legend                │
│  COLORS:         Right-click → Format → Colors             │
│                                                             │
│  KHI NÀO DÙNG GÌ?                                          │
│  → So sánh:     Column/Bar                                │
│  → Xu hướng:    Line                                       │
│  → Tỷ lệ:      Pie                                        │
│  → Phân bố:     Histogram                                  │
│                                                             │
│  ✅ Luôn thêm Title, Axis Labels, Legend                   │
│  ✅ Dùng màu sắc nhất quán                                │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Double-click chart để vào **Edit mode** — khi đó bạn có thể thay đổi TẤT CẢ: màu sắc, font, data labels, legend position...

### 📋 CheatSheet Phím tắt Bài 2.21

| Phím tắt | Hành động |
|---|---|
| `Insert → Chart` | Tạo biểu đồ |
| Double-click | Edit chart |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Biểu đồ xấu, sếp không hài lòng? Hôm nay mình sẽ hướng dẫn **Vẽ biểu đồ** — Bar, Line, Pie — chuyên nghiệp!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Insert → Chart → Column | "Tạo Column chart" |
| 0:50 | Thêm Title, Axis Labels | "Tùy chỉnh Elements" |
| 1:10 | Line Chart | "Tạo Line chart" |
| 1:30 | Pie Chart | "Tạo Pie chart" |
| 1:50 | Double-click → Edit | "Tùy chỉnh color, labels" |

### 👋 Outro

> "Kết thúc Chương 2: Calc! Bạn đã biết từ Format Cells đến Pivot Table và Charts. Bài tiếp theo, mình sẽ bắt đầu **Chương 3: Impress**. Like & Subscribe!"

---
*Bài 2.21: Vẽ biểu đồ Charts — ROADMAP OpenOffice*
