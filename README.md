# Theoretical Analysis, System Design and Experimental Verification of a Magnetically Levitated Vertical Seismometer

**Kevin Yifan Jiang** — Tsinghua International School, Beijing, China
Advisor: Prof. Haixing Miao, Tsinghua University

## How to read this repository

1. `experiment_video.mp4` — 23 seconds, the assembled instrument holding the mass in
   closed-loop levitation.
2. `defense_slides.pdf` — 32 slides, the short version of the whole project.
3. `Jiang_Kevin_Yifan_thesis.pdf` — 80 pages, the full analysis and measurements.

## What this is

A vertical seismometer in which the proof mass is levitated by the axial repulsion of two
coaxial Sm2Co17 permanent magnets and held at its equilibrium point by a coil-driven
force-balance loop, instead of being suspended from a mechanical spring. The work covers
the magnetic force model, the magnet geometry, the capacitive displacement readout, the
power amplifier and PID loop, the assembled instrument, and its calibration against a
commercial geophone.

## Files

| File | Description |
|---|---|
| `Jiang_Kevin_Yifan_thesis.pdf` | Full manuscript, 80 pages, English (November 2026) |
| `experiment_video.mp4` | 23 s clip of the instrument in closed-loop levitation |
| `defense_slides.pdf` | 32 slides from the final-round defence (November 2026) |

## Hardware

- Coil actuator: 40 mm diameter x 40 mm, 1795 turns, 7.9 ohm DC, 58.5 mH.
- Sm2Co17 permanent magnets in axial repulsion; magnetic stiffness ~2.06 kN/m;
  2 mm working gap.
- Differential capacitive displacement bridge with synchronous demodulation.
- Analog PID controller (SRS SIM960), P = 6, I = 0.1 s^-1, D = 0.06 s.
- Data acquisition: Moku:Lab at 200 Hz; reference channel from a commercial T120 geophone.

## Key results

- Closed-loop levitation is stable within the available travel of about 0.5 mm, at an
  equilibrium coil voltage of -0.4 V.
- Calibrated against the T120 geophone over the 12-50 Hz band: sensitivity
  30.8 mm/s^2 per volt (median; 29.1 by residual minimisation, 29.5 band-averaged),
  correlation coefficient 0.912, uncertainty about 6%.
- Residual phase -6.5 degrees after removing a 3.75 ms transport delay.

## Versions

The manuscript submitted to the S.-T. Yau High School Science Award (October 2026,
Chinese) is posted by the organiser at
<https://www.yau-awards.com/uploads/file/20261028/20261028150047_17741.pdf>.

The PDF in this repository is the revised English manuscript, prepared after the final
round. Relative to the competition submission it adds an experimental chapter covering
closed-loop levitation, the assembled instrument and the calibration measurements, and
corrects several numerical details. A note documenting these changes was submitted to
the competition organisers.
