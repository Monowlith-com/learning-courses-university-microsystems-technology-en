---
document_id: "university_microsystems_technology_en:introduction"
series_id: "university_microsystems_technology_en:_index"
series_part: 1
document_version: "1.0.0"
created: "2026-11-29"
updated: "2026-11-29"
title: "Introduction – Microsystems Technology"
author: "Stephan Kühn"
document_type: "Supporting material"
project_name: "Learning Courses"
course: "Microsystems Technology"
language: "en"
group: "Supporting material"
study_level: "University"
study_role: "Subject introduction"
categories: ["Education/Learning Courses", "University/Microsystems Technology"]
keywords: ["Microsystems Technology", "MEMS", "Introduction – Microsystems Technology"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-microsystems-technology-en"
license: "CC BY-NC-SA 4.0 International"
---

# Introduction – Microsystems Technology {#introduction}

## What makes a microsystem {#S1}

Microsystems technology designs and manufactures systems whose behavior depends on features at the micrometer scale. A movable diaphragm can convert pressure into deflection, electrodes can sense that motion electrically, and an electronic circuit can return a calibrated measurement. The sensor can sit inside a considerably larger package. Alongside microelectromechanical systems (MEMS), microsystems include optical and fluidic functions. The defining features are the small active structures and their interaction with the rest of the system.

## Why small structures are useful {#S2}

Small sensors can be integrated into a range of devices, and many similar structures can be manufactured on a wafer in parallel. A narrow gap can yield a measurable difference between two capacitances, while a small channel can guide small volumes of liquid. The practical question is whether the complete system retains its intended function in the presence of changing temperature, disturbances and manufacturing variation. That determines whether a physical principle can become a useful device.

## From chip fabrication to moving structures {#S3}

Many microfabrication techniques originated in microelectronics. Lithography defines patterns on a wafer, deposition adds films and etching removes selected material. Micromachining uses related steps to release a beam or create a cavity under a diaphragm, for example. The resulting mechanical degree of freedom is coupled to readout or actuation. This extends the process logic from making conducting and insulating features to designing movable components.

## Questions that guide design {#S4}

What length, gap and stiffness produce a resolvable signal at the specified input? How can offset and drift be distinguished from a real input? Which fabrication variations threaten stability or yield? These questions require mechanics, electronics and manufacturing to be considered together. Greater sensitivity can come from a softer spring. The same change can increase shock displacement and susceptibility to contact.

## Scaling and transduction {#S5}

With geometric miniaturization, surface area grows relative to volume. A readout that converts motion to capacitance change depends on electrode area and gap, among other quantities. In microfluidics, molecular transport across short distances can be important. These relations connect geometry to function. Material choice, process compatibility, readout, packaging and measurement determine whether a geometry works in practice.

## From model to measurement {#S6}

Design starts with a measurable requirement and a model that exposes the dominant effects. Hand calculations, cross-section sketches and equivalent circuits provide an initial comparison. More detailed simulations of critical properties are checked against reference cases. A suitable measurement then checks whether the model represents the real structure under the intended conditions. Repeats, documented references and reported uncertainty are part of the result.

## Where microsystems are used {#S7}

Pressure sensors respond to diaphragm deformation. Accelerometers sense the relative motion of a suspended mass. Optical systems can steer a beam with a movable micromirror. Microfluidic systems combine channels, fluid ports and a measurement site in a compact assembly. These applications use different physical models, yet share a path from geometry and fabrication through transduction to a test decision.

## How neighboring disciplines contribute {#S8}

Mechanics explains deformation and vibration, electrical engineering excitation and readout, materials science film properties, and physics transport and fields. Fluid mechanics and optics contribute when a system handles liquids or light. Microsystems technology brings these disciplines together at specific interfaces. Examples include the effect of a fabrication deviation on stiffness or the effect of package stress on electrical zero.

## Integration as a present design challenge {#S9}

Heterogeneous integration combines sensors, electronics and optical functions made from different materials within one assembly. Wafer-level encapsulation and vertical interconnects make compact systems possible, while requiring compatible bonding processes and reproducible contacts. A sealed cap can maintain a defined gaseous environment for a moving structure. Cavity pressure changes and mechanical stresses remain important matters to test.

## Outlook {#S10}

A pressure sensor shows how the layer stack, diaphragm mechanics, readout and test plan depend on each other. The [course overview](20-Overview.md) leads from these foundations to applications and the design project.

## Sources {#S11}

- [Universität Freiburg – Mikrosystemtechnik (Bachelor of Science)](https://www.tf.uni-freiburg.de/de/studium/mikrosystemtechnik/b-sc-mikrosystemtechnik) · Programme content and study plan, foundations and systems design · Last accessed: 2026-11-29
- [ETH Zürich – Microsystems I: Process Technology and Integration](https://www.vvz.ethz.ch/Vorlesungsverzeichnis/dozent.view?ansicht=2&dozide=10031028&lang=en&semkez=2026W) · 151-0621-00L, silicon processes, thin-film mechanics and process integration · Last accessed: 2026-11-29
- [ETH Zürich – Microsystems II: Devices and Applications](https://www.vvz.ethz.ch/Vorlesungsverzeichnis/sucheLehrangebot.view?abschnittId=121897&ansicht=2&lang=de&seite=1&semkez=2026S) · 151-0172-00L, transducers, analog electronics, simulation and device examples · Last accessed: 2026-11-29
- [MIT OpenCourseWare – Micro/Nano Processing Technology, Lecture Notes](https://ocw.mit.edu/courses/6-152j-micro-nano-processing-technology-fall-2005/pages/lecture-notes/) · Lectures 2–18, process sequence, thin films and patterning · Last accessed: 2026-11-29
- [MIT OpenCourseWare – Design and Fabrication of Microelectromechanical Devices, Lecture Notes](https://ocw.mit.edu/courses/6-777j-design-and-fabrication-of-microelectromechanical-devices-spring-2007/pages/lecture-notes/) · Lectures on structural mechanics, multidomain models, design and device cases · Last accessed: 2026-11-29
- [NIST – Technical Note 1297: 5. Combined Standard Uncertainty](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-5-combined-standard-uncertainty) · Sections 5.1–5.2, uncertainty propagation and systematic effects · Last accessed: 2026-11-29
- [Fraunhofer ISIT – Heterointegration for Complex Microsystems](https://www.isit.fraunhofer.de/en/research-areas/mems-applications/heterointegration.html) · Sections on hermetic encapsulation, wafer bonding and vertical interconnects · Last accessed: 2026-11-29
