# BÀI 20: Layer, Group & Object Management

---

## 1. STORYTELLING: "Poster 50 Đối Tượng, Click Nhầm Cái Nào?"

Em Hùng — freelancer thiết kế poster sự kiện — kể: "Mình thiết kế poster 50 đối tượng: 10 shapes, 15 text boxes, 12 images, 8 lines, 5 icons. Khi muốn di chuyển 1 shape, mình click nhầm vào text box. Khi muốn sửa màu 1 shape, mình sửa nhầm shape khác. Hoàn toàn lost control!"

Hùng không biết về **Layer** và **Object Management** trong Draw. Layer giúp bạn nhóm objects theo tầng: text ở layer 1, shapes ở layer 2, images ở layer 3. Khi đó, bạn có thể lock layer này, edit layer kia mà không sợ nhầm.

Bài này sẽ hướng dẫn bạn cách quản lý đối tượng phức tạp trong Draw.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Layer, Group & Object Management Trong Draw |
| Đối tượng | Freelancer, Designer |
| Độ khó | ⭐⭐⭐ (Trung bình) |
| Thời gian học | 50 phút |
| Tiên quyết | Bài 19 |
| Từ khóa | Layer, Group, Ungroup, Align, Distribute, Order, Lock, Snap |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **Layer** = Tầng đối tượng (Insert → Layer)
2. **Group** = Nhóm objects (Ctrl+G / Ctrl+Shift+G)
3. **Align** = Căn chỉnh objects (Format → Align)
4. **Order** = Thứ tự lớp (Bring to Front / Send to Back)
5. **Lock** = Khóa layer (View → Layer → Lock)

### ASCII Art: Layer System

```
┌─────────────────────────────────────────────────────────────────┐
│                    LAYER SYSTEM                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  LAYER 4 (Trên cùng): Icons & Decorations                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ⭐  🔵  🟢  ★  ▶                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  LAYER 3: Text Boxes                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  "Tiêu Đề"    "Nội Dung"    "Footer"                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  LAYER 2: Shapes & Graphics                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐             │   │
│  │  │ Rectangle│  │ Ellipse  │  │ Triangle │             │   │
│  │  └──────────┘  └──────────┘  └──────────┘             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  LAYER 1 (Dưới cùng): Background                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ██████████████████████████████████████████████████████│   │
│  │  ██████████████████████████████████████████████████████│   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  → LOCK Layer 1 & 2 → Edit Layer 3 & 4 mà không sợ nhầm     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tạo Layer

```
1. Insert → Layer
2. Tên: "Background" → OK
3. Insert → Layer → Tên: "Shapes"
4. Insert → Layer → Tên: "Text"
5. Insert → Layer → Tên: "Icons"
```

**Di chuyển objects giữa layers:**
```
1. Click object → Right-click → Move to Layer
2. Chọn layer mới
3. Object di chuyển sang layer đó
```

**Lock/Unlock layer:**
```
1. View → Layer → Hiện Layer sidebar
2. Click lock icon 🔒 trên layer cần khóa
3. Object trong layer locked KHÔNG THỂ select/edit
```

### Bài tập 2: Group Objects

```
1. Chọn nhiều objects (Ctrl+Click hoặc Selection Rectangle)
2. Ctrl+G → Group
3. Di chuyển group → Tất cả objects di chuyển cùng
4. Ctrl+Shift+G → Ungroup
```

**Edit object trong group:**
```
1. Double-click group → Enter group
2. Chỉnh sửa object cụ thể
3. Click ra ngoài group → Exit group
```

### Bài tập 3: Align & Distribute

```
1. Chọn nhiều objects
2. Format → Align:
   - Align Left: Căn trái
   - Align Center: Căn giữa
   - Align Right: Căn phải
   - Align Top: Căn trên
   - Align Middle: Căn giữa (dọc)
   - Align Bottom: Căn dưới
3. Format → Distribute:
   - Horizontally: Phân bố đều ngang
   - Vertically: Phân bố đều dọc
```

### Bài tập 4: Order Objects

```
1. Chọn object cần thay đổi thứ tự
2. Right-click → Arrange:
   - Bring to Front: Lên trên cùng
   - Send to Back: Xuống dưới cùng
   - Bring Forward: Lên 1 lớp
   - Send Backward: Xuống 1 lớp
```

### Bài tập 5: Snap & Grid

```
1. View → Grid → Enable Grid
2. View → Snap Lines → Enable Snap
3. Di chuyển object → Tự động snap vào grid/snap lines
4. Precision: Objects căn chính xác theo grid
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Object Management

```
┌─────────────────────────────────────────────────────────────┐
│              OBJECT MANAGEMENT                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  GROUPING:                                                  │
│  Ctrl+G          → Group                                    │
│  Ctrl+Shift+G    → Ungroup                                  │
│  Ctrl+Alt+G      → Enter Group (edit trong group)          │
│  Esc             → Exit Group                               │
│                                                             │
│  ALIGNING:                                                  │
│  Format → Align → Left/Center/Right/Top/Middle/Bottom      │
│  Format → Distribute → Horizontally/Vertically             │
│                                                             │
│  ORDER:                                                     │
│  Right-click → Arrange → Front/Back/Forward/Backward        │
│  Ctrl+Home  → Bring to Front                                │
│  Ctrl+End   → Send to Back                                  │
│                                                             │
│  LAYERS:                                                    │
│  Insert → Layer → Tên layer mới                            │
│  Lock: 🔒 Object không thể edit                            │
│  Visible: 👁 Object hiển thị/ẩn                            │
│  Printable: 🖨 Object in/không in                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn thiết kế poster 50 objects, click nhầm cái này, sửa nhầm cái kia? Hoàn toàn lost control! Hôm nay mình sẽ hướng dẫn Layer, Group, và Object Management — cách quản lý poster phức tạp."

### Concept (2 phút)
- Layer: Tầng objects (lock, hide, print)
- Group: Ctrl+G nhóm objects
- Align: Căn chỉnh objects
- Order: Bring to Front / Send to Back
- Snap: Căn grid tự động

### Live Demo (3 phút)
1. Tạo 4 layers: Background, Shapes, Text, Icons
2. Thêm objects vào mỗi layer
3. Lock layer Background → Edit layer Text
4. Group shapes → Align → Distribute
5. Snap to grid

### Pro-Tip (30 giây)
"Mẹo: Luôn lock layer Background khi thiết kế. Khi đó, bạn không sợ click nhầm background khi đang edit objects phía trên. Đây là thói quen tốt mà mọi designer cần có!"

### Outro (30 giây)
"Bài tiếp theo — bài cuối cùng về Draw — mình sẽ hướng dẫn Design Poster & Infographic thực tế. Like & Subscribe!"

---
*Bài 20: Layer, Group & Object Management — Giáo Trình OpenOffice Toàn Diện*
