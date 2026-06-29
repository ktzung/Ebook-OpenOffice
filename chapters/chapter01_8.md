# Bài 1.8: Tạo Mục lục tự động (TOC) & Danh mục bảng biểu/hình ảnh

---

## PHẦN A: STORYTELLING

### "Luận văn 100 trang, mục lục viết tay — thầy bảo: 'Làm lại!'"

Em Lan — sinh viên năm 4 — viết luận văn tốt nghiệp. Em tự tạo mục lục bằng cách gõ tay: "Chương 1: Giới thiệu ............ 5", "Chương 2: Lý thuyết ............ 12"... Mất 2 tiếng, rồi phải cập nhật lại khi thêm trang.

Thầy hướng dẫn: "Em ơi, Writer có **TOC tự động**. Chỉ cần dùng Heading Styles cho tiêu đề, rồi Insert → TOC — mục lục tự tạo, tự cập nhật khi sửa!"

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Mục lục viết tay, cập nhật thủ công |
| **Prerequisites** | Bài 1.5 (Styles), Bài 1.7 (Header/Footer) |
| **Outcomes** | Tạo TOC tự động, Danh mục bảng biểu, Danh mục hình ảnh |

### TOC (Table of Contents) — Cơ chế hoạt động

```
┌─────────────────────────────────────────────────────────────┐
│           TOC TỰ ĐỘNG — CƠ CHẾ HOẠT ĐỘNG                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BƯỚC 1: Dùng Heading Styles                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Heading 1 → "Chương 1: Giới thiệu"               │   │
│  │  Heading 2 → "1.1 Bối cảnh"                        │   │
│  │  Heading 3 → "1.1.1 Mục tiêu nghiên cứu"          │   │
│  └─────────────────────────────────────────────────────┘   │
│                          │                                  │
│                          ▼                                  │
│  BƯỚC 2: Insert → Index and Tables → TOC                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Writer tự động:                                    │   │
│  │  → Quét tất cả Heading 1, 2, 3                     │   │
│  │  → Ghi lại số trang tương ứng                      │   │
│  │  → Tạo mục lục với dots leader                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                          │                                  │
│                          ▼                                  │
│  BƯỚC 3: Khi sửa document → Right-click TOC → Update      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  MỤC LỤC:                                           │   │
│  │  Chương 1: Giới thiệu ..................... 5      │   │
│  │    1.1 Bối cảnh .......................... 5       │   │
│  │    1.2 Mục tiêu nghiên cứu ............... 7       │   │
│  │  Chương 2: Phương pháp nghiên cứu ........ 12      │   │
│  │  Chương 3: Kết quả ....................... 25      │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Insert TOC | Insert → Index and Tables → TOC | — |
| Update TOC | Right-click TOC → Update Index | `F9` |
| Insert Table of Figures | Insert → Index and Tables → Table of Figures | — |
| Insert Table of Tables | Insert → Index and Tables → Table of Tables | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Đảm bảo đã dùng Heading Styles**

```
1. Ctrl+F10 → Hiện Formatting Marks
2. Kiểm tra: Mỗi tiêu đề chương phải là Heading 1
3. Mỗi tiêu đề phần phải là Heading 2
4. Mỗi tiêu đề mục phải là Heading 3
```

**Bước 2: Insert TOC**

```
1. Đặt con trỏ nơi muốn chèn TOC (thường ở trang 2-3)
2. Insert → Index and Tables → Index and Tables
3. Tab "Type": Table of Contents
4. Tab "Entries":
   - Level 1: Heading 1 → Show: Page Number → Tabs: Dots Leader
   - Level 2: Heading 2 → Show: Page Number → Tabs: Dots Leader
   - Level 3: Heading 3 → Show: Page Number → Tabs: Dots Leader
5. Tab "Styles":
   - Heading 1: Bold, 14pt
   - Heading 2: Regular, 12pt
   - Heading 3: Italic, 11pt
6. OK
```

**Bước 3: Update TOC khi sửa document**

```
1. Right-click TOC → Update Index/Table
2. Hoặc: F9
3. TOC tự động cập nhật số trang!
```

**Bước 4: Tạo Table of Figures (Danh mục hình ảnh)**

```
1. Đặt con trỏ sau TOC
2. Insert → Index and Tables → Table of Figures
3. Category: "Illustration"
4. OK
```

**Bước 5: Đánh Caption cho hình ảnh**

```
1. Click vào ảnh
2. Insert → Caption
3. Label: "Hình"
4. Numbering: Automatic
5. Position: Below
6. OK → Hiện: "Hình 1: Mô tả ảnh"
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         TOC CHO LUẬN VĂN/BÁO CÁO                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  MỤC LỤC (Table of Contents):                              │
│  Chương 1: Giới thiệu ..................... 5             │
│    1.1 Bối cảnh .......................... 5              │
│    1.2 Mục tiêu nghiên cứu ............... 7              │
│  Chương 2: Phương pháp nghiên cứu ........ 12             │
│                                                             │
│  DANH MỤC HÌNH ẢNH (Table of Figures):                    │
│  Hình 1: Sơ đồ nghiên cứu ............... 8              │
│  Hình 2: Kết quả thực nghiệm ............. 15             │
│                                                             │
│  DANH MỤC BẢNG BIỂU (Table of Tables):                    │
│  Bảng 1: Đặc điểm mẫu nghiên cứu ........ 10             │
│  Bảng 2: Kết quả so sánh ................. 18             │
│                                                             │
│  ✅ PHẢI dùng Heading Styles cho tiêu đề                  │
│  ✅ Right-click → Update khi sửa document                  │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** TOC chỉ hoạt động khi bạn dùng **Heading Styles** (Heading 1, 2, 3). Nếu bạn chỉ format thủ công Bold + Size lớn, Writer **KHÔNG** nhận ra đó là heading và TOC sẽ **KHÔNG** liệt kê!

### 📋 CheatSheet Phím tắt Bài 1.8

| Phím tắt | Hành động |
|---|---|
| `F9` | Cập nhật TOC/Fields |
| `Insert → Index and Tables` | Tạo TOC, Table of Figures |
| `Right-click TOC` | Update/Index/Delete |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn viết mục lục 100 trang bằng tay, mất 2 tiếng, rồi phải cập nhật lại khi thêm trang? Đủ rồi! Hôm nay mình sẽ hướng dẫn **TOC tự động** — Writer tự tạo mục lục, tự cập nhật số trang!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Ctrl+F10 → Kiểm tra Heading Styles | "Đảm bảo đã dùng Heading Styles" |
| 0:50 | Insert → Index and Tables → TOC | "Insert TOC tự động" |
| 1:10 | Tab Entries → Dots Leader | "Thêm dots leader cho mục lục" |
| 1:30 | OK → Mục lục hiện ra | "Xem kết quả — mục lục tự tạo!" |
| 1:50 | Right-click → Update | "Khi sửa, Right-click → Update" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Footnotes/Endnotes và Trích dẫn tài liệu**. Like & Subscribe!"

---
*Bài 1.8: Tạo Mục lục tự động (TOC) — ROADMAP OpenOffice*
