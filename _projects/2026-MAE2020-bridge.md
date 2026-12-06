---
layout: project
title: MAE2020 Bridge Design
description: Design and optimization of a truss design given constraints
technologies:
  - Google Sheets
  - Fusion360
featured: true 
image: /assets/images/truss-no-dim.png
imagealt: Final Pratt truss design
---

<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

For MAE2020, I was tasked with designing a 12 meter bridge truss and selecting appropriate materials and cross-section geometries given specific constraints.

## Executive Summary
**Task:** optimize a 12 meter truss design, cross-sectional geometry, and material choice to accommodate given design requirements and minimize the total weight of the structure.

**Final Design:** Pratt truss, 6061-T6 aluminum, height = 3.0m, square tube cross-section with outer width = 15mm, wall thickness = 1.5mm

**Headline Results:**
- **Factor of Safety** = 2.565
- **Midspan Deflection** = 24.7 mm
- **Bridge Mass** = 24.8632 kg

Calculations and iterations are outlined in this Google Sheet:

[Design Calculation Spreadsheet](https://docs.google.com/spreadsheets/d/1ryTXgbjIDqAAjS7WDTrqZ-e72144IY0SHTvNfe23Zrk/edit?usp=sharing)

Hand calculations, diagrams, and general design process is visible in this PDF:

[Diagrams & Calculations]({{ "/assets/Drawings_Calculations.pdf" | relative_url }})

Note: this document is my rough sketches and calculations for the first iteration, which were automated in the spreadsheet.

## Design Requirements

The proposed truss had to satisfy these requirements:

![Bridge Specifications]({{ "/assets/images/bridge-specifications.png" | relative_url }})

The loading conditions of the bridge:
- Uniformly distributed pedestrian load equivalent to 30kN total vertical load
- Loading transferred symmetrically to the two longitudinal trusses
- Self-weight of truss must be included in the final design verification

Assumptions:
- Rigid structure
- Symmetrical truss about the centerline of the bridge
- Straight members (2FM's) connected by ideal pin joints
- Linear elastic, small deflections
- Note: as per Prof. Royer on Ed Discussion, buckling does not need to be considered for this project.

## Initial Sketches and Proposed Truss Geometry

Drawing on previous high school bridge competition experience, I initially chose the Pratt truss layout.
My first design & calculations to decide on materials and cross-section would use a 6-panel, 2.5m tall Pratt truss.
- Middle of the range of heights
- 6 panels gives reasonable angles between verticals, horizontals, and diagonals.

Note: Initial hand calculations were performed with h=2.5m, then generalized in the spreadsheet

![Initial Truss]({{ "/assets/images/initial-truss.png" | relative_url }})

Initial Plan: 
1. find force in members and deflection without self-weight
2. optimize material and cross-section to minimize weight
3. verify design including self-weight

## Free-body Diagrams
Drawing an overall FBD allowed me to determine the reactions at the supports before performing the method of joints: (ignoring weight)

![Initial FBD]({{ "/assets/images/overall-fbd.png" | relative_url }})

From symmetry, the two supports would have equal reaction forces. Summing y-component forces yields $$A_{y}$$ = $$L_{y}$$ = 7.5 kN

## Member-force Analysis: Method of Joints
Given that the truss is symmetrical, the method of joints only had to be performed on half the truss; the other side would mirror.

Each joint experiences the load from half a panel on each side:
- Interior joints: load = w * 2m = 2.5 kN
- End joints: load = w * 1m = 1.25 kN

![Mth. of Joints]({{ "/assets/images/joints.png" | relative_url }})

Solving Order: (A->C->B->E->D->F)

Starting with joint A, the loads in each member due to the pedestrian load are:

![Member Forces]({{ "/assets/images/member-forces-ped.png" | relative_url }})

## Material and Cross-Section Selection: Justification with Stress Analysis
For choosing a material, I wanted to test steel vs. aluminum in order to weigh the tradeoff between strength and density. Aluminum served as the slightly weaker but lighter option, steel as the stronger but heavier.

Using constants from the textbook I compared:

![Materials]({{ "/assets/images/materials.png" | relative_url }})

To calculate the minimum cross-sectional area, both stress and deflection must be considered. 
- Stress: $$ A_{\min,\sigma} = \frac{FS \cdot \lvert N \rvert_{\max}}{\sigma_y} $$
- Deflection: Unit-load method (see below)

After two iterations with steel and aluminum, aluminum was able to meet the factor of safety and deflection specifications at a much smaller mass (~1/2 the mass of the steel truss). Steel was limited by stress, where mass depends on density / yield strength, where steel is ~3x worse than aluminum. Aluminum was limited by deflection, where mass depends on density / E, where the two are essentially the same. That's why aluminum comes out ~1/2 the mass (61.8kg vs 31.1kg).

Thus, further iterations would be designed around aluminum.

For the initial cross-section, I chose square tubes with a set outer width and wall thickness, as it seemed like a common, easily obtainable material speaking practically.

## Vertical Deflection Calculation: Unit-Load Method
By symmetry, the maximum deflection on the truss will occur at point G. The unit-load method follows the formula:

$$
\delta_G = \sum \frac{N\,n\,L}{A\,E}
$$

It essentially totals the effects that each member's change in length will have on deflection at point G.

where:
- N = the real force in each member
- n = the unit-load force: a 1kN load is placed on G, real loads are removed, and the force in each member is measured [kN/kN]
- L = the length of each member

Note: since I only did method of joints on half the truss, I had to double the contribution of every member (except for FG, which is not mirrored on the other side)

Tabulating the unit-load forces give the numerator of the formula:

![Unit-Load Table]({{ "/assets/images/unit-load-table.png" | relative_url }})

Rearrange this formula to get:

$$
A_{\min} = \frac{\sum N n L}{E\,\delta_{\text{allow}}}
$$

Note: rearranging this way works only because each member has the same cross-sectional geometry.

Now, there are two equations which govern the minimum cross-sectional area. Notably, steel was governed by stress and aluminum by deflection.

## Total structural mass calculation

To calculate the total mass of the structure during iterations, I multiplied the total member length, density, and cross sectional area:

$$
m_{bridge} = \rho A L_{tot}
$$

Note: $$L_{tot}$$ calculated the total length of both trusses

This mass calculation was used during the first iterations to determine material choice.

## Self-Weight Verification

Once iterations became more precise, I integrated self-weight verification into the spreadsheet. Each member weighs: $$ W_{member} = \rho A L g $$, with weight split evenly between each pin it is connected to. The self-weight case had separate reaction forces at A and L, too.

The spreadsheet calculated the weight of each member, then uses those values to calculate the weight on each joint.

With the weight on each joint, I recalculated the member forces due to only the self-weight on each pin (ignoring other loads), then superposed those results with the real load forces to verify my design.

**Self-Weight Results:** (for final design)
- For most iterations, self-weight increases member forces by ~1%

| Quantity | Pedestrian load only | With self-weight | Change |
|---|---:|---:|---:|
| Support reaction, $$A_y = L_y$$ | 7.500 kN | 7.561 kN | +0.8% |
| Max member force, AB (end post) | −7.512 kN (C) | −7.578 kN (C) | +0.9% |
| Top chord force, DF | −7.500 kN (C) | −7.567 kN (C) | +0.9% |
| Vertical FG | 0 (zero-force) | −0.0075 kN (C) | carries joint F's weight |
| Factor of safety | 2.588 | 2.565 | −0.9% |
| Midspan deflection, $$\delta_G$$ | 24.5 mm | 24.7 mm | +0.9% |

## Comparison of Design Iterations

**Material Choice:** As mentioned previously, after two iterations with steel and aluminum, aluminum was able to meet the factor of safety and deflection specifications at a much smaller mass (~1/2 the mass of the steel truss).

To iterate over truss heights and cross-section geometries, I now needed to calculate factor of safety for each iteration:

$$
FS = \frac{\sigma_y A}{\lvert N \rvert_{\max}}
$$

for the given yield strengths, areas, and maximum member forces (tension or compression) of each trial.

With a spreadsheet that calculates the minimum cross-sectional area, deflection at point G, effects of self-weight, and factor of safety, I could now iterate over height and cross-sections and instantly see whether the design passed and if it decreased the mass of the bridge. My sequence of iterations looked like this:

![Iterations]({{ "/assets/images/iterations.png" | relative_url }})

**Height Optimization:** Initially, I swept through the range of heights and experimented with smaller cross sections until the design became invalid: I noticed a trend where taller trusses generally allowed for lighter bridges, so I focused on optimizing cross section for bridges between 2.8m and 3.0m (max height) tall.

**Optimizing Height with Cross-Section:** After ~15 iterations, h=3.0m, w=15mm, and t=1.5mm provided the smallest possible bridge mass while still passing the factor of safety and deflection test.

Notably, one design (h=2.9m, 20x20x1.1mm tube) passed the deflection test by 0.01mm. However, a 0.01mm margin of error in deflection is not practical; manufacturing tolerances and corner radii reduce the real cross-sectional area, which would push this design over the limit.

## Final Design Drawing & Recommendations

6 panel Pratt Truss, height = 3.0 meters, 15x15x1.5mm square tube cross section, aluminum 6061-T6

**Final Member Force Analysis**

![Final MFA]({{ "/assets/images/final-member-forces.png" | relative_url }})

**Cross-sectional area** (15 × 15 mm square tube, 1.5 mm wall):

$$
A = w_o^2 - (w_o - 2t)^2 = (15\ \text{mm})^2 - (12\ \text{mm})^2 = 81\ \text{mm}^2 = 81 \times 10^{-6}\ \text{m}^2
$$

**Factor of safety** (governing member AB, with self-weight):

$$
FS = \frac{\sigma_y A}{\lvert N \rvert_{\max}} = \frac{(240\ \text{MPa})(81\ \text{mm}^2)}{7.578\ \text{kN}} = \frac{19.44\ \text{kN}}{7.578\ \text{kN}} = 2.565 \geq 2.0
$$

**Total structural mass** (both trusses, $$L_{tot} = 113.27\ \text{m}$$):

$$
m_{bridge} = \rho A L_{tot} = \left(2710\ \tfrac{\text{kg}}{\text{m}^3}\right)\left(81 \times 10^{-6}\ \text{m}^2\right)\left(113.27\ \text{m}\right) = 24.86\ \text{kg}
$$

**Midspan deflection** (unit-load method, with self-weight):

$$
\delta_G = \frac{\sum N\,n\,L}{A\,E} = \frac{140.28\ \text{kN}\cdot\text{m}}{\left(81 \times 10^{-6}\ \text{m}^2\right)\left(70 \times 10^{6}\ \tfrac{\text{kN}}{\text{m}^2}\right)} = 0.02474\ \text{m} = 24.7\ \text{mm} \leq 25\ \text{mm}
$$

![Dimensioned Drawing]({{ "/assets/images/truss-dim.png" | relative_url }})

| Requirement | Limit | Final design | Margin |
|---|---|---|---|
| Factor of safety | ≥ 2.0 | 2.565 | +28% |
| Midspan deflection (with self-weight) | ≤ 25 mm | 24.7 mm | 0.3 mm |
| Total mass | minimize | 24.86 kg | n/a |

Future Considerations & Recommendations:
- Final design has 0.3mm (1.2%) deflection margin, which seems acceptable under most conditions but might need to be move up a tube size in practice.
- Not optimized for buckling (per instructor): For the end post (L = 3.61 m, I = 2491 mm⁴), Euler's formula gives P_cr ≈ 0.13 kN, against a 7.6 kN compressive load. That's about 57 times too weak.
- Real rounded corners of a tube (and other imperfections) slightly reduce the real area, so some margin is needed
- 6061-T6 aluminum is weakened by welding, so bolted or gusset connections would be preferable
- Choosing different cross-sections for different members based on the forces they experience could save further weight
- Include the weight of deck weight and floor beams.