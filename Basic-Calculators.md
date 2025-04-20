# Basic Calculators

## Ohm's Law Calculator

This document explains the calculations performed by the Ohm's Law Calculator (`ohms_law_calculator.py`) for basic circuit parameters.

---

### 1. From Voltage and Current (V, I)

```math
R = V / I
```
```math
P = V * I
```

### 2. From Voltage and Resistance (V, R)

```math
I = V / R
```
```math
P = V * I
```

### 3. From Voltage and Power (V, P)

```math
I = P / V
```
```math
R = V / I
```

### 4. From Current and Resistance (I, R)

```math
V = I * R
```
```math
P = V * I
```

### 5. From Current and Power (I, P)

```math
V = P / I
```
```math
R = V / I
```

### 6. From Resistance and Power (R, P)

```math
I = sqrt(P / R)
```
```math
V = I * R
```

## Base Impedance Calculator

This document explains the calculations performed by the Base Impedance Calculator (`base_impedance_calculator.py`) for per-unit system base values.

---

### 1. Base Impedance

**Formula:**  
```math
Z_{base} = V_{base}^2 / S_{base}
```

$Z_{base}: \text{Base impedance (Ω)} $
$V_{base}: \text{Base voltage (V or kV)} $
$S_{base}: \text{Base apparent power (VA, kVA, or MVA)} $

**Unit Handling:**
- If `V_base` is in kV and `S_base` is in MVA:
  ```math
  Z_{base} = (V_{base} \times 1000)^2 / (S_{base} \times 1\,000\,000)
  ```
- If `V_base` is in V and `S_base` is in VA:
  ```math
  Z_{base} = V_{base}^2 / S_{base}
  ```

### 2. Base Current

- **Single-phase:**
  ```math
  I_{base,1\phi} = S_{base} / V_{base}
  ```
- **Three-phase:**
  ```math
  I_{base,3\phi} = S_{base} / (\sqrt{3} \cdot V_{base})
  ```

### 3. Base Admittance

**Formula:**  
```math
Y_{base} = 1 / Z_{base}
```

## Per-Unit Impedance Calculator

This document explains the calculations performed by the Per-Unit Impedance Calculator (`per_unit_impedance_calculator.py`) for converting per-unit impedance between different bases.

---

### 1. Per-Unit Impedance Conversion

**Formula:**  
```math
Z_{\text{pu,2}} = Z_{\text{pu,1}} \times \left(\frac{\text{MVA}_{b2}}{\text{MVA}_{b1}}\right) \times \left(\frac{\text{kV}_{b1}}{\text{kV}_{b2}}\right)^2
```

$Z_{pu1}: \text{Per-unit impedance on base 1} $
$Z_{pu2}: \text{er-unit impedance on base 2} $
$MVA_{b1}: \text{Old base MVA} $
$MVA_{b2}: \text{New base MVA} $
$kV_{b1}: \text{Old base kV} $
$kV_{b2}: \text{New base kV} $

### 2. Unit Handling

- All kV and MVA values must be in the same units for both bases.
- The result is dimensionless (per-unit).

## Voltage Divider Calculator

This document explains the calculations performed by the Voltage Divider Calculator (`voltage_divider_calculator.py`) for resistive voltage dividers.

---

### 1. Total Resistance

```math
R_{\text{total}} = R_1 + R_2
```

### 2. Current

```math
I = V_{\text{in}} / R_{\text{total}}
```

### 3. Output Voltage

```math
V_{\text{out}} = V_{\text{in}} \times \frac{R_2}{R_1 + R_2}
```

### 4. Power Dissipation

```math
P_{R_1} = I^2 \times R_1
```
```math
P_{R_2} = I^2 \times R_2
```