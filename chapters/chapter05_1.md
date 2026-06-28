# BÀI 19: Draw Cơ Bản — Shapes & Lines

---

## 1. STORYTELLING: "Poster 20×30cm, Dùng Word Vẽ Hoàn Toàn Bị Vỡ"

Em Cúc — nhân viên design tại công ty in ấn — kể: "Sếp giao em làm poster 20×30cm. Em dùng Word để vẽ: chèn shape, chèn ảnh, thêm text. Kết quả? Poster in ra bị vỡ pixels, hình ảnh mờ, text không sắc nét. Sếp nói: 'Sao không dùng Draw? Draw vẽ vector — phóng to bao nhiêu cũng không vỡ!'"

Cúc không biết Draw — ứng dụng vẽ vector trong OpenOffice. Khác với Word (xử lý bitmap), Draw xử lý **vector** — phóng to vô hạn mà không vỡ.

Bài này sẽ hướng dẫn bạn cách dùng Draw để tạo hình vẽ, poster, và infographic.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Draw Cơ Bản — Shapes & Lines |
| Đối tượng | Nhân viên design, Marketing |
| Độ khó | ⭐⭐ (Cơ bản) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 1, 2 |
| Từ khóa | Vector, Shape, Line, Rectangle, Ellipse, Polygon, Connector, Group |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **Draw** = Ứng dụng vẽ vector (phóng to không vỡ)
2. **Shapes** = Insert → Basic Shapes / Symbols / Stars
3. **Lines** = Insert → Line / Arrow / Curve
4. **Connectors** = Dùng nối shapes trong flowchart
5. **Group** = Chọn nhiều đối tượng → Ctrl+G để nhóm

### ASCII Art: Draw Interface

```
┌─────────────────────────────────────────────────────────────────┐
│                    DRAW INTERFACE                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  TOOLBAR:                                               │   │
│  │  [Select] [Zoom] [Line] [Rectangle] [Ellipse]          │   │
│  │  [Polygon] [Star] [Connector] [Text] [Image]           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │         ┌──────────┐      ┌──────────┐                │   │
│  │         │ Rectangle│──────│ Ellipse  │                │   │
│  │         └──────────┘      └──────────┘                │   │
│  │              │                    │                     │   │
│  │              └────────┬───────────┘                     │   │
│  │                       │                                 │   │
│  │                  ┌──────────┐                           │   │
│  │                  │  Star    │                           │   │
│  │                  └──────────┘                           │   │
│  │                                                         │   │
│  │              CANVAS (Bản vẽ)                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  VECTOR vs BITMAP:                                             │
│  ┌──────────────────────┬──────────────────────────────────┐  │
│  │ Vector (Draw)        │ Bitmap (Word/Paint)              │  │
│  │ ✅ Phóng to không vỡ │ ❌ Phóng to bị vỡ pixels       │  │
│  │ ✅ File nhỏ          │ ❌ File lớn                     │  │
│  │ ✅ Sửa dễ dàng      │ ❌ Sửa khó                     │  │
│  │ ✅ Xuất SVG/PDF      │ ❌ Chỉ PNG/JPEG                │  │
│  └──────────────────────┴──────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Vẽ Basic Shapes

```
1. Mở Draw
2. Click Rectangle tool → Kéo rectangle trên canvas
3. Right-click → Area:
   - Color: Light Blue
   - Border: 2pt Solid Dark Blue
4. Click Ellipse tool → Kéo ellipse
5. Right-click → Area:
   - Color: Light Green
   - Border: 2pt Solid Dark Green
```

### Bài tập 2: Vẽ Lines & Arrows

```
1. Click Line tool → Vẽ line ngang
2. Right-click → Line:
   - Width: 2pt
   - Color: Dark Gray
   - Style: Solid
3. Vẽ arrow:
   - Click Arrow tool
   - Kéo arrow từ trái sang phải
4. Vẽ curve:
   - Click Curve tool
   - Click điểm 1 → Click điểm 2 → Double-click điểm 3
```

### Bài tập 3: Tạo Flowchart

```
1. Vẽ 3 rectangles: "Input", "Process", "Output"
2. Click Connector tool → Nối rectangles:
   - Input → Process (arrow)
   - Process → Output (arrow)
3. Thêm text vào mỗi rectangle:
   - Double-click rectangle → Gõ text
   - Format: Arial, 14pt, Bold, Center
4. Group tất cả: Ctrl+A → Ctrl+G
```

### Bài tập 4: Tạo Simple Logo

```
1. Vẽ 2 circles (đồng tâm) → Color: Dark Blue + White
2. Vẽ star 5 cánh ở center → Color: Gold
3. Thêm text: Company Name → Arial, 24pt, Bold
4. Group tất cả: Ctrl+G
5. Export: File → Export → PNG, SVG, PDF
```

### Bài tập 5: Import Image & Trace

```
1. Insert → Image → Chọn file ảnh
2.右-click → Convert to Bitmap (nếu cần)
3. Hoặc: Right-click → Break → Tách ảnh thành các phần
4. Sửa đổi từng phần riêng biệt
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Draw Tools

```
┌─────────────────────────────────────────────────────────────┐
│              DRAW TOOLS                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BASIC SHAPES:     │  ARROWS & CONNECTORS:                 │
│  → Rectangle       │  → Straight Arrow                     │
│  → Ellipse         │  → Curved Arrow                       │
│  → Triangle        │  → Connector (nối shapes)            │
│  → Diamond         │  → Dimension Line                     │
│  → Polygon         │                                        │
│                    │  TEXT:                                 │
│  STARS & BANNERS:  │  → Text Box (Insert → Text)          │
│  → 4-point Star    │  → Font, Size, Color                  │
│  → 5-point Star    │  → Rotation                           │
│  → 8-point Star    │                                        │
│  → Banner          │  GROUPING:                             │
│                    │  → Ctrl+G: Group                       │
│  SYMBOLS:          │  → Ctrl+Shift+G: Ungroup              │
│  → Cross           │  → Ctrl+Alt+G: Enter Group            │
│  → Heart           │                                        │
│  → Lightbulb       │  ORDER:                                │
│                    │  → Bring to Front                      │
│                    │  → Send to Back                        │
│                    │  → Bring Forward                       │
│                    │  → Send Backward                       │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Dùng Draw cho poster, logo, flowchart
  → Group objects sau khi thiết kế xong
  → Export SVG/PDF cho file vector
  → Dùng Align tools để căn chỉnh chính xác
  → Dùng Grid (View → Grid) để vẽ chính xác

❌ KHÔNG nên:
  → Dùng Word để vẽ hình phức tạp
  → Không group objects (sẽ bị lệch khi di chuyển)
  → Bỏ qua việc export file vector
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn dùng Word vẽ poster 20×30cm, in ra bị vỡ pixels? Đủ rồi! Hôm nay mình sẽ hướng dẫn Draw — ứng dụng vẽ VECTOR trong OpenOffice. Phóng to bao nhiêu cũng không vỡ!"

### Concept (2 phút)
- Draw = Vector graphics (phóng to không vỡ)
- Shapes: Rectangle, Ellipse, Star, Polygon
- Lines: Straight, Arrow, Curve, Connector
- Group: Ctrl+G nhóm objects
- Export: SVG, PDF, PNG

### Live Demo (4 phút)
1. Vẽ rectangle + ellipse → Fill color + Border
2. Vẽ arrows connecting shapes
3. Tạo flowchart 3 boxes + 2 arrows
4. Thêm text → Format font
5. Group all → Export PDF

### Pro-Tip (30 giây)
"Mẹo: Khi cần vẽ flowchart, dùng Connector tool thay vì Line tool. Connector tự động nối shapes và giữ kết nối khi bạn di chuyển shapes. Rất tiện lợi!"

### Outro (30 giây)
"Vậy là bạn đã biết vẽ shapes và lines trong Draw. Bài tiếp theo, mình sẽ hướng dẫn Layer, Group & Object Management — cách quản lý đối tượng phức tạp. Like & Subscribe!"

---
*Bài 19: Draw Cơ Bản — Giáo Trình OpenOffice Toàn Diện*
