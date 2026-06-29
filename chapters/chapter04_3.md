# Bài 4.3: Bảo vệ tệp, Khóa ô (Protect Cells) & Giới thiệu Macro cơ bản

---

## PHẦN A: STORYTELLING

### "File tính lương bị nhân viên sửa công thức — sếp phát hiện!"

Em Mai — nhân viên HR — gửi file tính lương cho 200 nhân viên xem. Có nhân viên sửa công thức lương trong Calc — thay hệ số 1.5 thành 2.0! Sếp phát hiện, nói: "Sao em không khóa ô công thức?"

Giải pháp: **Protect Cells** — khóa ô công thức, chỉ cho sửa ô dữ liệu.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | File tính lương bị sửa công thức |
| **Prerequisites** | Bài 1.1-4.2 |
| **Outcomes** | Protect file, Protect Cells, Record Macro |

### Protection & Macro

```
PROTECT FILE:
→ File → Save As → Password
→ Người khác cần password để mở/sửa

PROTECT CELLS:
→ Format → Cells → Cell Protection → Locked ✅
→ Tools → Protect Document → Sheet → Password
→ Chỉ ô KHÔNG locked mới sửa được

RECORD MACRO:
→ Tools → Macros → Record Macro
→ Quay lại thao tác → Lưu thành code
→ Run Macro để chạy lại tự động
```

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

**Bước 1: Bảo vệ file bằng Password**

```
1. File → Save As
2. Click "Save with password"
3. Enter password → OK
4. File được bảo vệ!
```

**Bước 2: Khóa ô công thức**

```
1. Chọn ô công thức (C1:C100)
2. Format → Cells → Tab "Cell Protection"
3. Tích: "Locked" ✅
4. OK
```

**Bước 3: Bảo vệ Sheet**

```
1. Tools → Protect Document → Sheet
2. Enter password
3. Chỉ các ô KHÔNG locked mới sửa được
4. Các ô locked → không thể sửa!
```

**Bước 4: Record Macro**

```
1. Tools → Macros → Record Macro
2. Tên: "FormatHeader"
3. OK → Thực hiện thao tác
4. Tools → Macros → Stop Recording
```

**Bước 5: Run Macro**

```
1. Tools → Macros → Run Macro
2. Chọn "FormatHeader"
3. Run → Thao tác tự động thực hiện!
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

```
┌─────────────────────────────────────────────────────────────┐
│         PROTECTION & MACRO CHEAT SHEET                      │
├─────────────────────────────────────────────────────────────┤
│  PROTECT FILE:    File → Save As → Password                │
│  LOCK CELLS:      Format → Cells → Cell Protection → Locked│
│  PROTECT SHEET:   Tools → Protect Document → Sheet         │
│  RECORD MACRO:    Tools → Macros → Record Macro            │
│  RUN MACRO:       Tools → Macros → Run Macro               │
│  EDIT MACRO:      Tools → Macros → Edit Macros             │
│                                                             │
│  ✅ LUÔN khóa ô công thức khi gửi file cho người khác    │
│  ✅ Record Macro để tự động hóa thao tác lặp             │
│  ✅ Backup file TRƯỚC khi chạy Macro                      │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Để khóa ô công thức: (1) Chọn ô → Format → Cells → Locked ✅, (2) Tools → Protect Document → Sheet → Password. Chỉ ô locked mới bị khóa!

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "File tính lương bị nhân viên sửa công thức? Đủ rồi! Hôm nay mình sẽ hướng dẫn **Bảo vệ tệp, Protect Cells, và Macro** — không ai sửa được nữa!"

### 💻 Thân bài

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Save As → Password | "Bảo vệ file" |
| 0:50 | Format → Cells → Locked | "Khóa ô công thức" |
| 1:10 | Protect Sheet → Password | "Bảo vệ sheet" |
| 1:30 | Record Macro | "Quay macro" |
| 1:50 | Run Macro | "Chạy macro" |

### 👋 Outro

> "Kết thúc TOÀN BỘ giáo trình! Bạn đã biết từ Font chuẩn Writer đến Macro Calc. Chúc bạn thành công! Like & Subscribe để không bỏ lỡ giáo trình mới!"

---
*Bài 4.3: Bảo vệ tệp, Protect Cells & Macro — ROADMAP OpenOffice*
