# Bài 1.12: Trộn thư (Mail Merge) Cơ bản — In hàng loạt Thư mời, Giấy báo

---

## PHẦN A: STORYTELLING

### "Gửi 200 thư mời, gõ thủ công từng ngày!"

Em Hương — nhân viên sự kiện — nhận nhiệm vụ gửi 200 thư mời tham dự sự kiện. Mỗi thư phải cá nhân hóa: "Kính gửi Anh Nguyễn Văn A", "Kính gửi Chị Trần Thị B"... Chị ngồi gõ từng thư một. 200 thư, mất 2 ngày.

Sếp nói: "Sao không dùng **Mail Merge**? Chỉ cần 1 template thư và 1 danh sách dữ liệu — Writer tự điền tên vào từng thư!"

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Gửi 200 thư mời, gõ thủ công từng ngày |
| **Prerequisites** | Bài 1.1-1.11 |
| **Outcomes** | Tạo Mail Merge từ Calc spreadsheet, chèn fields, preview và in hàng loạt |

### Mail Merge Process

```
┌─────────────────────────────────────────────────────────────┐
│           MAIL MERGE PROCESS                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BƯỚC 1: TẠO DATA SOURCE (trong Calc)                     │
│  ┌──────┬──────────┬────────────┬──────────────┐           │
│  │ ID   │ HoTen    │ DiaChi     │ DienThoai    │           │
│  ├──────┼──────────┼────────────┼──────────────┤           │
│  │ 1    │ Nguyễn A │ Hà Nội     │ 0901234567   │           │
│  │ 2    │ Trần B   │ TP.HCM     │ 0912345678   │           │
│  │ 3    │ Lê C     │ Đà Nẵng    │ 0923456789   │           │
│  └──────┴──────────┴────────────┴──────────────┘           │
│                                                             │
│  BƯỚC 2: TẠO TEMPLATE THƯ (trong Writer)                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Kính gửi <HoTen>,                                  │   │
│  │  Công ty ABC trân trọng mời quý khách...           │   │
│  │  Địa chỉ: <DiaChi>                                 │   │
│  │  Liên hệ: <DienThoai>                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  BƯỚC 3: MAIL MERGE WIZARD                                  │
│  Tools → Mail Merge Wizard → 7 steps                      │
│  → Chọn data source → Chèn fields → Preview → In         │
│                                                             │
│  BƯỚC 4: KẾT QUẢ                                           │
│  Thư 1: "Kính gửi Nguyễn A..."                           │
│  Thư 2: "Kính gửi Trần B..."                             │
│  Thư 3: "Kính gửi Lê C..."                               │
│  → 200 thư trong 5 phút!                                  │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Mail Merge Wizard | Tools → Mail Merge Wizard | — |
| Insert Database Field | Insert → Database Field | — |
| Data Source | Tools → Data Sources | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Tạo Data Source trong Calc**

```
1. Mở Calc
2. Tạo bảng:
   ┌──────┬──────────┬────────────┬──────────────┐
   │ ID   │ HoTen    │ DiaChi     │ DienThoai    │
   │ 1    │ Nguyễn A │ Hà Nội     │ 0901234567   │
   │ 2    │ Trần B   │ TP.HCM     │ 0912345678   │
   │ 3    │ Lê C     │ Đà Nẵng    │ 0923456789   │
   └──────┴──────────┴────────────┴──────────────┘
3. Lưu: "DanhSach.ods"
```

**Bước 2: Tạo Template Thư trong Writer**

```
1. Mở Writer
2. Gõ:
   Kính gửi [HoTen],
   Công ty ABC trân trọng mời quý khách tham dự sự kiện.
   Địa chỉ: [DiaChi]
   Liên hệ: [DienThoai]
   Trân trọng,
   Phòng Marketing
```

**Bước 3: Chạy Mail Merge Wizard**

```
1. Tools → Mail Merge Wizard
2. Step 1: "Use the current document" → Next
3. Step 2: "Letter" → Next
4. Step 3: Chọn data source: "DanhSach.ods" → Next
5. Step 4: Insert fields: Highlight [HoTen] → Insert Database Field → HoTen
6. Lặp lại cho [DiaChi], [DienThoai]
7. Step 6: Preview → Kiểm tra từng thư
8. Step 7: "Save merged document" → Lưu file mới
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         MAIL MERGE CHEAT SHEET                              │
├─────────────────────────────────────────────────────────────┤
│  DATA SOURCE:   File Calc (.ods) với header row            │
│  TEMPLATE:      File Writer với [Field] placeholders       │
│  WIZARD:        Tools → Mail Merge Wizard (7 steps)        │
│  INSERT FIELD:  Insert → Database Field → Chọn field       │
│  PREVIEW:       Step 6 → Xem trước khi in                 │
│  EXPORT:        Step 7 → Save hoặc Print                   │
│                                                             │
│  ✅ Tên field phải trùng với header trong Calc             │
│  ✅ Preview TRƯỚC khi in/in hàng loạt                     │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Sau khi Mail Merge xong, export PDF rồi gửi email hàng loạt. Writer có thể gửi email trực tiếp từ Mail Merge Wizard!

### 📋 CheatSheet Phím tắt Bài 1.12

| Phím tắt | Hành động |
|---|---|
| `Tools → Mail Merge Wizard` | Bắt đầu Mail Merge |
| `Insert → Database Field` | Chèn field từ data source |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bạn gửi 200 thư mời, ngồi gõ từng thư một? Đủ rồi! Hôm nay mình sẽ hướng dẫn **Mail Merge** — tạo 200 thư cá nhân chỉ trong 5 phút!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Calc → Tạo data source | "Tạo danh sách trong Calc" |
| 0:50 | Writer → Tạo template | "Tạo template thư trong Writer" |
| 1:10 | Tools → Mail Merge Wizard | "Chạy Wizard 7 bước" |
| 1:30 | Insert Database Field | "Chèn fields vào template" |
| 1:50 | Preview → Save | "Xem trước và lưu kết quả" |

### 👋 Outro

> "Bài tiếp theo, mình sẽ hướng dẫn **Mail Merge nâng cao** — tạo Label và Phong bì. Like & Subscribe!"

---
*Bài 1.12: Mail Merge Cơ bản — ROADMAP OpenOffice*
