# Bài 1.7: Quản lý Header/Footer phức tạp — Trang chẵn/lẻ, bỏ đánh số trang bìa

---

## PHẦN A: STORYTELLING

### "Báo cáo 50 trang, trang bìa có số trang '1' — sếp không hài lòng!"

Em Hùng — nhân viên phòng Kế hoạch — nộp báo cáo tổng kết năm 50 trang. Sếp mở ra, trang đầu tiên hiện số trang "1" ở footer. Sếp nói: "Trang bìa không nên có số trang. Số trang phải bắt đầu từ trang 2."

Hùng bối rối: "Sao em tắt số trang ở trang 1 mà toàn bộ 50 trang đều bị tắt?"

Nguyên nhân: Hùng không biết về **Page Styles**. Trong Writer, trang bìa dùng Page Style "First Page" (không có footer), các trang sau dùng "Default Page Style" (có footer + page number).

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Số trang hiển thị trên trang bìa |
| **Prerequisites** | Bài 1.1-1.6 |
| **Outcomes** | Thành thạo Header/Footer, Page Styles, bỏ đánh số trang bìa, trang chẵn/lẻ |

### Page Styles trong Writer

```
┌─────────────────────────────────────────────────────────────┐
│           PAGE STYLES TRONG WRITER                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TRANG BÌA:                                                 │
│  → Page Style: "First Page"                                │
│  → KHÔNG có Header/Footer                                  │
│  → KHÔNG có Page Number                                    │
│                                                             │
│  TRANG NỘI DUNG:                                            │
│  → Page Style: "Default Style"                             │
│  → CÓ Header: "Báo cáo tổng kết năm 2026"                 │
│  → CÓ Footer: "Trang [số trang]"                          │
│                                                             │
│  TRANG CHẴN/LE:                                             │
│  → Left Page: Footer bên trái                              │
│  → Right Page: Footer bên phải                             │
│  → Dùng cho: Sách, luận văn in 2 mặt                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Bật Header | Insert → Header → Default | — |
| Bật Footer | Insert → Footer → Default | — |
| Thêm Page Number | Insert → Page Number | — |
| Sửa Page Style | Format → Page Style | — |
| Different First Page | Format → Page Style → Header → ☑ Different First Page | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Bật Header/Footer**

```
1. Insert → Header → Default
2. Insert → Footer → Default
3. Click vào Header → Gõ: "BÁO CÁO TỔNG KẾT NĂM 2026"
4. Format: Arial 9pt, Italic, Gray
```

**Bước 2: Thêm Page Number**

```
1. Click vào Footer
2. Insert → Page Number
3. Hoặc: Insert → Field → Page Number
4. Hiện số trang tự động
```

**Bước 3: Bỏ Page Number ở trang bìa**

```
1. Đặt con trỏ ở trang bìa
2. Format → Page Style → Tab "Header"
3. Tích: "Header" ✅
4. Tích: "Different First Page" ✅
5. OK → Trang 1 KHÔNG có Header/Footer
6. Trang 2 trở đi CÓ Header/Footer
```

**Bước 4: Thêm Page Count ("Trang 1/50")**

```
1. Click vào Footer
2. Gõ: "Trang "
3. Insert → Field → Page Number
4. Gõ: " / "
5. Insert → Field → Page Count
6. Kết quả: "Trang 1 / 50"
```

**Bước 5: Section Break — Header riêng cho từng chương**

```
1. Đặt con trỏ cuối chương 1
2. Insert → More Breaks → Section Break (Next Page)
3. Click vào Header của section mới
4. Gõ: "CHƯƠNG 2: KẾT QUẢ"
5. Section này có Header riêng!
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         HEADER/FOOTER CHO LUẬN VĂN/BÁO CÁO                 │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐   │
│  │  HEADER: Báo cáo tổng kết năm 2026        [Left]   │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │                                                     │   │
│  │  TRANG BÌA: Page Style = "First Page"              │   │
│  │  → KHÔNG Header, KHÔNG Footer                      │   │
│  │  → KHÔNG Page Number                                │   │
│  │                                                     │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │                                                     │   │
│  │  TRANG NỘI DUNG: Page Style = "Default"            │   │
│  │  → CÓ Header + Footer                               │   │
│  │  → Page Number: "Trang 2 / 50"                     │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  DIFFERENT FIRST PAGE:                                      │
│  → Trang đầu = "First Page" (no header/footer)            │
│  → Trang 2+ = "Default" (with header/footer)              │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** **KHÔNG BAO GIỜ** gõ số trang thủ công! Dùng Insert → Page Number. Khi thêm/bớt trang, số trang tự động cập nhật. Gõ thủ công = sai khi sửa document!

### 📋 CheatSheet Phím tắt Bài 1.7

| Phím tắt | Hành động |
|---|---|
| `Insert → Header/Footer` | Bật Header/Footer |
| `Insert → Page Number` | Thêm Page Number |
| `Insert → Field → Page Count` | Thêm Page Count |
| `F9` | Cập nhật Fields |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn nộp báo cáo 50 trang, sếp hỏi: 'Sao trang bìa có số trang?' Hôm nay mình sẽ hướng dẫn Header/Footer phức tạp — bỏ đánh số trang bìa, trang chẵn/lẻ."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Insert → Header/Footer | "Bật Header và Footer" |
| 0:50 | Insert → Page Number | "Thêm Page Number" |
| 1:10 | Different First Page ✅ | "Bỏ Header/Footer ở trang bìa" |
| 1:30 | Page Count | "Thêm Page Count: Trang 1/50" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Tạo Mục lục tự động (TOC)**. Like & Subscribe!"

---
*Bài 1.7: Header/Footer Phức tạp — ROADMAP OpenOffice*
