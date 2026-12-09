---
layout: project
title: Pedestrian Truss Bridge Design and Optimization
description: Structural analysis and optimization of a pedestrian bridge through truss geometry comparison, material selection, and iterative engineering design.
technologies:
  - Structural Analysis
  - Engineering Statics
  - Method of Joints
  - Material Selection
  - Engineering Design
featured: true
#image: /assets/images/truss-bridge.jpg
imagealt: Engineering schematic of a Warren truss pedestrian bridge
---

## Project Overview
 I designed and evaluated a pedestrian truss bridge spanning 12 meters. The objective was to minimize structural mass while satisfying specified loading, factor of safety, and vertical deflection requirements.
## Design Requirements

Design Parameter | Specified Value
--- | ---
Bridge span | 12 m
Bridge width | 2 m
Truss height | 2–3 m
Total pedestrian load | 30 kN
Minimum factor of safety | 2.0
Maximum vertical deflection | 25 mm
Support conditions | Pin and roller
Structural configuration | Planar, pin-jointed truss

## Initial Design Concepts
The inital designs were a Pratt and Warren truss each 12m in length and with a height of 2m.
The Pratt truss has 6 segments while the Warren truss used 3. 

### Pratt Truss

The Pratt truss consists of 21 structural members, including horizontal, vertical, and diagonal members, with a total combined member length of 46.97 meters per truss.

I began by constructing a free-body diagram and applying the equilibrium equations to determine the external support reactions.

![Pratt truss free-body diagram]({{ "/assets/images/Pratt-1.jpg" | relative_url }})

*Figure 1. Pratt truss geometry, loading conditions, and support reaction calculations.*

Using the method of joints, I determined the internal axial force in each member and classified each member as being in tension or compression.

![Pratt truss method of joints]({{ "/assets/images/Pratt-2.jpeg" | relative_url }})

*Figure 2. Internal member force calculations for the Pratt truss.*
### Warren Truss

The Warren truss consists of 11 structural members arranged in a series of triangular configurations, with a total combined member length of 36.97 meters per truss.

The Warren configuration reduces the number of structural members and total material length compared with the Pratt design.

![Warren truss free-body diagram]({{ "/assets/images/Warren-1.jpeg" | relative_url }})

*Figure 3. Warren truss geometry and external support reactions.*

I applied the same equilibrium equations and method of joints to determine the internal member forces under identical pedestrian loading conditions.

![Warren truss method of joints]({{ "/assets/images/Warren-2.jpeg" | relative_url }})

*Figure 4. Internal member force calculations for the Warren truss.*

## Material Selection and Structural Mass

I evaluated steel and aluminum as potential construction materials based on their yield strength, density, and required cross-sectional area.

| Material Property | Steel | Aluminum |
|---|---:|---:|
| Yield strength (MPa) | 250 | 95 |
| Density (kg/m³) | 7860 | 2710 |

The minimum cross-sectional area was determined using the maximum internal member force and the required factor of safety of 2.0.

$$
A_{\min} = \frac{F_{\max}(FS)}{\sigma_{\text{yield}}}
$$

### Pratt Truss Material Analysis

![Pratt truss material and area calculations]({{ "/assets/images/Pratt_area.jpeg" | relative_url }})

*Figure 5. Minimum cross-sectional area and structural mass calculations for the Pratt truss.*

### Warren Truss Material Analysis

![Warren truss material and area calculations]({{ "/assets/images/Warren_area.jpeg" | relative_url }})

*Figure 6. Minimum cross-sectional area and structural mass calculations for the Warren truss.*

### Preliminary Structural Mass Comparison

| Design | Material | Cross-Sectional Area (mm²) | Total Mass (kg) |
|---|---|---:|---:|
| Pratt | Steel | 90 | 66.45 |
| Pratt | Aluminum | 236.8 | 60.28 |
| Warren | Steel | 80 | 46.49 |
| Warren | Aluminum | 210.5 | 42.18 |

The aluminum Warren truss exhibited the lowest preliminary structural mass. Consequently, I selected this configuration for further deflection and self-weight analysis.

## Deflection Analysis

The unit-load method was used to determine the vertical displacement at the central upper joint, F, of the aluminum Warren truss.

A virtual downward unit load was applied at joint F, and the method of joints was used to determine the corresponding virtual internal member forces.

![Unit-load method calculations]({{ "/assets/images/unit_method.jpeg" | relative_url }})

*Figure 7. Virtual loading conditions and internal member force calculations.*

The vertical deflection was calculated using the principle of virtual work:

$$
\delta_F = \sum_{i=1}^{11}\frac{N_i n_i L_i}{A_i E_i}
$$

Where:

- $N_i$ = Actual internal member force
- $n_i$ = Normalized virtual member force
- $L_i$ = Member length
- $A_i$ = Cross-sectional area
- $E_i$ = Young's modulus

### Initial Deflection

Using an initial cross-sectional area of 210.5 mm² and a Young's modulus of 70 GPa, I calculated the vertical deflection under pedestrian loading.

![Initial deflection calculations]({{ "/assets/images/deflection-1.jpeg" | relative_url }})

*Figure 8. Initial vertical deflection calculations excluding structural self-weight.*

$$
\delta_F = 14.70 \text{ mm}
$$

The initial deflection was below the maximum allowable vertical deflection of 25 mm.

To improve the accuracy of the structural model, I incorporated the weight of each structural member into the external loading conditions.

The weight of each member was calculated using its material density, cross-sectional area, and length.

$$
W_i = \rho A_i L_i g
$$

Half of each member's weight was distributed to each of its connecting joints. The support reactions and internal member forces were then recalculated.

![Warren truss self-weight analysis]({{ "/assets/images/Warren_selfweight.jpeg" | relative_url }})

*Figure 9. Updated joint loading conditions and internal member forces accounting for structural self-weight.*

### Deflection Including Self-Weight

![Deflection including structural self-weight]({{ "/assets/images/deflection-2.jpeg" | relative_url }})

*Figure 10. Updated vertical deflection calculations incorporating pedestrian loading and structural self-weight.*

The inclusion of structural self-weight increased the vertical deflection at joint F from approximately 14.70 mm to 14.92 mm.

## Factor of Safety Analysis

Following the inclusion of structural self-weight, I reevaluated the factor of safety using the maximum internal member force.

$$
FS = \frac{\sigma_{\text{yield}}}{\sigma_{\max}}
$$

Substituting the axial stress equation:

$$
FS = \frac{\sigma_{\text{yield}}A}{F_{\max}}
$$

For the initial cross-sectional area of 210.5 mm²:

$$
FS = \frac{(95)(210.5)}{10160.77}
$$

$$
FS = 1.968
$$

Although the initial design satisfied the deflection requirement at joint F, the inclusion of structural self-weight reduced the yielding factor of safety below the required minimum of 2.0.

## Design Iteration and Optimization

To address this limitation, I increased the cross-sectional area from 210.5 mm² to 220 mm².

This required recalculating the structural mass, member self-weight, support reactions, internal member forces, and vertical deflection.

![Revised Warren truss self-weight calculations]({{ "/assets/images/warren-selfweight.jpeg" | relative_url }})

*Figure 11. Revised structural analysis using a cross-sectional area of 220 mm².*

### Final Deflection Analysis

![Final deflection calculations]({{ "/assets/images/deflection-3.jpeg" | relative_url }})

*Figure 12. Final vertical deflection calculations following cross-sectional area optimization.*

The revised design produced a vertical deflection at joint F of approximately:

$$
\delta_F = 14.29 \text{ mm}
$$

The revised yielding factor of safety was calculated as:

$$
FS = \frac{(95)(220)}{10168.02}
$$

$$
FS = 2.055
$$

The revised design satisfied both the yielding factor of safety requirement and the vertical deflection limit at joint F.

6. Final results
## Final Results and Performance Comparison

The following table summarizes the performance of the aluminum Warren truss throughout the iterative design process.

| Performance Parameter | Initial Design | Revised Design |
|---|---:|---:|
| Cross-sectional area (mm²) | 210.5 | 220 |
| Total structural mass (kg) | 42.18 | 44.08 |
| Maximum internal force (kN) | 10.161 | 10.168 |
| Maximum axial stress (MPa) | 48.27 | 46.22 |
| Yielding factor of safety | 1.968 | 2.055 |
| Vertical deflection at F (mm) | 14.92 | 14.29 |
| Yielding requirement | Fail | Pass |
| Deflection requirement at F | Pass | Pass |

Increasing the cross-sectional area by approximately 4.51% allowed the design to satisfy the yielding requirement while reducing vertical deflection and maintaining a relatively low structural mass.

Additional verification of compression member buckling and cross-sectional geometry is necessary before establishing the overall structural safety of the bridge.
## Structural Analysis

### Assumptions and Load Distribution

### Free-Body Diagrams

### Support Reaction Calculations

### Method of Joints

### Pratt Truss Internal Member Forces

### Warren Truss Internal Member Forces

## Material Selection and Structural Mass

### Steel and Aluminum Material Properties

### Minimum Cross-Sectional Area

### Structural Mass Comparison

### Preliminary Design Selection

## Deflection Analysis

### Unit-Load Method

### Virtual Internal Member Forces

### Initial Deflection Calculations

## Self-Weight Analysis

### Member Weight Calculations

### Updated Joint Load Distribution

### Updated Support Reactions

### Updated Internal Member Forces

### Deflection Including Self-Weight

## Factor of Safety Analysis

### Maximum Axial Stress

### Initial Factor of Safety

## Design Iteration and Optimization

### Revised Cross-Sectional Area

### Updated Structural Mass

### Revised Internal Member Forces

### Revised Deflection Analysis

### Final Yielding Factor of Safety

## Cross-Sectional Geometry and Structural Stability

### Member Dimensions

### Static Determinacy and Rigidity

### Compression Member Buckling

## Sample Engineering Calculations

### 1. Support Reactions

### 2. Internal Member Forces

### 3. Minimum Cross-Sectional Area

### 4. Structural Mass

### 5. Self-Weight Distribution

### 6. Vertical Deflection

### 7. Factor of Safety

## Final Results and Performance Comparison

## Final Engineering Design

### Dimensioned Engineering Drawing

### Final Design Specifications

## Engineering Implications

### Structural Efficiency

### Material and Weight Optimization

### Structural Safety and Design Limitations

## Conclusion

## Supporting Calculations

[Download Structural Calculations (PDF)]({{ "/assets/images/statics-calcs.pdf" | relative_url }})