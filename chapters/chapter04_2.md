# BÀI 16: Template & Master Slide

---

## 1. STORYTELLING: "20 Slide, Mỗi Slide Một Kiểu Design"

Em Phương — nhân viên marketing tại công ty du lịch — kể: "Mình tạo 20 slide giới thiệu tour du lịch. Slide 1: nền xanh, title Arial. Slide 2: nền trắng, title Times New Roman. Slide 3: nền ảnh, title Calibri. Slide 4: nền đen, title Verdana. Kết quả? 20 slide như 20 người khác nhau tạo, không unified design!"

Phương không biết về **Master Slide** — slide gốc chứa design chung cho tất cả slide. Khi bạn thay đổi Master Slide, TẤT CẢ slide sử dụng master đó sẽ tự động cập nhật.

Bài này sẽ hướng dẫn bạn cách dùng **Template** và **Master Slide** trong Impress.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Template & Master Slide Trong Impress |
| Đối tượng | Nhân viên marketing, Thiết kế presentation |
| Độ khó | ⭐⭐⭐ (Trung bình) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 15 |
| Từ khóa | Template, Master Slide, Slide Design, Background, Placeholder, Theme |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Master Slide** = Slide gốc chứa design chung (background, font, placeholder)
2. **Template** = File .otp chứa Master Slide + layout + design
3. **Placeholder** = Vùng预留 cho title, content, image, footer
4. **Background** = Màu nền hoặc gradient cho master slide
5. **Theme** = Bộ màu + font phối hợp

### ASCII Art: Master Slide System

```
┌─────────────────────────────────────────────────────────────────┐
│                    MASTER SLIDE SYSTEM                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  MASTER SLIDE (Slide Gốc):                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │  LOGO COMPANY          [DATE PLACEHOLDER]      │   │   │
│  │  ├─────────────────────────────────────────────────┤   │   │
│  │  │                                                 │   │   │
│  │  │  TITLE PLACEHOLDER                              │   │   │
│  │  │  ─────────────────                              │   │   │
│  │  │  CONTENT PLACEHOLDER                            │   │   │
│  │  │                                                 │   │   │
│  │  │                                                 │   │   │
│  │  ├─────────────────────────────────────────────────┤   │   │
│  │  │  FOOTER: Company Name          Page Number      │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  │                                                         │   │
│  │  → DESIGN CHUNG CHO TẤT CẢ SLIDE                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  SLIDES SỬ DỤNG MASTER:                                        │
│  ┌──────────────┬──────────────┬──────────────┐                │
│  │ Slide 1      │ Slide 2      │ Slide 3      │                │
│  │ [Logo]       │ [Logo]       │ [Logo]       │                │
│  │ Title 1      │ Title 2      │ Title 3      │                │
│  │ Content...   │ Content...   │ Content...   │                │
│  │ [Footer]     │ [Footer]     │ [Footer]     │                │
│  └──────────────┴──────────────┴──────────────┘                │
│  → TẤT CẢ CÙNG DESIGN, CÙNG FONT, CÙNG MÀU                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Sửa Master Slide

```
1. View → Master Slide (hoặc Template → Edit Master Slide)
2. Chọn master slide hiện tại
3. Sửa background:
   - Right-click slide → Slide Properties → Background
   - Color: Dark Blue gradient
4. Sửa title placeholder:
   - Click title → Format → Character
   - Font: Arial, 36pt, White, Bold
5. Sửa content placeholder:
   - Click content → Format → Character
   - Font: Arial, 20pt, White
6. Thêm logo:
   - Insert → Image → Chọn logo
   - Position: Top-left corner
7. Close Master View → Quay lại presentation
```

### Bài tập 2: Tạo Template Mới

```
1. Tạo presentation mới
2. View → Master Slide
3. Tạo 3 master slides:
   - Master 1: Title Slide (nền gradient xanh)
   - Master 2: Content Slide (nền trắng, header xanh)
   - Master 3: Image Slide (nền ảnh)
4. Đặt tên cho mỗi master
5. File → Templates → Save As Template
6. Template Name: "Marketing Template 2026"
7. Save
```

### Bài tập 3: Áp Dụng Template

```
1. File → New → Templates and Documents
2. Chọn "Marketing Template 2026"
3. Open → Presentation mới với template
4. Thêm slide → Chọn layout từ template
5. Tất cả slide có design consistent!
```

### Bài tập 4: Tạo Slide Template Cho Công Ty

**Tạo template với:**
```
1. Master Slide 1: "Title Slide"
   - Background: Dark Blue (#0E2841)
   - Title: White, 44pt, Bold
   - Subtitle: Light Gray, 24pt

2. Master Slide 2: "Content Slide"
   - Background: White
   - Header bar: Dark Blue, height 2cm
   - Title: Dark Blue, 32pt
   - Content: Dark Gray, 20pt
   - Footer: Company Name + Page Number

3. Master Slide 3: "Section Divider"
   - Background: Accent Orange (#E97132)
   - Title: White, 40pt, Bold
   - No content area
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Master Slide vs Regular Slide

```
┌──────────────────────┬───────────────────────────────────────┐
│ MASTER SLIDE         │ REGULAR SLIDE                         │
├──────────────────────┼───────────────────────────────────────┤
│ Slide gốc            │ Slide sử dụng                        │
│ Design chung         │ Nội dung riêng                       │
│ Placeholder (title,  │ Điền nội dung vào placeholder        │
│ content, footer)     │                                       │
│ Thay đổi → cập nhật │ Chỉ thay đổi slide hiện tại          │
│ tất cả slide         │                                       │
└──────────────────────┴───────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Tạo Master Slide TRƯỚC khi tạo nội dung
  → Đặt placeholder cho title, content, footer
  → Dùng 2-3 master slides (title, content, image)
  → Logo ở vị trí consistent trên mỗi slide
  → Lưu thành template (.otp) để tái sử dụng

❌ KHÔNG nên:
  → Tạo slide "độc lập" không dùng master
  → Format thủ công từng slide thay vì dùng master
  → Quá nhiều master slides (>5)
  → Bỏ qua footer và page number
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn tạo 20 slide, mỗi slide một kiểu design? Slide 1 nền xanh, slide 2 nền trắng, slide 3 nền đen? Đủ rồi! Hôm nay mình sẽ hướng dẫn Master Slide — slide gốc chứa design chung cho tất cả slide. Thay đổi 1 lần, cập nhật 20 slide!"

### Concept (2 phút)
- Master Slide: Slide gốc chứa design chung
- Placeholder: Vùng预留 cho title, content, footer
- Background: Màu nền hoặc gradient
- Template: File .otp tái sử dụng
- Consistency: Tất cả slide cùng design

### Live Demo (4 phút)
1. View → Master Slide → Sửa background
2. Sửa title placeholder: font, size, color
3. Thêm logo vào master
4. Tạo 3 master slides (title, content, section)
5. Save as template → Tạo presentation mới

### Pro-Tip (30 giây)
"Mẹo: Luôn tạo Master Slide TRƯỚC khi bắt đầu tạo nội dung. Nhiều người tạo 20 slide rồi mới phát hiện cần thay đổi design — khi đó phải sửa từng slide. Master Slide giúp bạn tránh vấn đề này!"

### Outro (30 giây)
"Vậy là bạn đã biết dùng Template & Master Slide. Từ giờ, mỗi lần tạo presentation mới, bạn chỉ cần mở template — mọi design đã sẵn sàng. Bài tiếp theo, mình sẽ hướng dẫn Animation & Transition. Like & Subscribe!"

---
*Bài 16: Template & Master Slide — Giáo Trình OpenOffice Toàn Diện*
