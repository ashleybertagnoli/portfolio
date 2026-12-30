---
layout: project
title: Lightweight Pedestrian Bridge Design
description: A design of a pedestrian bridge spanning 12m, optimized for minimum weight while fulfilling deflection and strength limits. 
technologies:
  - Statics and Mechanics of Materials
  - Truss and Structural Analysis 
featured: true   # change to true to always show this project on your home page
math: true
image: /assets/images/structure_design.jpeg
imagealt: design of the final bridge. Blue is tension, red is compression. 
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

*Table 1: Given design parameters*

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

*Table 2: Truss geometry considerations*

This left me with four parallel-chord layouts: Pratt, Howe, Parker, and Warren. 

Pratt
- Diagonals are parallel, sloping down towards the center of the structure
- Vertical members are in compression, whilst diagonal members are in tension

![Pratt truss example]({{ "/assets/images/Pratt_truss.jpeg" | relative_url }})

*Figure 1: Pratt truss example*

<br>

Howe
- Similar to Pratt. Diagonals are parallel, but slop up towards the center of the structure
- Diagonal members are in compression, whilst vertical members are in compression

![Howe truss example]({{ "/assets/images/howe_truss.jpeg" | relative_url }})

*Figure 2: Howe truss example*

<br>

Warren
- Equilateral triangles with no vertical members 
- Compression and tension alternate between members

![Warren truss example]({{ "/assets/images/warren_truss.jpeg" | relative_url }})

*Figure 3: Warren truss example*

<br>

Parker
- A Pratt design with the top joints raised towards the midpoint.
- Diagonals are in tension, whilst verticals are lightly compressed

![Parker truss example]({{ "/assets/images/parker_truss.jpeg" | relative_url }})

*Figure 4: Parker truss example*

<br>

The biggest differentiation between the four types were which members were in compression. Each of these trusses act as a simply supported beam, where the top chord is squeezed while the bottom chord is stretched. 

This is significant because when looking at the loads, members under tension need to only avoid yielding, while a member in compression must also avoid buckling. From Euler's formula:
 
$$P_{cr} = \frac{\pi^2 E I}{L^2}$$

This shows that when the length is doubled, the buckling load cuts to a quarter. This means that an optimal layout would keep the longer members in tension while keeping compression to a minimum. 

I decided to choose the **Parker** truss design:
1. Similar to the Pratt truss, the diagonals stay in tension.
2. The slope in the top chord carries a part of the shear close to its supports, which would reduce the compression in the verticals. 
3. As the ends are able to stay at the 2.0m minimum, the end posts (longest compression components) are kept as short as possible. 

<br>

**Panel Considerations**

The next step was to determine the optimal number of panels in order to minimize the overall weight of the structure. The panel count determines the length of each member, as well as how many members there are. I compared the Parker design for 4, 6, and 8 panels, and computed an approximate mass the same (m = ρ x A x L) for each member. 

| Panels | Panel length | Members | Joints | Mass |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | 3.0 m | 13 | 8 | 56.3 kg |
| **6** | **2.0 m** | **21** | **12** | **55.3 kg** |
| 8 | 1.5 m | 29 | 16 | 62.0 kg |

*Table 3: Panel considerations. Chosen members in bold.*

After calculating the values in the table above, I was able to conclude with 6 panels as it minimized the overall mass of the trusses. 

![Design of the bridge]({{ "/assets/images/structure_design.jpeg" | relative_url }})

*Figure 5: Proposed bridge design. Members in tension in blue, compression in red*

## 3. Free Body Diagrams

**Whole Structure**

![Free body diagram of the bridge]({{ "/assets/images/structrue_fbd.jpeg" | relative_url }})

*Figure 6: Free body diagram of whole structure*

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

<br>

## 4. Complete Member-Force Analysis

By symmetry, the right half of the truss mirrors the left. Solving for the left joints: 

Joint A

<img class="joint-fbd" src="{{ '/assets/images/joint_a.jpeg' | relative_url }}" alt="Joint A FBD">

*Figure 7: Free body diagram of Joint A*

$$\sum F_y: \; 7.50 - 1.25 + 0.7071\,F_{AH} = 0 \;\Rightarrow\; F_{AH} = -8.839 \text{ kN}$$
 
$$\sum F_x: \; F_{AB} + 0.7071\,F_{AH} = 0 \;\Rightarrow\; F_{AB} = +6.250 \text{ kN}$$

<br>

Joint B

<img class="joint-fbd" src="{{ '/assets/images/joint_b.jpeg' | relative_url }}" alt="Joint B FBD">

*Figure 8: Free body diagram of Joint B*

$$\sum F_x: \; F_{BC} - F_{AB} = 0 \;\Rightarrow\; F_{BC} = +6.250 \text{ kN}$$
 
$$\sum F_y: \; F_{BH} - 2.50 = 0 \;\Rightarrow\; F_{BH} = +2.500 \text{ kN}$$

<br>

Joint H

<img class="joint-fbd" src="{{ '/assets/images/joint_h.jpeg' | relative_url }}" alt="Joint H FBD">

*Figure 9: Free body diagram of Joint H*

With F<sub>AH</sub> and F<sub>BH</sub> known, two unknowns remain, and both have horizontal and vertical parts, so the equations are solved together
 
$$\sum F_x: \; -0.7071(-8.839) + 0.9972\,F_{HI} + 0.7071\,F_{HC} = 0$$
 
$$\sum F_y: \; -0.7071(-8.839) + 0.0748\,F_{HI} - 2.500 - 0.7071\,F_{HC} = 0$$
 
$$12.50 - 2.50 + 1.072\,F_{HI} = 0 \;\Rightarrow\; F_{HI} = -9.328 \text{ kN}, \qquad F_{HC} = +4.317 \text{ kN}$$

<br>

Joint C

<img class="joint-fbd" src="{{ '/assets/images/joint_c.jpeg' | relative_url }}" alt="Joint C FBD">

*Figure 10: Free body diagram of Joint C*

$$\sum F_x: \; -6.250 + F_{CD} - 0.7071(4.317) = 0 \;\Rightarrow\; F_{CD} = +9.302 \text{ kN}$$
 
$$\sum F_y: \; 0.7071(4.317) + F_{CI} - 2.50 = 0 \;\Rightarrow\; F_{CI} = -0.552 \text{ kN}$$
 
This is the main result of choosing the Parker truss over the Pratt truss. In a flat 2.0 m Pratt, the same vertical carries **−1.25 kN**. The sloped HI takes 0.70 kN of the shear, so diagonal HC has less of a lift on joint C, and the vertical does not need to push down as much.

<br>

Joint I

<img class="joint-fbd" src="{{ '/assets/images/joint_i.jpeg' | relative_url }}" alt="Joint I FBD">

*Figure 11: Free body diagram of Joint I*

$$\sum F_y: \; -0.0748(-9.328) - (-0.552) - 0.7323\,F_{ID} = 0 \;\Rightarrow\; F_{ID} = +1.707 \text{ kN}$$
 
$$\sum F_x: \; -0.9972(-9.328) + F_{IJ} + 0.6812(1.707) = 0 \;\Rightarrow\; F_{IJ} = -10.465 \text{ kN}$$

<br>

Joint D

<img class="joint-fbd" src="{{ '/assets/images/joint_d.jpeg' | relative_url }}" alt="Joint D FBD">

*Figure 12: Free body diagram of Joint D*

$$\sum F_y: \; 2\,(0.7323)(1.707) + F_{DJ} - 2.50 = 0 \;\Rightarrow\; F_{DJ} = 0$$
 
Together, the two inner diagonals lift exactly 2.5 kN, so DJ is therefore a zero-force member under this load. However, it is still required for rigidity.

<br>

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

*Table 4: Member force summary*

<br>

## 5. Material and Cross-Section Selection Justification With Stress Analysis

For my material considerations, I compared both 6061-T6 Aluminum and A36 Steel (Structural Steel) and their respective properties:

| Property | 6061-T6 aluminum | A36 steel |
| --- | --- | --- |
| Elastic modulus E | 68.9 GPa | 200 GPa |
| Yield strength σ<sub>y</sub> | 276 MPa | 250 MPa |
| Density ρ | 2700 kg/m³ | 7850 kg/m³ |
| Strength per mass, σ<sub>y</sub>/ρ | **102 kN·m/kg** | 32 kN·m/kg |
| Buckling efficiency, √E/ρ | **97** | 57 |
| Stiffness per mass, E/ρ | 25.5 MN·m/kg | 25.5 MN·m/kg |

*Table 5: Material property comparisons. Key properties in bold.*

From the properties, I chose 6061-T6 Aluminium. For the same mass, it is >3x stronger and about 1.7x more efficient than steel with equal stiffness. Additionally, it machines and welds well, and has high corrosion resistance. 

<br>

**Cross-Section Selection**

Resistance to buckling depends on the moment of inertia I, which rapidly increases while moving away from the centre. The material of the tube lies on the outer end, giving it a larger moment of inertia per kg than a solid metal bar. 

$$A = \frac{\pi}{4}\left(D^2 - d^2\right)$$

$$I = \frac{\pi}{64}\left(D^4 - d^4\right)$$

<br>

**Design Checks**

When considering our Factor of Safety (FS = 2), the allowable stress for our yielding is σ<sub>allow</sub> = 276 / 2 = **138 MPa**. Each member must satisfy these formulas:

$$\text{Yield:}\quad \sigma = \frac{F}{A} \le 138 \text{ MPa}$$

$$\text{Buckling:}\quad F \le \frac{P_{cr}}{2} = \frac{\pi^2 E I}{2L^2}$$

<br>

**Sizing each member**

I then put each member into a respective group to describe their place in the truss. Using the formulas above from the design checks, I chose the lightest tube that was able to pass both checks for each member in the group. 

| Group | Governing member | F | L  | Requirement | Tube (OD × t) | Given |
| --- | --- | --- | --- | --- | --- | --- |
| Top chord | IJ (C) | 10.47 | 2.000 | I ≥ 123,100 mm⁴ | 60 × 2 mm | I = 153,400 mm⁴ |
| End posts | AH (C) | 8.84 | 2.828 | I ≥ 207,900 mm⁴ | 70 × 2 mm | I = 247,200 mm⁴ |
| Verticals | CI (C) | 0.55 | 2.150 | I ≥ 7,500 mm⁴ | 25 × 2 mm | I = 9,630 mm⁴ |
| Bottom chord | CD (T) | 9.30 | 2.000 | A ≥ 67 mm² | 25 × 2 mm | A = 144.5 mm² |
| Diagonals | HC (T) | 4.32 | 2.828 | A ≥ 31 mm² | 25 × 2 mm | A = 144.5 mm² |
{: .compact-table }

*Table 6: Comparison of required sizes of each member*

<br>

**Stress analysis**

| Group | A | F | Stress σ | σ / σ<sub>y</sub> | FS<sub>Y</sub> | P<sub>cr</sub> | FS<sub>b</sub> |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Top chord | 364.4 | 10.66 C | 29.3 | 11% | 9.4 | 26.08 | **2.45** |
| End posts | 427.3 | 9.00 C | 21.1 | 8% | 13.1 | 21.01 | **2.33** |
| Verticals (C) | 144.5 | 0.59 C | 4.1 | 1% | 67 | 1.42 | **2.39** |
| Verticals (T) | 144.5 | 2.51 T | 17.4 | 6% | **15.9** | — | — |
| Bottom chord | 144.5 | 9.48 T | 65.6 | 24% | **4.21** | — | — |
| Diagonals | 144.5 | 4.40 T | 30.4 | 11% | **9.07** | — | — |
{: .compact-table }

*Table 7: Stress analysis for each member group. Governing checks in bold.*

As we can see, each member that is in compression is governed by buckling, while the members under tension are all at the minimum tube size and have large yield margins. 

## 6. Vertical Deflection Calculation 
Using the unit-load method, I can find the vertical deflection at a joint by:

$$\delta = \sum_{i=1}^{21} \frac{F_i \, f_i \, L_i}{A_i \, E}$$

- F<sub>i</sub> = Member force under the real loads 
- f<sub>i</sub> = Member force when all real loads are removed and a 1 N downward load is placed at the joint of interest
- F<sub>i</sub>L<sub>i</sub>/(A<sub>i</sub>E): How much each member stretches or shortens. f<sub>i</sub> weights that change by how much it moves the joint.

E = 68,900 MPa

| Member | Qty | F | f | L | A | FfL/AE each | Subtotal |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AB, BC, EF, FG | 4 | 6,250 | 0.500 | 2000 | 144.5 | 0.628 | 2.51 |
| CD, DE | 2 | 9,302 | 0.930 | 2000 | 144.5 | 1.738 | 3.48 |
| HI, KL | 2 | −9,328 | −0.933 | 2006 | 364.4 | 0.695 | 1.39 |
| IJ, JK | 2 | −10,465 | −1.395 | 2000 | 364.4 | 1.163 | 2.33 |
| AH, GL | 2 | −8,839 | −0.707 | 2828 | 427.3 | 0.601 | 1.20 |
| HC, LE | 2 | 4,317 | 0.608 | 2828 | 144.5 | 0.746 | 1.49 |
| ID, KD | 2 | 1,707 | 0.683 | 2936 | 144.5 | 0.344 | 0.69 |
| CI, EK | 2 | −552 | −0.430 | 2150 | 144.5 | 0.051 | 0.10 |
| BH, FL | 2 | 2,500 | 0 | 2000 | 144.5 | 0 | 0 |
| DJ | 1 | 0 | 0 | 2150 | 144.5 | 0 | 0 |
| **Total** | **21** | | | | | | **13.19** |
{: .compact-table }

*Table 8: Deflection calculations for each member, with total deflection at bottom.*

**Result**

| Load case | Midspan deflection | Limit | Margin |
| --- | --- | --- | --- |
| Pedestrian load only | 13.2 mm | 25 mm | 47% |
| Pedestrian + self-weight | **13.4 mm** | 25 mm | **46%** |
 
*Table 9: Deflection results.*

The bottom members contribute 6.0 mm, almost half the total. It is the thinnest member carrying the largest tension, so it stretches the most. If we had to reduce any deflection, then making the bottom larger would be the effective change. 

## 7. Total Structural Mass Calculation
Mass of each group = ρ × A × L.  <br>  ρ = 2700 kg/m³
 
| Group | Tube | A (mm²) | Members | Total length (m) | Volume (m³) | Mass (kg) |
| --- | --- | --- | --- | --- | --- | --- |
| Top chord | 60 × 2 | 364.4 | 4 | 2(2.006) + 2(2.000) = 8.011 | 2.919 × 10⁻³ | 7.88 |
| End posts | 70 × 2 | 427.3 | 2 | 2(2.828) = 5.657 | 2.417 × 10⁻³ | 6.53 |
| Bottom chord | 25 × 2 | 144.5 | 6 | 6(2.000) = 12.000 | 1.734 × 10⁻³ | 4.68 |
| Diagonals | 25 × 2 | 144.5 | 4 | 2(2.828) + 2(2.936) = 11.529 | 1.666 × 10⁻³ | 4.50 |
| Verticals | 25 × 2 | 144.5 | 5 | 2(2.000) + 3(2.150) = 10.450 | 1.510 × 10⁻³ | 4.08 |
| **One truss** | | | **21** | **47.65** | **10.25 × 10⁻³** | **27.67** |
| **Both trusses** | | | **42** | **95.29** | **20.49 × 10⁻³** | **55.3** |
 {: .compact-table }

*Table 10: Calculations of the total structural mass for each member group.*

Weight of a single truss: **271 N** (about 1.8% of the 15 kN it carries)
 
**Including self-weight**
 
I applied half of each parts weight at both of the end joints:
 
| Joint | Self-weight | | Joint | Self-weight |
| --- | --- | --- | --- | --- |
| A, G | 19.8 | | H, L | 34.9 |
| B, F | 11.5 | | I, K | 29.1 |
| C, E | 17.2 | | J | 23.4 |
| D | 23.0 | | | |
{: .compact-table }
 
 *Table 11: Total structural mass, including self-weight*
 
Each reaction rises to **7.64 kN**. Re-solving the joints from the member forces with these extra loads increased every member force by about 2%. Those updated forces are the same ones used in the stress table. Every check still passed the requirements, so no tube size had to change.

<br>

## 8. Comparing Design Iterations

A main part of the design was choosing between the different height choices, as well as whether I would choose a Pratt or Parker design. I compared the masses, midspan strain, and the minimum factor of safety to see if each iteration would pass, or to see which one optimized the weight. 

| Design | Change from previous | Mass, both trusses | Midspan δ | Min FS | Result |
| --- | --- | --- | --- | --- | --- |
| Flat Pratt, 2.0 m, sized for yield only | Baseline | 36.7 kg | 24.3 | 0.09 Buckling | Fails. End posts buckle at 9% of load |
| Flat Pratt, 2.0 m, buckling checked | Larger compression tubes | 56.5 kg | 15.3 | 2.26 | Passes |
| Parker, 2.00 / 2.25 / 2.50 m | Raised the top chord toward midspan | 56.0 kg | 11.6 | 2.33 | Passes |
| Parker, 2.00 / 2.20 / 2.50 m | Lowered I to the least rise that works | 55.8 kg | 12.0 | 2.33 | Passes |
| **Parker, 2.00 / 2.15 / 2.15 m** | **Lowered J to match I** | **55.3 kg** | **13.4** | **2.33** | **Passes: Final Choice** |
{: .compact-table }

*Table 12: Comparison of design iterations. Chosen design iteration in bold*

<br>

## 9. Final Design Drawing and Engineering Recommendations 

![Final Truss Design]({{ "/assets/images/final_design.jpeg" | relative_url }})
*Figure 13: Final truss design. Bottom left side is a pin, right end is a roller.*

<br>


| Component | Specification |
| --- | --- |
| Configuration | Two 6-panel Parker trusses. 2.0 m apart |
| Span / panel length | 12 m / 2 m |
| Depth | 2.00 m at H, L -- 2.15 m at I, J, K |
| Material | 6061-T6 aluminum round tube |
| Top chord | 60 mm OD × 2 mm wall |
| End posts | 70 mm OD × 2 mm wall |
| Bottom chord, diagonals, verticals | 25 mm OD × 2 mm wall |
| Mass | 27.7 kg each. Total: **55.3 kg**|
 
*Table 13: Final bridge specifications*

| Requirement | Limit | Value |
| --- | --- | --- |
| Factor of safety | ≥ 2.0 | 2.33 |
| Midspan deflection | ≤ 25 mm | 13.4 mm |
| Truss height | 2.0–3.0 m | 2.00–2.15 m |
| Rigid, determinate, symmetric | Required | m + r = 2j, symmetric |
| Self-weight | Included | 0.271 kN per truss |

*Table 14: Final bridge limit testing*

**Conclusion and Engineering Recomendations**

The final 6-panel Parker truss meets every requirement in the brief. It uses 55.3 kg of 6061-T6 aluminum for both trusses. With self-weight included, its lowest factor of safety is 2.33, in the end posts, and it deflects 13.4 mm at midspan against a 25 mm limit. The most important lesson from the design process was that buckling, not strength, decides the size of this bridge. The compression tubes run at only about a tenth of their yield stress, yet they make up over half the mass. Every design choice that saved weight came from making compression members shorter or less loaded: choosing a Pratt-type layout so the long diagonals stay in tension, keeping the ends at the 2.0 m minimum height, using six panels, and raising the middle of the top chord by just enough (0.15 m) for the verticals to drop to the smallest tube.

Before this bridge could be built, several checks outside the scope of this project would be needed. The most important is uneven loading: with a crowd on only half the span, some diagonals could go into compression, and a 25 mm tube that long buckles at under 1 kN, so the diagonals may need to be enlarged. I would also recommend adding cross-bracing between the two top chords to prevent sideways buckling, checking the thin tube walls for local buckling, and designing the bolted gusset-plate connections. Finally, the weight of the deck and floor beams and the bridge's response to footfall vibration should be checked. The 46% deflection margin and the safety factor above 2.0 give some room for these, but each should be verified before construction.