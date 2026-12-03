# Unit 1: Junior Division — Homework Problem Sets

This workbook contains curated homework sets for each of the 4 classes in Unit 1 (Arbitrary Number Bases, Fractions, Recursive Functions, and "What Does This Program Do?"). Every set includes **Concept Checks**, **Contest-Style Problems**, and a **Complete Answer Key with Step-by-Step Derivations**.

---

## 📝 Homework 1: Arbitrary Base Conversions & Fractional Bases

### Section A: Arbitrary Bases (b ∈ [2, 16])
1. Convert 342 (base 5) to decimal (base 10).
2. Convert 1202 (base 3) to decimal.
3. Convert 189 (base 10) to Base 6.
4. Convert 254 (base 7) to Base 9.
5. Solve for base b: 45 (base b) = 37 (base 10).
6. Solve for base b: 132 (base b) = 30 (base 10).

### Section B: Fractional Bases
7. Convert 0.1101 (base 2) to decimal.
8. Convert 0.625 (base 10) to binary.
9. Convert 0.C4 (base 16) to binary and octal.
10. Convert 12.375 (base 10) to binary and hexadecimal.

---

## 📝 Homework 2: Multi-Base Arithmetic Operations

### Section A: Octal & Hexadecimal Arithmetic
1. Evaluate in Octal: 563 (base 8) + 274 (base 8).
2. Evaluate in Octal: 702 (base 8) - 345 (base 8).
3. Evaluate in Hexadecimal: 3A9 (base 16) + 7C5 (base 16).
4. Evaluate in Hexadecimal: A14 (base 16) - 3E7 (base 16).

### Section B: Multi-Base Equations
5. Find X in Base 16: X = 35 (base 8) × 11 (base 2).
6. Solve for N in Base 8: N = 1F (base 16) + 10110 (base 2).
7. Evaluate in Base 2: 1101 (base 2) × 1011 (base 2).

---

## 📝 Homework 3: Recursive Functions

### Section A: Single & Branching Recursion
1. Given:
   ```text
   f(n) = 4                 if n ≤ 1
        = 2 · f(n - 1) + 3  if n > 1
   ```
   Find f(4).

2. Given:
   ```text
   g(x) = x                    if x ≤ 2
        = g(x - 1) + g(x - 2)  if x > 2
   ```
   Find g(6).

3. Given:
   ```text
   h(n) = n - 1                    if n ≤ 3
        = h(n - 2) + 2 · h(n - 3)  if n > 3
   ```
   Find h(7).

### Section B: Multi-Parameter Recursion
4. Given:
   ```text
   F(x, y) = x + y                       if x ≤ 0 or y ≤ 0
           = F(x - 1, y) + F(x, y - 1)   otherwise
   ```
   Find F(2, 2).

---

## 📝 Homework 4: Junior Pseudocode & Contest 1 Simulation

### Section A: Pseudocode Tracing
1. What is the value of `TOTAL` after running:
   ```basic
   DIM A(5)
   FOR I = 1 TO 5
     A(I) = I * I - I
   NEXT I
   TOTAL = 0
   FOR J = 1 TO 4
     TOTAL = TOTAL + (A(J+1) - A(J))
   NEXT J
   PRINT TOTAL
   ```

2. What does this program print?
   ```basic
   N = 45
   C = 0
   WHILE N > 0
     IF N MOD 2 = 1 THEN
       C = C + 1
     END IF
     N = N \ 2
   END WHILE
   PRINT C
   ```

### Section B: Junior Contest 1 Mock Test Set
3. Convert 312 (base 4) to base 8.
4. What is the value of X in Base 16: 7A (base 16) + 65 (base 8) = X (base 16)?
5. Given:
   ```text
   f(x) = 2 · x                 if x ≤ 3
        = f(x - 2) + f(x - 1)   if x > 3
   ```
   Find f(6).
6. What is the decimal value of the binary fraction 101.1011 (base 2)?

---

## 🔑 Complete Answer Key & Solutions

### Homework 1 Solutions
1. 3(25) + 4(5) + 2(1) = 75 + 20 + 2 = 97 (base 10).
2. 1(27) + 2(9) + 0(3) + 2(1) = 27 + 18 + 0 + 2 = 47 (base 10).
3. Repeated division by 6: 189 = 31 × 6 + 3; 31 = 5 × 6 + 1; 5 = 0 × 6 + 5 ⇒ 513 (base 6).
4. 254 (base 7) = 2(49) + 5(7) + 4 = 98 + 35 + 4 = 137 (base 10). In Base 9: 137 = 15 × 9 + 2; 15 = 1 × 9 + 6; 1 = 0 × 9 + 1 ⇒ 162 (base 9).
5. 4b + 5 = 37 ⇒ 4b = 32 ⇒ b = 8.
6. b^2 + 3b + 2 = 30 ⇒ b^2 + 3b - 28 = 0 ⇒ (b + 7)(b - 4) = 0 ⇒ b = 4.
7. 0.5 + 0.25 + 0 + 0.0625 = 0.8125 (base 10).
8. 0.625 × 2 = 1.25 (1); 0.25 × 2 = 0.5 (0); 0.5 × 2 = 1.0 (1) ⇒ 0.101 (base 2).
9. 0.C4 (base 16) = 0.1100 0100 (base 2). In Octal: 0.110 001 000 (base 2) = 0.61 (base 8).
10. 12 (base 10) = 1100 (base 2) = C (base 16). 0.375 (base 10) = 0.011 (base 2) = 0.6 (base 16) ⇒ 1100.011 (base 2) = C.6 (base 16).

### Homework 2 Solutions
1. 563 (base 8) + 274 (base 8) = 1057 (base 8).
2. 702 (base 8) - 345 (base 8) = 335 (base 8).
3. 3A9 (base 16) + 7C5 (base 16) = B6E (base 16).
4. A14 (base 16) - 3E7 (base 16) = 62D (base 16).
5. 35 (base 8) = 29 (base 10). 11 (base 2) = 3 (base 10). Product = 87 (base 10) = 57 (base 16).
6. 1F (base 16) = 31 (base 10). 10110 (base 2) = 22 (base 10). Sum = 53 (base 10) = 65 (base 8).
7. 1101 (base 2) × 1011 (base 2) = 13 × 11 = 143 (base 10) = 10001111 (base 2).

### Homework 3 Solutions
1. f(1) = 4, f(2) = 2(4) + 3 = 11, f(3) = 2(11) + 3 = 25, f(4) = 2(25) + 3 = 53.
2. g(1) = 1, g(2) = 2, g(3) = 3, g(4) = 5, g(5) = 8, g(6) = 13.
3. Base cases: h(1) = 0, h(2) = 1, h(3) = 2.
   - h(4) = h(2) + 2h(1) = 1 + 0 = 1.
   - h(5) = h(3) + 2h(2) = 2 + 2(1) = 4.
   - h(6) = h(4) + 2h(3) = 1 + 2(2) = 5.
   - h(7) = h(5) + 2h(4) = 4 + 2(1) = 6.
4. Dynamic table for F(x, y):
   - F(0, y) = y, F(x, 0) = x.
   - F(1, 1) = F(0, 1) + F(1, 0) = 1 + 1 = 2.
   - F(1, 2) = F(0, 2) + F(1, 1) = 2 + 2 = 4.
   - F(2, 1) = F(1, 1) + F(2, 0) = 2 + 2 = 4.
   - F(2, 2) = F(1, 2) + F(2, 1) = 4 + 4 = 8.

### Homework 4 Solutions
1. Telescoping sum! ∑ (from J = 1 to 4) [A(J + 1) - A(J)] = A(5) - A(1).
   A(5) = 25 - 5 = 20. A(1) = 1 - 1 = 0 ⇒ TOTAL = 20.
2. This counts the number of 1-bits in the binary representation of 45!
   45 = 32 + 8 + 4 + 1 = 101101 (base 2) ⇒ 4 ones. Output: **4**.
3. 312 (base 4) = 3(16) + 1(4) + 2 = 48 + 4 + 2 = 54 (base 10). In binary: 110110 (base 2). Group by 3: 66 (base 8).
4. 65 (base 8) = 6(8) + 5 = 53 (base 10) = 35 (base 16). 7A (base 16) + 35 (base 16) = AF (base 16).
5. f(1) = 2, f(2) = 4, f(3) = 6.
   f(4) = f(2) + f(3) = 4 + 6 = 10.
   f(5) = f(3) + f(4) = 6 + 10 = 16.
   f(6) = f(4) + f(5) = 10 + 16 = 26.
6. 101.1011 (base 2) = 5 + (1/2 + 0/4 + 1/8 + 1/16) = 5 + 11/16 = 5.6875 (base 10).
