# Bài 1.1: Giao diện Writer, Thiết lập Phông chữ Mặc định & Quy tắc Gõ tiếng Việt chuẩn

---

## PHẦN A: STORYTELLING

### "Thư ký mất 3 ngày vì font chữ lộn xộn"

Chị Mai — thư ký Phòng Tổ chức Hành chính tại Sở Giáo dục — nhận nhiệm vụ soạn công văn gửi 64 phòng giáo dục huyện thị. Chị gõ xong 12 trang, formatting đẹp lắm trên màn hình. Nhưng khi in ra, phần lớn văn bản hiển thị font **VnTime** cũ kỹ, một số đoạn nhảy sang **Times New Roman**, phần footer thì lỗi dấu tiếng Việt hoàn toàn.

Nguyên nhân: Chị gõ trên máy cá nhân dùng OpenOffice có cài font **VniTimes** và **VnTime**. Nhưng file gửi cho đồng nghiệp — người dùng máy công sở chỉ có font **Times New Roman** và **Arial** — mở lên bị "méo" toàn bộ.

Bài học rút ra: **Luôn dùng font chuẩn Unicode** (Times New Roman, Arial, Calibri) thay vì font VNI cũ. Và phải **thiết lập font mặc định** trong OpenOffice để mỗi lần mở Writer ra, font đã sẵn sàng đúng chuẩn.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Font chữ bị lỗi khi gửi file cho người khác; dấu tiếng Việt hiển thị sai |
| **Prerequisites** | Máy tính đã cài OpenOffice 4.x |
| **Outcomes** | Biết thiết lập font mặc định, biết quy tắc font chuẩn Unicode, thao tác gõ tiếng Việt chính xác |

### Tại sao phải dùng font Unicode?

```
┌─────────────────────────────────────────────────────────────┐
│           SO SÁNH FONT VNI CŨ vs UNICODE MỚI               │
├─────────────────────────────────────────────────────────────┤
│  Font VNI (cũ):                                            │
│  → Dùng bảng mã VNI (không chuẩn quốc tế)                │
│  → Phải cài font trên MỌI máy mới mở được đúng           │
│  → Word/Writer phiên bản mới hay lỗi font VNI            │
│  → KHÔNG nên dùng cho văn bản hành chính 2026+            │
│                                                             │
│  Font Unicode (chuẩn):                                      │
│  → Dùng bảng mã Unicode UTF-8/UTF-16                      │
│  → Tương thích toàn cầu, mọi máy tính đều có             │
│  → Times New Roman, Arial, Calibri, Segoe UI              │
│  → NÊN dùng làm chuẩn cho mọi văn bản                    │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Đặt font mặc định | Tools → Options → OpenOffice Writer → Basic Fonts (Default) | — |
| Đặt cỡ chữ mặc định | Tools → Options → OpenOffice Writer → Basic Fonts | — |
| Mở Font Name box | Click vào ô Font trên Formatting Bar | `Ctrl+D` rồi click |
| Phóng to/thu nhỏ text | View → Zoom | `Ctrl+Mouse Wheel` |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Kịch bản thực tế

Bạn nhận file `.odt` từ đồng nghiệp — văn bản hành chính chuẩn. Nhiệm vụ: Thiết lập OpenOffice Writer để mọi document mới đều dùng font chuẩn Unicode.

### Các bước thao tác

**Bước 1: Thiết lập font mặc định cho Writer**

```
1. Mở OpenOffice Writer
2. Vào menu: Tools → Options
3. Cây bên trái: OpenOffice Writer → Basic Fonts (Default)
4. Trong bảng bên phải:
   - Default:  Times New Roman    Size: 12
   - Heading:  Times New Roman    Size: 14
   - List:     Times New Roman    Size: 12
   - Caption:  Times New Roman    Size: 10
   - Index:    Times New Roman    Size: 10
5. Nhấn OK
```

**Bước 2: Thiết lập encoding cho tiếng Việt**

```
1. Tools → Options → Language Settings → Languages
2. Default Languages for Documents → Western: English (USA) hoặc Vietnamese
3. Nhấn OK
```

**Bước 3: Tạo 1 document mẫu mới — kiểm tra font**

```
1. File → New → Text Document
2. Gõ dòng: "Trường Đại học Bách Khoa Hà Nội — Đào tạo nguồn nhân lực chất lượng cao"
3. Kiểm tra: Font hiện tại có phải Times New Roman không?
4. Kiểm tra: Dấu tiếng Việt hiển thị đúng không? (Đ, ộ, ư, ệ)
5. Lưu file: Ctrl+S → Tên: "Mau_VanBan_Chuan.odt"
```

**Bước 4: Mẹo khắc phục — Font bị lỗi khi mở file cũ**

```
Nếu mở file cũ mà font bị lỗi:
1. Ctrl+A → Chọn toàn bộ
2. Click ô Font → Gõ: Times New Roman → Enter
3. Kiểm tra lại dấu tiếng Việt
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│              FONT QUY CHUẨN CHO VĂN BẢN HÀNH CHÍNH         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  HEADER:    Arial Bold, 16pt, ĐEN                          │
│  ────────────────────────────────────────────────────────   │
│  TIÊU ĐỀ:  Times New Roman Bold, 14pt, ĐEN                │
│  ────────────────────────────────────────────────────────   │
│  NỘI DUNG: Times New Roman Regular, 12pt, ĐEN             │
│  ────────────────────────────────────────────────────────   │
│  CHÚ THÍCH: Times New Roman Italic, 10pt, XÁM ĐẬM        │
│  ────────────────────────────────────────────────────────   │
│  FOOTER:   Arial, 9pt, XÁM                                 │
│                                                             │
│  ⚠️ KHÔNG DÙNG: VNI, VnTime, VnArial, ABC                 │
│  ✅ NÊN DÙNG: Times New Roman, Arial, Calibri, Segoe UI   │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** Khi mở file cũ bị lỗi font, **KHÔNG** gõ lại từng chữ. Hãy **Ctrl+A → Chọn font chuẩn → Xong!** Toàn bộ document sẽ được repair ngay lập tức.

### 📋 CheatSheet Phím tắt Bài 1.1

| Phím tắt | Hành động |
|---|---|
| `Ctrl+N` | Tạo document mới |
| `Ctrl+S` | Lưu document |
| `Ctrl+A` | Chọn toàn bộ nội dung |
| `Ctrl+D` | Mở Font Name box |
| `Ctrl+B` | In đậm (Bold) |
| `Ctrl+I` | In nghiêng (Italic) |
| `Ctrl+U` | Gạch chân (Underline) |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### 🎬 Set-up

```
Màn hình: OpenOffice Writer vừa mở,空白 document
Góc máy: Screencast toàn màn hình
Trạng thái: Toolbar đầy đủ, font mặc định Arial 12pt
```

### ⏱️ Hook (30s)

> "Bạn gửi file văn bản cho đồng nghiệp, mở ra bị lỗi font? Dấu tiếng Việt biến mất? Hôm nay mình sẽ hướng dẫn bạn **thiết lập font mặc định chuẩn Unicode** trong OpenOffice Writer — để mỗi lần mở Writer ra, font đã đúng chuẩn, không bao giờ lỗi."

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác trên màn hình | Lời thoại (Voiceover) |
|---|---|---|
| 0:30 | Tools → Options | "Trước tiên, vào Tools → Options để thiết lập font mặc định" |
| 0:45 | OpenOffice Writer → Basic Fonts | "Chọn OpenOffice Writer → Basic Fonts — đây là nơi đặt font mặc định" |
| 1:00 | Đặt Default = Times New Roman 12pt | "Đặt Default font là Times New Roman, size 12 — chuẩn văn bản hành chính Việt Nam" |
| 1:20 | OK → Ctrl+N → Kiểm tra font mới | "Nhấn OK, tạo document mới — kiểm tra font đã đúng chưa" |
| 1:40 | Gõ tiếng Việt test | "Gõ thử tiếng Việt — kiểm tra dấu: Đ, ộ, ư, ệ hiển thị đúng" |

### 💡 Pro-Tip

> **Lưu ý OpenOffice khác MS Word:** Trong Word, bạn thiết lập font mặc định ở `Home → Font → Set As Default`. Trong OpenOffice, phải vào `Tools → Options → Writer → Basic Fonts`. Nhiều người mở Options rồi tìm hoài không thấy — vì nó nằm trong cây **OpenOffice Writer** chứ không phải **General**.

### 👋 Outro

> "Vậy là bạn đã thiết lập font mặc định chuẩn Unicode. Bài tiếp theo, mình sẽ hướng dẫn **định dạng cấp độ paragraph** — spacing, indent, line spacing. Like & Subscribe để không bỏ lỡ!"

---
*Bài 1.1: Giao diện Writer & Font chuẩn — ROADMAP OpenOffice*
