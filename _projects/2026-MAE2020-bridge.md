---
layout: project
title: MAE2020 Bridge Design
description: Design and optimization of a truss design given constraints
technologies:
  - Google Sheets
featured: true   # change to true to always show this project on your home page
image: /assets/images/spaceship-design.jpg
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

For MAE2020, we were tasked with designing a 12 meter bridge truss and selecting appropriate materials and cross-section geometries given specific constraints.

## Executive Summary
Task: optimize a 12 meter truss design, cross-sectional geometry, and material choice to accomodate given design requirements and minimize the total weight of the structure.
Final Design: Pratt truss, 6061-T6 alumnimum, height = 3.0m, square tube cross-section with outer width = 15mm, wall thickness = 1.5mm
Headline Results:
- Factor of Safety = 2.565
- Maximum Deflection = 24.7 mm
- Bridge Mass = 24.8632 kg

Calculations and iterations are outlined in this Google Sheet:

[Design Calculation Spreadsheet](https://docs.google.com/spreadsheets/d/1ryTXgbjIDqAAjS7WDTrqZ-e72144IY0SHTvNfe23Zrk/edit?usp=sharing)

Hand calculations, diagrams, and general design process is visible in this PDF:

[Diagrams & Calculations]({{ "/assets/Drawings_Calculations.pdf" | relative_url }})

## Design Requirements

The proposed truss had to satisfy these requirements:

![Bridge Specifications]({{ "/assets/images/bridge-specifications.png" | relative_url }})

The loading conditions of the bridge:
- Uniformly distributed pedestrian load equivalent to 30kN total vertical load
- Loading transferred symmetrically to the two longitudinal trusses
- Self-weight of truss must be included in the final design verification

Assumptions:


## Initial sketches and proposed truss geometry

Drawing on previous high school bridge competition experience, I initally chose the Pratt truss layout.
My first design & calculations to decide on materials and cross-section would use a 6-panel, 2.5m tall Pratt truss.
- Middle of the range of heights
- 6 panels leaves the vertical and diagonal members longer than the horizontal members --> we want tension members to be longer

![Initial Truss]({{ "/assets/images/initial-truss.png" | relative_url }})

Initial Plan: 
- 1) find force in members and deflection without self-weight
- 2) optimize material and cross-section to minimize weight
- 3) verify design including self-weight

## Free-body diagrams
Drawing an overall FBD allowed us to determine the reactions at the supports before performing the method of joints: (ignoring weight)

![Initial FBD]({{ "/assets/images/overall-fbd.png" | relative_url }})

Summing y-component forces yields A_y = L_y = 7.5 kN

## Member-force Analysis: Method of Joints
Given that the truss is symmetrical, the method of joints only had to be performed on half the truss; the other side would mirror.

Each joint experiences the load from half a panel on each side:
- Interior joints: load = w * 2m = 2.5 kN
- End joints: load = w * 1m = 1.25 kN

![Mth. of Joints]({{ "/assets/images/joints.png" | relative_url }})

Starting with joint A, the loads in each member due to the pedestrian load are:

![Member Forces]({{ "/assets/images/member-forces-ped.png" | relative_url }})

## Material and cross-section selection justification with stress analysis
For choosing a material, I wanted to test steel vs. aluminum in order to weight the tradeoff between strength and density. Aluminum served as the slightly weaker but lighter option, steel as the stronger but heavier.

Using constants from the textbook I compared:

![Materials]({{ "/assets/images/materials.png" | relative_url }})

To calculate the minimum cross-sectional area, both stress and deflection must be considered. 
- Stress: $$ A_{\min,\sigma} = \frac{FS \cdot \lvert N \rvert_{\max}}{\sigma_y} $$
- Deflection: Unit-load method (see below)

After two iterations with steel and aluminum, aluminum was able to meet the factor of safety and deflection specifications at a much smaller mass (~1/2 the mass of the steel truss).

Thus, further iterations would be designed around aluminum.

For the intial cross-section, I chose square tubes with a set outer width and wall thickness, as it seemed like a common, easily obtainable material speakig practically.

## Vertical deflection calculation
The unit-load method follows the formula:

$$
\delta_G = \sum \frac{N\,n\,L}{A\,E}
$$

It essentally totals the effects that each member's deflection will have on point G.

where:
- N = the real force in each member
- n = the unit-load force: a 1kN load is placed on G, real loads are removed, and the force in each member is measured
- L = the length of each member

Note: since I only did method of joints on half the truss, I had to double the contribution of every member (except for FG, which is not mirrored on the other side)

Tabulating the unit-load forces give the numerator of the formula:

![Unit-Load Table]({{ "/assets/images/unit-load-table.png" | relative_url }})

We can rearrange this forumla to get:

$$
A_{\min} = \frac{\sum N n L}{E\,\delta_{\text{allow}}}
$$

Now, we have two equations which govern the minimum cross-sectional area. Notably, steel was governed by stress and aluminum by deflection.

## Total structural mass calculation
## Comparison of design iterations
## Final design drawing and engineering recommendations