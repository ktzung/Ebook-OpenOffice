# Bài 3.5: Slide Transitions & Custom Animations — Điều hướng sự chú ý

---

## PHẦN A: STORYTELLING

### "Slide 'bay' từ 20 hướng khác nhau — giảng viên nói: 'Tắt hết đi!'"

Em Sơn — sinh viên — thêm animation cho TỪNG bullet: Appear, Fly In, Bounce, Zoom, Spin... Mỗi point 1 animation. Kết quả? Slide chạy như phim hoạt hình, giảng viên nói: "Em ơi, tắt hết animation đi,老师 không đọc được!"

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Slide chạy như phim hoạt hình |
| **Prerequisites** | Bài 3.1-3.4 |
| **Outcomes** | Slide Transitions, Custom Animations, Trigger |

### Transitions vs Animations

```
TRANSITIONS: Chuyển slide (Fade, Wipe, Slide)
ANIMATIONS: Hiệu ứng cho đối tượng trên slide (Appear, Fly)
TRIGGER: On Click, After Previous, With Previous
SPEED: Slow, Medium, Fast
```

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

**Bước 1: Thêm Transition**

```
1. Chọn slide
2. Slide Show → Slide Transition
3. Chọn: "Fade" → Speed: Medium
4. Apply to All Slides
```

**Bước 2: Thêm Animation**

```
1. Chọn text box
2. Slide Show → Custom Animation
3. Add → Entrance → "Appear"
4. Trigger: On Click
```

**Bước 3: Bullet Reveal**

```
1. Chọn text box với 3 bullet points
2. Custom Animation → Add → Appear
3. Trigger: On Click (bullet 1), After Previous (2, 3)
4. Mỗi lần click = 1 bullet hiện ra
```

**Bước 4: Xóa Animation**

```
1. Custom Animation → Chọn animation
2. Remove
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

```
┌─────────────────────────────────────────────────────────────┐
│         TRANSITION & ANIMATION CHEAT SHEET                  │
├─────────────────────────────────────────────────────────────┤
│  TRANSITION:     Slide Show → Slide Transition             │
│  ANIMATION:      Slide Show → Custom Animation             │
│  TRIGGER:        On Click / After Previous / With Previous │
│  SPEED:          Slow / Medium / Fast                      │
│  REMOVE:         Custom Animation → Remove                 │
│                                                             │
│  ✅ Dùng Fade cho transition (chuyên nghiệp)              │
│  ✅ Dùng Appear cho bullet reveal                          │
│  ❌ KHÔNG dùng Spin, Bounce, Fly (quá lòe loẹt)          │
└─────────────────────────────────────────────────────────────┘
```

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Slide chạy như phim hoạt hình? Giảng viên nói: 'Tắt hết đi!' Hôm nay mình sẽ hướng dẫn **Transitions & Animations** — chuyên nghiệp, không gây buồn ngủ!"

### 💻 Thân bài

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Slide Transition → Fade | "Fade nhẹ nhàng" |
| 0:50 | Custom Animation → Appear | "Bullet reveal" |
| 1:10 | Trigger: On Click | "Kiểm soát khi nào hiện" |
| 1:30 | So sánh slide có/không animation | "Ít hơn là nhiều hơn" |

### 👋 Outro

> "Bài tiếp theo — bài cuối cùng về Impress — mình sẽ hướng dẫn **Presenter Console & Export PDF**. Like & Subscribe!"

---
*Bài 3.5: Transitions & Animations — ROADMAP OpenOffice*
