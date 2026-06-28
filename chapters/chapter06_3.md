# BÀI 24: Form Designer

---

## 1. STORYTELLING: "Nhân Viên Nhập Liệu Sai Hết, Vì Form Quá Tệ"

Em Lan — quản lý kho tại công ty sản xuất — kể: "Mình tạo form nhập liệu cho nhân viên kho. Form toàn text box đơn giản, không có dropdown, không có validation, không có instructions. Kết quả? Nhân viên gõ sai định dạng ngày, chọn sai sản phẩm, nhập số lượng âm. Mỗi ngày 50 lỗi dữ liệu!"

Lan cần **Form Designer** — công cụ tạo form nhập liệu chuyên nghiệp với dropdown, validation, buttons, và instructions.

Bài này sẽ hướng dẫn bạn cách tạo **Form Designer** trong Base.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Form Designer Trong Base |
| Đối tượng | Quản lý, Nhân viên data entry |
| Độ khó | ⭐⭐⭐⭐ (Nâng cao) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 22, 23 |
| Từ khóa | Form, Control, Text Box, Combo Box, List Box, Button, Validation, Sub Form |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **Form** = Giao diện nhập liệu cho database
2. **Controls** = Thành phần form (Text Box, Combo Box, Button...)
3. **Combo Box** = Dropdown list (chọn từ danh sách)
4. **List Box** = Danh sách selectable
5. **Sub Form** = Form con trong form cha (1-nhiều relationship)

### ASCII Art: Form Controls

```
┌─────────────────────────────────────────────────────────────────┐
│                    FORM CONTROLS                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  BASIC CONTROLS:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Text Box: Nhập text tự do                             │   │
│  │  ┌──────────────────────────────────────┐              │   │
│  │  │ Nguyễn Văn A                         │              │   │
│  │  └──────────────────────────────────────┘              │   │
│  │                                                         │   │
│  │  Combo Box: Dropdown list (chọn từ danh sách)         │   │
│  │  ┌──────────────────────────────┐ ▼                   │   │
│  │  │ Hà Nội                      │                      │   │
│  │  │ ┌──────────────────────────┐ │                      │   │
│  │  │ │ Hà Nội                  │ │                      │   │
│  │  │ │ TP.HCM                  │ │                      │   │
│  │  │ │ Đà Nẵng                 │ │                      │   │
│  │  │ └──────────────────────────┘ │                      │   │
│  │  └──────────────────────────────┘                      │   │
│  │                                                         │   │
│  │  Date Field: Chọn ngày                                 │   │
│  │  ┌──────────────────────────────┐ 📅                  │   │
│  │  │ 29/06/2026                   │                      │   │
│  │  └──────────────────────────────┘                      │   │
│  │                                                         │   │
│  │  Option Group: Chọn 1 trong nhiều                      │   │
│  │  ◉ Nam   ○ Nữ   ○ Khác                               │   │
│  │                                                         │   │
│  │  Check Box: Chọn nhiều                                 │   │
│  │  ☑ Giao hàng   ☑ Lắp đặt   ☐ Bảo hành              │   │
│  │                                                         │   │
│  │  Button: Execute action                                │   │
│  │  ┌──────────────┐  ┌──────────────┐                    │   │
│  │  │  💾 Lưu     │  │  🗑️ Xóa     │                    │   │
│  │  └──────────────┘  └──────────────┘                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tạo Form Đơn Giản

```
1. Double-click "Create Form in Design View"
2. Drag table "KhachHang" vào form
3. Chọn controls: Text Box (MaKH, TenKH, SoDienThoai, Email)
4. Arrange: Di chuyển controls vào vị trí
5. Save → Tên: "frmKhachHang"
6. Test mode: View → Form Controls → Design Mode OFF
```

### Bài tập 2: Thêm Combo Box

```
1. Design mode ON
2. Insert → Combo Box
3. Properties → Data tab:
   - Field: DiaChi
   - List content: Hà Nội, TP.HCM, Đà Nẵng, Cần Thơ, Hải Phòng
   - Bound column: 1
4. Properties → General tab:
   - Dropdown: Yes
   - Line count: 5
5. Save → Test: Click dropdown → Chọn thành phố
```

### Bài tập 3: Thêm Validation Rules

```
1. Chọn Text Box "SoDienThoai"
2. Properties → Data tab:
   - Validation: Yes
   - Text length: 10-11
   - Regular expression: ^0[0-9]{9,10}$
3. Properties → Events tab:
   - "After field action" → Macro: Kiểm tra SĐT hợp lệ
4. Save → Test: Nhập SĐT sai → Hiện lỗi!
```

### Bài tập 4: Thêm Buttons

```
1. Insert → Button (New)
   - Action: "Add new record"
2. Insert → Button (Save)
   - Action: "Save form"
3. Insert → Button (Delete)
   - Action: "Delete record"
4. Insert → Button (Search)
   - Action: "Search for text"
5. Arrange buttons ở bottom form
```

### Bài tập 5: Tạo Sub Form

```
1. Tạo form chính: "frmKhachHang"
2. Insert → Sub Form
3. Link: Master = MaKH, Sub = MaKH (từ DonHang)
4. Sub form hiển thị đơn hàng của khách hiện tại
5. Navigation: Previous/Next customer → Sub form tự động cập nhật
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Form Controls

```
┌──────────────────────┬───────────────────────────────────────┐
│ Control              │ Sử Dụng Cho                           │
├──────────────────────┼───────────────────────────────────────┤
│ Text Box             │ Nhập text tự do (tên, email)         │
│ Combo Box            │ Dropdown list (chọn 1)               │
│ List Box             │ Danh sách (chọn 1 hoặc nhiều)        │
│ Check Box            │ Chọn nhiều (dịch vụ, quyền)          │
│ Option Group         │ Chọn 1 trong nhiều (giới tính)      │
│ Date Field           │ Chọn ngày (format DD/MM/YYYY)        │
│ Numeric Field        │ Nhập số (tuổi, số lượng)             │
│ Currency Field       │ Nhập tiền (giá, tổng tiền)           │
│ Image Control        │ Hiển thị/chọn ảnh                   │
│ Button               │ Execute action (Lưu, Xóa, Tìm)      │
│ Navigation Bar       │ First/Previous/Next/Last record      │
└──────────────────────┴───────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Dùng Combo Box cho danh sách cố định (tỉnh, sản phẩm)
  → Thêm Validation Rules cho mọi input
  → Đặt placeholder/instructions cho mỗi field
  → Group related fields với labels
  → Thêm Navigation Bar cho form lớn

❌ KHÔNG nên:
  → Bỏ qua Validation Rules
  → Dùng Text Box thay vì Combo Box cho danh sách
  → Form quá dài (>20 fields trên 1 trang)
  → Không test form trước khi deploy
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn tạo form nhập liệu cho nhân viên, kết quả mỗi ngày 50 lỗi dữ liệu? Form không có dropdown, không có validation, không có instructions? Đủ rồi! Hôm nay mình sẽ hướng dẫn Form Designer trong Base — tạo form chuyên nghiệp!"

### Concept (2 phút)
- Form: Giao diện nhập liệu
- Controls: Text Box, Combo Box, Check Box, Button
- Validation: Kiểm soát dữ liệu đầu vào
- Sub Form: Form con trong form cha
- Navigation: First/Previous/Next/Last

### Live Demo (4 phút)
1. Create Form → Design View → Drag controls
2. Combo Box → List content: Hà Nội, TP.HCM...
3. Validation: SĐT 10-11 số
4. Buttons: New, Save, Delete, Search
5. Sub Form: DonHang linked to KhachHang

### Pro-Tip (30 giây)
"Mẹo: Khi tạo Form, luôn bắt đầu từ Paper Draft — vẽ form trên giấy trước khi mở Base. Xác định: fields nào cần nhập, fields nào dropdown, fields nào readonly. Khi đó, thiết kế form trên Base sẽ nhanh hơn rất nhiều!"

### Outro (30 giây)
"Kết thúc chương Base! Bạn đã biết tạo database, query SQL, report, và form designer. Bài tiếp theo, mình sẽ bắt đầu Math — ứng dụng công thức toán học. Like & Subscribe!"

---
*Bài 24: Form Designer — Giáo Trình OpenOffice Toàn Diện*
