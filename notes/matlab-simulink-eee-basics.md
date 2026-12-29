# Beginner Notes: MATLAB & Simulink Basics for EEE

> **Execution Notice:** MATLAB and Simulink are **not installed** on this computer. The code snippets below are **untested reference notes** written for learning only. Do not report them as executed outputs until you actually run them in MATLAB Online or GNU Octave.

## 1. What are MATLAB and Simulink?
- **MATLAB** (Matrix Laboratory) is a computing environment widely used in EEE for matrix math, circuit calculations, signal plotting, and data analysis.
- **Simulink** is a graphical block-diagram tool built on MATLAB for modelling and simulating dynamic systems (such as RC circuits, DC motors, rectifiers, and control loops) without writing every differential equation manually.

## 2. Basic MATLAB Concepts
- **Command Window:** Type a single command and press Enter to evaluate immediately.
- **Variables:** Store numbers or arrays without declaring types explicitly.
- **Semicolon (`;`):** Suppresses printing the result in the Command Window.
- **Vectors / Matrices:** Row vector `[1 2 3]`, column vector `[1; 2; 3]`, element-wise operations use a dot (`.*`, `./`, `.^`).

### Reference Example (NOT YET EXECUTED): Ohm's Law & DC Power
```matlab
% Ohm's Law calculation (reference example - untested locally)
voltage = 12;            % Volts (V)
resistance = 4;          % Ohms (Ohm)
current = voltage / resistance;   % Amperes (A)
power = voltage * current;        % Watts (W)
```

### Reference Example (NOT YET EXECUTED): Plotting a Sinusoidal AC Voltage
```matlab
% 50 Hz sinusoidal voltage waveform (reference example - untested locally)
t = 0:0.0005:0.04;       % 0 to 40 ms (2 cycles at 50 Hz)
Vm = 230 * sqrt(2);      % Peak voltage for 230 V RMS
v = Vm * sin(2 * pi * 50 * t);
plot(t, v);
xlabel('Time (s)');
ylabel('Voltage (V)');
title('50 Hz AC Supply Waveform');
grid on;
```

## 3. Simulink Core Concept
A basic Simulink model connects three types of blocks with signal arrows:
1. **Source** (e.g., Sine Wave, DC Voltage Source, Step)
2. **System / Processing** (e.g., Transfer Function, Gain, Integrator, Resistor/Capacitor)
3. **Sink** (e.g., Scope, Display)

## 4. Available Alternatives (No Local License)
- **MATLAB Online (MathWorks):** Browser-based MATLAB (free basic tier or BIT campus/student license if provided by college).
- **GNU Octave:** Free open-source desktop software compatible with many basic MATLAB `.m` scripts (does not include Simulink).
