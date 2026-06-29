# Bài 1.2: Định dạng Cấp độ Đoạn văn (Paragraph: Spacing, Indent, Line Spacing)

---

## PHẦN A: STORYTELLING

### "Báo cáo 50 trang, thầy bảo: 'Đoạn nào cũng dính vào nhau, đọc không thở được!'"

Em Thanh — sinh viên năm 3 Đại học Kinh tế — nộp bài báo cáo thực tập 50 trang cho thầy hướng dẫn. Thầy mở ra, lướt 2 trang rồi dừng lại: "Em ơi, đoạn nào cũng dính sát nhau. Đầu dòng không thụt lùi, khoảng cách giữa các đoạn bằng 0. Đọc mệt lắm!"

Thanh thú nhận: "Em chỉ gõ Enter rồi viết tiếp, không biết chỉnh spacing hay indent."

Thầy hướng dẫn: "Trong Writer, có 2 khái niệm cốt lõi:
- **Line Spacing** = khoảng cách giữa các dòng TRONG CÙNG một đoạn
- **Spacing Before/After** = khoảng cách TRƯỚC/SAU mỗi đoạn"

Sau khi chỉnh lại, báo cáo của Thanh chuyển từ "đọc mệt" sang "thoải mái, chuyên nghiệp".

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Đoạn văn dính nhau, không có khoảng trắng, đọc mệt |
| **Prerequisites** | Bài 1.1 (Giao diện Writer, Font chuẩn) |
| **Outcomes** | Thành thạo Spacing, Indent, Line Spacing trong Writer |

### Phân biệt Line Spacing vs Paragraph Spacing

```
┌─────────────────────────────────────────────────────────────┐
│           LINE SPACING vs PARAGRAPH SPACING                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  LINE SPACING (khoảng cách giữa các dòng):                 │
│  ┌───────────────────────────────────────────────────┐     │
│  │  Dòng 1 của đoạn                                │     │
│  │  ←── Line Spacing 1.5 ──→                        │     │
│  │  Dòng 2 của đoạn                                │     │
│  │  ←── Line Spacing 1.5 ──→                        │     │
│  │  Dòng 3 của đoạn                                │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
│  PARAGRAPH SPACING (khoảng cách giữa các đoạn):            │
│  ┌───────────────────────────────────────────────────┐     │
│  │  Đoạn 1 (có thể nhiều dòng)                      │     │
│  │                                                   │     │
│  │  ←── Space After = 12pt ──→                       │     │
│  │                                                   │     │
│  │  Đoạn 2 (có thể nhiều dòng)                      │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
│  INDENT (thụt lùi dòng đầu):                               │
│  ┌───────────────────────────────────────────────────┐     │
│  │     ←── First Line Indent 1.27cm ──→              │     │
│  │     Đây là dòng đầu tiên của đoạn văn.           │     │
│  │  Đây là dòng thứ hai, không bị thụt.              │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Mở Paragraph dialog | Format → Paragraph | — |
| Line Spacing 1.5 | Format → Paragraph → Indents & Spacing → Line Spacing: 1.5 lines | — |
| First Line Indent | Format → Paragraph → Indents & Spacing → Indents → First: 1.27cm | — |
| Space Before/After | Format → Paragraph → Indents & Spacing → Spacing: Before/After | — |
| Xem paragraph marks | View → Formatting Marks | `Ctrl+F10` |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Kịch bản thực tế

Bạn nhận file `.odt` thô — 5 đoạn văn bản hành chính chưa formatting. Nhiệm vụ: Định dạng lại paragraph chuẩn.

### Các bước thao tác

**Bước 1: Bật Formatting Marks để thấy rõ Paragraph**

```
1. Ctrl+F10 (hoặc View → Formatting Marks)
2. Hiện biểu tượng ¶ ở cuối mỗi đoạn
3. Giúp bạn thấy rõ đâu là Enter, đâu là Space
```

**Bước 2: Đặt Line Spacing cho toàn bộ document**

```
1. Ctrl+A → Chọn toàn bộ
2. Format → Paragraph
3. Tab "Indents & Spacing"
4. Section "Line Spacing":
   - Chọn: 1.5 lines (chuẩn văn bản hành chính)
5. Nhấn OK
```

**Bước 3: Đặt Space After cho mỗi đoạn**

```
1. Ctrl+A → Chọn toàn bộ
2. Format → Paragraph → Tab "Indents & Spacing"
3. Section "Spacing":
   - Before: 0pt
   - After: 6pt (khoảng cách sau mỗi đoạn)
4. Nhấn OK
```

**Bước 4: Đặt First Line Indent (Thụt lùi dòng đầu)**

```
1. Ctrl+A → Chọn toàn bộ
2. Format → Paragraph → Tab "Indents & Spacing"
3. Section "Indent":
   - Before text: 0cm
   - First: 1.27cm (thụt lùi dòng đầu 1.27cm)
4. Nhấn OK
```

**Bước 5: Lưu file mẫu**

```
1. Ctrl+S → Lưu file
2. Tên: "Mau_VanBan_SauFormatParagraph.odt"
3. So sánh trước/sau khi formatting
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│       CÀI ĐẶT PARAGRAPH CHUẨN VĂN BẢN HÀNH CHÍNH          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  LINE SPACING:     1.5 lines (hoặc 150%)                   │
│  SPACE BEFORE:     0pt  (hoặc 6pt cho tiêu đề)            │
│  SPACE AFTER:      6pt   (hoặc 12pt cho tiêu đề)          │
│  FIRST LINE:       1.27cm (0.5 inch)                      │
│  LEFT INDENT:      0cm                                     │
│  RIGHT INDENT:     0cm                                     │
│                                                             │
│  📌 QUY TẮC:                                               │
│  → Văn bản hành chính: Line 1.5, After 6pt, First 1.27cm │
│  → Báo cáo khoa học: Line 2.0, After 12pt, First 1.27cm │
│  → Thư mời: Line 1.15, After 12pt, First 0cm             │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Nhiều người dùng **Enter** nhiều lần để tạo khoảng cách giữa các đoạn. **Sai!** Hãy dùng **Spacing After** thay vì Enter. Enter tạo paragraph mới — khi thêm/bớt nội dung, khoảng cách sẽ bị lệch. Spacing After luôn ổn định.

### 📋 CheatSheet Phím tắt Bài 1.2

| Phím tắt | Hành động |
|---|---|
| `Ctrl+F10` | Bật/tắt Formatting Marks (¶) |
| `Ctrl+1` | Line Spacing 1.0 |
| `Ctrl+5` | Line Spacing 1.5 |
| `Ctrl+2` | Line Spacing 2.0 |
| `Ctrl+L` | Align Left |
| `Ctrl+E` | Align Center |
| `Ctrl+R` | Align Right |
| `Ctrl+J` | Justify (Căn đều) |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### 🎬 Set-up

```
Màn hình: OpenOffice Writer với 5 đoạn văn bản thô, chưa formatting
Toolbar: Hiển thị đầy đủ
Font: Times New Roman 12pt
```

### ⏱️ Hook (30s)

> "Bạn viết báo cáo 50 trang, thầy bảo: 'Đoạn nào cũng dính nhau, đọc không thở được!' Đừng lo — đó là vì bạn chưa biết cách định dạng Paragraph. Hôm nay mình sẽ hướng dẫn Spacing, Indent, và Line Spacing."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Ctrl+F10 → Hiện ¶ | "Bật Formatting Marks để thấy rõ paragraph" |
| 0:45 | Ctrl+A → Format → Paragraph | "Chọn toàn bộ, mở Paragraph dialog" |
| 1:00 | Line Spacing: 1.5 lines | "Đặt Line Spacing 1.5 — chuẩn hành chính" |
| 1:15 | Spacing After: 6pt | "Space After 6pt — tạo khoảng cách giữa các đoạn" |
| 1:30 | First Line: 1.27cm | "First Line Indent 1.27cm — thụt lùi dòng đầu" |
| 1:50 | OK → So sánh trước/sau | "Xem kết quả — văn bản đã 'thở' được!" |

### 💡 Pro-Tip

> Trong OpenOffice, Line Spacing có nhiều tùy chọn hơn MS Word. Dùng "Proportional 150%" nếu muốn chính xác 150% line height.

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Tab Stops** — cách tạo dòng chấm .... hoàn hảo cho đơn từ, hợp đồng. Like & Subscribe!"

---
*Bài 1.2: Định dạng Paragraph — ROADMAP OpenOffice*
