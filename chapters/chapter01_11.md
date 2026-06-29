# Bài 1.11: Làm việc với Bảng (Tables) — Tùy chỉnh viền, trộn ô, tính toán

---

## PHẦN A: STORYTELLING

### "Bảng 20 cột bị vỡ layout khi in!"

Em Mai — nhân viên kế toán — tạo bảng doanh thu 12 tháng, 20 cột trên Writer. Nhìn trên màn hình đẹp lắm. Nhưng khi in ra, bảng bị vỡ, nửa bảng nằm ở trang sau, cột cuối bị cắt mất.

Mai cần biết: (1) Dùng Table Properties để điều chỉnh cột, (2) Dùng Landscape cho trang có bảng rộng, (3) Merge/Split cells để tùy chỉnh layout.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Bảng 20 cột bị vỡ layout khi in |
| **Prerequisites** | Bài 1.1-1.10 |
| **Outcomes** | Tạo bảng, Merge/Split, Table Properties, Format, tính toán trong Writer |

### Table Operations

```
┌─────────────────────────────────────────────────────────────┐
│           TABLE OPERATIONS TRONG WRITER                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  INSERT TABLE:                                              │
│  Insert → Table → Chọn rows × columns                    │
│                                                             │
│  MERGE CELLS (Trộn ô):                                     │
│  ┌──────────┬──────────┬──────────┐                        │
│  │ Ô 1      │ Ô 2      │ Ô 3      │                        │
│  ├──────────┴──────────┴──────────┤                        │
│  │ Ô đã merge (2 ô → 1 ô)        │                        │
│  └─────────────────────────────────┘                        │
│                                                             │
│  SPLIT CELLS (Phân ô):                                     │
│  ┌─────────────────────────────────┐                        │
│  │ Ô đã split (1 ô → 2 ô)        │                        │
│  ├────────────┬────────────────────┤                        │
│  │            │                    │                        │
│  └────────────┴────────────────────┘                        │
│                                                             │
│  TABLE PROPERTIES:                                          │
│  → Width: 100% hoặc cụ thể (16cm)                         │
│  → Alignment: Left, Center, Right                          │
│  → Borders: Solid, Dashed, None                            │
│  → Background: Color hoặc Image                            │
│                                                             │
│  TÍNH TOÁN TRONG WRITER:                                    │
│  Table → Formula → =sum<LEFT>                              │
│  Table → Formula → =sum<ABOVE>                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Insert Table | Insert → Table | — |
| Merge Cells | Table → Merge Cells | — |
| Split Cells | Table → Split Cells | — |
| Table Properties | Table → Table Properties | — |
| Formula | Table → Formula | — |
| Sort | Table → Sort | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tạo bảng doanh thu**

```
1. Insert → Table
2. Rows: 5 | Columns: 4
3. OK → Bảng xuất hiện
```

**Bước 2: Nhập dữ liệu và Merge header**

```
1. Gõ dữ liệu vào các ô
2. Chọn 4 ô header (row 1)
3. Table → Merge Cells
4. Gõ: "BÁO CÁO DOANH THU THÁNG 6/2026"
5. Format: Bold, Center, Dark Blue background
```

**Bước 3: Table Properties**

```
1. Table → Table Properties
2. Tab "Table": Width 100%, Alignment: Center
3. Tab "Borders": Width 0.5pt, Style: Solid
4. Tab "Background": Color: Light Gray (cho header)
5. OK
```

**Bước 4: Tính toán trong Writer**

```
1. Đặt con trỏ ở ô Tổng cộng
2. Table → Formula
3. Gõ: =sum<ABOVE>
4. Enter → Tổng tự tính!
```

**Bước 5: Landscape cho bảng rộng**

```
1. Đặt con trỏ ở trang có bảng
2. Format → Page → Landscape
3. OK → Trang chuyển ngang
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         TABLE OPERATIONS CHEAT SHEET                        │
├─────────────────────────────────────────────────────────────┤
│  INSERT TABLE:     Insert → Table → Rows × Columns         │
│  MERGE CELLS:      Table → Merge Cells                     │
│  SPLIT CELLS:      Table → Split Cells → Số cột mới       │
│  TABLE PROPERTIES: Table → Table Properties                │
│  FORMULA:          Table → Formula → =sum<LEFT>            │
│  SORT:             Table → Sort                             │
│  DELETE TABLE:     Table → Delete → Table                  │
│                                                             │
│  ✅ Dùng Table Properties thay vì format thủ công          │
│  ✅ Dùng Landscape cho bảng > 8 cột                        │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Khi bảng quá rộng, đừng cố nhét vào trang dọc. Dùng **Format → Page → Landscape** — chỉ trang hiện tại chuyển ngang, không ảnh hưởng trang khác!

### 📋 CheatSheet Phím tắt Bài 1.11

| Phím tắt | Hành động |
|---|---|
| `Insert → Table` | Tạo bảng |
| `Table → Merge Cells` | Trộn ô |
| `Table → Split Cells` | Phân ô |
| `Table → Formula` | Công thức |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn tạo bảng 20 cột trên Writer, in ra bị vỡ layout? Hôm nay mình sẽ hướng dẫn Tables — Merge, Split, Table Properties, và Landscape."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Insert → Table → 5×4 | "Tạo bảng 5×4" |
| 0:50 | Merge Cells | "Trộn ô header" |
| 1:10 | Table Properties → Width, Borders | "Tùy chỉnh bảng" |
| 1:30 | Table → Formula → =sum<ABOVE> | "Tính tổng tự động" |
| 1:50 | Landscape | "Chuyển trang ngang cho bảng rộng" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Mail Merge cơ bản**. Like & Subscribe!"

---
*Bài 1.11: Tables trong Writer — ROADMAP OpenOffice*
