# BÀI 28: Template & Extension Manager

---

## 1. STORYTELLING: "20 Công Ty, Mỗi Công Ty Một Template"

Em Hà — freelancer thiết kế template cho doanh nghiệp — kể: "Mình tạo 20 template cho 20 công ty khách hàng. Mỗi template gồm: Writer template cho hợp đồng, Calc template cho báo cáo tài chính, Impress template cho presentation. Tổng 60 template. Khách hàng hỏi: 'Làm sao cài template vào OpenOffice?' Mình gửi hướng dẫn 5 trang, khách hàng nói: 'Khó quá, thôi dùng Word!'"

Hà cần cách đơn giản hơn để phân phối template: **Extension Manager** — công cụ cài đặt extension và template cho OpenOffice.

Bài này sẽ hướng dẫn bạn cách tạo **Template** và quản lý bằng **Extension Manager**.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Template & Extension Manager Trong OpenOffice |
| Đối tượng | Freelancer, Developer, Quản lý IT |
| Độ khó | ⭐⭐⭐⭐ (Nâng cao) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 4 (Template Writer) |
| From khóa | Template, Extension, OXT, Package Manager, Add-in |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **Template** = File mẫu chứa định dạng sẵn (.ott, .ots, .otp)
2. **Extension** = Add-on cài thêm tính năng (.oxt)
3. **Extension Manager** = Tools → Extension Manager
4. **Package** = Bundle template + macro + config
5. **My Templates** = Thư mục chứa template của bạn

### ASCII Art: Template & Extension System

```
┌─────────────────────────────────────────────────────────────────┐
│              TEMPLATE & EXTENSION SYSTEM                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TEMPLATES:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  File → Templates → Save As Template                   │   │
│  │  → Lưu document hiện tại thành template               │   │
│  │                                                         │   │
│  │  File → Templates → Organize                           │   │
│  │  → Quản lý templates: Copy, Delete, Rename            │   │
│  │                                                         │   │
│  │  File → New → Templates and Documents                  │   │
│  │  → Tạo document mới từ template                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EXTENSIONS:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Tools → Extension Manager                             │   │
│  │  → Cài đặt: Add → Chọn file .oxt                     │   │
│  │  → Quản lý: Enable/Disable/Remove                     │   │
│  │  → Cập nhật: Check for updates                        │   │
│  │                                                         │   │
│  │  EXTENSION TYPES:                                       │   │
│  │  → Templates: Bộ template sẵn có                     │   │
│  │  → Dictionaries: Từ điển chính tả                    │   │
│  │  → Fonts: Font chữ mới                                │   │
│  │  → Macros: Macro library                              │   │
│  │  → Components: Tính năng mới                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EXTENSION PACKAGE (.oxt):                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  my-extension.oxt                                     │   │
│  │  ├── description.xml    (metadata)                    │   │
│  │  ├── template/          (templates)                   │   │
│  │  ├── basic/             (macros)                      │   │
│  │  ├── dialog/            (dialogs)                     │   │
│  │  └── registry/          (config)                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tạo Template Writer

```
1. Tạo document mẫu với:
   - Styles: Heading 1-3, Text Body, My Heading
   - Header: "Tên Công Ty"
   - Footer: Page Number + Date
   - Logo company
2. File → Templates → Save As Template
3. Template Name: "HopDongCongTyABC"
4. Category: "My Templates"
5. Save
```

### Bài tập 2: Tạo Template Calc

```
1. Tạo spreadsheet mẫu với:
   - Sheets: Báo cáo, Dữ liệu, Tổng hợp
   - Pre-defined formulas
   - Conditional formatting
   - Data validation rules
2. File → Templates → Save As Template
3. Template Name: "BaoCaoTaiChinh"
4. Save
```

### Bài tập 3: Quản Lý Template

```
1. File → Templates → Organize
2. Left panel: "My Templates"
3. Right panel: Templates trong document
4. Actions:
   - Copy: Kéo template từ trái sang phải
   - Delete: Right-click → Delete
   - Rename: Right-click → Rename
   - Edit: Double-click → Edit template
```

### Bài tập 4: Cài Extension

```
1. Tools → Extension Manager
2. Click "Add"
3. Chọn file .oxt từ máy tính
4. Chọn scope: "My Macros" (cá nhân) hoặc "Office" (tất cả user)
5. Install → Restart OpenOffice
6. Extension đã cài!
```

### Bài tập 5: Download Extension Từ Web

```
1. Mở trình duyệt → https://extensions.openoffice.org
2. Browse: Chọn category (Templates, Dictionaries, Fonts...)
3. Download extension .oxt
4. Tools → Extension Manager → Add → Chọn file .oxt
5. Install → Restart
6. Kiểm tra: Extension đã xuất hiện trong menu
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Template Locations

```
┌─────────────────────────────────────────────────────────────┐
│              TEMPLATE FILE LOCATIONS                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  WINDOWS:                                                   │
│  C:\Users\<user>\AppData\Roaming\OpenOffice\4\user\       │
│  template\                                                 │
│                                                             │
│  LINUX:                                                     │
│  ~/.openoffice/4/user/template/                            │
│                                                             │
│  MAC:                                                       │
│  ~/Library/Application Support/                             │
│  OpenOffice/4/user/template/                               │
│                                                             │
│  TEMPLATE FORMATS:                                          │
│  .ott  → Writer Template                                  │
│  .ots  → Calc Template                                    │
│  .otp  → Impress Template                                 │
│  .otg  → Draw Template                                    │
│  .odb  → Base (không cần template)                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Tạo template cho mọi loại document thường dùng
  → Đặt tên có ý nghĩa cho template
  → Tổ chức template theo category
  → Backup template định kỳ
  → Test template trước khi deploy

❌ KHÔNG nên:
  → Lưu document thường thay vì template
  → Cài extension không rõ nguồn gốc
  → Bỏ qua việc backup template
  → Không update extension khi có phiên bản mới
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn tạo 20 template cho 20 khách hàng. Mỗi lần cài đặt, khách hàng phải copy file vào thư mục, đổi tên... Khách hàng nói: 'Khó quá, thôi dùng Word!' Đủ rồi! Hôm nay mình sẽ hướng dẫn Template & Extension Manager — cách quản lý và phân phối template chuyên nghiệp!"

### Concept (2 phút)
- Template: File mẫu (.ott, .ots, .otp)
- Extension Manager: Cài/quản lý extension
- Extension (.oxt): Add-on tính năng mới
- Template Organize: Copy, Delete, Rename
- Extensions Portal: extensions.openoffice.org

### Live Demo (4 phút)
1. Tạo Writer template → Save As Template
2. Tạo Calc template → Save As Template
3. File → Templates → Organize
4. Download extension từ web
5. Tools → Extension Manager → Install

### Pro-Tip (30 giây)
"Mẹo: Khi phân phối template cho khách hàng, hãy tạo Extension Package (.oxt) thay vì gửi file template lẻ. Extension Manager giúp khách hàng cài đặt chỉ với 1 click — professional hơn rất nhiều!"

### Outro (30 giây)
"Bài tiếp theo — bài cuối cùng của toàn bộ giáo trình — mình sẽ so sánh OpenOffice vs LibreOffice vs WPS vs MS Office. Like & Subscribe!"

---
*Bài 28: Template & Extension Manager — Giáo Trình OpenOffice Toàn Diện*
