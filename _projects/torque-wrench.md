---
layout: project
title: Torque Wrench Design Project
description: MAE 3270 Design Project
image: /assets/images/figure3.png
---
<style>
.tw-hero{background:linear-gradient(135deg,#1F5132 0%,#0F2E1C 100%);color:#fff;border-radius:18px;padding:2.6rem 2.2rem;margin:1.5rem 0 1.2rem;box-shadow:0 10px 30px rgba(31,81,50,.28)}
.tw-hero h1{color:#fff;margin:0 0 .6rem;font-size:2.3rem;line-height:1.15;border:none}
.tw-hero p{margin:0;opacity:.92;font-size:1.05rem}
.tw-nav{display:flex;flex-wrap:wrap;gap:.5rem;margin:0 0 2.2rem}
.tw-nav a{background:#f3f4f6;color:#174A2C;padding:.4rem .9rem;border-radius:999px;font-size:.88rem;font-weight:600;text-decoration:none;border:1px solid #e5e7eb}
.tw-nav a:hover{background:#1F5132;color:#fff}
.tw-h2{font-size:1.75rem;margin:2.8rem 0 1.2rem;padding-left:.8rem;border-left:6px solid #1F5132;line-height:1.2}
.tw-h3{font-size:1.25rem;margin:2rem 0 .9rem;color:#174A2C}
.tw-h4{font-size:1rem;margin:1.4rem 0 .7rem;text-transform:uppercase;letter-spacing:.06em;color:#6b7280}
.tw-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:1rem;margin:0 0 1.2rem}
.tw-grid2{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:1.2rem;margin:0 0 1.2rem}
.tw-card{background:#fff;color:#1f2937;border:1px solid #e5e7eb;border-radius:14px;padding:1.1rem 1.2rem;box-shadow:0 2px 10px rgba(0,0,0,.05)}
.tw-card-title{font-weight:700;font-size:.95rem;color:#1F5132;margin:0 0 .6rem;padding-bottom:.5rem;border-bottom:2px solid #DCEBE1}
.tw-row{display:flex;justify-content:space-between;align-items:baseline;gap:.8rem;padding:.42rem 0;border-bottom:1px dashed #e5e7eb;font-size:.93rem}
.tw-row:last-child{border-bottom:none}
.tw-row .k{color:#4b5563}
.tw-row .v{font-weight:700;color:#111827;white-space:nowrap;font-variant-numeric:tabular-nums}
.tw-fail{display:inline-block;background:#fde8e8;color:#B42318;font-size:.75rem;font-weight:700;padding:.12rem .55rem;border-radius:999px;margin-top:.25rem}
.tw-chip{display:inline-block;background:#EEF6F1;color:#174A2C;border:1px solid #BFD9C8;padding:.55rem 1rem;border-radius:12px;font-weight:600;margin:0 0 1rem}
.tw-fig{background:#fff;border:1px solid #e5e7eb;border-radius:14px;padding:.8rem;margin:0 0 1rem;box-shadow:0 2px 10px rgba(0,0,0,.05)}
.tw-fig img{width:100%;height:auto;border-radius:10px;display:block}
.tw-fig figcaption{text-align:center;font-size:.85rem;font-style:italic;color:#6b7280;margin-top:.6rem}
.tw-note{background:#f8f9fb;color:#1f2937;border-left:4px solid #1F5132;border-radius:0 10px 10px 0;padding:.8rem 1rem;margin:.4rem 0 1rem;font-size:.95rem}
.tw-note ul{margin:0;padding-left:1.1rem}
.tw-warn{background:#fff8e6;color:#3f2d00;border:1px solid #f5d98b;border-left:5px solid #e0a100;border-radius:10px;padding:1rem 1.2rem;margin:1rem 0}
.tw-q{background:#fff;color:#1f2937;border:1px solid #e5e7eb;border-radius:14px;padding:1.2rem 1.3rem;margin:0 0 1rem;box-shadow:0 2px 10px rgba(0,0,0,.05)}
.tw-q .q{font-weight:700;color:#174A2C;margin:0 0 .6rem}
.tw-q .a{margin:0;line-height:1.65}
.tw-btn{display:inline-block;background:#1F5132;color:#fff !important;padding:.55rem 1.1rem;border-radius:10px;font-weight:600;text-decoration:none;margin:0 0 1rem}
.tw-btn:hover{background:#174A2C}
.tw-intro{font-style:italic;color:#4b5563;margin:0 0 1.2rem}
.tw-code pre{border-radius:12px;padding:1rem;font-size:.82rem;max-height:520px;overflow:auto}
.tw-divider{border:none;height:1px;background:linear-gradient(90deg,transparent,#e5e7eb,transparent);margin:2.5rem 0}
</style>

<div class="tw-hero">
<h1>MAE 3270 Design Project</h1>
<p>Group Members: Jenny Wu, Azra Ozgen, Anya Besana</p>
</div>

<div class="tw-nav">
<a href="#baseline">The Baseline Design</a>
<a href="#new-design">The New Design</a>
<a href="#reflection">5.2.2 Reflection</a>
<a href="#appendix">Appendix</a>
</div>

<h2 class="tw-h2" id="baseline">The Baseline Design</h2>
<h3 class="tw-h3">Hand Calculation Results</h3>

<div class="tw-code" markdown="1">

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

</div>

<h4 class="tw-h4">Outputs:</h4>

<div class="tw-grid">
<div class="tw-card">
<div class="tw-card-title">Stress and deflection analysis</div>
<div class="tw-row"><span class="k">load point deflection<br><span class="tw-fail">(fails this criterion)</span></span><span class="v">0.421 in</span></div>
<div class="tw-row"><span class="k">max normal stress</span><span class="v">35.56 ksi</span></div>
</div>
<div class="tw-card">
<div class="tw-card-title">Safety factor results</div>
<div class="tw-row"><span class="k">safety factor for strength</span><span class="v">10.4</span></div>
<div class="tw-row"><span class="k">safety factor for crack growth<br><span class="tw-fail">(fails this criterion)</span></span><span class="v">1.06</span></div>
<div class="tw-row"><span class="k">safety factor for fatigue</span><span class="v">4.22</span></div>
</div>
<div class="tw-card">
<div class="tw-card-title">Environmental and economic factors</div>
<div class="tw-row"><span class="k">weight</span><span class="v">1.04 lb</span></div>
<div class="tw-row"><span class="k">material cost</span><span class="v">6.26</span></div>
<div class="tw-row"><span class="k">Recyclable</span><span class="v">yes</span></div>
<div class="tw-row"><span class="k">Resistance to fresh water corrosion</span><span class="v">acceptable</span></div>
<div class="tw-row"><span class="k">machinability rating</span><span class="v">average</span></div>
</div>
</div>

<h3 class="tw-h3">FEM/Ansys Results</h3>

<div class="tw-grid2">
<div>
<h4 class="tw-h4">Normal stress:</h4>
<figure class="tw-fig">
<img src="{{ site.baseurl }}/assets/images/figure1.png" alt="Figure 1: maximum and minimum normal stress from FEM analysis">
<figcaption>Figure 1: maximum and minimum normal stress from FEM analysis</figcaption>
</figure>
<div class="tw-note"><ul><li>Maximum normal stress of 96156psi occurring at the boundary where the drive meets the handle.</li></ul></div>
</div>
<div>
<h4 class="tw-h4">Deflection:</h4>
<figure class="tw-fig">
<img src="{{ site.baseurl }}/assets/images/figure2.png" alt="Figure 2: total deformation from FEM analysis">
<figcaption>Figure 2: total deformation from FEM analysis</figcaption>
</figure>
<div class="tw-note"><ul><li>Maximum deflection of 0.4667in located at load point.</li></ul></div>
</div>
</div>

<h3 class="tw-h3">Questions</h3>

<div class="tw-q">
<p class="q">1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?</p>
<p class="a">The FEM calculated maximum normal stress was 96.156 ksi compared to 35.56 ksi from the hand calculations. This is approximately 170.4% higher. The hand calculations assume that the handle is clamped at the end to simplify the analysis. The FEM analysis instead models the drive as clamped and accounts for the stress concentration where the drive meets the handle. This localized stress is not captured by the simplified beam model.</p>
</div>

<div class="tw-q">
<p class="q">2. How do the FEM and hand calculated displacements compare? If they differ, why?</p>
<p class="a">The FEM calculated displacement was 0.4667 in compared to 0.421 in from the hand calculations. This is approximately 10.9% higher. The difference is likely due to the different boundary conditions and the additional geometry included in the FEM model. Modeling the handle as clamped rather than the drive results in a smaller predicted displacement.</p>
</div>

<hr class="tw-divider">

<h2 class="tw-h2" id="new-design">The New Design</h2>
<h3 class="tw-h3">Results from MATLAB Code for Hand Calculations</h3>

<div class="tw-chip">Chosen Material: Chromium-Nickel Alloy, 50Cr-50Ni, as cast</div>

<div class="tw-grid">
<div class="tw-card">
<div class="tw-row"><span class="k">load point deflection</span><span class="v">1.040 in</span></div>
<div class="tw-row"><span class="k">max normal stress</span><span class="v">39.25 ksi</span></div>
</div>
<div class="tw-card">
<div class="tw-card-title">Safety factor results</div>
<div class="tw-row"><span class="k">safety factor for strength</span><span class="v">2.3</span></div>
<div class="tw-row"><span class="k">safety factor for crack growth</span><span class="v">7.89</span></div>
<div class="tw-row"><span class="k">safety factor for fatigue</span><span class="v">1.53</span></div>
</div>
<div class="tw-card">
<div class="tw-card-title">Environmental and economic factors</div>
<div class="tw-row"><span class="k">weight</span><span class="v">1.37 lb</span></div>
<div class="tw-row"><span class="k">material cost</span><span class="v">$9.48</span></div>
<div class="tw-row"><span class="k">Recyclable</span><span class="v">yes</span></div>
<div class="tw-row"><span class="k">machinability rating</span><span class="v">moderate</span></div>
</div>
</div>

<div class="tw-note">
<ul>
<li>The redesigned wrench has a width of 0.42 in, a thickness of 0.52 in and a handle length of 22 in. Increasing the handle length allows for greater deflection and improves the sensitivity of the torque wrench. The redesigned wrench is slightly heavier and more expensive than the baseline design but provides a significantly higher safety factor against crack growth. The selected material is recyclable and has fair to moderate machinability. It is rated as “Slightly Susceptible” for “Stress Corrosion Cracking”.</li>
<li>This material was selected primarily for its high fracture toughness. It allows the redesigned wrench to satisfy the analytical crack growth requirement while maintaining sufficient flexibility to achieve the desired deflection.</li>
</ul>
</div>

<h3 class="tw-h3">CAD:</h3>

<a class="tw-btn" href="https://a360.co/4ty0Vdj" target="_blank">https://a360.co/4ty0Vdj ↗</a>

<div class="tw-grid2">
<figure class="tw-fig">
<img src="{{ site.baseurl }}/assets/images/figure3.png" alt="Figure 3: CAD model of the redesigned wrench">
<figcaption>Figure 3: CAD model of the redesigned wrench</figcaption>
</figure>
<figure class="tw-fig">
<img src="{{ site.baseurl }}/assets/images/figure4.png" alt="Figure 4: Dimensioned engineering drawing">
<figcaption>Figure 4: Dimensioned engineering drawing</figcaption>
</figure>
</div>

<p>The wrench handle has a rectangular cross section with a width of 0.42 in (10.67 mm) and a thickness of 0.52 in (13.21 mm). The handle length is 22 in while the overall CAD model length is 22.25 in (565.15 mm). The additional 0.25 in accounts for the drive geometry.</p>

<h3 class="tw-h3">FEM/Ansys Results</h3>

<h4 class="tw-h4">Boundary Conditions:</h4>
<figure class="tw-fig">
<img src="{{ site.baseurl }}/assets/images/figure5.png" alt="Figure 5: Applied FEM boundary conditions">
<figcaption>Figure 5: Applied FEM boundary conditions</figcaption>
</figure>
<div class="tw-note">
<ul>
<li>Displacement on faces of drive set to zero</li>
<li>A force of 26.97 lbf was applied to the end face of the handle to produce a nominal torque of 600 in·lbf using a 22.25 in moment arm.</li>
</ul>
</div>

<div class="tw-grid2">
<div>
<h4 class="tw-h4">Deflection:</h4>
<figure class="tw-fig">
<img src="{{ site.baseurl }}/assets/images/figure6.png" alt="Figure 6: Total deformation of the redesigned wrench">
<figcaption>Figure 6: Total deformation of the redesigned wrench</figcaption>
</figure>
<div class="tw-note"><ul><li>Maximum deflection of 1.1336 in located at load point.</li></ul></div>
</div>
<div>
<h4 class="tw-h4">Normal Stress Contour Plot:</h4>
<figure class="tw-fig">
<img src="{{ site.baseurl }}/assets/images/figure7.png" alt="Figure 7: Normal stress distribution of the redesigned wrench">
<figcaption>Figure 7: Normal stress distribution of the redesigned wrench</figcaption>
</figure>
<div class="tw-note"><ul><li>Maximum normal stress of 82.072 ksi occurring at the boundary where the drive meets the handle.</li></ul></div>
</div>
</div>

<p>Both methods predicted a deflection greater than 1 inch and therefore satisfy the deflection requirement. The redesigned wrench achieved a FEM deflection of 1.1336 in compared to 0.4667 in for the baseline design. This represents a 142.9% increase in deflection and improves the sensitivity of the wrench.</p>

<p>The FEM deflection was approximately 9.0% higher than the hand-calculated deflection. The maximum FEM normal stress was approximately 109.1% higher than the hand-calculated stress. These differences are primarily attributed to the more detailed geometry and localized stress concentrations captured by the FEM model.</p>

<div class="tw-warn">Although the hand calculations satisfy all four numerical design requirements, the FEM analysis revealed a significant stress concentration at the drive-to-handle connection. Using the maximum FEM normal stress of 82.072 ksi gives an estimated local fatigue safety factor of 0.73 and a strength safety factor of 1.12 using the same strength value as the hand calculations. Both are below the required minimum values. Further design iterations could include adding a fillet at the connection to reduce localized stress while maintaining the desired handle deflection. Additional FEM analysis would be needed to verify these improvements before manufacturing.</div>

<hr class="tw-divider">

<h2 class="tw-h2" id="reflection">5.2.2 Reflection</h2>

<p class="tw-intro">This design would clearly be just a first step. A lot of other factors would come into the process and a lot to know. Address the questions below with a few lines for each question.</p>

<div class="tw-q">
<p class="q">1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?</p>
<p class="a">Creating smoother curves would make the torque wrench easier to grip, and would also aesthetically look nicer. Economically, though our material cost is only $9.48, we would have to factor in the cost of machining it as well, so the selling price would have to increase. Since our product is made of Chromium Nickel Alloy, it would last a long time and would not have to be replaced often, making it a sustainable choice for customers. Other safety factors could include the impact force of accidentally dropping the torque wrench or how the material reacts in very high and low temperatures.</p>
</div>

<div class="tw-q">
<p class="q">2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?</p>
<p class="a">We would need to learn more about taking a design from a CAD model to an actual manufactured product. Our calculations and simulations provide a good starting point but do not account for every manufacturing limitation. We would want to better understand machining processes and how tolerances affect the final product. We would also need to learn how to properly calibrate and physically test the wrench to ensure it is accurate and safe to use.</p>
</div>

<div class="tw-q">
<p class="q">3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?</p>
<p class="a">We would reach out to engineers and machinists who have experience designing and manufacturing similar products. Some of the most valuable things we have learned through our engineering projects have come from working with others and building things ourselves. We would also look through technical literature and industry standards to strengthen our understanding. We think physically building and testing prototypes would be especially valuable because it would expose us to problems that we might not encounter through simulations alone.</p>
</div>

<div class="tw-q">
<p class="q">4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?</p>
<p class="a">One of our favorite parts of engineering is that there is always something new to learn. We often go into a project thinking we have a good understanding of how something will work only to discover something we had never considered. This project was a good example of that because our FEM results revealed limitations in our hand calculations. Throughout our career we want to challenge ourselves by taking on unfamiliar projects and learning from the people around us. We never want to become so comfortable with what we already know that we stop looking for ways to improve.</p>
</div>

<hr class="tw-divider">

<h2 class="tw-h2" id="appendix">Appendix</h2>
<h3 class="tw-h3">MATLAB Code for Hand Calculations</h3>

<div class="tw-code" markdown="1">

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

</div>