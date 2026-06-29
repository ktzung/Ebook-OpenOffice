# Bài 1.10: Chèn, định dạng Hình ảnh (Wrap text) và vẽ Sơ đồ (Draw Functions)

---

## PHẦN A: STORYTELLING

### "Báo cáo có ảnh, nhưng text không bọc quanh — nhìn xấu!"

Em Hằng — nhân viên phòng Marketing — chèn ảnh logo vào báo cáo 20 trang. Ảnh to, che hết 3 dòng text. Chị cố resize ảnh nhỏ lại nhưng text vẫn đứng yên, không bọc quanh ảnh.

Một đồng nghiệp hướng dẫn: "Em cần dùng **Wrap Text** — tính năng giúp text bọc quanh ảnh. Có nhiều kiểu: Parallel (bọc 2 bên), Optimal (bọc tối ưu), Through (xuyên qua)..."

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Ảnh che text, text không bọc quanh |
| **Prerequisites** | Bài 1.1-1.9 |
| **Outcomes** | Chèn ảnh, resize, Wrap Text, Anchor, vẽ Sơ đồ với Draw Functions |

### Anchor Types & Wrap Styles

```
┌─────────────────────────────────────────────────────────────┐
│           ANCHOR TYPES & WRAP STYLES                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ANCHOR TYPES:                                              │
│  → As Character: Ảnh nằm trong dòng text                  │
│  → To Paragraph: Ảnh neo vào đoạn văn                    │
│  → To Page: Ảnh cố định vị trí trên trang                │
│                                                             │
│  WRAP STYLES:                                               │
│  → None: Text dừng trước và sau ảnh                      │
│  → Parallel: Text bọc quanh 2 bên ảnh                    │
│  → Optimal: Text bọc quanh, khoảng cách tối ưu           │
│  → Through: Text xuyên qua khoảng trống ảnh              │
│                                                             │
│  VÍ DỤ:                                                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Đây là văn bản trước ảnh.                          │   │
│  │  ┌─────────────┐                                     │   │
│  │  │   🖼️ ẢNH    │  Text bọc quanh 2 bên             │   │
│  │  │             │  theo kiểu Parallel                │   │
│  │  └─────────────┘                                     │   │
│  │  Đây là văn bản sau ảnh.                            │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Insert Image | Insert → Image | — |
| Wrap Text | Right-click → Wrap | — |
| Anchor | Right-click → Anchor | — |
| Position & Size | Right-click → Position and Size | `F4` |
| Draw Functions | View → Toolbars → Drawing | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Chèn ảnh**

```
1. Insert → Image
2. Chọn file ảnh từ máy tính
3. Ảnh xuất hiện trong document
```

**Bước 2: Resize ảnh giữ tỷ lệ**

```
1. Click vào ảnh → Hiện 8 handle
2. Kéo CORNER handle (góc) → Resize giữ tỷ lệ
3. HOẶC: Right-click → Position and Size → Tab "Position"
   - Width: 8cm
   - Height: auto (giữ tỷ lệ)
```

**Bước 3: Wrap Text — Bọc text quanh ảnh**

```
1. Right-click ảnh → Wrap → Parallel
2. Text tự động bọc quanh 2 bên ảnh
3. Thử: Right-click → Wrap → Optimal
   → Text bọc tối ưu, khoảng cách đẹp hơn
```

**Bước 4: Anchor — Đặt vị trí ảnh**

```
1. Right-click ảnh → Anchor → To Paragraph
2. Ảnh neo vào đoạn văn
3. Khi di chuyển đoạn, ảnh di chuyển theo
```

**Bước 5: Vẽ Sơ đồ với Draw Functions**

```
1. View → Toolbars → Drawing
2. Hiện Drawing toolbar ở dưới
3. Click Rectangle → Vẽ hình chữ nhật
4. Click Ellipse → Vẽ hình tròn
5. Click Lines → Vẽ mũi tên
6. Group: Ctrl+G
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         CHÈN ẢNH & WRAP TEXT                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ANCHOR:        To Paragraph (khuyến nghị)                │
│  WRAP:          Parallel hoặc Optimal                     │
│  RESIZE:        Kéo corner handle (giữ tỷ lệ)             │
│  POSITION:      Right-click → Position and Size (F4)      │
│                                                             │
│  ⚠️ KHÔNG kéo edge handle (bị méo!)                      │
│  ✅ LUÔN resize giữ tỷ lệ bằng corner handle              │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Để resize ảnh giữ tỷ lệ, **LUÔN** kéo **corner handle** (góc), **KHÔNG BAO GIỜ** kéo **edge handle** (cạnh). Edge handle sẽ làm ảnh bị méo!

### 📋 CheatSheet Phím tắt Bài 1.10

| Phím tắt | Hành động |
|---|---|
| `Insert → Image` | Chèn ảnh |
| `F4` | Position and Size |
| `Ctrl+G` | Group objects |
| `Ctrl+Shift+G` | Ungroup |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn chèn ảnh vào báo cáo, text không bọc quanh? Ảnh bị méo khi resize? Hôm nay mình sẽ hướng dẫn Wrap Text và Draw Functions trong Writer."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Insert → Image | "Chèn ảnh vào document" |
| 0:50 | Kéo corner handle | "Resize giữ tỷ lệ bằng corner handle" |
| 1:10 | Right-click → Wrap → Parallel | "Wrap Text — bọc text quanh ảnh" |
| 1:30 | Right-click → Anchor → To Paragraph | "Anchor ảnh vào paragraph" |
| 1:50 | Drawing toolbar → Rectangle, Arrow | "Vẽ sơ đồ với Draw Functions" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Làm việc với Tables** — tùy chỉnh viền, trộn ô. Like & Subscribe!"

---
*Bài 1.10: Hình ảnh & Draw Functions — ROADMAP OpenOffice*
