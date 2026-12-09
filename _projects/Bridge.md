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

Design Parameter | Specified Value |
| --- | --- |
| Bridge span | 12 m |
| Bridge width | 2 m |
| Truss height | 2–3 m |
| Total pedestrian load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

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