# Cable Calculators

## Cable Ampacity Calculator

This document explains the calculations performed by the Cable Ampacity Calculator (`cable_ampacity.py`) for current carrying capacity and voltage drop of cables.

### 1. Base Ampacity

- Looks up the closest standard cable size in a table for the selected insulation type (PVC or XLPE) and conductor material (Copper or Aluminum).
- Returns the base ampacity in amperes.

### 2. Ambient Temperature Correction

- Uses a table of correction factors for standard ambient temperatures.
- If the temperature is not an exact match, interpolates between the closest values.

### 3. Grouping Correction

- Uses a table of correction factors for the number of cables in a group.
- If not an exact match, interpolates between the closest values.

### 4. Installation Method Factor

- Applies a correction factor based on installation method:
  - Conduit, Tray, Direct Buried, Free Air, Wall Surface.

### 5. Total Derated Ampacity


```math
I_{\text{derated}} = I_{\text{base}} \times f_{\text{temp}} \times f_{\text{group}} \times f_{\text{install}}
```
- \(I_{\text{base}}\): Base ampacity (A)
- \(f_{\text{temp}}\): Ambient temperature correction factor
- \(f_{\text{group}}\): Grouping correction factor
- \(f_{\text{install}}\): Installation method factor

### 6. Voltage Drop (per 100m)


```math
\Delta V = I \times (R \cos\phi + X \sin\phi)
```
- \(I\): Derated ampacity (A)
- \(R\): Resistance per km (Ω/km)
- \(X\): Reactance per km (Ω/km)
- \(\phi\): Angle for power factor (default 0.85)
- Result is given per 100 meters.

### 7. Economic Sizing

- Economic current density (A/mm²):
  - Copper: 4.5
  - Aluminum: 3.0
- Finds the smallest cable size where:
  ```math
  \text{size} \geq \frac{I_{\text{derated}}}{\text{economic current density}}
  ```

### 8. Recommended Size

- Finds the smallest standard size whose derated ampacity meets or exceeds the calculated derated ampacity.

## Cable Charging Current Calculator

This document explains the calculation performed by the Cable Charging Calculator (`charging_calculator.py`) for cable charging current.

### 1. Charging Current Formula


```math
I_c = 2\pi f C V L \times 10^{-6}
```

- \(I_c\): Charging current (A)
- \(f\): Frequency (Hz)
- \(C\): Capacitance per unit length (μF/km)
- \(V\): Voltage (kV)
- \(L\): Cable length (km)
- The \(10^{-6}\) factor converts μF to F and kV to V.

### 2. Units

- \(f\): Hertz (Hz)
- \(C\): Microfarads per kilometer (μF/km)
- \(V\): Kilovolts (kV)
- \(L\): Kilometers (km)

## Transformer Line Calculator

This document explains the calculations performed by the Transformer Line Calculator (`transformer_line_calculator.py`) for transformer, line, load, protection, and voltage regulation analysis.

### 1. Transformer Impedance

- **Per-unit impedance:**  
  ```math
  z_{pu} = \frac{Z\%}{100}
  ```
- **Base impedance:**  
  ```math
  Z_{base} = \frac{V^2}{S}
  ```
  - \(V\): transformer voltage (V)
  - \(S\): transformer rating (VA)
- **Actual impedance:**  
  ```math
  Z = z_{pu} \times Z_{base}
  ```
- **R/X split:**  
  ```math
  R = Z \cos(\arctan(X/R)), \quad X = Z \sin(\arctan(X/R))
  ```

### 2. Line Impedance

```math
Z_{line} = R_{line} \cdot L + j X_{line} \cdot L
```
- \(R_{line}\), \(X_{line}\): resistance/reactance per km
- \(L\): line length (km)

### 3. Sequence Impedances

- ```math
  Z_1 = Z_{tx} + Z_{line}
  ```
- ```math
  Z_2 = Z_1
  ```
- ```math
  Z_0 = 0.85 Z_{tx} + 3 Z_{line}
  ```

### 4. Fault Currents

- **Three-phase:**  
  ```math
  I_{3\phi} = \frac{V_{LL}}{\sqrt{3} |Z_1|}
  ```
- **Single-line-to-ground:**  
  ```math
  I_{SLG} = \frac{3 V_{LN}}{|Z_1 + Z_2 + Z_0|}
  ```
- **Ground fault (delta primary):**  
  Uses NGR referred to HV and zero-sequence path.

- **LV side:**  
  ```math
  I_{fault,LV} = \frac{V_{LL,LV}}{\sqrt{3} |Z_{tx,LV}|}
  ```

### 5. Voltage Drop

- **Complex calculation:**  
  ```math
  V_{drop} = I_{load} \cdot Z_{total}
  ```
  ```math
  V_{recv} = V_{send} - V_{drop}
  ```
  ```math
  \% \text{Drop} = (1 - |V_{recv}|/|V_{send}|) \times 100
  ```

### 6. Voltage Regulator

- **Tap position:**  
  ```math
  \text{Tap} = \text{round}\left(\frac{\text{required boost (\%)}}{\text{step size (\%)}}\right)
  ```
- **Regulated voltage:**  
  ```math
  V_{reg} = V_{unreg} \times \left(1 + \frac{\text{actual boost (\%)}}{100}\right)
  ```

### 7. Protection Settings

- **Relay pickup:**  
  ```math
  I_{pickup} = 1.25 \times \text{FLC}
  ```
- **Trip time (IEC curve):**  
  ```math
  t = \frac{a \cdot \text{TDS}}{(I/I_{pickup})^b - 1}
  ```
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

  ```math
  I_{harmonic,n} = \frac{\text{limit (\%)} \times \text{FLC}}\times{100}
  ```

## Transmission Line Calculator

This document explains the calculations performed by the Transmission Line Calculator (`transmission_calculator.py`) for overhead line parameters and performance.

### 1. Skin Effect

**Formula:**

<!-- ```math
R_{ac} = R_{dc} \times \left[1 + 0.00477 \sqrt{f} \times (1 + 0.00403 (T - 20))\right]
``` -->

$kV_{b2}: \text{New base kV} $
$R_{dc}: \text{DC resistance (Ω/km)} $
$f: \text{Frequency (Hz)} $
$T: \text{Conductor temperature (°C)} $

### 2. Bundle GMR (Geometric Mean Radius)

- For bundled conductors, GMR is calculated using the geometric mean of the sub-conductors and their spacing, with correct formulas for 2, 3, or 4 sub-conductors.

### 3. Earth Return Impedance (Carson's Equations)

**Formulas:**  
```math
D_e = 658.5 \sqrt{\frac{\rho_{earth}}{f}}
```
```math
Z_e = 4\pi f \times 10^{-4} + j \left[4\pi f \times 10^{-4} \ln\left(\frac{D_e}{\text{GMR}_{bundle}}\right)\right]
```
$\rho_{earth}: \text{Earth resistivity (m)}$
$f: \text{Frequency (Hz)}$
$\text{GMR}_{bundle}: \text{Bundle geometric mean radius (m)}$

### 4. Primary Parameters

**Series Impedance:**  
```math
Z = R_{ac} + j\omega L
```
$L: \text{Inductance (mH/km, converted to H/km)}$

**Shunt Admittance:**  
```math
Y = G + j\omega C
```
$C: \text{Capacitance (μF/km, converted to F/km)}$
$G: \text{Conductance (S/km)}$

### 5. Characteristic Impedance


```math
Z_c = \sqrt{\frac{Z}{Y}}
```
- Uses complex arithmetic and alternative calculation for numerical stability.

### 6. Surge Impedance Loading (SIL)


```math
\text{SIL} = \frac{V^2}{|Z_c|}
```
$V: \text{Nominal voltage (kV)}$
$Z_c: \text{Characteristic impedance } \Omega $
- Result in MW.

### 7. Propagation Constant


```math
\gamma = \sqrt{Z Y}
```
```math
\alpha = \Re(\gamma),\quad \beta = \Im(\gamma)
```

### 8. ABCD Parameters

For a line of length \(l\):

```math
A = D = \cosh(\gamma l)
```
```math
B = Z_c \sinh(\gamma l)
```
```math
C = \frac{\sinh(\gamma l)}{Z_c}
```

- Uses alternative calculation for very long lines to avoid overflow.

## Voltage Drop Calculator

This document explains the calculations performed by the Voltage Drop Calculator (`voltage_drop_calculator.py`) for cable voltage drop and percentage drop.

### 1. Resistance and Reactance

**Formulas:**  
```math
R_{\text{per meter}} = \frac{\rho}{A}
```
$\rho: \text{Resistivity } (\Omega mm²/m ) \text{ 0.0168 for copper, 0.0278 for aluminum}$
$A: \text{Cross-sectional area (mm²)}$

```math
X_{\text{per meter}} = 0.0001
```
- Fixed value for reactance (Ω/m)

### 2. Total Resistance and Reactance

```math
R_{\text{total}} = R_{\text{per meter}} \times L
```
```math
X_{\text{total}} = X_{\text{per meter}} \times L
```
$L: \text{Cable length (m)}$

### 3. Voltage Drop Calculation

- **Single-phase:**  
  ```math
  \Delta V = 2 \cdot I \cdot (R_{\text{total}} \cos\phi + X_{\text{total}} \sin\phi)
  ```
- **Three-phase:**  
  ```math
  \Delta V = \sqrt{3} \cdot I \cdot (R_{\text{total}} \cos\phi + X_{\text{total}} \sin\phi)
  ```
$I: Load current (A) $
$\cos \phi = 0.9 / (power factor)$
$\sin \phi = \sqrt{1 - 0.9^2}$

### 4. Drop Percentage

```math
\text{Drop \%} = \frac{\Delta V}{V_{\text{system}}} \times 100
```
$V_{\text{system}}: \text{System voltage (V) }$


## VR32 CL-7 Calculator

This document explains the calculations performed by the VR32 CL-7 Calculator (`vr32_cl7_calculator.py`) for determining cable resistance, reactance, and impedance for a voltage regulator application.

### 1. Total Length


```math
\text{Total Length (km)} = \text{Cable Length (km)} + \text{Load Distance (km)}
```

### 2. Total Resistance and Reactance

**Formulas:**  
```math
R_{\text{total}} = R_{\text{per km}} \times \text{Total Length (km)}
```
```math
X_{\text{total}} = X_{\text{per km}} \times \text{Total Length (km)}
```

### 3. Adjustment for Generation Capacity

- The resistance and reactance are adjusted to account for the effect of generation capacity (in MW):

```math
\text{Power Factor} = \frac{\text{Generation Capacity (kW)}}{1000}
```
```math
R_{\text{adj}} = R_{\text{total}} \times (1 + 0.05 \times \text{Power Factor})
```
```math
X_{\text{adj}} = X_{\text{total}} \times (1 + 0.08 \times \text{Power Factor})
```

### 4. Impedance and Angle

**Formulas:**  
```math
Z = \sqrt{R_{\text{adj}}^2 + X_{\text{adj}}^2}
```
```math
\theta = \arctan\left(\frac{X_{\text{adj}}}{R_{\text{adj}}}\right) \times \frac{180}{\pi}
```

### 5. Results Table

- The calculator provides a table of:
  - Resistance (R) in Ω
  - Reactance (X) in Ω
  - Impedance (Z) in Ω
  - Impedance Angle in degrees

### 6. Plot Generation

- Generates a bar chart of R, X, and Z values, with values labeled on each bar.

## Impact of Conductance on Characteristic Impedance

The **conductance parameter** has a significant impact on the characteristic impedance of a transmission line. Below is an explanation of this relationship.

### Characteristic Impedance Formula

In transmission line theory, the characteristic impedance ($Z_0$) is calculated as:

```math
Z_0 = \sqrt{\frac{Z}{Y}}
```

Where:

**$Z$**: Series impedance per unit length ($R + j\omega L$)
**$Y$**: Shunt admittance per unit length ($G + j\omega C$)

**Parameter definitions:**
$R$: Resistance per unit length ($\Omega$/km)
$L$: Inductance per unit length (H/km)
$G$: Conductance per unit length (S/km)
$C$: Capacitance per unit length (F/km)
$\omega$: Angular frequency ($2\pi f$)

### Effects of Increasing Conductance ($G$)

- **Magnitude Effect:**  
  Higher conductance increases the shunt admittance ($Y$), which decreases the magnitude of $Z_0$ (since $Z_0$ is inversely proportional to $\sqrt{Y}$).

- **Phase Angle Effect:**  
  Increased conductance affects the phase angle of the characteristic impedance. With higher $G$, $Z_0$ tends to have a smaller (or even negative) phase angle, indicating more resistive or capacitive behavior.

- **Losses:**  
  Conductance represents leakage current in the insulation between conductors. Higher $G$ means higher dielectric losses.

- **Signal Attenuation:**  
  Increased conductance leads to higher signal attenuation along the line, reflected in the attenuation constant.

### Practical Considerations

- For a typical power transmission line, conductance is usually very small (near zero) due to high insulation resistance.
- Under certain conditions (e.g., wet weather, aging insulation), conductance can increase, significantly affecting performance by:
  - Lowering the characteristic impedance
  - Increasing losses

### Implementation Note

In your implementation, you can observe this relationship in the calculation section. The alternative impedance calculation also demonstrates that as conductance ($G$) increases, the characteristic impedance magnitude decreases.

### Key Concept

The fundamental concept is:

- **Characteristic impedance** ($Z_0 = \sqrt{Z/Y}$) depends only on the per-unit-length parameters ($R$, $L$, $G$, $C$), **not** on the total line length.
- **ABCD parameters** do depend on the line length.


## Voltage Drop Calculator Orion

This document explains the calculations performed by the Voltage Drop Calculator (`voltage_drop_calculator.py`) for cable voltage drop analysis according to AS/NZS 3008.

### 1. Voltage Drop Calculation (mV/A/m Method)

The voltage drop (\( V_{drop} \)) across a cable is calculated as:

```math
V_{drop} = I \times L \times \frac{mV}{A \cdot m} \div 1000
```

Where:
- \( I \): Current in amperes (A)
- \( L \): Cable length in meters (m)
- \( \frac{mV}{A \cdot m} \): Voltage drop per ampere per meter (from cable data)


### 2. Correction Factors

The calculator applies correction factors for:
- **Temperature**
- **Installation method**
- **Grouping**
- **ADMD (After Diversity Maximum Demand), if enabled**

These factors adjust the effective cable rating and voltage drop as per AS/NZS 3008.

### 3. Drop Percentage

The percentage voltage drop is:

```math
\text{Drop (\%)} = \frac{V_{drop}}{V_{system}} \times 100
```

Where:
- \( V_{system} \): System voltage (e.g., 230V or 415V)

### 4. Status Classification

The calculator classifies voltage drop as:
- **OK**: Drop ≤ 2%
- **SUBMAIN**: 2% < Drop ≤ 5%
- **WARNING**: 5% < Drop ≤ 7%
- **SEVERE**: Drop > 7%

### 5. Diversity Factor

For multiple dwellings, a diversity factor is applied to the total kVA:

```math
\text{Adjusted kVA} = \text{Raw Total kVA} \times \text{Diversity Factor}
```

### 6. Current Calculation

For a given kVA and voltage:

```math
I = \frac{\text{Adjusted kVA} \times 1000}{V_{system}}
```

## SwitchboardManager

A Qt-based Python class for managing switchboard schedules, circuits, and related data. Designed for integration with QML GUIs.

### Features

- Manages switchboard metadata (name, location, voltage, phases, main rating, type).
- Maintains a list of circuits with properties such as destination, rating, poles, type, load, cable size, and more.
- Provides a QML-friendly model (`CircuitModel`) for circuit data.
- Calculates total load and utilization percent.
- Validates circuit data for overload and cable sizing.
- Supports adding, updating, and retrieving circuits.
- Exports switchboard schedule to CSV and JSON.
- Loads switchboard data from JSON (with or without file dialog).
- Emits signals for property and data changes for QML binding.

### Calculations

#### 1. Total Load

The total load is the sum of all circuit loads:

```math
\text{Total Load (kW)} = \sum_{i=1}^{N} \text{load}_i
```

#### 2. Utilization Percent

The utilization percent is calculated as the ratio of the total load current to the main breaker rating:

- For three-phase boards:
  ```math
  I_{\text{total}} = \frac{\text{Total Load (kW)} \times 1000}{V \times 1.73 \times \text{PF}}
  ```
- For single-phase boards:
  ```math
  I_{\text{total}} = \frac{\text{Total Load (kW)} \times 1000}{V \times \text{PF}}
  ```
- Utilization percent:
  ```math
  \text{Utilization (\%)} = \frac{I_{\text{total}}}{\text{Main Rating (A)}} \times 100
  ```
  Where \( V \) is the voltage (V), and PF (power factor) is assumed to be 0.8.

#### 3. Circuit Validation

##### Overload Check

The maximum allowable load for a breaker is:

```math
\text{max\_load\_kW} = \text{rating}_A \times V \times \text{PF} \times \text{phase\_factor} / 1000
```
- For three-phase: phase_factor = 1.73, PF = 0.8
- For single-phase: phase_factor = 1, PF = 0.8

A circuit is "Overloaded" if:

```math
\text{load} > 0.8 \times \text{max\_load\_kW}
```

## Network Cabinet Calculator

A Qt-based Python class for configuring and managing DC-M1 network cabinet layouts and properties. Designed for integration with QML GUIs.

### Features

- Manages all configuration parameters for a DC-M1 network cabinet, including ways, cable sizes, fuse ratings, conductor types, and more.
- Supports both main and service panels, including cable sizes, lengths, and connection counts.
- Handles site and project metadata (site name, number, customer, project, designer, revision, etc.).
- Supports up to 5 revision entries with descriptions and tracking.
- Provides QML properties and signals for all configuration fields.
- Exports cabinet configuration to PDF (with optional diagram image).
- Saves and loads configuration to/from JSON files.
- Emits signals for all property changes for QML binding.

### Calculations

The NetworkCabinetCalculator primarily manages configuration data, but the following calculations are relevant:

#### 1. Total Cable Length

The total cable length for each way is tracked and can be summed:

```math
\text{Total Cable Length} = \sum_{i=1}^{N} \text{cable\_length}_i
```

#### 2. Connection Count

The total number of connections is tracked for each way and for the service panel:

```math
\text{Total Connections} = \sum_{i=1}^{N} \text{connection\_count}_i + \text{servicePanelConnectionCount}
```

#### 3. Configuration Validation

- Ensures all required fields (cable size, conductor type, fuse rating, etc.) are set for each way.
- Validates that the number of active ways and revision entries are within allowed limits.

#### 4. Revision Tracking

- Maintains up to 5 revision entries, each with number, description, designer, date, and checked by.

### Main Properties

- `activeWays`: Number of active ways (int, 1–4)
- `cableSizes`: List of main cable sizes (list of str)
- `showStreetlightingPanel`, `showServicePanel`, `showDropperPlates`: Show/hide panels (bool)
- `wayTypes`: List of way types (list of int, 0=630A, 1=2x160A, 2=1x160A+cover)
- `fuseRatings`: List of fuse ratings (list of str)
- `serviceCableSizes`: List of service cable sizes (list of str)
- `conductorTypes`, `serviceConductorTypes`: List of conductor types (list of str)
- `connectionCounts`: List of connection counts (list of int)
- `cableLengths`: List of cable lengths (list of float)
- `servicePanelLength`: Service panel cable length (float)
- `servicePanelCableSize`, `servicePanelConductorType`: Service panel cable/conductor (str)
- `servicePanelConnectionCount`: Service panel connection count (int)
- `siteName`, `siteNumber`: Site metadata (str)
- `sources`, `destinations`, `notes`, `phases`: Lists for each way (list of str)
- `generalNotes`: General notes (str)
- Header/footer: `customerName`, `customerEmail`, `projectName`, `orn`, `designer`, `revisionNumber`, `revisionDescription`, `checkedBy`
- Revision management: `revisionCount` (int), `revisions` (list of dict)
