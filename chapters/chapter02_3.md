# Bài 2.3: Tham chiếu địa chỉ ô — Tương đối, Tuyệt đối, Hỗn hợp

---

## PHẦN A: STORYTELLING

### "Công thức SUM sai hết khi copy xuống!"

Em Tâm — sinh viên năm 2 — viết công thức SUM trong Calc: `=SUM(A1:A10)`. Copy sang cột B, kết quả bị sai! Tâm Check lại: công thức tự thay thành `=SUM(B1:B10)` thay vì giữ nguyên cột A.

Nguyên nhân: Tâm dùng **tham chiếu tương đối** — khi copy sang cột khác, địa chỉ ô tự thay đổi. Tâm cần dùng **tham chiếu tuyệt đối** ($A$1:$A$10) để cố định tham chiếu.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Công thức sai khi copy sang cột khác |
| **Prerequisites** | Bài 2.1, 2.2 |
| **Outcomes** | Phân biệt Relative, Absolute, Mixed reference; dùng F4 để chuyển đổi |

### 3 loại tham chiếu

```
┌─────────────────────────────────────────────────────────────┐
│           3 LOẠI THAM CHIẾU                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  RELATIVE (Tương đối): A1                                 │
│  → Tự thay đổi khi copy                                   │
│  → Copy A1 → B1, C1, D1...                                │
│  → Copy A1 → A2, A3, A4...                                │
│                                                             │
│  ABSOLUTE (Tuyệt đối): $A$1                               │
│  → KHÔNG thay đổi khi copy                                │
│  → Copy $A$1 → $A$1, $A$1, $A$1...                      │
│  → Dùng cho: Tax rate, discount, fixed value             │
│                                                             │
│  MIXED (Hỗn hợp): $A1 hoặc A$1                            │
│  → Chỉ cố định 1 chiều                                   │
│  → $A1: Cố định cột A, hàng thay đổi                    │
│  → A$1: Cố định hàng 1, cột thay đổi                    │
│                                                             │
│  VÍ DỤ:                                                     │
│  A1: 100, A2: 200, A3: 300                               │
│  Tax rate: B1 = 10%                                       │
│  C1: =A1*$B$1  → 10 (giữ tax rate)                      │
│  C2: =A2*$B$1  → 20                                      │
│  C3: =A3*$B$1  → 30                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Chuyển đổi reference | Nhấn F4 khi đang edit cell | `F4` |
| Relative → Absolute | F4: A1 → $A$1 | — |
| Absolute → Mixed | F4: $A$1 → $A1 → A$1 → A1 | — |
| Enter edit mode | Double-click cell hoặc F2 | `F2` |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tham chiếu tương đối**

```
1. A1: 100, A2: 200, A3: 300
2. B1: =A1*2 → Kết quả: 200
3. Copy B1 → B2 → Công thức: =A2*2 → 400 ✓
4. Copy B1 → C1 → Công thức: =B1*2 → SAI! (thay vì A1*2)
```

**Bước 2: Tham chiếu tuyệt đối**

```
1. C1: =A1*$B$1 (với B1 = 10% = 0.1)
2. Copy C1 → C2 → Công thức: =A2*$B$1 → 20 ✓
3. Copy C1 → C3 → Công thức: =A3*$B$1 → 30 ✓
4. $B$1 luôn giữ nguyên!
```

**Bước 3: Dùng F4 để chuyển đổi**

```
1. Double-click cell C1
2. Đặt con trỏ ở A1 trong công thức
3. Nhấn F4: A1 → $A$1
4. Nhấn F4: $A$1 → $A1
5. Nhấn F4: $A1 → A$1
6. Nhấn F4: A$1 → A1
7. Nhấn Enter
```

**Bước 4: Mixed reference trong bảng nhân**

```
1. Tạo bảng nhân (multiplication table):
   - A2:A10 = 1, 2, 3...9
   - B1:J1 = 1, 2, 3...9
2. B2: =$A2*B$1
3. Copy B2 → Fill Handle → Kéo xuống J10
4. Kết quả: Bảng nhân hoàn hảo!
```

**Bước 5: Ví dụ thực tế — Tính lương**

```
1. A1:A10: Tên nhân viên
2. B1:B10: Lương cơ bản
3. C1: Hệ số (1.5) → Cố định
4. D1: =B1*$C$1 → Lương = Lương cơ bản × Hệ số
5. Copy D1 → D10 → Tất cả đều đúng!
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         THAM CHIẾU ĐỊA CHỈ Ô                               │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┬──────────┬──────────────────────────────┐   │
│  │ Loại     │ Ví dụ    │ Khi copy                     │   │
│  ├──────────┼──────────┼──────────────────────────────┤   │
│  │Relative  │ A1       │ Tự thay đổi (A1→B1, C1)    │   │
│  │Absolute  │ $A$1     │ Không thay đổi               │   │
│  │Mixed-col │ $A1      │ Cột cố định, hàng thay đổi  │   │
│  │Mixed-row │ A$1      │ Hàng cố định, cột thay đổi  │   │
│  └──────────┴──────────┴──────────────────────────────┘   │
│                                                             │
│  F4 CYCLE: A1 → $A$1 → $A1 → A$1 → A1                    │
│                                                             │
│  ✅ Dùng $ cho tax rate, discount, fixed value            │
│  ✅ Nhấn F4 để chuyển đổi nhanh                           │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Nhấn **F4** khi đang edit cell để tự động chuyển đổi giữa Relative → Absolute → Mixed → Relative. Rất nhanh so với gõ '$' thủ công!

### 📋 CheatSheet Phím tắt Bài 2.3

| Phím tắt | Hành động |
|---|---|
| `F4` | Chuyển đổi reference type |
| `F2` | Edit cell |
| `Ctrl+D` | Fill Down |
| `Ctrl+R` | Fill Right |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn viết công thức SUM, copy sang cột khác bị sai? Đó là vì bạn chưa biết **Tham chiếu tuyệt đối**. Hôm nay mình sẽ hướng dẫn Relative, Absolute, Mixed — chìa khóa để không bao giờ sai công thức!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =A1*2 → Copy → Bị sai | "Tham chiếu tương đối — tự thay đổi" |
| 0:50 | =$B$1 → Copy → Đúng | "Tham chiếu tuyệt đối — giữ nguyên" |
| 1:10 | F4 → Chuyển đổi | "Nhấn F4 để chuyển đổi nhanh" |
| 1:30 | Bảng nhân: =$A2*B$1 | "Mixed reference cho bảng nhân" |
| 1:50 | Tính lương: =$C$1*B1 | "Thực tế: Tính lương với hệ số cố định" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Data Validity** — Dropdown list và chặn nhập sai. Like & Subscribe!"

---
*Bài 2.3: Tham chiếu địa chỉ ô — ROADMAP OpenOffice*
