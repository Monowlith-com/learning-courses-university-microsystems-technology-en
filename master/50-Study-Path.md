---
document_id: university_microsystems_technology_en:study-path
series_id: university_microsystems_technology_en:_index
series_part: 39
document_version: 1.0.4
created: '2026-11-29'
updated: '2026-12-04'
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

Plan roughly 72 to 103 hours. Allow about 90 minutes per lesson for reading, drawing your own sketch and attempting the exercises. Add time for review and the project report. Before starting, check that you can convert millimeters to micrometers, verify the dimensions of a formula and calculate a voltage divider. Cross-sections, units, force direction and reference potential matter as much as the numerical result.

1. Work through [scaling](30-M01-L01.md) and [microfabrication](30-M02-L01.md). Draw four cross-sections from starting wafer to a released structure and specify a quantity to check at each critical stage.
2. Work through [bending](30-M03-L01.md), [resonance](30-M03-L02.md), [pressure diaphragms](30-M03-L03.md) and [capacitive readout](30-M04-L01.md). State sign conventions, dimensional checks and validity limits on your model sheet.
3. Check your understanding with [calibration](30-M04-L03.md). Repeat a calculation with a different offset, measurement bandwidth or sample rate, and explain the change.
4. Start with one application route, then cover the remaining advanced modules. Continue through [multiphysics](30-M08-L01.md) and [tolerances](30-M08-L02.md) to the [pressure sensor project](30-M08-L03.md).

- [M11 – Thin-film mechanics and system integration](30-M11-L01.md) — After M2, M3, M4, M7 and M9: calculate film stress and then select a CMOS–MEMS integration option. Extend the capstone with process, curvature and electrical verification criteria.

## Advanced study routes {#S2}

| Focus | Sequence | Deliverable |
|---|---|---|
| Device dynamics and sensing | [Resonance](30-M03-L02.md), [microactuation](30-M05-L01.md), [inertial sensing](30-M05-L03.md) | Frequency response showing useful bandwidth and sign conventions |
| Microfluidics and transducers | [Hydraulics](30-M06-L01.md), [mixing](30-M06-L02.md), [micro-optics and micro-acoustics](30-M06-L03.md) | Channel design with pressure drop, mixing length and a measurable optical output |
| Process integration | [Lithography](30-M02-L01.md), [release](30-M02-L03.md), [packaging](30-M07-L01.md), [failure analysis](30-M07-L03.md) | Process cross-sections and test matrix covering geometry, sealing and failure mechanisms |

**Additional routes:** If semiconductor knowledge is missing, [M9-L1](30-M09-L01.md) follows M2 and M4. [M9-L2](30-M09-L02.md) connects process planning and measurement uncertainty after M7-L2. After M3–M5, [M10-L1](30-M10-L01.md) and [M10-L2](30-M10-L02.md) help assess measurement bandwidth and actuator limits before the capstone.

**Microelectronics and nanoscale scaling:** After [M9-L1](30-M09-L01.md), study the [MOS capacitor](30-M12-L01.md) and [MOSFET](30-M12-L02.md), followed by [CMOS power](30-M13-L01.md) and [quantum confinement](30-M13-L02.md). Produce a characteristic-curve comparison, a power budget and a justified model limit for the selected design.

**Reliability specialization:** [M14-L1](30-M14-L01.md) · [M14-L2](30-M14-L02.md). Prepare a lifetime analysis with censoring and a sensitivity table for extrapolation.

## Project submission and checks {#S3}

A complete project report includes a requirements sheet, mechanical and electrical models, a table of pressure steps, a tolerance assessment, process and package sketches and a test matrix. Assign a verification method and an observable acceptance criterion to every requirement. Label calculated and synthetic values. Link the relevant models and evidence in the [sources](60-Sources.md).

For a self-check, another reader should be able to reproduce a row of your table from your assumptions. Then test whether a plausible manufacturing deviation can cause the design to miss its targets. Use the [course overview](20-Overview.md) to find the lesson relevant to each open question.

## Sources {#S4}

- [ETH Zürich – Curriculum, Master of Science in Micro and Nanosystems](https://master-micronano.ethz.ch/curriculum.html) · Core and laboratory courses, advanced study profiles · Last accessed: 2026-11-29
- [Universität Freiburg – Modulhandbuch B.Sc. Mikrosystemtechnik, PO 2018](https://www.tf.uni-freiburg.de/bilder/studium_lehre/modulhandbuecher/modulhandbuch-b-sc-mst-po-2018-stand-april-2024) · p. 135, sensors and actuators · Last accessed: 2026-11-29

- [Universität Freiburg – BSc Mikrosystemtechnik](<https://www.tf.uni-freiburg.de/de/studium/mikrosystemtechnik/b-sc-mikrosystemtechnik>) · Studienstruktur, Grundlagen und Labor · Last accessed: 2026-12-04
- [Universität Freiburg – MSc Mikrosystemtechnik](<https://www.tf.uni-freiburg.de/de/studium/mikrosystemtechnik/m-sc-mikrosystemtechnik>) · Pflichtkern, Wahlpflichtfächer und Vertiefungen · Last accessed: 2026-12-04
- [University of Glasgow – PHYS5080 Microfabrication Techniques](<https://webvhpool.gla.ac.uk/coursecatalogue/course/?code=PHYS5080>) · Indexed course catalogue: MEMS process integration and CMOS · Search index consulted; direct full text not verified: 2026-12-04
- [TU Hamburg – Modulhandbuch MSEMS, 2026](<https://studienplaene.tuhh.de/po/MB/mhb_MSEMS_kh_w25_von_20260601_v_0_en_dual.html>) · Indexed module handbook: fabrication and integration · Search index consulted; direct full text not verified: 2026-12-04
- [EPFL – MICRO-304 Microfabrication II](<https://edu.epfl.ch/studyplan/en/bachelor/microengineering/coursebook/microfabrication-ii-MICRO-304>) · Indexed Bachelor course description · Search index consulted; direct full text not verified: 2026-12-04
- [EPFL – MICRO-534 Advanced MEMS & microsystems](<https://edu.epfl.ch/studyplan/en/master/microengineering/coursebook/advanced-mems-microsystems-MICRO-534>) · Indexed Master course description · Search index consulted; direct full text not verified: 2026-12-04
- [EPFL – Micro- and Nanotechnologies for Integrated Systems 2026–27](<https://edu.epfl.ch/studyplan/en/master/micro-and-nanotechnologies-for-integrated-systems/>) · Blocks 1–2 and Group 1: microelectronics, nanoelectronics and semiconductor devices · Last accessed: 2026-12-04
