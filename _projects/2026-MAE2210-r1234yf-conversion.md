---
layout: project
title: MAE2210 Automobile A/C Refrigerant Conversion
description: Thermodynamic analysis of converting an automobile air-conditioning system from R-134a to R-1234yf
technologies:
  - Excel
featured: true   # change to true to always show this project on your home page
image: /assets/images/ac-cycle.png
imagealt: Vapor-compression refrigeration cycle schematic
---

<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

For MAE2210, I was tasked with redesigning an automobile air-conditioning system to use R-1234yf instead of R-134a, while providing the same evaporator cooling capacity at the same evaporator and condenser temperatures.

[Assignment Details]({{ "/assets/MAE 2210 Portfolio_project draft.pdf" | relative_url }}) | [Hand Calculations]({{ "/assets/2210 Hand Calculations.pdf" | relative_url }}) | [Property Tables R1234yf]({{ "/assets/R1234yf_Property_Tables_MAE2210_Textbook_Format.xlsx" | relative_url }})

## Executive Summary
**Task:** determine the operating conditions and performance of an R-1234yf replacement system, and compare them to a supplied R-134a baseline to see what changes when only the refrigerant is changed.

**Result:** R-1234yf meets the same 6.50 kW cooling load, but needs a higher mass flow rate, a larger compressor displacement, and more compressor power.

**Headline Results:**
- **Refrigerant Mass Flow Rate** = 0.0672 kg/s (+33.6%)
- **Required Compressor Displacement** = 1.145× the R-134a compressor
- **Compressor Power** = 1.976 kW (+10.4%)
- **Cooling COP** = 3.29 (−9.37%)


## System Description and Assumptions

The system is a conventional vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator. The refrigerant follows the sequence 1 → 2 → 3 → 4 → 1.

![Refrigeration Cycle]({{ "/assets/images/ac-cycle-2.png" | relative_url }})

Assumptions (both refrigerants):
- Steady-state operation
- Negligible pressure losses in the evaporator, condenser, and connecting lines
- Saturated vapor enters the compressor (zero suction superheat)
- Saturated liquid leaves the condenser (zero liquid subcooling)
- Isenthalpic expansion valve: $$h_4 = h_3$$
- Compressor isentropic efficiency of 75%
- Negligible changes in kinetic and potential energy


## Part A: R-1234yf Operating Pressures

From the R-1234yf saturated-temperature table: (no interpolation needed)

$$
P_1 = P_4 = P_{sat}(5^\circ\text{C}) = 3.73\ \text{bar}
$$

$$
P_2 = P_3 = P_{sat}(50^\circ\text{C}) = 13.02\ \text{bar}
$$

The compressor pressure ratio is:

$$
r_p = \frac{P_2}{P_1} = \frac{13.02\ \text{bar}}{3.73\ \text{bar}} = 3.491
$$

Note: this is about 4.1% lower than the 3.64 pressure ratio of R134a.

## Part B: Thermodynamic States

**State 1:** saturated vapor, $$P_1 = 3.73\ \text{bar}$$, $$T_1 = 5^\circ\text{C}$$

$$
h_1 = h_g = 366.52\ \tfrac{\text{kJ}}{\text{kg}} \qquad s_1 = s_g = 1.5987\ \tfrac{\text{kJ}}{\text{kg}\cdot\text{K}} \qquad v_1 = v_g = 0.0482\ \tfrac{\text{m}^3}{\text{kg}}
$$

**State 3:** saturated liquid, $$P_3 = 13.02\ \text{bar}$$, $$T_3 = 50^\circ\text{C}$$

$$
h_3 = h_f = 269.85\ \tfrac{\text{kJ}}{\text{kg}}
$$

**State 4:** $$P_4 = 3.73\ \text{bar}$$, $$T_4 = 5^\circ\text{C}$$, $$h_4 = h_3 = 269.85\ \tfrac{\text{kJ}}{\text{kg}}$$

$$
x_4 = \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85\ \tfrac{\text{kJ}}{\text{kg}} - 206.51\ \tfrac{\text{kJ}}{\text{kg}}}{366.52\ \tfrac{\text{kJ}}{\text{kg}} - 206.51\ \tfrac{\text{kJ}}{\text{kg}}} = 0.396
$$

**State 2s:**

$$
s_{2s} = s_1 = 1.5987\ \tfrac{\text{kJ}}{\text{kg}\cdot\text{K}}
$$

Since $$s_f < s_{2s} < s_g$$ at the condenser pressure, state 2s is a saturated liquid-vapor mixture:

$$
x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = 0.972
$$

$$
h_{2s} = h_f + x_{2s}\left(h_g - h_f\right) = 269.85\ \tfrac{\text{kJ}}{\text{kg}} + 0.972\left(391.98\ \tfrac{\text{kJ}}{\text{kg}} - 269.85\ \tfrac{\text{kJ}}{\text{kg}}\right)
$$

$$
h_{2s} = 388.56\ \tfrac{\text{kJ}}{\text{kg}}
$$

**State 2:** using the compressor isentropic efficiency,

$$
\eta_c = \frac{h_{2s} - h_1}{h_2 - h_1} \quad\rightarrow\quad h_2 = \frac{h_{2s} - h_1}{\eta_c} + h_1 = \frac{388.56\ \tfrac{\text{kJ}}{\text{kg}} - 366.52\ \tfrac{\text{kJ}}{\text{kg}}}{0.75} + 366.52\ \tfrac{\text{kJ}}{\text{kg}}
$$

$$
h_2 = 395.91\ \tfrac{\text{kJ}}{\text{kg}}
$$

**R-1234yf State Table:**

| State | Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---:|---:|---:|---:|---:|
| 1 | Saturated vapor, compressor inlet | 3.73 | 5 | 366.52 | 1.5987 | 0.0482 |
| 2s | Isentropic compressor outlet, saturated liquid-vapor mixture ($$x_{2s}$$ = 0.972) | 13.02 | 50 | 388.56 | 1.5987 | |
| 2 | Actual compressor outlet(Superheated Vap.) | 13.02 | >50 | 395.91 | | |
| 3 | Saturated liquid, condenser outlet | 13.02 | 50 | 269.85 | | |
| 4 | Expansion-valve outlet, two-phase mixture ($$x_4$$ = 0.396) | 3.73 | 5 | 269.85 | | |

## Part C: R-1234yf System Performance

**Refrigeration effect:**

$$
q_e = h_1 - h_4 = 366.52\ \tfrac{\text{kJ}}{\text{kg}} - 269.85\ \tfrac{\text{kJ}}{\text{kg}} = 96.67\ \tfrac{\text{kJ}}{\text{kg}}
$$

**Mass flow rate:**

$$
\dot{m}_{1234yf} = \frac{\dot{Q}_e}{q_e} = \frac{6.50\ \text{kW}}{96.67\ \tfrac{\text{kJ}}{\text{kg}}} = 0.0672\ \tfrac{\text{kg}}{\text{s}}
$$

**Compressor power:**

$$
\dot{W}_c = \dot{m}\left(h_2 - h_1\right) = 0.0672\ \tfrac{\text{kg}}{\text{s}}\left(395.91\ \tfrac{\text{kJ}}{\text{kg}} - 366.52\ \tfrac{\text{kJ}}{\text{kg}}\right)
$$

$$
\dot{W}_c = 1.976\ \text{kW}
$$

**Cooling COP:**

$$
COP_R = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50\ \text{kW}}{1.976\ \text{kW}} = 3.29
$$

**Condenser heat-rejection rate:**

$$
\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 6.50\ \text{kW} + 1.976\ \text{kW} = 8.476\ \text{kW}
$$

**Compressor inlet volumetric flow rate:**

$$
\dot{V}_1 = \dot{m}\,v_1 = 0.0672\ \tfrac{\text{kg}}{\text{s}}\left(0.0482\ \tfrac{\text{m}^3}{\text{kg}}\right)
$$

$$
\dot{V}_1 = 0.00324\ \tfrac{\text{m}^3}{\text{s}}
$$

## Part D: Evaluation of Conversion

**1) Mass flow rate:** $$\dot{m}_{R134a} = 0.05031\ \tfrac{\text{kg}}{\text{s}}$$, $$\dot{m}_{1234yf} = 0.0672\ \tfrac{\text{kg}}{\text{s}}$$

$$
\%\ \text{change} = \frac{\dot{m}_{1234yf} - \dot{m}_{R134a}}{\dot{m}_{R134a}} \cdot 100\% = 33.6\%\ \text{increase}
$$

**2) Compressor inlet volumetric flow rate:**

$$
\dot{V}_{1,R134a} = 10.19\ \tfrac{\text{m}^3}{\text{h}}\left(\frac{1\ \text{h}}{3600\ \text{s}}\right) = 0.00283\ \tfrac{\text{m}^3}{\text{s}} \qquad \dot{V}_{1,R1234yf} = 0.00324\ \tfrac{\text{m}^3}{\text{s}}
$$

$$
\%\ \text{change} = \frac{\dot{V}_{1,1234yf} - \dot{V}_{1,R134a}}{\dot{V}_{1,R134a}} \cdot 100\% = 14.5\%\ \text{increase}
$$

**3) Compressor displacement:** with the same volumetric efficiency and rotational speed, $$\dot{V}_1 = \eta_v V_d N$$, so

$$
\frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}} = \frac{0.00324\ \tfrac{\text{m}^3}{\text{s}}}{0.00283\ \tfrac{\text{m}^3}{\text{s}}} = 1.145
$$

The R-1234yf compressor displacement would have to be ~1.145× that of the R-134a compressor.

**4) Compressor power:** $$\dot{W}_{c,134a} = 1.79\ \text{kW}$$, $$\dot{W}_{c,1234yf} = 1.976\ \text{kW}$$

$$
\%\ \text{change} = \frac{\dot{W}_{c,1234yf} - \dot{W}_{c,134a}}{\dot{W}_{c,134a}} \times 100\% = 10.4\%\ \text{increase}
$$

**5) Cooling COP:** $$COP_{c,134a} = 3.63$$, $$COP_{c,1234yf} = 3.29$$

$$
\%\ \text{change} = \frac{COP_{c,1234yf} - COP_{c,134a}}{COP_{c,134a}} \times 100\% = -9.37\%\ \text{decrease}
$$

**6) Condenser heat rejection:** $$\dot{Q}_{c,134a} = 8.29\ \text{kW}$$, $$\dot{Q}_{c,1234yf} = 8.476\ \text{kW}$$

$$
\%\ \text{change} = \frac{\dot{Q}_{c,1234yf} - \dot{Q}_{c,134a}}{\dot{Q}_{c,134a}} \times 100\% = 2.24\%\ \text{increase}
$$

**7) Operating pressures:**

$$
\text{R-1234yf:}\quad
\begin{cases}
P_1 = P_4 = P_{sat}(5^\circ\text{C}) = 3.73\ \text{bar} \\
P_2 = P_3 = P_{sat}(50^\circ\text{C}) = 13.02\ \text{bar}
\end{cases}
$$

$$
\text{R-134a:}\quad
\begin{cases}
P_1 = P_4 = 3.626\ \text{bar} \\
P_2 = P_3 = 13.189\ \text{bar}
\end{cases}
$$

So $$P_1 = P_4$$ increases by 0.104 bar (2.87% increase), and $$P_2 = P_3$$ decreases by 0.169 bar (1.28% decrease).

## Comparison of R-134a and R-1234yf

| Quantity | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Evaporator pressure (bar absolute) | 3.626 | 3.73 | +2.87% |
| Condenser pressure (bar absolute) | 13.189 | 13.02 | −1.28% |
| Compressor pressure ratio | 3.64 | 3.491 | -4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.2% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.0672 | +33.6% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.91 | |
| Compressor power (kW) | 1.79 | 1.976 | +10.4% |
| Cooling COP | 3.63 | 3.29 | −9.37% |
| Condenser heat rejection (kW) | 8.29 | 8.476 | +2.24% |
| Compressor inlet volume flow (m³/s) | 0.00283 | 0.00324 | +14.5% |

## Engineering Discussion

Various changes need to be made to the system to accomodate the new R-1234yf refrigerant.
- Expansion valve: mass flow is higher and the pressure drop from state 3 to state 4 is smaller, so the expansion valve would need resizing/retuning to accomodate the larger mass flow.
- Compressor: needs about 15% more displacement (1.145x), and requires about 10% more power to run.
- Condenser: has to reject 2.24% more heat (8.476 vs 8.29 kW) at the same 50 °C. That calls for a slightly bigger condenser or more airflow over it. If neither is added, the condensing temperature rises, which is held constant for this analysis.
- Refrigerant lines and heat exchangers: The mass flow is 33.6% higher, and the suction-side volume flow is 14.5% higher. In a real system, higher flow through the same tubes would mean bigger pressure drops; line sizes and the evaporator's internal flow passages may need to change.

