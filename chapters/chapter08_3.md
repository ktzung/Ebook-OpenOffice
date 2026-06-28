# BÀI 29: So Sánh OpenOffice vs LibreOffice vs WPS vs MS Office

---

## 1. STORYTELLING: "Chọn Office Suite Nào? 4 Sự Lựa Chọn, 4 Câu Chuyện"

Em Phương — sinh viên năm 4 Đại học Kinh tế — kể: "Mình viết luận văn tốt nghiệp. Thầy hướng dẫn yêu cầu file .docx. Mình dùng OpenOffice Writer → Export .docx → Mở lại trong Word → Mất footnote, mất TOC format. Thầy nói: 'Em dùng LibreOffice đi, nó export .docx tốt hơn OpenOffice!'"

Phương hoang mang: "Rốt cuộc nên dùng cái nào?"

Câu trả lời: **Tùy nhu cầu**. Mỗi Office Suite có ưu nhược riêng:

```
┌─────────────────────────────────────────────────────────────────┐
│         SO SÁNH 4 OFFICE SUITES                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  📊 TỔNG QUAN:                                                 │
│  ┌─────────────┬──────────────┬──────────────┬──────────────┐  │
│  │ Feature     │ OpenOffice   │ LibreOffice  │ WPS Office   │  │
│  │             │              │              │              │  │
│  │ Giá         │ Miễn phí     │ Miễn phí     │ Freemium     │  │
│  │ Mã nguồn    │ Mở           │ Mở           │ Đóng         │  │
│  │ Cập nhật    │ Ít (năm/năm) │ Thường xuyên │ Thường xuyên │  │
│  │ MS Compat   │ Tốt          │ Tốt nhất     │ Tốt nhất     │  │
│  │ UI          │ Classic      │ Modern       │ Giống MS     │  │
│  │ Extension   Ít             │ Nhiều        Ít              │  │
│  │ Tốc độ      │ Chậm hơn     │ Nhanh        │ Nhanh nhất   │  │
│  │ Vietnamese  │ Có           │ Có           │ Tốt nhất     │  │
│  └─────────────┴──────────────┴──────────────┴──────────────┘  │
│                                                                 │
│  📊 TÌNH TRẠNG HIỆN TẠI (2026):                                │
│  • Apache OpenOffice: Ít cập nhật, cộng đồng nhỏ             │
│  • LibreOffice: Phát triển mạnh nhất, tính năng mới nhất     │
│  • WPS Office: Phổ biến nhất tại Việt Nam                    │
│  • MS Office: Đắt nhất nhưng mạnh nhất                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | So Sánh OpenOffice vs LibreOffice vs WPS vs MS Office |
| Đối tượng | Tất cả người dùng Office |
| Độ khó | ⭐⭐⭐⭐⭐ (Chuyên gia) |
| Thời gian học | 45 phút |
| Tiên quyết | Đã đọc qua giáo trình |
| From khóa | OpenOffice, LibreOffice, WPS, MS Office, Comparison, Migration |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **LibreOffice** = Fork của OpenOffice, phát triển mạnh hơn
2. **WPS Office** = Office suite miễn phí từ Trung Quốc, UI giống MS
3. **MS Office** = Đắt nhất, mạnh nhất, tương thích tốt nhất
4. **ODF** = Tiêu chuẩn quốc tế, được tất cả hỗ trợ
5. **Chọn theo nhu cầu**: Cá nhân → LibreOffice/WPS, Doanh nghiệp → MS Office

### ASCII Art: Office Suite Comparison

```
┌─────────────────────────────────────────────────────────────────┐
│              OFFICE SUITE COMPARISON                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TIÊU CHÍ ĐÁNH GIÁ:                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Tương thích MS Office (.docx/.xlsx/.pptx)         │   │
│  │  2. Tính năng mới (AI, Cloud, Collaboration)          │   │
│  │  3. Tốc độ & hiệu suất                                │   │
│  │  4. Cộng đồng & hỗ trợ                                 │   │
│  │  5. Chi phí (miễn phí vs trả phí)                     │   │
│  │  6. Bảo mật & Riêng tư                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TƯƠNG THÍCH MS OFFICE:                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Tốt nhất:  WPS ≈ LibreOffice > OpenOffice             │   │
│  │  → WPS: Gần như 100% tương thích                       │   │
│  │  → LibreOffice: ~95% tương thích                       │   │
│  │  → OpenOffice: ~85% tương thích                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TÍNH NĂNG MỚI:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  MS Office: AI Copilot, Real-time Collab, Cloud       │   │
│  │  LibreOffice: SmartArt, improved Export, Sidebar       │   │
│  │  WPS: AI writing, Cloud sync, PDF tools               │   │
│  │  OpenOffice: Ít tính năng mới                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tải & Cài Đặt LibreOffice

```
1. Truy cập: https://www.libreoffice.org
2. Download → Chọn phiên bản phù hợp
3. Cài đặt (tương tự OpenOffice)
4. So sánh giao diện với OpenOffice
```

### Bài tập 2: Test Tương Thích

```
1. Tạo file .odt trên OpenOffice Writer
2. Mở file trên LibreOffice Writer → So sánh
3. Mở file trên WPS Writer → So sánh
4. Mở file trên MS Word → So sánh
5. Ghi chú: feature nào bị mất/sai format
```

### Bài tập 3: Test Export

```
1. Tạo document phức tạp trên Writer:
   - Heading, TOC, Table, Image, Math Formula
2. Export .docx từ OpenOffice → Mở trên Word
3. Export .docx từ LibreOffice → Mở trên Word
4. Export .docx từ WPS → Mở trên Word
5. So sánh kết quả
```

### Bài tập 4: Benchmark

```
1. Mở file lớn (100 trang) trên mỗi suite
2. Đo thời gian: Mở file, Save, Export PDF
3. Kết quả:
   ┌──────────────────┬────────┬────────┬────────┐
   │ Thao tác        │ OO     │ LO     │ WPS    │
   ├──────────────────┼────────┼────────┼────────┤
   │ Mở file 100 trang│ 8s     │ 5s     │ 3s     │
   │ Save             │ 3s     │ 2s     │ 1s     │
   │ Export PDF       │ 12s    │ 8s     │ 6s     │
   └──────────────────┴────────┴────────┴────────┘
```

### Bài tập 5: Quyết Định Chọn Suite

```
Dựa trên kết quả test, quyết định:
- Cá nhân, học sinh: LibreOffice (miễn phí, tốt)
- Doanh nghiệp nhỏ: WPS Office (miễn phí, tương thích tốt)
- Doanh nghiệp lớn: MS Office (tính năng cao, integration)
- Nghiên cứu: LibreOffice + ODF (tiêu chuẩn mở)
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Migration Guide

```
┌─────────────────────────────────────────────────────────────┐
│              MIGRATION GUIDE                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CHUYỂN TỪ MS OFFICE SANG FREE OFFICE:                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Bước 1: Tải LibreOffice hoặc WPS                   │   │
│  │  Bước 2: Mở file .docx/.xlsx/.pptx                  │   │
│  │  Bước 3: Kiểm tra format                             │   │
│  │  Bước 4: Lưu file .odt/.ods/.odp                     │   │
│  │  Bước 5: Test export lại .docx để gửi MS Office     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  LƯU Ý QUAN TRỌNG:                                          │
│  → Macro VBA KHÔNG tương thích với OpenOffice BASIC       │
│  → PivotTable Excel → Data Pilot LibreOffice              │
│  → SmartArt → LibreOffice SmartArt (mới) hoặc Drawing    │
│  → MS Query → LibreOffice Query hoặc SQL                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Dùng ODF làm định dạng gốc
  → Export .docx khi gửi người dùng MS Office
  → Kiểm tra file export trước khi gửi
  → Backup file gốc định kỳ
  → Update lên phiên bản mới nhất

❌ KHÔNG nên:
  → Bỏ qua việc kiểm tra file export
  → Dùng file .doc (cũ) thay vì .docx
  → Không backup trước khi migrate
  → Chọn suite chỉ vì "miễn phí" (cân nhắc nhu cầu)
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn nên dùng OpenOffice, LibreOffice, WPS, hay MS Office? Mỗi cái có ưu nhược riêng. Hôm nay mình sẽ so sánh chi tiết 4 Office Suite — giúp bạn chọn cái phù hợp nhất!"

### Concept (3 phút)
- OpenOffice: Miễn phí, ít update
- LibreOffice: Miễn phí, phát triển mạnh nhất
- WPS Office: Miễn phí, UI giống MS, phổ biến VN
- MS Office: Đắt nhất, mạnh nhất
- Tiêu chí: Tính năng, Tương thích, Tốc độ, Chi phí

### Demo (4 phút)
1. Download LibreOffice → Cài đặt
2. Mở file .odt trên 3 suite → So sánh
3. Export .docx → Mở trên Word → So sánh
4. Benchmark: Mở/Save/Export speed test

### Pro-Tip (30 giây)
"Mẹo: Nếu bạn chỉ cần đọc/ghi .docx thông thường, WPS Office là lựa chọn tốt nhất — miễn phí, UI giống MS Office, và tương thích .docx tốt nhất trong 3 suite miễn phí!"

### Outro (30 giây)
"Vậy là bạn đã đọc xong toàn bộ Giáo Trình OpenOffice Toàn Diện — 29 bài học từ cơ bản đến nâng cao. Từ Writer, Calc, Impress đến Draw, Base, Math. Chúc bạn thành công! Like & Subscribe để không bỏ lỡ giáo trình mới!"

---
*Bài 29: So Sánh Office Suites — Giáo Trình OpenOffice Toàn Diện*
