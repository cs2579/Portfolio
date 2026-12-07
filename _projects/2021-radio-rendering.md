---
layout: project
title: Automotive Air-Conditioning System Redesign
description: Thermodynamic analysis of converting an automotive refrigeration system from R-134a to R-1234yf.
technologies:
  - Thermodynamic Analysis
  - Vapor-Compression Refrigeration
  - Engineering Design
featured: true
image: /assets/images/refrigeration-cycle.jpg
imagealt: Schematic of an automotive vapor-compression refrigeration system
---

## Project Overview

As part of MAE 2210: Thermodynamics at Cornell University, I evaluated the redesign of an automobile air-conditioning system through the replacement of R-134a with R-1234yf.

The objective was to determine how changing the refrigerant affects system performance and component design while maintaining the same cooling capacity and operating temperatures.

This project applied thermodynamic property tables, conservation of energy, compressor isentropic efficiency, and refrigeration cycle analysis to a practical engineering problem.

## Design Requirements

Both refrigeration systems were evaluated under identical operating conditions to isolate the effects of changing the refrigerant.

| Design Parameter | Specified Value |
|---|---:|
| Cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |

The system was modeled as a conventional vapor-compression refrigeration cycle consisting of four primary components:

- Compressor
- Condenser
- Expansion valve
- Evaporator

![Vapor-compression refrigeration cycle]({{ "/assets/images/refrigeration-cycle.jpg" | relative_url }})

## Thermodynamic Analysis

I began by determining the saturation pressures of R-1234yf at the specified evaporator and condenser temperatures. Using refrigerant-specific property tables, I then calculated the thermodynamic properties at each state throughout the refrigeration cycle.

The analysis involved:

- Determining refrigerant enthalpy, entropy, and specific volume.
- Calculating vapor quality following isenthalpic expansion.
- Evaluating ideal and actual compressor discharge conditions.
- Applying conservation of energy to determine system performance.
- Comparing compressor displacement requirements.

The calculated state properties were subsequently used to determine the required refrigerant mass flow rate, compressor power, coefficient of performance, and condenser heat rejection.
## R-1234yf Thermodynamic State Properties

Using the R-1234yf refrigerant property tables, I determined the thermodynamic properties at each state of the vapor-compression refrigeration cycle. An additional theoretical state, State 2s, was evaluated to account for the compressor's isentropic efficiency of 75%.

| Property | State 1 | State 2s | State 2 | State 3 | State 4 |
|---|---:|---:|---:|---:|---:|
| Pressure (bar) | 3.73 | 13.02 | 13.02 | 13.02 | 3.73 |
| Temperature (°C) | 5 | 50 | >50 | 50 | 5 |
| Phase | Saturated vapor | Two-phase mixture | Superheated vapor | Saturated liquid | Two-phase mixture |
| Enthalpy (kJ/kg) | 366.52 | 388.59 | 395.94 | 269.85 | 269.85 |
| Entropy (kJ/kg·K) | 1.5987 | 1.5987 | — | — | — |
| Specific volume (m³/kg) | 0.0482 | — | — | — | — |
| Vapor quality | 1.000 | 0.9722 | N/A | 0.000 | 0.3959 |

### Refrigeration Cycle Processes

- **State 1 → State 2: Compression.** The refrigerant enters the compressor as saturated vapor and is compressed to the condenser pressure. The actual discharge enthalpy is determined using the specified compressor isentropic efficiency.
- **State 2 → State 3: Condensation.** The refrigerant rejects heat at constant pressure, leaving the condenser as saturated liquid.
- **State 3 → State 4: Expansion.** The refrigerant passes through an isenthalpic expansion valve, reducing its pressure and producing a liquid-vapor mixture.
- **State 4 → State 1: Evaporation.** The refrigerant absorbs heat at constant pressure, providing the required cooling capacity of 6.50 kW.

These thermodynamic state properties formed the basis for calculating the refrigeration effect, required mass flow rate, compressor power, coefficient of performance, and component sizing requirements.
## Sample Engineering Calculations

The following calculations demonstrate how the thermodynamic state properties were used to evaluate the performance of the redesigned R-1234yf refrigeration system.

### 1. Compressor Pressure Ratio

The compressor pressure ratio was calculated using the saturation pressures at the condenser and evaporator temperatures.

$$
r_p = \frac{P_2}{P_1}
$$

$$
r_p = \frac{13.02}{3.73} = 3.49
$$

Compared with the original R-134a pressure ratio of 3.64, the redesigned system operates at a slightly lower pressure ratio.

### 2. Actual Compressor Discharge Enthalpy

Using the specified compressor isentropic efficiency of 75%, the actual discharge enthalpy was calculated.

$$
\eta_c = \frac{h_{2s}-h_1}{h_2-h_1}
$$

Rearranging:

$$
h_2 = h_1 + \frac{h_{2s}-h_1}{\eta_c}
$$

$$
h_2 = 366.52 + \frac{388.59-366.52}{0.75}
$$

$$
h_2 = 395.95 \text{ kJ/kg}
$$

### 3. Refrigeration Effect

The refrigeration effect represents the heat absorbed per unit mass of refrigerant in the evaporator.

$$
q_e = h_1-h_4
$$

$$
q_e = 366.52-269.85
$$

$$
q_e = 96.67 \text{ kJ/kg}
$$

### 4. Required Refrigerant Mass Flow Rate

To maintain the specified cooling capacity of 6.50 kW, the required refrigerant mass flow rate was determined using an energy balance across the evaporator.

$$
\dot{m} = \frac{\dot{Q}_e}{h_1-h_4}
$$

$$
\dot{m} = \frac{6.50}{96.67}
$$

$$
\dot{m} = 0.06724 \text{ kg/s}
$$

This represents an approximately 33.65% increase in refrigerant mass flow compared with the original R-134a system.

### 5. Compressor Power

The required compressor power was determined using the steady-state energy balance.

$$
\dot{W}_c = \dot{m}(h_2-h_1)
$$

$$
\dot{W}_c = 0.06724(395.95-366.52)
$$

$$
\dot{W}_c \approx 1.98 \text{ kW}
$$

### 6. Coefficient of Performance

The refrigeration coefficient of performance measures the cooling provided relative to the required compressor power.

$$
COP_R = \frac{\dot{Q}_e}{\dot{W}_c}
$$

$$
COP_R = \frac{6.50}{1.9784}
$$

$$
COP_R \approx 3.29
$$

The redesigned system exhibits a lower coefficient of performance than the original R-134a system.

### 7. Condenser Heat Rejection

Applying conservation of energy to the entire refrigeration cycle:

$$
\dot{Q}_c = \dot{Q}_e+\dot{W}_c
$$

$$
\dot{Q}_c = 6.50+1.9784
$$

$$
\dot{Q}_c \approx 8.48 \text{ kW}
$$

### 8. Compressor Displacement Requirements

The compressor inlet volumetric flow rate was calculated using the refrigerant's specific volume.

$$
\dot{V}_1 = \dot{m}v_1
$$

$$
\dot{V}_1 = (0.06724)(0.0482)
$$

$$
\dot{V}_1 = 0.003241 \text{ m}^3/\text{s}
$$

Converting to cubic meters per hour:

$$
\dot{V}_1 \approx 11.67 \text{ m}^3/\text{h}
$$

Assuming constant compressor speed and volumetric efficiency:

$$
\frac{V_{d,yf}}{V_{d,134a}} =
\frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}}
$$

$$
\frac{V_{d,yf}}{V_{d,134a}} =
\frac{11.67}{10.19} = 1.145
$$

Therefore, the redesigned system requires an approximately **14.5% increase in compressor displacement** to maintain the original cooling capacity.

## Results and Performance Comparison

The following table summarizes the calculated performance of the redesigned system relative to the original R-134a system.

| Performance Parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator pressure (bar) | 3.626 | 3.73 | +2.87% |
| Condenser pressure (bar) | 13.189 | 13.02 | -1.28% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor power (kW) | 1.79 | 1.9784 | +10.52% |
| Coefficient of performance | 3.63 | 3.2855 | -9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |
| Inlet volumetric flow (m³/h) | 10.19 | 11.67 | +14.50% |
| Relative compressor displacement | 1.00 | 1.145 | +14.50% |

## Engineering Implications

### Compressor Design

The conversion to R-1234yf resulted in an approximately 33.65% increase in the required refrigerant mass flow rate.

Assuming constant compressor speed and volumetric efficiency, the compressor displacement would need to increase by approximately 14.5% to maintain the original cooling capacity.

### Expansion Valve

The increased refrigerant mass flow rate and altered operating pressures suggest that the expansion valve may require resizing or recalibration to accommodate the replacement refrigerant.

### Energy Efficiency

Although the redesigned system maintained the required cooling capacity of 6.50 kW, compressor power increased by approximately 10.52%, while the coefficient of performance decreased by 9.49%.

These results demonstrate a trade-off between refrigerant selection and system energy efficiency under the specified operating conditions.

### Condenser Performance

The condenser heat-rejection requirement increased by approximately 2.27%, indicating that the redesigned system must accommodate a slightly greater thermal load.

## Conclusion

This project demonstrated that replacing a refrigerant in an existing refrigeration system is not necessarily a straightforward substitution. Differences in thermodynamic properties can significantly affect refrigerant mass flow, compressor sizing, energy consumption, and overall system performance.

Through this analysis, I developed a stronger understanding of vapor-compression refrigeration cycles, thermodynamic property evaluation, and the relationship between theoretical calculations and practical engineering design decisions.

## Supporting Calculations

[View full thermodynamic calculations]({{ "/assets/assets/images/thermo-calcs.pdf" | relative_url }})