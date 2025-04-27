# Theory Calculators

## Harmonic Analysis Calculator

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

## RLC Calculator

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

### 4. Vector Group Current Correction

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


## Sequence Component Calculator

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
```math
V_1 = \frac{V_A + a V_B + a^2 V_C}{3}
```
```math
I_1 = \frac{I_A + a I_B + a^2 I_C}{3}
```

**Negative Sequence:**
```math
V_2 = \frac{V_A + a^2 V_B + a V_C}{3}
```
```math
I_2 = \frac{I_A + a^2 I_B + a I_C}{3}
```

**Zero Sequence:**
```math
V_0 = \frac{V_A + V_B + V_C}{3}
```
```math
I_0 = \frac{I_A + I_B + I_C}{3}
```

**Unbalance Factors:**
```math
\text{Voltage Unbalance Factor (\%)} = 100 \times \frac{|V_2|}{|V_1|}
```
```math
\text{Current Unbalance Factor (\%)} = 100 \times \frac{|I_2|}{|I_1|}
```

Where $|V|$ denotes the magnitude of the phasor $V$

## Transform Calculators

This document explains the mathematical foundations and implementation details of the Fourier, Laplace, and Z-transform calculators.

### 1. Fourier Transform Calculator

The Fourier Transform converts a time-domain signal to its frequency-domain representation, revealing the frequency components that make up the signal.

#### Mathematical Definition
For a continuous function $f(t)$, the Fourier Transform $F(\omega)$ is defined as:

$$ F(\omega) = \int_{-\infty}^{\infty} f(t) e^{-i\omega t} dt $$

#### Computational Implementation
Our implementation uses the Fast Fourier Transform (FFT) algorithm to efficiently compute the Discrete Fourier Transform (DFT):

1. The time domain signal is sampled at discrete points
2. We apply windowing functions to reduce spectral leakage
3. Zero-padding is used to increase frequency resolution
4. The FFT is computed using NumPy's `np.fft.rfft` function

```
# Optimized computation with proper padding
n_padded = 2**int(np.ceil(np.log2(n)) + 2)
# Apply window if specified
if window_type != "None":
    y = y * window_function(n, window_type)
# Compute FFT with scaling
yf = np.fft.rfft(y, n=n_padded) * dt
# Get frequency bins
freq = np.fft.rfftfreq(n_padded, dt)
```

#### Window Functions
We implement various window functions to reduce spectral leakage:

- Rectangular (no windowing)
- Hann: `np.hanning(n)`
- Hamming: `np.hamming(n)`
- Blackman: `np.blackman(n)`
- Bartlett: `np.bartlett(n)`
- Kaiser: `np.kaiser(n, beta)`
- Gaussian
- Tukey (cosine-tapered)

#### Supported Signal Types
Each signal type has a specific mathematical representation in the frequency domain:

| Signal Type | Time Domain | Fourier Transform |
|-------------|-------------|-------------------|
| Sine | $A\cdot\sin(2\pi ft)$ | $A/2\cdot j[\delta(\omega-f)-\delta(\omega+f)]$ |
| Square | $A\cdot\text{sgn}(\sin(2\pi ft))$ | $2A/\pi\cdot\sum(\sin(n\pi/2)/n\cdot\delta(\omega-nf))$ |
| Sawtooth | $A\cdot 2(ft-\lfloor ft+0.5\rfloor)$ | Complex with harmonics at $n\cdot f$ |
| Exponential | $A\cdot e^{-bt}$ | $A/(b+j\omega)$ |
| Gaussian | $A\cdot e^{-(t-b)^2/2\sigma^2}$ | $A\cdot e^{-\omega^2\sigma^2/2-j\omega b}$ |
| Step | $A\cdot u(t-b)$ | $A\cdot e^{-j\omega b}/(j\omega)$ |
| Impulse | $A\cdot\delta(t-b)$ | $A\cdot e^{-j\omega b}$ |
| Damped Sine | $A\cdot e^{-bt}\sin(2\pi ft)$ | Complex with peak at $\omega=f$ |

#### Custom Formula Processing
For custom formulas, we implement a formula parser that:
1. Detects harmonic patterns like $A\cdot\sin(n\cdot\omega\cdot t)$
2. Supports multiple terms and arbitrary expressions
3. Uses safe evaluation with NumPy functions

### 2. Laplace Transform Calculator

The Laplace Transform extends the Fourier Transform to complex frequencies, allowing analysis of transient and steady-state behavior.

#### Mathematical Definition
For a function $f(t)$, the Laplace Transform $L\{f(t)\}$ is defined as:

$$ L\{f(t)\} = \int_{0}^{\infty} f(t) e^{-st} dt $$

where $s = \sigma + j\omega$ is a complex number.

#### Computational Implementation
Since the Laplace Transform involves integration over an infinite interval, we use numerical methods:

1. For standard functions, we implement the analytical solutions
2. For complex functions, we use numerical integration with the trapezoidal rule
3. We evaluate along the imaginary axis $(s = j\omega)$ to generate frequency responses

```
# Calculate the Laplace transform numerically
for i, s_imag in enumerate(s_values):
    s = complex(0.1, s_imag)  # Small real part for stability
    integrand = y * np.exp(-s * t)
    result = np.trapz(integrand, t)
    magnitude[i] = abs(result)
    phase[i] = np.angle(result, deg=True)
```

#### Transform Pairs Implementation
We implement analytical solutions for common functions:

| Function | Time Domain | Laplace Transform |
|----------|-------------|------------------|
| Sine | $A\cdot\sin(\omega t)$ | $A\cdot\omega/(s^2+\omega^2)$ |
| Square | Square wave | $A\cdot\tanh(sT/2)/s$ |
| Exponential | $A\cdot e^{-bt}$ | $A/(s+b)$ |
| Step | $A\cdot u(t-b)$ | $A\cdot e^{-bs}/s$ |
| Impulse | $A\cdot\delta(t-b)$ | $A\cdot e^{-bs}$ |
| Damped Sine | $A\cdot e^{-bt}\sin(\omega t)$ | $A\cdot\omega/((s+b)^2+\omega^2)$ |

#### Numerical Handling
For numerical stability, we implement techniques such as:
- Adding a small real part to $s$ $(s = 0.1 + j\omega)$
- Limiting exponents to prevent overflow
- Adding realistic frequency roll-off factors
- Using clipping for functions that might cause numerical issues

### 3. Z-Transform Calculator

The Z-Transform is the discrete equivalent of the Laplace Transform, used for analyzing discrete-time signals and systems.

#### Mathematical Definition
For a discrete sequence $x[n]$, the Z-Transform $X(z)$ is defined as:

$$ X(z) = \sum_{n=0}^{\infty} x[n]z^{-n} $$

where $z$ is a complex variable.

#### Computational Implementation
We compute the Z-Transform in two main ways:

1. For frequency response (DTFT equivalent), we evaluate the Z-Transform around the unit circle:
   ```
   # Z-points on the unit circle: z = e^(jω)
   z = np.exp(1j * omega)
   
   # Evaluate Z-transform using vectorization
   for n in range(len(y)):
       z_transform += y[n] * z**(-n)
   ```

2. For pole-zero analysis, we use the analytical expressions for common sequences

#### Sequence Types and Their Z-Transforms
Our implementation includes the following discrete sequences:

| Sequence | Time Domain | Z-Transform | ROC |
|----------|-------------|-------------|-----|
| Unit Step | $u[n]$ | $z/(z-1)$ | $\|z\| > 1$ |
| Unit Impulse | $\delta[n]$ | $1$ | All z except $z=0$ |
| Exponential | $a\cdot r^n$ | $a\cdot z/(z-r)$ | $\|z\| > \|r\|$ |
| Sinusoidal | $a\cdot\sin(\omega n)$ | Complex with poles at $e^{\pm j\omega}$ | $\|z\| > 1$ |
| Damped Sine | $a\cdot r^n\cdot\sin(\omega n)$ | Complex with poles at $re^{\pm j\omega}$ | $\|z\| > \|r\|$ |
| First-Difference | $x[n]-x[n-1]$ | $(1-z^{-1})\cdot X(z)$ | Depends on $X(z)$ |
| Moving Average | MA(M) | $(1-z^{-M})/(M(1-z^{-1}))$ | $\|z\| > 0$, $z\neq 1$ |

#### Pole-Zero Analysis
For Z-Transform visualization, we calculate and plot:

1. Magnitude and phase responses evaluated on the unit circle
2. Poles and zeros in the complex plane
3. Region of Convergence (ROC) for different sequences

```
# For Exponential Sequence
if function_type == "Exponential Sequence":
    # Z{a*r^n} = a/(1 - r*z^(-1)) for |z| > |r|
    # Pole at z = r
    poles = [{"x": float(decay_factor), "y": 0.0}]
```

#### Wavelet Transform Implementation
As an extension to traditional transforms, we also implement the Wavelet Transform:

1. Using PyWavelets library when available:
   ```
   # Continuous Wavelet Transform
   widths = np.arange(1, min(128, len(y)//2))
   cwtmatr, freqs = pywt.cwt(y, widths, 'morl')
   ```

2. Providing a fallback implementation using STFT when PyWavelets is unavailable

#### Hilbert Transform Implementation
The Hilbert Transform is used to determine the analytic signal, which provides instantaneous amplitude and phase information:

```
# Calculate the analytic signal using Hilbert transform
analytic_signal = signal.hilbert(y)

# Extract amplitude envelope and instantaneous phase
amplitude_envelope = np.abs(analytic_signal)
instantaneous_phase = np.unwrap(np.angle(analytic_signal))
```

### Performance Optimizations

The calculators use several techniques to optimize performance:

1. Multithreading with concurrent.futures and QThreadPool
2. Vectorization using NumPy for efficient calculations
3. Pre-calculated analytical solutions for common functions
4. Memory optimization for large arrays
5. Caching and reuse of computational results where possible
6. Customizable sample points to balance precision and performance

### Numerical Stability Techniques

To ensure numerical stability across various functions:

1. Adding small real parts to complex variables $(s = 0.1 + j\omega)$
2. Exponent limiting to prevent overflow in exponential functions
3. Frequency roll-off factors for realistic modeling
4. Exception handling for numerical edge cases
5. Frequency range adaptation based on signal characteristics
6. Clipping for functions with potential overflows
