Basic Calculators

[Ohms Law](ohms_law)

# Ohm's Law Calculator: Calculation Documentation

This document explains the calculations performed by the Ohm's Law Calculator (`ohms_law_calculator.py`) for basic circuit parameters.

---

## 1. From Voltage and Current (V, I)

\[
R = \frac{V}{I}
\]
\[
P = V \times I
\]

---

## 2. From Voltage and Resistance (V, R)

\[
I = \frac{V}{R}
\]
\[
P = V \times I
\]

---

## 3. From Voltage and Power (V, P)

\[
I = \frac{P}{V}
\]
\[
R = \frac{V}{I}
\]

---

## 4. From Current and Resistance (I, R)

\[
V = I \times R
\]
\[
P = V \times I
\]

---

## 5. From Current and Power (I, P)

\[
V = \frac{P}{I}
\]
\[
R = \frac{V}{I}
\]

---

## 6. From Resistance and Power (R, P)

\[
I = \sqrt{\frac{P}{R}}
\]
\[
V = I \times R
\]

---

## 7. Input Validation

- All calculations are performed only if input values are positive and non-zero.

---

**For further details, see the code in `/models/basic/ohms_law_calculator.py`.**

[Base Impedance](base_impedance)

# Base Impedance Calculator: Calculation Documentation

This document explains the calculations performed by the Base Impedance Calculator (`base_impedance_calculator.py`) for per-unit system base values.

---

## 1. Base Impedance

**Formula:**  
\[
Z_{base} = \frac{V_{base}^2}{S_{base}}
\]

- \(Z_{base}\): Base impedance (Ω)
- \(V_{base}\): Base voltage (V or kV)
- \(S_{base}\): Base apparent power (VA, kVA, or MVA)

**Unit Handling:**
- If \(V_{base}\) is in kV and \(S_{base}\) is in MVA:
  \[
  Z_{base} = \frac{(V_{base} \times 1000)^2}{S_{base} \times 10^6}
  \]
- If \(V_{base}\) is in V and \(S_{base}\) is in VA:
  \[
  Z_{base} = \frac{V_{base}^2}{S_{base}}
  \]

---

## 2. Base Current

- **Single-phase:**
  \[
  I_{base,1\phi} = \frac{S_{base}}{V_{base}}
  \]
- **Three-phase:**
  \[
  I_{base,3\phi} = \frac{S_{base}}{\sqrt{3} \cdot V_{base}}
  \]

---

## 3. Base Admittance

**Formula:**  
\[
Y_{base} = \frac{1}{Z_{base}}
\]

---

## 4. Input Validation

- All calculations are performed only if input values are positive and non-zero.
- Units must be consistent (e.g., both kV/MVA or V/VA).

---

**For further details, see the code in `/models/theory/base_impedance_calculator.py`.**


[Per Unit Impedance](per_unit_impedance)

# Per-Unit Impedance Calculator: Calculation Documentation

This document explains the calculations performed by the Per-Unit Impedance Calculator (`per_unit_impedance_calculator.py`) for converting per-unit impedance between different bases.

---

## 1. Per-Unit Impedance Conversion

**Formula:**  
\[
Z_{\text{pu,2}} = Z_{\text{pu,1}} \times \left(\frac{\text{MVA}_{b2}}{\text{MVA}_{b1}}\right) \times \left(\frac{\text{kV}_{b1}}{\text{kV}_{b2}}\right)^2
\]

- \(Z_{\text{pu,1}}\): Per-unit impedance on base 1
- \(Z_{\text{pu,2}}\): Per-unit impedance on base 2
- \(\text{MVA}_{b1}\): Old base MVA
- \(\text{MVA}_{b2}\): New base MVA
- \(\text{kV}_{b1}\): Old base kV
- \(\text{kV}_{b2}\): New base kV

---

## 2. Unit Handling

- All kV and MVA values must be in the same units for both bases.
- The result is dimensionless (per-unit).

---

## 3. Input Validation

- All calculations are performed only if all base values are positive and non-zero.

---

**For further details, see the code in `/models/basic/per_unit_impedance_calculator.py`.**

[Voltage Divider](voltage_divider)

# Voltage Divider Calculator: Calculation Documentation

This document explains the calculations performed by the Voltage Divider Calculator (`voltage_divider_calculator.py`) for resistive voltage dividers.

---

## 1. Total Resistance

\[
R_{\text{total}} = R_1 + R_2
\]

---

## 2. Current

\[
I = \frac{V_{\text{in}}}{R_{\text{total}}}
\]

---

## 3. Output Voltage

\[
V_{\text{out}} = V_{\text{in}} \times \frac{R_2}{R_1 + R_2}
\]

---

## 4. Power Dissipation

\[
P_{R_1} = I^2 \times R_1
\]
\[
P_{R_2} = I^2 \times R_2
\]

---

## 5. Input Validation

- All calculations are performed only if input values are positive and non-zero.

---

**For further details, see the code in `/models/basic/voltage_divider_calculator.py`.**
