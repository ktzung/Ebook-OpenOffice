# BÀI 17: Animation & Transition

---

## 1. STORYTELLING: "Slide 'Bay' Từ 20 Direction Khác Nhau"

Em Sơn — sinh viên năm 3 Đại học Truyền thông — kể: "Mình làm slide thuyết trình môn Media. Mình thêm animation cho TỪNG bullet point:Appear, Fly In, Bounce, Zoom, Spin... Mỗi point một animation khác nhau. Kết quả? Slide chạy như phim hoạt hình, giảng viên phải nói: 'Em ơi, tắt hết animation đi,老师 không đọc được!'"

Sơn đã mắc lỗi: **quá nhiều animation**. Animation trong presentation chỉ nên là **hỗ trợ**, không phải **trò giải trí**. Quá nhiều animation gây phân tâm và làm mất chuyên nghiệp.

Bài này sẽ hướng dẫn bạn cách dùng **Animation** và **Transition** một cách chuyên nghiệp trong Impress.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Animation & Transition Trong Impress |
| Đối tượng | Sinh viên, Nhân viên văn phòng |
| Độ khó | ⭐⭐ (Cơ bản) |
| Thời gian học | 45 phút |
| Tiên quyết | Bài 15, 16 |
| Từ khóa | Animation, Transition, Entrance, Emphasis, Exit, Motion Path, AutoPlay, Click |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **Transition** = Hiệu ứng chuyển slide (Fade, Wipe, Slide, Push)
2. **Animation** = Hiệu ứng cho đối tượng trên slide (Appear, Fly, Zoom)
3. **Entrance** = Hiệu ứng xuất hiện
4. **Emphasis** = Hiệu ứng nhấn mạnh
5. **Exit** = Hiệu ứng biến mất

### ASCII Art: Animation & Transition

```
┌─────────────────────────────────────────────────────────────────┐
│              ANIMATION & TRANSITION SYSTEM                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TRANSITIONS (Chuyển slide):                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Slide 1    ──Fade──▶    Slide 2    ──Wipe──▶  Slide 3 │   │
│  │                                                         │   │
│  │  TYPES:                                                 │   │
│  │  • Fade: Mờ dần                                       │   │
│  │  • Wipe: Quét từ trái sang phải                       │   │
│  │  • Slide: Trượt sang                                  │   │
│  │  • Push: Đẩy sang                                     │   │
│  │  • Cover: Phủ lên                                     │   │
│  │  • Dissolve: tan dần                                  │   │
│  │  • None: Không transition                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ANIMATIONS (Cho đối tượng):                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ENTRANCE (Xuất hiện):                                 │   │
│  │  • Appear: Hiện ra                                    │   │
│  │  • Fly In: Bay vào từ cạnh                            │   │
│  │  • Zoom: Phóng to                                     │   │
│  │  • Fade In: Mờ dần hiện ra                            │   │
│  │                                                         │   │
│  │  EMPHASIS (Nhấn mạnh):                                │   │
│  │  • Grow: Phóng to                                     │   │
│  │  • Spin: Quay                                         │   │
│  │  • Color: Đổi màu                                     │   │
│  │                                                         │   │
│  │  EXIT (Biến mất):                                     │   │
│  │  • Disappear: Biến mất                                │   │
│  │  • Fly Out: Bay ra                                    │   │
│  │  • Fade Out: Mờ dần biến mất                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TRIGGER:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  On Click: Chạy khi nhấp chuột                         │   │
│  │  With Previous: Chạy cùng hiệu ứng trước              │   │
│  │  After Previous: Chạy sau hiệu ứng trước              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Thêm Transition

```
1. Chọn slide cần thêm transition
2. Slide Show → Slide Transition
3. Chọn hiệu ứng: "Fade"
4. Speed: Medium
5. Apply to All Slides (nếu muốn tất cả cùng transition)
```

**Các Transition phổ biến:**
```
- Fade: Mờ dần — Nhẹ nhàng, chuyên nghiệp ✅
- Wipe: Quét — Nhanh gọn, hiện đại ✅
- Slide: Trượt — Tự nhiên
- Push: Đẩy — Mạnh mẽ
- None: Không transition — Đơn giản nhất ✅
```

### Bài tập 2: Thêm Animation

```
1. Chọn đối tượng (text box, ảnh, shape)
2. Slide Show → Custom Animation
3. Add → Entrance → "Appear"
4. Speed: Medium
5. Trigger: "On Click"
```

**Thêm nhiều animation:**
```
1. Chọn bullet point 1 → Add → Entrance → Appear
2. Chọn bullet point 2 → Add → Entrance → Appear
3. Chọn bullet point 3 → Add → Entrance → Appear
4. Reorder: Kéo lên/xuống để sắp xếp thứ tự
5. Trigger: Point 1 = On Click, Point 2 = After Previous, Point 3 = After Previous
```

### Bài tập 3: Animation Chuyên Nghiệp

**Tạo hiệu ứng "reveal":**
```
1. Tạo text box với 3 bullet points
2. Chọn text box → Custom Animation
3. Add → Entrance → "Appear"
4. Direction: "From Left"
5. Trigger: On Click
6. Speed: Medium
→ Mỗi lần nhấp chuột, 1 bullet point hiện ra!
```

### Bài tập 4: Xóa & Chỉnh Sửa Animation

```
1. Custom Animation → Chọn animation cần xóa
2. Remove (hoặc Delete key)
3. Hoặc: Chọn animation → Change → Chọn hiệu ứng mới
4. Hoặc: Double-click animation → Thay đổi speed, trigger
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Animation Rules

```
┌─────────────────────────────────────────────────────────────┐
│              ANIMATION RULES                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ NÊN DÙNG:                                               │
│  → Fade In/Out cho bullet points                            │
│  → Appear cho nội dung reveal từng phần                    │
│  → Slide cho transitions giữa slide                        │
│  → 1-2 types animation per slide                           │
│                                                             │
│  ❌ KHÔNG NÊN DÙNG:                                         │
│  → Spin, Bounce, Fly — quá lòe loẹt                       │
│  → Quá nhiều animation (>3 types)                         │
│  → Animation cho MỌI đối tượng                             │
│  → Sound effects (trừ khi thật sự cần)                    │
│                                                             │
│  🎯 QUY TẮC:                                                │
│  → Animation hỗ trợ nội dung, không thay thế              │
│  → Nếu slide có thể hoạt động tốt KHÔNG animation → OK   │
│  → Practice: Nếu animation mất >5s → quá dài             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Dùng transition nhất quán cho tất cả slide
  → Fade hoặc None cho presentation chuyên nghiệp
  → Appear cho bullet points (reveal từng phần)
  → Set speed: Medium (không quá nhanh, không quá chậm)
  → Apply to All Slides khi dùng cùng transition

❌ KHÔNG nên:
  → Mỗi slide 1 transition khác nhau
  → Quá nhiều animation types
  → Animation speed: Very Slow hoặc Very Fast
  → Dùng sound effects cho animation
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn thêm animation cho từng bullet point: Appear, Fly In, Bounce, Zoom, Spin... Slide chạy như phim hoạt hình! Giảng viên nói: 'Em ơi, tắt hết đi!' Đủ rồi! Hôm nay mình sẽ hướng dẫn Animation & Transition CHUYÊN NGHIỆP."

### Concept (2 phút)
- Transition: Fade, Wipe, Slide, Push, None
- Animation: Appear, Fly, Zoom, Fade
- Trigger: On Click, After Previous, With Previous
- Speed: Slow, Medium, Fast
- Rule: Ít hơn là nhiều hơn

### Live Demo (3 phút)
1. Slide 1: Transition → Fade → Medium
2. Text box → Custom Animation → Appear
3. Bullet points → Appear → After Previous
4. Thêm 1 ảnh → Fly In → On Click
5. So sánh: Slide có animation vs quá nhiều animation

### Pro-Tip (30 giây)
"Mẹo: Nếu bạn không chắc nên dùng animation nào, hãy dùng FADE. Fade là animation an toàn nhất — nhẹ nhàng, chuyên nghiệp, phù hợp mọi ngữ cảnh. Khi nào bạn chắc chắn cần animation mạnh hơn, hãy thử các loại khác."

### Outro (30 giây)
"Vậy là bạn đã biết dùng Animation & Transition trong Impress. Bài tiếp theo — bài cuối cùng về Impress — mình sẽ hướng dẫn Presenter Console và Export PDF. Like & Subscribe!"

---
*Bài 17: Animation & Transition — Giáo Trình OpenOffice Toàn Diện*
