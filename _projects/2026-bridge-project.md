---
layout: project
title: Lightweight Pedestrian Bridge Design
description: A design of a pedestrian bridge spanning 12m, optimized for minimum weight while fulfilling deflection and strength limits. 
technologies:
  - Statics and Mechanics of Materials
  - Truss and Structural Analysis 
featured: true   # change to true to always show this project on your home page
math: true
image: /assets/images/function-graph.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

## Executive Summary

I designed and analyzed a lightweight pedestrian bridge that spanned a 12-meter gorge. I developed a symmetrical truss configuration and evaluated structural performance under a 30 kN distributed pedestrian load. This required me to apply principles of static equilibrium and mechanics of materials to determine internal member forces, select appropriate materials and cross-sectional geometries, and verify factor of safety and maximum allowable deflection using the unit-load method. As a result, I optimized the structural design to minimize overall material usage and weight while satisfying engineering safety and performance requirements. 


## 1. Design Specifications


| Parameter | Requirement |
|:----------|:------------|
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

- The deck would hang below the trusses. 
- FS of 2 would apply for yielding for every member, as well as buckling for the members in compression.
- Joints are frictionless pins. 
- Self-weight is shared equally at the ends. 


## 2. Proposed Truss Geometry

First, I had to narrow down the truss types. To do this, I referred  From the specifications given, I was able to rule out a few truss forms before starting:

| Truss Type | Why it was dropped |
| --- | --- |
| Bowstring, lenticular | The brief required straight member. These included curved chords. |
| Lattice, double-intersection | The truss was statically indeterminate. Cannot determine forces from only equilibrium |
| Baltimore, Pennsylvania, K-truss | Had many extra panels which only benefit layouts spanning more than 12m |

This left me with four parallel-chord layouts: Pratt, Howe, Parker, and Warren. 

Pratt
- Diagonals are parallel, sloping down towards the center of the structure
- Vertical members are in compression, whilst diagonal members are in tension
PRATT TRUSS

Howe
- Similar to Pratt. Diagonals are parallel, but slop up towards the center of the structure
- Diagonal members are in compression, whilst vertical members are in compression
HOWE TRUSS

Warren
- Equilateral triangles with no vertical members 
- Compression and tension alternate between members
WARREN TRUSS

Parker
- A Pratt design with the top joints raised towards the midpoint.
- Diagonals are in tension, whilst verticals are lightly compressed
PARKER TRUSS

The biggest differentiation between the four types were which members were in compression. Each of these trusses act as a simply supported beam, where the top chord is squeezed while the bottom chord is stretched. 

This is significant because when looking at the loads, members under tension need to only avoid yielding, while a member in compression must also avoid buckling. From Euler's formula:
 
$$P_{cr} = \frac{\pi^2 E I}{L^2}$$

This shows that when the length is doubled, the buckling load cuts to a quarter. This means that an optimal layout would keep the longer members in tension while keeping compression to a minimum. 

I decided to choose the **Parker** truss design:
1. Similar to the Pratt truss, the diagonals stay in tension.
2. The slope in the top chord carries a part of the shear close to its supports, which would reduce the compression in the verticals. 
3. As the ends are able to stay at the 2.0m minimum, the end posts (longest compression components) are kept as short as possible. 

**Panel Considerations**

The next step was to determine the optimal number of panels in order to minimize the overall weight of the structure. The panel count determines the length of each member, as well as how many members there are. I compared the Parker design for 4, 6, and 8 panels, and computed an approximate mass the same (m = ρ x A x L) for each member. 

| Panels | Panel length | Members | Joints | Mass |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | 3.0 m | 13 | 8 | 56.3 kg |
| **6** | **2.0 m** | **21** | **12** | **55.3 kg** |
| 8 | 1.5 m | 29 | 16 | 62.0 kg |

After calculating the values in the table above, I was able to conclude with 6 panels as it minimized the overall mass of the trusses. 

ADD DIMENSIONED ENGINEERING DRAWING 

## Free Body Diagrams

**Whole Structure**

WHOLE FBD


Moment about A:

$$\sum M_{A} = 0:$$

$$12\,G_{y} = 2.5\,(2+4+6+8+10) + 1.25\,(12) = 90$$

$$G_{y} = 7.50 \text{ kN}$$
 
Y-Axis:

$$\sum F_y = 0:$$

$$A_{y} = 15 - 7.5 = 7.50 \text{ kN}$$

X-Axis:

$$\sum F_x = 0:$$

$$A_{x} = 0$$

## Complete Member-Force Analysis

By symmetry, the right half of the truss mirrors the left. Solving for the left joints: 

Joint A



Joint B

Joint H

Joint C

Joint I

Joint D

**Member Force Summary**

| Member(s) | Length (m) | Force (kN) | T / C |
| --- | --- | --- | --- |
| AB, FG | 2.000 | 6.250 | T |
| BC, EF | 2.000 | 6.250 | T |
| CD, DE | 2.000 | 9.302 | T |
| HI, KL | 2.006 | 9.328 | C |
| IJ, JK | 2.000 | 10.465 | C |
| AH, GL | 2.828 | 8.839 | C |
| BH, FL | 2.000 | 2.500 | T |
| CI, EK | 2.150 | 0.552 | C |
| DJ | 2.150 | 0 | — |
| HC, LE | 2.828 | 4.317 | T |
| ID, KD | 2.936 | 1.707 | T |

## Material and Cross-Section Selection Justification With Stress Analysis

For my material considerations, I compared both 6061-T6 Aluminum and A36 Steel (Structural Steel) and their respective properties:

| Property | 6061-T6 aluminum | A36 steel |
| --- | --- | --- |
| Elastic modulus E | 68.9 GPa | 200 GPa |
| Yield strength σ<sub>y</sub> | 276 MPa | 250 MPa |
| Density ρ | 2700 kg/m³ | 7850 kg/m³ |
| Strength per mass, σ<sub>y</sub>/ρ | **102 kN·m/kg** | 32 kN·m/kg |
| Buckling efficiency, √E/ρ | **97** | 57 |
| Stiffness per mass, E/ρ | 25.5 MN·m/kg | 25.5 MN·m/kg |

From the properties, I chose 6061-T6 Aluminium. For the same mass, it is >3x stronger and about 1.7x more efficient than steel with equal stiffness. Additionally, it machines and welds well, and has high corrosion resistance. 

**Cross-Section Selection**

Resistance to buckling depends on the moment of inertia I, which rapidly increases while moving away from the centre. The material of the tube lies on the outer end, giving it a larger moment of inertia per kg than a solid metal bar. 

$$A = \frac{\pi}{4}\left(D^2 - d^2\right)$$

$$I = \frac{\pi}{64}\left(D^4 - d^4\right)$$

