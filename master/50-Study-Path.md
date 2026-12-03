---
document_id: university_microsystems_technology_en:study-path
series_id: university_microsystems_technology_en:_index
series_part: 31
document_version: 1.0.1
created: '2026-11-29'
updated: '2026-12-03'
title: Study path
author: Stephan Kühn
document_type: Supporting material
project_name: Learning Courses
course: Microsystems Technology
language: en
group: Supporting material
study_level: University
study_role: Study path
categories:
- Education/Learning Courses
- University/Microsystems Technology
keywords:
- Microsystems Technology
- MEMS
- Study path
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-microsystems-technology-en
license: CC BY-NC-SA 4.0 International
---

# Study path {#studienweg}

## Self-study sequence {#S1}

Plan roughly 60 to 85 hours. Allow about 90 minutes per lesson for reading, drawing your own sketch and attempting the exercises. Add time for review and the project report. Before starting, check that you can convert millimeters to micrometers, verify the dimensions of a formula and calculate a voltage divider. Cross-sections, units, force direction and reference potential matter as much as the numerical result.

1. Work through [scaling](30-M01-L01.md) and [microfabrication](30-M02-L01.md). Draw four cross-sections from starting wafer to a released structure and specify a quantity to check at each critical stage.
2. Work through [bending](30-M03-L01.md), [resonance](30-M03-L02.md), [pressure diaphragms](30-M03-L03.md) and [capacitive readout](30-M04-L01.md). State sign conventions, dimensional checks and validity limits on your model sheet.
3. Check your understanding with [calibration](30-M04-L03.md). Repeat a calculation with a different offset, measurement bandwidth or sample rate, and explain the change.
4. Start with one application route, then cover the remaining advanced modules. Continue through [multiphysics](30-M08-L01.md) and [tolerances](30-M08-L02.md) to the [pressure sensor project](30-M08-L03.md).

## Advanced study routes {#S2}

| Focus | Sequence | Deliverable |
|---|---|---|
| Device dynamics and sensing | [Resonance](30-M03-L02.md), [microactuation](30-M05-L01.md), [inertial sensing](30-M05-L03.md) | Frequency response showing useful bandwidth and sign conventions |
| Microfluidics and transducers | [Hydraulics](30-M06-L01.md), [mixing](30-M06-L02.md), [micro-optics and micro-acoustics](30-M06-L03.md) | Channel design with pressure drop, mixing length and a measurable optical output |
| Process integration | [Lithography](30-M02-L01.md), [release](30-M02-L03.md), [packaging](30-M07-L01.md), [failure analysis](30-M07-L03.md) | Process cross-sections and test matrix covering geometry, sealing and failure mechanisms |

**Additional routes:** If semiconductor knowledge is missing, [M9-L1](30-M09-L01.md) follows M2 and M4. [M9-L2](30-M09-L02.md) connects process planning and measurement uncertainty after M7-L2. After M3–M5, [M10-L1](30-M10-L01.md) and [M10-L2](30-M10-L02.md) help assess measurement bandwidth and actuator limits before the capstone.

## Project submission and checks {#S3}

A complete project report includes a requirements sheet, mechanical and electrical models, a table of pressure steps, a tolerance assessment, process and package sketches and a test matrix. Assign a verification method and an observable acceptance criterion to every requirement. Label calculated and synthetic values. Link the relevant models and evidence in the [sources](60-Sources.md).

For a self-check, another reader should be able to reproduce a row of your table from your assumptions. Then test whether a plausible manufacturing deviation can cause the design to miss its targets. Use the [course overview](20-Overview.md) to find the lesson relevant to each open question.

## Sources {#S4}

- [ETH Zürich – Curriculum, Master of Science in Micro and Nanosystems](https://master-micronano.ethz.ch/curriculum.html) · Core and laboratory courses, advanced study profiles · Last accessed: 2026-11-29
- [Universität Freiburg – Modulhandbuch B.Sc. Mikrosystemtechnik, PO 2018](https://www.tf.uni-freiburg.de/bilder/studium_lehre/modulhandbuecher/modulhandbuch-b-sc-mst-po-2018-stand-april-2024) · p. 135, sensors and actuators · Last accessed: 2026-11-29
