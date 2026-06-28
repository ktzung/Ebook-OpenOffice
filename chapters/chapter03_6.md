# BÀI 14: Macro Trong Calc

---

## 1. STORYTELLING: "Lặp Đi Lặp Lại 1000 Lần, Macro Chỉ Cần 1 Click"

Em Văn — nhân viên data entry tại công ty bất động sản — kể: "Mỗi ngày, em nhận file CSV từ hệ thống. Em phải: (1) Mở file, (2) Xóa 3 dòng đầu, (3) Chuyển cột A sang format日期, (4) Tính cột F = D × E, (5) Lưu file .ods. Mỗi thao tác mất 2 phút, tổng 10 phút/ngày. Với 50 file/ngày = 500 phút = 8 tiếng!"

Vân hỏi mình: "Có cách nào nhanh hơn không?" Mình nói: "Có! Dùng **Macro**. Quay lại thao tác 1 lần,保存 thành Macro, rồi chạy Macro cho 50 file — chỉ 5 phút!"

Vân đã khám phá ra **Macro** — "vũ khí bí mật" để tự động hóa các thao tác lặp đi lặp lại trong Calc.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Macro Trong Calc |
| Đối tượng | Nhân viên văn phòng, Data Analyst |
| Độ khó | ⭐⭐⭐⭐ (Nâng cao) |
| Thời gian học | 60 phút |
| Tiên quyết | Bài 9, 10 |
| Từ khóa | Macro, OpenOffice BASIC, Record Macro, Run Macro, Edit Macro, Cell, Range, Worksheet |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Macro** = Chương trình tự động hóa thao tác
2. **Record Macro** = Quay lại thao tác → Lưu thành code
3. **OpenOffice BASIC** = Ngôn ngữ lập trình của Macro
4. **Run Macro** = Chạy macro (Tools → Macros → Run)
5. **Edit Macro** = Sửa code macro (Tools → Macros → Edit)

### ASCII Art: Macro System

```
┌─────────────────────────────────────────────────────────────────┐
│                    CALC MACRO SYSTEM                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  QUY TRÌNH TẠO MACRO:                                          │
│                                                                 │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐      │
│  │ 1. Record   │────▶│ 2. Run      │────▶│ 3. Edit     │      │
│  │    Macro    │     │    Macro    │     │    Macro    │      │
│  │ Quay thao   │     │ Chạy lại    │     │ Sửa code   │      │
│  │ tác         │     │ tự động     │     │ nâng cao    │      │
│  └─────────────┘     └─────────────┘     └─────────────┘      │
│                                                                 │
│  CODE EXAMPLE (OpenOffice BASIC):                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Sub FormatData                                        │   │
│  │    Dim oSheet As Object                                │   │
│  │    oSheet = ThisComponent.Sheets.getByIndex(0)         │   │
│  │                                                         │   │
│  │    ' Xóa 3 dòng đầu                                   │   │
│  │    oSheet.Rows.removeByIndex(0, 3)                     │   │
│  │                                                         │   │
│  │    ' Tính cột F = D × E                                │   │
│  │    Dim i As Integer                                    │   │
│  │    For i = 2 To 1000                                   │   │
│  │      oSheet.getCellByPosition(5, i-1).                 │   │
│  │        Formula = "=D" & i & "*E" & i                   │   │
│  │    Next i                                              │   │
│  │                                                         │   │
│  │    ' Lưu file                                          │   │
│  │    ThisComponent.store()                               │   │
│  │  End Sub                                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Record Macro

**Thao tác cần tự động hóa:**
```
1. Chọn ô A1
2. Format → Character → Bold
3. Format → Character → Size 14
4. Format → Alignment → Center
5. Insert → Row (thêm 1 hàng trống ở đầu)
```

**Quay Macro:**
```
1. Tools → Macros → Record Macro
2. Tên: "FormatHeader"
3. Mô tả: "Format header row with bold, size 14, center"
4. OK → Bắt đầu quay!
5. Thực hiện các thao tác trên
6. Tools → Macros → Stop Recording
7. Macro đã được lưu!
```

**Chạy Macro:**
```
1. Tools → Macros → Run Macro
2. Chọn "FormatHeader"
3. Run
4. Thao tác tự động thực hiện!
```

### Bài tập 2: Chỉnh Sửa Macro

```
1. Tools → Macros → Edit Macros
2. Chọn Module → Chọn macro "FormatHeader"
3. Xem code OpenOffice BASIC
4. Thêm code mới (Ví dụ: thêm màu nền):
   oSheet.getCellByPosition(0, 0).CellBackColor = RGB(200, 220, 255)
5. File → Save
6. Run macro → Kiểm tra kết quả
```

### Bài tập 3: Viết Macro Thủ Công

**Macro điền dữ liệu tự động:**
```
Sub FillData()
    Dim oSheet As Object
    oSheet = ThisComponent.Sheets.getByIndex(0)
    
    Dim i As Integer
    For i = 1 To 100
        ' Cột A: Số thứ tự
        oSheet.getCellByPosition(0, i-1).setValue(i)
        
        ' Cột B: Công thức A × 2
        oSheet.getCellByPosition(1, i-1).Formula = "=A" & i & "*2"
        
        ' Cột C: Ngày hiện tại
        oSheet.getCellByPosition(2, i-1).setString(Format(Now, "DD/MM/YYYY"))
    Next i
    
    MsgBox "Đã điền 100 dòng dữ liệu!"
End Sub
```

### Bài tập 4: Gán Macro Cho Nút

```
1. Insert → Control → Button
2. Kéo button trên sheet
3. Right-click → Properties
4. Name: "btnFillData"
5. Events tab → "Execute action" → Browse
6. Chọn macro "FillData"
7. OK
8. Click button → Macro chạy tự động!
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Macro Objects

```
┌─────────────────────────────────────────────────────────────┐
│              OPENOFFICE BASIC OBJECTS                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ThisComponent     → Document hiện tại                      │
│  .Sheets           → Collection tất cả sheets              │
│  .getByIndex(0)    → Sheet đầu tiên                        │
│  .getName()        → Tên sheet                              │
│                                                             │
│  oSheet.getCellByPosition(col, row)  → Lấy cell            │
│  .getValue()       → Lấy giá trị số                        │
│  .getString()      → Lấy giá trị text                      │
│  .setValue(x)      → Đặt giá trị số                        │
│  .setString(x)     → Đặt giá trị text                      │
│  .Formula = "=..." → Đặt công thức                         │
│                                                             │
│  ThisComponent.DocumentSettings  → Cài đặt document        │
│  ThisComponent.store()           → Lưu file                │
│  ThisComponent.storeToURL(url)   → Lưu với URL mới        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Record Macro trước, sửa code sau (nhanh hơn viết từ đầu)
  → Thêm MsgBox để debug
  → Đặt tên có ý nghĩa cho macro
  → Backup file trước khi chạy macro lần đầu
  → Test macro với dữ liệu nhỏ trước

❌ KHÔNG nên:
  → Chạy macro không rõ nguồn gốc (có thể virus)
  → Không backup trước khi chạy macro
  → Hardcode cell address (dùng loop thay vì)
  → Bỏ qua error handling (On Error Resume Next)
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn lặp đi lặp lại 1000 lần cùng 1 thao tác: xóa dòng, chuyển format, tính công thức. Mỗi ngày 8 tiếng chỉ vì... không biết Macro! Hôm nay mình sẽ hướng dẫn bạn Record Macro, Run Macro, và Edit Macro — tự động hóa mọi thao tác trong Calc."

### Concept (2 phút)
- Record Macro: Quay thao tác → Lưu thành code
- Run Macro: Chạy lại tự động
- Edit Macro: Sửa code OpenOffice BASIC
- Macro Objects: ThisComponent, Sheets, Cells
- Assign to Button: Gán macro cho nút bấm

### Live Demo (4 phút)
1. Record Macro: Format header row → Stop Recording
2. Run Macro → Tự động thực hiện
3. Edit Macro: Thêm code màu nền → Run lại
4. Viết Macro: FillData 100 dòng
5. Gán Macro cho Button → Click button → Chạy!

### Pro-Tip (30 giây)
"Mẹo: Record Macro là cách nhanh nhất để học OpenOffice BASIC. Quay thao tác → Edit Macro → Xem code → Hiểu cách function hoạt động. Đây là cách mình học BASIC trong 1 tuần!"

### Outro (30 giày)
"Kết thúc chương Calc! Bạn đã biết nhập liệu, công thức, biểu đồ, Pivot Table, Data Validation, và Macro. Bài tiếp theo, mình sẽ bắt đầu Impress — Trình chiếu. Like & Subscribe!"

---
*Bài 14: Macro Trong Calc — Giáo Trình OpenOffice Toàn Diện*
