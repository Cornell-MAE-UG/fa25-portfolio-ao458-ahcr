---
layout: project
title: Fluid Mechanical Dissection
description: Fluids
technologies: []
image: /assets/images/function-graph.png
---

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rotary Vane Vacuum Pump</title>

  <script>
    // ============================================================
    //  PASTE YOUR YOUTUBE LINKS HERE (between the quotes)
    //  Any normal YouTube link works, e.g.
    //  https://www.youtube.com/watch?v=abc123  or  https://youtu.be/abc123
    // ============================================================
    const DISSECTION_VIDEO      = "https://youtu.be/btXOX3hjJ54";
    const FLUID_MECHANICS_VIDEO = "PASTE_FLUID_MECHANICS_LINK_HERE";
  </script>

  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #fff;
      color: #222;
      font-family: -apple-system, BlinkMacSystemFont, "Helvetica Neue", Arial, sans-serif;
      line-height: 1.7;
    }
    .wrap { max-width: 960px; margin: 0 auto; padding: 80px 24px; }
    h1 {
      font-size: 1.75rem;
      font-weight: 500;
      letter-spacing: -0.01em;
      margin-bottom: 48px;
    }
    .videos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 24px;
      margin-bottom: 56px;
    }
    .video h2 {
      font-size: 0.8rem;
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: #888;
      margin-bottom: 10px;
    }
    .frame { position: relative; aspect-ratio: 16 / 9; background: #f2f2f2; }
    .frame iframe {
      position: absolute; inset: 0;
      width: 100%; height: 100%;
      border: 0;
    }
    p { max-width: 68ch; margin-bottom: 1.2em; color: #444; }
  </style>
</head>
<body>
  <div class="wrap">
    <h1>Two-Stage Rotary Vane Vacuum Pump</h1>

    <section class="videos">
      <div class="video">
        <h2>Dissection</h2>
        <div class="frame"><iframe id="video1" allowfullscreen
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe></div>
      </div>

      <div class="video">
        <h2>Fluid Mechanics</h2>
        <div class="frame"><iframe id="video2" allowfullscreen
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe></div>
      </div>
    </section>

    <p>We dissected a two stage rotary vane vacuum pump and created two videos: one documenting our dissection and one explaining the fluid-mechanics behind the rotary vane pump. I helped with the dissection by working with my group to take off the casing, remove the shaft from the motor and coils, and open up the two-stage pump to reach the rotary vanes and compression chamber. In my fluid mechanical analysis, I focused on the compression for a single stage of the pump.</p>

    <p>Since the rotor sits off center in the cam ring, each pocket gets smaller as it moves toward the outlet, so the gas pressure and temperature go up. I treated each sealed pocket as an adiabatic, uniform closed system. I used the first law to set the work done on the gas equal to its rise in internal energy, then combined that with the ideal gas law to get polytropic relations for pressure and temperature. I linked these to the pocket's position using the geometry of the pocket volume. From our measured dimensions, I calculated the initial sealed volume. I got the operating pressure from our flow rate and the pump's performance curve, and assumed an operating temperature of 70 °C. From that, I got the equations to find the pocket pressure and temperature at any point from intake to exhaust for our pump. However, these numbers are ideal, because a real pump loses heat to the metal and oil and leaks gas back through its clearances.</p>
  </div>

  <script>
    // Turns any YouTube link into an embeddable link (no need to edit this)
    function toEmbed(link) {
      const match = link.match(/(?:youtu\.be\/|v=|embed\/|shorts\/|live\/)([\w-]{11})/);
      return match ? "https://www.youtube.com/embed/" + match[1] : "";
    }
    document.getElementById("video1").src = toEmbed(DISSECTION_VIDEO);
    document.getElementById("video2").src = toEmbed(FLUID_MECHANICS_VIDEO);
  </script>
</body>
</html>


