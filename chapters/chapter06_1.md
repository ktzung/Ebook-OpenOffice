# BÀI 22: Base Cơ Bản — Tạo Database

---

## 1. STORYTELLING: "Quản Lý 1000 Khách Hàng Trên Excel, File Crash!"

Em Khoa — nhân viên sales tại công ty bất động sản — kể: "Mình quản lý 1000 khách hàng trên file Excel. Tên, SĐT, địa chỉ, lịch sử giao dịch, sở thích... File Excel ngày càng nặng: 50MB. Mỗi lần mở file mất 2 phút. Có lần file crash, mất hết dữ liệu 3 tháng!"

Khoa đã mắc lỗi: **dùng spreadsheet thay vì database**. Excel/Calc được thiết kế cho tính toán, KHÔNG PHẢI cho quản lý dữ liệu. Database (như Base) được thiết kế để: lưu trữ dữ liệu lớn, truy vấn nhanh, đảm bảo tính toàn vẹn, và backup dễ dàng.

Bài này sẽ hướng dẫn bạn cách dùng **Base** — ứng dụng database trong OpenOffice.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Base Cơ Bản — Tạo Database |
| Đối tượng | Nhân viên sales, Kế toán, Quản lý |
| Độ khó | ⭐⭐⭐⭐ (Nâng cao) |
| Thời gian học | 75 phút |
| Tiên quyết | Hiểu biết cơ bản về dữ liệu |
| Từ khóa | Database, Table, Field, Primary Key, Record, HSQLDB, MySQL, Embedded |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **Base** = Ứng dụng database trong OpenOffice
2. **Table** = Bảng chứa dữ liệu (như sheet trong Calc)
3. **Field** = Cột trong bảng (tên, SĐT, địa chỉ...)
4. **Primary Key** = Trường duy nhất định danh mỗi record
5. **Record** = Dòng dữ liệu trong bảng

### ASCII Art: Base Database System

```
┌─────────────────────────────────────────────────────────────────┐
│                    BASE DATABASE SYSTEM                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  COMPONENTS:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. TABLES    → Lưu trữ dữ liệu                        │   │
│  │  2. QUERIES   → Truy vấn dữ liệu (SQL)                │   │
│  │  3. FORMS     → Giao diện nhập liệu                     │   │
│  │  4. REPORTS   → Báo cáo in ấn                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  DATABASE:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │   │
│  │  │ KhachHang    │  │ DonHang      │  │ SanPham      │ │   │
│  │  ├──────────────┤  ├──────────────┤  ├──────────────┤ │   │
│  │  │ ID (PK)     │  │ ID (PK)     │  │ ID (PK)     │ │   │
│  │  │ Ten         │  │ MaKH (FK)   │  │ TenSP       │ │   │
│  │  │ SĐT         │  │ MaSP (FK)   │  │ Gia         │ │   │
│  │  │ DiaChi      │  │ Ngay        │  │ MoTa        │ │   │
│  │  │ Email       │  │ SoLuong     │  │             │ │   │
│  │  └──────────────┘  │ ThanhTien   │  └──────────────┘ │   │
│  │                     └──────────────┘                    │   │
│  │                                                         │   │
│  │  FK = Foreign Key (khóa ngoại, liên kết bảng khác)    │   │
│  │  PK = Primary Key (khóa chính, duy nhất)              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SQL QUERY:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SELECT Ten, SĐT, Email                                │   │
│  │  FROM KhachHang                                        │   │
│  │  WHERE DiaChi = 'Hà Nội'                               │   │
│  │  ORDER BY Ten ASC                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tạo Database Mới

```
1. Mở OpenOffice → File → New → Database
2. Chọn "Create a new database"
3. Database type: "Embedded" (HSQLDB)
4. Tích: "Register the database" ✅
5. Tích: "Open the database for editing" ✅
6. Finish → Lưu file: "QuanLyKhachHang.odb"
```

### Bài tập 2: Tạo Table

```
1. Double-click "Create Table in Design View"
2. Tạo bảng "KhachHang":
   ┌────────────────┬──────────────┬──────────┐
   │ Field Name     │ Field Type   │ Primary  │
   ├────────────────┼──────────────┼──────────┤
   │ MaKH          │ Integer      │ ✅       │
   │ TenKH         │ Text (50)    │          │
   │ SoDienThoai   │ Text (15)    │          │
   │ Email         │ Text (100)   │          │
   │ DiaChi        │ Text (200)   │          │
   │ NgaySinh      │ Date         │          │
   │ GhiChu        │ Memo         │          │
   └────────────────┴──────────────┴──────────┘
3. Save → Tên bảng: "KhachHang"
4. Tạo Primary Key: Click MaKH → Edit → Primary Key ✅
```

### Bài tập 3: Nhập D liệu

```
1. Double-click "KhachHang" → Hiện datasheet view
2. Nhập dữ liệu:
   ┌──────┬────────────┬──────────────┬──────────────────┬───────────┐
   │ MaKH │ TenKH      │ SoDienThoai  │ Email            │ DiaChi    │
   ├──────┼────────────┼──────────────┼──────────────────┼───────────┤
   │ 1    │ Nguyễn A   │ 0901234567   │ a@gmail.com     │ Hà Nội   │
   │ 2    │ Trần B     │ 0912345678   │ b@yahoo.com     │ TP.HCM   │
   │ 3    │ Lê C       │ 0923456789   │ c@outlook.com   │ Đà Nẵng  │
   └──────┴────────────┴──────────────┴──────────────────┴───────────┘
```

### Bài tập 4: Tạo Table Liên Kết

```
1. Tạo bảng "DonHang":
   ┌────────────────┬──────────────┬──────────┐
   │ MaDH          │ Integer      │ ✅       │
   │ MaKH          │ Integer      │          │ ← Foreign Key
   │ NgayDat       │ Date         │          │
   │ TongTien      │ Decimal      │          │
   └────────────────┴──────────────┴──────────┘

2. Tạo relationship:
   Tools → Relationships
   Drag MaKH từ KhachHang sang MaKH trong DonHang
   → Tạo liên kết 1-nhiều
```

### Bài tập 5: Tạo Form Nhập Liệu

```
1. Double-click "Create Form in Design View"
2. Form Wizard → Chọn bảng "KhachHang"
3. Chọn fields: MaKH, TenKH, SoDienThoai, Email, DiaChi
4. Layout: Columnar (1 cột)
5. Style: Blue
6. Finish → Form xuất hiện!
7. Test: Nhập dữ liệu mới qua Form
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Base Components

```
┌─────────────────────────────────────────────────────────────┐
│              BASE COMPONENTS                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TABLES:                                                    │
│  → Lưu trữ dữ liệu thô                                    │
│  → Đặt Primary Key cho mỗi table                           │
│  → Liên kết tables bằng Foreign Key                       │
│                                                             │
│  QUERIES:                                                   │
│  → Truy vấn dữ liệu (SQL)                                 │
│  → Lọc, sắp xếp, tổng hợp                                 │
│  → Union, Join, Subquery                                   │
│                                                             │
│  FORMS:                                                     │
│  → Giao diện nhập liệu                                     │
│  → Controls: Text Box, Combo Box, Button, Image            │
│  → Validation rules                                        │
│                                                             │
│  REPORTS:                                                   │
│  → Báo cáo in ấn                                          │
│  → Nhóm, tính tổng, tạo biểu đồ                          │
│  → Export PDF                                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### SQL Basics

```sql
-- SELECT: Lấy dữ liệu
SELECT * FROM KhachHang;
SELECT TenKH, Email FROM KhachHang WHERE DiaChi = 'Hà Nội';

-- INSERT: Thêm dữ liệu
INSERT INTO KhachHang (MaKH, TenKH, SoDienThoai)
VALUES (4, 'Phạm D', '0934567890');

-- UPDATE: Sửa dữ liệu
UPDATE KhachHang SET Email = 'new@gmail.com' WHERE MaKH = 1;

-- DELETE: Xóa dữ liệu
DELETE FROM KhachHang WHERE MaKH = 4;

-- ORDER BY: Sắp xếp
SELECT * FROM KhachHang ORDER BY TenKH ASC;

-- JOIN: Liên kết bảng
SELECT K.TenKH, D.NgayDat, D.TongTien
FROM KhachHang K
JOIN DonHang D ON K.MaKH = D.MaKH;
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn quản lý 1000 khách hàng trên Excel, file crash mất hết dữ liệu? Đủ rồi! Hôm nay mình sẽ hướng dẫn Base — ứng dụng database trong OpenOffice. Lưu trữ an toàn, truy vấn nhanh, không bao giờ crash!"

### Concept (2 phút)
- Base = Database trong OpenOffice
- Table = Bảng dữ liệu (Field, Record, Primary Key)
- Query = Truy vấn SQL
- Form = Giao diện nhập liệu
- Report = Báo cáo in ấn

### Live Demo (5 phút)
1. File → New → Database → Embedded
2. Create Table → Fields: MaKH, TenKH, SĐT, Email
3. Set Primary Key → Nhập dữ liệu
4. Create Form → Wizard → Chọn fields → Layout
5. Test Form → Nhập dữ liệu mới

### Pro-Tip (30 giây)
"Mẹo: Nếu bạn quen dùng MySQL hoặc PostgreSQL, Base có thể kết nối với external database thay vì embedded. File → New → Database → 'Connect to existing database' → Chọn MySQL/PostgreSQL/Oracle. Khi đó, Base chỉ là giao diện — dữ liệu nằm trên server!"

### Outro (30 giây)
"Vậy là bạn đã biết tạo database cơ bản trong Base. Bài tiếp theo, mình sẽ hướng dẫn Query & Report — cách truy vấn và tạo báo cáo. Like & Subscribe!"

---
*Bài 22: Base Cơ Bản — Giáo Trình OpenOffice Toàn Diện*
