# Bài 1.3: Làm chủ Tab Stops — Tạo dòng chấm .... hoàn hảo cho Đơn từ, Hợp đồng

---

## PHẦN A: STORYTELLING

### "Thư ký gõ 200 dòng chấm bằng tay, mất 2 tiếng!"

Chị Hoa — thủ thư tại Văn phòng UBND phường — nhận nhiệm vụ soạn "Phiếu đăng ký kết hôn" cho 200 cặp đôi. Trên phiếu có dòng: "Họ và tên: ............................" và "Ngày sinh: ............................"

Chị Hoa ngồi gõ **dấu chấm** bằng tay cho mỗi dòng. Kéo dài ngắn khác nhau, căn lề lung tung. Mất 2 tiếng cho 200 dòng!

Một đồng nghiệp đi ngang qua cười: "Sao chị không dùng **Tab Stops**? Set 1 lần, gõ Tab rồi gõ dots — tự động đều tăm tắp!"

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Gõ dòng chấm thủ công mất hàng tiếng |
| **Prerequisites** | Bài 1.1, 1.2 |
| **Outcomes** | Thành thạo Tab Stops: Left, Right, Center, Decimal; tạo biểu mẫu đơn từ |

### Tab Stop Types

```
┌─────────────────────────────────────────────────────────────┐
│                    CÁC LOẠI TAB STOP                        │
├─────────────────────────────────────────────────────────────┤
│  LEFT TAB (Mặc định):                                      │
│  │  •  Text starts here and goes right                    │
│  Dùng cho: Họ tên, địa chỉ, nội dung text                │
│                                                             │
│  RIGHT TAB:                                                 │
│         Text ends here ◄ •                                  │
│  Dùng cho: Số tiền, ngày tháng (căn phải)                 │
│                                                             │
│  CENTER TAB:                                                │
│                    Text centered                            │
│  Dùng cho: Tiêu đề cột, tiêu đề phụ                       │
│                                                             │
│  DECIMAL TAB:                                               │
│  │  1.234,56      │  12.345,67                            │
│  Dùng cho: Số tiền (căn theo dấu phẩy thập phân)         │
│                                                             │
│  DOTS LEADER:                                               │
│  Họ tên: .............................. Nguyễn Văn A       │
│  Dùng cho: Biểu mẫu, đơn từ, hợp đồng                    │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Mở Tab dialog | Format → Paragraph → Tabs | — |
| Thêm Tab Stop | Click vào ruler (thước đo) | — |
| Xóa Tab Stop | Kéo Tab marker ra khỏi ruler | — |
| Gõ Tab character | Nhấn phím Tab | `Tab` |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tạo document mẫu**

```
1. File → New → Text Document
2. Gõ 4 dòng:
   Họ và tên:
   Ngày sinh:
   Địa chỉ thường trú:
   Số CMND/CCCD:
```

**Bước 2: Thêm Tab Stop với Dots Leader**

```
1. Chọn 4 dòng (drag để select)
2. Format → Paragraph → Tab "Tabs"
3. Tab Position: 8cm
4. Type: Left
5. Leader: 2 (.....)  ← Đây là dots leader!
6. Nhấn "New" rồi OK
```

**Bước 3: Gõ Tab và kiểm tra**

```
1. Đặt con trỏ sau "Họ và tên:" → Nhấn Tab
2. Hiện dòng chấm: "Họ và tên: ............................"
3. Gõ tên: "Nguyễn Văn A"
```

**Bước 4: Tạo hợp đồng với nhiều Tab Stops**

```
1. Format → Paragraph → Tabs
2. Thêm 2 Tab Stops:
   - Position 2cm: Left, Leader: 2 (dots)
   - Position 14cm: Right, Leader: 0
3. Nhấn OK
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         TAB STOPS CHO BIỂU MẪU ĐƠN TỪ                     │
├─────────────────────────────────────────────────────────────┤
│  0cm        4cm         8cm        12cm       16cm          │
│  │──────────│──────────│──────────│──────────│              │
│  │  [Left]  │  [Dots]  │  [Text]  │  [Right] │              │
│                                                             │
│  VÍ DỤ:                                                     │
│  Họ và tên:    ........................ Nguyễn Văn A        │
│  Ngày sinh:    ........................ 15/03/1995          │
│                                                             │
│  ⚠️ KHÔNG BAO GIỜ gõ dấu chấm thủ công!                   │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Khi tạo biểu mẫu hợp đồng, set **2 Tab Stops**: Left Tab ở giữa (cho dots leader) và Right Tab ở cuối dòng. Gõ Tab 1 lần = dots, gõ Tab 2 lần = text căn phải. Rất nhanh!

### 📋 CheatSheet Phím tắt Bài 1.3

| Phím tắt | Hành động |
|---|---|
| `Tab` | Gõ Tab character |
| `Shift+Tab` | Gõ Tab ngược (Back Tab) |
| `Ctrl+F10` | Bật Formatting Marks (thấy Tab → ▸) |
| Click ruler | Thêm Left Tab |
| Ctrl+Click ruler | Thêm Center Tab |
| Shift+Click ruler | Thêm Right Tab |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn gõ 200 dòng chấm bằng tay cho biểu mẫu? Mất hàng tiếng! Hôm nay mình sẽ hướng dẫn **Tab Stops** — cách tạo dòng chấm .... hoàn hảo chỉ cần 1 thao tác."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Gõ dots thủ công → Undo | "Nhiều người gõ dots bằng tay — rất chậm" |
| 0:50 | Format → Paragraph → Tabs | "Cách đúng: Vào Format → Paragraph → Tabs" |
| 1:05 | Tab Position: 8cm, Leader: 2 | "Đặt Tab Position 8cm, chọn Dots Leader" |
| 1:20 | Gõ Tab | "Gõ Tab — dots tự động hiện ra!" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Find & Replace nâng cao với Regular Expressions**. Like & Subscribe!"

---
*Bài 1.3: Làm chủ Tab Stops — ROADMAP OpenOffice*
