# BÀI 23: Query & Report

---

## 1. STORYTELLING: "Sếp Hỏi: 'Khách Hà Nội Mua Bao Nhiêu?' — Em Ngồi Đếm Thủ Công"

Em Thương — nhân viên data entry tại công ty TMĐT — kể: "Sếp hỏi: 'Tháng 6, khách Hà Nội đặt bao nhiêu đơn, tổng bao nhiêu tiền?' Em mở database, sort theo địa chỉ, filter Hà Nội, đếm tay từng đơn... 30 phút mới xong. Sếp bảo: 'Sao không viết query?' Em hỏi: 'Query là gì?'"

Query trong Base là câu SQL giúp bạn **truy vấn dữ liệu** nhanh chóng. Thay vì ngồi đếm thủ công, bạn viết 1 câu query và nhận kết quả trong 1 giây.

Bài này sẽ hướng dẫn bạn cách tạo **Query** và **Report** trong Base.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Query & Report Trong Base |
| Đối tượng | Nhân viên data, Kế toán |
| Độ khó | ⭐⭐⭐⭐ (Nâng cao) |
| Thời gian học | 75 phút |
| Tiên quyết | Bài 22 |
| Từ khóa | SQL, SELECT, WHERE, JOIN, GROUP BY, HAVING, Report Wizard, Grouping |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **Query** = Câu SQL truy vấn dữ liệu
2. **SELECT** = Lấy dữ liệu từ table
3. **WHERE** = Lọc dữ liệu theo điều kiện
4. **JOIN** = Liên kết nhiều tables
5. **Report** = Báo cáo in ấn từ query

### ASCII Art: Query & Report

```
┌─────────────────────────────────────────────────────────────────┐
│                    QUERY & REPORT SYSTEM                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  QUERY TYPES:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. SELECT Query: Lấy dữ liệu                         │   │
│  │  SELECT Ten, SĐT FROM KhachHang WHERE DiaChi='HN'      │   │
│  │                                                         │   │
│  │  2. Parameter Query: Hỏi input khi chạy               │   │
│  │  SELECT * FROM KhachHang WHERE DiaChi = [Nhập tỉnh]    │   │
│  │                                                         │   │
│  │  3. Action Query: Thêm/Sửa/Xóa dữ liệu               │   │
│  │  UPDATE KhachHang SET Email = 'new@...' WHERE ID=1     │   │
│  │                                                         │   │
│  │  4. Crosstab Query: Tổng hợp dạng bảng pivot          │   │
│  │  SELECT DiaChi, COUNT(*), SUM(TongTien)               │   │
│  │  FROM DonHang GROUP BY DiaChi                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  REPORT:                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │  BÁO CÁO DOANH THU THÁNG 6/2026               │   │   │
│  │  ├─────────────────────────────────────────────────┤   │   │
│  │  │  Khu Vực   │ Số ĐH  │ Tổng Tiền  │ Trung Bình │   │   │
│  │  │  ─────────┼────────┼────────────┼────────────  │   │   │
│  │  │  Hà Nội   │   150  │  3,000M    │  20M        │   │   │
│  │  │  TP.HCM   │   200  │  5,000M    │  25M        │   │   │
│  │  │  Đà Nẵng  │    80  │  1,600M    │  20M        │   │   │
│  │  │  ─────────┼────────┼────────────┼────────────  │   │   │
│  │  │  TỔNG     │   430  │  9,600M    │  22.3M      │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tạo Query Đơn Giản

```
1. Double-click "Create Query in Design View"
2. Thêm bảng: KhachHang, DonHang
3. Chọn fields: TenKH, SoDienThoai, NgayDat, TongTien
4. Sort: TenKH (Ascending)
5. Run (F5) → Kết quả hiển thị!
```

### Bài tập 2: Query với WHERE

```
-- Tìm khách Hà Nội
SELECT TenKH, SoDienThoai, Email
FROM KhachHang
WHERE DiaChi = 'Hà Nội';

-- Tìm đơn hàng tháng 6
SELECT * FROM DonHang
WHERE NgayDat BETWEEN '2026-06-01' AND '2026-06-30';

-- Tìm khách có tổng tiền > 10 triệu
SELECT K.TenKH, SUM(D.TongTien) AS TongTien
FROM KhachHang K
JOIN DonHang D ON K.MaKH = D.MaKH
GROUP BY K.TenKH
HAVING SUM(D.TongTien) > 10000000;
```

### Bài tập 3: Query với JOIN

```
-- Liệt kê đơn hàng kèm tên khách
SELECT K.TenKH, D.NgayDat, D.TongTien
FROM KhachHang K
INNER JOIN DonHang D ON K.MaKH = D.MaKH
ORDER BY D.NgayDat DESC;

-- Liệt kê KH chưa có đơn hàng
SELECT K.TenKH, K.SoDienThoai
FROM KhachHang K
LEFT JOIN DonHang D ON K.MaKH = D.MaKH
WHERE D.MaDH IS NULL;
```

### Bài tập 4: Tạo Report

```
1. Click "Create Report in Design View"
2. Report Wizard → Chọn query: "DoanhThuThang6"
3. Chọn fields: TenKH, NgayDat, TongTien
4. Grouping: Theo DiaChi
5. Sorting: Theo TongTien (Descending)
6. Layout: Tabular
7. Style: Elegant
8. Finish → Report xuất hiện!
```

### Bài tập 5: Report với Tổng Hợp

```
1. Report Wizard → Chọn query
2. Grouping: Theo DiaChi
3. Add Summary:
   - Field: TongTien
   - Function: Sum
   - Show grand total: Yes
4. Finish → Report có tổng hợp!
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### SQL Cheat Sheet

```
┌─────────────────────────────────────────────────────────────┐
│              SQL CHEAT SHEET                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SELECT: Lấy dữ liệu                                       │
│  SELECT column1, column2 FROM table WHERE condition;        │
│                                                             │
│  WHERE: Lọc dữ liệu                                        │
│  WHERE column = 'value'                                    │
│  WHERE column > 100                                        │
│  WHERE column BETWEEN 1 AND 10                             │
│  WHERE column IN ('A', 'B', 'C')                           │
│  WHERE column LIKE '%keyword%'                             │
│  WHERE column IS NULL                                      │
│                                                             │
│  JOIN: Liên kết bảng                                       │
│  INNER JOIN: Chỉ records khớp                              │
│  LEFT JOIN: Tất cả records bên trái                       │
│  RIGHT JOIN: Tất cả records bên phải                      │
│  FULL JOIN: Tất cả records                                 │
│                                                             │
│  GROUP BY: Nhóm dữ liệu                                   │
│  SELECT column, COUNT(*), SUM(amount)                      │
│  FROM table GROUP BY column;                               │
│                                                             │
│  ORDER BY: Sắp xếp                                         │
│  ORDER BY column ASC (tăng) / DESC (giảm)                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Tên table/field ngắn gọn, không dấu cách
  → Đặt Primary Key cho mọi table
  → Dùng Foreign Key để liên kết tables
  → Test query với dữ liệu nhỏ trước
  → Backup database định kỳ

❌ KHÔNG nên:
  → Dùng SELECT * trong production (chọn cụ thể column)
  → Bỏ qua WHERE khi UPDATE/DELETE
  → Không đặt Primary Key
  → Query quá phức tạp (>5 JOIN)
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Sếp hỏi: 'Khách Hà Nội mua bao nhiêu?' Bạn ngồi đếm thủ công 30 phút? Đủ rồi! Hôm nay mình sẽ hướng dẫn Query & Report trong Base — trả lời mọi câu hỏi về dữ liệu trong 1 giây!"

### Concept (2 phút)
- Query: SQL truy vấn dữ liệu
- SELECT, WHERE, JOIN, GROUP BY
- Report: Báo cáo in ấn từ query
- Grouping, Sorting, Summary

### Live Demo (5 phút)
1. Create Query → Design View → Thêm tables
2. Chọn fields → Sort → Run
3. SQL view: Viết query WHERE, JOIN
4. Report Wizard → Chọn query → Grouping → Summary
5. Export Report PDF

### Pro-Tip (30 giây)
"Mẹo: Khi viết query phức tạp, bắt đầu từ SELECT * trước, rồi dần dần thêm WHERE, JOIN, GROUP BY. Nếu gặp lỗi, check từng phần. Base sẽ hiển thị lỗi SQL để bạn debug!"

### Outro (30 giây)
"Bài tiếp theo — bài cuối cùng về Base — mình sẽ hướng dẫn Form Designer: cách tạo form nhập liệu chuyên nghiệp với controls. Like & Subscribe!"

---
*Bài 23: Query & Report — Giáo Trình OpenOffice Toàn Diện*
