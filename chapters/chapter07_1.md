# BÀI 25: Math Cơ Bản — Symbol & Template

---

## 1. STORYTELLING: "Viết Công Thức Toán Học, Gõ LaTeX Không Biết Bắt Đầu Từ Đâu"

Em Hải — sinh viên năm 2 Đại học Bách Khoa — kể: "Mình viết báo cáo môn Toán cao cấp. Cần chèn công thức: `∫₀^∞ e^(-x²) dx = √π/2`. Mình gõ LaTeX nhưng không biết syntax. Google thì mỗi trang viết một kiểu. Cuối cùng mình dùng Equation Editor của Word... nhưng file gửi cho thầy mở trên OpenOffice bị lỗi!"

Hải không biết **Math** — ứng dụng chèn công thức toán học trong OpenOffice. Math dùng syntax giống LaTeX nhưng đơn giản hơn, và tích hợp trực tiếp vào Writer/Calc/Impress.

Bài này sẽ hướng dẫn bạn cách dùng **Math** để viết công thức toán học.

---

## 2. KHÁI NIỆM

### Metadata

| Thuộc tính | Giá trị |
|---|---|
| Chủ đề | Math Cơ Bản — Symbol & Template |
| Đối tượng | Sinh viên, Giáo viên, Nghiên cứu |
| Độ khó | ⭐⭐⭐ (Trung bình) |
| Thời gian học | 60 phút |
| Tiên quyết | Không có |
| From khóa | Math, Formula, Integral, Sum, Fraction, Square Root, Greek Letters, Matrix |

### 5-Min Review

Trong 5 phút, bạn cần记得:

1. **Math** = Ứng dụng chèn công thức toán học
2. **Insert → Object → Formula** = Chèn công thức trong Writer
3. **Symbols** = Greek letters, operators, arrows
4. **Templates** = Fraction, Integral, Sum, Matrix
5. **Syntax** = Dùng text-based code để tạo công thức

### ASCII Art: Math Interface

```
┌─────────────────────────────────────────────────────────────────┐
│                    MATH INTERFACE                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TRONG WRITER:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Đây là văn bản trong Writer.                          │   │
│  │                                                         │   │
│  │       ∫₀^∞ e^(-x²) dx = √π/2                         │   │
│  │                                                         │   │
│  │  Đây là văn bản tiếp theo.                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  MATH EDITOR:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  COMMAND BOX:                                           │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │ int from 0 to infinity e^{-x^2} dx = {sqrt pi} │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  │                                                         │   │
│  │  PREVIEW:                                              │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │                                                 │   │   │
│  │  │       ∫₀^∞ e^(-x²) dx = √π/2                 │   │   │
│  │  │                                                 │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  │                                                         │   │
│  │  SYMBOLS CATEGORIES:                                   │   │
│  │  ┌──────┬──────┬──────┬──────┬──────┬──────┐         │   │
│  │  │Relat │ Greek│ Arith│ Arrow│ Misc │ Var  │         │   │
│  │  │= ≠ ≤ │ α β γ│ + − ×│ → ← │ ∞ ∂ │ a b c│         │   │
│  │  └──────┴──────┴──────┴──────┴──────┴──────┘         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. THỰC HÀNH

### Bài tập 1: Chèn Công Thức Đơn Giản

**Trong Writer:**
```
1. Insert → Object → Formula
2. Hiện Math Editor ở dưới
3. Gõ command: a^2 + b^2 = c^2
4. Preview hiện: a² + b² = c²
5. Click ra ngoài Writer → Công thức được chèn
```

**Chèn Greek Letters:**
```
Command: alpha beta gamma delta epsilon
Result:  α β γ δ ε

Command: Alpha Beta Gamma Delta
Result:  Α Β Γ Δ
```

### Bài tập 2: Phân Số & căn bậc hai

```
Command: {1 over 2}
Result:  ½

Command: {a + b over c + d}
Result:  (a+b)/(c+d)

Command: sqrt {a^2 + b^2}
Result:  √(a²+b²)

Command: sqrt [3] {x + y}
Result:  ³√(x+y)
```

### Bài Tập 3: Tổng & Tích Phân

```
Command: sum from {i=1} to n x_i
Result:  Σ(i=1 to n) xᵢ

Command: prod from {i=1} to n x_i
Result:  Π(i=1 to n) xᵢ

Command: int from 0 to 1 x^2 dx
Result:  ∫(0 to 1) x² dx

Command: int from {-infinity} to infinity e^{-x^2} dx
Result:  ∫(-∞ to ∞) e^(-x²) dx
```

### Bài tập 4: Ma Trận

```
Command: matrix {
  a # b;
  c # d
}
Result:  | a  b |
         | c  d |

Command: matrix {
  1 # 0 # 0;
  0 # 1 # 0;
  0 # 0 # 1
}
Result:  Ma trận đơn vị 3×3
```

### Bài tập 5: Công Thức Phức Hợp

```
Command: e^{i pi} + 1 = 0
Result:  e^(iπ) + 1 = 0 (Công thức Euler)

Command: {n! over k!(n-k)!} = binom n k
Result:  n!/k!(n-k)! = C(n,k)

Command: lim from {n -> infinity} {1 over n} = 0
Result:  lim(n→∞) 1/n = 0
```

---

## 4. INFOGRAPHIC + CHEATSHEET

### Math Commands Cheat Sheet

```
┌─────────────────────────────────────────────────────────────┐
│              MATH COMMANDS CHEAT SHEET                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  FRACTIONS & ROOTS:                                         │
│  {a over b}           → a/b                                │
│  sqrt {a}             → √a                                 │
│  sqrt [n] {a}         → ⁿ√a                                │
│  nroot [n] {a}        → ⁿ√a                                │
│                                                             │
│  SUMMATION & INTEGRALS:                                     │
│  sum from {i=1} to n  → Σ                                  │
│  prod from {i=1} to n → Π                                  │
│  int from a to b      → ∫                                  │
│  iint from a to b     → ∬                                  │
│                                                             │
│  GREEK LETTERS:                                             │
│  alpha beta gamma delta epsilon zeta eta theta             │
│  iota kappa lambda mu nu xi omicron pi rho                 │
│  sigma tau upsilon phi chi psi omega                       │
│                                                             │
│  RELATIONS:                                                 │
│  =  !=  <  >  <=  >=  approx  equiv  prop to              │
│                                                             │
│  ARROWS:                                                    │
│  ->  <-  <->  =>  <=  <=>                                  │
│                                                             │
│  MATRICES:                                                  │
│  matrix { a # b; c # d }                                   │
│  binom n k               → C(n,k)                          │
│                                                             │
│  GROUPING:                                                  │
│  { }                   → Nhóm expressions                  │
│  ( )                   → Parentheses                       │
│  [ ]                   → Brackets                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Best Practices

```
✅ NÊN:
  → Bắt đầu đơn giản, dần dần phức tạp hơn
  → Dùng {} để group expressions
  → Preview thường xuyên khi gõ
  → Copy command từ Mathematica/Wolfram
  → Lưu frequently used formulas

❌ KHÔNG nên:
  → Gõ quá phức tạp trong 1 command
  → Bỏ qua preview (sẽ bị sai format)
  → Dùng Math cho text bình thường
  → Nhầm lẫn với LaTeX syntax (giống nhưng không giống)
```

---

## 5. YOUTUBE SCRIPT

### Hook (30 giây)
"Bạn viết công thức toán học: `∫₀^∞ e^(-x²) dx = √π/2`. Gõ LaTeX không biết syntax? Equation Editor Word lỗi khi mở trên OpenOffice? Đủ rồi! Hôm nay mình sẽ hướng dẫn Math — ứng dụng công thức toán học trong OpenOffice."

### Concept (2 phút)
- Math = Ứng dụng formula editor
- Insert → Object → Formula trong Writer
- Commands: fraction, root, sum, integral
- Greek Letters: α β γ δ
- Templates: Matrix, Binomial

### Live Demo (4 phút)
1. Writer → Insert → Object → Formula
2. Gõ: a^2 + b^2 = c^2
3. Greek Letters: alpha beta gamma
4. Fraction: {a over b}
5. Integral: int from 0 to infinity
6. Matrix: matrix { a # b; c # d }

### Pro-Tip (30 giây)
"Mẹo: Khi cần công thức phức tạp, hãy search 'Math command for [công thức]' trên Google. Có nhiều cheat sheet online giúp bạn tìm command nhanh. Hoặc dùng Wolfram Alpha để get LaTeX code rồi convert sang Math syntax!"

### Outro (30 giây)
"Bài tiếp theo — bài cuối cùng về Math — mình sẽ hướng dẫn tích hợp Math vào Writer/Impress. Like & Subscribe!"

---
*Bài 25: Math Cơ Bản — Giáo Trình OpenOffice Toàn Diện*
