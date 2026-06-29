# Bài 1.5: Hiểu sâu về Styles & Formatting — Tự động hóa Heading 1, 2, 3

---

## PHẦN A: STORYTELLING

### "Luận văn 100 trang, thay font phải làm lại từ đầu!"

Em Phong — sinh viên năm 4 Đại học Bách Khoa — viết luận văn tốt nghiệp 100 trang. Thầy hướng dẫn bảo: "Thay font Times New Roman size 12, tiêu đề Arial size 14." Em format xong. 2 tuần sau, thầy bảo: "Thay font sang TNR size 11, dòng 2.0." Em ngồi format lại từng trang... 3 ngày!

Phong không biết về **Styles**. Nếu biết, em chỉ cần thay Style "Heading 1" — toàn bộ 100 trang tự động cập nhật trong 5 phút.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Luận văn 100 trang, format lại thủ công mất 3 ngày |
| **Prerequisites** | Bài 1.1-1.4 |
| **Outcomes** | Thành thạo Paragraph Styles, tạo Heading 1-3, áp dụng cho toàn bộ document |

### Styles System trong Writer

```
┌─────────────────────────────────────────────────────────────┐
│              STYLES SYSTEM TRONG WRITER                     │
├─────────────────────────────────────────────────────────────┤
│  4 LOẠI STYLES:                                             │
│                                                             │
│  1. PARAGRAPH STYLES (¶):                                  │
│     → Heading 1, Heading 2, Heading 3, Text Body           │
│     → Định dạng TOÀN BỘ đoạn văn                          │
│     → F11 → First icon (¶)                                │
│                                                             │
│  2. CHARACTER STYLES (A):                                   │
│     → Emphasis, Strong, Source Text                        │
│     → Định dạng TỪNG CHỮ trong đoạn                      │
│                                                             │
│  3. FRAME STYLES:                                           │
│     → Định dạng khung chứa ảnh/text box                  │
│                                                             │
│  4. PAGE STYLES:                                            │
│     → Định dạng TRANG (lề, header, footer)               │
│                                                             │
│  QUY TẮC VÀNG:                                              │
│  → Luôn dùng Styles thay vì format thủ công              │
│  → Thay Style 1 lần = Thay TOÀN BỘ document              │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Mở Styles Sidebar | Format → Styles and Formatting | `F11` |
| Áp dụng Paragraph Style | Double-click style trong sidebar | — |
| Tạo Style mới | Right-click空白 → New | — |
| Sửa Style | Right-click style → Modify | — |
| Copy formatting | Format → Copy Formatting | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Mở Styles Sidebar**

```
1. F11 (hoặc Format → Styles and Formatting)
2. Hiện sidebar bên trái
3. Click icon ¶ (Paragraph Styles)
4. Thấy: Default, Heading 1, Heading 2, Heading 3, Text Body...
```

**Bước 2: Áp dụng Heading 1 cho tiêu đề**

```
1. Đặt con trỏ ở dòng tiêu đề chính
2. Double-click "Heading 1" trong sidebar
3. Tiêu đề tự động đổi: Arial Bold 16pt, Dark Blue
4. Lặp lại cho các tiêu đề khác
```

**Bước 3: Sửa Style Heading 1**

```
1. Right-click "Heading 1" → Modify
2. Tab "Font":
   - Font: Arial
   - Size: 16pt
   - Bold: ✅
   - Color: Dark Blue (#000080)
3. Tab "Indents & Spacing":
   - Space Before: 18pt
   - Space After: 6pt
4. OK → TẤT CẢ Heading 1 tự động cập nhật!
```

**Bước 4: Tạo Custom Style "Tiêu đề Báo cáo"**

```
1. F11 → Right-click空白 → New
2. Name: "TieuDeBaoCao"
3. Based on: Heading 1
4. Tab "Font": Times New Roman Bold 14pt
5. Tab "Indents & Spacing": Space After 12pt
6. OK
7. Áp dụng cho tiêu đề báo cáo
```

**Bước 5: Dùng Format Painter**

```
1. Chọn đoạn đã format xong
2. Click Format Painter (biểu tượng paintbrush)
3. Highlight đoạn khác
4. Định dạng tự động copy
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         HEADING STYLES CHO LUẬN VĂN/BÁO CÁO               │
├─────────────────────────────────────────────────────────────┤
│  Heading 1: Arial Bold 16pt, Dark Blue     ← Chương I     │
│  Heading 2: Arial Bold 14pt, Dark Blue     ← Phần 1.1     │
│  Heading 3: Arial Bold 12pt, Dark Blue     ← Mục 1.1.1    │
│  Text Body: TNR Regular 12pt, Black        ← Nội dung     │
│  Caption:   TNR Italic 10pt, Gray          ← Chú thích   │
│                                                             │
│  ✅ LUÔN dùng Styles thay vì format thủ công              │
│  ✅ Thay Style 1 lần = Cập nhật TOÀN BỘ document         │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Khi thầy/sếp yêu cầu thay đổi format — đừng hoảng! Chỉ cần sửa Style 1 lần, tất cả 100 trang tự động cập nhật. Đây là lý do tại sao Styles quan trọng hơn bất kỳ kỹ năng nào khác trong Writer.

### 📋 CheatSheet Phím tắt Bài 1.5

| Phím tắt | Hành động |
|---|---|
| `F11` | Mở Styles Sidebar |
| `Ctrl+F10` | Bật Formatting Marks |
| Double-click Style | Áp dụng Style |
| Right-click Style → Modify | Sửa Style |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn viết luận văn 100 trang, thầy bảo đổi font. Bạn ngồi format lại từ đầu? Đủ rồi! Hôm nay mình sẽ hướng dẫn **Styles** — công cụ mạnh nhất trong Writer giúp bạn quản lý định dạng trong 5 phút thay vì 3 ngày."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | F11 → Styles Sidebar | "Mở Styles Sidebar — đây là trung tâm định dạng" |
| 0:50 | Double-click Heading 1 | "Áp dụng Heading 1 cho tiêu đề" |
| 1:10 | Right-click Heading 1 → Modify | "Sửa Style — thay font, size, color" |
| 1:30 | OK → Tất cả cập nhật | "Xem — tất cả Heading 1 tự động đổi!" |
| 1:50 | Tạo Custom Style | "Tạo Style riêng cho báo cáo" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Page Setup, Page Break, và Columns**. Like & Subscribe!"

---
*Bài 1.5: Styles & Formatting — ROADMAP OpenOffice*
