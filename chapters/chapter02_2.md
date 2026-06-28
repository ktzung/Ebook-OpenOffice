# BÀI 4: Style & Template Trong Writer

---

## 1. STORYTELLING: "Luận Văn 100 Trang, Thay Font Phải Làm Lại Từ Đầu?"

Em Phong — sinh viên năm 4 Đại học Bách Khoa — kể: "Em viết luận văn tốt nghiệp. Thầy hướng dẫn bảo: 'Thay font Times New Roman size 12, tiêu đề Arial size 14, canh lề 1.3cm trái, 1cm phải, dòng 1.5.' Em format xong, 100 trang, đẹp lắm. 2 tuần sau, thầy bảo: 'Thay font sang Times New Roman size 11, dòng 2.0.' Em ngồi format lại từng trang... 3 ngày trời!"

Phong không biết về Styles và Templates. Nếu biết, em chỉ cần thay Style "Heading 1" và "Text Body" — toàn bộ 100 trang sẽ tự động cập nhật trong 5 phút.

Bài này sẽ hướng dẫn bạn cách dùng **Styles** và **Templates** trong Writer — "vũ khí bí mật" để quản lý định dạng hiệu quả.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Style & Template Trong Writer |
| Đối tượng | Sinh viên, Nhân viên văn phòng |
| Độ khó | ⭐⭐ (Cơ bản) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 3 |
| Từ khóa | Paragraph Styles, Character Styles, List Styles, Frame Styles, Template, Load Styles |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **4 Loại Styles**: Paragraph, Character, Frame, Page, List
2. **Styles Sidebar** (F11): Quản lý và áp dụng styles
3. **Template**: Lưu sẵn định dạng → Tạo document mới từ template
4. **Load Styles**: Import styles từ document khác
5. **Update Style**: Thay đổi style → Tự động cập nhật tất cả document

### ASCII Art: Styles System

```
┌─────────────────────────────────────────────────────────────────┐
│                    STYLES SYSTEM                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  4 LOẠI STYLES:                                                │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. PARAGRAPH STYLES                                    │   │
│  │  → Định dạng TOÀN BỘ đoạn văn                          │   │
│  │  → Heading 1, Heading 2, Text Body, Default...          │   │
│  │  → F11 → First icon (¶)                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  2. CHARACTER STYLES                                    │   │
│  │  → Định dạng TỪNG CHỮ trong đoạn                      │   │
│  │  → Emphasis, Strong, Source Text, Numbering...          │   │
│  │  → F11 → Second icon (A)                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  3. FRAME STYLES                                       │   │
│  │  → Định dạng khung (frame) chứa ảnh/text box          │   │
│  │  → Contents, Graphics, OLE...                          │   │
│  │  → F11 → Third icon                                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  4. PAGE STYLES                                        │   │
│  │  → Định dạng TRANG (lề, header, footer, background)   │   │
│  │  → Default Style, First Page, Left Page, Right Page    │   │
│  │  → F11 → Fourth icon                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TEMPLATE:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Document Template (.ott)                              │   │
│  │  → Chứa Styles + Layout + Text mẫu                    │   │
│  │  → File → Templates → Save As Template                 │   │
│  │  → File → New → Templates → Chọn template             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Khám Phá Styles Sidebar

```
1. Nhấn F11 → Hiện Styles Sidebar
2. Nhấn từng icon để xem 4 loại Styles
3. Double-click "Heading 1" → Áp dụng cho tiêu đề
4. Double-click "Text Body" → Áp dụng cho đoạn văn
5. Right-click style → Modify → Thay đổi font/size/color
```

### Bài tập 2: Tạo Custom Paragraph Style

**Tạo style "Báo Cáo Heading":**
```
1. F11 → Paragraph Styles
2. Right-click空白 → New
3. Name: "Bao Cao Heading"
4. Tab "Organizer":
   - Category: Custom Styles
   - Based on: Heading 1
5. Tab "Font":
   - Font: Arial | Size: 14 | Bold: ✅
   - Font Color: Dark Blue
6. Tab "Indents & Spacing":
   - Space Before: 0.5cm
   - Space After: 0.3cm
7. OK
```

**Tạo style "Báo Cáo Body":**
```
1. F11 → Paragraph Styles → Right-click → New
2. Name: "Bao Cao Body"
3. Based on: Text Body
4. Tab "Font":
   - Font: Times New Roman | Size: 12
5. Tab "Indents & Spacing":
   - Line Spacing: 1.5 lines
   - First Line: 1.27cm (indent đầu dòng)
6. Tab "Alignment":
   - Justified ✅
7. OK
```

**Áp dụng Styles:**
```
1. Gõ tiêu đề → F11 → Double-click "Bao Cao Heading"
2. Gõ đoạn văn → F11 → Double-click "Bao Cao Body"
3. Thêm nhiều đoạn → Áp dụng style tương ứng
4. Thay đổi style → Right-click → Modify → Thay font/size
5. Quan sát: TẤT CẢ đoạn dùng style đó tự động cập nhật!
```

### Bài tập 3: Tạo Template

**Bước 1: Tạo document mẫu**
```
1. Tạo document mới
2. Định dạng: Heading 1, Heading 2, Text Body
3. Thêm header: "Báo Cáo [Tên Công Ty]"
4. Thêm footer: "Trang [Số trang]"
5. Thêm logo công ty (nếu có)
```

**Bước 2: Lưu thành Template**
```
1. File → Templates → Save As Template
2. Template Name: "Bao Cao Cong Ty ABC"
3. Category: "My Templates"
4. Tích: "Save as default template" (nếu muốn)
5. Save
```

**Bước 3: Dùng Template để tạo document mới**
```
1. File → New → Templates and Documents
2. Tab "Templates" → Chọn "My Templates"
3. Chọn "Bao Cao Cong Ty ABC"
4. Open
5. Writer mở document mới với sẵn định dạng!
```

### Bài tập 4: Import Styles Từ Document Khác

```
1. File → Styles → Load Styles
2. Chọn file: "MauBaoCao.odt"
3. Tích chọn: "Replace existing styles"
4. OK
5. Tất cả styles từ file mẫu được import vào document hiện tại
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Template Management

```
┌─────────────────────────────────────────────────────────────┐
│              QUẢN LÝ TEMPLATE                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TẠO TEMPLATE:                                              │
│  File → Templates → Save As Template                        │
│  → Đặt tên → Chọn category → Save                          │
│                                                             │
│  DÙNG TEMPLATE:                                             │
│  File → New → Templates and Documents                       │
│  → Chọn template → Open                                     │
│                                                             │
│  QUẢN LÝ TEMPLATE:                                          │
│  File → Templates → Organize                                │
│  → Copy, Delete, Rename templates                           │
│                                                             │
│  CẬP NHẬT TEMPLATE:                                         │
│  File → Templates → Save As Template                        │
│  → Ghi đè template cũ                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Tạo Style cho mỗi loại nội dung (tiêu đề, đoạn, ghi chú)
  → Lưu Template cho các loại document thường dùng
  → Dùng "Based on" để kế thừa Style
  → Cập nhật Style thay vì format thủ công
  → Backup Template định kỳ

❌ KHÔNG nên:
  → Tạo quá nhiều Style (5-10 Style là đủ)
  → Dùng Style "Default" cho mọi thứ
  → Bỏ qua việc tạo Template
  → Format thủ công thay vì dùng Style
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn viết luận văn 100 trang, thầy bảo đổi font. Bạn ngồi format lại từ đầu? Đủ rồi! Hôm nay mình sẽ hướng dẫn bạn Styles & Templates — hai tính năng mạnh nhất trong Writer sẽ giúp bạn quản lý định dạng trong 5 phút thay vì 3 ngày."

### Concept (2 phút)
- 4 loại Styles: Paragraph, Character, Frame, Page
- Styles Sidebar (F11): Quản lý và áp dụng
- Tạo Custom Style: Right-click → New → Set properties
- Template: Lưu document mẫu → Tạo mới từ template
- Update Style: Thay đổi 1 lần → Cập nhật tất cả

### Live Demo (4 phút)
1. Mở Writer → F11 → Hiện Styles Sidebar
2. Double-click "Heading 1" → Áp dụng cho tiêu đề
3. Tạo Custom Style: "Bao Cao Heading" → Arial 14 Bold
4. Tạo Custom Style: "Bao Cao Body" → TNR 12, dòng 1.5
5. Áp dụng cho 5-6 đoạn → Thay đổi Style → Tự động cập nhật
6. Lưu Template: File → Templates → Save As Template
7. Tạo document mới từ Template

### Pro-Tip (30 giây)
"Mẹo: Khi tạo Style mới, luôn đặt 'Based on' là style đã có. Ví dụ: 'My Heading' Based on 'Heading 1'. Khi đó, 'My Heading' sẽ kế thừa tất cả thuộc tính từ 'Heading 1' — bạn chỉ cần thay đổi những gì khác. Đây là cách OOP áp dụng cho Styles!"

### Outro (30 giây)
"Vậy là bạn đã biết dùng Styles & Templates trong Writer. Từ giờ, mỗi lần cần làm báo cáo mới, bạn chỉ cần mở Template — mọi định dạng đã sẵn sàng. Bài tiếp theo, mình sẽ hướng dẫn chèn bảng biểu, ảnh minh họa, và layout phức tạp. Like & Subscribe!"

---
*Bài 4: Style & Template Trong Writer — Giáo Trình OpenOffice Toàn Diện*
