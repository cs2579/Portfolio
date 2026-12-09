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
image: /assets/images/final_bridge.jpeg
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

The Pratt truss consists of 21 structural members, with a total combined member length of 46.97 meters per truss.

I began by constructing a free-body diagram and applying the equilibrium equations to determine the external support reactions.

![Pratt truss free-body diagram]({{ "/assets/images/Pratt-1.jpeg" | relative_url }})

*Figure 1. Pratt truss geometry, loading conditions, and support reaction calculations.*

Using the method of joints, I determined the internal axial force in each member and classified each member as being in tension or compression.

![Pratt truss method of joints]({{ "/assets/images/Pratt-2.jpeg" | relative_url }})

*Figure 2. Internal member force calculations for the Pratt truss.*
### Warren Truss

The Warren truss consists of 11 structural members with a total combined member length of 36.97 meters per truss.

The Warren configuration reduces the number of structural members and total material length compared with the Pratt design.

![Warren truss free-body diagram]({{ "/assets/images/Warren-new.jpeg" | relative_url }})

*Figure 3. Warren truss geometry and external support reactions.*

I applied the same equilibrium equations and method of joints to determine the internal member forces.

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

The aluminum Warren truss had the lowest mass. So, I selected this configuration for further deflection and self-weight analysis.

## Cross-section Geometry
I decided to do with a square cross-section with a side length of 14.5 mm. A square geometry gives relatively good resistance against bending while. As the beam is thin a more complex shape could lead to parts breaking earlier than intended.  

## Deflection Analysis

The unit-load method was used to determine the vertical displacement.

![Unit-load method calculations]({{ "/assets/images/unit_method.jpeg" | relative_url }})

*Figure 7. Virtual loading conditions and internal member force calculations.*

The vertical deflection was then calculated:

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

*Figure 8. Initial vertical deflection calculations.*

$$
\delta_F = 14.70 \text{ mm}
$$

The initial deflection was below the maximum allowable vertical deflection of 25 mm.

I then added the self weight of the members.
$$
W_i = \rho A_i L_i g
$$

Half of each member's weight was distributed to each of its connecting joints. The support reactions and internal member forces were then recalculated.

![Warren truss self-weight analysis]({{ "/assets/images/Warren_selfweight.jpeg" | relative_url }})

*Figure 9. Updated joint loading conditions and internal member forces.*

### Deflection Including Self-Weight

![Deflection including structural self-weight]({{ "/assets/images/deflection-2.jpeg" | relative_url }})

*Figure 10. Updated vertical deflection calculations incorporating pedestrian loading and structural self-weight.*

The inclusion of structural self-weight increased the vertical deflection at joint F from 14.70 mm to 14.9 mm.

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
FS = \frac{(95)(210.5)}{10100}
$$

$$
FS = 1.96
$$

Although the initial design satisfied the deflection requirement at joint F, the inclusion of self-weight reduced the yielding factor of safety below the required minimum of 2.0.

## Design Iteration and Optimization

To address this limitation, I increased the cross-sectional area from 210.5 mm² to 220 mm².

This required recalculating the structural mass, member self-weight, support reactions, internal member forces, and vertical deflection.

![Revised Warren truss self-weight calculations]({{ "/assets/images/warren-selfweight_newarea.jpeg" | relative_url }})

*Figure 11. Revised structural analysis using a cross-section area of 220 mm².*

### Final Deflection Analysis

![Final deflection calculations]({{ "/assets/images/deflection-3.jpeg" | relative_url }})

*Figure 12. Final vertical deflection calculations following cross-sectional area optimization.*

The revised design produced a vertical deflection at joint F of:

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

## Final Results and Recomandation

![Final Warren truss bridge design]({{ "/assets/images/final_bridge.jpeg" | relative_url }})

*Figure 13. Final optimized aluminum Warren truss bridge design.*

I recomend an aluminum Warren truss with 3 equal segments spanning 12 meters with a height of 2 meters. The members should have a square cross-section of 220 mm^2. Including the weight of each member the bridge meets the factor of saftey requirment of 2 and does not exceed 25mm of displacment. The final weight is 44.08 kg. 


[Download Structural Calculations (PDF)]({{ "/assets/images/statics-calcs.pdf" | relative_url }})