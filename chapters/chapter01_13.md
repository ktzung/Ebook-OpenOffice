# Bài 1.13: Trộn thư Mail Merge Nâng cao — Tạo Label (Nhãn dán) và Phong bì

---

## PHẦN A: STORYTELLING

### "In 200 nhãn dán bưu kiện — ngồi viết tay mất 1 ngày!"

Em Quỳnh — nhân viên Phòng Hậu cần — phải dán 200 nhãn bưu kiện gửi hàng. Trên nhãn cần có: Tên người nhận, Địa chỉ, SĐT, Mã bưu chính. Chị ngồi viết tay từng cái... 1 ngày mới xong.

Một đồng nghiệp nói: "Sao không dùng **Mail Merge → Labels**? Writer tự tạo 200 nhãn trên 1 trang A4, chỉ cần in ra và cắt!"

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | In 200 nhãn dán bưu kiện, viết tay mất 1 ngày |
| **Prerequisites** | Bài 1.12 (Mail Merge cơ bản) |
| **Outcomes** | Tạo Labels (nhãn dán), Envelopes (phong bì) từ Mail Merge |

### Labels & Envelopes trong Writer

```
┌─────────────────────────────────────────────────────────────┐
│           LABELS & ENVELOPES                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  LABELS (Nhãn dán):                                         │
│  ┌──────────┬──────────┬──────────┬──────────┐            │
│  │ Nguyễn A │ Trần B   │ Lê C     │ Phạm D   │            │
│  │ Hà Nội   │ TP.HCM   │ Đà Nẵng  │ Hải Phòng│            │
│  │ 09012345 │ 09123456 │ 09234567 │ 09345678 │            │
│  ├──────────┼──────────┼──────────┼──────────┤            │
│  │ Hoàng E  │ Ngô F    │ Vũ G     │ Đặng H   │            │
│  │ Cần Thơ  │ Huế      │ Nha Trang│ Vũng Tàu │            │
│  │ 09456789 │ 09567890 │ 09678901 │ 09789012 │            │
│  └──────────┴──────────┴──────────┴──────────┘            │
│  → Trang A4 chứa nhiều nhãn                               │
│  → Chỉ in 1 lần, cắt ra và dán                            │
│                                                             │
│  ENVELOPES (Phong bì):                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                                                     │   │
│  │           NGƯỜI NHẬN:                              │   │
│  │           Nguyễn Văn A                              │   │
│  │           123 Đường ABC, Hà Nội                     │   │
│  │           SĐT: 0901234567                           │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│  → Writer tự format phong bì chuẩn postal                 │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Insert Labels | File → New → Labels | — |
| Insert Envelope | Tools → Envelope | — |
| Mail Merge Labels | Tools → Mail Merge Wizard → Labels | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tạo Labels**

```
1. File → New → Labels
2. Tab "Labels":
   - Label stock: Avery A4/Letter
   - Label type: L7160 (33.9mm × 21.2mm, 3×7 layout)
3. Tab "Database":
   - Database: Chọn data source "DanhSach"
   - Table: Table1
   - Database field: HoTen, DiaChi, DienThoai
4. Tab "Format":
   - Font: Times New Roman 9pt
   - Alignment: Left
5. OK → Writer tạo sheet với 21 nhãn!
```

**Bước 2: Tạo Envelope**

```
1. Tools → Envelope
2. Tab "Envelope":
   - Addressee: [HoTen] + [DiaChi]
   - Sender: "Công ty ABC, 456 Đường XYZ, Hà Nội"
3. Tab "Format":
   - Size: DL (22cm × 11cm)
   - Orientation: Landscape
4. Tab "Print":
   - Include: Sender ✅
5. Send → Mail Merge Wizard → Chọn data source
6. Preview → Print
```

**Bước 3: Mail Merge Labels**

```
1. Tools → Mail Merge Wizard
2. Step 1: "Use the current document"
3. Step 2: "Labels"
4. Step 3: Chọn data source
5. Step 4: Insert fields vào label mẫu
6. Step 6: Preview
7. Step 7: Print hoặc Save
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         LABELS & ENVELOPES CHEAT SHEET                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  LABELS:                                                    │
│  → File → New → Labels → Chọn stock & type                │
│  → Avery A4 L7160: 33.9mm × 21.2mm, 3×7 = 21 nhãn/trang │
│  → Mail Merge Wizard → Labels                              │
│                                                             │
│  ENVELOPES:                                                 │
│  → Tools → Envelope → Nhập địa chỉ người nhận             │
│  → DL size: 22cm × 11cm (chuẩn bưu kiện VN)              │
│  → Send → Mail Merge → Print                               │
│                                                             │
│  ✅ Test in 1 trang trước khi in hàng loạt                 │
│  ✅ Kiểm tra alignment label trên máy in thực tế          │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Khi in Labels, ALWAYS test in 1 trang giấy thường trước. Sau khi đảm bảo alignment đúng, mới in trên giấy Label. Giấy Label rất đắt — in sai = lãng phí!

### 📋 CheatSheet Phím tắt Bài 1.13

| Phím tắt | Hành động |
|---|---|
| `File → New → Labels` | Tạo Labels |
| `Tools → Envelope` | Tạo Envelope |
| `Tools → Mail Merge Wizard` | Mail Merge cho Labels/Envelopes |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn in 200 nhãn dán bưu kiện, viết tay mất 1 ngày? Hôm nay mình sẽ hướng dẫn **Mail Merge Labels & Envelopes** — tạo 200 nhãn trên 1 trang A4, chỉ cần in ra và cắt!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | File → New → Labels | "Tạo Labels — chọn Avery L7160" |
| 0:50 | Insert fields | "Chèn fields vào label mẫu" |
| 1:10 | Tools → Envelope | "Tạo Envelope — chuẩn DL" |
| 1:30 | Mail Merge Wizard → Labels | "Mail Merge cho Labels" |
| 1:50 | Preview → Print | "Xem trước và in" |

### 👋 Outro

> "Kết thúc Chương 1: Writer! Bạn đã biết từ Font chuẩn đến Mail Merge Labels. Bài tiếp theo, mình sẽ bắt đầu **Chương 2: Calc**. Like & Subscribe!"

---
*Bài 1.13: Mail Merge Nâng cao — ROADMAP OpenOffice*
