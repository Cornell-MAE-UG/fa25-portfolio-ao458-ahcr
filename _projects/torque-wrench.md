---
layout: project
title: Torque Wrench Design Project
description: MAE 3270 Design Project
image: /assets/images/figure3.png
---
# MAE 3270 Design Project

Group Members: Jenny Wu, Azra Ozgen, Anya Besana

---

## The Baseline Design

### Hand Calculation Results

```matlab
name = ’M42 Steel’; % material name
M = 600; % max torque (in-lbf)
L = 16; % length from drive to where load applied (inches)
h = 0.45; % width
b = 0.5; % thickness
E = 32.E6; % Young’s modulus (psi)
nu = 0.29; % Poisson’s ratio
su = 370.E3; % tensile strength use yield or ultimate depending on material (psi)
KIC = 15.E3; % fracture toughness (psi sqrt(in))
sfatigue = 150.e3; % fatigue strength from Granta for 10^5 cycles, R = -1 (used roughly
rho = 0.29 % pound per cubic inch
cost = 6 % dollars per pound
recyclable = ’yes’ % look for check mark
fresh_water_resistance = ’acceptable’ % from database
machinability = ’average’ % machinability rating
```

**Outputs:**

**Stress and deflection analysis**\
load point deflection = 0.421 in (fails this criterion)\
max normal stress = 35.56 ksi

**Safety factor results**\
safety factor for strength = 10.4\
safety factor for crack growth = 1.06 (fails this criterion)\
safety factor for fatigue = 4.22

**Environmental and economic factors**\
weight = 1.04 lb\
material cost = 6.26\
Recyclable, yes\
Resistance to fresh water corrosion, acceptable\
machinability rating, average

---

### FEM/Ansys Results

**Normal stress:**

<!-- 📷 INSERT IMAGE: Figure 1 -->
<p align="center">
  <img src="{{ site.baseurl }}/assets/images/figure1.png" alt="Figure 1: maximum and minimum normal stress from FEM analysis" width="700">
</p>
<p align="center"><em>Figure 1: maximum and minimum normal stress from FEM analysis</em></p>

- Maximum normal stress of 96156psi occurring at the boundary where the drive meets the handle.

**Deflection:**

<!-- 📷 INSERT IMAGE: Figure 2 -->
<p align="center">
  <img src="{{ site.baseurl }}/assets/images/figure2.png" alt="Figure 2: total deformation from FEM analysis" width="700">
</p>
<p align="center"><em>Figure 2: total deformation from FEM analysis</em></p>

- Maximum deflection of 0.4667in located at load point.

---

### Questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

- The FEM calculated maximum normal stress was 96.156 ksi compared to 35.56 ksi from the hand calculations. This is approximately 170.4% higher. The hand calculations assume that the handle is clamped at the end to simplify the analysis. The FEM analysis instead models the drive as clamped and accounts for the stress concentration where the drive meets the handle. This localized stress is not captured by the simplified beam model.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

- The FEM calculated displacement was 0.4667 in compared to 0.421 in from the hand calculations. This is approximately 10.9% higher. The difference is likely due to the different boundary conditions and the additional geometry included in the FEM model. Modeling the handle as clamped rather than the drive results in a smaller predicted displacement.

---

## The New Design

### Results from MATLAB Code for Hand Calculations

Chosen Material: Chromium-Nickel Alloy, 50Cr-50Ni, as cast

load point deflection = 1.040 in\
max normal stress = 39.25 ksi

**Safety factor results**\
safety factor for strength = 2.3\
safety factor for crack growth = 7.89\
safety factor for fatigue = 1.53

**Environmental and economic factors**\
weight = 1.37 lb\
material cost = \$9.48\
Recyclable, yes\
machinability rating, moderate

- The redesigned wrench has a width of 0.42 in, a thickness of 0.52 in and a handle length of 22 in. Increasing the handle length allows for greater deflection and improves the sensitivity of the torque wrench. The redesigned wrench is slightly heavier and more expensive than the baseline design but provides a significantly higher safety factor against crack growth. The selected material is recyclable and has fair to moderate machinability. It is rated as “Slightly Susceptible” for “Stress Corrosion Cracking”.
- This material was selected primarily for its high fracture toughness. It allows the redesigned wrench to satisfy the analytical crack growth requirement while maintaining sufficient flexibility to achieve the desired deflection.

---

### CAD: [https://a360.co/4ty0Vdj](https://a360.co/4ty0Vdj)

<!-- 📷 INSERT IMAGE: Figure 3 -->
<p align="center">
  <img src="{{ site.baseurl }}/assets/images/figure3.png" alt="Figure 3: CAD model of the redesigned wrench" width="700">
</p>
<p align="center"><em>Figure 3: CAD model of the redesigned wrench</em></p>

<!-- 📷 INSERT IMAGE: Figure 4 -->
<p align="center">
  <img src="{{ site.baseurl }}/assets/images/figure4.png" alt="Figure 4: Dimensioned engineering drawing" width="700">
</p>
<p align="center"><em>Figure 4: Dimensioned engineering drawing</em></p>

The wrench handle has a rectangular cross section with a width of 0.42 in (10.67 mm) and a thickness of 0.52 in (13.21 mm). The handle length is 22 in while the overall CAD model length is 22.25 in (565.15 mm). The additional 0.25 in accounts for the drive geometry.

---

### FEM/Ansys Results

**Boundary Conditions:**

<!-- 📷 INSERT IMAGE: Figure 5 -->
<p align="center">
  <img src="{{ site.baseurl }}/assets/images/figure5.png" alt="Figure 5: Applied FEM boundary conditions" width="700">
</p>
<p align="center"><em>Figure 5: Applied FEM boundary conditions</em></p>

- Displacement on faces of drive set to zero
- A force of 26.97 lbf was applied to the end face of the handle to produce a nominal torque of 600 in·lbf using a 22.25 in moment arm.

**Deflection:**

<!-- 📷 INSERT IMAGE: Figure 6 -->
<p align="center">
  <img src="{{ site.baseurl }}/assets/images/figure6.png" alt="Figure 6: Total deformation of the redesigned wrench" width="700">
</p>
<p align="center"><em>Figure 6: Total deformation of the redesigned wrench</em></p>

- Maximum deflection of 1.1336 in located at load point.

**Normal Stress Contour Plot:**

<!-- 📷 INSERT IMAGE: Figure 7 -->
<p align="center">
  <img src="{{ site.baseurl }}/assets/images/figure7.png" alt="Figure 7: Normal stress distribution of the redesigned wrench" width="700">
</p>
<p align="center"><em>Figure 7: Normal stress distribution of the redesigned wrench</em></p>

- Maximum normal stress of 82.072 ksi occurring at the boundary where the drive meets the handle.

Both methods predicted a deflection greater than 1 inch and therefore satisfy the deflection requirement. The redesigned wrench achieved a FEM deflection of 1.1336 in compared to 0.4667 in for the baseline design. This represents a 142.9% increase in deflection and improves the sensitivity of the wrench.

The FEM deflection was approximately 9.0% higher than the hand-calculated deflection. The maximum FEM normal stress was approximately 109.1% higher than the hand-calculated stress. These differences are primarily attributed to the more detailed geometry and localized stress concentrations captured by the FEM model.

Although the hand calculations satisfy all four numerical design requirements, the FEM analysis revealed a significant stress concentration at the drive-to-handle connection. Using the maximum FEM normal stress of 82.072 ksi gives an estimated local fatigue safety factor of 0.73 and a strength safety factor of 1.12 using the same strength value as the hand calculations. Both are below the required minimum values. Further design iterations could include adding a fillet at the connection to reduce localized stress while maintaining the desired handle deflection. Additional FEM analysis would be needed to verify these improvements before manufacturing.

---

## 5.2.2 Reflection

This design would clearly be just a first step. A lot of other factors would come into the process and a lot to know. Address the questions below with a few lines for each question.

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

- Creating smoother curves would make the torque wrench easier to grip, and would also aesthetically look nicer. Economically, though our material cost is only \$9.48, we would have to factor in the cost of machining it as well, so the selling price would have to increase. Since our product is made of Chromium Nickel Alloy, it would last a long time and would not have to be replaced often, making it a sustainable choice for customers. Other safety factors could include the impact force of accidentally dropping the torque wrench or how the material reacts in very high and low temperatures.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

- We would need to learn more about taking a design from a CAD model to an actual manufactured product. Our calculations and simulations provide a good starting point but do not account for every manufacturing limitation. We would want to better understand machining processes and how tolerances affect the final product. We would also need to learn how to properly calibrate and physically test the wrench to ensure it is accurate and safe to use.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

- We would reach out to engineers and machinists who have experience designing and manufacturing similar products. Some of the most valuable things we have learned through our engineering projects have come from working with others and building things ourselves. We would also look through technical literature and industry standards to strengthen our understanding. We think physically building and testing prototypes would be especially valuable because it would expose us to problems that we might not encounter through simulations alone.

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

- One of our favorite parts of engineering is that there is always something new to learn. We often go into a project thinking we have a good understanding of how something will work only to discover something we had never considered. This project was a good example of that because our FEM results revealed limitations in our hand calculations. Throughout our career we want to challenge ourselves by taking on unfamiliar projects and learning from the people around us. We never want to become so comfortable with what we already know that we stop looking for ways to improve.

---

## Appendix

### MATLAB Code for Hand Calculations

```matlab
% matlab for ansys torque wrench
% inputs
name = 'Chromium-Nickel Alloy, 50Cr-50Ni, as cast'; % material name
M = 600; % max torque (in-lbf)
L = 22; % length from drive to where load applied (inches)
h = 0.42; % width
b = 0.52; % thickness
E = 29.E6; % Young's modulus (psi)
nu = 0.26; % Poisson's ratio
su = 92.E3; % tensile strength (psi)
KIC = 123.E3; % fracture toughness (psi sqrt(in))
sfatigue = 60.e3; % fatigue strength from Granta for 10^5 cycles, R = -1 (used roughly)
rho = 0.286; % pound per cubic inch
cost = 6.90; % dollars per pound
recyclable = 'yes'; % look for check mark
machinability = 'fair to moderate'; % machinability rating
% calculations
I = (b*h^3)/12; % moment of inertia (in^4)
P = M/L; % load at max torque (lbf)
delta = (P*L^3)/(3*E*I); % load point deflection (in)
s_max = M*(h/2)/I; % max normal stress (psi)
a = 0.04; % assumed crack length (in)
F = 1.12; % geometry factor
K_applied = F*s_max*sqrt(pi*a); % applied stress intensity (psi sqrt(in))
x_strength = su/s_max; % safety factor for strength
x_crack = KIC/K_applied; % safety factor for crack growth
x_fatigue = sfatigue/s_max; % safety factor for fatigue
weight = rho*b*h*L; % lb
material_cost = cost*weight; % dollars
% outputs
fprintf("Analysis for " + name + "\n")
fprintf('')
fprintf('load point deflection = %.3f in', delta)
if delta < 1, fprintf(' (FAIL)'); end % deflection should be greater than 1
fprintf('\n')
fprintf('max normal stress = %.2f ksi\n\n', s_max/1e3)
fprintf('Safety factor results\n')
fprintf('safety factor for strength = %.1f\n', x_strength)
if x_strength < 2, fprintf(' (FAIL)'); end
fprintf('\n')
fprintf('safety factor for crack growth = %.2f', x_crack)
if x_crack < 2, fprintf(' (FAIL)'); end % need safety factor of 2 for crack growth
fprintf('\n')
fprintf('safety factor for fatigue = %.2f', x_fatigue)
if x_fatigue < 1.5, fprintf(' (FAIL)'); end % need safety factor of 1.5 for fatigue stress
fprintf('\n')
fprintf('\n')
fprintf('Environmental and economic factors\n')
fprintf('weight = %.2f lb\n', weight)
fprintf('material cost = $%.2f\n', material_cost)
fprintf('Recyclable, %s\n', recyclable)
fprintf('machinability rating, %s\n', machinability)
```
