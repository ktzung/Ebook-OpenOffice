# Bài 1.4: Tìm kiếm và Thay thế (Find & Replace) nâng cao với Regular Expressions

---

## PHẦN A: STORYTELLING

### "Thay 500 tên 'Cty' thành 'Công ty' — gõ tay mất nửa ngày!"

Em Phong — thực tập sinh tại Phòng Hành chính — nhận file danh sách 500 nhân viên. Trong cột "Đơn vị công tác", tất cả đều viết tắt "Cty ABC", "Cty DEF"... Sếp yêu cầu: "Thay tất cả 'Cty' thành 'Công ty' cho chuẩn."

Phong dùng Find & Replace (Ctrl+H) thay "Cty" → "Công ty". Xong! Nhưng kiểm tra lại — có chỗ bị thay sai: "Bệnh viện Cty" → "Bệnh viện Công ty" (sai!).

Mình hướng dẫn: "Em cần dùng **Regular Expression (Regex)** để tìm chính xác 'Cty' đứng đầu từ."

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Thay text hàng loạt nhưng bị thay sai chỗ |
| **Prerequisites** | Bài 1.1-1.3 |
| **Outcomes** | Thành thạo Find & Replace, biết 5 Regex pattern phổ biến |

### 5 Regex Pattern phổ biến

```
┌─────────────────────────────────────────────────────────────┐
│              5 REGEX PATTERN PHỔ BIẾN                       │
├─────────────────────────────────────────────────────────────┤
│  1. . (dot) — Ký tự bất kỳ:                               │
│     "h.t" → tìm "hat", "hit", "hot"                       │
│                                                             │
│  2. \d — Chữ số (digit):                                   │
│     "\d+" → tìm "123", "456", "2026"                      │
│                                                             │
│  3. \w — Chữ cái/underscore:                               │
│     "\w+" → tìm "hello", "OpenOffice"                     │
│                                                             │
│  4. ^ — Đầu dòng:                                          │
│     "^Cty" → tìm "Cty" ở ĐẦU dòng                        │
│                                                             │
│  5. $ — Cuối dòng:                                         │
│     "Cty$" → tìm "Cty" ở CUỐI dòng                       │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Mở Find & Replace | Edit → Find & Replace | `Ctrl+H` |
| Mở Find toolbar | Edit → Find Toolbar | `Ctrl+F` |
| Bật Regex | Other options → ☑ Regular expressions | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Mở Find & Replace**

```
1. Ctrl+H → Hiện dialog Find & Replace
2. Search: "Cty"
3. Replace: "Công ty"
4. Nhấn "Replace All" → Tất cả "Cty" bị thay
5. Kiểm tra: "BV Cty" → "BV Công ty" (SAI!)
```

**Bước 2: Undo và dùng Regex**

```
1. Ctrl+Z → Undo tất cả
2. Ctrl+H → Other options → ☑ Regular expressions
3. Search: ^Cty      ← Regex: "Cty" ở đầu dòng
4. Replace: Công ty
5. Replace All → "Cty ABC" → "Công ty ABC" (ĐÚNG!)
                   "BV Cty" → KHÔNG bị thay (ĐÚNG!)
```

**Bước 3: Tìm và thay thế số điện thoại**

```
1. Ctrl+H → Regular expressions ✅
2. Search: \d{10}    ← Tìm 10 chữ số liên tiếp
3. Replace: [SĐT]
4. Replace All → Tất cả SĐT bị che
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         FIND & REPLACE + REGEX CHEAT SHEET                  │
├─────────────────────────────────────────────────────────────┤
│  REGEX SYMBOLS:                                            │
│  ┌──────────┬───────────────────────────────────────────┐  │
│  │ Symbol   │ Ý nghĩa                                   │  │
│  ├──────────┼───────────────────────────────────────────┤  │
│  │ .        │ Ký tự bất kỳ (trừ newline)               │  │
│  │ \d       │ Digit (0-9)                               │  │
│  │ \w       │ Word character (a-z, A-Z, 0-9, _)        │  │
│  │ ^        │ Đầu dòng                                  │  │
│  │ $        │ Cuối dòng                                 │  │
│  │ +        │ 1 hoặc nhiều lần                          │  │
│  │ {n}      │ Đúng n lần                                │  │
│  └──────────┴───────────────────────────────────────────┘  │
│                                                             │
│  OPTIONS:                                                   │
│  ☑ Regular expressions    → Bật Regex                     │
│  ☑ Match case             → Phân biệt hoa/thường         │
│  ☑ Current selection only → Chỉ trong vùng chọn          │
│  ☑ Whole words only       → Chỉ từ nguyên                │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Khi thay thế hàng loạt, LUÔN dùng **"Current selection only"** nếu chỉ muốn thay trong 1 phần. Hoặc dùng **Undo (Ctrl+Z)** nếu thay sai. **KHÔNG BAO GIỜ** nhấn Replace All mà không test trước!

### 📋 CheatSheet Phím tắt Bài 1.4

| Phím tắt | Hành động |
|---|---|
| `Ctrl+H` | Find & Replace |
| `Ctrl+F` | Find (chỉ tìm) |
| `Ctrl+Z` | Undo |
| `F3` | Find Next |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn thay 500 tên 'Cty' thành 'Công ty', kết quả bị thay sai chỗ? Hôm nay mình sẽ hướng dẫn **Find & Replace nâng cao với Regular Expressions**!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Ctrl+H → Thay "Cty" | "Thử thay thường — bị sai chỗ!" |
| 0:50 | Ctrl+Z → Regex ✅ | "Undo, bật Regular Expressions" |
| 1:05 | Search: ^Cty | "Dùng ^Cty — chỉ tìm Cty ở đầu dòng" |
| 1:20 | Replace All → OK | "Thay thế xong — ĐÚNG!" |

### 👋 Outro

> "Kết thúc Giai đoạn 1.1! Bài tiếp theo, mình sẽ bắt đầu **Styles & Formatting**. Like & Subscribe!"

---
*Bài 1.4: Find & Replace với Regex — ROADMAP OpenOffice*
