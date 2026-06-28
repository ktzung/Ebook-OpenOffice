# BÀI 3: Writer Cơ Bản — Nhập Liệu & Định Dạng

---

## 1. STORYTELLING: "Báo Cáo 50 Trang Mất Định Dạng"

Em Thu — thực tập sinh tại công ty bất động sản — kể: "Sếp giao em làm báo cáo thị trường bất động sản Hà Nội. Em viết 50 trang trên Writer. Xong rồi export sang Word gửi sếp. Kết quả? Sếp mở lên, header bị lệch, font chữ đổi hết sang Arial (trong khi em dùng Times New Roman), bảng biểu bị vỡ layout. Sếp打电话 bảo: 'Em viết lại đi!'"

Thu tức đến phát khóc. 50 trang, 3 ngày trời, giờ viết lại?

Mình chỉ cho Thu cách dùng **Styles** thay vì format thủ công. Styles giúp bạn quản lý định dạng tập trung: chỉ cần thay đổi style, tất cả đoạn văn sẽ tự động cập nhật. "Sau khi biết cách, em chỉ mất 2 tiếng để fix toàn bộ báo cáo. Sếp khen em 'tiến bộ vượt bậc'!"

Bài này sẽ hướng dẫn bạn **nhập liệu và định dạng** trong Writer một cách chuyên nghiệp — không phải theo cách "chọn từng cái" mà theo cách "dùng Styles".

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Writer Cơ Bản — Nhập Liệu & Định Dạng |
| Đối tượng | Người mới bắt đầu dùng Writer |
| Độ khó | ⭐⭐ (Cơ bản) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 1, 2 |
| Từ khóa | Paragraph, Font, Size, Bold, Italic, Alignment, Line Spacing, Indent, Styles |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Paragraph** = Nhấn Enter tạo đoạn mới (mỗi đoạn có định dạng riêng)
2. **Character Formatting** = Font, Size, Bold, Italic, Underline (chọn chữ → format)
3. **Paragraph Formatting** = Alignment, Line Spacing, Indent, Spacing (đặt ở paragraph)
4. **Styles** = Định dạng tập trung (Paragraph Styles, Character Styles)
5. **Format Painter** = Copy định dạng từ đoạn này sang đoạn khác

### ASCII Art: Writer Formatting System

```
┌─────────────────────────────────────────────────────────────────┐
│                WRITER FORMATTING SYSTEM                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  HAI CẤP ĐỊNH DẠNG:                                            │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  CHARACTER FORMATTING (Từng chữ)                        │   │
│  │  Font: Arial │ Size: 12 │ Bold │ Italic │ Underline    │   │
│  │  Color │ Strikethrough │ Superscript │ Subscript        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  PARAGRAPH FORMATTING (Toàn đoạn)                       │   │
│  │  Alignment: Left │ Center │ Right │ Justify             │   │
│  │  Line Spacing: 1.0 │ 1.15 │ 1.5 │ 2.0                 │   │
│  │  Indent: First Line │ Left │ Right                      │   │
│  │  Spacing: Before │ After paragraph                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  STYLES (Định dạng tập trung):                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Paragraph Styles: Default │ Heading 1-10 │ Text Body   │   │
│  │  Character Styles: Emphasis │ Strong │ Source Text      │   │
│  │  → Thay style = Thay TOÀN BỘ định dạng                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Phân Biệt Character vs Paragraph

```
┌──────────────────┬────────────────────┬────────────────────────┐
│                  │ CHARACTER          │ PARAGRAPH              │
├──────────────────┼────────────────────┼────────────────────────┤
│ Phạm vi          │ Chữ được chọn      │ Toàn bộ đoạn (Enter)  │
│ Ví dụ            │ Bold, Italic, Color│ Alignment, Spacing     │
│ Shortcut         │ Ctrl+B/I/U/K       │ Ctrl+L/E/R/J          │
│ Thao tác         │ Chọn chữ → Format  │ Đặt con trỏ → Format  │
│                  │                    │ Paragraph              │
└──────────────────┴────────────────────┴────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Nhập Liệu Cơ Bản

**Mở Writer → Gõ đoạn văn sau:**

```
Chào mừng đến với bài học Writer!

Đây là bài học đầu tiên về soạn thảo văn bản trong OpenOffice Writer.
Writer là chương trình soạn thảo văn bản mạnh mẽ, miễn phí, và tương
thích tốt với Microsoft Word.

Trong bài học này, bạn sẽ học cách:
- Nhập và chỉnh sửa văn bản
- Định dạng chữ (font, cỡ, màu)
- Định dạng đoạn (canh lề, khoảng cách dòng)
- Dùng Styles để quản lý định dạng
```

**Thao tác thực hành:**
1. Gõ từng dòng → Nhấn Enter sau mỗi đoạn
2. Quan sát: Mỗi lần Enter = một paragraph mới
3. Di chuyển bằng: ← → (trong dòng), ↑ ↓ (giữa các dòng)
4. Delete = xóa ký tự sau, Backspace = xóa ký tự trước

### Bài tập 2: Character Formatting

**Thao tác 1: Bold, Italic, Underline**
```
1. Chọn chữ "Writer" trong đoạn đầu
2. Ctrl+B → In đậm
3. Chọn chữ "miễn phí"
4. Ctrl+I → In nghiêng
5. Chọn chữ "tương thích tốt"
6. Ctrl+U → Gạch chân
```

**Thao tác 2: Thay đổi Font và Size**
```
1. Ctrl+A → Chọn toàn bộ
2. Format → Character → Tab "Font"
3. Font: Times New Roman | Size: 12
4. OK
5. Chọn tiêu đề "Chào mừng đến với bài học Writer!"
6. Font: Arial | Size: 16 | Bold
```

**Thao tác 3: Thay đổi Màu Chữ**
```
1. Chọn chữ "Writer"
2. Format → Character → Tab "Font Effects"
3. Font Color: Dark Blue (#000080)
4. OK
```

### Bài tập 3: Paragraph Formatting

**Thao tác 1: Canh Lề (Alignment)**
```
1. Đặt con trỏ trong đoạn đầu
2. Ctrl+L → Căn trái (mặc định)
3. Ctrl+E → Căn giữa
4. Ctrl+R → Căn phải
5. Ctrl+J → Căn đều hai bên (Justify) ← Dùng cho văn bản chính
```

**Thao tác 2: Khoảng Cách Dòng (Line Spacing)**
```
1. Chọn đoạn văn bản
2. Format → Paragraph → Tab "Indents & Spacing"
3. Line Spacing: 1.5 lines
4. OK
5. So sánh với 1.0 lines và 2.0 lines
```

**Thao tác 3: Indent**
```
1. Chọn đoạn "Trong bài học này..."
2. Format → Paragraph → Tab "Indents & Spacing"
3. Before text: 1.27cm (hoặc 0.5 inch)
4. OK
5. Quan sát: Đoạn văn bị thụt lùi vào
```

### Bài tập 4: Dùng Styles

**Thao tác 1: Áp dụng Paragraph Style**
```
1. Đặt con trỏ ở dòng tiêu đề
2. Look at Styles sidebar (F11)
3. Chọn "Heading 1" → Áp dụng
4. Quan sát: Tiêu đề đổi font, size, màu tự động
```

**Thao tác 2: Tạo Style Mới**
```
1. F11 → Paragraph Styles
2. Right-click → New
3. Tên: "My Heading"
4. Tab "Font": Arial, 14pt, Bold, Dark Blue
5. Tab "Indents & Spacing": Space After: 0.5cm
6. OK
7. Áp dụng "My Heading" cho đoạn tiêu đề
```

### Bài tập 5: Format Painter

```
1. Chọn đoạn đã format xong
2. Nhấn Format Painter (biểu tượng paintbrush trên toolbar)
3. Highlight đoạn khác
4. Định dạng tự động copy sang
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Keyboard Shortcuts Writer

| Shortcut | Hành động | Shortcut | Hành động |
|---|---|---|---|
| `Ctrl+B` | Bold | `Ctrl+L` | Align Left |
| `Ctrl+I` | Italic | `Ctrl+E` | Align Center |
| `Ctrl+U` | Underline | `Ctrl+R` | Align Right |
| `Ctrl+K` | Strikethrough | `Ctrl+J` | Justify |
| `Ctrl+D` | Double Underline | `Ctrl+1` | Line Spacing 1.0 |
| `Ctrl+Q` | Clear Direct Formatting | `Ctrl+5` | Line Spacing 1.5 |
| `F11` | Styles Sidebar | `Ctrl+2` | Line Spacing 2.0 |
| `Ctrl+M` | Increase Indent | `Ctrl+Shift+M` | Decrease Indent |

### Best Practices

```
┌─────────────────────────────────────────────────────────────┐
│           BEST PRACTICES TRONG WRITER                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ DÙNG STYLES                                            │
│     → Không format thủ công từng đoạn                      │
│     → Tạo Style → Áp dụng → Thay đổi tập trung             │
│                                                             │
│  ✅ DÙNG ENTER CHO PARAGRAPH MỚI                           │
│     → Không nhấn Enter nhiều lần để tạo khoảng cách        │
│     → Dùng Paragraph Spacing thay vì Enter                 │
│                                                             │
│  ✅ DÙNG TAB CHO INDENT                                     │
│     → Không dùng Space để thụt lùi                         │
│     → Tab = thụt lùi đúng chuẩn                            │
│                                                             │
│  ✅ LUÔN LƯU .ODT TRƯỚC                                    │
│     → Định dạng gốc đảm bảo đầy đủ tính năng              │
│     → Export .docx sau khi hoàn thành                      │
│                                                             │
│  ✅ SỬ DỤNG FORMAT PAINTER                                  │
│     → Copy định dạng nhanh thay vì làm lại thủ công       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Anti-patterns

```
❌ KHÔNG nên:
  → Nhấn Enter nhiều lần để tạo khoảng trắng giữa đoạn
  → Dùng Space nhiều lần để căn lề
  → Format thủ công từng đoạn thay vì dùng Styles
  → Dùng font "Decorative" cho văn bản chính
  → Đổi font sau khi hoàn thành (nên dùng Styles từ đầu)

✅ NÊN:
  → Dùng Paragraph Spacing (Before/After) thay vì Enter
  → Dùng Tab thay vì Space
  → Dùng Styles cho mọi định dạng
  → Font đơn giản: Times New Roman, Arial, Calibri
  → Định dạng từ đầu bằng Styles
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn có bao giờ viết một văn bản dài rồi nhận ra định dạng bị lộn xộn? Enter nhiều lần, Space nhiều lần, font chữ mỗi đoạn một kiểu? Hôm nay mình sẽ hướng dẫn bạn cách định dạng văn bản trong Writer một cách CHUYÊN NGHIỆP — dùng Styles thay vì format thủ công."

### Concept (2 phút)
- Character Formatting: Font, Size, Bold, Italic, Underline (chọn chữ)
- Paragraph Formatting: Alignment, Line Spacing, Indent (đoạn văn)
- Styles: Định dạng tập trung — thay đổi 1 lần, cập nhật tất cả
- Format Painter: Copy định dạng nhanh
- Shortcut keys: Ctrl+B/I/U/K, Ctrl+L/E/R/J

### Live Demo (4 phút)
1. Mở Writer → Gõ đoạn văn mẫu
2. Format thủ công: Bold, Italic, Font, Size → Phức tạp
3. Dùng Styles: F11 → Heading 1 → Text Body → Đơn giản hơn
4. Tạo Style mới: "My Heading" → Áp dụng cho nhiều đoạn
5. Format Painter: Copy định dạng nhanh
6. So sánh: Văn bản dùng Styles vs format thủ công

### Pro-Tip (30 giây)
"Mẹo quan trọng nhất: KHÔNG BAO GIỜ format thủ công. Luôn dùng Styles. Khi bạn muốn thay đổi font cho toàn bộ tiêu đề, chỉ cần thay Style 'Heading 1' — tất cả tiêu đề sẽ tự động cập nhật. Đây là cách chuyên gia làm việc!"

### Outro (30 giây)
"Vậy là bạn đã biết cách nhập liệu và định dạng trong Writer. Bài tiếp theo, mình sẽ hướng dẫn Style & Template nâng cao — cách tạo template cho báo cáo, luận văn. Like & Subscribe!"

---
*Bài 3: Writer Cơ Bản — Giáo Trình OpenOffice Toàn Diện*
