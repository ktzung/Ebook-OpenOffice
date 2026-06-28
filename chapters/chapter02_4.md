# BÀI 6: Header, Footer & Pagination

---

## 1. STORYTELLING: "Báo Cáo 50 Trang, Không Có Số Trang"

Em Tuấn — thực tập sinh tại công ty tư vấn — kể: "Mình nộp báo cáo 50 trang cho sếp. Sếp mở ra, lướt vài trang rồi hỏi: 'Sao không có số trang? Không có tên công ty? Không có日期?' Mình đỏ mặt, vì... mình không biết cách thêm header và footer!"

Tuấn viết 50 trang mà không hề thêm Header (tên công ty, tiêu đề), Footer (số trang, ngày), hay Page Numbering. Khi in ra, 50 trang không có gì đánh dấu — sếp không biết trang nào là trang nào.

Bài này sẽ hướng dẫn bạn cách thêm **Header, Footer, Page Numbers, Date/Time**, và quản lý **Pagination** trong Writer.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Header, Footer & Pagination Trong Writer |
| Đối tượng | Nhân viên văn phòng, Sinh viên |
| Độ khó | ⭐⭐ (Cơ bản) |
| Thời gian học | 45 phút |
| Tiên quyết | Bài 3, 4, 5 |
| Từ khóa | Header, Footer, Page Number, Page Style, Section, Table of Contents |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Header**: Phần trên cùng mỗi trang (tên công ty, tiêu đề chapter)
2. **Footer**: Phần dưới cùng mỗi trang (số trang, ngày tháng)
3. **Page Numbers**: Insert → Header/Footer → Page Number
4. **Different First Page**: Trang đầu không có header/footer
5. **Section Break**: Tạo phần mới với header/footer khác nhau

### ASCII Art: Header/Footer Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  HEADER: Tên Công Ty — Báo Cáo Tháng 6/2026           │   │ ← HEADER
│  ├─────────────────────────────────────────────────────────┤   │
│  │                                                         │   │
│  │                                                         │   │
│  │                    NỘI DUNG                            │   │ ← DOCUMENT
│  │                                                         │   │    AREA
│  │                                                         │   │
│  │                                                         │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  FOOTER: Trang 1/50          © 2026 Công Ty ABC       │   │ ← FOOTER
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Thêm Header

**Bước 1: Bật Header**
```
1. Insert → Header → Default
2. (Hoặc) Format → Page Style → Tab "Header"
3. Tích: Header → Enabled ✅
4. OK
```

**Bước 2: Nhập nội dung Header**
```
1. Click vào vùng Header (phần trên cùng trang)
2. Gõ: "CÔNG TY ABC — BÁO CÁO THÁNG 6/2026"
3. Format header:
   - Font: Arial | Size: 10 | Bold
   - Alignment: Center
```

**Bước 3: Thêm line separator**
```
1. Đặt con trỏ cuối header
2. Insert → Horizontal Rule
3. (Hoặc) Border: Bottom Border, 1pt Solid
```

### Bài tập 2: Thêm Footer

**Bước 1: Bật Footer**
```
1. Insert → Footer → Default
2. (Hoặc) Format → Page Style → Tab "Footer"
3. Tích: Footer → Enabled ✅
4. OK
```

**Bước 2: Thêm Page Number**
```
1. Click vào Footer
2. Insert → Page Number
3. Hoặc: Insert → Field → Page Number
4. Số trang tự động hiển thị
```

**Bước 3: Format Page Number**
```
1. Chọn số trang trong Footer
2. Format → Character → Font: Arial, 10pt
3. Format → Paragraph → Alignment: Center
```

**Bước 4: Thêm Page Count**
```
1. Click vào Footer, sau số trang
2. Gõ: " / "
3. Insert → Field → Page Count
4. Kết quả: "1 / 50"
```

### Bài tập 3: Different First Page

**Trang đầu không có Header/Footer:**
```
1. Format → Page Style → Tab "Header"
2. Tích: "Different first page header/footer" ✅
3. OK
4. Trang đầu tiên KHÔNG có header/footer
5. Trang 2 trở đi CÓ header/footer
```

### Bài tập 4: Section Break (Header Khác Nhau)

**Tạo section mới với header riêng:**
```
1. Đặt con trỏ cuối section hiện tại
2. Insert → More Breaks → Insert Break
3. Type: Section Break (Next Page)
4. OK
```

**Đặt header khác cho section mới:**
```
1. Click vào header của section mới
2. Gõ: "CHƯƠNG 2: KẾT QUẢ NGHIÊN CỨU"
3. Section này có header riêng, không ảnh hưởng section trước
```

### Bài tập 5: Table of Contents

**Tạo Mục Lục Tự Động:**
```
1. Đảm bảo đã dùng Styles: Heading 1, Heading 2, Heading 3
2. Đặt con trỏ nơi muốn chèn Table of Contents
3. Insert → Index and Tables → Index and Tables
4. Tab "Type": Table of Contents
5. Tab "Entries":
   - Level 1: Heading 1 → Show: Page Number
   - Level 2: Heading 2 → Show: Page Number
   - Level 3: Heading 3 → Show: Page Number
6. OK
7. Mục Lục tự động tạo dựa trên Headings!
```

**Cập nhật Table of Contents:**
```
1. Right-click vào Table of Contents
2. Update Index/Table
3. Hoặc: F9
4. Mục Lục tự động cập nhật số trang!
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Pagination Management

```
┌─────────────────────────────────────────────────────────────┐
│              PAGINATION MANAGEMENT                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PAGE NUMBERS:                                              │
│  → Insert → Page Number (trong Header/Footer)              │
│  → Insert → Field → Page Number                            │
│  → Insert → Field → Page Count (tổng số trang)            │
│                                                             │
│  DIFFERENT FIRST PAGE:                                      │
│  → Trang đầu không có Header/Footer                       │
│  → Format → Page Style → Different first page              │
│                                                             │
│  SECTION BREAKS:                                            │
│  → Insert → More Breaks → Section Break                    │
│  → Mỗi section có Header/Footer riêng                     │
│  → Dùng cho: Chương khác nhau, Phần khác nhau             │
│                                                             │
│  PAGE BREAK:                                                │
│  → Insert → More Breaks → Page Break                       │
│  → Hoặc: Ctrl+Enter                                       │
│  → Buộc bắt đầu trang mới                                │
│                                                             │
│  TABLE OF CONTENTS:                                         │
│  → Insert → Index and Tables → Table of Contents           │
│  → Dùng Heading Styles để tự động tạo mục lục            │
│  → F9 để cập nhật                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Luôn thêm Header/Footer cho báo cáo
  → Dùng Page Number + Page Count ("1/50")
  → Different First Page cho trang bìa
  → Section Break cho mỗi chapter
  → Dùng Heading Styles để tạo Table of Contents tự động
  → F9 để cập nhật Table of Contents

❌ KHÔNG nên:
  → Gõ số trang thủ công (sẽ sai khi thêm/bớt trang)
  → Bỏ qua Header/Footer cho báo cáo dài
  → Dùng Page Break thay vì Section Break
  → Không cập nhật Table of Contents sau khi sửa
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn nộp báo cáo 50 trang cho sếp, sếp hỏi: 'Sao không có số trang? Không có tên công ty?' Bạn đỏ mặt vì... không biết cách thêm Header và Footer. Hôm nay mình sẽ hướng dẫn bạn cách thêm Header, Footer, Page Numbers, và Table of Contents trong Writer."

### Concept (2 phút)
- Header/Footer: Phần trên/dưới mỗi trang
- Page Number: Insert → Page Number
- Page Count: Insert → Page Count ("1/50")
- Different First Page: Trang đầu không có header/footer
- Section Break: Mỗi phần có header/footer riêng
- Table of Contents: Dùng Heading Styles → Insert → Index and Tables

### Live Demo (4 phút)
1. Insert → Header → Gõ "CÔNG TY ABC"
2. Insert → Footer → Insert → Page Number
3. Insert → Field → Page Count ("1/50")
4. Different First Page → Trang đầu không có header
5. Section Break → Header mới cho chapter 2
6. Insert → Table of Contents → F9 cập nhật

### Pro-Tip (30 giây)
"Mẹo: Để Table of Contents tự động cập nhật khi bạn sửa tiêu đề, chỉ cần nhấn F9 (hoặc right-click → Update Index/Table). Nhưng nhớ: PHẢI dùng Heading Styles cho tiêu đề! Nếu bạn chỉ format thủ công bold + size lớn, Writer sẽ không nhận ra đó là heading."

### Outro (30 giây)
"Vậy là bạn đã biết cách thêm Header, Footer, Pagination, và Table of Contents. Văn bản của bạn giờ đây đã chuyên nghiệp hơn rất nhiều! Bài tiếp theo, mình sẽ hướng dẫn Mail Merge — cách tạo 100 thư cá nhân chỉ trong 5 phút. Like & Subscribe!"

---
*Bài 6: Header, Footer & Pagination — Giáo Trình OpenOffice Toàn Diện*
