# Bài 4.2: OLE Objects — Chèn bảng tính Calc trực tiếp vào Writer/Impress

---

## PHẦN A: STORYTELLING

### "Báo cáo Writer có bảng tính Calc — cập nhật số liệu phải mở 2 file!"

Em Phong — nhân viên finance — tạo báo cáo trên Writer, chèn bảng tính từ Calc. Khi số liệu Calc thay đổi, bảng trong Writer KHÔNG tự cập nhật! Phong phải copy-paste lại thủ công mỗi tháng.

Giải pháp: **OLE Object (Embed)** — chèn Calc trực tiếp vào Writer, số liệu tự động cập nhật!

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | Bảng Writer không tự cập nhật khi Calc thay đổi |
| **Prerequisites** | Bài 1.1-4.1 |
| **Outcomes** | Chèn OLE Object, Edit embedded Calc, Link vs Embed |

### OLE Object

```
OLE (Object Linking and Embedding):
→ Chèn đối tượng từ ứng dụng này vào ứng dụng khác
→ Calc trong Writer: Double-click → Edit Calc ngay trong Writer
→ Impress trong Writer: Chèn chart từ Calc

LINK vs EMBED:
→ Link: File gốc thay đổi → embedded tự cập nhật
→ Embed: Copy dữ liệu vào file mới → không link file gốc
```

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

**Bước 1: Chèn Calc Object vào Writer**

```
1. Writer → Insert → Object → OLE Object
2. Chọn "Create from file"
3. Browse → Chọn file Calc (.ods)
4. ☑ "Link" (nếu muốn auto-update)
5. OK
```

**Bước 2: Chỉnh sửa embedded Calc**

```
1. Double-click vào bảng trong Writer
2. Hiện Calc toolbar trong Writer
3. Sửa số liệu → Enter
4. Click ra ngoài Writer → Cập nhật!
```

**Bước 3: Chèn Calc Chart vào Writer**

```
1. Mở Calc → Chọn data → Insert → Chart
2. Copy chart (Ctrl+C)
3. Writer → Paste (Ctrl+V)
4. Chart giữ link với Calc data
```

**Bước 4: Chèn vào Impress**

```
1. Impress → Insert → Object → OLE Object
2. Chọn file Calc
3. OK → Bảng tính hiện trong slide
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

```
┌─────────────────────────────────────────────────────────────┐
│         OLE OBJECTS CHEAT SHEET                              │
├─────────────────────────────────────────────────────────────┤
│  INSERT:         Insert → Object → OLE Object              │
│  EDIT:           Double-click embedded object              │
│  LINK:           ☑ Link trong dialog                       │
│  EMBED:          Không tick Link                           │
│                                                             │
│  LINK vs EMBED:                                             │
│  → Link: Auto-update khi file gốc thay đổi               │
│  → Embed: Copy dữ liệu, không link file gốc              │
│                                                             │
│  ✅ Dùng Link khi muốn auto-update                        │
│  ✅ Dùng Embed khi muốn independent file                  │
└─────────────────────────────────────────────────────────────┘
```

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "Bảng Writer không tự cập nhật khi Calc thay đổi? Hôm nay mình sẽ hướng dẫn **OLE Objects** — chèn Calc vào Writer, tự động cập nhật!"

### 💻 Thân bài

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Insert → OLE Object → Calc | "Chèn Calc vào Writer" |
| 0:50 | Double-click → Edit | "Sửa số liệu ngay trong Writer" |
| 1:10 | ☑ Link | "Auto-update" |
| 1:30 | Copy chart từ Calc | "Chèn chart" |
| 1:50 | Impress → OLE Object | "Chèn vào Impress" |

### 👋 Outro

> "Bài tiếp theo — bài cuối cùng — mình sẽ hướng dẫn **Bảo vệ tệp, Protect Cells, và Macro**. Like & Subscribe!"

---
*Bài 4.2: OLE Objects — ROADMAP OpenOffice*
