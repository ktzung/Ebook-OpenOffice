# BÀI 5: Bảng Biểu, Ảnh Minh Họa & Layout

---

## 1. STORYTELLING: "Bảng 20 Cột Bị Vỡ Layout Khi In"

Em Mai — nhân viên kế toán tại công ty sản xuất — kể: "Mình tạo bảng doanh thu 12 tháng, 20 cột trên Writer. Nhìn trên màn hình đẹp lắm. Nhưng khi in ra giấy? Bảng bị vỡ, nửa bảng nằm ở trang sau, cột cuối bị cắt mất. Sếp bảo: 'Làm lại đi, đẹp đẹp một chút!'"

Mai đã mắc lỗi phổ biến nhất: tạo bảng quá rộng trên trang A4 ngang mà không điều chỉnh cột hoặc không dùng Landscape orientation.

Mình chỉ cho Mai cách: (1) Dùng Table Properties để điều chỉnh cột, (2) Dùng Landscape cho trang có bảng rộng, (3) Dùng Text Box thay vì bảng cho layout phức tạp. Sau khi áp dụng, bảng của Mai đẹp "không tì vết".

Bài này sẽ hướng dẫn bạn cách chèn **bảng biểu**, **ảnh minh họa**, và tạo **layout phức tạp** trong Writer.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Bảng Biểu, Ảnh Minh Họa & Layout Trong Writer |
| Đối tượng | Nhân viên văn phòng, Sinh viên |
| Độ khó | ⭐⭐ (Cơ bản) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 3, 4 |
| Từ khóa | Table, Image, Text Box, Frame, Column, Landscape, Layout, Anchor |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Table**: Insert → Table → Chọn số hàng/cột → Thao tác: Merge, Split, Resize
2. **Image**: Insert → Image → Chọn file → Anchor: As Character/To Paragraph/To Page
3. **Text Box**: Insert → Text Box → Kéo → Gõ text trong khung
4. **Frame**: Insert → Frame → Bao bọc text quanh frame
5. **Columns**: Format → Columns → Chia trang thành nhiều cột

### ASCII Art: Writer Layout Tools

```
┌─────────────────────────────────────────────────────────────────┐
│              WRITER LAYOUT TOOLS                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TABLE (Bảng Biểu):                                            │
│  ┌─────────────┬─────────────┬─────────────┐                   │
│  │ Cột 1       │ Cột 2       │ Cột 3       │                   │
│  ├─────────────┼─────────────┼─────────────┤                   │
│  │ Dữ liệu    │ Dữ liệu    │ Dữ liệu    │                   │
│  ├─────────────┼─────────────┼─────────────┤                   │
│  │ Dữ liệu    │ Dữ liệu    │ Dữ liệu    │                   │
│  └─────────────┴─────────────┴─────────────┘                   │
│  → Insert → Table → Chọn hàng/cột                              │
│  → Table Properties: Width, Alignment, Borders                 │
│                                                                 │
│  IMAGE (Ảnh Minh Họa):                                         │
│  ┌───────────────────────────────────────┐                     │
│  │  ┌─────────────┐                      │                     │
│  │  │   🖼️ ẢNH    │  Text bọc quanh     │                     │
│  │  │             │  ảnh theo kiểu       │                     │
│  │  └─────────────┘  "Parallel"          │                     │
│  │                                       │                     │
│  └───────────────────────────────────────┘                     │
│  → Insert → Image → Anchor → Wrap Style                        │
│                                                                 │
│  TEXT BOX (Hộp Chữ):                                            │
│  ┌───────────────────────────────────────┐                     │
│  │  ┌─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐    │                     │
│  │  │  Text Box: Di chuyển được,    │    │                     │
│  │  │  resize được, đặt bất kỳ đâu │    │                     │
│  │  └─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘    │                     │
│  └───────────────────────────────────────┘                     │
│  → Insert → Text Box → Kéo rectangle                           │
│                                                                 │
│  COLUMNS (Nhiều Cột):                                           │
│  ┌──────────────┬──────────────┬──────────────┐                │
│  │  Cột 1       │  Cột 2       │  Cột 3       │                │
│  │  (newspaper  │  style)      │  layout      │                │
│  └──────────────┴──────────────┴──────────────┘                │
│  → Format → Columns → Số cột → Width                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tạo Bảng Biểu

**Tạo bảng doanh thu:**
```
1. Insert → Table
2. Rows: 5 | Columns: 4
3. OK → Bảng xuất hiện trong document
```

**Nhập dữ liệu:**
```
┌────────────────┬──────────────┬──────────────┬──────────────┐
│ Tháng          │ Doanh Thu    │ Chi Phí      │ Lợi Nhuận    │
├────────────────┼──────────────┼──────────────┼──────────────┤
│ Tháng 1        │ 50,000,000   │ 30,000,000   │ 20,000,000   │
│ Tháng 2        │ 65,000,000   │ 35,000,000   │ 30,000,000   │
│ Tháng 3        │ 80,000,000   │ 40,000,000   │ 40,000,000   │
│ Tháng 4        │ 72,000,000   │ 38,000,000   │ 34,000,000   │
└────────────────┴──────────────┴──────────────┴──────────────┘
```

**Điều chỉnh bảng:**
```
1. Click vào bảng → Table Properties (hoặc右-click → Table Properties)
2. Tab "Table":
   - Width: 100% (hoặc 16cm)
   - Alignment: Center
3. Tab "Borders":
   - Style: Solid
   - Width: 0.5pt
4. Tab "Background":
   - Color: Light Gray cho header row
```

**Merge & Split Cells:**
```
1. Chọn 2 ô trong header → Right-click → Merge Cells
2. Chọn ô đã merge → Right-click → Split Cells → 2 columns
```

### Bài tập 2: Chèn Ảnh Minh Họa

```
1. Insert → Image
2. Chọn file ảnh từ máy tính
3. Ảnh xuất hiện trong document
```

**Điều chỉnh Ảnh:**
```
1. Click vào ảnh → Hiện 8 handle resize
2. Kéo corner handle → Resize giữ tỷ lệ
3. Right-click → Anchor:
   - As Character: Ảnh nằm trong dòng text
   - To Paragraph: Ảnh neo vào đoạn
   - To Page: Ảnh neo vào trang
4. Right-click → Wrap:
   - None: Text dừng trước và sau ảnh
   - Parallel: Text bọc quanh hai bên
   - Optimal: Text bọc quanh, khoảng cách tối ưu
```

**Chèn nhiều ảnh:**
```
1. Insert → Image → Chọn nhiều file (Ctrl+Click)
2. Writer tự động chèn tất cả
3. Resize từng ảnh theo nhu cầu
```

### Bài tập 3: Tạo Text Box

```
1. Insert → Text Box
2. Kéo rectangle trên document
3. Gõ text trong Text Box
4. Right-click → Properties:
   - Size: Width 8cm, Height 4cm
   - Background: Light Yellow
   - Border: 1pt Solid
```

### Bài tập 4: Tạo Layout Nhiều Cột

```
1. Format → Columns
2. Number of columns: 3
3. Column width: 5cm each
4. Spacing between columns: 1cm
5. OK
```

**Tạo layout newspaper-style:**
```
1. Gõ text bình thường
2. Khi muốn chuyển sang layout nhiều cột:
3. Insert → More Breaks → Column Break
4. Text sau Column Break sẽ bắt đầu từ cột mới
```

### Bài tập 5: Landscape cho Trang Có Bảng Rộng

```
1. Đặt con trỏ ở trang cần chuyển Landscape
2. Format → Page Style
3. Tab "Page":
   - Orientation: Landscape
   - Width: 29.7cm (A4 ngang)
   - Height: 21.0cm
4. OK
5. Quan sát: Chỉ trang hiện tại chuyển sang Landscape
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Image Anchor Types

```
┌─────────────────────────────────────────────────────────────┐
│              IMAGE ANCHOR TYPES                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  AS CHARACTER:                                              │
│  ┌───────────────────────────────────────────┐             │
│  │ Text trước [🖼️] Text sau                 │             │
│  │ → Ảnh nằm trong dòng text                 │             │
│  │ → Di chuyển khi text thay đổi             │             │
│  └───────────────────────────────────────────┘             │
│                                                             │
│  TO PARAGRAPH:                                              │
│  ┌───────────────────────────────────────────┐             │
│  │ Text trước                               │             │
│  │ ┌─────────────┐                          │             │
│  │ │   🖼️ ẢNH    │  Text bọc quanh          │             │
│  │ └─────────────┘                          │             │
│  │ Text sau                                 │             │
│  │ → Ảnh neo vào đoạn văn                   │             │
│  └───────────────────────────────────────────┘             │
│                                                             │
│  TO PAGE:                                                   │
│  ┌───────────────────────────────────────────┐             │
│  │ ┌─────────────┐                          │             │
│  │ │   🖼️ ẢNH    │  Ảnh cố định vị trí      │             │
│  │ └─────────────┘  trên trang              │             │
│  │ → Ảnh không di chuyển khi text thay đổi  │             │
│  └───────────────────────────────────────────┘             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Dùng "As Character" cho ảnh nhỏ (icon, logo dòng)
  → Dùng "To Paragraph" cho ảnh lớn minh họa
  → Resize ảnh giữ tỷ lệ (kéo corner handle)
  → Dùng Landscape cho bảng > 8 cột
  → Tạo Text Box cho layout phức tạp

❌ KHÔNG nên:
  → Chèn ảnh quá lớn (nên resize trước khi chèn)
  → Dùng "To Page" trừ khi thật sự cần cố định
  → Tạo bảng > 10 cột trên trang dọc A4
  → Bỏ qua việc set Background cho header row
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn tạo bảng trên Writer, đẹp lắm trên màn hình. Nhưng khi in ra giấy? Bảng bị vỡ layout, cột cuối bị cắt mất. Hôm nay mình sẽ hướng dẫn bạn cách chèn bảng biểu, ảnh minh họa, và tạo layout phức tạp trong Writer — để văn bản đẹp từ màn hình đến giấy in."

### Concept (2 phút)
- Table: Insert → Table → Merge/Split/Resize → Properties
- Image: Insert → Image → Anchor → Wrap Style
- Text Box: Insert → Text Box → Di chuyển tự do
- Columns: Format → Columns → Newspaper layout
- Landscape: Format → Page → Orientation

### Live Demo (4 phút)
1. Tạo bảng doanh thu 5×4 → Điều chỉnh width, alignment
2. Chèn ảnh → Anchor To Paragraph → Wrap Parallel
3. Tạo Text Box → Đặt background color
4. Chia trang 3 cột → Gõ text → Column Break
5. Chuyển trang Landscape cho bảng rộng

### Pro-Tip (30 giây)
"Mẹo: Khi bảng quá rộng, đừng cố nhét vào trang dọc. Hãy dùng Landscape (Format → Page → Landscape) HOẶC dùng Insert → Object → Spreadsheet — đây chính là Calc embed trong Writer, cho phép bạn dùng công thức Calc ngay trong Writer!"

### Outro (30 giây)
"Vậy là bạn đã biết cách chèn bảng biểu, ảnh, và layout phức tạp trong Writer. Bài tiếp theo, mình sẽ hướng dẫn Header, Footer, và Pagination — những tính năng cần thiết cho báo cáo chuyên nghiệp. Like & Subscribe!"

---
*Bài 5: Bảng Biểu, Ảnh Minh Họa & Layout — Giáo Trình OpenOffice Toàn Diện*
