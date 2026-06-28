# BÀI 7: Mail Merge & Tự Động Hóa

---

## 1. STORYTELLING: "Gửi 200 Thư Mời, Gõ Thủ Công Từng Ngày"

Em Hương — nhân viên sự kiện tại công ty du lịch — kể: "Sếp giao em gửi 200 thư mời tham dự sự kiện. Mỗi thư phải cá nhân hóa: 'Kính gửi Anh Nguyễn Văn A', 'Kính gửi Chị Trần Thị B'... Em ngồi gõ từng thư một. 200 thư, mất 2 ngày. Sếp bảo: 'Sao không dùng Mail Merge?' Em hỏi: 'Mail Merge là gì?' Sếp cười: 'Em biết Writer không? Writer có tính năng tự động tạo thư từ danh sách!'"

Hương đã khám phá ra **Mail Merge** — tính năng giúp bạn tạo hàng trăm thư cá nhân chỉ trong vài phút. Từ một template thư và một danh sách dữ liệu, Writer sẽ tự động điền tên, địa chỉ, số điện thoại vào từng thư.

Bài này sẽ hướng dẫn bạn cách dùng **Mail Merge** và các tính năng **tự động hóa** khác trong Writer.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Mail Merge & Tự Động Hóa Trong Writer |
| Đối tượng | Nhân viên văn phòng, Marketing |
| Độ khó | ⭐⭐⭐ (Trung bình) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 3, 4, 5 |
| Từ khóa | Mail Merge, Database, Fields, AutoText, AutoCorrect, Find & Replace |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Mail Merge** = Tạo thư cá nhân hóa từ template + danh sách dữ liệu
2. **Data Source** = Nguồn dữ liệu (Calc spreadsheet, CSV, database)
3. **Fields** = Trường dữ liệu cần chèn (tên, địa chỉ, số điện thoại)
4. **AutoText** = Đoạn văn bản mẫu, chèn nhanh bằng shortcut
5. **AutoCorrect** = Tự động sửa lỗi chính tả khi gõ

### ASCII Art: Mail Merge Process

```
┌─────────────────────────────────────────────────────────────────┐
│                    MAIL MERGE PROCESS                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  BƯỚC 1: TẠO DATA SOURCE                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Tạo file Calc (.ods) hoặc CSV với dữ liệu:           │   │
│  │  ┌──────┬──────────┬────────────┬────────────┐         │   │
│  │  │ ID   │ Tên      │ Địa Chỉ    │ Điện Thoại  │         │   │
│  │  ├──────┼──────────┼────────────┼────────────┤         │   │
│  │  │ 1    │ Nguyễn A │ Hà Nội     │ 0901234567 │         │   │
│  │  │ 2    │ Trần B   │ TP.HCM     │ 0912345678 │         │   │
│  │  │ 3    │ Lê C     │ Đà Nẵng    │ 0923456789 │         │   │
│  │  └──────┴──────────┴────────────┴────────────┘         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  BƯỚC 2: TẠO TEMPLATE THƯ                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Kính gửi <Tên>,                                       │   │
│  │                                                         │   │
│  │  Công ty ABC trân trọng mời quý khách tham dự...      │   │
│  │                                                         │   │
│  │  Địa chỉ: <Địa Chỉ>                                   │   │
│  │  Liên hệ: <Điện Thoại>                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  BƯỚC 3: MAIL MERGE                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Tools → Mail Merge Wizard                             │   │
│  │  → Chọn data source                                   │   │
│  │  → Chèn fields vào template                            │   │
│  │  → Preview kết quả                                    │   │
│  │  → Export: File mới, Email, hoặc Print                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  BƯỚC 4: KẾT QUẢ                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Thư 1: "Kính gửi Nguyễn A..."                       │   │
│  │  Thư 2: "Kính gửi Trần B..."                         │   │
│  │  Thư 3: "Kính gửi Lê C..."                           │   │
│  │  → 200 thư cá nhân hóa trong 5 phút!                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Chuẩn Bị Data Source

**Tạo file Calc với dữ liệu:**
```
1. Mở Calc
2. Tạo bảng:
   ┌──────┬──────────┬────────────┬──────────────┐
   │ ID   │ HoTen    │ DiaChi     │ DienThoai    │
   ├──────┼──────────┼────────────┼──────────────┤
   │ 1    │ Nguyễn A │ Hà Nội     │ 0901234567   │
   │ 2    │ Trần B   │ TP.HCM     │ 0912345678   │
   │ 3    │ Lê C     │ Đà Nẵng    │ 0923456789   │
   │ 4    │ Phạm D   │ Hải Phòng  │ 0934567890   │
   │ 5    │ Hoàng E  │ Cần Thơ    │ 0945678901   │
   └──────┴──────────┴────────────┴──────────────┘
3. Lưu file: "DanhSachKhachHang.ods"
```

### Bài tập 2: Tạo Template Thư

**Mở Writer → Gõ template:**
```
Kính gửi [Tên Khách Hàng],

Công ty ABC trân trọng mời quý khách tham dự Sự kiện Ra Mắt Sản Phẩm Mới
được tổ chức vào ngày 15/07/2026 tại Trung tâm Hội nghị Quốc gia, Hà Nội.

Địa chỉ: [Địa Chỉ Khách Hàng]
Liên hệ: [Điện Thoại Khách Hàng]

Trân trọng,
Phòng Marketing - Công ty ABC
```

### Bài tập 3: Chạy Mail Merge

**Bước 1: Kết nối Data Source**
```
1. Tools → Mail Merge Wizard
2. Step 1: "Select starting document"
   - Chọn "Use the current document"
   - Next
```

**Bước 2: Chọn Data Source**
```
3. Step 2: "Select document type"
   - Chọn "Letter"
   - Next
4. Step 3: "Insert address block"
   - "This document should contain an address block"
   - Chọn data source: "DanhSachKhachHang.ods"
   - Next
```

**Bước 3: Chèn Fields**
```
5. Step 4: "Create salutation"
   - Greeting line: "Kính gửi <HoTen>,"
   - Next
6. Step 5: "Insert merge fields"
   - Highlight "[Tên Khách Hàng]" → Insert → Database Field → HoTen
   - Highlight "[Địa Chỉ Khách Hàng]" → Insert → Database Field → DiaChi
   - Highlight "[Điện Thoại Khách Hàng]" → Insert → Database Field → DienThoai
   - Next
```

**Bước 4: Preview & Export**
```
7. Step 6: "Preview merge"
   - Xem trước từng thư → Kiểm tra dữ liệu
   - Next
8. Step 7: "Print or save merged document"
   - Chọn: "Save merged document" hoặc "Print merged document"
   - Save → Tạo file mới với tất cả 200 thư
```

### Bài tập 4: AutoText

**Tạo AutoText:**
```
1. Gõ đoạn văn bản mẫu: "Trân trọng,Phòng Marketing - Công ty ABC"
2. Chọn toàn bộ đoạn
3. Insert → AutoText
4. New → Tên: "Signature"
5. OK
```

**Dùng AutoText:**
```
1. Gõ "Signature"
2. Nhấn F3
3. AutoText tự động chèn đoạn văn!
```

### Bài tập 5: AutoCorrect

**Cấu hình AutoCorrect:**
```
1. Tools → AutoCorrect Options
2. Tab "Replace":
   - Thêm rule: "OO" → "OpenOffice"
   - Thêm rule: "TN" → "Trân trọng,"
3. Tab "Options":
   - Tích: "Correct TWo INitial CApitals" ✅
   - Tích: "Capitalize first letter of every sentence" ✅
4. OK
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Mail Merge Fields

```
┌─────────────────────────────────────────────────────────────┐
│              MAIL MERGE FIELDS                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CÁCH 1: DÙNG MAIL MERGE WIZARD                             │
│  Tools → Mail Merge Wizard → 7 steps                       │
│                                                             │
│  CÁCH 2: CHÈN FIELD THỦ CÔNG                                │
│  Insert → Field → Database                                  │
│  → Chọn Table → Chọn Field                                  │
│                                                             │
│  CÁCH 3: DÙNG DATABASE SOURCE                               │
│  View → Data Sources → Kéo field vào document              │
│                                                             │
│  FIELD TYPES:                                               │
│  ┌──────────────────┬───────────────────────────────────┐  │
│  │ Field            │ Mô tả                              │  │
│  ├──────────────────┼───────────────────────────────────┤  │
│  │ Database Field   │ Tên, Địa chỉ, SĐT từ data source │  │
│  │ Page Number      │ Số trang hiện tại                  │  │
│  │ Date             │ Ngày hiện tại                      │  │
│  │ Time             │ Giờ hiện tại                       │  │
│  │ Sheet Name       │ Tên sheet Calc                     │  │
│  └──────────────────┴───────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Tidy data source trước khi Mail Merge
  → Dùng tên field ngắn gọn, không dấu cách
  → Preview trước khi in/export
  → Tạo AutoText cho các đoạn thường dùng
  → Cấu hình AutoCorrect phù hợp

❌ KHÔNG nên:
  → Gõ 200 thư thủ công (dùng Mail Merge!)
  → Bỏ qua bước Preview
  → Dùng data source có dữ liệu trống
  → Không kiểm tra lại file export
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn được giao gửi 200 thư mời, mỗi thư phải cá nhân hóa tên, địa chỉ. Bạn ngồi gõ từng thư một? Đủ rồi! Hôm nay mình sẽ hướng dẫn bạn Mail Merge — cách tạo 200 thư cá nhân chỉ trong 5 phút bằng Writer."

### Concept (2 phút)
- Mail Merge = Template + Data Source → Thư cá nhân hóa
- Data Source: File Calc hoặc CSV
- Template: Thư mẫu với fields
- AutoText: Đoạn văn chèn nhanh bằng F3
- AutoCorrect: Tự động sửa lỗi khi gõ

### Live Demo (4 phút)
1. Tạo file Calc với 5 khách hàng
2. Tạo template thư trong Writer
3. Tools → Mail Merge Wizard → 7 steps
4. Chèn fields: HoTen, DiaChi, DienThoai
5. Preview → Export → Kiểm tra kết quả
6. Tạo AutoText → Gõ "Signature" + F3

### Pro-Tip (30 giây)
"Mẹo: Sau khi Mail Merge xong, bạn có thể export trực tiếp sang PDF rồi gửi email hàng loạt. Tools → Mail Merge Wizard → Step 7 → 'Send merged document as email' → Writer sẽ gửi email tự động cho từng người trong danh sách!"

### Outro (30 giây)
"Vậy là bạn đã biết cách dùng Mail Merge và AutoText trong Writer. Từ giờ, mỗi lần cần gửi thư cá nhân hóa, bạn chỉ cần 5 phút thay vì 2 ngày! Bài tiếp theo, mình sẽ hướng dẫn Review, Comment, và Track Changes — những tính năng cần thiết khi làm việc nhóm. Like & Subscribe!"

---
*Bài 7: Mail Merge & Tự Động Hóa — Giáo Trình OpenOffice Toàn Diện*
