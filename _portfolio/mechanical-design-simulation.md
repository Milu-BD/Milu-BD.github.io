---
title: "Mechanical Design and Engineering Simulation Portfolio"
collection: portfolio
excerpt: "SolidWorks surface, sheet metal, solid and mold tool design, with static structural and CFD studies in ANSYS Mechanical, ANSYS Fluent and CFD-Post."
---

## Project Overview

This portfolio brings together my mechanical design and simulation work, from CAD models of consumer, automotive and refrigeration components to fabricated setups and numerical analysis. The design work was carried out in SolidWorks and covers surface modeling, sheet metal, solid features and mold tools. The simulation work was carried out in ANSYS and covers one static structural study and three computational fluid dynamics (CFD) studies.

<figure>
  <img src="/images/portfolio/mechanical-design/condenser-fan-assembly.jpg" alt="SolidWorks assembly of a fin type condenser coil with fan and fan casing">
  <figcaption>Refrigerator condenser assembly in SolidWorks: fin type condenser, condenser fan and fan casing.</figcaption>
</figure>

## Problem Statement

The work addresses four recurring questions in mechanical product development:

* **Geometry:** how to model freeform bodies, folded sheet metal and multi-part assemblies accurately in CAD.
* **Manufacturability:** how to prepare a part for production, through flat patterns for sheet metal and core, cavity and slider separation for molded parts.
* **Structural response:** how a lever-type component deforms, and where bending stress concentrates, under an applied load.
* **Flow behavior:** how body shape affects the pressure on a vehicle, and how velocity and pressure are distributed in branching and curved pipes.

## Design and Methodology

### Surface modeling

Freeform bodies were built from sketches, 3D sketches and reference planes using lofted, boundary, swept and filled surfaces. These were then trimmed, knitted and thickened as each model required. Models include a Lamborghini Gallardo (body frame, wheels, axles and mirrors), two computer mice, a cross joint, a solar distillation setup and a benchmarked egg tray.

<figure>
  <img src="/images/portfolio/mechanical-design/car-surface-model.jpg" alt="SolidWorks surface model of a Lamborghini Gallardo">
  <figcaption>Lamborghini Gallardo assembly, with the body frame built by surface modeling.</figcaption>
</figure>

### Sheet metal design

Sheet metal parts were developed with base flanges, edge flanges and sketched bends, and flat patterns were generated from the folded models. Models include a two-part box (frame and cover) that was also made as a physical product, a CPU casing, a hopper and a benchmarked condenser fan.

<figure>
  <img src="/images/portfolio/mechanical-design/cpu-casing-sheet-metal.jpg" alt="SolidWorks sheet metal model of a CPU casing">
  <figcaption>CPU casing modeled with SolidWorks sheet metal features.</figcaption>
</figure>

### Solid modeling and assemblies

Component-level parts were modeled with extrude, revolve, sweep, loft and pattern features and brought together as assemblies:

* **Bicycle:** chassis, wheels, steering, seat, chain, crankset, pedals and axles.
* **Refrigerator condenser unit:** fin type condenser, condenser fan and fan casing.
* **Crank mechanism:** piston, cylinder, crankshaft, connecting rod and rod cap, shown at top and bottom dead center.

### Mold tool design

Mold tools were created for a sitting tool, the Walton L51 front casing and a button. The sitting tool workflow used scale, draft, parting line, shut-off surfaces, tooling split and core features to separate the mold into core, cavity and sliders.

<figure>
  <img src="/images/portfolio/mechanical-design/button-mold.jpg" alt="SolidWorks mold tool for a button showing cavity, product and core">
  <figcaption>Button mold tool. Left to right: cavity, molded product and core.</figcaption>
</figure>

### Practical development

Three designs were taken from CAD to physical build:

* **334L VF external condenser setup:** condenser tube and sheet metal base, installed alongside the compressor.
* **Storing box setup:** corner and channel components forming the frame of the box.
* **Thermal conductivity measurement setup:** an enclosed test box with a hinged door and a lamp inside.

### Simulation approach

* **Structural:** the geometry was meshed, a fixed support and a force were applied, and total deformation and normal stress were evaluated.
* **CFD:** meshed fluid domains with defined inlets, outlets and walls were solved with the pressure-based solver in double precision. The results were examined as velocity and pressure contours.

## Software and Tools

| Software | Module or toolset | Work performed |
|---|---|---|
| SolidWorks Premium 2015 | Surfaces | Vehicle body, computer mice, cross joint, solar distillation setup, egg tray |
| | Sheet Metal | Box frame and cover, CPU casing, hopper, condenser fan, condenser base |
| | Features and Assembly | Bicycle, condenser unit, crank mechanism, household items, practical setups |
| | Mold Tools | Sitting tool, Walton L51 front casing, button |
| ANSYS 15.0 | Mechanical (Static Structural) | Deformation and normal stress of a lever-type component |
| | Fluent | CFD of a vehicle, a splitting pipe and a sinusoidal pipe |
| | CFD-Post | Vehicle pressure comparison and sinusoidal pipe velocity contours |

## Simulation and Analysis

### Static structural analysis of a lever-type component

One end of the component was fixed and a 100 lbf force was applied in the Y direction at the opposite hole.

| Result | Minimum | Maximum |
|---|---|---|
| Total deformation | 0 in | 0.051978 in |
| Normal stress, X axis (whole body) | -13,257 psi | 13,282 psi |
| Normal stress, X axis (path across the mid-section) | -12,752 psi | 12,721 psi |

Deformation increases from the fixed end to a maximum at the loaded end. The stress contour shows a bending pattern, with compression along the upper edge and tension along the lower edge, both peaking near the narrow mid-section.

<figure>
  <img src="/images/portfolio/mechanical-design/lever-total-deformation.png" alt="ANSYS total deformation contour with a maximum of 0.051978 inches at the loaded end">
  <img src="/images/portfolio/mechanical-design/lever-normal-stress.png" alt="ANSYS normal stress contour ranging from -13257 to 13282 psi">
  <figcaption>Total deformation (top) and normal stress along the X axis (bottom) in ANSYS Mechanical.</figcaption>
</figure>

### CFD of two vehicle shapes

Two vehicle body shapes were compared in a 3D domain, one with a stepped front above the cab and one with a sloped front. The Fluent setup shown uses the standard k-epsilon turbulence model, with reference values of 100 km/h velocity, 1.225 kg/m³ density and 1.101254 m² area.

On a common scale of -1,482 to 731.1 Pa, both shapes show the highest pressure on the front face. The stepped shape has a second high-pressure region on the exposed face above the cab. On the sloped shape that region is reduced, while a zone of strong negative pressure appears at the leading edge of the roof.

<figure>
  <img src="/images/portfolio/mechanical-design/vehicle-pressure-comparison.png" alt="CFD-Post pressure contours and streamlines for two vehicle shapes side by side">
  <figcaption>Pressure contours and streamlines for the two vehicle shapes in CFD-Post.</figcaption>
</figure>

### Flow in a splitting pipe

A 2D model with one inlet and three outlets was solved with the standard k-epsilon turbulence model and a reference velocity of 1 m/s.

* **Velocity magnitude:** 0 to 1.10 m/s. A low-velocity region forms along the outer side of the upper branch.
* **Static pressure:** -188.35 to 366.67 Pa. The largest pressure variations occur at the junction where the flow divides.

### Flow in a sinusoidal pipe

A 3D curved pipe was solved with the SST k-omega turbulence model and a reference velocity of 1 m/s. The velocity contour ranges from 0 at the wall to 1.334 m/s, with the fastest flow close to the inner side of the first bend.

<figure>
  <img src="/images/portfolio/mechanical-design/sinusoidal-pipe-velocity.png" alt="CFD-Post velocity contour in a sinusoidal pipe with a maximum of 1.334 metres per second">
  <figcaption>Velocity contour in the sinusoidal pipe in CFD-Post.</figcaption>
</figure>

## Outcomes

* Produced CAD models across four SolidWorks toolsets: surfaces, sheet metal, solid features and mold tools.
* Developed flat patterns for sheet metal parts, and core and cavity sets for three molded products.
* Carried an external condenser setup, a storing box and a thermal conductivity measurement setup from CAD to physical build.
* Identified the narrow mid-section as the critical bending region of the lever-type component under a 100 lbf load.
* Showed how a sloped vehicle front changes the pressure distribution compared with a stepped one.
* Located the low-velocity and high-pressure regions in branching pipe flow, and the peak-velocity region in curved pipe flow.
