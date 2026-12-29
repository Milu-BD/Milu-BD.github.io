---
title: "Refrigerator Cooling Design"
collection: portfolio
excerpt: "Design, analysis, testing, and optimization of refrigeration systems for household appliances at Walton Hi-Tech Industries PLC."
---

**Refrigeration Systems Design & Control Engineer**  
Sr. Asst. Director, Research & Innovation Department, Walton Hi-Tech Industries PLC, 2021 – Present

I work on the design, analysis, testing and optimization of refrigeration systems for household appliances: cooling circuits, thermal performance, reliability and safety testing, embedded control and product improvement.

| Product type | Evaporator | Developed models | Current models |
|---|---|---|---|
| Double door | Frost, skin type | 365L, 358L, 348L, 333L, 312L, 309L, 307L, 295L, 265L, 213L | 370L, 347L |
| Single door, export | Frost, roll-bond | 225L, 193L, 165L, 50L | 225L, 193L, 165L |
| Single door vertical freezer | Frost, rack | – | 334L, 272L |

## Cabinet Sizes

{% include refrigerator/size-lineup.html %}

## Evaporator Types

* **Skin type:** the refrigerant tube is fixed to the outside of the freezer liner, so the compartment walls do the cooling and the inside stays clear.
* **Roll-bond:** the refrigerant channels are formed between two bonded aluminium sheets, which are shaped into the freezer box of a single door refrigerator.
* **Rack:** the refrigerant tube forms the shelves themselves, so each layer of a vertical freezer is cooled directly.

## Developed Models

### Double door (frost, skin type evaporator)

{% include refrigerator/cards.html group="double-door" status="developed" %}

### Single door, export (frost, roll-bond evaporator)

{% include refrigerator/cards.html group="single-door" status="developed" %}

## Current Models

### Double door (frost, skin type evaporator)

{% include refrigerator/cards.html group="double-door" status="current" %}

### Single door vertical freezer (frost, rack evaporator)

{% include refrigerator/cards.html group="vertical-freezer" status="current" %}

### Single door, export (frost, roll-bond evaporator)

Work also continues on the **225L**, **193L** and **165L** models. Their details are under [Developed Models](#developed-models).

{% include refrigerator/roadmap.html %}

## Example: Heat Load of the 165L Model

This is step 2 of the roadmap for one developed model. The heat load is calculated separately for each compartment at an ambient temperature of 43 °C. The calculation tool was built in Visual Basic, considering our practical data.

{% include refrigerator/heat-load-165.html %}

Select a screenshot to see it at full size.

{% include refrigerator/screenshot.html file="165l-heat-load-fc.png" alt="Heat load calculation sheet for the freezer compartment of the 165L model" caption="Freezer Compartment (FC): static load 33.05 W, dynamic load 36.10 W." %}

{% include refrigerator/screenshot.html file="165l-heat-load-pc.png" alt="Heat load calculation sheet for the fresh food compartment of the 165L model" caption="Fresh Food Compartment (PC): static load 5.43 W, dynamic load 20.08 W." %}

{% include refrigerator/screenshot.html file="165l-heat-load-vc.png" alt="Heat load calculation sheet for the vegetable compartment of the 165L model" caption="Vegetable Compartment (VC): static load 2.53 W, dynamic load 6.48 W." %}

The heat load is the basis for selecting the compressor in step 3.

## Example: Refrigerant Charge of the 213L Model

In step 3 of the roadmap, the compressor is selected from the heat load calculation, as in the [165L example](#example-heat-load-of-the-165l-model) above. The refrigerant charge is calculated with a simulator, which takes the refrigerant, cooling type, tube sizes, and compressor and oil volumes. The simulator was created by E. Suzuki in Visual Basic, considering our practical data, and is used by all the cooling engineers.

{% include refrigerator/screenshot.html file="213l-refrigerant-charge-tool.jpg" alt="Input window of the refrigerator proper charge amount calculation tool" caption="The input window of the refrigerant charge simulator, created by E. Suzuki." %}

{% include refrigerator/screenshot.html file="213l-refrigerant-charge-results.jpg" alt="Calculated system volumes and refrigerant amounts for the 213L model" caption="Result for the 213L model with R600a at an ambient temperature of 38 °C." %}

## Evaporator, Condenser and Suction-Capillary Tube Design

This is step 4 of the roadmap.

### Roll-bond evaporator (193L)

The refrigerant channels are laid out on a flat aluminium sheet, which is then bent into the freezer box.

{% include refrigerator/screenshot.html file="rollbond-flat-drawing.jpg" alt="Dimensioned drawing of the flat roll-bond evaporator sheet with its refrigerant channels" caption="1. Flat sheet, 1005 × 273 mm, with the refrigerant channels, mounting slots and tube connections." %}

{% include refrigerator/screenshot.html file="rollbond-bent-drawing.jpg" alt="Dimensioned views and 3D model of the evaporator bent into a box" caption="2. Bent shape: 345.37 mm wide, 164.78 mm high and 273 mm deep, with 25.4 mm corner radii." %}

{% include refrigerator/screenshot.html file="rollbond-after-bending.jpg" alt="Photo of the finished roll-bond evaporator with the suction and capillary connections labelled" caption="3. Finished evaporator after bending, with the suction and capillary connections." %}

### Skin type evaporator

The refrigerant tube is fixed to the outside of the liner in parallel runs. The main spacing between the runs is 55 mm. All dimensions are in mm.

<div class="fridge-gallery">
{% include refrigerator/screenshot.html file="skin-fc-side-1.jpg" alt="Side of the freezer compartment liner with vertical evaporator tube runs and their spacing" caption="FC side" %}
{% include refrigerator/screenshot.html file="skin-fc-side-2.jpg" alt="Opposite side of the freezer compartment liner with mirrored vertical evaporator tube runs" caption="FC opposite side, mirrored" %}
{% include refrigerator/screenshot.html file="skin-fc-top.jpg" alt="Top of the freezer compartment liner with evenly spaced evaporator tube runs" caption="FC Top" %}
{% include refrigerator/screenshot.html file="skin-fc-back.jpg" alt="Back of the freezer compartment liner with horizontal evaporator tube runs" caption="FC Back" %}
{% include refrigerator/screenshot.html file="skin-pc-back.jpg" alt="Back of the fresh food compartment with evaporator tube runs on foil" caption="PC Back" %}
</div>

FC is the Freezer Compartment and PC is the Fresh Food Compartment. The first two pictures are the right and left sides of the FC.

### Rack type evaporator

The refrigerant tube is bent into racks that also serve as the shelves. The 334L design, named 325L on the drawing, has seven racks connected one above the other, with an overall height of 1224 mm. It uses copper coated mild steel tube, 1.2 mm mild steel wire and a powder coating.

{% include refrigerator/screenshot.html file="rack-drawing-334l.jpg" alt="Drawing of the 334L rack type evaporator with side, front, section and isometric views" caption="Design drawing of the 334L rack type evaporator (past name 325L), with a section view of each rack type." %}

{% include refrigerator/screenshot.html class="is-tall" file="rack-in-cabinet.jpg" alt="Open upright cabinet with white rack evaporators at several levels" caption="Rack evaporators installed in an upright cabinet." %}

### Skin type condenser on the side cabinet (internal)

The condenser tube is fixed to the inside of the cabinet's outer panels. It runs along one side, crosses the section that joins the two sides and continues along the other side. The runs are 55 or 110 mm apart. All dimensions are in mm.

{% include refrigerator/screenshot.html file="skin-condenser-side-1.jpg" alt="Inside of one side panel with the condenser tube runs and their spacing" caption="1. Condenser tube on one side panel." %}

{% include refrigerator/screenshot.html file="skin-condenser-middle.jpg" alt="Section joining the two side panels with the condenser tube crossing between them" caption="2. Section joining the two sides, where the tube crosses over." %}

{% include refrigerator/screenshot.html file="skin-condenser-side-2.jpg" alt="Inside of the other side panel with the condenser tube runs and their spacing" caption="3. Condenser tube on the other side panel." %}

### Suction-capillary tube

In the suction-capillary arrangement, the capillary tube is in contact with the suction line, so the cold vapor returning to the compressor cools the liquid on its way to the evaporator.

**Aluminium based design**

{% include refrigerator/screenshot.html file="suction-aluminium.jpg" alt="Three stages of the aluminium based suction-capillary tube, from foil tape to heat shrinkage tube" caption="An 1840 mm aluminium section between two copper ends. From top to bottom: foil tape, heat shrinkage tube on the joints, and the finished assembly with the capillary." %}

**Copper based design**

{% include refrigerator/screenshot.html file="suction-copper.jpg" alt="Straight copper based suction tube with the capillary attached and dimensions marked" caption="The capillary runs along 1800 mm of the suction tube, with free ends on the compressor side and the evaporator side." %}

**Bent profile**

<div class="fridge-gallery">
{% include refrigerator/screenshot.html file="suction-bending.jpg" alt="Suction tube bent around three round formers, with the start point marked" caption="Bending the tube. The Bengali notes say to bend the suction tube until it touches the support, and that it takes the position shown after bending." %}
{% include refrigerator/screenshot.html class="is-small" file="suction-bent-profile.jpg" alt="Dimensioned drawing of the bent suction tube" caption="Profile drawing: 326 mm wide and 1440 mm high, with a 45 mm bend radius." %}
</div>

### Tube sizes (213L)

| Part | Tube length | Inner diameter |
|---|---|---|
| Condenser | 22,140 mm | 3.2 mm |
| Capillary | 3,055 mm | 0.8 mm |
| Evaporator | 13,360 mm | 5.4 mm |
| Suction line | 2,320 mm | 5.5 mm |

## Key Responsibilities

* Design and optimization of refrigerator cooling circuits.
* Thermal performance analysis and energy-efficiency evaluation.
* Reliability and safety testing of refrigeration systems.
* Performance validation under various operating conditions.
* Embedded control system integration and troubleshooting.
* Data acquisition, analysis, and technical reporting.
* Root-cause analysis and engineering investigations.
* Cross-functional collaboration with design, manufacturing, and quality teams.

## Technical Areas

Refrigeration systems, heat transfer and thermal engineering, cooling circuit design, embedded control systems, IoT applications, product testing and validation, and energy-efficient technologies.

<small>Specifications are from the manufacturer's product pages and retailer listings for these models, and can differ between production versions.</small>
