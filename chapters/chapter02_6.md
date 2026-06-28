# BÀI 8: Review, Comment & Track Changes

---

## 1. STORYTELLING: "Bản Thảo Mất Hết Comment Của Thầy"

Em Linh — sinh viên năm 3 Đại học Khoa học Xã hội & Nhân văn — kể: "Em nộp bản thảo luận văn cho thầy hướng dẫn. Thầy review xong, thêm comment gợi ý sửa. Em nhận lại file, mở ra... không thấy comment nào! Thầy nói: 'Em export PDF rồi gửi lại thầy. Comment nằm trong file .odt, export PDF sẽ mất!'"

Linh đã mắc lỗi: **export PDF mà không giữ lại comment**. Khi export PDF, Writer mặc định KHÔNG hiển thị comment. Để giữ comment, bạn phải chọn "Comments" trong tùy chọn export.

Mình chỉ cho Linh cách export PDF giữ comment, và cách dùng **Track Changes** để theo dõi các thay đổi. "Giờ em biết cách rồi, không bao giờ mất comment nữa!"

Bài này sẽ hướng dẫn bạn cách dùng **Review, Comment, và Track Changes** trong Writer — những tính năng cần thiết khi làm việc nhóm.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Review, Comment & Track Changes Trong Writer |
| Đối tượng | Sinh viên, Nhóm làm việc |
| Độ khó | ⭐⭐ (Cơ bản) |
| Thời gian học | 45 phút |
| Tiên quyết | Bài 3, 4 |
| Từ khóa | Comment, Track Changes, Review, Accept, Reject, Compare Document |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Comment** = Ghi chú bên lề, không thay đổi nội dung
2. **Track Changes** = Ghi lại mọi thay đổi (thêm, xóa, sửa)
3. **Accept/Reject** = Chấp nhận hoặc từ chối từng thay đổi
4. **Compare Document** = So sánh 2 version
5. **Export PDF giữ comment** = File → Export as PDF → Include Comments

### ASCII Art: Review System

```
┌─────────────────────────────────────────────────────────────────┐
│              WRITER REVIEW SYSTEM                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  COMMENT (Ghi chú):                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Đây là đoạn văn bản cần được review.                 │   │
│  │                                                         │   │
│  │  ┌──────────────────────┐                              │   │
│  │  │ 💬 Comment:          │                              │   │
│  │  │ "Cần thêm nguồn     │                              │   │
│  │  │  tham khảo cho đoạn  │                              │   │
│  │  │  này"                │                              │   │
│  │  └──────────────────────┘                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TRACK Changes (Theo dõi thay đổi):                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Đây là đoạn ← text bị XÓA (đỏ, gạch ngang)         │   │
│  │  Đây là đoạn ← text được THÊM (xanh, underline)       │   │
│  │                                                         │   │
│  │  → Mỗi thay đổi được ghi lại với tên người sửa       │   │
│  │  → Có thể Accept hoặc Reject từng thay đổi            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  COMPARE Document (So sánh):                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Version A (trước)  ←→  Version B (sau)               │   │
│  │  → Tự động hiển thị thay đổi                          │   │
│  │  → Accept/Reject từng thay đổi                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Thêm Comment

```
1. Chọn đoạn văn cần comment
2. Insert → Comment (hoặc Ctrl+Alt+C)
3. Hiện khung comment bên phải
4. Gõ nội dung comment
5. Click ra ngoài để đóng comment
```

**Quản lý Comment:**
```
- Right-click comment → Reply (trả lời comment)
- Right-click comment → Delete (xóa comment)
- View → Comments (hiển thị/ẩn tất cả comment)
- Click comment → Jump to comment location
```

### Bài tập 2: Bật Track Changes

```
1. Edit → Track Changes → Record Changes
2. Hoặc: Ctrl+Shift+C
3. Bây giờ mọi thay đổi sẽ được ghi lại
```

**Thử thay đổi:**
```
1. Gõ thêm chữ mới → Hiện màu xanh, underline
2. Xóa chữ cũ → Hiện màu đỏ, gạch ngang
3. Sửa chữ → Xóa cũ + Thêm mới
4. Mỗi thay đổi có tên người sửa + thời gian
```

**Hiển thị/Ẩn Track Changes:**
```
- Edit → Track Changes → Record Changes (bật/tắt)
- Edit → Track Changes → Show Changes (hiển thị/ẩn)
```

### Bài tập 3: Accept/Reject Changes

```
1. Edit → Track Changes → Accept or Reject Changes
2. Hiện dialog với danh sách thay đổi
3. Duyệt từng thay đổi:
   - Accept: Giữ thay đổi
   - Reject: Quay lại nội dung cũ
   - Accept All: Chấp nhận tất cả
   - Reject All: Từ chối tất cả
4. Close
```

**Accept/Reject nhanh:**
```
- Right-click trên text đã thay đổi → Accept Change / Reject Change
- Ctrl+Alt+A: Accept Change tiếp theo
- Ctrl+Alt+R: Reject Change tiếp theo
```

### Bài tập 4: Compare Document

```
1. Edit → Compare Document
2. Chọn file so sánh: "BảnGốc.odt"
3. Writer so sánh và hiển thị thay đổi
4. Accept/Reject từng thay đổi
```

### Bài tập 5: Export PDF Giữ Comment

```
1. File → Export as PDF
2. Tab "Initial View":
   - Show: Comments ✅
3. Tab "User Interface":
   - Display mode: "Use document settings"
4. Export → PDF giữ lại comment!
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Review Shortcuts

| Shortcut | Hành động |
|---|---|
| `Ctrl+Alt+C` | Thêm Comment |
| `Ctrl+Shift+C` | Bật/Tắt Track Changes |
| `Ctrl+Alt+A` | Accept Change tiếp theo |
| `Ctrl+Alt+R` | Reject Change tiếp theo |
| `Ctrl+F` | Find → Tìm trong comment |

### Best Practices

```
✅ NÊN:
  → Bật Track Changes khi review文档
  → Dùng Comment cho gợi ý, Track Changes cho thay đổi trực tiếp
  → Accept/Reject trước khi submit bản cuối
  → Export PDF giữ comment khi cần chia sẻ
  → Dùng Compare Document khi có nhiều version

❌ KHÔNG nên:
  → Export PDF mà không giữ comment
  → Bật Track Changes khi không cần (file sẽ nặng hơn)
  → Accept All mà không kiểm tra từng thay đổi
  → Để Track Changes bật khi gửi bản cuối
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn gửi bản thảo cho thầy review, thầy thêm comment gợi ý sửa. Bạn nhận lại file, export PDF... comment biến mất! Hoặc worse hơn: bạn bật Track Changes nhưng quên tắt, file gửi đi đầy vết đỏ xóa sửa. Hôm nay mình sẽ hướng dẫn Review, Comment, và Track Changes đúng cách."

### Concept (2 phút)
- Comment: Insert → Comment → Ghi chú bên lề
- Track Changes: Edit → Track Changes → Record Changes
- Accept/Reject: Chấp nhận hoặc từ chối thay đổi
- Compare Document: So sánh 2 version
- Export PDF giữ comment: Include Comments ✅

### Live Demo (4 phút)
1. Gõ văn bản → Insert → Comment → Gõ gợi ý
2. Bật Track Changes → Thêm/xóa text → Hiện màu đỏ/xanh
3. Accept/Reject từng thay đổi
4. Compare Document → So sánh 2 version
5. Export PDF → Include Comments → Kiểm tra kết quả

### Pro-Tip (30 giây)
"Mẹo: Khi gửi file cho người khác review, hãy gửi file .odt (không phải .docx). File .odt giữ được đầy đủ comment và track changes. File .docx khi mở trong Writer có thể mất một số tính năng review. Luôn gửi file gốc!"

### Outro (30 giây)
"Vậy là bạn đã biết cách dùng Review, Comment, và Track Changes trong Writer. Từ giờ, làm việc nhóm sẽ hiệu quả hơn rất nhiều! Kết thúc chương Writer, bài tiếp theo mình sẽ bắt đầu chương Calc — Bảng tính. Like & Subscribe!"

---
*Bài 8: Review, Comment & Track Changes — Giáo Trình OpenOffice Toàn Diện*
