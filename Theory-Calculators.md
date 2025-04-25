# Theory Calculators

## Harmonic Analysis Calculator: Calculation Documentation

This document explains the calculations performed by the Harmonic Analysis Calculator (`harmonic_analysis.py`) for waveform synthesis and harmonic distortion analysis.



### 1. Waveform Synthesis

```math
y(t) = \sum_{n=1}^{N} A_n \cdot \sin(n t + \phi_n)
```

$$
\begin{align}
\mbox{$A_n$} & = \text{Amplitude of the } n^{th} \text{ harmonic} \\
\mbox{$phi_n$} & = \text{Phase angle of the } n^{th} \text{ harmonic (degrees, converted to radians)} \\
\mbox{$t$} & = \text{Time (radians)} \\
\end{align}
$$

### 2. Total Harmonic Distortion (THD)

```math
\text{THD} = \frac{\sqrt{\sum_{n=2}^{N} A_n^2}}{A_1} \times 100\%
```
$$
\begin{align}
\mbox{$A_1$} & = \text{Fundamental amplitude} \\
\mbox{$A_n$} & = \text{Amplitude of the } n^{th} \text{ harmonic} \\
\end{align}
$$

### 3. Crest Factor (CF)

```math
\text{CF} = \frac{\text{Peak}}{\text{RMS}}
```

$$
\begin{align}
\mbox{Peak} & = \text{Maximum absolute value of the waveform} \\
\mbox{RMS} & = \text{Root mean square of the waveform} \\
\end{align}
$$

### 4. Form Factor (FF)

```math
\text{FF} = \frac{\text{RMS}}{\text{Average (rectified)}}
```
$$
\begin{align}
\mbox{Average (rectified)} & = \text{Mean of the absolute value of the waveform} \\
\end{align}
$$

### 5. Individual Harmonic Distortion

**Formula (for each displayed harmonic):**  
```math
\text{Distortion}_n = \frac{A_n}{A_1} \times 100\%
```
- Calculated for 1st, 3rd, 5th, 7th, 11th, and 13th harmonics

## RLC Calculator: Calculation Documentation

This document explains the calculations performed by the RLC Calculator (`rlc.py`) for analyzing series and parallel RLC circuits.



### 1. Resonant Frequency


```math
f_0 = \frac{1}{2\pi\sqrt{LC}}
```

$$
\begin{align}
\mbox{$L$} & = \text{Inductance (H)} \\
\mbox{$C$} & = \text{Capacitance (F)} \\
\mbox{$f_0$} & = \text{Resonant frequency (Hz)} \\
\end{align}
$$

### 2. Impedance and Gain

#### Series RLC Circuit

- **Impedance:**  
  ```math
  Z = R + j\omega L + \frac{1}{j\omega C}
  ```
- **Gain:**  
  ```math
  \text{Gain} = \frac{1}{|Z|}
  ```

#### Parallel RLC Circuit

- **Admittance:**  
  ```math
  Y = \frac{1}{R} + \frac{1}{j\omega L} + j\omega C
  ```
- **Impedance:**  
  ```math
  Z = \frac{1}{Y}
  ```
- **Gain:**  
  ```math
  \text{Gain} = \frac{1}{|Z|}
  ```

$$
\begin{align}
\mbox{$R$} & = \text{Inductance (H)} \\
\mbox{$\omega$} & = 2 \pi f  : \text {Angular frequency (rad/s)} \\
\end{align}
$$

### 3. Quality Factor (Q)

- **Series:**  
  ```math
  Q = \frac{1}{R}\sqrt{\frac{L}{C}}
  ```

- **Parallel:**  
  ```math
  Q = R\sqrt{\frac{C}{L}}
  ```

### 4. Frequency Sweep

- The calculator generates frequency points densely around the resonant frequency for accurate visualization of resonance effects.

## Machine Calculator

This document explains the calculations performed by the Machine Calculator (`machine_calculator.py`) for electric machine characteristics.



### 1. Rated Current Calculation

**Input Mode "VP" (Voltage & Power):**

- **DC Machines:**  
  ```math
  I = \frac{P \times 1000}{V \times \text{efficiency}}
  ```

- **3-Phase AC Machines:**  
  ```math
  I = \frac{P \times 1000}{\sqrt{3} \times V \times \text{PF} \times \text{efficiency}}
  ```

### 2. Input Power Calculation

- **DC Machines:**  
  ```math
  P_{\text{in}} = V \times I / 1000
  ```

- **3-Phase AC Machines:**  
  ```math
  P_{\text{in}} = \sqrt{3} \times V \times I \times \text{PF} / 1000
  ```

### 3. Efficiency and Losses

- **Motors:**  
  ```math
  P_{\text{out}} = P_{\text{in}} \times \text{efficiency}
  ```
  ```math
  \text{Losses} = P_{\text{in}} \times (1 - \text{efficiency})
  ```

- **Generators:**  
  ```math
  P_{\text{in}} = P_{\text{out}} / \text{efficiency}
  ```
  ```math
  \text{Losses} = P_{\text{in}} - P_{\text{out}}
  ```

### 4. Speed and Slip

- **Synchronous Speed:**  
  ```math
  N_s = \frac{120 \times f}{\text{poles}}
  ```

- **Induction Motor Speed:**  
  ```math
  N = N_s \times (1 - \text{slip})
  ```

- **Synchronous Machines:**  
  ```math
  N = N_s
  ```
```math
  slip = 0
```
### 5. Torque Calculation


```math
T = \frac{9550 \times P_{\text{out}}}{N}
```
(9550 is the constant for kW and rpm to Nm)

### 6. Temperature Rise

**Thermal Resistance:**  
```math
\text{Thermal Resistance} = \frac{0.05}{0.1 + P^{0.7}}
```

**Temperature Rise:**  
```math
\text{Temp Rise} = \text{Losses} \times 1000 \times \text{Thermal Resistance} \times \text{Cooling Factor}
```

- Cooling factor:  
  - TEFC: 1.0  
  - ODP: 1.2  
  - TENV: 0.8

### 7. Efficiency Derating

If temperature rise exceeds the class limit, efficiency is reduced by up to 5% (capped at 60% minimum).

### 8. Torque Characteristics

- **Induction Motor:**  
  - Starting Torque = 1.5 × Running Torque  
  - Breakdown Torque = 2.5 × Running Torque  
  - Pullup Torque = 1.8 × Running Torque

- **Synchronous Motor:**  
  - Starting Torque = 1.0 × Running Torque  
  - Breakdown Torque = 2.0 × Running Torque  
  - Pullup Torque = 1.2 × Running Torque

- **DC Machines:**  
  - All = 1.6 × Running Torque

## Motor Calculator

This document explains the calculations performed by the Motor Calculator (`motor_calculator.py`) for determining electric motor starting characteristics.



### 1. Full Load Current (FLC)


```math
I_{FL} = \frac{P \times 1000}{\sqrt{3} \times V \times \eta \times PF}
```
```math
P: \text{Motor Power (kW)}
```
```math
V: \text{Voltage (V)}
```
```math
\eta: \text{Efficiency (decimal, e.g. 0.9)}
```
```math
PF: \text{Power Factor (decimal, e.g. 0.85)}
```
```math
I_{FL}: \text{Full Load Current (A)}
```

### 2. Starting Current


```math
I_{start} = I_{FL} \times M_{start}
```

```math
I_{start}: \text{Starting Current (A)}
```
```math
M_{start}: \text{Starting Current Multiplier (depends on motor type and starting method)}
```

### 3. Nominal Torque


```math
T_{nom} = \frac{9550 \times P}{N}
```
```math
T_{nom}: \text{Nominal Torque (Nm)}
```
```math
P: \text{Motor Power (kW)}
```
```math
N: \text{Motor Speed (rpm)}
```
```math
\text{Conversion constant : 9550: for kW and rpm to Nm}
```

### 4. Starting Torque


```math
T_{start} = T_{nom} \times M_{torque}
```
```math
T_{start}: \text{Starting Torque (Nm or as a percentage of full load torque)}
```
```math
M_{torque}: \text{Starting Torque Multiplier (depends on motor type and starting method)}
```

### 5. Estimated Temperature Rise

**Formulas:**  
```math
\text{Heat Generated} = \left( \frac{I_{start}}{I_{FL}} \right)^2 \times t_{start}
```
```math
\text{Temp Rise} = \text{Heat Generated} \times 0.1 \times F_{thermal} \times F_{duty}
```
```math
t_{start}: \text{Starting Duration (s)}
```
```math
F_{thermal}: \text{Thermal factor (depends on motor type)}
```
```math
F_{duty}: \text{Duty cycle factor (depends on duty cycle)}
```

### 6. Cable Size Recommendation

The minimum cable size is selected based on the full load current, using standard thresholds.

**Example:**  
If $I_{FL} \leq 10 A, recommend "1.5 mm²" cable, etc. $

### 7. Estimated Start Duration


```math
t_{est} = t_{start} \times F_{type} \times F_{method} \times \left(1 + \frac{P}{100}\right)
```
```math
t_{est}: \text{Estimated Start Duration (s)}
```
```math
F_{type}: \text{Motor type factor}
```
```math
F_{method}: \text{Starting method factor}
```

### 8. Starting Energy Usage


```math
E_{start} = \sqrt{3} \times V \times I_{start} \times PF \times \left(\frac{t_{est}}{3600}\right) \times F_{adj}
```
```math
E_{start}: \text{Starting Energy (kWh)}
```
```math
F_{adj}: \text{Adjustment factor (0.6 for VFD, 0.8 for Soft Starter, 1.0 otherwise)}
```

## Three-Phase Sine Wave Calculator

This document explains the calculations performed by the ThreePhaseSineWaveModel (`three_phase.py`) for three-phase waveform analysis.



### 1. Waveform Generation


```math
v(t) = A \cdot \sin(2\pi f t + \theta)
```
```math
A: \text{Amplitude (peak value)}
```
```math
f: \text{Frequency (Hz)}
```
```math
\theta: \text{Phase angle (degrees, converted to radians)}
```

Each phase (A, B, C) is generated with its own amplitude and phase angle.

### 2. RMS and Peak Values

- **RMS:**  
  ```math
  \text{RMS} = \sqrt{\frac{1}{N} \sum_{i=1}^N y_i^2}
  ```
- **Peak:**  
  ```math
  \text{Peak} = \max(|y_i|)
  ```

### 3. Line-to-Line RMS


```math
\text{RMS}_{ab} = \sqrt{\frac{1}{N} \sum_{i=1}^N (y_a - y_b)^2}
```
similar for ${bc} \text{ and } {ca} $

### 4. Sequence Components

- **Positive Sequence:**  
  ```math
  V_1 = \left| \frac{V_a + a V_b + a^2 V_c}{3} \right|
  ```
- **Negative Sequence:**  
  ```math
  V_2 = \left| \frac{V_a + a^2 V_b + a V_c}{3} \right|
  ```
- **Zero Sequence:**  
  ```math
  V_0 = \left| \frac{V_a + V_b + V_c}{3} \right|
  ```
  where $a = 1 \angle 120^\circ$

### 5. Power Calculations

- **Active Power (kW):**  
  ```math
  P = \sum_{\text{phases}} V_{\text{rms}} I \cos(\phi) / 1000
  ```
- **Reactive Power (kVAR):**  
  ```math
  Q = \sum_{\text{phases}} V_{\text{rms}} I \sin(\phi) / 1000
  ```
- **Apparent Power (kVA):**  
  ```math
  S = \sum_{\text{phases}} V_{\text{rms}} I / 1000
  ```

### 6. Power Factor


```math
\text{PF} = |\cos(\text{current angle} - \text{voltage angle})|
```
Calculated for each phase and averaged.

### 7. Total Harmonic Distortion (THD)

Returns a placeholder value based on frequency for demonstration. Not a true harmonic analysis.

## Transformer Calculator

This document explains the calculations performed by the Transformer Calculator (`transformer_calculator.py`) for transformer voltage, current, impedance, and efficiency.



### 1. Turns Ratio


```math
\text{Turns Ratio} = \frac{V_{primary}}{V_{secondary}}
```

```math
V_{primary}: \text{Primary voltage (V)}
```

```math
V_{secondary}: \text{Secondary voltage (V)}
```


### 2. Corrected Ratio (Vector Group)

- For certain vector groups (e.g., delta-wye), the ratio is multiplied by \(\sqrt{3}\) or other factors.


```math
\text{Corrected Ratio} = \text{Turns Ratio} \times \text{Vector Group Factor}
```

### 3. Primary and Secondary Current

**Formula (3-phase):**  
```math
I = \frac{S}{\sqrt{3} \times V}
```
```math
S: \text{Apparent power (VA)}
```
```math
V: \text{Line-to-line voltage (V)}
```

## 4. Vector Group Current Correction

For delta-wye, wye-delta, and other groups, the current calculation is adjusted according to the connection.

### 5. Impedance, Resistance, and Reactance Percent

**Formulas:**  
```math
Z\% = \sqrt{R\%^2 + X\%^2}
```
```math
X\% = \sqrt{Z\%^2 - R\%^2}
```
```math
Z\%: \text{Impedance percent}
```
```math
R\%: \text{Resistance percent}
```
```math
X\%: \text{Reactance percent}
```

### 6. Short Circuit Power


```math
S_{sc} = \frac{S_{rated} \times 100}{Z\%}
```
```math
S_{sc}: \text{Short circuit power (MVA)}
```
```math
S_{rated}: \text{Rated apparent power (kVA)}
```

### 7. Voltage Drop


```math
\text{VD}\% = R\% \times \cos\phi + X\% \times \sin\phi
```
```math
\cos\phi \text{ is typically assumed as 0.8 }
```

### 8. Copper Losses


```math
R\% = \frac{\text{Copper Losses} \times 100}{S_{rated} \times 1000}
```

### 9. Efficiency


```math
\text{Efficiency} = \frac{\text{Input Power} - \text{Losses}}{\text{Input Power}} \times 100
```
- Losses include copper and iron losses.

### 10. Temperature Rise


```math
\text{Temp Rise} = \frac{\text{Copper Losses}}{S_{rated} \times \text{cooling factor}} + 30
```
- Cooling factor is typically 12 for ONAN cooling.


## SequenceComponentCalculator

A Qt-based Python class for calculating three-phase sequence components (positive, negative, and zero) for voltages and currents in power systems. Designed for integration with QML GUIs.

### Features

- Calculates positive, negative, and zero sequence components for both voltage and current.
- Handles unbalanced three-phase systems.
- Provides phase angle information for each sequence component.
- Computes voltage and current unbalance factors.
- Exposes all parameters and results as Qt properties for QML binding.
- Includes slots for setting values and generating example scenarios (balanced, unbalanced, and fault conditions).

### Sequence Component Calculations

The calculator uses the symmetrical components method to decompose three-phase voltages and currents into positive, negative, and zero sequence components.

Let:

- \( V_A, V_B, V_C \): Phase voltages as phasors (complex numbers)
- \( I_A, I_B, I_C \): Phase currents as phasors (complex numbers)
- \( a = e^{j120^\circ} = -0.5 + j0.866 \) (rotation operator)
- \( a^2 = e^{j240^\circ} = -0.5 - j0.866 \)

The sequence components are calculated as follows:

**Positive Sequence:**
```
V_1 = (V_A + a V_B + a^2 V_C) / 3
I_1 = (I_A + a I_B + a^2 I_C) / 3
```

**Negative Sequence:**
```
V_2 = (V_A + a^2 V_B + a V_C) / 3
I_2 = (I_A + a^2 I_B + a I_C) / 3
```

**Zero Sequence:**
```
V_0 = (V_A + V_B + V_C) / 3
I_0 = (I_A + I_B + I_C) / 3
```

**Unbalance Factors:**
```
Voltage Unbalance Factor (%) = 100 × |V_2| / |V_1|
Current Unbalance Factor (%) = 100 × |I_2| / |I_1|
```

Where \( |V| \) denotes the magnitude of the phasor \( V \).

### Slots

- `setVoltageA(value: float)`, `setVoltageB(value: float)`, `setVoltageC(value: float)`
- `setVoltageAngleA(value: float)`, `setVoltageAngleB(value: float)`, `setVoltageAngleC(value: float)`
- `setCurrentA(value: float)`, `setCurrentB(value: float)`, `setCurrentC(value: float)`
- `setCurrentAngleA(value: float)`, `setCurrentAngleB(value: float)`, `setCurrentAngleC(value: float)`
- `resetToBalanced()`: Resets all values to a balanced three-phase system.
- `createUnbalancedExample()`: Sets example values for an unbalanced system.
- `createFaultExample(fault_type: str)`: Sets example values for a specified fault type. Supported types:
  - `"Single Line-to-Ground"`
  - `"Line-to-Line"`
  - `"Double Line-to-Ground"`
  - `"Three-Phase"`

### Usage Example

```python
from models.theory.sequence_component_calculator import SequenceComponentCalculator

calc = SequenceComponentCalculator()
calc.voltageA = 230.0
calc.voltageB = 215.0
calc.voltageC = 245.0
calc.voltageAngleA = 0.0
calc.voltageAngleB = -115.0
calc.voltageAngleC = 125.0

print("Positive sequence voltage magnitude:", calc.voltagePositiveMagnitude)
print("Voltage unbalance factor (%):", calc.voltageUnbalanceFactor)
```

### Notes

- All angles are in degrees.
- All calculations are performed using complex phasor arithmetic.
- Designed for use with PySide6 and QML, but can be used standalone in Python.
