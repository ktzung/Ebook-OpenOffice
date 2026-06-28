# BÀI 18: Presenter Console & Export

---

## 1. STORYTELLING: "Trình Chiệu Quên Slide Tiếp Theo"

Em Mai — nhân viên sales tại công ty phần mềm — kể: "Mình trình bày 15 slide cho khách hàng. Slide đầu tiên xong, mình bấm next... sang slide 3! Mình hoảng, quay lại slide 2. Khách hàng thấy, nói: 'Cô chuẩn bị chưa kỹ à?' Mình đỏ mặt."

Mai không biết về **Presenter Console** — tính năng hiển thị slide hiện tại trên máy chiếu, đồng thời hiện slide tiếp theo, notes, và đồng hồ trên màn hình laptop của người trình bày.

Bài này sẽ hướng dẫn bạn cách dùng **Presenter Console** và **Export** trong Impress.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Presenter Console & Export Trong Impress |
| Đối tượng | Người trình bày presentation |
| Độ khó | ⭐⭐ (Cơ bản) |
| Thời gian học | 40 phút |
| Tiên quyết | Bài 15, 16, 17 |
| Từ khóa | Presenter Console, Notes, Timer, Export PDF, Export as Images, Handout |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Presenter Console** = Màn hình người trình bày (notes + slide hiện tại + slide tiếp)
2. **Slide Show** = F5 (từ slide đầu) hoặc Shift+F5 (từ slide hiện tại)
3. **Export PDF** = File → Export as PDF → Chia sẻ không cần Impress
4. **Export Images** = File → Export → Chọn định dạng ảnh
5. **Handout** = In nhiều slide trên 1 trang giấy

### ASCII Art: Presenter Console

```
┌─────────────────────────────────────────────────────────────────┐
│              PRESENTER CONSOLE                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  MÀN HÌNH LAPTOP (Presenter Console):                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │  ┌─────────────────────┐  ┌─────────────────────┐     │   │
│  │  │  SLIDE HIỆN TẠI     │  │  SLIDE TIẾP THEO    │     │   │
│  │  │  ┌────────────────┐ │  │  ┌────────────────┐ │     │   │
│  │  │  │                │ │  │  │                │ │     │   │
│  │  │  │   Slide 5      │ │  │  │   Slide 6      │ │     │   │
│  │  │  │                │ │  │  │                │ │     │   │
│  │  │  └────────────────┘ │  │  └────────────────┘ │     │   │
│  │  │                     │  │                     │     │   │
│  │  └─────────────────────┘  └─────────────────────┘     │   │
│  │                                                         │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │  NOTES:                                         │   │   │
│  │  │  • Nhắc khách hàng về tính năng A               │   │   │
│  │  │  • Hỏi feedback về pricing                      │   │   │
│  │  │  • Gửi demo link sau presentation              │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  │                                                         │   │
│  │  ⏱ 00:15:30  │  Slide 5/15  │  Previous │ Next        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  MÀN HÌNH MÁY CHIẾU:                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │              ┌────────────────────────┐                 │   │
│  │              │                        │                 │   │
│  │              │     SLIDE 5            │                 │   │
│  │              │     (Full screen)      │                 │   │
│  │              │                        │                 │   │
│  │              └────────────────────────┘                 │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Presenter Console

**Bật Presenter Console:**
```
1. Slide Show → Slide Show Settings
2. Tích: "Presenter Console" ✅
3. OK
```

**Chạy Slide Show:**
```
1. F5 (từ slide đầu) hoặc Shift+F5 (từ slide hiện tại)
2. Trên laptop: Hiện Presenter Console
3. Trên máy chiếu: Hiện slide full screen
```

**Sử dụng Presenter Console:**
```
- Xem slide hiện tại (bên trái)
- Xem slide tiếp theo (bên phải)
- Đọc notes (phía dưới)
- Dùng nút Previous/Next để chuyển slide
- Đồng hồ hiển thị thời gian
- Escape: Thoát slide show
```

### Bài tập 2: Thêm Speaker Notes

```
1. Ở chế độ edit, phần dưới slide hiện "Click to add notes"
2. Gõ notes cho slide: "Nhắc khách hàng về tính năng A"
3. Notes chỉ hiển thị trong Presenter Console, KHÔNG hiển thị trên máy chiếu
```

### Bài tập 3: Export PDF

```
1. File → Export as PDF
2. Tab "General":
   - Range: All slides (hoặc chọn trang)
   - Compression: Lossless (chất lượng cao)
3. Tab "Initial View":
   - Display: "Full screen"
4. Export → Lưu file PDF
5. Mở file PDF → Kiểm tra từng slide
```

### Bài tập 4: Export as Images

```
1. File → Export
2. File type: PNG, JPEG, SVG, BMP
3. Chọn folder lưu
4. Writer tự động lưu từng slide thành 1 file ảnh!
5. Kết quả: Slide1.png, Slide2.png, Slide3.png...
```

### Bài tập 5: Print Handout

```
1. File → Print
2. Tab "General":
   - Document: "Impress"
   - Type: "Handouts"
3. Tab "Handout":
   - Slides per page: 6 (hoặc 4, 9)
   - Layout: "Horizontal" hoặc "Vertical"
   - Include: Slide order, Frame
4. Print → In handout cho khán giả
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Export Options

```
┌─────────────────────────────────────────────────────────────┐
│              EXPORT OPTIONS                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  FORMAT          │ SỬ DỤNG CHO                             │
│  ───────────────┼───────────────────────────────────────    │
│  PDF             │ Chia sẻ (không sửa được)                │
│  PNG/JPEG        │ Đăng lên web, mạng xã hội              │
│  SVG             │ Edit vector (Illustrator, Inkscape)     │
│  PPTX            │ Gửi người dùng MS PowerPoint           │
│  ODP             │ Gửi người dùng OpenOffice/LibreOffice  │
│  SWF             │ Flash (deprecated)                      │
│                                                             │
│  PRINT OPTIONS:                                              │
│  → Full Page: 1 slide/trang                                │
│  → Handouts: 2/4/6/9 slides/trang                         │
│  → Notes: Slide + Notes                                    │
│  → Outline: Chỉ text (không hình)                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Keyboard Shortcuts During Slide Show

| Shortcut | Hành động |
|---|---|
| `F5` | Start from beginning |
| `Shift+F5` | Start from current slide |
| `→` or `Space` or `Click` | Next slide / Next animation |
| `←` or `Backspace` | Previous slide |
| `N` | Jump to next slide |
| `P` | Jump to previous slide |
| `Page Down` | Next slide |
| `Page Up` | Previous slide |
| `Escape` | End slide show |
| `B` | Black screen (ẩn slide) |
| `W` | White screen (ẩn slide) |

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn trình bày 15 slide, slide đầu xong bấm next... sang slide 3! Khách hàng thấy, hỏi: 'Cô chuẩn bị chưa kỹ à?' Đủ rồi! Hôm nay mình sẽ hướng dẫn Presenter Console — màn hình người trình bày giúp bạn kiểm soát mọi thứ."

### Concept (2 phút)
- Presenter Console: Slide hiện tại + slide tiếp + notes + timer
- Speaker Notes: Ghi chú người trình bày
- Export PDF: Chia sẻ không cần Impress
- Export Images: Đăng lên web
- Print Handout: In nhiều slide trên 1 trang

### Live Demo (3 phút)
1. Thêm notes cho mỗi slide
2. Slide Show → Presenter Console → Check laptop vs projector
3. File → Export as PDF → Kiểm tra
4. File → Export → PNG → 15 file ảnh
5. File → Print → Handout 6 slides/trang

### Pro-Tip (30 giây)
"Mẹo: Khi trình bày, nhấn B để screen đen (ẩn slide) — useful khi bạn muốn nói chuyện trực tiếp với khán giả mà không bị distraction. Nhấn W để screen trắng. Nhấn B hoặc W lần nữa để quay lại slide."

### Outro (30 giây)
"Kết thúc chương Impress! Bạn đã biết tạo slide, Master Slide, Animation, và Presenter Console. Bài tiếp theo, mình sẽ bắt đầu Draw — ứng dụng vẽ vector. Like & Subscribe!"

---
*Bài 18: Presenter Console & Export — Giáo Trình OpenOffice Toàn Diện*
