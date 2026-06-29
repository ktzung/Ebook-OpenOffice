# Bài 3.2: Master Pages (Slide Master) — Thiết kế 1 lần, áp dụng toàn bộ

---

## PHẦN A: STORYTELLING

### "20 slide, mỗi slide 1 kiểu design — khách hàng nói: 'Không unified!'"

Em Phương — nhân viên marketing — tạo 20 slide giới thiệu sản phẩm. Slide 1: nền xanh, title Arial. Slide 2: nền trắng, title Times New Roman. Slide 3: nền đen, title Calibri. Kết quả? 20 slide như 20 người khác nhau tạo!

Giải pháp: **Master Pages (Slide Master)** — slide gốc chứa design chung. Thay đổi 1 lần = cập nhật TẤT CẢ.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | 20 slide mỗi slide 1 kiểu design |
| **Prerequisites** | Bài 3.1 |
| **Outcomes** | Tạo/edit Master Pages, áp dụng design nhất quán |

### Master Pages

```
┌─────────────────────────────────────────────────────────────┐
│           MASTER PAGES (SLIDE MASTER)                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  MASTER PAGE: Slide gốc chứa design chung                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  ┌─────────────────────────────────────────────┐   │   │
│  │  │  LOGO           [DATE PLACEHOLDER]         │   │   │
│  │  ├─────────────────────────────────────────────┤   │   │
│  │  │  TITLE PLACEHOLDER                          │   │   │
│  │  │  ─────────────────                          │   │   │
│  │  │  CONTENT PLACEHOLDER                        │   │   │
│  │  │                                             │   │   │
│  │  ├─────────────────────────────────────────────┤   │   │
│  │  │  FOOTER: Company Name          Page Number  │   │   │
│  │  └─────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  SLIDES SỬ DỤNG MASTER:                                     │
│  ┌──────────┬──────────┬──────────┐                        │
│  │ Slide 1  │ Slide 2  │ Slide 3  │                        │
│  │ [Logo]   │ [Logo]   │ [Logo]   │                        │
│  │ Title    │ Title    │ Title    │                        │
│  │ Content  │ Content  │ Content  │                        │
│  │ [Footer] │ [Footer] │ [Footer] │                        │
│  └──────────┴──────────┴──────────┘                        │
│  → TẤT CẢ CÙNG DESIGN!                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Edit Master | View → Master Slide | — |
| Close Master | View → Normal | — |
| Insert Placeholder | Master toolbar → Insert Placeholder | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Mở Master View**

```
1. View → Master Slide
2. Hiện slide master
3. Chỉ có 1 slide: Title + Content placeholders
```

**Bước 2: Sửa Background**

```
1. Right-click slide → Slide Properties → Background
2. Color: Dark Blue gradient
3. OK
```

**Bước 3: Thêm Logo**

```
1. Insert → Image → Chọn logo
2. Position: Top-left corner
3. Size: 3cm × 1cm
```

**Bước 4: Sửa Placeholder**

```
1. Click title placeholder
2. Format → Character: Arial 36pt Bold White
3. Click content placeholder
4. Format → Character: Arial 20pt White
```

**Bước 5: Đóng Master View**

```
1. View → Normal
2. Tất cả slide tự động cập nhật design!
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         MASTER PAGES CHEAT SHEET                            │
├─────────────────────────────────────────────────────────────┤
│  EDIT MASTER:     View → Master Slide                      │
│  CLOSE MASTER:    View → Normal                            │
│  ADD LOGO:        Insert → Image trong Master              │
│  PLACEHOLDER:     Click placeholder → Format               │
│  BACKGROUND:      Right-click → Slide Properties → Color   │
│                                                             │
│  ✅ Tạo Master TRƯỚC khi tạo nội dung                     │
│  ✅ Đặt placeholder cho title, content, footer            │
│  ✅ Logo ở vị trí consistent trên mỗi slide               │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Luôn tạo Master Page TRƯỚC khi bắt đầu tạo nội dung. Nhiều người tạo 20 slide rồi mới phát hiện cần thay đổi design — khi đó phải sửa từng slide!

### 📋 CheatSheet Phím tắt Bài 3.2

| Phím tắt | Hành động |
|---|---|
| `View → Master Slide` | Chỉnh sửa Master |
| `View → Normal` | Quay lại chế độ bình thường |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "20 slide, mỗi slide 1 kiểu design? Đủ rồi! Hôm nay mình sẽ hướng dẫn **Master Pages** — thiết kế 1 lần, áp dụng toàn bộ!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | View → Master Slide | "Mở Master View" |
| 0:50 | Sửa Background | "Đặt background chung" |
| 1:10 | Insert Logo | "Thêm logo" |
| 1:30 | Sửa Placeholder | "Format title/content" |
| 1:50 | View → Normal | "Quay lại — tất cả cập nhật!" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Chèn Hình ảnh, Vector, Audio, Video**. Like & Subscribe!"

---
*Bài 3.2: Master Pages — ROADMAP OpenOffice*
