---
layout: project
title: "Automotive Air-Conditioning Refrigerant Conversion"
description: "Thermodynamic analysis and performance evaluation of an R-134a to R-1234yf refrigerant conversion."
technologies: [Thermodynamics, Automotive Engineering, System Analysis]
image: /assets/images/refrigeration-cover.jpg
imagealt: "Automotive air-conditioning system"
featured: true
---

*Cover image credit: [O'Reilly Auto Parts](https://www.oreillyauto.com/how-to-hub/how-do-vehicle-ac-systems-work).*

## Project Overview

One of the most important parts of a car's comfort package is the AC system, which pulls heat from the cabin and transfers it to the outside environment. Historically, R-134a has been used as the main refrigerant in vehicles everywhere, but due to its high global warming potential, or GWP, manufacturers have begun looking at an alternative refrigerant: R-1234yf, which, according to the US EPA, has a 99.72% lower GWP when compared to R-134a. However, that doesn't mean that we can immediately replace R-134a in vehicles. R-1234yf has different thermodynamic properties when compared to R-134a, so we first need to verify its effects on performance and how components in the automotive AC system might need to change to accommodate it. 

Thus, the goal of this project is to evaluate the conversion from R-134a to R-1234yf in an automotive AC system while maintaining constant cooling capacity and operating temperatures. We will do this by comparing operating pressures, refrigeration effects, mass flow rate, compressor power, coefficient of performance, and heat rejection requirements for both R-134a and R-1234yf.

## System Description

### Vapor-Compression Refrigeration Cycle

The automotive AC system uses a vapor-compression refrigeration cycle, which consists of a compressor, condenser, expansion valve, and evaporator. The compressor provides the work used to transfer the thermal energy from the passenger cabin to the surroundings. The refrigerant circulates through these components using the following sequence:

| Process | Component | Description |
|---|---|---|
| 1 → 2 | Compressor | Work compresses refrigerant, increasing pressure, temperature, and enthalpy |
| 2 → 3 | Condenser | Refrigerant rejects heat to surroundings at constant pressure and condenses into a saturated liquid |
| 3 → 4 | Expansion valve | Refrigerant undergoes isenthalpic throttling, reducing pressure and temperature and producing a liquid-vapor mixture |
| 4 → 1 | Evaporator | Refrigerant absorbs heat from passenger cabin at constant pressure, returning to a saturated vapor |

Here is an image of the cycle for better understanding:

![Vapor-compression refrigeration cycle]({{ '/assets/images/refrigeration-cycle.png' | relative_url }})

*Figure 1. Schematic of the automotive vapor-compression refrigeration cycle.*

### Design Requirements and Assumptions

Both refrigeration cycles will be subject to the same requirements and assumptions to simplify the analysis and to isolate the effects of the refrigerants themselves. Below are the requirements and assumptions we will be using:

| Design Parameter | Specified Value |
|---|---:|
| Evaporator cooling capacity, $\dot{Q}_e$ | 6.50 kW |
| Evaporator saturation temperature, $T_e$ | 5°C |
| Condenser saturation temperature, $T_c$ | 50°C |
| Compressor isentropic efficiency, $\eta_c$ | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion valve process | Isenthalpic |

- Steady state
- Negligible pressure losses
- Refrigerant enters the compressor as saturated vapor
- The refrigerant exits the condenser as saturated liquid
- Negligible heat transfer across the compressor and expansion valve 
- Expansion valve enthalpy is constant
- Ignore changes in KE and PE
- Compressor rotational speed and volumetric efficiency are constant

Because of these assumptions, we can use the following relationships to help us compare the two refrigerants.

$$
P_1 = P_4 = P_e
$$

$$
P_2 = P_3 = P_{2s} = P_c
$$

## Part A: Operating Pressures

First, we need to calculate the operating pressures of R-1234yf in comparison to R-134a at the specified temperatures. To do this, we will use the saturated temperature property tables. Because pressure losses are assumed to be negligible, we can also assume that the refrigeration cycle operates at two distinct pressure levels at $5^\circ\text{C}$ and $50^\circ\text{C}$.

### A.1 $\rightarrow$ Evaporator Pressure

The evaporator operates at a saturation temperature of $5^\circ\text{C}$, and from the R-1234yf saturated-temperature table:

$$
P_1 = P_4 = P_{\text{sat}}(5^\circ\text{C})
$$

$$
\boxed{P_1 = P_4 = 3.73075\ \text{bar}}
$$

We have found the pressure in the evaporator. 

### A.2 $\rightarrow$ Condenser Pressure

The condenser operates at a saturation temperature of $50^\circ\text{C}$, and from the same property table as A.1:

$$
P_2 = P_3 = P_{\text{sat}}(50^\circ\text{C})
$$

$$
\boxed{P_2 = P_3 = 13.023\ \text{bar}}
$$

This is the pressure in the condenser.

### A.3 $\rightarrow$ Compressor Pressure Ratio & Comparison

Because the compressor pressure ratio is defined as the ratio of absolute discharge pressure to absolute suction pressure, we can use the following equation to find the compressor pressure ratio:

$$
r_p = \frac{P_2}{P_1}
$$

Let's substitute the operating pressures and see what we get:

$$
r_p = \frac{13.023}{3.73075}
$$

$$
\boxed{r_p = 3.491}
$$

Next, we'll compare it to the pressure ratio of R-134a. We'll calculate the percent change in the evaporator, condenser, and overall compressor pressure ratio relative to the given R-134a values:

$$
\%\Delta P = \frac{P_{\text{R-1234yf}}-P_{\text{R-134a}}}{P_{\text{R-134a}}}\times100
$$

| Operating Parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Evaporator pressure (bar abs.) | 3.626 | 3.731 | +2.89% |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | −1.26% |
| Compressor pressure ratio | 3.64 | 3.491 | −4.09% |

Under identical evaporator and condenser saturation temperatures, R-1234yf has a higher evaporator pressure but lower condenser pressure than R-134a, with differences shown in the table above. This results in a lower compressor pressure ratio. That said, a reduction in pressure ratio does not mean a reduction in power consumption. We also need to check the required mass flow rate and the specific enthalpy rise across the compressor.

## Part B: Thermodynamic State Analysis

Now that we have the operating pressures of the refrigeration cycle, we can determine the thermodynamic properties at each state using the appropriate R-1234yf property table.

### B.1 $\rightarrow$ State 1: Compressor Inlet Properties

Recall that the refrigerant enters the compressor as a saturated vapor at $5^\circ\text{C}$ and that there is no suction superheat. With this information, we can find the saturated vapor properties directly from the vapor values on the sat-temp table.

$$
h_1 = h_g = 366.52\ \text{kJ/kg}
$$

$$
s_1 = s_g = 1.5987\ \text{kJ/(kg}\cdot\text{K)}
$$

$$
v_1 = v_g = 0.048235\ \text{m}^3/\text{kg}
$$

### B.2 $\rightarrow$ State 3: Condenser Outlet Enthalpy 

Next, recall that refrigerant exits the condenser as a saturated liquid at $50^\circ\text{C}$ with no liquid subcooling. Once again, we can use this information to find the enthalpy directly from the liquid values on the sat-temp table.

$$
h_3 = h_f = 269.85\ \text{kJ/kg}
$$

### B.3 $\rightarrow$ State 4: Expansion Valve Outlet Enthalpy & Quality

The expansion valve operates isenthalpically, which means $h_4 = h_3$. Thus, 

$$
h_4 = 269.85\ \text{kJ/kg}
$$

With this and the property values of the sat-temp table at $5^\circ\text{C}$, we can determine the phase and vapor quality at State 4:

| Property | Value (kJ/kg) |
|---|---:|
| Saturated liquid enthalpy, $h_f$ | 206.51 |
| Saturated vapor enthalpy, $h_g$ | 366.52 |
| Expansion valve outlet enthalpy, $h_4$ | 269.85 |

Because $h_f < h_4 < h_g$, State 4 lies within the saturation dome and is a liquid-vapor mixture. This means we need to calculate the quality, which we can do by rearranging the mixture enthalpy equation:

$$
h_4 = h_f + x_4(h_g-h_f) \space \rightarrow \space x_4 = \frac{h_4-h_f}{h_g-h_f}
$$

Substituting the values:

$$
x_4 = \frac{269.85-206.51}{366.52-206.51}
$$

$$
\boxed{x_4 = 0.3959}
$$

This means around 39.59% of the refrigerant entering the evaporator is vapor by mass, while the remaining 60.41% is liquid.

### B.4 $\rightarrow$ State $h_s$: Isentropic Compressor Outlet Enthalpy

Before calculating the compressor outlet enthalpy, let's find the theoretical discharge enthalpy $s_{2s}$, which assumes isentropic compression. Because entropy remains constant during an isentropic process:

$$
s_{2s} = s_1 = 1.5987\ \text{kJ/(kg}\cdot\text{K)}
$$

$$
P_{2s} = P_2 = 13.023\ \text{bar}
$$

We know that $P_{2s} = P_2$ because State $2_s$ is the hypothetical outlet of an ideal compressor with the same inlet and outlet pressures as the actual compressor.

Now, let's determine the phase to figure out which property table to use. Using the saturated-temperature table at 50°C, we obtain the following properties:

| Property | Value |
|---|---:|
| $s_f$ (kJ/kg·K) | 1.2312 |
| $s_g$ (kJ/kg·K) | 1.6092 |
| $h_f$ (kJ/kg) | 269.85 |
| $h_g$ (kJ/kg) | 391.98 |

$$
1.2312 < 1.5987 < 1.6092
$$

$$
s_f < s_{2s} < s_g
$$

Therefore, State 2s lies within the saturation dome and is a saturated mixture rather than a superheated vapor. Let's determine its enthalpy by finding the quality and interpolating. Starting with the mixture entropy equation:

$$
s_{2s} = s_f + x_{2s}(s_g-s_f) \space \rightarrow \space x_{2s} = \frac{s_{2s}-s_f}{s_g-s_f}
$$

$$
x_{2s} = \frac{1.5987-1.2312}{1.6092-1.2312} = \boxed{0.9722}
$$

Using the calculated quality, we can now interpolate between the saturated liquid and vapor enthalpies at 50°C.

$$
h_{2s} = h_f + x_{2s}(h_g-h_f)
$$

$$
h_{2s} = 269.85 + 0.97222(391.98-269.85) = \boxed{388.59\ \text{kJ/kg}}
$$

Even though the entropy is constant in an ideal scenario, the increase in pressure results in an increase in specific enthalpy.

### B.5 $\rightarrow$ State 2: Actual Compressor Outlet Enthalpy

Recall the compressor has an efficiency of 75%, meaning we have to use the following equation:

$$
\eta_c = \frac{h_{2s}-h_1}{h_2-h_1}
$$

Now isolate $h_2$ to solve for actual discharge enthalpy:

$$
h_2 = h_1 + \frac{h_{2s}-h_1}{\eta_c}
$$

Substituting the appropriate values yields:

$$
h_2 = 366.52 + \frac{388.5875-366.52}{0.75} = \boxed{395.94\ \text{kJ/kg}}
$$

From the sat-temp tables, the saturated vapor enthalpy at condenser pressure ($50^\circ\text{C}$) is 391.98 kJ/kg, so $h_2 > h_g$. Therefore, unlike the ideal state, the actual compressor outlet state is a superheated vapor. The extra enthalpy is due to the extra work required by the non-ideal compressor. 

### B.6 — Thermodynamic State Summary

<div class="wide-table" markdown="1">

| State | Pressure (bar abs.) | Temperature (°C) | Phase | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) | Quality |
|---|---:|---:|---|---:|---:|---:|---:|
| 1 | 3.731 | 5 | Saturated vapor | 366.52 | 1.5987 | 0.048235 | 1 |
| 2s | 13.023 | 50 | Saturated mixture | 388.59 | 1.5987 | — | 0.9722 |
| 2 | 13.023 | >50 | Superheated vapor | 395.94 | — | — | — |
| 3 | 13.023 | 50 | Saturated liquid | 269.85 | — | — | 0 |
| 4 | 3.731 | 5 | Saturated mixture | 269.85 | — | — | 0.3959 |

</div>

## Part C: System Performance

We can now evaluate the performance of the R-1234yf refrigeration cycle while maintaining the desired 6.5 kW cooling capacity!

### C.1 $\rightarrow$ Refrigeration Effect

The refrigeration effect is the amount of heat absorbed by the evaporator refrigerant per unit mass, so we use the equation:

$$
q_e = h_1-h_4
$$

Substituting the appropriate values yields: 

$$
q_e = 366.52-269.85 = \boxed{96.67\ \text{kJ/kg}}
$$

### C.2 $\rightarrow$ Required Refrigerant Mass Flow Rate

Now, let's apply the steady-flow energy balance to the evaporator and rearrange for mass flow rate:

$$
\dot{Q}_e = \dot{m}(h_1-h_4) \space \rightarrow \space \dot{m} = \frac{\dot{Q}_e}{q_e}
$$

Substituting:

$$
\dot{m} = \frac{6.50}{96.67} = \boxed{0.06724\ \text{kg/s}}
$$

### C.3 $\rightarrow$ Compressor Power

Assuming negligible heat transfer and changes in KE and PE across the compressor, we can use the following equation and substitute the appropriate values:

$$
\dot{W}_c = \dot{m}(h_2-h_1)
$$

$$
\dot{W}_c = 0.06724(395.94-366.52) = \boxed{1.978\ \text{kW}}
$$

### C.4 $\rightarrow$ Cooling Coefficient of Performance (COP)

The cooling coefficient of performance is the ratio of the cooling capacity to the required compressor power.

$$
COP_R = \frac{\dot{Q}_e}{\dot{W}_c}
$$

$$
COP_R = \frac{6.50}{1.978} = \boxed{3.286}
$$

This means that for every 1 kJ of work supplied to the compressor, the system removes 3.286 kJ of heat from the passenger cabin.

### C.5 $\rightarrow$ Condenser Heat Rejection

Now let's apply the first law of thermodynamics to the entire refrigeration cycle:

$$
\dot{Q}_c = \dot{Q}_e+\dot{W}_c
$$

$$
\dot{Q}_c = 6.50+1.978 = \boxed{8.478\ \text{kW}}
$$

### C.6 $\rightarrow$ Compressor Inlet Volumetric Flow Rate

Finally, the compressor inlet's volumetric flow rate is determined using the following equation, which we can then convert to cubic meters per hour:

$$
\dot{V}_1 = \dot{m}v_1
$$

$$
\dot{V}_1 = (0.06724)(0.048235) = \boxed{0.003243\ \text{m}^3/\text{s}}
$$

$$
\dot{V}_1 = 0.003243(3600) = \boxed{11.68\ \text{m}^3/\text{h}}
$$

## Part D: Engineering Evaluation

With that, we have determined the thermodynamic properties and system performance of R-1234yf! Now, we can compare the proposed system with the original R-134a system to figure out what switching would mean from an engineering standpoint.

### D.1 $\rightarrow$ Performance Comparison

Let's calculate the percentage change of each parameter with R-134a as our baseline. This will help us qualitatively evaluate what it means to switch from R-134a to R-1234yf:

$$
\%\Delta = \frac{X_{\text{R-1234yf}}-X_{\text{R-134a}}}{X_{\text{R-134a}}}\times100
$$

| Performance Parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator pressure (bar abs.) | 3.626 | 3.731 | +2.89% |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | -1.26% |
| Compressor pressure ratio | 3.64 | 3.491 | -4.09% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | N/A |
| Compressor power (kW) | 1.79 | 1.978 | +10.50% |
| Cooling COP | 3.63 | 3.286 | -9.48% |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +2.27% |
| Compressor inlet volumetric flow rate (m³/h) | 10.19 | 11.68 | +14.62% |
| Expansion valve outlet quality | 0.329 | 0.3959 | +20.33% |

The compressor discharge enthalpy doesn't have a result because the two refrigerants use different property tables, so the results are not directly comparable. It's better to evaluate the enthalpy differences using system performance. Below are some of the calculations for the most important parameters as well as what the result means.

### D.2 $\rightarrow$ Refrigeration Effect and Mass Flow Rate

Because R-1234yf has a lower refrigeration effect than R-134a, each kilogram of refrigerant absorbs less heat in comparison. This means the mass flow rate has to increase. The percentage change in mass flow rate is:

$$
\%\Delta\dot{m} = \frac{0.06724-0.05031}{0.05031}\times100 = \boxed{+33.65\%}
$$

This means that in order to maintain the same cooling capacity as the R-134a system of 6.50 kW, the R-1234yf system must circulate approximately 33.65% more refrigerant mass per unit time.

### D.3 $\rightarrow$ Volumetric Flow Rate and Compressor Displacement

Although R-1234yf has a smaller specific volume at the compressor inlet, the volumetric flow is actually greater in comparison to R-134a because of the mass flow increase. The percentage change in the compressor inlet's volumetric flow rate is:

$$
\%\Delta\dot{V}_1 = \frac{11.68-10.19}{10.19}\times100 = \boxed{+14.62\%}
$$

Next, the compressor inlet's volumetric flow rate is related to compressor displacement through:

$$
\dot{V}_1=\eta_v V_d N
$$

Note that $\eta_v$ is the compressor volumetric efficiency, $V_d$ is the compressor displacement per revolution, and $N$ is the compressor rotational speed. If we assume that rotational speed and volumetric efficiency are constant:

$$
\frac{V_{d,\text{R-1234yf}}}{V_{d,\text{R-134a}}} = \frac{\dot{V}_{1,\text{R-1234yf}}}{\dot{V}_{1,\text{R-134a}}}
$$

$$
\frac{V_{d,\text{R-1234yf}}}{V_{d,\text{R-134a}}} = \frac{11.68}{10.19} = \boxed{1.1462}
$$

Thus, the compressor displacement must increase by about 14.62% to keep up with R-134a's cooling capacity.

### D.4 $\rightarrow$ Compressor Power

Even though the R-1234yf system operates at a lower pressure ratio and requires less compressional work, it consumes more power due to the increased mass flow rate. This means that R-1234yf is less efficient from an engineering standpoint, because it would increase fuel consumption or reduce the driving range of an EV while using AC. We can see this in the percentage change in compressor power:

$$
\%\Delta\dot{W}_c = \frac{1.978-1.79}{1.79}\times100 = \boxed{+10.50\%}
$$

### D.5 $\rightarrow$ Cooling Coefficient of Performance

For every kilojoule of compressor work supplied, R-134a removes 3.63 kJ of heat from the passenger cabin, as compared to R-1234yf only removing 3.286 kJ. This results in a decrease in the coefficient of performance, which means the new system is less energy efficient under the specified conditions, just like we thought in D.4. Although the work required decreased, the refrigeration effect also decreased significantly, resulting in a lower COP. The percentage change in cooling COP is:

$$
\%\Delta COP_R = \frac{3.286-3.63}{3.63}\times100 = \boxed{-9.48\%}
$$

### D.6 $\rightarrow$ Condenser Heat Rejection

R-1234yf has greater condenser heat rejection because R-1234yf requires more compressor power than R-134a, despite the fact that both systems provide the same cooling capacity. The percentage change in condenser heat rejection is:

$$
\%\Delta\dot{Q}_c = \frac{8.478-8.29}{8.29}\times100 = \boxed{+2.27\%}
$$

This means that the existing condenser needs to be re-checked, since we aren't sure that it can accommodate the increased heat rejection and still maintain $50^\circ\text{C}$. Changes may need to be made to the condenser airflow or heat-transfer surface area.

### D.7 $\rightarrow$ Operating Pressure Changes

Remember Part A? Converting to R-1234yf increases the evaporator pressure by 2.89% and decreases the condenser pressure by 1.26%, so the compressor pressure ratio decreases by around 4.09%. Below are the calculations for the pressure difference across the expansion valve for each refrigerant:

$$
\Delta P_{\text{R134a}}=13.189-3.626 = \boxed{9.563\ \text{bar}}
$$

$$
\Delta P_{\text{1234yf}}=13.023-3.73075 = \boxed{9.29225\ \text{bar}}
$$

### D.8 $\rightarrow$ Required Component Modifications

Given all of this information, there are a few changes we need to make to the components of the system. 

Firstly, the original compressor may not be able to provide the required cooling capacity if it maintains the same rotational speed and volumetric efficiency. Based on the calculated volumetric flow rate, the compressor would likely need to be adjusted to have around 14.62% more displacement. It must also accommodate around 10.5% more power consumption. We can do this by increasing compressor displacement, lubrication and cooling, shaft/bearing load capacity, etc.  

Next, the expansion valve will have a 33.65% higher mass flow rate while operating across a smaller pressure difference. Additionally, the thermodynamic properties of R-1234yf are different from R-134a as the vapor quality at the expansion valve outlet increases from 0.329 to 0.3959, which changes the behavior of the refrigerant during throttling. To counter this, we may need to resize the expansion valve or recalibrate it to maintain the desired flow rate and evaporator operating conditions, but the exact adjustments can't be determined without extra information.

Finally, the condenser needs to handle around 2.27% more heat rejection, so we would need to see if it can still maintain the specified condensation temperature.

## Conclusion

This evaluation tells us that maintaining cooling capacity and operating temperatures does not mean the same thing as identical refrigeration system performance. Instead, we need to think about the thermodynamic properties and individual system performance metrics. In the specified conditions, R-1234yf has a lower refrigeration effect and thus a lower COP than R-134a, which means that the system needs a 33.65% increase in refrigerant mass flow rate, a 14.62% increase in compressor displacement, and a 10.5% increase in compressor power. To accommodate these increases, we might need to modify the compressor, the expansion valve, and the condenser instead of simply switching out the refrigerant. Despite all of this, R-1234yf remains a viable candidate for AC refrigerant because we need to think about more than just COP. Although R-134a is more efficient, R-1234yf has it beat in terms of environmental impact and meeting regulatory standards. 

Also note that this analysis does not take all factors into account. Actual automotive systems don't have fixed saturation temps, constant compressor efficiency, or zero superheat and subcooling, so we would need to analyze this even more to figure out how it would perform under varying conditions. 

## References

1. Cornell University, MAE 2210 Thermodynamics. *Automobile Air-Conditioning System: R-134a Baseline and Conversion to R-1234yf*. Fall 2026. Course assignment.

2. Cornell University, MAE 2210 Thermodynamics. *R-1234yf Property Tables*. Fall 2026. Course-provided Excel workbook containing thermodynamic property data sourced from Chemours Opteon™ YF refrigerant tables.

3. Cornell University, School of Mechanical and Aerospace Engineering. *Portfolio Instructions*. Fall 2026.

4. U.S. Environmental Protection Agency. [Acceptable Refrigerants and Their Impacts](https://www.epa.gov/mvac/acceptable-refrigerants-and-their-impacts).

## AI Assistance Disclosure

OpenAI's [ChatGPT](https://chatgpt.com/) was used to assist with Markdown, LaTeX formatting, GitHub Pages configuration, and learning