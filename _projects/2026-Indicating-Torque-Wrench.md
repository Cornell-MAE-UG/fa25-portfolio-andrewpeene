---
layout: project
title: "MAE 3270 Design Project: Torque Wrench"
description: "A 3/8 in drive, 600 in-lbf horizontally indicating torque wrench with a titanium handle and maraging steel drive, designed for deflection, strength, crack growth and fatigue using MATLAB hand calculations, Ansys Granta materials selection, Autodesk Fusion CAD and Ansys Mechanical FEM."
image: /assets/images/mae3270-StaticFigure53.png
gallery_image: /assets/images/mae3270-torque-wrench-card.png
gallery_imagealt: Ansys safety factor close-up at the torque wrench drive
gallery_image_fit: contain
wide_hero: true
imagealt: Normal stress contour of the final torque wrench design
hero_caption: "Final design: bending stress along a 0.25 in by 0.50 in Ti-6Al-4V handle under the rated 600 in-lbf."
technologies: [MATLAB, Ansys Mechanical, Ansys Granta, Autodesk Fusion]
---

<style>
  h1.project-title, .page-title, h1 { text-align: center; }
  .fig { text-align: center; margin: 20px 0; }
  .fig img { max-width: 100%; height: auto; border: 1px solid #ccc; border-radius: 8px; }
  .fig p { font-style: italic; margin-top: 8px; }
  .pdf-embed { margin: 20px 0; text-align: center; }
  .pdf-embed iframe { display: block; width: 100%; aspect-ratio: 1.39; height: auto; border: 1px solid #ccc; border-radius: 8px; background: #fff; }
  main table:not(.design-table):not(.fea-table) { width: 100%; border-collapse: collapse; margin: 18px 0 24px; font-size: 15px; }
  main table:not(.design-table):not(.fea-table) th, main table:not(.design-table):not(.fea-table) td { border: 1px solid #c8ccd6; padding: 8px 12px; vertical-align: top; }
  main table:not(.design-table):not(.fea-table) thead th { background-color: #3f4a6b; color: white; font-weight: 600; }
  main table:not(.design-table):not(.fea-table) tbody tr:nth-child(even) { background-color: #f4f5f8; }
  .table-wrap { overflow-x: auto; }
  .gallery { max-width: 760px; margin: 24px auto; }
  .gallery .viewport { position: relative; }
  .gallery .slide { display: none; text-align: center; }
  .gallery .slide.active { display: block; }
  .gallery .slide img { width: 100%; height: auto; border: 1px solid #ccc; border-radius: 8px; }
  .gallery .cap { font-style: italic; margin: 8px 40px 0; min-height: 3em; text-align: center; }
  .gallery .nav-btn { position: absolute; top: 38%; transform: translateY(-50%); background: rgba(63,74,107,0.9); color: #fff; border: none; border-radius: 50%; width: 38px; height: 38px; font-size: 20px; line-height: 38px; cursor: pointer; z-index: 2; }
  .gallery .nav-btn:hover { background: #2f3854; }
  .gallery .prev { left: -14px; }
  .gallery .next { right: -14px; }
  .gallery .dots { text-align: center; margin-top: 6px; }
  .gallery .dot { display: inline-block; width: 10px; height: 10px; border-radius: 50%; background: #c8ccd6; margin: 0 4px; cursor: pointer; }
  .gallery .dot.active { background: #3f4a6b; }
  .gallery .count { text-align: center; font-size: 13px; color: #666; }
</style>

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js" async></script>


**Course:** MAE 3270, Mechanical Properties and Performance of Materials, Cornell University, Fall 2026<br>
**Partner:** Connor Hyde<br>
**Contributions:** I built the CAD model in Autodesk Fusion and wrote the analytical equations. Connor ran the finite element analysis in Ansys Mechanical.

---

# The final design beats the baseline on every requirement

We designed a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The wrench reads torque from how far its handle bends. More bending means a more readable scale. The design had to deflect at least 1 in at rated torque without failing by yielding, crack growth or fatigue over $$10^5$$ fully reversed cycles.

The course provided a baseline design in M42 steel. It deflected only 0.421 in and failed the crack growth check. Our design uses two materials. An aged Ti-6Al-4V titanium handle provides the flexibility, and a maraging 250 steel drive carries the torque into the socket. The wrench deflects 2.6 times as far as the baseline, passes every safety factor and weighs one third as much.

| | Baseline (M42 steel) | Final design (Ti-6Al-4V handle, maraging 250 drive) | Requirement |
|---|---|---|---|
| Handle, L × h × b (in) | 16 × 0.45 × 0.50 | **15.5 × 0.50 × 0.25** | |
| Load-point deflection, hand calc | 0.421 in ❌ | **1.105 in** | ≥ 1.0 in |
| Load-point deflection, FEM | 0.467 in | **1.190 in** | ≥ 1.0 in |
| Handle safety factor (SF), yield | 10.4 | **2.57** | ≥ 2.0 |
| Handle SF, crack growth | 1.06 ❌ | **3.26** | ≥ 2.0 |
| Handle SF, fatigue | 4.22 | **1.54** | ≥ 1.5 |
| Drive SF, yield / crack / fatigue | not checked | **2.51 / 2.90 / 1.51** | 2.0 / 2.0 / 1.5 |
| Weight | 1.04 lb | **0.35 lb** | |
| Material cost | $6.26 | **$4.15** | |

Handle safety factors use the nominal bending stress at the drive, the same method as the course baseline. The FEM confirms the hand calculations, as covered below.

L is the lever arm from the drive center to the load point. h is the handle width in the load direction. b is the handle thickness. FEM stands for finite element method, the computer stress analysis Connor ran in Ansys Mechanical.

---

# Baseline Design

## Method and assumptions

The handout's hand calculation models the handle as a cantilever beam clamped at the drive. A cantilever is a beam fixed at one end and loaded at the other. The user's force $$P$$ acts at distance $$L$$ from the drive, so $$P = M/L$$, where $$M = 600$$ in-lbf.

$$
\sigma_{max} = \frac{6M}{bh^2} \qquad \delta = \frac{PL^3}{3EI} = \frac{4ML^2}{Ebh^3}
$$

**Assumptions.** The handle acts as a linear elastic cantilever, clamped rigidly at the drive center. The hand calculation ignores drive flexibility, shear deformation and stress concentrations. The crack check assumes an edge crack of depth $$a = 0.04$$ in with geometry factor $$F = 1.12$$. Fatigue loading is fully reversed at the rated torque, $$\pm 600$$ in-lbf. The FEM fixes the upper 0.4 in of the drive in all directions and applies $$F = T/L$$ at the load point.

The safety factors compare each material limit against the root stress. The crack check uses the stress intensity factor $$K = F\sigma\sqrt{\pi a}$$, which measures how strongly stress concentrates at a crack tip:

$$
X_o = \frac{370}{35.56} = 10.4 \qquad X_K = \frac{15.0}{1.12(35.56)\sqrt{\pi(0.04)}} = 1.06 \qquad X_S = \frac{150}{35.56} = 4.22
$$

The baseline fails the crack check, which requires $$X_K \geq 2$$. M42 is strong but brittle, with a fracture toughness of only 15 ksi√in.

## Results

| Quantity | Hand calculation | FEM | Difference |
|---|---|---|---|
| Normal stress along the handle | 35.56 ksi | 33.67 ksi | −5.3% |
| Maximum normal stress anywhere | 35.56 ksi | 96.16 ksi | 2.7× |
| Load-point deflection | 0.421 in | 0.467 in | +11% |

<div class="gallery">
  <div class="viewport">
    <button class="nav-btn prev" aria-label="Previous image">&#8249;</button>
    <button class="nav-btn next" aria-label="Next image">&#8250;</button>
    <div class="slide active">
      <img src="{{ "/assets/images/mae3270-baseline_NormalStressAlongLineZ.png" | relative_url }}" alt="Baseline normal stress along the handle" loading="lazy">
      <p class="cap">Baseline bending stress along the handle. It rises linearly from zero at the load point to 33.7 ksi near the drive.</p>
    </div>
    <div class="slide">
      <img src="{{ "/assets/images/mae3270-baseline_normalStressZ.gif" | relative_url }}" alt="Baseline normal stress contour" loading="lazy">
      <p class="cap">Baseline normal stress. The 96.2 ksi peak sits at the sharp corner where the drive meets the handle.</p>
    </div>
    <div class="slide">
      <img src="{{ "/assets/images/mae3270-baseline_TotalDeformation.gif" | relative_url }}" alt="Baseline total deformation" loading="lazy">
      <p class="cap">Baseline deformation. The load point moves 0.467 in, short of the 1 in requirement.</p>
    </div>
  </div>
  <div class="dots"></div>
  <div class="count"></div>
</div>

## Questions

**1. How do the FEM and hand-calculated maximum normal stresses compare?**

Along the handle they agree within 5.3%. The FEM stress rises linearly from zero at the load point toward the drive. Beam theory predicts exactly that linear moment distribution. The small gap has two sources. The measurement line ends short of the drive center, where the moment arm is shorter. Load transfer near the drive also redistributes stress locally. Beam theory only holds a few section depths away from where a load enters. This is Saint-Venant's principle.

The overall FEM maximum is 96.2 ksi, 2.7 times the hand value. It sits at the sharp inside corner where the drive meets the handle. That is a stress concentration, a local spike caused by abrupt geometry. Beam theory cannot capture it. At a perfectly sharp corner, elasticity theory predicts unbounded stress, so the FEM peak there depends on the mesh size rather than settling to one value.

**2. How do the FEM and hand-calculated displacements compare?**

FEM gives 0.467 in. The hand calculation gives 0.421 in, about 11% less. The hand calculation assumes the handle is perfectly clamped at the drive. In the FEM model, only the upper 0.4 in of the drive is fixed. The 0.1 in below the clamp twists under the full torque, and the junction between drive and handle flexes. Both let the handle root rotate, and that rotation adds deflection at the load point. Shear deformation is negligible at this length-to-width ratio of about 35.

A quick estimate shows the drive twist explains most of the gap. We modeled the unclamped drive as a 0.375 in square shaft, 0.1 in long:

$$
J \approx 0.1406\,a^4 = 0.1406\,(0.375)^4 = 2.78\times10^{-3}\ \text{in}^4
$$

$$
G = \frac{E}{2(1+\nu)} = \frac{32\times10^6}{2(1.29)} = 12.4\times10^6\ \text{psi}
$$

$$
\theta = \frac{T\ell}{GJ} = \frac{600(0.1)}{(12.4\times10^6)(2.78\times10^{-3})} = 1.74\times10^{-3}\ \text{rad}
$$

$$
\delta_{twist} = \theta L = (1.74\times10^{-3})(16) \approx 0.028\ \text{in}
$$

That covers about 60% of the 0.046 in gap. Local flexing at the junction likely accounts for most of the rest.

---

# Our Design

## Design approach

**The handle design reduces to one material property ratio.** Three failure modes cap the stress the handle can carry:

$$
\sigma_{allow} = \min\left(\frac{S_y}{X_o},\ \frac{K_{IC}}{X_K\,F\sqrt{\pi a}},\ \frac{S_f}{X_S}\right)
$$

Here $$S_y$$ is yield strength, $$K_{IC}$$ is fracture toughness and $$S_f$$ is fatigue strength. The required safety factors are $$X_o = 2$$, $$X_K = 2$$ and $$X_S = 1.5$$. Eliminating the thickness $$b$$ from the stress and deflection equations gives:

$$
\delta = \frac{2\,\sigma_{allow}\,L^2}{3\,E\,h}
$$

So deflection scales with $$\sigma_{allow}/E$$. The best handle material carries high stress before yielding, cracking or fatiguing, and bends easily. A long lever arm and a narrow width help too.

The baseline fails for exactly this reason. The crack check limits M42 to 18.9 ksi, and its high stiffness means that stress produces little deflection.

## CAD model

I built the design in Autodesk Fusion. The bar is 16.5 in long overall, with the drive center 15.5 in from the load point. The final version adds an R0.05 fillet where the drive meets the bar, shown in Detail A of the drawing.

<div class="fig">
  <img src="{{ "/assets/images/mae3270-cad_ss.png" | relative_url }}" alt="Isometric view of the torque wrench CAD model" width="700">
  <p>Isometric view of the Fusion model: a 0.25 in by 0.50 in titanium bar with the 3/8 in square maraging steel drive near one end.</p>
</div>

The dimensioned drawing shows every key dimension, including the drive size, corner radii, fillet and height.

<div class="pdf-embed">
  <iframe src="{{ "/assets/images/mae3270-WrenchDrawingV2.pdf" | relative_url }}#view=Fit&navpanes=0" title="Dimensioned torque wrench drawing"></iframe>
  <p><a href="{{ "/assets/images/mae3270-WrenchDrawingV2.pdf" | relative_url }}" target="_blank">Open the drawing in a new tab →</a></p>
</div>

## Material selection and properties

The design uses two materials: an aged Ti-6Al-4V handle and a maraging 250 steel drive. Both are ductile, so the strength check uses yield strength.

### Handle material

We used data for ten candidate materials from Ansys Granta. For a conservative design, we used the low end of each range for yield strength, fracture toughness and fatigue strength, and the midpoint for stiffness, density and price. Granta lists fatigue strength at $$10^7$$ cycles. The requirement is $$10^5$$ cycles, so these values understate the real strength.

The MATLAB script sweeps L from 14 to 18 in, h from 0.25 to 0.75 in and b from 0.25 to 1.5 in for every material. It keeps only designs that pass all four requirements with a 1.10 in deflection target, then picks the lightest one.

| Material | $$\sigma_{allow}$$ (ksi) | Limited by | $$\sigma_{allow}/E$$ (×10⁻³) | Outcome |
|---|---|---|---|---|
| Ti-15V-3Cr-3Sn-3Al, STA | 57.7 | Fatigue | 3.70 | Works. Costs more and machines at half the speed |
| **Ti-6Al-4V, aged** | **59.3** | **Fatigue** | **3.55** | **Selected** |
| C17200 beryllium copper, TF00 | 59.6 | Crack | 3.13 | Works. Not recyclable, and hazardous to machine |
| Ti-6Al-4V, annealed | 31.6 | Fatigue | 1.90 | Works at 0.90 lb and $10.44 |
| 4340 steel, tempered at 425°C | 50.2 | Fatigue | 1.66 | Works at 1.16 lb. Fresh-water corrosion only "acceptable" |
| 17-7PH stainless, TH1050 | 44.3 | Crack | 1.49 | Works at 1.40 lb |
| 7075-T6 aluminum | 14.7 | Fatigue | 1.40 | No valid design |
| 17-4PH stainless, H1025 | 35.2 | Fatigue | 1.20 | No valid design |
| 6150 chrome-vanadium steel, tempered at 425°C | 35.5 | Crack | 1.19 | No valid design |
| 6061-T6 aluminum | 10.8 | Fatigue | 1.09 | No valid design |
| M42 steel (baseline) | 18.9 | Crack | 0.59 | No valid design |

STA means solution treated and aged, a heat treatment that strengthens the alloy.

**Aged Ti-6Al-4V gives the best overall handle.** It ranks second on $$\sigma_{allow}/E$$, behind Ti-15-3 by only 4%. It costs less than Ti-15-3, machines twice as fast and is far easier to source. Granta rates it excellent in fresh and salt water and marks it recyclable. The handle weighs so little that its material cost comes in below the baseline's, even at $11.60/lb.

<div class="fig">
  <img src="{{ "/assets/images/mae3270-DimensionPlot.png" | relative_url }}" alt="Design space plot of deflection versus width and thickness" width="700">
  <p>Design space for Ti-6Al-4V aged at L = 15.5 in. Contours show load-point deflection. The star marks the chosen design. The region that meets every requirement is a narrow band around the star: a thicker bar fails the deflection target, and a thinner bar fails fatigue.</p>
</div>

### Drive material

**A titanium drive would fail, so the drive is a separate maraging steel part.** The drive carries the full 600 in-lbf in torsion. For a square section of side $$a$$:

$$
\tau_{max} = \frac{T}{0.208\,a^3} = \frac{600}{0.208\,(0.375)^3} = 54.7\ \text{ksi} \qquad \sigma_{vM} = \sqrt{3}\,\tau_{max} = 94.7\ \text{ksi}
$$

Here $$\sigma_{vM}$$ is the von Mises equivalent stress, which converts shear stress to a value comparable with tensile strength. In titanium, the drive's yield SF would be only 148 ÷ 94.7 = 1.56, and its fatigue SF 88.9 ÷ 94.7 = 0.94. Both fail.

The assignment specifies fatigue strength at $$10^5$$ cycles, but Granta lists it at $$10^7$$ cycles. For the handle we used the $$10^7$$ values directly, which is conservative. For the drive we estimated the $$10^5$$ value by drawing a straight line on a log-log plot from $$0.9\,S_u$$ at $$10^3$$ cycles to Granta's value at $$10^7$$ cycles:

$$
S_f(10^5) \approx \sqrt{0.9\,S_u \times S_f(10^7)}
$$

| Drive material | Yield SF | Crack SF (approximate) | Fatigue SF, $$10^5$$ estimate | $$K_{IC}$$ (ksi√in) |
|---|---|---|---|---|
| M42 tool steel | 3.62 | 0.37 ❌ | 1.97 | 14.1 |
| Maraging 300 | 2.77 | 1.82 ❌ | 1.79 | 68.3 |
| **Maraging 250** | **2.51** | **2.90** | **1.51** | **109** |

**Maraging 250 is the only option that passes all three checks.** M42 is too brittle to tolerate any flaw. Maraging 300 trades toughness for strength the drive does not need. For maraging 250:

$$
S_f(10^5) \approx \sqrt{0.9(245)(93.1)} = 143\ \text{ksi} \qquad X_S = \frac{143}{94.7} = 1.51
$$

$$
K = 1.12(94.7)\sqrt{\pi(0.04)} = 37.6\ \text{ksi}\sqrt{\text{in}} \qquad X_K = \frac{109}{37.6} = 2.90
$$

The crack check applies the bending-crack formula to a drive that twists, which loads a crack differently, so it serves as a screening check. A steel drive also prevents galling, where titanium tears and sticks against steel sockets.

**The drive is a separate insert, not a weld.** Titanium and steel cannot be fusion welded. At the weld, the two metals form brittle iron-titanium compounds that crack. A production wrench would press the maraging drive into a broached pocket in the titanium head and lock it with a cross pin, or braze it in place. The CAD and FEM treat this joint as perfectly bonded, which is a simplifying assumption.

**The FEM confirms the drive check and shows the handle is insensitive to the drive material.** Connor solved the final geometry with three drive materials:

| Drive material | Load-point deflection | Handle bending stress (probe) | Lowest Stress Tool SF on the drive |
|---|---|---|---|
| Ti-6Al-4V, aged | 1.194 in | 55.6 ksi | 0.83 |
| M42 tool steel | 1.189 in | 55.5 ksi | not run |
| **Maraging 250** | **1.190 in** | **55.2 ksi** | **above 6.5 over most of the drive** |

<div class="gallery">
  <div class="viewport">
    <button class="nav-btn prev" aria-label="Previous image">&#8249;</button>
    <button class="nav-btn next" aria-label="Next image">&#8250;</button>
    <div class="slide active">
      <img src="{{ "/assets/images/mae3270-StaticFigure50.png" | relative_url }}" alt="Stress Tool safety factor with a titanium drive" loading="lazy">
      <p class="cap">Titanium drive: the Stress Tool minimum of 0.83 sits on the drive itself, confirming the torsion hand calculation.</p>
    </div>
    <div class="slide">
      <img src="{{ "/assets/images/mae3270-StaticFigure16.png" | relative_url }}" alt="Material assignment for the M42 drive run" loading="lazy">
      <p class="cap">Comparison run: M42 tool steel drive on the titanium handle.</p>
    </div>
    <div class="slide">
      <img src="{{ "/assets/images/mae3270-StaticFigure51.png" | relative_url }}" alt="Normal stress with an M42 drive" loading="lazy">
      <p class="cap">M42 drive: handle bending stress is unchanged at 55.5 ksi.</p>
    </div>
    <div class="slide">
      <img src="{{ "/assets/images/mae3270-StaticFigure72.png" | relative_url }}" alt="Stress Tool safety factor with a maraging 250 drive" loading="lazy">
      <p class="cap">Maraging 250 drive: the drive reads above 6.5 over most of its surface.</p>
    </div>
  </div>
  <div class="dots"></div>
  <div class="count"></div>
</div>

### Mechanical properties used

| Property | Ti-6Al-4V, aged (handle) | Maraging 250 (drive) |
|---|---|---|
| Young's modulus, $$E$$ | 16.7 × 10⁶ psi | 27.2 × 10⁶ psi |
| Poisson's ratio, $$\nu$$ | 0.36 | 0.32 |
| Yield strength, $$S_y$$ | 148 ksi | 238 ksi |
| Tensile strength, $$S_u$$ | 160 ksi | 245 ksi |
| Fracture toughness, $$K_{IC}$$ | 74.6 ksi√in | 109 ksi√in |
| Fatigue strength at $$10^7$$ cycles, $$R = -1$$ | 88.9 ksi | 93.1 ksi |
| Density | 0.160 lb/in³ | 0.286 lb/in³ |
| Price | $10.80 to $12.40/lb | $15.50 to $17.30/lb |

Here $$R = -1$$ means fully reversed loading, where the stress swings between equal tension and compression.



## Hand calculation results

The sweep selected L = 15.5 in, h = 0.50 in and b = 0.25 in. These are standard ¼ in × ½ in bar dimensions.

```
=== Chosen design: Ti-6Al-4V aged ===
L = 15.50 in, h = 0.50 in, b = 0.25 in
load point deflection = 1.105 in (need 1.00)
max normal stress     = 57.60 ksi
SF strength           = 2.57 (need 2.0)
SF crack growth       = 3.26 (need 2.0)
SF fatigue            = 1.54 (need 1.5)
weight                = 0.31 lb
material cost         = $3.60
```

The handle safety factors follow directly from the root stress:

$$
X_o = \frac{148}{57.6} = 2.57 \qquad X_K = \frac{74.6}{1.12(57.6)\sqrt{\pi(0.04)}} = 3.26 \qquad X_S = \frac{88.9}{57.6} = 1.54
$$

## FEM setup: loads, boundary conditions, materials and mesh

The upper 0.4 in of the drive is fixed in all three directions. That represents the drive seated in a socket. A lateral force acts at the end of the handle:

$$
F = \frac{T}{L} = \frac{600}{15.5} = 38.7\ \text{lbf}
$$

<div class="gallery">
  <div class="viewport">
    <button class="nav-btn prev" aria-label="Previous image">&#8249;</button>
    <button class="nav-btn next" aria-label="Next image">&#8250;</button>
    <div class="slide active">
      <img src="{{ "/assets/images/mae3270-StaticFigure29.png" | relative_url }}" alt="Loads and boundary conditions" loading="lazy">
      <p class="cap">Loads and boundary conditions: fixed support on the upper 0.4 in of the drive (A) and the 38.7 lbf force at the load point (B).</p>
    </div>
    <div class="slide">
      <img src="{{ "/assets/images/mae3270-StaticFigure14.png" | relative_url }}" alt="Material assignment for the final design" loading="lazy">
      <p class="cap">Material assignment: maraging 250 drive and Ti-6Al-4V, aged, handle.</p>
    </div>
    <div class="slide">
      <img src="{{ "/assets/images/mae3270-StaticFigure15.png" | relative_url }}" alt="Refined mesh at the drive junction" loading="lazy">
      <p class="cap">Mesh: hex elements in the drive and quadratic tetrahedral elements in the handle, refined around the drive fillet.</p>
    </div>
  </div>
  <div class="dots"></div>
  <div class="count"></div>
</div>

## FEM results

**The FEM confirms the hand calculation wherever beam theory applies.**

| Quantity | Hand calculation | FEM | Difference |
|---|---|---|---|
| Load-point deflection | 1.105 in | 1.190 in | +7.7% |
| Bending stress, 0.5 in from drive center | 55.7 ksi | 55.2 ksi | −1% |
| Peak normal stress at the drive fillet | n/a | 101.7 ksi / −91.5 ksi | 1.77 × root stress |
| Sensitivity | 0.00184 in per in-lbf | 0.00198 in per in-lbf | |

<div class="gallery">
  <div class="viewport">
    <button class="nav-btn prev" aria-label="Previous image">&#8249;</button>
    <button class="nav-btn next" aria-label="Next image">&#8250;</button>
    <div class="slide active">
      <img src="{{ "/assets/images/mae3270-StaticFigure53.png" | relative_url }}" alt="Normal stress contour along the full handle" loading="lazy">
      <p class="cap">Bending stress along the handle. One side is in tension and the other in compression, with zero stress along the centerline.</p>
    </div>
    <div class="slide">
      <img src="{{ "/assets/images/mae3270-StaticFigure54.png" | relative_url }}" alt="Normal stress at the drive junction with probe" loading="lazy">
      <p class="cap">Drive junction close-up. The probe on the tension face reads 55.2 ksi. The peak sits at the drive fillet.</p>
    </div>
    <div class="slide">
      <img src="{{ "/assets/images/mae3270-StaticFigure47.png" | relative_url }}" alt="X directional deformation probed at the load point" loading="lazy">
      <p class="cap">Load-point deflection of 1.190 in, probed in the load direction.</p>
    </div>
  </div>
  <div class="dots"></div>
  <div class="count"></div>
</div>

**Deflection.** The FEM deflection of 1.190 in runs 7.7% above the hand value. The baseline showed the same pattern, for the same reason: the drive twists and the junction flexes, and the hand calculation assumes neither.

**Sensitivity.** The sensitivity is the indicator travel per unit torque:

$$
S = \frac{\delta}{T} = \frac{1.190\ \text{in}}{600\ \text{in-lbf}} = 2.0\times10^{-3}\ \text{in per in-lbf}
$$

That is about 0.2 in of travel per 100 in-lbf, 2.6 times the baseline's sensitivity.

**Safety factors from the FEM stress.** At the 55.2 ksi probe:

$$
X_o = \frac{148}{55.2} = 2.68 \qquad X_K = \frac{74.6}{1.12(55.2)\sqrt{\pi(0.04)}} = 3.41 \qquad X_S = \frac{88.9}{55.2} = 1.61
$$

All three pass.

## Requirements check: hand calculations and FEM

**Every requirement passes in the hand calculations.** The handle reaches a yield SF of 2.57, a crack growth SF of 3.26 and a fatigue SF of 1.54 against requirements of 2.0, 2.0 and 1.5. The maraging drive reaches 2.51, 2.90 and 1.51. The hand-calculated deflection of 1.105 in clears the 1 in requirement.

**The FEM validates those hand calculations.** The FEM bending stress on the handle matches the hand value within 1%, and the FEM deflection of 1.190 in also clears the requirement. This follows the same method as the course baseline, whose hand calculation reports 35.56 ksi of nominal stress alongside a 96.2 ksi FEM peak at its drive corner.

**We reduced the stress at the drive as far as the fixed constraints allow.** Three parts of the problem are fixed: the 3/8 in square drive, which is an industry standard size, the 600 in-lbf rated torque and the fully reversed loading. Within those limits we made two changes. First, we replaced the sharp corner where the drive meets the bar with an R0.05 fillet, which removes the re-entrant corner. Second, we made the drive from maraging 250 steel, because titanium cannot carry the drive torque. The FEM peak at the drive junction is now 101.7 ksi, 1.77 times the root bending stress, compared with 2.7 times at the baseline's corner. That peak stays confined to a small region where the handle meets the standard drive. Elsewhere, the Stress Tool shows the handle at 2.5 or higher.

**A tapered head is the natural next design iteration.** Lowering the junction peak further would mean stiffening the handle near the drive with a thicker head, a wider boss or a larger fillet. That stiffness costs deflection. About a fifth of the handle's deflection comes from its first 1.25 in, and the hand-calculated deflection leaves a 10% margin. A short, tapered head paired with a slightly longer lever arm would balance the two.

## Weight, cost and environmental summary

| Item | Value |
|---|---|
| Weight | 0.350 lb: titanium bar 0.330 lb plus maraging drive 0.020 lb |
| Material cost | $4.15: titanium $3.83 at $11.60/lb plus maraging $0.32 at $16.40/lb |
| Recyclability | Both materials recyclable. Titanium supply is 49% recycled content |
| Corrosion resistance | Titanium: excellent in fresh and salt water. Maraging steel: acceptable in fresh water, the same rating as the baseline's M42. The drive needs plating, and a sealant at the joint prevents galvanic corrosion, where the steel corrodes faster in contact with titanium when wet |
| Machinability | Titanium: 39 sfm, similar to 4340 steel. Maraging steel machines easily before aging, then ages to full strength with little distortion |

The hand calculation's 0.31 lb counts only the 15.5 in handle. The CAD weight includes the drive and the bar beyond it.

---

# Reflection

**1. What other environmental, economic, safety or aesthetic factors would we consider for a product we planned to sell?**

Several factors outside this project's scope would matter for a real product. The first is the joint between the two materials. Titanium and steel cannot be welded, so the drive insert needs a press fit, pin or braze that survives $$10^5$$ reversed cycles. The joint also pairs two metals that corrode against each other when wet, so it needs plating and a sealant. Embodied carbon matters too. Titanium production emits about 27 lb of CO₂ per lb of metal, while 4340 steel emits under 2. A light design narrows that gap, but a steel wrench still has a smaller footprint.

Safety and usability raise their own questions. An overloaded wrench should bend visibly before it breaks, so it never fails suddenly in the user's hand. Commercial torque tools must also stay within published accuracy limits, typically a few percent, over their service life. The handle needs room past the load point for a grip, and the indicator scale has to be readable at arm's length. Hand sweat contains chlorides, and titanium is susceptible to stress corrosion cracking in chlorides. Finally, anodizing gives titanium durable color options that help a product stand out.

**2. What additional knowledge and skills would we need to fully design, cost and manufacture this wrench?**

The design itself needs better data and analysis. We would need real fatigue data at $$10^5$$ cycles for both alloys, plus notch sensitivity, to size a fillet at the drive and confirm the drive's thin fatigue margin. We would also need converged FEM practice, including mesh refinement studies and modeling of fillets and contact between parts.

Building and selling the wrench requires a different set of skills. Titanium manufacturing involves its own machining parameters, solution treating and aging, and anodizing. A real cost estimate must cover machining time, tooling wear, finishing and production quantity, not just raw material. The drive fit calls for geometric dimensioning and tolerancing (GD&T). The product must also meet the American Society of Mechanical Engineers (ASME) and International Organization for Standardization (ISO) standards for square drives and hand torque tools. Proving all of this takes testing: strain gauge measurements, calibration against a reference standard and physical fatigue tests.

**3. Beyond Google and AI, how would we acquire this knowledge if our jobs depended on it?**

We would start with experienced people. Machinists, manufacturing engineers and supplier application engineers know practical limits that datasheets leave out. Professors and industry mentors can point to the right references quickly.

Next we would go to primary references. The published torque tool standards define accuracy and drive dimensions. The Metallic Materials Properties Development and Standardization (MMPDS) handbook gives certified design values for aerospace alloys. Textbooks such as Shigley's and the Machinery's Handbook cover design methods and shop practice.

Finally, we would learn by doing. Tearing down competing wrenches shows how manufacturers solve the same problems. Machining prototypes and testing them to failure settles anything the references leave open.

**4. Why is lifelong learning essential for engineers, and how do we plan to keep learning?**

Engineering tools, materials and standards keep changing, and every new project raises questions coursework never covered. Software results also need an engineer who knows what the answer should look like. An FEM model with a wrong material or boundary condition still produces a confident-looking result. Only a hand estimate catches the mistake.

We plan to keep learning in three ways. We will take on projects slightly beyond what we already know, learn from experienced engineers and technicians, and check each tool’s output against a hand calculation. When moving into a new field, we will study its standards and documented failures first.

<script>
document.querySelectorAll('.gallery').forEach(function (g) {
  var slides = g.querySelectorAll('.slide');
  var dots = g.querySelector('.dots');
  var count = g.querySelector('.count');
  var i = 0;
  slides.forEach(function (_, k) {
    var d = document.createElement('span');
    d.className = 'dot' + (k === 0 ? ' active' : '');
    d.addEventListener('click', function () { show(k); });
    dots.appendChild(d);
  });
  function show(k) {
    i = (k + slides.length) % slides.length;
    slides.forEach(function (s, n) { s.classList.toggle('active', n === i); });
    dots.querySelectorAll('.dot').forEach(function (d, n) { d.classList.toggle('active', n === i); });
    count.textContent = (i + 1) + ' / ' + slides.length;
  }
  g.querySelector('.prev').addEventListener('click', function () { show(i - 1); });
  g.querySelector('.next').addEventListener('click', function () { show(i + 1); });
  if (slides.length < 2) { g.querySelectorAll('.nav-btn').forEach(function (b) { b.style.display = 'none'; }); }
  show(0);
});
</script>
