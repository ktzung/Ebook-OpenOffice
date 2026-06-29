# Bài 2.6: Hàm xử lý văn bản LEFT, RIGHT, MID, LEN — Cắt bóc mã nhân viên/sản phẩm

---

## PHẦN A: STORYTELLING

### "Tách mã nhân viên từ chuỗi 'NV-2024-001' — gõ tay 500 lần!"

Em Hằng — nhân viên HR — có cột "Mã nhân viên" dạng: "NV-2024-001", "NV-2024-002"... Sếp yêu cầu: "Tách phần số thứ tự (001, 002...) ra cột riêng." Hằng ngồi copy từng cái... 500 lần!

Giải pháp: Dùng **RIGHT()** hoặc **MID()** để tự động cắt chuỗi.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Tách mã nhân viên từ chuỗi — gõ tay 500 lần |
| **Prerequisites** | Bài 2.1-2.5 |
| **Outcomes** | Thành thạo LEFT, RIGHT, MID, LEN để xử lý chuỗi |

### 4 hàm cắt chuỗi

```
┌─────────────────────────────────────────────────────────────┐
│           4 HÀM CẮT CHUỖI                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  LEFT(text, num_chars):                                     │
│  → Lấy num_chars ký tự ĐẦU chuỗi                         │
│  → LEFT("NV-2024-001", 2) = "NV"                          │
│                                                             │
│  RIGHT(text, num_chars):                                    │
│  → Lấy num_chars ký tự CUỐI chuỗi                        │
│  → RIGHT("NV-2024-001", 3) = "001"                        │
│                                                             │
│  MID(text, start_num, num_chars):                           │
│  → Lấy num_chars ký tự TỪ vị trí start_num               │
│  → MID("NV-2024-001", 4, 4) = "2024"                     │
│                                                             │
│  LEN(text):                                                 │
│  → Đếm số ký tự trong chuỗi                              │
│  → LEN("NV-2024-001") = 12                                │
│                                                             │
│  VÍ DỤ THỰC TẾ:                                            │
│  "NV-2024-001"                                             │
│  LEFT → "NV" (mã loại)                                    │
│  MID(4,4) → "2024" (năm)                                  │
│  RIGHT(3) → "001" (số thứ tự)                             │
│  LEN → 12 (độ dài)                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Hàm | Cú pháp | Ví dụ | Kết quả |
|---|---|---|---|
| LEFT | LEFT(text, n) | =LEFT("NV-001",2) | "NV" |
| RIGHT | RIGHT(text, n) | =RIGHT("NV-001",3) | "001" |
| MID | MID(text, start, n) | =MID("NV-001",4,4) | "2024" |
| LEN | LEN(text) | =LEN("NV-001") | 7 |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tách mã loại (LEFT)**

```
1. A1: "NV-2024-001"
2. B1: =LEFT(A1, 2)
3. Kết quả: "NV"
4. Copy B1 → B100 → Tự động tách cho 100 dòng
```

**Bước 2: Tách số thứ tự (RIGHT)**

```
1. C1: =RIGHT(A1, 3)
2. Kết quả: "001"
3. Copy → Tự động tách
```

**Bước 3: Tách năm (MID)**

```
1. D1: =MID(A1, 4, 4)
2. Kết quả: "2024"
```

**Bước 4: Đếm độ dài (LEN)**

```
1. E1: =LEN(A1)
2. Kết quả: 12
3. Dùng để validate: =IF(LEN(A1)=12, "Đúng", "Sai")
```

**Bước 5: Kết hợp — Validate mã nhân viên**

```
1. F1: =IF(AND(LEFT(A1,2)="NV", LEN(A1)=12), "Hợp lệ", "Không hợp lệ")
2. Kết quả: "Hợp lệ"
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         HÀM CẮT CHUỖI CHEAT SHEET                          │
├─────────────────────────────────────────────────────────────┤
│  LEFT(text, n)  → Lấy n ký tự ĐẦU                       │
│  RIGHT(text, n) → Lấy n ký tự CUỐI                      │
│  MID(text, s, n)→ Lấy n ký tự TỪ vị trí s               │
│  LEN(text)      → Đếm số ký tự                           │
│                                                             │
│  "NV-2024-001"                                             │
│  ├─ LEFT(2) → "NV"     (mã loại)                         │
│  ├─ MID(4,4) → "2024"  (năm)                             │
│  ├─ RIGHT(3) → "001"   (số thứ tự)                       │
│  └─ LEN → 12 (độ dài)                                    │
│                                                             │
│  ✅ Kết hợp với IF để validate dữ liệu                   │
│  ✅ Dùng FIND() để tìm vị trí ký tự phân cách            │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Để tách dữ liệu từ chuỗi có delimiter (dấu phân cách), dùng **FIND()** để tìm vị trí delimiter, rồi dùng **LEFT/MID/RIGHT** cắt. Ví dụ: `=LEFT(A1, FIND("-",A1)-1)` lấy phần trước dấu "-".

### 📋 CheatSheet Phím tắt Bài 2.6

| Hàm | Cú pháp | Mô tả |
|---|---|---|
| `LEFT` | LEFT(text, n) | Lấy n ký tự đầu |
| `RIGHT` | RIGHT(text, n) | Lấy n ký tự cuối |
| `MID` | MID(text, start, n) | Lấy n ký tự từ vị trí start |
| `LEN` | LEN(text) | Đếm ký tự |
| `FIND` | FIND(find, text) | Tìm vị trí ký tự |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn tách mã nhân viên 'NV-2024-001' ra 3 cột: mã loại, năm, số thứ tự — gõ tay 500 lần? Đủ rồi! Hôm nay mình sẽ hướng dẫn LEFT, RIGHT, MID, LEN — 4 hàm cắt chuỗi siêu nhanh."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | =LEFT(A1,2) | "Tách mã loại: NV" |
| 0:50 | =RIGHT(A1,3) | "Tách số thứ tự: 001" |
| 1:10 | =MID(A1,4,4) | "Tách năm: 2024" |
| 1:30 | =LEN(A1) | "Đếm ký tự: 12" |
| 1:50 | =IF + LEFT + LEN | "Validate mã nhân viên" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Hàm chuẩn hóa văn bản** — TRIM, UPPER, LOWER, CONCATENATE. Like & Subscribe!"

---
*Bài 2.6: Hàm cắt chuỗi LEFT/RIGHT/MID/LEN — ROADMAP OpenOffice*
