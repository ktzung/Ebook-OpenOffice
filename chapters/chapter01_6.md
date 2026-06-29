# Bài 1.6: Page Setup, Chia trang (Page Break) & Chia cột (Columns)

---

## PHẦN A: STORYTELLING

### "Bản tin 2 cột, lật qua lật lại không đúng trang!"

Em Loan — nhân viên truyền thông tại công ty xây dựng — nhận nhiệm vụ soạn bản tin nội bộ 4 trang. Chị想 tạo layout 2 cột kiểu tờ báo. Nhưng khi chèn Page Break để bắt đầu trang mới, cột bị "trôi" sang trang khác, layout lộn xộn.

Nguyên nhân: Chị không phân biệt giữa **Page Break** và **Column Break**. Page Break bắt đầu TRANG mới, Column Break bắt đầu CỘT mới.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Layout 2 cột bị lệch trang |
| **Prerequisites** | Bài 1.1-1.5 |
| **Outcomes** | Thành thạo Page Setup, Page Break, Column Break, Multi-column layout |

### Page Break vs Column Break

```
┌─────────────────────────────────────────────────────────────┐
│           PAGE BREAK vs COLUMN BREAK                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PAGE BREAK: Bắt đầu TRANG mới                            │
│  ┌─────────────────────┐                                   │
│  │ Trang 1             │                                   │
│  │ ...nội dung...      │                                   │
│  │ [PAGE BREAK]        │                                   │
│  └─────────────────────┘                                   │
│  ┌─────────────────────┐                                   │
│  │ Trang 2             │                                   │
│  │ ...nội dung mới...  │                                   │
│  └─────────────────────┘                                   │
│                                                             │
│  COLUMN BREAK: Bắt đầu CỘT mới trong cùng trang           │
│  ┌────────────┬────────────┐                               │
│  │ Cột 1      │ Cột 2      │                               │
│  │ ...        │ ...        │                               │
│  │ [COLUMN    │            │                               │
│  │  BREAK]    │            │                               │
│  └────────────┴────────────┘                               │
│                                                             │
│  MULTI-COLUMN LAYOUT:                                       │
│  ┌──────────┬──────────┬──────────┐                        │
│  │ Cột 1    │ Cột 2    │ Cột 3    │                        │
│  │ (newspaper│ style)   │ layout   │                        │
│  └──────────┴──────────┴──────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Page Setup | Format → Page | — |
| Page Break | Insert → More Breaks → Page Break | `Ctrl+Enter` |
| Column Break | Insert → More Breaks → Column Break | — |
| Columns | Format → Columns | — |
| Landscape/Portrait | Format → Page → Tab Page → Orientation | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Page Setup — Đặt lề và oriention**

```
1. Format → Page
2. Tab "Page":
   - Width: 21cm (A4)
   - Height: 29.7cm (A4)
   - Orientation: Portrait
3. Tab "Margins":
   - Left: 3cm (chuẩn hành chính VN)
   - Right: 2cm
   - Top: 2cm
   - Bottom: 2cm
4. OK
```

**Bước 2: Tạo Page Break**

```
1. Đặt con trỏ cuối trang 1
2. Insert → More Breaks → Insert Break
3. Type: Page Break
4. OK → Bắt đầu trang mới
```

**Bước 3: Tạo layout 2 cột**

```
1. Chọn toàn bộ (Ctrl+A)
2. Format → Columns
3. Number of columns: 2
4. Width: Equal width (5.25cm mỗi cột)
5. Spacing between columns: 1cm
6. OK
```

**Bước 4: Column Break — Chuyển sang cột mới**

```
1. Đặt con trỏ nơi muốn chuyển cột
2. Insert → More Breaks → Insert Break
3. Type: Column Break
4. OK → Text bắt đầu từ cột mới
```

**Bước 5: Landscape cho trang có bảng rộng**

```
1. Đặt con trỏ ở trang cần Landscape
2. Format → Page → Tab "Page"
3. Orientation: Landscape
4. OK → Chỉ trang hiện tại chuyển Landscape
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         PAGE SETUP CHUẨN VĂN BẢN HÀNH CHÍNH                │
├─────────────────────────────────────────────────────────────┤
│  A4 PORTRAIT:     21cm × 29.7cm                           │
│  Lề trái:         3cm (chuẩn hành chính)                  │
│  Lề phải:         2cm                                      │
│  Lề trên:         2cm                                      │
│  Lề dưới:         2cm                                      │
│                                                             │
│  MULTI-COLUMN:                                              │
│  → 2 cột: Báo cáo, bản tin                                │
│  → 3 cột: Tờ rơi, brochure                                │
│  → Newspaper: Text bọc quanh cột tự động                  │
│                                                             │
│  LANDSCAPE: Dùng khi cần bảng rộng > 16cm                 │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Để chuyển 1 trang sang Landscape mà không ảnh hưởng trang khác, đặt con trỏ ở trang đó → Format → Page → Landscape. Writer tự động tạo Section Break ngầm cho bạn!

### 📋 CheatSheet Phím tắt Bài 1.6

| Phím tắt | Hành động |
|---|---|
| `Ctrl+Enter` | Page Break |
| `Insert → More Breaks` | Column Break, Section Break |
| `Format → Page` | Page Setup |
| `Format → Columns` | Chia cột |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn tạo bản tin 2 cột, Page Break bị lệch trang? Layout lộn xộn? Hôm nay mình sẽ hướng dẫn Page Setup, Page Break, và Columns — 3 công cụ giúp bạn tạo layout phức tạp trong Writer."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Format → Page → Margins | "Đặt lề chuẩn hành chính: trái 3cm, phải 2cm" |
| 0:50 | Ctrl+Enter → Page Break | "Tạo trang mới bằng Page Break" |
| 1:10 | Format → Columns → 2 columns | "Chia 2 cột kiểu báo" |
| 1:30 | Column Break | "Chuyển sang cột mới" |
| 1:50 | Landscape | "Chuyển trang ngang cho bảng rộng" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Header/Footer phức tạp** — trang chẵn/lẻ, bỏ đánh số trang bìa. Like & Subscribe!"

---
*Bài 1.6: Page Setup, Page Break & Columns — ROADMAP OpenOffice*
