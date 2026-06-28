# BÀI 13: Phân Tích Dữ Liệu Nâng Cao

---

## 1. STORYTELLING: "Sếp Hỏi: 'Lợi nhuận mục tiêu 100 Triệu, Cần Doanh Thu Bao Nhiêu?'"

Em Đạt — nhân viên finance tại công ty startup — kể: "Sếp hỏi: 'Nếu lợi nhuận mục tiêu là 100 triệu, chi phí cố định 30 triệu, biến phí 40% doanh thu, thì cần doanh thu bao nhiêu?' Em ngồi calculator: Lợi nhuận = Doanh thu - Chi phí cố định - 40% × Doanh thu → 100 = D - 30 - 0.4D → 0.6D = 130 → D = 216.67 triệu."

Em tính thủ công 15 phút. Sếp cười: "Em ơi, trong Calc có **Goal Seek** — chỉ cần nhập công thức, chỉ tiêu, và giá trị mục tiêu. Calc tự tính cho em trong 3 giây!"

Đó là sức mạnh của **Goal Seek** và **Solver** — công cụ phân tích dữ liệu nâng cao trong Calc.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Phân Tích Dữ Liệu Nâng Cao Trong Calc |
| Đối tượng | Nhân viên finance, Kế toán, Phân tích |
| Độ khó | ⭐⭐⭐⭐ (Nâng cao) |
| Thời gian học | 75 phút |
| Tiên quyết | Bài 9, 10, 11 |
| Từ khóa | Subtotal, Goal Seek, Solver, What-If Analysis, Scenario, Statistics, Descriptive |

### 5-Min Review

Trong 5 phút, bạn cần nhớ:

1. **Subtotal** = Tổng hợp tự động theo nhóm (Data → Subtotals)
2. **Goal Seek** = Tìm giá trị đầu vào để đạt mục tiêu (Tools → Goal Seek)
3. **Solver** = Tối ưu hóa với nhiều ràng buộc (Tools → Solver)
4. **Scenario Manager** = Lưu nhiều kịch bản dữ liệu (Tools → Scenarios)
5. **Statistics** = Phân tích thống kê (Tools → Statistics)

### ASCII Art: What-If Analysis Tools

```
┌─────────────────────────────────────────────────────────────────┐
│              WHAT-IF ANALYSIS TOOLS                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  GOAL SEEK:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Công thức: =A1*1.5 - B1                              │   │
│  │  Mục tiêu: = 100                                      │   │
│  │  Bằng cách thay đổi: A1                               │   │
│  │  → Goal Seek tính: A1 = ???                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SOLVER:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Maximize: =A1+B1+C1                                  │   │
│  │  Subject to:                                          │   │
│  │    A1 <= 100                                          │   │
│  │    B1 <= 200                                          │   │
│  │    A1 + B1 >= 50                                      │   │
│  │  → Solver tìm A1, B1, C1 tối ưu                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SCENARIO MANAGER:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Kịch bản "Tốt":    A1=100, B1=50  → Lợi nhuận: 500  │   │
│  │  Kịch bản "Trung bình": A1=80, B1=40 → Lợi nhuận: 320│   │
│  │  Kịch bản "Xấu":    A1=50, B1=30  → Lợi nhuận: 150  │   │
│  │  → So sánh 3 kịch bản trong Summary Table            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SUBTOTAL:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Khu Vực   │ Sản Phẩm │ Tổng                          │   │
│  │  ─────────┼──────────┼─────────────────────────────   │   │
│  │  Hà Nội   │ A        │ 50,000,000                    │   │
│  │           │ B        │ 30,000,000                    │   │
│  │           │ Tổng     │ 80,000,000 ← Subtotal         │   │
│  │  TP.HCM   │ A        │ 60,000,000                    │   │
│  │           │ B        │ 40,000,000                    │   │
│  │           │ Tổng     │ 100,000,000 ← Subtotal        │   │
│  │  ─────────┼──────────┼─────────────────────────────   │   │
│  │  Tổng cộng│          │ 180,000,000 ← Grand Total     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Subtotal

**Dữ liệu mẫu (đã sắp xếp theo Khu Vực):**
```
       │    A         │    B         │    C
  ─────┼──────────────┼──────────────┼──────────────
   1   │  Khu Vực     │  Sản Phẩm    │  Doanh Thu
   2   │  Hà Nội      │  A           │  50000000
   3   │  Hà Nội      │  B           │  30000000
   4   │  Hà Nội      │  C           │  20000000
   5   │  TP.HCM      │  A           │  60000000
   6   │  TP.HCM      │  B           │  40000000
   7   │  Đà Nẵng     │  A           │  25000000
   8   │  Đà Nẵng     │  B           │  15000000
```

**Tạo Subtotal:**
```
1. Đảm bảo data đã sắp xếp theo cột A (Khu Vực)
2. Data → Subtotals
3. Group by: Khu Vực
4. Use function: Sum
5. Add subtotal to: Doanh Thu ✅
6. OK
```

**Kết quả:**
```
+ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
│  Hà Nội   │  Subtotal: 100,000,000
+ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
│  TP.HCM   │  Subtotal: 100,000,000
+ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
│  Đà Nẵng  │  Subtotal: 40,000,000
+ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
│  Grand Total: 240,000,000
```

### Bài tập 2: Goal Seek

**Ví dụ: Cần doanh thu bao nhiêu để lợi nhuận = 100 triệu?**
```
1. Tạo dữ liệu:
   A1: "Chi phí cố định" | B1: 30000000
   A2: "Biến phí (%)"   | B2: 0.40
   A3: "Doanh thu"      | B3: 150000000 (giả sử ban đầu)
   A4: "Lợi nhuận"      | B4: =B3-B1-(B2*B3)

2. Tools → Goal Seek
3. Formula Cell: B4 (Lợi nhuận)
4. Target Value: 100000000
5. Variable Cell: B3 (Doanh thu)
6. OK → Calc tính: B3 = 216,666,667
```

### Bài tập 3: Solver

**Ví dụ: Tối ưu hóa sản xuất**
```
1. Tạo dữ liệu:
   A1: "Sản phẩm A" | B1: 10 (giá bán) | C1: 5 (giá vốn) | D1: 0 (sản lượng)
   A2: "Sản phẩm B" | B2: 15           | C2: 8           | D2: 0
   A3: "Tổng lợi nhuận" | =SUMPRODUCT((B1:B2-C1:C2)*D1:D2)

2. Tools → Solver
3. Target: A3
4. Maximize ✅
5. Constraints:
   - D1 <= 100 (sản lượng tối đa A)
   - D2 <= 80  (sản lượng tối đa B)
   - D1 + D2 <= 150 (tổng công suất)
6. Solve → Solver tìm D1, D2 tối ưu
```

### Bài tập 4: Scenario Manager

**Tạo 3 kịch bản kinh doanh:**
```
1. Tools → Scenarios
2. Tên: "Kịch bản Tốt"
   - Cells: B1, B2, B3
   - Values: 200M, 100M, 50M
3. Tên: "Kịch bản Trung bình"
   - Values: 150M, 80M, 30M
4. Tên: "Kịch bản Xấu"
   - Values: 100M, 60M, 10M
5. OK → Hiện Summary Table so sánh 3 kịch bản
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Phân Tích Nâng Cao

```
┌─────────────────────────────────────────────────────────────┐
│              PHÂN TÍCH NÂNG CAO                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TOOL            │ SỬ DỤNG CHO                            │
│  ───────────────┼───────────────────────────────────────    │
│  Subtotal        │ Tổng hợp theo nhóm (dùng Pivot更好)     │
│  Goal Seek       │ Tìm 1 giá trị đầu vào (1 biến)         │
│  Solver          │ Tối ưu hóa (nhiều biến + ràng buộc)    │
│  Scenario        │ So sánh nhiều kịch bản                  │
│  Statistics      │ Phân tích thống kê mô tả               │
│                                                             │
│  KHI NÀO DÙNG GÌ?                                          │
│  → Cần tổng hợp theo nhóm → Subtotal hoặc Pivot Table     │
│  → Cần tìm giá trị đầu vào → Goal Seek                    │
│  → Cần tối ưu hóa → Solver                                 │
│  → Cần so sánh kịch bản → Scenario Manager                │
│  → Cần thống kê cơ bản → Statistics                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Dùng Subtotal khi dữ liệu đã sắp xếp theo nhóm
  → Dùng Goal Seek khi chỉ cần thay đổi 1 biến
  → Dùng Solver khi có nhiều biến + ràng buộc
  → Backup dữ liệu trước khi chạy Solver
  → Kiểm tra kết quả Goal Seek/Solver hợp lý không

❌ KHÔNG nên:
  → Dùng Goal Seek khi cần thay đổi nhiều biến
  → Bỏ qua ràng buộc khi dùng Solver
  → Không kiểm tra kết quả trước khi áp dụng
  → Dùng Subtotal khi Pivot Table tốt hơn
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Sếp hỏi: 'Lợi nhuận mục tiêu 100 triệu, chi phí cố định 30 triệu, biến phí 40% doanh thu, thì cần doanh thu bao nhiêu?' Bạn ngồi calculator 15 phút? Đủ rồi! Hôm nay mình sẽ hướng dẫn Goal Seek, Solver, và các công cụ phân tích nâng cao trong Calc — giải bài toán trong 3 giây!"

### Concept (2 phút)
- Subtotal: Tổng hợp theo nhóm
- Goal Seek: Tìm 1 biến đầu vào
- Solver: Tối ưu hóa nhiều biến
- Scenario: So sánh nhiều kịch bản
- Statistics: Phân tích thống kê

### Live Demo (5 phút)
1. Subtotal: Sắp xếp → Data → Subtotals → Sum theo Khu Vực
2. Goal Seek: Lợi nhuận = 100M → Tìm Doanh thu
3. Solver: Tối ưu hóa sản xuất với ràng buộc
4. Scenario: 3 kịch bản kinh doanh → Summary Table
5. So sánh kết quả

### Pro-Tip (30 giây)
"Mẹo: Goal Seek chỉ giải được bài toán 1 biến. Nếu bạn cần 2 biến trở lên, dùng Solver. Solver mạnh hơn rất nhiều — có thể tối ưu hóa với nhiều ràng buộc, tìm max/min, và giải bài toán tuyến tính!"

### Outro (30 giây)
"Vậy là bạn đã掌握 phân tích dữ liệu nâng cao trong Calc. Bài tiếp theo — bài cuối cùng về Calc — mình sẽ hướng dẫn Macro: cách tự động hóa các thao tác lặp đi lặp lại. Like & Subscribe!"

---
*Bài 13: Phân Tích Dữ Liệu Nâng Cao — Giáo Trình OpenOffice Toàn Diện*
