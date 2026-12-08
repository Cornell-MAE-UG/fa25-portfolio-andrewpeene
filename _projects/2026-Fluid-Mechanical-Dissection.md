---
layout: default
title: Fluid-Mechanical Dissection
description: An MAE 3230 teardown of a Husqvarna 128LD string trimmer, tracing airflow, fuel delivery, and power transmission.
image: /assets/images/husqvarna-128ld-lowes.avif
imagealt: Husqvarna 128LD engine and detached cutting attachment
gallery_imagealt: Husqvarna 128LD engine and detached cutting attachment
gallery_image_fit: contain
---

<article class="project-page" markdown="1">

# {{ page.title }}

## MAE 3230 · How Fluid Machines Work

For MAE 3230, my team took apart a **Husqvarna 128LD string trimmer (model 952711953)** to explore its fluid-mechanical components. We traced how air and fuel move through the carburetor, how the flywheel directs cooling air across the cylinder, and how the engine transfers power to the cutting head.

## From Airflow to Cutting Power

As the piston rises, the volume in the crankcase increases and its pressure drops, drawing air through the carburetor. The air speeds up through the narrow venturi throat and its static pressure falls. The resulting pressure difference draws fuel into the airstream. Opening the throttle lets more mixture reach the engine.

The flywheel stores rotational energy and helps smooth crankshaft speed between combustion events. Its fins also move cooling air across the cylinder. At higher engine speed, the centrifugal clutch engages and transmits torque through the drive shaft and bevel gears to the cutting head.

## 5-Minute Fluid Mechanical Dissection

This video explains how the string trimmer operates, then examines how the flywheel’s design features may have been selected to cool the engine, smooth crankshaft rotation between power strokes, and time the ignition spark.

<iframe title="5-Minute Fluid Mechanical Dissection" src="https://www.youtube-nocookie.com/embed/G_b8sHKFMZc" style="display: block; width: 80%; aspect-ratio: 16 / 9; border: 0; margin-inline: auto;" loading="lazy" allowfullscreen></iframe>

[Watch the project video on YouTube](https://youtu.be/G_b8sHKFMZc)

## Full Teardown

The full teardown shows the disassembly in more detail so you can see where the components sit and how they fit together inside the trimmer.

<iframe title="Husqvarna 128LD full teardown" src="https://www.youtube-nocookie.com/embed/dGkGDiIYefo" style="display: block; width: 80%; aspect-ratio: 16 / 9; border: 0; margin-inline: auto;" loading="lazy" allowfullscreen></iframe>

[Watch the full teardown on YouTube](https://youtu.be/dGkGDiIYefo)

## Exploded Diagrams

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 260px), 1fr)); gap: 24px; max-width: 904px; margin: 24px auto 32px;" markdown="0">
<figure class="project-figure" style="margin: 0;">
  <a href="{{ '/assets/images/husqvarna-128ld-engine.webp' | relative_url }}">
    <img src="{{ '/assets/images/husqvarna-128ld-engine.webp' | relative_url }}" alt="Exploded view of the engine showing the carburetor, cylinder, piston, flywheel, starter, and centrifugal clutch" width="1552" height="1168" loading="lazy">
  </a>
  <figcaption><strong>Engine assembly.</strong> The drawing shows the fuel and air path into the engine and the clutch at the output. <a href="https://www.partstree.com/models/128-ld-952711953-husqvarna-string-trimmer/engine-1/">Engine parts list (PartsTree)</a></figcaption>
</figure>

<figure class="project-figure" style="margin: 0;">
  <a href="{{ '/assets/images/husqvarna-128ld-shaft-handle.webp' | relative_url }}">
    <img src="{{ '/assets/images/husqvarna-128ld-shaft-handle.webp' | relative_url }}" alt="Exploded view of the shaft and handle assembly showing the throttle control, flexible drive shaft, bevel gearbox, guard, and cutting head" width="1630" height="1252" loading="lazy">
  </a>
  <figcaption><strong>Shaft and handle assembly.</strong> The throttle cable connects the trigger to the engine, and the drive shaft carries torque to the cutting head. <a href="https://www.partstree.com/models/128-ld-952711953-husqvarna-string-trimmer/shaft-amp-handle-0/">Shaft and handle parts list (PartsTree)</a></figcaption>
</figure>
</div>

<a href="{{ '/projects/' | relative_url }}" class="back-arrow"><i class="bi bi-arrow-left-circle-fill"></i> Back to Projects</a>

</article>
