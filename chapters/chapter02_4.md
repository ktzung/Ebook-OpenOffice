# Bài 2.4: Ràng buộc dữ liệu (Data Validity) — Dropdown list và chặn nhập sai

---

## PHẦN A: STORYTELLING

### "Nhân viên nhập 'Hà nội', 'ha noi', 'HÀ NỘI' — Pivot Table lộn xộn!"

Em Quỳnh — nhân viên HR — quản lý 500 nhân viên. Cột "Khu vực" có 3 kiểu nhập: "Hà Nội", "ha noi", "HÀ NỘI", "Hà nội". Kết quả khi tạo Pivot Table, cùng 1 khu vực xuất hiện 4 dòng khác nhau!

Giải pháp: **Data Validity** — bắt buộc nhân viên chọn từ dropdown list thay vì gõ tay.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Dữ liệu nhập không nhất quán, Pivot Table lỗi |
| **Prerequisites** | Bài 2.1-2.3 |
| **Outcomes** | Tạo Dropdown list, ràng buộc số, ngày, text length |

### Data Validity Types

```
┌─────────────────────────────────────────────────────────────┐
│           DATA VALIDITY TYPES                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  LIST (Danh sách):                                         │
│  ┌──────────────────────────────┐                          │
│  │  Khu vực ▼                   │                          │
│  │  ┌────────────────────────┐  │                          │
│  │  │ Hà Nội                │  │                          │
│  │  │ TP.HCM                │  │                          │
│  │  │ Đà Nẵng               │  │                          │
│  │  │ Cần Thơ               │  │                          │
│  │  └────────────────────────┘  │                          │
│  └──────────────────────────────┘                          │
│  → Chọn từ danh sách có sẵn                               │
│  → Đảm bảo dữ liệu nhất quán                             │
│                                                             │
│  WHOLE NUMBER: Số nguyên (0-10000)                         │
│  DECIMAL: Số thực (0.00-99.99)                            │
│  DATE: Ngày hợp lệ (01/01/2026-31/12/2026)                │
│  TEXT LENGTH: Độ dài text (1-50 ký tự)                    │
│  CUSTOM: Formula tùy chỉnh                                 │
│                                                             │
│  ERROR ACTIONS:                                             │
│  → Stop: Không cho nhập sai (bắt buộc chọn lại)          │
│  → Warning: Cho phép nhưng cảnh báo                       │
│  → Information: Chỉ thông báo                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Data Validity | Data → Validity | — |
| Tạo List | Allow: List → Entries: A, B, C | — |
| Tạo Error Alert | Tab "Error Alert" → Title, Message | — |
| Tạo Input Message | Tab "Input Message" → Title, Message | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tạo Dropdown List cho cột "Khu vực"**

```
1. Chọn cột B (B2:B500)
2. Data → Validity
3. Tab "Validity":
   - Allow: List
   - Entries: Hà Nội, TP.HCM, Đà Nẵng, Cần Thơ, Hải Phòng
   (Mỗi mục 1 dòng)
4. Tab "Input Message":
   - Title: "Khu vực"
   - Message: "Vui lòng chọn từ danh sách"
5. Tab "Error Alert":
   - Title: "Lỗi"
   - Message: "Vui lòng chọn từ danh sách có sẵn!"
   - Action: Stop
6. OK
```

**Bước 2: Test Dropdown**

```
1. Click vào ô B2
2. Hiện dropdown ▼
3. Chọn "Hà Nội"
4. Thử gõ "ha noi" → Hiện lỗi! → Bắt buộc chọn lại
```

**Bước 3: Ràng buộc số**

```
1. Chọn cột "Số lượng tồn kho"
2. Data → Validity
3. Allow: Whole Number
4. Data: between
5. Minimum: 0
6. Maximum: 10000
7. Error: "Số lượng phải từ 0 đến 10,000!"
```

**Bước 4: Ràng buộc ngày**

```
1. Chọn cột "Ngày giao hàng"
2. Data → Validity
3. Allow: Date
4. Data: between
5. Start: 2026-06-29
6. End: 2026-12-31
7. Error: "Ngày giao hàng phải từ 29/06 đến 31/12/2026!"
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         DATA VALIDITY CHEAT SHEET                           │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┬───────────────────────────────────────┐  │
│  │ Allow        │ Sử dụng cho                           │  │
│  ├──────────────┼───────────────────────────────────────┤  │
│  │ List         │ Dropdown (tỉnh, sản phẩm, trạng thái)│  │
│  │ Whole Number │ Số nguyên (tuổi, số lượng)           │  │
│  │ Decimal      │ Số thực (giá, tỷ lệ)                 │  │
│  │ Date         │ Ngày tháng (ngày giao hàng)         │  │
│  │ Text Length  │ Độ dài text (tên, mã)                │  │
│  │ Custom       │ Formula tùy chỉnh                     │  │
│  └──────────────┴───────────────────────────────────────┘  │
│                                                             │
│  ERROR ACTIONS:                                             │
│  Stop → Không cho nhập sai                                │
│  Warning → Cho phép nhưng cảnh báo                        │
│  Information → Chỉ thông báo                               │
│                                                             │
│  ✅ LUÔN đặt Data Validity cho dropdown                   │
│  ✅ Thêm Input Message để hướng dẫn                       │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Để tạo List từ range ô khác: **Data → Validity → Allow: List → Source: =$Z$1:$Z$10**. Khi đó, thêm sản phẩm mới vào Z1-Z10, dropdown tự cập nhật!

### 📋 CheatSheet Phím tắt Bài 2.4

| Phím tắt | Hành động |
|---|---|
| `Data → Validity` | Mở Data Validity dialog |
| Click dropdown ▼ | Chọn từ list |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Nhân viên nhập 'Hà nội', 'ha noi', 'HÀ NỘI' — Pivot Table lộn xộn! Hôm nay mình sẽ hướng dẫn **Data Validity** — Dropdown list và chặn nhập sai để dữ liệu luôn nhất quán."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Data → Validity → List | "Tạo Dropdown List" |
| 0:50 | Entries: Hà Nội, TP.HCM... | "Nhập danh sách" |
| 1:10 | Error Alert → Stop | "Chặn nhập sai" |
| 1:30 | Whole Number: 0-10000 | "Ràng buộc số" |
| 1:50 | Date: between | "Ràng buộc ngày" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Conditional Formatting** — tô màu cảnh báo deadline. Like & Subscribe!"

---
*Bài 2.4: Data Validity — ROADMAP OpenOffice*
