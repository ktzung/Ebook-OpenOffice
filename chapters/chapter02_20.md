# Bài 2.20: DataPilot Nâng cao — Group by Date/Number, tính toán thêm

---

## PHẦN A: STORYTELLING

### "DataPilot hiển thị từng ngày — sếp cần xem theo QUÝ!"

Em Hùng — nhân viên finance — tạo DataPilot theo "Ngày". Kết quả: 365 dòng (mỗi ngày 1 dòng). Sếp nói: "Tôi cần xem theo QUÝ, không phải từng ngày!"

Giải pháp: **Group By Date** — gom nhóm theo tháng, quý, năm.

---

## PHẦN B: KHÁI NIỆM CỐT LÕI

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| **Hook** | DataPilot 365 dòng theo ngày — sếp cần xem theo quý |
| **Prerequisites** | Bài 2.19 |
| **Outcomes** | Group By Date, Group By Number, thêm Calculated Field |

### Group By trong DataPilot

```
┌─────────────────────────────────────────────────────────────┐
│           GROUP BY TRONG DATAPILOT                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  GROUP BY DATE:                                              │
│  → Right-click ô ngày → Group → Months                    │
│  → Hoặc: Group → Quarters                                 │
│  → Hoặc: Group → Years                                    │
│  → Kết quả: Dữ liệu gom theo tháng/quý/năm             │
│                                                             │
│  GROUP BY NUMBER:                                            │
│  → Right-click ô số → Group                               │
│  → Start: 0, End: 100, Increment: 10                     │
│  → Kết quả: 0-10, 11-20, 21-30...                        │
│                                                             │
│  CALCULATED FIELD:                                           │
│  → Thêm field tính toán mới trong DataPilot               │
│  → VD: "Lợi nhuận" = "Doanh thu" - "Chi phí"            │
│                                                             │
│  SHOW AS:                                                    │
│  → % of Grand Total                                       │
│  → % of Row Total                                         │
│  → % of Column Total                                      │
│  → Difference From                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5-Minute Review

| Thao tác | Đường dẫn Menu | Phím tắt |
|---|---|---|
| Group By Date | Right-click → Group → Months/Quarters | — |
| Group By Number | Right-click → Group → Start, End, Increment | — |
| Add Calculated Field | DataPilot → Fields → Add | — |
| Show As % | Right-click → Properties → Show As | — |

---

## PHẦN C: THỰC HÀNH TỪNG BƯỚC

### Các bước thao tác

**Bước 1: Group By Date — Tháng**

```
1. Right-click ô ngày trong DataPilot
2. Group
3. Tích: Months ✅
4. OK → Dữ liệu gom theo tháng
```

**Bước 2: Group By Date — Quý**

```
1. Right-click → Group
2. Tích: Months + Years ✅
3. OK → Hiển thị: "Tháng 1/2026", "Tháng 2/2026"...
4. Hoặc: Group → Quarters
```

**Bước 3: Group By Number**

```
1. Right-click ô "Doanh thu" → Group
2. Start: 0
3. End: 100000000
4. Increment: 10000000
5. OK → 0-10M, 10M-20M, 20M-30M...
```

**Bước 4: Calculated Field**

```
1. Right-click DataPilot → Properties
2. Tab "Fields"
3. Click "Add" → Tên: "Lợi nhuận"
4. Formula: "Doanh thu" - "Chi phí"
5. OK → Thêm cột "Lợi nhuận" vào DataPilot
```

**Bước 5: Show As %**

```
1. Right-click ô doanh thu → Properties
2. Tab "Data Field" → Show as: "% of Grand Total"
3. OK → Hiển thị phần trăm tổng cộng
```

---

## PHẦN D: BLUEPRINT INFOGRAPHIC + CHEATSHEET

### 🎨 Bố cục tổng thể

```
┌─────────────────────────────────────────────────────────────┐
│         DATAPILOT NÂNG CAO CHEAT SHEET                      │
├─────────────────────────────────────────────────────────────┤
│  GROUP BY DATE:     Right-click → Group → Months/Quarters  │
│  GROUP BY NUMBER:   Right-click → Group → Start,End,Step   │
│  CALCULATED FIELD:  Properties → Fields → Add              │
│  SHOW AS %:         Properties → Show as → % of Total     │
│  UNGROUP:           Right-click → Ungroup                  │
│                                                             │
│  ✅ Group By Date cho xem xu hướng theo thời gian          │
│  ✅ Calculated Field thay vì thêm cột ngoài DataPilot     │
│  ✅ Show as % giúp so sánh tỷ lệ                         │
└─────────────────────────────────────────────────────────────┘
```

### 💡 "AHA!" Moment

> **Mẹo gấp 10 lần:** **Show as "% of Row Total"** giúp bạn thấy mỗi ô chiếm bao nhiêu % của hàng đó — rất hữu ích cho phân tích tỷ lệ!

### 📋 CheatSheet Phím tắt Bài 2.20

| Phím tắt | Hành động |
|---|---|
| Right-click → Group | Gom nhóm |
| Right-click → Properties | Thuộc tính DataPilot |

---

## PHẦN E: YOUTUBE VIDEO SCRIPT

### ⏱️ Hook (30s)

> "DataPilot hiển thị 365 dòng theo ngày — sếp cần xem theo QUÝ? Hôm nay mình sẽ hướng dẫn **DataPilot nâng cao** — Group By Date, Calculated Field, Show as %!"

### 💻 Thân bài (Live Demo)

| Thời gian | Thao tác | Lời thoại |
|---|---|---|
| 0:30 | Group → Months | "Gom nhóm theo tháng" |
| 0:50 | Group → Quarters | "Gom nhóm theo quý" |
| 1:10 | Group By Number | "Nhóm theo khoảng số" |
| 1:30 | Calculated Field | "Thêm field tính toán" |
| 1:50 | Show as % | "Hiển thị phần trăm" |

### 👋 Outro

> "Bài tiếp theo — bài cuối cùng về Calc — mình sẽ hướng dẫn **Vẽ biểu đồ Charts**. Like & Subscribe!"

---
*Bài 2.20: DataPilot Nâng cao — ROADMAP OpenOffice*
