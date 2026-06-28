# BÀI 1: OpenOffice Là Gì? Tại Sao Chọn OpenOffice?

---

## 1. STORYTELLING: "Mất 3 Triệu Vì Mua Office Giả"

Hôm qua, em Lan — sinh viên năm 2 Đại học Kinh tế Quốc dân — kể cho mình nghe một câu chuyện "đau lòng": Lan vừa mua laptop mới, cần cài Microsoft Office. Trên mạng quảng cáo "Office 365 giá rẻ chỉ 199K/năm". Lan hào hứng mua. Kết quả? License key không hoạt động sau 1 tháng. Hỏi thì người bán bảo "key share, dùng được bao lâu tùy duyên". Lan tức giận, muốn báo cáo nhưng không biết kêu ai.

Rồi Lan thử dùng LibreOffice — phần mềm miễn phí. "Ban đầu tưởng miễn phí thì phải dở, ai ngờ Writer viết văn bản mượt lắm, Calc tính toán cũng ổn. Dùng 1 tháng rồi, không tốn đồng nào!"

Mình nói: "Ngoài LibreOffice còn có Apache OpenOffice — cũng miễn phí, cũng mạnh, nhưng giao diện khác một chút." Lan ngạc nhiên: "Gratis mà có nhiều sự lựa chọn vậy?"

Câu chuyện của Lan rất phổ biến. Nhiều người nghĩ "Office = Microsoft" và sẵn sàng bỏ tiền mua license (hoặc... dùng "bản crack"). Nhưng thực tế, **có những lựa chọn miễn phí, hợp pháp, và đủ mạnh** cho 90% nhu cầu văn phòng. Apache OpenOffice là một trong số đó.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Apache OpenOffice — Giới thiệu tổng quan |
| Đối tượng | Tất cả người dùng máy tính |
| Độ khó | ⭐ (Mới bắt đầu) |
| Thời gian học | 30 phút |
| Tiên quyết | Không có |
| Từ khóa | OpenOffice, Apache, FOSS, Writer, Calc, Impress, Draw, Base, Math |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Apache OpenOffice** là bộ ứng dụng văn phòng mã nguồn mở MIỄN PHÍ
2. Gồm 6 ứng dụng chính: **Writer, Calc, Impress, Draw, Base, Math**
3. Định dạng gốc: **ODF (OpenDocument Format)** — tiêu chuẩn quốc tế ISO
4. Hỗ trợ đọc/ghi file MS Office (.docx, .xlsx, .pptx)
5. Hoạt động trên **Windows, macOS, Linux**

### ASCII Art: OpenOffice Ecosystem

```
┌─────────────────────────────────────────────────────────────────┐
│                  APACHE OPENOFFICE 4.x                          │
│                  "Free Office Suite — Free as in Freedom"       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ WRITER   │  │  CALC    │  │ IMPRESS  │  │  DRAW    │       │
│  │ 📝       │  │ 📊       │  │ 📽️       │  │ 🎨       │       │
│  │ Soạn     │  │ Bảng     │  │ Trình    │  │ Vẽ &     │       │
│  │ thảo     │  │ tính     │  │ chiếu    │  │ Thiết kế │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
│                                                                 │
│  ┌──────────┐  ┌──────────┐                                    │
│  │  BASE    │  │   MATH   │                                    │
│  │ 🗄️       │  │ 🧮       │                                    │
│  │ Cơ sở    │  │ Công     │                                    │
│  │ dữ liệu │  │ thức     │                                    │
│  └──────────┘  └──────────┘                                    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  NỀN TẢNG                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  OpenOffice BASIC (Macro)  │  OpenDocument Format (ODF)│   │
│  │  Java UNO API              │  Cross-platform            │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### OpenOffice vs Microsoft Office vs LibreOffice

```
┌─────────────────┬──────────────────┬──────────────────┬──────────────────┐
│                 │ Microsoft Office │ Apache OpenOffice│ LibreOffice      │
├─────────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Giá             │ 249K-450K/năm    │ MIỄN PHÍ         │ MIỄN PHÍ         │
│ Mã nguồn        │ Đóng             │ Mở               │ Mở               │
│ Writer          │ Word             │ Writer           │ Writer           │
│ Calc            │ Excel            │ Calc             │ Calc             │
│ Impress         │ PowerPoint       │ Impress          │ Impress          │
│ Draw            │ Visio (riêng)    │ Draw             │ Draw             │
│ Base            │ Access           │ Base             │ Base             │
│ Math            │ Equation Editor  │ Math             │ Math             │
│ Định dạng gốc   │ .docx/.xlsx      │ .odt/.ods        │ .odt/.ods        │
│ Đọc file MS     │ ✅ Tốt nhất      │ ✅ Tốt           │ ✅ Tốt nhất      │
│ Macro           │ VBA              │ BASIC            │ BASIC            │
│ Cập nhật        │ Thường xuyên     │ Ít (năm/năm)     │ Thường xuyên     │
│ Cộng đồng       │ Microsoft        │ Apache Foundation│ The Document     │
│                 │                  │                  │ Foundation       │
└─────────────────┴──────────────────┴──────────────────┴──────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tải và cài đặt OpenOffice

**Bước 1: Truy cập trang tải**
- Mở trình duyệt → vào `https://openoffice.apache.org`
- Nhấn nút **"Download OpenOffice"**
- Chọn phiên bản phù hợp (Windows/macOS/Linux)

**Bước 2: Cài đặt**
- Chạy file `.exe` vừa tải
- Chọn ngôn ngữ: **English** (khuyến nghị) hoặc **Tiếng Việt**
- Chọn Typical Installation
- Nhấn **Install** và chờ hoàn tất

**Bước 3: Khởi động lần đầu**
- Mở OpenOffice từ Desktop hoặc Start Menu
- Lần đầu sẽ hỏi "What do you want to do?"
- Chọn **Text Document** để mở Writer

### Bài tập 2: Khám phá giao diện

Mở Writer và quan sát:

```
┌─────────────────────────────────────────────────────────────┐
│ File  Edit  View  Insert  Format  Tools  Table  Window Help│ ← Menu Bar
├─────────────────────────────────────────────────────────────┤
│ 📁  🖨️  📋  ✂️  📎  ...                                   │ ← Toolbar
├─────────────────────────────────────────────────────────────┤
│ Style: [Normal ▼]  Font: [Arial ▼]  Size: [12 ▼]  B I U │ ← Formatting Bar
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    TRANG VĂN BẢN                            │ ← Document Area
│                    (giống tờ giấy A4)                       │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│ Pg 1/1    Words: 0    Language: English (US)               │ ← Status Bar
└─────────────────────────────────────────────────────────────┘
```

**Thử thao tác:**
1. Gõ dòng chữ: "Xin chào, đây là bài học đầu tiên!"
2. Chọn chữ → Thay đổi font sang **Times New Roman**
3. Thay đổi cỡ chữ từ 12 sang **16**
4. Nhấn **Ctrl+B** để in đậm
5. Nhấn **Ctrl+S** để lưu file → Chọn định dạng `.odt`

---

## 4. INFOGRAPHIC + CHEATSHEET

### Tại Sao Chọn OpenOffice?

```
┌─────────────────────────────────────────────────────────────┐
│           5 LÝ DO CHỌN OPENOFFICE                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  💰 MIỄN PHÍ        → Không license, không crack, không   │
│                        lo bản quyền                        │
│                                                             │
│  🔓 MÃ NGUỒN MỞ     → Minh bạch, an toàn, không thu thập  │
│                        dữ liệu người dùng                  │
│                                                             │
│  🌍 ĐA NỀN TẢNG      → Windows, macOS, Linux đều chạy     │
│                                                             │
│  📄 ĐỊNH DẠNG ODF   → Tiêu chuẩn quốc tế ISO 26300,      │
│                        mở được mọi phần mềm                │
│                                                             │
│  🔄 TƯƠNG THÍCH     → Đọc/ghi file .docx, .xlsx, .pptx   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Keyboard Shortcuts Cơ Bản (Tất Cả Ứng Dụng)

| Shortcut | Hành động |
|---|---|
| `Ctrl+N` | Tạo file mới |
| `Ctrl+O` | Mở file |
| `Ctrl+S` | Lưu file |
| `Ctrl+P` | In |
| `Ctrl+Z` | Hoàn tác (Undo) |
| `Ctrl+Y` | Làm lại (Redo) |
| `Ctrl+C` | Copy |
| `Ctrl+V` | Paste |
| `Ctrl+X` | Cắt |
| `Ctrl+A` | Chọn tất cả |
| `Ctrl+F` | Tìm kiếm |
| `Ctrl+H` | Tìm & Thay thế |
| `F1` | Trợ giúp |

### Anti-patterns Cần Tránh

```
❌ KHÔNG nên:
  → Dùng file .doc khi có thể dùng .odt
  → Bỏ qua việc backup định kỳ
  → Dùng bản "crack" — vi phạm bản quyền + virus
  → Không cập nhật phiên bản mới

✅ NÊN:
  → Lưu file .odt làm định dạng gốc
  → Export .docx khi gửi người dùng MS Office
  → Tự động backup (Tools → Options → Load/Save)
  → Cập nhật khi có phiên bản mới
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn đã bao giờ phải trả 450 ngàn đồng mỗi năm để dùng Microsoft Office? Hay tệ hơn — tải bản crack rồi lo virus ăn mất dữ liệu? Hôm nay, mình sẽ giới thiệu cho bạn Apache OpenOffice — phần mềm MIỄN PHÍ, hợp pháp, và mạnh không kém gì Office."

### Concept (2 phút)
- OpenOffice là gì: Bộ ứng dụng văn phòng mã nguồn mở
- Tại sao miễn phí: Apache Foundation tài trợ, cộng đồng phát triển
- 6 ứng dụng: Writer (Word), Calc (Excel), Impress (PowerPoint), Draw (Visio), Base (Access), Math (Equation)
- Định dạng ODF: Tiêu chuẩn quốc tế ISO 26300
- Tương thích MS Office: Đọc/ghi .docx, .xlsx, .pptx

### Live Demo (3 phút)
1. Mở OpenOffice → Hiện 6 ứng dụng
2. Mở Writer → Gõ văn bản → Đổi font → Lưu .odt → Export .docx
3. Mở Calc → Nhập dữ liệu → Tính SUM → Lưu .ods
4. Mở Impress → Tạo slide → Thêm text → Lưu .odp
5. So sánh file .odt mở trong MS Word → Hoạt động tốt

### Pro-Tip (30 giây)
"Mẹo: Khi gửi file cho người dùng MS Office, luôn export sang định dạng .docx/.xlsx/.pptx thay vì gửi .odt/.ods/.odp. Bạn có thể设置 OpenOffice mặc định lưu cả hai định dạng: Tools → Options → Load/Save → General → Tích chọn 'Keep OpenOffice format' AND 'Microsoft Office format'."

### Outro (30 giây)
"Vậy là bạn đã biết OpenOffice là gì và tại sao nên thử. Bài tiếp theo, mình sẽ hướng dẫn cài đặt chi tiết và khám phá giao diện. Like & Subscribe để không bỏ lỡ!"

---
*Bài 1: OpenOffice Là Gì? — Giáo Trình OpenOffice Toàn Diện*
