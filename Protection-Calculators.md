# Protection Calculators

## Battery Calculator

This document explains the calculations performed by the Battery Calculator (`battery_calculator.py`) for battery sizing and runtime.

### 1. Current Draw


```math
I = \frac{P}{V}
```
- \(I\): Current draw (A)
- \(P\): Load (W)
- \(V\): System voltage (V)

### 2. Required Capacity


```math
\text{Required Capacity (Ah)} = I \times t \times \frac{100}{\text{DoD}}
```
- \(I\): Current draw (A)
- \(t\): Backup time (hours)
- \(\text{DoD}\): Depth of discharge (%)

### 3. Recommended Capacity


```math
\text{Recommended Capacity (Ah)} = \text{Required Capacity} \times \text{Safety Factor}
```
- Safety factor depends on battery type:
  - Lead Acid: 1.25
  - Lithium Ion: 1.1
  - AGM: 1.15

### 4. Energy Storage


```math
\text{Energy Storage (kWh)} = \frac{\text{Recommended Capacity} \times V}{1000}
```
- Converts amp-hours and voltage to kilowatt-hours.

## Earthing Calculator

This document explains the calculations performed by the Earthing Calculator (`earthing_calculator.py`) for substation/grid earthing design, following IEEE Standard 80.

### 1. Grid Resistance


```math
R_g = \frac{\rho}{\pi L_{\text{total}}} \left[ \ln\left(\frac{2 L_{\text{total}}}{\sqrt{0.5 d}}\right) + \frac{A}{L_{\text{total}}^2} - 1 \right]
```
- \(\rho\): Soil resistivity (Ω·m)
- \(L_{\text{total}}\): Total length (perimeter + rods) (m)
- \(d\): Grid depth (m)
- \(A\): Area (\(L \times W\)) (m²)

### 2. Rod Contribution


```math
R_{\text{rod}} = \frac{\rho}{2\pi l N} \left[ 1 + 0.8 \frac{l}{\sqrt{A}} \right]
```
- \(l\): Rod length (m)
- \(N\): Number of rods

**Combined Resistance:**  
```math
R_{\text{total}} = \frac{R_g \cdot R_{\text{rod}}}{R_g + R_{\text{rod}} \cdot \text{mutual\_factor}}
```
- Mutual factor ≈ 0.7 (accounts for mutual coupling)

### 3. Ground Potential Rise


```math
V_{\text{rise}} = I_{\text{fault}} \cdot R_{\text{total}}
```
- \(I_{\text{fault}}\): Fault current (A)

### 4. Touch and Step Voltage

**Formulas:**  
```math
V_{\text{touch}} = 0.75 \cdot V_{\text{rise}}
```
```math
V_{\text{step}} = 0.4 \cdot V_{\text{rise}}
```

### 5. Conductor Sizing

**IEEE 80 Thermal Equation for Copper:**  
```math
A_{\text{kcmil}} = \frac{I_{\text{fault}} \cdot \sqrt{t \cdot 0.0954}}{7.06}
```
- \(t\): Fault duration (s)

**Conversion to mm²:**  
```math
A_{\text{mm}^2} = A_{\text{kcmil}} \cdot 0.5067
```

## Discrimination Analyzer

This document explains the calculations performed by the Discrimination Analyzer (`discrimination_analyzer.py`) for relay coordination and time-current discrimination studies.

### 1. Relay Curve Equations


```math
t = \frac{a \cdot \text{TDS}}{(I/I_{\text{pickup}})^b - 1}
```
- \(t\): Operating time (s)
- \(a, b\): Curve constants (per IEC/IEEE standard)
- \(\text{TDS}\): Time Dial Setting
- \(I\): Fault current (A)
- \(I_{\text{pickup}}\): Relay pickup current (A)

Curve constants are defined for each curve type (IEC Standard Inverse, Very Inverse, Extremely Inverse, IEEE types).

### 2. Curve Points Generation

- For each relay, curve points are generated for a range of current multiples:
  - Fine steps near pickup (1.01–2.0)
  - Medium steps (2.0–10.0)
  - Logarithmic steps for higher multiples

### 3. Discrimination Margin


```math
\text{Margin} = t_{\text{backup}} - t_{\text{primary}}
```
- Calculated for each pair of relays at each fault level.
- The system checks if the margin meets the minimum required value (default 0.3s).

## Fault Current Calculator

This document explains the calculations performed by the Fault Current Calculator (`fault_current_calculator.py`) for short-circuit analysis in three-phase AC systems (IEC 60909).

### 1. Per-Unit Impedance Calculations

- **System Impedance (pu):**  
  ```math
  Z_{sys,pu} = \frac{S_{base}}{S_{sys}}
  ```
- **Transformer Impedance (pu):**  
  ```math
  Z_{tx,pu} = \frac{Z_{tx}[\%]}{100}
  ```
- **Cable Impedance (ohms):**  
  ```math
  R_{cable} = r \cdot l,\quad X_{cable} = x \cdot l
  ```
- **Cable Impedance (pu):**  
  ```math
  R_{cable,pu} = \frac{R_{cable}}{Z_{base}},\quad X_{cable,pu} = \frac{X_{cable}}{Z_{base}}
  ```
- **Base Impedance:**  
  ```math
  Z_{base} = \frac{(V_{base} \times 1000)^2}{S_{base} \times 10^6}
  ```

### 2. Splitting R/X Components

- **For any impedance \(Z_{pu}\) and X/R ratio:**  
  ```math
  X = Z_{pu} \cdot \frac{X/R}{\sqrt{1 + (X/R)^2}}
  ```
  ```math
  R = \frac{Z_{pu}}{\sqrt{1 + (X/R)^2}}
  ```

### 3. Motor Contribution

- **Motor Impedance (pu):**  
  ```math
  Z_{motor,pu} = \frac{1}{(\frac{S_{motor}}{S_{base}} \cdot \text{factor})}
  ```
- **Parallel Combination:**  
  ```math
  Z_{total} = \frac{Z_{circuit} \cdot Z_{motor}}{Z_{circuit} + Z_{motor}}
  ```

### 4. Total Impedance and X/R Ratio

- **Total Impedance (pu):**  
  ```math
  Z_{total,pu} = \sqrt{R_{total,pu}^2 + X_{total,pu}^2}
  ```
- **Effective X/R Ratio:**  
  ```math
  X/R = \frac{X_{total,pu}}{R_{total,pu}}
  ```

### 5. Fault Current Calculations

- **Base Current:**  
  ```math
  I_{base} = \frac{S_{base} \times 1000}{\sqrt{3} \times V_{base}}
  ```
- **Fault Current (pu):**  
  ```math
  I_{fault,pu} = \frac{1}{Z_{total,pu}}
  ```
- **Fault Current (kA):**  
  ```math
  I_{fault} = I_{fault,pu} \times I_{base}
  ```
- **Fault Type Factors:**  
  - 3-Phase: 1.0  
  - Line-Line: \( \sqrt{3}/2 \)  
  - Line-Ground: \( 3/(2 + X/R) \)  
  - Line-Line-Ground: 1.15  

### 6. Peak Fault Current (IEC 60909)

- **Kappa Factor:**  
  ```math
  \kappa = 1.02 + 0.98 e^{-3/XR}
  ```
- **Peak Current:**  
  ```math
  I_{peak} = I_{fault} \cdot \sqrt{2} \cdot \kappa
  ```

### 7. Breaking Current

- **DC Decay Factor:**  
  ```math
  \text{DC factor} = e^{-2\pi f t_{breaking}/XR}
  ```
- **Breaking Current:**  
  ```math
  I_{breaking} = I_{fault} \cdot \sqrt{1 + 2 \cdot \text{DC factor}}
  ```

### 8. Thermal Current

- **Thermal Factor:**  
  ```math
  m = \frac{1}{1 + XR} \left(1 - e^{-2 t / XR}\right)
  ```
- **Thermal Current:**  
  ```math
  I_{thermal} = I_{fault} \cdot \sqrt{m + 1}
  ```

## Overcurrent Protection Calculator

This document explains the calculations performed by the Overcurrent Protection Calculator (`overcurrent_calculator.py`) for MV cable protection and relay coordination.

### 1. Cable Impedance

- **Resistance:**  
  ```math
  R_{dc} = \frac{\rho \times 1000}{A}
  ```
  - \(\rho\): Resistivity (Ω·mm²/m), \(A\): Cross-section (mm²)
  - AC resistance: \(R_{ac} = R_{dc} \times 1.02\)

- **Reactance:**  
  - XLPE: \(X = 0.08 \times \sqrt{\rho_{soil}/100}\)
  - PVC/other: \(X = 0.1 \times \sqrt{\rho_{soil}/100}\)

- **Total Impedance:**  
  ```math
  Z = \sqrt{(R_{ac} \cdot L)^2 + (X \cdot L)^2}
  ```
  - \(L\): Cable length (km)

### 2. Ampacity (Max Load Current)

- Uses base ampacity table for cable size.
- Applies installation and temperature correction factors:
  ```math
  I_{max} = I_{base} \times \frac{f_{install}}{1 + 0.004(T_{amb} - 20)}
  ```

### 3. Fault Current Calculations

- **Base Impedance:**  
  ```math
  Z_{base} = \frac{V_{base}^2}{S_{base}}
  ```
  - \(V_{base}\): kV, \(S_{base}\): MVA

- **System Impedance:**  
  \(Z_{sys} = Z_{base}\), split into \(R\) and \(X\) using X/R = 10.

- **Transformer Impedance:**  
  ```math
  Z_{tx} = \frac{Z\%}{100} \cdot \frac{V_{base}^2}{S_{tx}}
  ```
  - Split into \(R\) and \(X\) using X/R.

- **Total Impedance:**  
  ```math
  Z_{total} = \sqrt{(R_{sys} + R_{tx} + 0.1Z_{cable})^2 + (X_{sys} + X_{tx} + 0.995Z_{cable})^2}
  ```

- **Fault Currents:**  
  ```math
  I_{fault,3ph} = \frac{I_{base}}{Z_{total}/Z_{base}}
  ```
  - Phase-phase: \(I_{fault,2ph} = I_{fault,3ph} \times 0.866\)
  - Earth fault: depends on transformer vector group and earthing system.

### 4. Protection Settings

- **Instantaneous (50/50N/50Q):**  
  Pickup set as a function of fault current and transformer rating.
- **Time Overcurrent (51/51N):**  
  Pickup set as a function of transformer rating and max load.
  - Time dial and curve type chosen based on fault ratio and standard.
  - Coordination with upstream/downstream devices adjusts time dial to maintain grading margin.

## Protection Relay Calculator

This document explains the calculations performed by the Protection Relay Calculator (`protection_relay.py`) for relay curve plotting, operating time, and cable fault current estimation.

### 1. Relay Operating Time (IEC Curves)


```math
t = \frac{a \cdot \text{TDS}}{(M^b - 1)}
```
- \(t\): Operating time (s)
- \(a, b\): Curve constants (per IEC standard)
- \(\text{TDS}\): Time Dial Setting
- \(M = \frac{I_{\text{fault}}}{I_{\text{pickup}}}\): Fault current multiple

Curve constants for each curve type:
- IEC Standard Inverse: \(a = 0.14, b = 0.02\)
- IEC Very Inverse: \(a = 13.5, b = 1.0\)
- IEC Extremely Inverse: \(a = 80.0, b = 2.0\)
- IEC Long Time Inverse: \(a = 120, b = 1.0\)

### 2. Curve Points Generation

- Curve points are generated for current multiples from 1.1× to 50× pickup, spaced logarithmically.
- For each point, time is calculated using the IEC formula above.

### 3. Database Curve Points

- For some device types, curve points are loaded from a database.
- Actual current is calculated as:  
  ```math
  I = \text{current multiplier} \times \text{rating}
  ```

### 4. Fault Current Calculation (Cable)

- **Cable Resistance:**  
  ```math
  R_{cable} = r_{per\,m} \times \text{length} \times 2
  ```
- **Cable Reactance:**  
  ```math
  X_{cable} = x_{per\,m} \times \text{length} \times 2
  ```
- **Source Impedance:**  
  Typical values: \(R_{source} = 0.03\,\Omega\), \(X_{source} = 0.04\,\Omega\)
- **Total Impedance:**  
  ```math
  Z_{total} = \sqrt{(R_{cable} + R_{source})^2 + (X_{cable} + X_{source})^2}
  ```
- **Fault Current:**  
  ```math
  I_{fault} = \frac{V}{Z_{total}}
  ```

## Instrument Transformer Calculator

This document explains the calculations performed by the Instrument Transformer Calculator (`instrument_transformer.py`) for CT (Current Transformer) and VT (Voltage Transformer) parameters.

### 1. CT Ratio


```math
\text{CT Ratio} = \frac{I_{primary}}{I_{secondary}}
```

### 2. Knee Point Voltage

- **Measurement CTs:**  
  ```math
  V_{knee} = 2.0 \times I_{sec} \times \sqrt{S_{burden}} \times \text{accuracy factor} \times \text{voltage factor}
  ```

- **Protection CTs:**  
  ```math
  V_{knee} = 3.0 \times I_{sec} \times \sqrt{S_{burden}} \times \text{accuracy factor} \times \text{voltage factor}
  ```
  - For high voltage or high ratio CTs, the voltage factor is increased.

### 3. Minimum Accuracy Burden


```math
S_{min} = \frac{V_{knee}}{20 \times I_{sec}}
```

### 4. ALF (Accuracy Limit Factor) and Maximum Fault Current

- **Extracted from protection class (e.g., "5P20" → ALF = 20):**
```math
I_{fault,max} = I_{primary} \times ALF
```

### 5. Temperature Effect


```math
\text{Temperature Effect} = |\Delta T| \times \text{temp coefficient} \times 100
```
- Where temp coefficient is typically 0.004 (0.4% per °C).

### 6. Error Margin


```math
\text{Error Margin} = \text{base error} + (1 - PF) \times \text{base error} \times 0.5 + \text{temperature effect} \times 0.5
```
- Base error is taken from the accuracy class.

### 7. Saturation Factor


```math
\text{Saturation Factor} = \frac{I_{sec} \times \sqrt{S_{burden}}}{V_{knee}}
```

### 8. Saturation Curve

- **Linear region:**  
  \( I = V / (0.1 \times I_{sec}) \) for \( V \leq V_{knee} \)
- **Saturation region:**  
  \( I = I_{sec} + 2 \times \left(\frac{V - V_{knee}}{V_{knee}}\right)^{0.3} \times I_{sec} \) for \( V > V_{knee} \)

### 9. Harmonics

- Harmonic content is estimated based on the saturation factor:
  - Higher saturation → more 3rd, 5th, 7th harmonics.

### 10. VT Calculations

- **VT Ratio:**  
  ```math
  \text{VT Ratio} = \frac{V_{primary}}{V_{secondary}}
  ```
- **Rated Secondary Voltage:**  
  ```math
  V_{rated,sec} = V_{secondary} \times \text{rated voltage factor}
  ```
- **Burden Impedance:**  
  ```math
  Z_{burden} = \frac{S_{burden}}{V_{secondary}^2} \times 1000
  ```
- **Burden Status:**  
  Compared to recommended range for voltage level.

## Solkor Padding Resistance

This feature helps determine the optimal padding resistance for Solkor protection schemes.

### Calculation Steps

1. **Calculate Padding Resistance**

   - Use the formula:  
     ```math
     \text{Padding Resistance} = \frac{2000 - \text{loop resistance}}{2}
     ```

2. **Find Best Combination of Standard Resistors**

   - Standard resistor values: **500, 260, 130, 65, 35** (ohms)
   - The algorithm finds the best combination to match the calculated value.

3. **Display the Combination**

   - Shows the result in a clear format, for example:
     - `500 + 65`
     - `2×260 + 35 = 555`

4. **Output**

   - This information is shown in both the UI and the exported PDF.

### Example

- **Loop resistance:** 890 Ω
- **Padding resistance:** $(2000 - 890) / 2 = 555$ Ω
- **Best combination:** `2×260 + 35 = 555`

## Instrument Transformer Naming

This document explains the logic and calculations performed by the Transformer Naming Calculator (`transformer_naming.py`) for generating standard names and descriptions for CTs (Current Transformers) and VTs (Voltage Transformers).

### 1. Naming Format Construction

- **CT Ratio:**  
  ```math
  \text{CT Ratio} = \frac{I_{primary}}{I_{secondary}}
  ```
  Example: `100/5` (100A primary, 5A secondary)

- **VT Ratio:**  
  ```math
  \text{VT Ratio} = \frac{V_{primary}}{V_{secondary}}
  ```
  Example: `11000/110` (11000V primary, 110V secondary)

- **Standard Formats:**  
  The calculator generates names in several industry formats:
  - **IEC:**  
    `{type} {ratio} {accuracy_class} {burden}VA {insulation}kV`
  - **ANSI:**  
    `{type}-{ratio}:{accuracy_class}:{thermal}` (CT)  
    `{type}-{ratio}:{accuracy_class}:{burden}` (VT)
  - **ABB:**  
    `CT-{ratio}-{accuracy_class}-{burden}VA-{insulation}kV-{installation}`
  - **Siemens:**  
    `{type} {ratio} {accuracy_class}/{application} {burden}VA {thermal}x`

### 2. Parameter Validation

- All input parameters (type, accuracy class, rated current/voltage, secondary rating, burden, insulation, application, installation, frequency, thermal rating) are validated against reference lists to ensure only valid combinations are used.

### 3. Description Generation

- For each part of the name, a description is generated:
  - **CT Example:**  
    - CT: Current Transformer  
    - 100/5: 100A primary, 5A secondary  
    - 0.5: Accuracy class (measurement error limit)  
    - 5P20: Protection class (5% accuracy, ALF=20)  
    - 15VA: Rated burden  
    - 12kV: Insulation level  
    - 1.2x: Thermal rating  
    - metering/protection/combined: Application  
    - indoor/outdoor: Installation  
    - 50Hz: Frequency

  - **VT Example:**  
    - VT: Voltage Transformer  
    - 11000/110: 11000V primary, 110V secondary  
    - 0.5: Accuracy class  
    - 100VA: Rated burden  
    - 12kV: Insulation level  
    - 1.2x: Thermal rating  
    - metering/protection/combined: Application  
    - indoor/outdoor: Installation  
    - 50Hz: Frequency

## Delta Transformer Calculator

This document explains the calculations performed by the Delta Transformer Calculator (`delta_transformer.py`) for open delta protection transformer resistor sizing.

### 1. Required Resistor Value

The required resistor value for open delta protection is calculated as:

```math
R = \frac{3 \sqrt{3} \left(\frac{U_s}{3}\right)^2}{P_e}
```

Where:
- \( U_s \): Secondary voltage (V)
- \( P_e \): Power rating of the secondary winding (VA)

### 2. Required Wattage Rating

The required wattage rating for the resistor is:

```math
W = \frac{\left(3 \frac{U_s}{3}\right)^2}{R}
```

Where:
- \( R \): Calculated resistor value (Ω)

## REF/RGF Calculator

This document explains the calculations performed by the REF (Restricted Earth Fault) and RGF (Restricted Ground Fault) Calculator (`ref_rgf_calculator.py`) for transformer protection settings.


### 1. Load Current Calculation

The transformer load current (\( I_{load} \)) is calculated as:

```math
I_{load} = \frac{\text{Transformer MVA} \times 1{,}000{,}000}{\sqrt{3} \times V_{LV} \times 1{,}000}
```

Where:
- \( V_{LV} \): Low voltage side transformer voltage (V)

### 2. Fault Current Calculation

The transformer fault current (\( I_{fault} \)) is calculated as:

```math
I_{fault} = \frac{\text{Transformer MVA} \times 1{,}000{,}000}{\sqrt{3} \times V_{LV} \times 1{,}000 \times \left(\frac{Z}{100}\right)}
```

Where:
- \( Z \): Transformer impedance (%)

### 3. Fault Point Current

The fault current at a specific fault point percentage (\( I_{fp} \)) is:

```math
I_{fp} = I_{fault} \times \frac{\text{Fault Point (\%)}}{100}
```

### 4. Ground Differential Pickup Setting

The ground differential pickup current (\( I_{pickup} \)) is:

```math
I_{pickup} = \frac{I_{fp}}{\text{Phase CT Ratio}}
```

## Power Factor Correction Calculator

This document explains the calculations performed by the Power Factor Correction Calculator (`power_factor_correction.py`) for capacitor sizing and savings estimation.

### 1. Apparent Power

**Formulas:**  
\[
S_{\text{before}} = \frac{P}{\text{PF}_{\text{current}}}
\]
\[
S_{\text{after}} = \frac{P}{\text{PF}_{\text{target}}}
\]
- \(P\): Active power (kW)
- \(\text{PF}\): Power factor


### 2. Reactive Power

**Formulas:**  
\[
Q_{\text{before}} = P \cdot \tan(\arccos(\text{PF}_{\text{current}}))
\]
\[
Q_{\text{after}} = P \cdot \tan(\arccos(\text{PF}_{\text{target}}))
\]
- \(Q\): Reactive power (kVAR)

### 3. Required Capacitor Size

**Formula:**  
\[
Q_c = Q_{\text{before}} - Q_{\text{after}}
\]
- \(Q_c\): Required capacitor size (kVAR)

### 4. Capacitance Calculation

**Formula (Three-phase):**  
\[
C = \frac{Q_c \times 10^6}{2\pi f V^2 \times 3}
\]
- \(C\): Capacitance (μF)
- \(Q_c\): Capacitor size (kVAR)
- \(f\): Frequency (Hz)
- \(V\): Line-to-line voltage (V)

### 5. Annual Savings

**Formula:**  
\[
\text{Annual Savings} = (S_{\text{before}} - S_{\text{after}}) \times \text{cost per kVAR} \times 12
\]
- Cost is per kVAR per month.

## Transformer Line Calculator

This document explains the calculations performed by the Transformer Line Calculator (`transformer_line_calculator.py`) for transformer, line, load, protection, and voltage regulation analysis.


### 1. Transformer Impedance

- **Per-unit impedance:**  
  \[
  z_{pu} = \frac{Z\%}{100}
  \]
- **Base impedance:**  
  \[
  Z_{base} = \frac{V^2}{S}
  \]
  - \(V\): transformer voltage (V)
  - \(S\): transformer rating (VA)
- **Actual impedance:**  
  \[
  Z = z_{pu} \times Z_{base}
  \]
- **R/X split:**  
  \[
  R = Z \cos(\arctan(X/R)), \quad X = Z \sin(\arctan(X/R))
  \]

### 2. Line Impedance

\[
Z_{line} = R_{line} \cdot L + j X_{line} \cdot L
\]
- \(R_{line}\), \(X_{line}\): resistance/reactance per km
- \(L\): line length (km)


### 3. Sequence Impedances

- \(Z_1 = Z_{tx} + Z_{line}\)
- \(Z_2 = Z_1\)
- \(Z_0 = 0.85 Z_{tx} + 3 Z_{line}\)

### 4. Fault Currents

- **Three-phase:**  
  \[
  I_{3\phi} = \frac{V_{LL}}{\sqrt{3} |Z_1|}
  \]
- **Single-line-to-ground:**  
  \[
  I_{SLG} = \frac{3 V_{LN}}{|Z_1 + Z_2 + Z_0|}
  \]
- **Ground fault (delta primary):**  
  Uses NGR referred to HV and zero-sequence path.

- **LV side:**  
  \[
  I_{fault,LV} = \frac{V_{LL,LV}}{\sqrt{3} |Z_{tx,LV}|}
  \]

### 5. Voltage Drop

- **Complex calculation:**  
  \[
  V_{drop} = I_{load} \cdot Z_{total}
  \]
  \[
  V_{recv} = V_{send} - V_{drop}
  \]
  \[
  \% \text{Drop} = (1 - |V_{recv}|/|V_{send}|) \times 100
  \]

### 6. Voltage Regulator

- **Tap position:**  
  \[
  \text{Tap} = \text{round}\left(\frac{\text{required boost (\%)}}{\text{step size (\%)}}\right)
  \]
- **Regulated voltage:**  
  \[
  V_{reg} = V_{unreg} \times \left(1 + \frac{\text{actual boost (\%)}}{100}\right)
  \]

### 7. Protection Settings

- **Relay pickup:**  
  \[
  I_{pickup} = 1.25 \times \text{FLC}
  \]
- **Trip time (IEC curve):**  
  \[
  t = \frac{a \cdot \text{TDS}}{(I/I_{pickup})^b - 1}
  \]
- **CT ratio:**  
  Next standard size above pickup.


### 8. Differential Protection

- **CT ratios and pickup:**  
  Based on transformer rating and FLC.

### 9. Cable Sizing

- **HV/LV cable size:**  
  Selected based on calculated current and standard size thresholds.

### 10. Harmonic Limits

- **Harmonic current limits:**  
  \[
  I_{harmonic,n} = \frac{\text{limit (\%)} \times \text{FLC}}{100}
  \]