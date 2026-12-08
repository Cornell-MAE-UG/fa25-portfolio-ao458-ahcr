---
layout: project
title: Fluid Mechanical Dissection
description: Fluids
technologies: []
image: /assets/images/rotary-vane.png
---
<!-- PASTE YOUR YOUTUBE LINKS HERE (between the quotes) -->
<script>
const DISSECTION_VIDEO      = "https://www.youtube.com/watch?v=btXOX3hjJ54&t=12s";
const FLUID_MECHANICS_VIDEO = "https://www.youtube.com/watch?v=VFLgb_qj3Gg";
</script>

<style>
.pump-videos { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 24px; margin: 32px 0 40px; }
.pump-videos h4 { font-size: 0.8rem; font-weight: 500; text-transform: uppercase; letter-spacing: 0.1em; color: #888; margin: 0 0 8px; }
.pump-frame { position: relative; aspect-ratio: 16 / 9; background: #f2f2f2; }
.pump-frame iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
</style>

<div class="pump-videos">
<div>
<h4>Dissection</h4>
<div class="pump-frame"><iframe id="pump-video1" allowfullscreen allow="encrypted-media; picture-in-picture"></iframe></div>
</div>
<div>
<h4>Fluid Mechanics</h4>
<div class="pump-frame"><iframe id="pump-video2" allowfullscreen allow="encrypted-media; picture-in-picture"></iframe></div>
</div>
</div>

We dissected a two stage rotary vane vacuum pump and created two videos: one documenting our dissection and one explaining the fluid-mechanics behind the rotary vane pump. I helped with the dissection by working with my group to take off the casing, remove the shaft from the motor and coils, and open up the two-stage pump to reach the rotary vanes and compression chamber. In my fluid mechanical analysis, I focused on the compression for a single stage of the pump.

Since the rotor sits off center in the cam ring, each pocket gets smaller as it moves toward the outlet, so the gas pressure and temperature go up. I treated each sealed pocket as an adiabatic, uniform closed system. I used the first law to set the work done on the gas equal to its rise in internal energy, then combined that with the ideal gas law to get polytropic relations for pressure and temperature. I linked these to the pocket's position using the geometry of the pocket volume. From our measured dimensions, I calculated the initial sealed volume. I got the operating pressure from our flow rate and the pump's performance curve, and assumed an operating temperature of 70 °C. From that, I got the equations to find the pocket pressure and temperature at any point from intake to exhaust for our pump. However, these numbers are ideal, because a real pump loses heat to the metal and oil and leaks gas back through its clearances.

<script>
function toEmbed(link) {
  const m = link.match(/(?:youtu\.be\/|v=|embed\/|shorts\/|live\/)([\w-]{11})/);
  return m ? "https://www.youtube.com/embed/" + m[1] : "";
}
document.getElementById("pump-video1").src = toEmbed(DISSECTION_VIDEO);
document.getElementById("pump-video2").src = toEmbed(FLUID_MECHANICS_VIDEO);
</script>