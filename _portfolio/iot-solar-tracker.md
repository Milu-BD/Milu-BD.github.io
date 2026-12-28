---
title: "Fabrication and Performance Analysis of an IoT-Based Smart Solar PV-Panel Tracking System"
collection: portfolio
excerpt: "Design, fabrication, implementation, and performance evaluation of an intelligent solar photovoltaic (PV) panel tracking system integrated with Internet of Things (IoT) technology."
---

**B.Sc. thesis, Department of Mechanical Engineering, Rajshahi University of Engineering & Technology (RUET), February 2021**  
Al-Hifazat Milu and Nadim Mahamud, supervised by Prof. Dr. Nirendra Nath Mustafi  
[Read the thesis on ResearchGate](https://www.researchgate.net/publication/416922561_Fabrication_and_Performance_Analysis_of_an_IoT_Based_Smart_Solar_PV-Panel_Tracking_System) (DOI: [10.13140/RG.2.2.12387.11049](https://doi.org/10.13140/RG.2.2.12387.11049))

We built a two-axis solar tracker that calculates where the sun is, turns a 5 W panel to face it, and reports the panel's output to a phone. We then tested it against a panel of the same capacity fixed at a 50° tilt, over three days in Rajshahi.

| Measured, 9:00 to 15:00 | Tracking panel | Fixed panel |
|---|---|---|
| Energy efficiency | 6.96% to 9.12% | 2.53% to 7.46% |
| Exergy efficiency | 8.81% to 15.23% | 4.19% to 10.68% |

<figure>
  <img src="/images/portfolio/solar-tracker/prototype.jpg" alt="Prototype solar tracker outdoors, with labels for the PV panel, servo motor, pulley and wire, gears, control circuit and 9 V adapter">
  <figcaption>The finished prototype during testing.</figcaption>
</figure>

## Problem

A fixed panel faces the sun directly for only part of the day, so it collects less energy in the morning and afternoon. Many trackers find the sun with light sensors. This one works from the date and time instead, so it can hold the right angle in cloudy weather too.

The thesis had four objectives:

1. Fabricate an IoT based smart solar tracking system.
2. Analyze its energy and exergy.
3. Analyze its accuracy.
4. Compare its performance with a fixed panel.

## How It Works

{% include solar-tracker/block-diagram.html %}

1. A real time clock gives the date and time.
2. The controller calculates the sun's altitude and azimuth for Rajshahi (latitude 24.37° N).
3. One servo turns the panel to the azimuth angle and a second tilts it to the altitude angle.
4. A power sensor measures the panel's voltage and current, and the readings appear in the Blynk app with the two angles.

The sun's position comes from these equations, where *n* is the day of the year and *ST* is solar time in hours:

| Quantity | Equation |
|---|---|
| Declination | δ = 23.45 sin[360/365 × (284 + n)] |
| Hour angle | ω = 15 (ST − 12) |
| Altitude | α = sin⁻¹(sin δ sin φ + cos δ cos φ cos ω) |
| Azimuth | ψ = 180 + sin⁻¹(sin ω cos δ / cos α) |

## Mechanical Design

The structure was modeled in SolidWorks as a pan and tilt mechanism, then fabricated.

<figure>
  <img src="/images/portfolio/solar-tracker/solidworks-model.jpg" alt="SolidWorks model of the tracker with labels for bearings, motors, PV panel, pulley and wire, and gears">
  <figcaption>SolidWorks model of the full setup.</figcaption>
</figure>

* **Pan (azimuth):** a servo drives the vertical shaft through a pair of 1.5 inch, 34-tooth gears.
* **Tilt (altitude):** a servo turns a 1.5 inch pulley, and a wire tilts the panel about the horizontal shaft.
* **Support:** each shaft runs on two bearings. The moving assembly weighs 1.43 kg, including the 1 kg panel.

A load calculation confirmed that the MG995 servo is strong enough for both axes:

| Axis | Torque needed | MG995 torque |
|---|---|---|
| Pan | 0.267 N·m | 0.98 N·m |
| Tilt | 0.027 N·m | 0.98 N·m |

<figure class="solar-photos">
  <img src="/images/portfolio/solar-tracker/gear-mechanism.jpg" alt="Driver gear and driven gear of the pan axis">
  <img src="/images/portfolio/solar-tracker/shafts-and-bearings.jpg" alt="Horizontal and vertical shafts with their bearings behind the panel">
  <figcaption>The gear pair for the pan axis, and the two shafts with their bearings.</figcaption>
</figure>

## Electronics and IoT

| Part | Role |
|---|---|
| ESP-01 Wi-Fi module | Runs the tracking program and connects to the internet |
| DS3231 real time clock | Provides the date and time |
| INA219 power module | Measures panel voltage and current |
| MG995 servo motors (2) | Turn and tilt the panel |
| LM7805 and AMS1117 regulators | Supply 5 V to the servos and 3.3 V to the electronics from a 9 V input |
| SUNCO SSM 5 solar panel | 5 W peak, 21 V open circuit, 0.35 A short circuit, 72 cells |

**Software:** SolidWorks for the design, EasyEDA for the circuit, C++ with Arduino libraries for the controller, and Blynk for remote monitoring.

<figure class="solar-photos">
  <a href="/images/portfolio/solar-tracker/circuit-diagram.png"><img src="/images/portfolio/solar-tracker/circuit-diagram.png" alt="Circuit diagram connecting the servos, regulators, ESP-01, DS3231 and INA219"></a>
  <img class="app" src="/images/portfolio/solar-tracker/blynk-dashboard.jpg" alt="Blynk app showing voltage, current, power, azimuth, altitude, date and time">
  <figcaption>The circuit diagram, which opens at full size, and the Blynk dashboard at 8:00 on 24 February 2021.</figcaption>
</figure>

## Testing

Readings were taken every 30 minutes from 9:00 to 15:00 on three days. The fixed panel had the same capacity and faced north-south at a 50° tilt, which is the optimum for Rajshahi from November to February. Energy and exergy efficiency were calculated from the first and second laws of thermodynamics.

| Instrument | Measured |
|---|---|
| Pyranometer | Solar irradiance |
| Pyrometer | Temperature |
| Anemometer | Wind speed |
| Multimeter | Voltage and current, to check the IoT readings |
| Level meter and compass | Altitude and azimuth angles |

{% include solar-tracker/day-charts.html metric="irradiance" caption="Solar irradiance (W/m²) on the three test days. It was highest between 11:30 and 13:30." %}

## Results

### Power output

The tracking panel produced more power at every reading. The gap was widest in the morning and afternoon. At 9:00 it gave 2.23 to 2.87 W, against 0.80 to 1.09 W from the fixed panel. The highest output was 4.604 W, at 13.23 V and 0.348 A.

{% include solar-tracker/day-charts.html metric="power" caption="Power output (W) of the tracking and fixed panels." %}

### Energy efficiency

The tracking panel stayed at about 7% or higher all day, while the fixed panel came near that only around midday.

{% include solar-tracker/day-charts.html metric="energy" caption="Energy efficiency (%) of the tracking and fixed panels." %}

### Exergy

Exergy efficiency compares the useful output of the panel with the useful energy available in the sunlight. It was higher for the tracking panel, and the analysis showed that most of the incoming exergy is destroyed by irreversibility in the panel.

### Accuracy

| Comparison | Error |
|---|---|
| Calculated and measured sun position, altitude | 0.84% to 6.87% |
| Calculated and measured sun position, azimuth | 1.26% to 4.64% |
| Calculated angle and actual panel angle, altitude | 0.44% to 4.76% |
| Calculated angle and actual panel angle, azimuth | 0% to 4.73% |
| App and multimeter, voltage | 1.13% to 4.93% |
| App and multimeter, current | 1.41% to 4.95% |

## Conclusion

Tracking raised both the energy and the exergy efficiency of the panel, and date and time alone were enough to point it accurately. The thesis also notes that on a small panel, running the tracker can use up most of the extra energy, so tracking suits larger panels.

The thesis recommends three next steps:

* Replace the phone app with a local server.
* Add irradiance and temperature readings to the app.
* Change the gear ratio so that a lower power motor can turn the vertical axis.
