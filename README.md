# offshore-supply-vessel-design
Independent offshore supply vessel design study covering AutoCAD lines-plan drafting, Rhino 3D hull modelling, Excel hydrostatics, intact stability assessment using MaxSurf, and preliminary multiphase CFD resistance analysis in ANSYS Fluent.

# Offshore Supply Vessel — Design and Analysis

**Author:** Mayank Baroliya  
**Programme:** B.Tech, Naval Architecture and Ocean Engineering, IIT Madras  
**Project type:** Academic/coursework-based hull development with independent modelling and analysis

## Project overview

This project documents the hull-form development and preliminary analysis of an Offshore Supply Vessel (OSV). The original offsets were supplied through the Ship Drawing and Calculation course (OE2013). The lines plan was drafted in AutoCAD, while the three-dimensional hull modelling and subsequent study were undertaken through self-directed learning.

The work includes CAD drawing, Rhino hull geometry, Excel-based hydrostatic and intact-stability calculations, comparison with MaxSurf Stability, and a preliminary two-phase air–water resistance simulation in ANSYS Fluent.

## Principal particulars

| Parameter | Value |
|---|---:|
| Length overall (LOA) | 48.048 m |
| Length between perpendiculars (LBP) | 44.000 m |
| Breadth | 11.608 m |
| Depth | 5.176 m |
| Draught | 4.320 m |
| Block coefficient, Cb | 0.69 |

## Work performed

- Drafted the vessel lines plan in AutoCAD using the course-provided offsets.
- Developed the three-dimensional hull representation in Rhino.
- Prepared Excel hydrostatic and stability calculations, including sectional/volume integration, KB, BM, KM, GM and GZ-versus-heel calculations.
- Compared the updated Excel stability calculation with the supplied MaxSurf Stability output on a corrected KG basis.
- Set up a two-phase air–water ANSYS Fluent simulation at 15 knots and 4.32 m draught.

## Selected reported results

- Updated Excel stability workbook: KB = 2.4094 m, BM = 2.9237 m, KM = 5.3331 m, KG = 3.4929 m and GM = 1.8402 m.
- Updated Excel GZ table: maximum GZ = 0.3805 m at 20 degrees.
- Supplied MaxSurf plot: maximum GZ = 0.436 m at 18.4 degrees. The peak magnitudes differ; the report discusses the comparison and does not describe them as identical.
- ANSYS Fluent force monitor: approximately 235.49 kN resistance magnitude at 15 knots. First-order discretisation was used because of computational limitations.

These are project-reported results, not independent experimental validation.

## Repository contents

- `report/` — revised project report in DOCX and PDF formats.
- `cad/` — supplied AutoCAD drawing and Rhino 3DM geometry file.
- `calculations/` — updated Excel stability workbook.
- `results/` — GZ curve regenerated from the updated Excel workbook.

## Limitations and scope

The Fluent resistance result is preliminary. The supplied evidence does not establish mesh/time-step independence or experimental correlation. The supplied CAD files have not been independently audited here for watertightness, surface fairness or geometric deviation. The stability report identifies a general IS Code Part A maximum-GZ-angle criterion that is not met by the current Excel curve and discusses the OSV-specific alternative screening separately. This repository does not claim statutory, class or flag approval.

## Software

AutoCAD · Rhino · Microsoft Excel · MaxSurf Stability · ANSYS Fluent

## Main document

Start with [`report/OSV_Project_Report.pdf`](report/OSV_Project_Report.pdf).
