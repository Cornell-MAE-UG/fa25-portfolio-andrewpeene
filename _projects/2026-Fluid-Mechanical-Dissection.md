---
layout: default
title: Fluid-Mechanical Dissection
description: An MAE 3230 teardown of a Husqvarna 128LD string trimmer, tracing airflow, fuel delivery, and power transmission.
image: /assets/images/husqvarna-128ld-cover.webp
imagealt: Fully assembled Husqvarna 128LD string trimmer
gallery_image_fit: contain
---

<article class="project-page" markdown="1">

# {{ page.title }}

<img src="{{ page.image | relative_url }}" alt="{{ page.imagealt }}" width="386" height="692" style="display: block; width: min(100%, 245px); height: auto; margin: 1rem auto 1.5rem;">

## MAE 3230 · How Fluid Machines Work

My team disassembled a **Husqvarna 128LD string trimmer (model 952711953)** to trace how the carburetor meters fuel, how the flywheel helps cool the engine, and how the crankshaft drives the cutting head.

## From Airflow to Cutting Power

As the piston rises, the volume in the crankcase increases and its pressure drops, drawing air through the carburetor. The air speeds up through the narrow venturi throat and its static pressure falls. The resulting pressure difference draws fuel into the airstream. Opening the throttle lets more mixture reach the engine.

The flywheel stores rotational energy and helps smooth crankshaft speed between combustion events. Its fins also move cooling air across the cylinder. At higher engine speed, the centrifugal clutch engages and transmits torque through the drive shaft and bevel gears to the cutting head.

## Exploded Diagrams

<figure class="project-figure">
  <a href="{{ '/assets/images/husqvarna-128ld-engine.webp' | relative_url }}">
    <img src="{{ '/assets/images/husqvarna-128ld-engine.webp' | relative_url }}" alt="Exploded view of the engine showing the carburetor, cylinder, piston, flywheel, starter, and centrifugal clutch" width="1552" height="1168" loading="lazy">
  </a>
  <figcaption><strong>Engine assembly.</strong> The drawing shows the fuel and air path into the engine and the clutch at the output. <a href="https://www.partstree.com/models/128-ld-952711953-husqvarna-string-trimmer/engine-1/">Engine parts list (PartsTree)</a></figcaption>
</figure>

<figure class="project-figure">
  <a href="{{ '/assets/images/husqvarna-128ld-shaft-handle.webp' | relative_url }}">
    <img src="{{ '/assets/images/husqvarna-128ld-shaft-handle.webp' | relative_url }}" alt="Exploded view of the shaft and handle assembly showing the throttle control, flexible drive shaft, bevel gearbox, guard, and cutting head" width="1630" height="1252" loading="lazy">
  </a>
  <figcaption><strong>Shaft and handle assembly.</strong> The throttle cable connects the trigger to the engine, and the drive shaft carries torque to the cutting head. <a href="https://www.partstree.com/models/128-ld-952711953-husqvarna-string-trimmer/shaft-amp-handle-0/">Shaft and handle parts list (PartsTree)</a></figcaption>
</figure>

## Five-Minute Project Video

<iframe title="MAE 3230 fluid-mechanical dissection project" src="https://www.youtube-nocookie.com/embed/G_b8sHKFMZc" style="display: block; width: 100%; aspect-ratio: 16 / 9; border: 0;" loading="lazy" allowfullscreen></iframe>

[Watch the project video on YouTube](https://youtu.be/G_b8sHKFMZc)

## Full Teardown

<iframe title="Husqvarna 128LD full teardown" src="https://www.youtube-nocookie.com/embed/dGkGDiIYefo" style="display: block; width: 100%; aspect-ratio: 16 / 9; border: 0;" loading="lazy" allowfullscreen></iframe>

[Watch the full teardown on YouTube](https://youtu.be/dGkGDiIYefo)

<a href="{{ '/projects/' | relative_url }}" class="back-arrow"><i class="bi bi-arrow-left-circle-fill"></i> Back to Projects</a>

</article>
