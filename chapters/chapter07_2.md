# BÀI 26: Tích Hợp Math Vào Writer/Impress

---

## 1. STORYTELLING: "Báo Cáo Khoa Học, Công Thức Bị Vỡ Khi In"

Em Mai — nghiên cứu sinh năm 2 Đại học Khoa học — kể: "Mình viết báo cáo khoa học trên Writer. Chèn 20 công thức Math. Khi in ra, một số công thức bị vỡ: phân số bị kéo giãn, căn bậc hai bị mất exponent, tích phân bị lệch baseline. Mình hoảng, tưởng Math có bug!"

Thực tế, Mai đã mắc lỗi: **resize công thức Math bằng cách kéo handle** thay vì thay đổi font size. Khi kéo handle, Math sẽ stretch/distort thay vì scale proportionally.

Bài này sẽ hướng dẫn bạn cách **tích hợp Math** vào Writer và Impress một cách chuyên nghiệp.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Tích Hợp Math Vào Writer/Impress |
| Đối tượng | Nghiên cứu sinh, Giáo viên, Sinh viên |
| Độ khó | ⭐⭐⭐ (Trung bình) |
| Thời gian học | 45 phút |
| Tiên quyết | Bài 25 |
| Từ khóa | Embedded Formula, OLE Object, Font Size, Baseline, Spacing |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **Chèn Math trong Writer**: Insert → Object → Formula
2. **Sửa công thức**: Double-click vào công thức
3. **Resize**: Đúng cách = thay đổi font size, không kéo handle
4. **Spacing**: Math → Spacing → Điều chỉnh khoảng cách
5. **Export**: Math embedded trong Writer → Export PDF giữ nguyên

### ASCII Art: Math Integration

```
┌─────────────────────────────────────────────────────────────────┐
│              MATH INTEGRATION                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TRONG WRITER:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Đây là văn bản trong Writer.                          │   │
│  │                                                         │   │
│  │  Công thức Pytago: a² + b² = c²                       │   │
│  │  (Math embedded as OLE object)                          │   │
│  │                                                         │   │
│  │  Tiếp tục văn bản...                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TRONG IMPRESS:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │                                                 │   │   │
│  │  │     ∫₀^∞ e^(-x²) dx = √π/2                   │   │   │
│  │  │                                                 │   │   │
│  │  │  (Math embedded trong slide)                    │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EDITING WORKFLOW:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Double-click formula → Math Editor opens           │   │
│  │  2. Edit command in command box                        │   │
│  │  3. Preview updates automatically                      │   │
│  │  4. Click outside → Back to Writer/Impress             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Chèn Công Thức Trong Writer

```
1. Mở Writer → Gõ văn bản
2. Insert → Object → Formula
3. Gõ command: E = mc^2
4. Click ra ngoài → Công thức được chèn
5. Double-click công thức → Sửa lại
6. Repeat: Chèn thêm công thức khác
```

### Bài tập 2: Resize Công Thức Đúng Cách

```
1. Double-click công thức → Math Editor
2. Math → Font Size → Select size (12pt, 14pt, 18pt...)
3. Hoặc: Format → Font Size trong Math
4. KHÔNG KÉO HANDLE (sẽ bị vỡ format)
5. Click ra ngoài → Kiểm tra kết quả
```

### Bài tập 3: Điều Chỉnh Spacing

```
1. Double-click công thức
2. Math → Spacing:
   - Line spacing: 100%
   - Column spacing: 100%
   - Superscript spacing: 40%
   - Subscript spacing: 20%
3. OK → Kiểm tra khoảng cách
```

### Bài tập 4: Tạo Văn Bản Khoa Học

**Bài báo mẫu:**
```
1. Gõ introduction paragraph
2. Insert → Object → Formula → Công thức 1
3. Gõ discussion paragraph
4. Insert → Object → Formula → Công thức 2
5. Lặp lại cho 10-20 công thức
6. Thêm References (Insert → Index and Tables)
7. Export PDF → Kiểm tra tất cả công thức
```

### Bài tập 5: Chèn Công Thức Trong Impress

```
1. Mở Impress → Slide mới
2. Insert → Object → Formula
3. Gõ command: sum from {i=1} to n x_i = x_1 + x_2 + ... + x_n
4. Resize: Thay đổi font size trong Math
5. Position: Di chuyển vào vị trí trên slide
6. Duplicate slide → Sửa công thức cho slide tiếp
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Math in Writer Tips

```
┌─────────────────────────────────────────────────────────────┐
│              MATH IN WRITER TIPS                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CHÈN CÔNG THỨC:                                            │
│  Insert → Object → Formula                                 │
│  (HOẶC Insert → Object → OLE Object → Formula)             │
│                                                             │
│  SỬA CÔNG THỨC:                                             │
│  Double-click formula → Math Editor opens                  │
│                                                             │
│  RESIZE CÔNG THỨC:                                          │
│  ✅ Math → Font Size → Chọn size                           │
│  ❌ KHÔNG kéo handle (bị vỡ format)                       │
│                                                             │
│  ĐIỀU CHỈNH SPACING:                                        │
│  Math → Spacing → Line/Column/Superscript/Subscript        │
│                                                             │
│  EXPORT:                                                     │
│  → PDF: File → Export as PDF → Giữ nguyên Math            │
│  → DOCX: File → Save As → Microsoft Word                   │
│  → ODP: File → Save As → OpenDocument Presentation        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Chèn công thức bằng Insert → Object → Formula
  → Resize bằng font size, không kéo handle
  → Kiểm tra spacing khi công thức bị lệch
  → Backup file trước khi export PDF
  → Test print trước khi in chính thức

❌ KHÔNG nên:
  → Kéo handle để resize (bị vỡ format)
  → Bỏ qua việc check spacing
  → Chèn công thức quá phức tạp (>100 symbols)
  → Không kiểm tra PDF trước khi gửi
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn chèn 20 công thức Math trong Writer, khi in ra bị vỡ hết? Phân số bị kéo giãn, căn bậc hai mất exponent? Đủ rồi! Hôm nay mình sẽ hướng dẫn tích hợp Math vào Writer/Impress đúng cách."

### Concept (2 phút)
- Chèn: Insert → Object → Formula
- Sửa: Double-click formula
- Resize: Font Size (KHÔNG kéo handle)
- Spacing: Math → Spacing
- Export: PDF giữ nguyên format

### Live Demo (4 phút)
1. Writer → Insert → Object → Formula
2. Gõ: E = mc^2 → Click outside
3. Double-click → Sửa → Font Size 18pt
4. Thêm 5 công thức phức tạp
5. Export PDF → Kiểm tra
6. Impress → Chèn Math → Resize → Position

### Pro-Tip (30 giây)
"Mẹo: Khi viết báo cáo khoa học, hãy đánh số công thức: (1), (2), (3)... Bạn có thể tự động đánh số bằng cách tạo text box '(1)' bên cạnh mỗi công thức. Hoặc dùng Writer's auto-text feature!"

### Outro (30 giây)
"Kết thúc chương Math! Bạn đã biết viết công thức toán học và tích hợp vào Writer/Impress. Bài tiếp theo — chương cuối — mình sẽ hướng dẫn Macro, Template & Extension Manager. Like & Subscribe!"

---
*Bài 26: Tích Hợp Math Vào Writer/Impress — Giáo Trình OpenOffice Toàn Diện*
