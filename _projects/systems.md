---
layout: project
title: Aircraft Pitch Control
description: System Dynamics
technologies: [MATLAB]
image: /assets/images/radio-machine-cad.jpg
---
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aircraft Pitch Control</title>
<style>
  body { margin: 0; font-family: system-ui, sans-serif; line-height: 1.6; color: #1c2430; background: #f5f7fa; }
  header { background: #12263f; color: #fff; padding: 48px 20px; text-align: center; }
  main { max-width: 760px; margin: auto; padding: 16px; }
  section { background: #fff; border-radius: 10px; padding: 8px 24px 20px; margin: 20px 0; }
  h2 { color: #1b5fa8; }
  .eq { font-family: Cambria, Georgia, serif; font-size: 1.1rem; overflow-x: auto; text-align: center; margin: 16px 0; }
  .frac { display: inline-block; vertical-align: middle; margin: 0 4px; }
  .frac > span { display: block; padding: 0 6px; white-space: nowrap; }
  .frac > span + span { border-top: 1px solid currentColor; }
  svg { width: 100%; height: auto; }
  svg text { font-size: 12px; fill: #1c2430; }
  pre { background: #12263f; color: #e8eef5; padding: 16px; border-radius: 8px; overflow-x: auto; }
  a { color: #1b5fa8; overflow-wrap: anywhere; }
</style>
</head>
<body>
<header>
  <h1>Aircraft Pitch Control</h1>
  <p>Modeling the longitudinal dynamics of a commercial Boeing aircraft</p>
</header>
<main>

<section>
  <h2>Overview</h2>
  <p>This project derives the transfer function from elevator deflection δ to pitch angle θ for an aircraft in steady, level flight, studies its frequency response, and introduces a closed-loop pitch rate controller.</p>
</section>

<section>
  <h2>Equations of Motion</h2>
  <div class="eq">dα/dt = −0.313α + 56.7q + 0.232δ<br>
dq/dt = −0.0139α − 0.426q + 0.0203δ<br>
dθ/dt = 56.7q</div>
  <p>Here α is angle of attack, q is pitch rate, θ is pitch angle and δ is elevator deflection.</p>
</section>

<section>
  <h2>Transfer Function</h2>
  <div class="eq"><span class="frac"><span>Θ(s)</span><span>Δ(s)</span></span> = <span class="frac"><span>1.151s + 0.177</span><span>s<sup>3</sup> + 0.739s<sup>2</sup> + 0.921s</span></span></div>
  <ul>
    <li><b>Zero:</b> s = −0.154</li>
    <li><b>Integrator pole:</b> s = 0, so a held elevator deflection keeps changing the pitch angle.</li>
    <li><b>Short period mode:</b> complex poles with ω<sub>n</sub> ≈ 0.960 rad/s and ζ ≈ 0.385, an underdamped response that decays over time.</li>
  </ul>
  <h3>Bode plot: pitch angle</h3>
  <div id="bode-angle"></div>
</section>

<section>
  <h2>Feedback Control</h2>
  <p>The pilot's command goes to the flight controller, which drives the elevator. Measured pitch rate is fed back through an outer integral loop and an inner proportional loop.</p>
  <svg viewBox="0 0 720 190" role="img" aria-label="Closed-loop pitch rate control block diagram">
    <defs><marker id="a" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0L8 4L0 8z"/></marker></defs>
    <g fill="none" stroke="#1c2430" stroke-width="1.5">
      <circle cx="90" cy="50" r="14"/><circle cx="260" cy="50" r="14"/>
      <rect x="135" y="28" width="85" height="44"/><rect x="340" y="28" width="95" height="44"/>
      <rect x="505" y="28" width="115" height="44"/><rect x="390" y="100" width="80" height="40"/>
      <g marker-end="url(#a)">
        <path d="M15 50H76"/><path d="M104 50H135"/><path d="M220 50H246"/><path d="M274 50H340"/>
        <path d="M435 50H505"/><path d="M620 50H705"/>
        <path d="M660 50V120H470"/><path d="M390 120H260V64"/><path d="M660 120V170H90V64"/>
      </g>
    </g>
    <g text-anchor="middle">
      <text x="40" y="40">dθ/dt cmd</text><text x="90" y="54">Σ</text><text x="177" y="54">Kₑ / s</text>
      <text x="260" y="54">Σ</text><text x="307" y="40">δ cmd</text><text x="387" y="54">1 / (s + 1)</text>
      <text x="470" y="40">δ</text><text x="562" y="54">Aircraft</text><text x="680" y="40">dθ/dt</text>
      <text x="430" y="124">K dθ/dt</text><text x="75" y="80">−</text><text x="245" y="80">−</text>
    </g>
  </svg>
  <p>With pitch rate as the output, the pole at s = 0 drops out:</p>
  <div class="eq"><span class="frac"><span>sΘ(s)</span><span>Δ(s)</span></span> = <span class="frac"><span>1.151s + 0.177</span><span>s<sup>2</sup> + 0.739s + 0.921</span></span></div>
  <h3>Bode plot: pitch rate</h3>
  <div id="bode-rate"></div>
</section>

<section>
  <h2>Design Priorities</h2>
  <p>Controller requirements include maximum overshoot, rise time and maximum control input. A commercial aircraft might emphasize stability, accuracy and passenger comfort, while a UAV might emphasize agility.</p>
</section>

<section>
  <h2>MATLAB Code</h2>
<pre><code>num = [1.151 0.177];
den = [1 0.739 0.921 0];  % pitch rate: [1 0.739 0.921]
sys = tf(num, den);
bode(sys)
grid on</code></pre>
</section>

<section>
  <h2>References</h2>
  <ul>
    <li><a href="https://ctms.engin.umich.edu/CTMS/index.php?example=AircraftPitch&section=SystemModeling">CTMS: Aircraft Pitch System Modeling</a></li>
    <li><a href="https://www.youtube.com/watch?v=H0MsZ1CQnfc&t=456s">Video reference 1</a></li>
    <li><a href="https://www.youtube.com/watch?v=rVHC7pUFU7M">Video reference 2</a></li>
  </ul>
</section>
</main>

<script>
// Draws magnitude and phase from the transfer function
function bode(id, integrator) {
  const pts = [];
  for (let i = 0; i <= 400; i++) {
    const e = -2 + i / 100, w = 10 ** e;
    let mag = Math.hypot(0.177, 1.151 * w) / Math.hypot(0.921 - w * w, 0.739 * w);
    let ph = (Math.atan2(1.151 * w, 0.177) - Math.atan2(0.739 * w, 0.921 - w * w)) * 180 / Math.PI;
    if (integrator) { mag /= w; ph -= 90; }
    pts.push([e, 20 * Math.log10(mag), ph]);
  }
  function panel(k, top, label) {
    const vals = pts.map(p => p[k]);
    const lo = Math.floor(Math.min(...vals) / 20) * 20;
    const hi = Math.ceil(Math.max(...vals) / 20) * 20;
    const x = e => 60 + (e + 2) * 150;
    const y = v => top + 150 - (v - lo) / (hi - lo) * 150;
    let s = `<text x="60" y="${top - 8}">${label}</text>`;
    for (let e = -2; e <= 2; e++)
      s += `<path d="M${x(e)} ${top}v150" stroke="#ddd"/><text x="${x(e)}" y="${top + 165}" text-anchor="middle">${10 ** e}</text>`;
    for (let v = lo; v <= hi; v += (hi - lo) / 4)
      s += `<path d="M60 ${y(v)}h600" stroke="#ddd"/><text x="52" y="${y(v) + 4}" text-anchor="end">${Math.round(v)}</text>`;
    return s + `<polyline fill="none" stroke="#1b5fa8" stroke-width="2" points="${pts.map(p => x(p[0]) + ',' + y(p[k])).join(' ')}"/>`;
  }
  document.getElementById(id).innerHTML =
    `<svg viewBox="0 0 680 420">${panel(1, 20, 'Magnitude (dB)')}${panel(2, 220, 'Phase (deg)')}<text x="360" y="408" text-anchor="middle">Frequency (rad/s)</text></svg>`;
}
bode('bode-angle', true);
bode('bode-rate', false);
</script>
</body>
</html>