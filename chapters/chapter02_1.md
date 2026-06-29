# Bài 2.1: Tư duy dữ liệu (Text vs Number vs Date) & Sử dụng Fill Handle

---

## PHẦN A: STORYTELLING

### "Số điện thoại hiển thị '1.23E+09' — em không hiểu!"

Em Hùng — nhân viên sales — nhập 200 số điện thoại vào cột A trên Calc. Kết quả? Calc tự hiển thị "1.23E+09" thay vì "0901234567". Hùng hoảng: "Sao số điện thoại bị biến thành scientific notation?"

Nguyên nhân: Calc tự nhận diện dữ liệu. Khi bạn gõ dãy chữ số, Calc mặc định đây là **số** và hiển thị theo format scientific notation nếu quá dài.

Giải pháp: Đặt format cột thành **Text** trước khi nhập, hoặc thêm **dấu nháy đơn (')** trước số: `'0901234567`

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Số điện thoại hiển thị scientific notation |
| **Prerequisites** | Bài 1.1-1.13 |
| **Outcomes** | Phân biệt Text/Number/Date trong Calc, dùng Fill Handle hiệu quả |

### 3 loại dữ liệu trong Calc

```
┌─────────────────────────────────────────────────────────────┐
│           3 LOẠI DỮ LIỆU TRONG CALC                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TEXT (Văn bản):                                            │
│  → Căn TRÁI (default)                                      │
│  → "Nguyễn Văn A", "0901234567"                           │
│  → KHÔNG thể SUM/AVERAGE                                   │
│  → Thêm ' trước số để forced text: '0901234567            │
│                                                             │
│  NUMBER (Số):                                               │
│  → Căn PHẢI (default)                                      │
│  → 12345, 99.99, -500                                      │
│  → CÓ thể SUM/AVERAGE/MAX/MIN                             │
│  → Scientific notation: 1.23E+09                           │
│                                                             │
│  DATE (Ngày tháng):                                         │
│  → Căn PHẢI (default)                                      │
│  → 29/06/2026, 2026-06-29                                  │
│  → Tính toán được: 29/06 + 7 ngày = 06/07                  │
│                                                             │
│  FILL HANDLE:                                               │
│  → Kéo góc ô để điền tự động                              │
│  → Number: 1, 2, 3, 4... (hoặc 2, 4, 6, 8...)            │
│  → Date: 29/06, 30/06, 01/07...                            │
│  → Text: Copy (hoặc series nếu có pattern)                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Format Cells | Format → Cells | `Ctrl+1` |
| Fill Handle | Kéo góc ô | — |
| Fill Down | Edit → Fill → Down | `Ctrl+D` |
| Fill Right | Edit → Fill → Right | `Ctrl+R` |
| Series | Edit → Fill → Series | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Phân biệt Text vs Number**

```
1. Gõ "0901234567" vào A1 → Calc hiển thị 1.23E+09 (NUMBER)
2. Gõ '0901234567' vào A2 → Calc hiển thị 0901234567 (TEXT)
3. Gõ "Nguyễn" vào A3 → Calc hiển thị "Nguyễn" (TEXT)
4. Gõ 12345 vào A4 → Calc hiển thị 12345 (NUMBER)
```

**Bước 2: Dùng Fill Handle**

```
1. Gõ "Tháng 1" vào A1
2. Kéo góc ô xuống A12
3. Calc tự điền: Tháng 1, Tháng 2, ..., Tháng 12
```

**Bước 3: Fill Series số**

```
1. Gõ 1 vào A1, 2 vào A2
3. Chọn A1:A2
4. Kéo góc ô xuống A10
5. Calc điền: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
```

**Bước 4: Fill Date**

```
1. Gõ 29/06/2026 vào A1
2. Kéo góc ô xuống A7
3. Calc điền: 29/06, 30/06, 01/07, 02/07, 03/07, 04/07, 05/07
```

**Bước 5: Force Text cho số điện thoại**

```
1. Chọn cột A (click header cột A)
2. Format → Cells → Tab "Numbers"
3. Category: Text
4. OK
5. Gõ số điện thoại: 0901234567 → Hiển thị đúng!
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         TEXT vs NUMBER vs DATE                              │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┬──────────┬──────────┐                        │
│  │ TEXT     │ NUMBER   │ DATE     │                        │
│  ├──────────┼──────────┼──────────┤                        │
│  │ Căn trái │ Căn phải │ Căn phải │                        │
│  │ 09012345 │ 1.23E+09 │ 29/06/26 │                        │
│  │ Nguyễn   │ 12345    │ 01/07/26 │                        │
│  │ ABC      │ -500     │ 15/12/25 │                        │
│  └──────────┴──────────┴──────────┘                        │
│                                                             │
│  FILL HANDLE: Kéo góc ô để điền tự động                   │
│  → Number: 1, 2, 3... hoặc 2, 4, 6...                    │
│  → Date: 29/06, 30/06, 01/07...                           │
│  → Text: Copy hoặc series                                  │
│                                                             │
│  ✅ Dùng ' (dấu nháy đơn) để forced text                  │
│  ✅ Đặt format TRƯỚC khi nhập dữ liệu                    │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Để nhập số điện thoại đúng格式, đặt format cột thành **Text** TRƯỚC khi nhập. Hoặc thêm **'** trước số: `'0901234567`. Nếu đã nhập sai → Format Cells → Text → OK → Nhập lại!

### 📋 CheatSheet Phím tắt Bài 2.1

| Phím tắt | Hành động |
|---|---|
| `Ctrl+1` | Format Cells |
| `Ctrl+D` | Fill Down |
| `Ctrl+R` | Fill Right |
| `'` trước số | Forced Text |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn nhập số điện thoại, Calc hiển thị '1.23E+09'? Hôm nay mình sẽ hướng dẫn **Tư duy dữ liệu** trong Calc — phân biệt Text, Number, Date và dùng Fill Handle hiệu quả."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Gõ số điện thoại → Scientific notation | "Nhập số DT → Bị scientific notation!" |
| 0:50 | Gõ '0901234567 → Đúng | "Dùng ' để forced text" |
| 1:10 | Fill Handle: Tháng 1-12 | "Fill Handle tự điền series" |
| 1:30 | Fill Series: 1-10 | "Fill Series số tự động" |
| 1:50 | Format Cells → Text | "Đặt format Text cho cột SĐT" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Format Cells** — custom format số tiền, ngày tháng chuẩn Việt Nam. Like & Subscribe!"

---
*Bài 2.1: Tư duy dữ liệu & Fill Handle — ROADMAP OpenOffice*
