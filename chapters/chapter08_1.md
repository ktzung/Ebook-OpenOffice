# BÀI 27: Macro (OpenOffice BASIC)

---

## 1. STORYTELLING: "Tự Động Hóa 100 Thao Tốc Trong 1 Click"

Em Nam — nhân viên accounting tại công ty xuất nhập khẩu — kể: "Mỗi tháng, em phải: (1) Mở 12 file Calc, (2) Tổng hợp dữ liệu, (3) Tạo báo cáo tổng hợp, (4) Tạo biểu đồ, (5) Export PDF, (6) Gửi email. Mỗi thao tác 5 phút, tổng 30 phút/ngày. 12 tháng = 360 phút = 6 tiếng/tháng!"

Nam hỏi: "Có cách nào tự động hóa không?" Mình nói: "Có! Dùng **Macro OpenOffice BASIC**. Bạn viết 1 chương trình tự động: mở file → xử lý → export → gửi email. Mỗi tháng chỉ cần 1 click!"

Bài này sẽ hướng dẫn bạn cách dùng **Macro** để tự động hóa mọi thao tác trong OpenOffice.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Macro (OpenOffice BASIC) |
| Đối tượng | Nhân viên văn phòng, IT, Developer |
| Độ khó | ⭐⭐⭐⭐⭐ (Chuyên gia) |
| Thời gian học | 90 phút |
| Tiên quyết | Bài 14 (Macro trong Calc) |
| From khóa | OpenOffice BASIC, StarDesktop, ThisComponent, UNO API, Dialog, Menu |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **OpenOffice BASIC** = Ngôn ngữ lập trình của OpenOffice
2. **StarDesktop** = Đối tượng quản lý ứng dụng
3. **ThisComponent** = Document hiện tại
4. **UNO API** = API để truy cập mọi tính năng OpenOffice
5. **Macro Storage** = Lưu macro trong document hoặc My Macros

### ASCII Art: OpenOffice BASIC Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              OPENOFFICE BASIC ARCHITECTURE                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  LAYERS:                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. MACRO STORAGE                                       │   │
│  │  → My Macros (global, dùng cho mọi file)              │   │
│  │  → Document Macros (riêng cho file hiện tại)          │   │
│  │  → Application Macros (của OpenOffice)                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  2. UNO API OBJECTS                                     │   │
│  │  → StarDesktop: Quản lý ứng dụng                      │   │
│  │  → ThisComponent: Document hiện tại                    │   │
│  │  → Sheets/Tables/Cursors: Data access                 │   │
│  │  → Frames/Views: Giao diện                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  3. BASIC LANGUAGE                                      │   │
│  │  → Variables, Loops, Conditions, Functions            │   │
│  │  → String manipulation, File I/O                      │   │
│  │  → Error handling (On Error)                          │   │
│  │  → Dialog creation                                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EXAMPLE:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Sub AutoProcess()                                     │   │
│  │    Dim oDoc As Object                                  │   │
│  │    oDoc = ThisComponent                                │   │
│  │                                                         │   │
│  │    ' Access spreadsheet                               │   │
│  │    Dim oSheet As Object                                │   │
│  │    oSheet = oDoc.Sheets.getByIndex(0)                  │   │
│  │                                                         │   │
│  │    ' Read cell value                                  │   │
│  │    Dim value As Double                                 │   │
│  │    value = oSheet.getCellByPosition(0,0).getValue()    │   │
│  │                                                         │   │
│  │    ' Write to another cell                            │   │
│  │    oSheet.getCellByPosition(1,0).setValue(value * 2)   │   │
│  │  End Sub                                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Tạo Macro Cơ Bản

```
1. Tools → Macros → Organize Macros → OpenOffice BASIC
2. Chọn "My Macros" → Insert → Module
3. Gõ code:

Sub HelloWorld()
    MsgBox "Xin chào từ OpenOffice BASIC!"
End Sub

4. Run → Hiện MessageBox!
```

### Bài tập 2: Macro Tương Tác Với Document

```
Sub ReadWriteCell()
    Dim oDoc As Object
    Dim oSheet As Object
    
    oDoc = ThisComponent
    oSheet = oDoc.Sheets.getByIndex(0)
    
    ' Đọc giá trị từ A1
    Dim oldValue As String
    oldValue = oSheet.getCellByPosition(0, 0).getString()
    
    ' Ghi giá trị mới vào B1
    oSheet.getCellByPosition(1, 0).setString("Đã xử lý: " & oldValue)
    
    MsgBox "Hoàn thành!"
End Sub
```

### Bài tập 3: Macro Với Loop

```
Sub FillNumbers()
    Dim oDoc As Object
    Dim oSheet As Object
    
    oDoc = ThisComponent
    oSheet = oDoc.Sheets.getByIndex(0)
    
    Dim i As Integer
    For i = 1 To 100
        oSheet.getCellByPosition(0, i-1).setValue(i)
        oSheet.getCellByPosition(1, i-1).setValue(i * 2)
        oSheet.getCellByPosition(2, i-1).Formula = "=A" & i & "+B" & i
    Next i
    
    MsgBox "Đã điền 100 dòng!"
End Sub
```

### Bài tập 4: Macro Mở File & Xử Lý

```
Sub ProcessMultipleFiles()
    Dim oDoc As Object
    Dim oSheet As Object
    Dim oFile As String
    
    ' Mở file
    oFile = "C:\Data\Report.xlsx"
    oDoc = StarDesktop.loadComponentFromURL( _
        ConvertToURL(oFile), "_blank", 0, Array())
    
    ' Xử lý
    oSheet = oDoc.Sheets.getByIndex(0)
    oSheet.getCellByPosition(0, 0).setValue(999)
    
    ' Lưu file
    oDoc.store()
    
    MsgBox "Đã xử lý file: " & oFile
End Sub
```

### Bài tập 5: Macro Với Dialog

```
Sub ShowInputDialog()
    Dim oDoc As Object
    Dim oSheet As Object
    
    ' Tạo dialog
    Dim oDialog As Object
    Dim oDialogModel As Object
    
    oDialogModel = CreateUnoService("com.sun.star.awt.UnoControlDialogModel")
    oDialogModel.Title = "Nhập dữ liệu"
    
    ' Thêm text field
    Dim oTextField As Object
    oTextField = oDialogModel.createInstance("com.sun.star.awt.UnoControlEditModel")
    oTextField.Name = "txtInput"
    oTextField.Text = ""
    oDialogModel.insertByName("txtInput", oTextField)
    
    ' Hiển thị dialog
    oDialog = CreateUnoService("com.sun.star.awt.UnoControlDialog")
    oDialog.setModel(oDialogModel)
    
    If oDialog.execute() = 1 Then
        MsgBox "Bạn nhập: " & oTextField.Text
    End If
    
    oDialog.dispose()
End Sub
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### OpenOffice BASIC Objects

```
┌─────────────────────────────────────────────────────────────┐
│              OPENOFFICE BASIC KEY OBJECTS                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  StarDesktop:                                               │
│  → .loadComponentFromURL()  Mở file                       │
│  → .getCurrentComponent()   Document hiện tại              │
│  → .terminate()             Đóng OpenOffice                │
│                                                             │
│  ThisComponent:                                             │
│  → .Sheets          Collection sheets (Calc)              │
│  → .Text            Text content (Writer)                 │
│  → .Tables          Tables (Base)                         │
│  → .store()         Lưu file                              │
│  → .close()         Đóng document                         │
│                                                             │
│  Sheet/Cell Operations:                                     │
│  → .getByIndex(i)           Lấy sheet theo index          │
│  → .getCellByPosition(c,r)  Lấy cell theo toạ độ        │
│  → .getValue()              Lấy giá trị số                │
│  → .getString()             Lấy giá trị text              │
│  → .setValue(x)             Đặt giá trị số                │
│  → .setString(x)            Đặt giá trị text              │
│  → .Formula = "=..."        Đặt công thức                 │
│                                                             │
│  File Operations:                                           │
│  → ConvertToURL("C:\path")  Chuyển path sang URL          │
│  → Dir("C:\path")           Liệt kê files                 │
│  → Kill("C:\path\file")     Xóa file                      │
│  → FileCopy(src, dst)       Copy file                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Backup file trước khi chạy macro
  → Thêm error handling (On Error Resume Next)
  → Test macro với dữ liệu nhỏ trước
  → Đặt tên có ý nghĩa cho Sub/Function
  → Dùng MsgBox để debug

❌ KHÔNG nên:
  → Chạy macro không rõ nguồn gốc
  → Hardcode đường dẫn file (dùng relative path)
  → Không backup trước khi chạy
  → Bỏ qua error handling
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Mỗi tháng bạn lặp lại 100 thao tác: mở file, xử lý, export, gửi email. 30 phút/ngày, 6 tiếng/tháng! Đủ rồi! Hôm nay mình sẽ hướng dẫn Macro OpenOffice BASIC — tự động hóa mọi thứ trong 1 click!"

### Concept (3 phút)
- OpenOffice BASIC: Ngôn ngữ lập trình
- StarDesktop, ThisComponent: UNO API objects
- Read/Write cells: getValue, setValue, getString
- Loops, Conditions, Functions
- File I/O: Mở, xử lý, lưu file
- Dialog: Tạo giao diện người dùng

### Live Demo (5 phút)
1. HelloWorld MsgBox
2. ReadWriteCell: Đọc A1, ghi B1
3. FillNumbers: Loop 100 dòng
4. ProcessMultipleFiles: Mở file, xử lý, lưu
5. ShowInputDialog: Tạo dialog

### Pro-Tip (30 giây)
"Mẹo: Để học OpenOffice BASIC nhanh, hãy dùng Record Macro → Xem code → Hiểu cách nó hoạt động. Đây là cách tốt nhất để học UNO API mà không cần đọc tài liệu!"

### Outro (30 giây)
"Bài tiếp theo, mình sẽ hướng dẫn Template & Extension Manager — cách tạo và quản lý template cũng như cài đặt extension. Like & Subscribe!"

---
*Bài 27: Macro (OpenOffice BASIC) — Giáo Trình OpenOffice Toàn Diện*
