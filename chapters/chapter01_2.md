# BÀI 2: Cài Đặt & Giao Diện OpenOffice

---

## 1. STORYTELLING: "Cài 3 Lần Mới Thành Công"

Em Hùng — sinh viên năm 1 Đại học Bách Khoa — kể: "Em tải OpenOffice về, cài xong mở lên thì thấy... Tiếng Đức! Em chẳng hiểu gì cả. Google dịch thì cũng nửa hiểu nửa không."

Thì ra, Hùng tải nhầm phiên bản tiếng Đức vì chọn link download ở cuối trang. "Mấy lần sau em mới biết phải chọn đúng ngôn ngữ. Rồi lại gặp lỗi 'Java Runtime not found' — hoảng hồn tưởng cài sai."

Hùng không đơn độc. Rất nhiều người gặp vấn đề khi cài OpenOffice lần đầu:
- Tải nhầm phiên bản (32-bit vs 64-bit)
- Chọn sai ngôn ngữ
- Bỏ qua yêu cầu Java Runtime
- Không biết cách setup mặc định

Bài này sẽ hướng dẫn **cài đặt đúng cách** và **làm quen với giao diện** OpenOffice một cách chi tiết nhất.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Cài đặt & Giao diện Apache OpenOffice |
| Đối tượng | Tất cả người dùng máy tính |
| Độ khó | ⭐ (Mới bắt đầu) |
| Thời gian học | 40 phút |
| Tiên quyết | Bài 1 |
| Từ khóa | Cài đặt, Giao diện, Menu, Toolbar, Java Runtime, Language Pack |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Tải từ apache.org** — KHÔNG tải từ trang lạ (tránh malware)
2. Chọn đúng **phiên bản** (Windows/macOS/Linux) và **ngôn ngữ**
3. **Java Runtime Environment (JRE)** cần cho Base và một số tính năng nâng cao
4. Giao diện gồm: **Menu Bar → Toolbar → Formatting Bar → Document Area → Status Bar**
5. **Customize** giao diện qua View menu và Tools → Options

### ASCII Art: Quy Trình Cài Đặt

```
┌─────────────────────────────────────────────────────────────┐
│              QUY TRÌNH CÀI ĐẶT OPENOFFICE                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BƯỚC 1: TẢI                                                │
│  ┌───────────────────────────────────────────────────┐      │
│  │  apache.org → Download → Chọn OS + Language      │      │
│  │  File: Apache_OpenOffice_x.x.x_Win_install_en-US │      │
│  └───────────────────────────────────────────────────┘      │
│                          │                                  │
│                          ▼                                  │
│  BƯỚC 2: CÀI ĐẶT                                            │
│  ┌───────────────────────────────────────────────────┐      │
│  │  Run .exe → Welcome → Choose Type → Location     │      │
│  │  → Typical Installation → Install → Finish        │      │
│  └───────────────────────────────────────────────────┘      │
│                          │                                  │
│                          ▼                                  │
│  BƯỚC 3: JAVA RUNTIME (Tùy chọn)                             │
│  ┌───────────────────────────────────────────────────┐      │
│  │  Nếu cần Base → Cài JRE từ adoptium.net          │      │
│  │  Tools → Options → Java → Chọn JVM               │      │
│  └───────────────────────────────────────────────────┘      │
│                          │                                  │
│                          ▼                                  │
│  BƯỚC 4: LANGUAGE PACK (Tùy chọn)                            │
│  ┌───────────────────────────────────────────────────┐      │
│  │  Tải Language Pack → Cài đặt                     │      │
│  │  Tools → Options → Language Settings → Chọn tiếng │      │
│  └───────────────────────────────────────────────────┘      │
│                          │                                  │
│                          ▼                                  │
│  BƯỚC 5: KHỞI ĐỘNG & SETUP MẶC ĐỊNH                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │  Open OO → Chọn chương trình mặc định            │      │
│  │  Tools → Options → Load/Save → Đặt định dạng     │      │
│  └───────────────────────────────────────────────────┘      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Chi Tiết Giao Diện Writer

```
┌─────────────────────────────────────────────────────────────────┐
│ File  Edit  View  Insert  Format  Tools  Table  Window  Help   │ ← ① MENU BAR
├─────────────────────────────────────────────────────────────────┤
│ ② STANDARD TOOLBAR                                              │
│ [📄][📂][💾][🖨️] | [✂️][📋][📎] | [↩️][↪️] | [🔍][📏]        │
├─────────────────────────────────────────────────────────────────┤
│ ③ FORMATTING BAR                                                │
│ Style:[Normal ▼] Font:[Arial ▼] Size:[12 ▼] B I U Sₐ A̲      │
├─────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐    │
│ │                                                         │    │
│ │              ④ DOCUMENT AREA                            │    │
│ │                                                         │    │
│ │    Đây là nơi bạn soạn thảo văn bản.                   │    │
│ │    Nó giống như tờ giấy A4 thực sự.                    │    │
│ │                                                         │    │
│ │    [Ruler: ←───────────────0───────────────→]          │    │
│ │                                                         │    │
│ └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│ ⑤ STATUS BAR                                                    │
│ Pg 1/1 │ Words: 12 │ Characters: 65 │ Language: English (US)   │
└─────────────────────────────────────────────────────────────────┘

 ① Menu Bar: Tất cả lệnh (File, Edit, View, Insert, Format, Tools, Table, Window, Help)
 ② Standard Toolbar: Lệnh thường dùng (New, Open, Save, Print, Copy, Paste...)
 ③ Formatting Bar: Định dạng nhanh (Font, Size, Bold, Italic, Color...)
 ④ Document Area: Nơi soạn thảo — hiển thị đúng như khi in
 ⑤ Status Bar: Thông tin trang, số từ, ngôn ngữ hiện tại
```

### Phân Biệt Các Chương Trình Trong OpenOffice

```
┌──────────────┬──────────────────────────────────────────────────┐
│ Chương Trình │ Mở Từ                                           │
├──────────────┼──────────────────────────────────────────────────┤
│ Writer       │ File → New → Text Document                       │
│ Calc         │ File → New → Spreadsheet                         │
│ Impress      │ File → New → Presentation                        │
│ Draw         │ File → New → Drawing                              │
│ Base         │ File → New → Database                             │
│ Math         │ File → New → Formula (hoặc Insert → Object →     │
│              │ Formula trong Writer/Calc/Impress)                │
└──────────────┴──────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Cài Đặt OpenOffice (Windows)

**Bước 1: Kiểm tra hệ thống**
```
- Nhấn Win + Pause → Xem "System type"
- Nếu 64-bit → Tải phiên bản 64-bit
- Nếu 32-bit → Tải phiên bản 32-bit
- Yêu cầu: Windows 7/8/10/11, 256MB RAM, 1.5GB ổ cứng trống
```

**Bước 2: Tải OpenOffice**
```
1. Mở trình duyệt → https://openoffice.apache.org
2. Nhấn "Download OpenOffice"
3. Chọn: Operating System: Windows | Language: English (US)
4. Nhấn "Download Latest Version"
5. Chờ file tải xong (~150MB)
```

**Bước 3: Cài đặt**
```
1. Chạy file .exe vừa tải
2. Welcome → Next
3. Customer Installation → Next
4. Destination Folder: Để mặc định (C:\Program Files\Apache OpenOffice)
5. Setup Type: Typical → Install
6. Chờ cài đặt (~2-3 phút) → Finish
```

**Bước 4: Khởi động lần đầu**
```
1. Mở Apache OpenOffice 4 từ Desktop hoặc Start Menu
2. Lần đầu sẽ hiện "Welcome to OpenOffice"
3. Chọn "Text Document" → Next
4. Nhập tên (optional) → Finish
5. Writer mở ra — sẵn sàng sử dụng!
```

### Bài tập 2: Khám Phá Giao Diện Writer

**Thao tác 1: Gõ và định dạng văn bản**
```
1. Gõ dòng: "Chào mừng đến với OpenOffice!"
2. Chọn toàn bộ dòng (Ctrl+A)
3. Thay font:Arial → Times New Roman
4. Thay size: 12 → 18
5. Nhấn Ctrl+B (Bold) → chữ in đậm
6. Nhấn Ctrl+I (Italic) → chữ in nghiêng
7. Nhấn Ctrl+U (Underline) → chữ gạch chân
```

**Thao tác 2: Lưu file**
```
1. Nhấn Ctrl+S (hoặc File → Save)
2. Chọn nơi lưu: Desktop
3. Tên file: "BaiTap1"
4. Định dạng: ODF Text Document (.odt) → Save
5. Kiểm tra: File đã lưu trên Desktop
```

**Thao tác 3: Export sang MS Word**
```
1. File → Save As
2. File type: Microsoft Word 97/2000/XP (.doc)
3. Tên file: "BaiTap1_doc"
4. Save → Hiện thông báo → OK
5. Mở file .doc bằng MS Word → Kiểm tra định dạng
```

### Bài tập 3: Setup Mặc Định

**Bước 1: Đặt Writer là chương trình mặc định**
```
1. Tools → Options
2. OpenOffice → General
3. Default Application: Always use OpenOffice
4. OK
```

**Bước 2: Đặt định dạng lưu mặc định**
```
1. Tools → Options
2. Load/Save → General
3. Document: Default file format: ODF Text Document (.odt)
4. Tích: "Keep OpenOffice format" ✅
5. Tích: "Keep Microsoft Office format" ✅
6. OK
```

**Bước 3: Đặt ngôn ngữ**
```
1. Tools → Options
2. Language Settings → Languages
3. Default Languages: English (US) hoặc Tiếng Việt
4. OK
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Bảng Shortcut Writer

| Shortcut | Hành động | Mô tả |
|---|---|---|
| `Ctrl+N` | New | Tạo document mới |
| `Ctrl+O` | Open | Mở document |
| `Ctrl+S` | Save | Lưu document |
| `Ctrl+Shift+S` | Save As | Lưu với tên mới |
| `Ctrl+P` | Print | In document |
| `Ctrl+Z` | Undo | Hoàn tác |
| `Ctrl+Y` | Redo | Làm lại |
| `Ctrl+B` | Bold | In đậm |
| `Ctrl+I` | Italic | In nghiêng |
| `Ctrl+U` | Underline | Gạch chân |
| `Ctrl+K` | Strikethrough | Gạch ngang |
| `Ctrl+L` | Align Left | Căn trái |
| `Ctrl+E` | Align Center | Căn giữa |
| `Ctrl+R` | Align Right | Căn phải |
| `Ctrl+J` | Justify | Căn đều hai bên |
| `Ctrl+H` | Find & Replace | Tìm và thay thế |
| `Ctrl+F` | Find | Tìm kiếm |

### Quy Tắc Lưu File

```
┌─────────────────────────────────────────────────────────────┐
│                  QUY TẮC LƯU FILE                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  📁 ĐỊNH DẠNG GỐC (.odt/.ods/.odp)                         │
│     → Luôn lưu định dạng này trước                          │
│     → Đảm bảo đầy đủ tính năng                              │
│     → Tương thích tốt nhất với OpenOffice                   │
│                                                             │
│  📁 ĐỊNH DẠNG CHUYỂN (.docx/.xlsx/.pptx)                    │
│     → Export khi gửi cho người dùng MS Office               │
│     → Một số tính năng nâng cao có thể mất                  │
│     → Luôn kiểm tra lại sau khi export                      │
│                                                             │
│  📁 PDF (.pdf)                                               │
│     → Export khi muốn chia sẻ (không sửa được)              │
│     → File → Export as PDF                                   │
│                                                             │
│  💡 MẸO:                                                     │
│     → Ctrl+S = Lưu định dạng gốc                            │
│     → File → Save As = Lưu định dạng khác                   │
│     → File → Export as PDF = Xuất PDF                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Anti-patterns

```
❌ KHÔNG nên:
  → Tải OpenOffice từ trang không phải apache.org
  → Bỏ qua JRE khi cần dùng Base
  → Lưu file .doc thay vì .odt
  → Không kiểm tra lại file export
  → Dùng phiên bản quá cũ (nên cập nhật)

✅ NÊN:
  → Luôn tải từ apache.org
  → Cài JRE nếu dùng Base
  → Lưu .odt làm định dạng gốc
  → Kiểm tra file export trước khi gửi
  → Cập nhật phiên bản mới nhất
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn vừa tải OpenOffice về nhưng không biết cài đặt? Hoặc cài xong nhưng giao diện lạ hoắc? Hôm nay mình sẽ hướng dẫn bạn cài đặt OpenOffice từ A-Z và khám phá giao diện chi tiết nhất."

### Concept (2 phút)
- Kiểm tra hệ thống (32-bit vs 64-bit)
- Tải từ apache.org — an toàn, hợp pháp
- Quy trình cài đặt: Welcome → Customer → Location → Install
- Java Runtime: Cần cho Base và tính năng nâng cao
- Language Pack: Thêm tiếng Việt hoặc ngôn ngữ khác
- Setup mặc định: Định dạng lưu, ngôn ngữ, chương trình mặc định

### Live Demo (4 phút)
1. Mở apache.org → Download → Chọn Windows English
2. Chạy file cài → Hướng dẫn từng bước
3. Khởi động OpenOffice → Hiện Start Center
4. Mở Writer → Gõ văn bản → Đổi font/size
5. Lưu file .odt → Export .docx → So sánh
6. Tools → Options → Load/Save → Đặt định dạng mặc định
7. Tools → Options → Language → Đặt ngôn ngữ

### Pro-Tip (30 giây)
"Mẹo: Nếu bạn thường phải làm việc với người dùng MS Office, hãy设置 OpenOffice mặc định lưu cả .odt VÀ .docx cùng lúc. Vào Tools → Options → Load/Save → General → Tích chọn cả hai ô 'Keep OpenOffice format' và 'Keep Microsoft Office format'. Khi đó, mỗi lần Ctrl+S, file sẽ được lưu cả hai định dạng!"

### Outro (30 giây)
"Vậy là bạn đã cài đặt xong OpenOffice và hiểu giao diện cơ bản. Bài tiếp theo, mình sẽ hướng dẫn bạn soạn thảo văn bản nâng cao với Writer — từ định dạng paragraph đến tạo table. Like & Subscribe để không bỏ lỡ!"

---
*Bài 2: Cài Đặt & Giao Diện OpenOffice — Giáo Trình OpenOffice Toàn Diện*
