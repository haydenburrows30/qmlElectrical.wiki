# Basic Calculators

## Ohm's Law Calculator

This document explains the calculations performed by the Ohm's Law Calculator (`ohms_law_calculator.py`) for basic circuit parameters.

---

### 1. From Voltage and Current (V, I)

```
R = V / I
```
```
P = V * I
```

### 2. From Voltage and Resistance (V, R)

```
I = V / R
```
```
P = V * I
```

### 3. From Voltage and Power (V, P)

```
I = P / V
```
```
R = V / I
```

### 4. From Current and Resistance (I, R)

```
V = I * R
```
```
P = V * I
```

### 5. From Current and Power (I, P)

```
V = P / I
```
```
R = V / I
```

### 6. From Resistance and Power (R, P)

```
I = sqrt(P / R)
```
```
V = I * R
```

## Base Impedance Calculator

This document explains the calculations performed by the Base Impedance Calculator (`base_impedance_calculator.py`) for per-unit system base values.

---

### 1. Base Impedance

**Formula:**  
```
Z_base = V_base^2 / S_base
```

- `Z_base`: Base impedance (Ω)
- `V_base`: Base voltage (V or kV)
- `S_base`: Base apparent power (VA, kVA, or MVA)

**Unit Handling:**
- If `V_base` is in kV and `S_base` is in MVA:
  ```
  Z_base = (V_base * 1000)^2 / (S_base * 1_000_000)
  ```
- If `V_base` is in V and `S_base` is in VA:
  ```
  Z_base = V_base^2 / S_base
  ```

### 2. Base Current

- **Single-phase:**
  ```
  I_base_1ph = S_base / V_base
  ```
- **Three-phase:**
  ```
  I_base_3ph = S_base / (sqrt(3) * V_base)
  ```

### 3. Base Admittance

**Formula:**  
```
Y_base = 1 / Z_base
```

## Per-Unit Impedance Calculator

This document explains the calculations performed by the Per-Unit Impedance Calculator (`per_unit_impedance_calculator.py`) for converting per-unit impedance between different bases.

---

### 1. Per-Unit Impedance Conversion

**Formula:**  
```
Z_pu2 = Z_pu1 * (MVA_b2 / MVA_b1) * (kV_b1 / kV_b2)^2
```

- `Z_pu1`: Per-unit impedance on base 1
- `Z_pu2`: Per-unit impedance on base 2
- `MVA_b1`: Old base MVA
- `MVA_b2`: New base MVA
- `kV_b1`: Old base kV
- `kV_b2`: New base kV

### 2. Unit Handling

- All kV and MVA values must be in the same units for both bases.
- The result is dimensionless (per-unit).

## Voltage Divider Calculator

This document explains the calculations performed by the Voltage Divider Calculator (`voltage_divider_calculator.py`) for resistive voltage dividers.

---

### 1. Total Resistance

```
R_total = R1 + R2
```

### 2. Current

```
I = Vin / R_total
```

### 3. Output Voltage

```
Vout = Vin * (R2 / (R1 + R2))
```

### 4. Power Dissipation

```
P_R1 = I^2 * R1
```
```
P_R2 = I^2 * R2
```
```