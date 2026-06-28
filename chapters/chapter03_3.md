# BÀI 11: Biểu Đồ & Pivot Table

---

## 1. STORYTELLING: "Bảng 1000 Dòng, Sếp Yêu Cầu 'Làm Biểu Đồ Cho Em'"

Em Hạnh — nhân viên phân tích kinh doanh tại công ty FMCG — kể: "Sếp đưa em file Excel 1000 dòng doanh thu theo tháng và khu vực. Sếp bảo: 'Em làm biểu đồ cho anh xem xu hướng doanh thu 6 tháng.' Em ngồi tạo biểu đồ thủ công: chọn data, insert chart, chỉnh màu... 2 tiếng mới xong 1 biểu đồ. Sếp mở ra, lắc đầu: 'Em ơi, em phải dùng Pivot Table để phân tích nhanh. Rồi từ Pivot Table tạo biểu đồ — chỉ 5 phút thôi!'"

Hạnh đã khám phá ra **Pivot Table** — công cụ mạnh nhất trong Calc để tổng hợp và phân tích dữ liệu lớn. Kết hợp với **Biểu đồ**, bạn có thể trực quan hóa dữ liệu chỉ trong vài phút.

Bài này sẽ hướng dẫn bạn cách tạo **Biểu đồ** và **Pivot Table** trong Calc.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Biểu Đồ & Pivot Table Trong Calc |
| Đối tượng | Nhân viên phân tích dữ liệu |
| Độ khó | ⭐⭐⭐ (Trung bình) |
| Thời gian học | 75 phút |
| Tiên quyết | Bài 9, 10 |
| Từ khóa | Chart, Bar, Line, Pie, Pivot Table, Data Pilot, Grouping, Filter |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Biểu đồ**: Insert → Chart → Chọn loại (Column, Bar, Line, Pie, Area)
2. **Pivot Table** (Data Pilot): Insert → Data Pilot → Tổng hợp dữ liệu lớn
3. **Chart Types**: Column (so sánh), Line (xu hướng), Pie (tỷ lệ), Bar (ranking)
4. **Pivot Fields**: Row, Column, Data, Filter
5. **Drill Down**: Double-click cell trong Pivot Table → Xem chi tiết

### ASCII Art: Chart & Pivot

```
┌─────────────────────────────────────────────────────────────────┐
│              CHART TYPES                                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  COLUMN (Cột):                                                 │
│  ┌─────────────────────────────────┐                           │
│  │  ████                           │  So sánh giữa các nhóm   │
│  │  ████████                       │                           │
│  │  ████████████                   │                           │
│  └─────────────────────────────────┘                           │
│                                                                 │
│  LINE (Đường):                                                 │
│  ┌─────────────────────────────────┐                           │
│  │        ╱╲    ╱╲                │  Xu hướng theo thời gian  │
│  │   ╱╲  ╱  ╲╱╱  ╲╱╲            │                           │
│  │  ╱  ╲╱               ╲        │                           │
│  └─────────────────────────────────┘                           │
│                                                                 │
│  PIE (Tròn):                                                   │
│  ┌─────────────────────────────────┐                           │
│  │       ╱████╲                   │  Tỷ lệ phần trăm         │
│  │     ╱██╱  ╲██╲                 │                           │
│  │    ╲████████╱                   │                           │
│  └─────────────────────────────────┘                           │
│                                                                 │
│  PIVOT TABLE:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │         │ Hà Nội │ TP.HCM │ Đà Nẵng │ Tổng           │   │
│  ├─────────┼─────────┼─────────┼─────────┼───────────────┤   │
│  │ Q1      │  500M   │  800M   │  300M   │  1,600M       │   │
│  │ Q2      │  600M   │  900M   │  350M   │  1,850M       │   │
│  │ Q3      │  550M   │  850M   │  400M   │  1,800M       │   │
│  │ Q4      │  700M   │  950M   │  450M   │  2,100M       │   │
│  ├─────────┼─────────┼─────────┼─────────┼───────────────┤   │
│  │ Tổng    │ 2,350M  │ 3,500M  │ 1,500M  │  7,350M       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tạo Biểu Đồ Column

**Dữ liệu mẫu:**
```
       │    A         │    B
  ─────┼──────────────┼──────────────
   1   │  Tháng       │  Doanh Thu
   2   │  Tháng 1     │  50000000
   3   │  Tháng 2     │  65000000
   4   │  Tháng 3     │  80000000
   5   │  Tháng 4     │  72000000
   6   │  Tháng 5     │  90000000
   7   │  Tháng 6     │  85000000
```

**Tạo biểu đồ:**
```
1. Chọn A1:B7
2. Insert → Chart
3. Chọn loại: Column (Vertical Bar Chart)
4. Next → Data Range:
   - Data series in: Columns ✅
   - First row as label ✅
5. Next → Chart Elements:
   - Title: "Doanh Thu 6 Tháng Đầu Năm"
   - X Axis: "Tháng"
   - Y Axis: "Doanh Thu (VNĐ)"
6. Next → Finish
7. Biểu đồ xuất hiện trong sheet!
```

**Chỉnh sửa biểu đồ:**
```
1. Double-click biểu đồ →進入 edit mode
2. Right-click cột → Format Data Series:
   - Fill Color: Light Blue
   - Border: None
3. Right-click trục Y → Format Axis:
   - Scale: 0 → 100,000,000
   - Major unit: 20,000,000
4. Click chuột ngoài → Thoát edit mode
```

### Bài tập 2: Tạo Biểu Đồ Line

```
1. Chọn dữ liệu doanh thu
2. Insert → Chart → Line Chart
3. Thêm Title và Labels
4. Double-click → Format:
   - Line Color: Red
   - Line Width: 2pt
   - Show Data Points: Yes
   - Data Labels: Show Values
```

### Bài tập 3: Tạo Biểu Đ� Pie

```
1. Chọn dữ liệu (Tháng + Doanh Thu)
2. Insert → Chart → Pie Chart
3. Next → Include:
   - Title: "Tỷ Lệ Doanh Thu Theo Tháng"
   - Legend: Show ✅
4. Double-click → Format:
   - Show Percentage: Yes
   - Explode slice: Kéo 1 slice ra ngoài
```

### Bài tập 4: Tạo Pivot Table (Data Pilot)

**Dữ liệu mẫu:**
```
       │    A         │    B         │    C         │    D
  ─────┼──────────────┼──────────────┼──────────────┼──────────────
   1   │  Tháng       │  Khu Vực     │  Sản Phẩm    │  Doanh Thu
   2   │  Tháng 1     │  Hà Nội      │  A           │  50000000
   3   │  Tháng 1     │  Hà Nội      │  B           │  30000000
   4   │  Tháng 1     │  TP.HCM      │  A           │  60000000
   5   │  Tháng 1     │  TP.HCM      │  B           │  40000000
   6   │  Tháng 2     │  Hà Nội      │  A           │  55000000
   7   │  Tháng 2     │  Hà Nội      │  B           │  35000000
   8   │  Tháng 2     │  TP.HCM      │  A           │  70000000
   9   │  Tháng 2     │  TP.HCM      │  B           │  45000000
```

**Tạo Pivot Table:**
```
1. Chọn A1:D9
2. Insert → Data Pilot
3. Source: Current Selection → OK
4. Dialog Data Pilot:
   - Row Fields:拖拽 "Tháng" vào Rows area
   - Column Fields:拖拽 "Khu Vực" vào Columns area
   - Data Fields:拖拽 "Doanh Thu" vào Data area (Sum)
5. OK
6. Pivot Table tự động tạo!
```

**Chỉnh sửa Pivot Table:**
```
- Double-click cell → Drill Down (xem chi tiết)
- Right-click → Refresh (cập nhật khi data thay đổi)
- Filter: Click dropdown trên row/column header
- Grouping: Right-click row → Group (nhóm theo quý, năm)
```

### Bài tập 5: Biểu Đồ Từ Pivot Table

```
1. Click vào Pivot Table
2. Insert → Chart → Chọn loại phù hợp
3. Biểu đồ tự động dựa trên dữ liệu Pivot Table
4. Khi Pivot Table thay đổi → Biểu đồ tự động cập nhật!
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Chart Selection Guide

```
┌─────────────────────────────────────────────────────────────┐
│              CHART SELECTION GUIDE                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  MỤC ĐÍCH              │ LOẠI CHART                         │
│  ─────────────────────┼─────────────────────────────────    │
│  So sánh giá trị       │ Column / Bar                       │
│  Xu hướng thời gian    │ Line                               │
│  Tỷ lệ phần trăm      │ Pie / Donut                        │
│  Phân bố              │ Histogram                          │
│  Mối quan hệ          │ Scatter (XY)                       │
│  Tổng hợp tích lũy    │ Stacked Column / Area              │
│  Đa biến              │ Bubble / Radar                     │
│                                                             │
│  COLUMN vs BAR:                                             │
│  → Column: Trục X = Categories ngắn (tháng, quý)          │
│  → Bar: Trục X = Categories dài (tên, địa điểm)           │
│                                                             │
│  LINE vs AREA:                                              │
│  → Line: Chỉ hiện đường trend                              │
│  → Area: Đường + vùng tô → nhấn mạnh volume                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Pivot Table Fields

```
┌─────────────────────────────────────────────────────────────┐
│              PIVOT TABLE FIELD AREAS                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ROW FIELDS (Hàng):                                         │
│  → Nhóm dữ liệu theo chiều dọc                           │
│  → VD: Tháng, Khu vực, Sản phẩm                           │
│                                                             │
│  COLUMN FIELDS (Cột):                                       │
│  → Nhóm dữ liệu theo chiều ngang                         │
│  → VD: Quý, Năm, Khu vực                                  │
│                                                             │
│  DATA FIELDS (Dữ liệu):                                     │
│  → Giá trị cần tổng hợp                                   │
│  → Sum, Count, Average, Max, Min                           │
│                                                             │
│  FILTER (Bộ lọc):                                           │
│  → Lọc dữ liệu trước khi hiển thị                        │
│  → VD: Chỉ xem "Sản phẩm A", Chỉ xem "Tháng 1"          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn có file dữ liệu 1000 dòng, sếp yêu cầu làm biểu đồ và phân tích xu hướng. Bạn ngồi tạo biểu đồ thủ công 2 tiếng? Đủ rồi! Hôm nay mình sẽ hướng dẫn bạn tạo Biểu đồ và Pivot Table trong Calc — công cụ mạnh nhất để phân tích dữ liệu."

### Concept (2 phút)
- Chart Types: Column (so sánh), Line (xu hướng), Pie (tỷ lệ)
- Chart Elements: Title, Legend, Data Labels, Axis
- Pivot Table: Insert → Data Pilot → Row/Column/Data/Filter
- Drill Down: Double-click cell → Xem chi tiết
- Chart từ Pivot Table: Tự động cập nhật

### Live Demo (5 phút)
1. Tạo dữ liệu 6 tháng → Insert → Chart → Column
2. Format: Title, Labels, Colors
3. Thêm Line Chart → So sánh xu hướng
4. Tạo Pie Chart → Tỷ lệ doanh thu
5. Pivot Table: Insert → Data Pilot → Row=Tháng, Column=Khu Vực, Data=Sum
6. Chart từ Pivot Table

### Pro-Tip (30 giây)
"Mẹo: Khi tạo Pivot Table, luôn đặt data vào đúng area. Nếu bạn đặt 'Khu Vực' vào Row thay vì Column, kết quả sẽ hiển thị theo hàng thay vì cột — vẫn đúng nhưng có thể khó đọc hơn. Thử nghiệm để tìm layout tốt nhất!"

### Outro (30 giây)
"Vậy là bạn đã biết cách tạo Biểu đồ và Pivot Table trong Calc. Bài tiếp theo, mình sẽ hướng dẫn Data Validation và Conditional Formatting — cách kiểm soát dữ liệu đầu vào và hiển thị màu sắc theo điều kiện. Like & Subscribe!"

---
*Bài 11: Biểu Đồ & Pivot Table — Giáo Trình OpenOffice Toàn Diện*
