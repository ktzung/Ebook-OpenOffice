# BÀI 12: Data Validation & Conditional Formatting

---

## 1. STORYTELLING: "Nhân Viên Gõ Sai Dữ Liệu, Báo Cáo Bị Lộn Xộn"

Em Phượng — quản lý kho tại công ty thương mại — kể: "Mình quản lý 50 nhân viên kho. Mỗi người nhập dữ liệu tồn kho trên file Calc chung. Có người gõ 'Sản phẩm A' (viết hoa), có người gõ 'sản phẩm a' (viết thường), có người gõ 'SP A' (viết tắt). Kết quả? Khi tạo Pivot Table, cùng 1 sản phẩm nhưng xuất hiện 3 dòng khác nhau!"

Phượng cần **Data Validation** — cách kiểm soát dữ liệu đầu vào, bắt buộc người dùng chọn từ danh sách có sẵn. Và **Conditional Formatting** — cách hiển thị màu sắc cảnh báo khi dữ liệu vượt ngưỡng.

Bài này sẽ hướng dẫn bạn cách kiểm soát dữ liệu và hiển thị cảnh báo trong Calc.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Data Validation & Conditional Formatting Trong Calc |
| Đối tượng | Nhân viên văn phòng, Quản lý |
| Độ khó | ⭐⭐⭐ (Trung bình) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 9, 10 |
| Từ khóa | Data Validation, List, Whole Number, Date, Conditional Formatting, Color Scale, Icon Set |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Data Validation** = Kiểm soát dữ liệu đầu vào (list, số, ngày, text length)
2. **Error Alert** = Thông báo lỗi khi nhập sai
3. **Input Message** = Gợi ý khi click vào ô
4. **Conditional Formatting** = Định dạng ô theo điều kiện (màu sắc, icon)
5. **Color Scale** = Gradient màu từ thấp đến cao

### ASCII Art: Data Validation System

```
┌─────────────────────────────────────────────────────────────────┐
│              DATA VALIDATION SYSTEM                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DATA VALIDATION TYPES:                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  List: Chọn từ dropdown                                │   │
│  │  ┌──────────────────────────────┐                      │   │
│  │  │  Sản phẩm A ▼               │                      │   │
│  │  │  ┌────────────────────────┐  │                      │   │
│  │  │  │ Sản phẩm A             │  │                      │   │
│  │  │  │ Sản phẩm B             │  │                      │   │
│  │  │  │ Sản phẩm C             │  │                      │   │
│  │  │  └────────────────────────┘  │                      │   │
│  │  └──────────────────────────────┘                      │   │
│  │                                                         │   │
│  │  Whole Number: Chỉ nhập số nguyên                      │   │
│  │  Date: Chỉ nhập ngày hợp lệ                           │   │
│  │  Text Length: Giới hạn độ dài text                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CONDITIONAL FORMATTING:                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Color Scale:                                          │   │
│  │  🔴 < 50   🟡 50-80   🟢 > 80                        │   │
│  │                                                         │   │
│  │  Data Bar:                                             │   │
│  │  ████████░░░░  80%                                    │   │
│  │  █████░░░░░░░  50%                                    │   │
│  │                                                         │   │
│  │  Icon Set:                                             │   │
│  │  🟢 90-100  🟡 70-89  🔴 < 70                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Data Validation — List

**Tạo dropdown cho cột "Khu Vực":**
```
1. Chọn cột B (B2:B100)
2. Data → Validity
3. Criteria:
   - Allow: List
   - Entries: Hà Nội, TP.HCM, Đà Nẵng, Cần Thơ, Hải Phòng
4. Tab "Input Message":
   - Title: "Khu Vực"
   - Input message: "Vui lòng chọn khu vực từ danh sách"
5. Tab "Error Alert":
   - Title: "Lỗi"
   - Error message: "Vui lòng chọn từ danh sách có sẵn!"
   - Action: Stop
6. OK
7. Thử click vào ô B2 → Hiện dropdown! Thử gõ text khác → Hiện lỗi!
```

### Bài tập 2: Data Validation — Number

**Giới hạn số lượng tồn kho:**
```
1. Chọn cột C (C2:C100)
2. Data → Validity
3. Criteria:
   - Allow: Whole Number
   - Data: between
   - Minimum: 0
   - Maximum: 10000
4. Tab "Error Alert":
   - Error message: "Số lượng tồn kho phải từ 0 đến 10,000!"
5. OK
```

### Bài tập 3: Conditional Formatting — Background Color

**Màu nền theo điều kiện:**
```
1. Chọn cột D (D2:D100) — cột "Lợi nhuận"
2. Format → Conditional Formatting
3. Condition 1:
   - Value > 50,000,000
   - Background: Green
4. Add Condition:
   - Value > 0
   - Background: Yellow
5. Add Condition:
   - Value <= 0
   - Background: Red
6. OK
```

### Bài tập 4: Conditional Formatting — Data Bar

```
1. Chọn cột E (E2:E100) — cột "Doanh thu"
2. Format → Conditional Formatting → Data Bar
3. Color: Blue
4. OK
5. Quan sát: Ô có số lớn → thanh bar dài hơn
```

### Bài tập 5: Conditional Formatting — Icon Set

```
1. Chọn cột F (F2:F100) — cột "Đánh giá"
2. Format → Conditional Formatting → Icon Set
3. Chọn: 3 Arrows (Colored)
4. OK
5. Quan sát: Icon ↑ ↓ → hiển thị theo giá trị
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Data Validation Cheat Sheet

```
┌─────────────────────────────────────────────────────────────┐
│              DATA VALIDATION CHEAT SHEET                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ALLOW TYPE        │ SỬ DỤNG CHO                           │
│  ─────────────────┼─────────────────────────────────────    │
│  List              │ Dropdown (khu vực, sản phẩm, trạng   │
│                    │ thái)                                  │
│  Whole Number      │ Số nguyên (tuổi, số lượng)           │
│  Decimal           │ Số thực (giá, tỷ lệ)                  │
│  Date              │ Ngày tháng (ngày giao hàng)          │
│  Time              │ Giờ (giờ bắt đầu, giờ kết thúc)     │
│  Text Length       │ Độ dài text (tên, mã)                │
│  Custom            │ Formula tùy chỉnh                     │
│                                                             │
│  ERROR ACTIONS:                                              │
│  Stop: Không cho nhập sai (bắt buộc chọn lại)             │
│  Warning: Cho phép nhập sai (nhưng cảnh báo)              │
│  Information: Chỉ thông báo (cho phép nhập)                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Conditional Formatting Cheat Sheet

```
┌─────────────────────────────────────────────────────────────┐
│              CONDITIONAL FORMATTING CHEAT SHEET              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  COLOR SCALE:                                               │
│  → Gradient màu từ min → max                               │
│  → 2-color hoặc 3-color                                    │
│  → Dùng cho: Nhiệt đồ, bảng số liệu                       │
│                                                             │
│  DATA BAR:                                                  │
│  → Thanh bar hiển thị tỷ lệ                                │
│  → Tương tự biểu đồ trong ô                               │
│  → Dùng cho: So sánh nhanh giá trị                        │
│                                                             │
│  ICON SET:                                                  │
│  → Biểu tượng: ↑ → ↓, 🟢 🟡 🔴                           │
│  → Dùng cho: Đánh giá, xếp hạng                           │
│                                                             │
│  CUSTOM FORMULA:                                            │
│  → Dùng công thức tùy chỉnh                               │
│  → VD: =AND(A1>5, B1<10)                                  │
│  → Linh hoạt nhất                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn quản lý file Calc chung cho 50 nhân viên. Có người gõ 'Sản phẩm A', có người gõ 'sp a', có người gõ 'SP_A'. Pivot Table lộn xộn vì dữ liệu không nhất quán. Hôm nay mình sẽ hướng dẫn Data Validation và Conditional Formatting — cách kiểm soát dữ liệu đầu vào và hiển thị cảnh báo."

### Concept (2 phút)
- Data Validation: Kiểm soát đầu vào (List, Number, Date, Text)
- Error Alert: Thông báo khi nhập sai
- Input Message: Gợi ý khi click vào ô
- Conditional Formatting: Màu sắc theo điều kiện
- Data Bar, Color Scale, Icon Set

### Live Demo (4 phút)
1. Tạo dropdown cho cột "Khu Vực" — Data → Validity → List
2. Giới hạn số lượng 0-10000 — Data → Validity → Whole Number
3. Conditional Formatting: >50M Green, 0-50M Yellow, <0 Red
4. Data Bar cho cột Doanh thu
5. Icon Set cho cột Đánh giá
6. Thử nhập sai → Hiện lỗi!

### Pro-Tip (30 giây)
"Mẹo: Khi tạo Data Validation List, bạn có thể dùng range thay vì nhập tay danh sách. Ví dụ: Allow: List, Source: =$Z$1:$Z$10. Khi đó, nếu bạn thêm sản phẩm mới vào Z1-Z10, dropdown sẽ tự động cập nhật!"

### Outro (30 giây)
"Vậy là bạn đã biết cách kiểm soát dữ liệu và hiển thị cảnh báo trong Calc. Bài tiếp theo, mình sẽ hướng dẫn phân tích dữ liệu nâng cao: Subtotal, Goal Seek, Solver. Like & Subscribe!"

---
*Bài 12: Data Validation & Conditional Formatting — Giáo Trình OpenOffice Toàn Diện*
