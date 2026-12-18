# Education

Practical, step-by-step tutorials for students starting out in medical and life science research. No prior programming experience is assumed.

## Start here

- [Install Anaconda and learn basic Unix commands](basics/01_install_anaconda_and_unix.md)

## Wet lab

### Isothermal titration calorimetry (MicroCal iTC200)

1. [Water-into-water test titration](wet-lab/itc/01_water_into_water.md): run this before any real sample
2. [Manual syringe wash](wet-lab/itc/02_manual_syringe_wash.md): workaround if the automatic wash fails
3. [Syringe detergent cleaning](wet-lab/itc/03_syringe_detergent_cleaning.md): remove the syringe and clean it with brush, detergent and wire (flakes, residue)

## Python

1. [First steps in Python](python/01_first_steps.md)
2. [Basic commands you should know](python/02_basic_commands.md)
3. [Volcano plots](python/03_volcano_plot.md)
4. [Heatmaps](python/04_heatmaps.md)

## NMR: processing and assignment (NMRPipe, CCPN)

Follow these in order. The processing scripts these lessons download live in [`nmr/scripts`](nmr/scripts) (merged from the former `nmrpipe-scripts` repo).

| Lesson | Topic |
|---|---|
| 1 | [First steps with NMRPipe](nmr/01_first_steps_with_NMRpipe.md) |
| 2 | [Phasing the HSQC (p0)](nmr/02_phasing_the_HSQC.md) |
| 3 | [Your first 3D spectrum](nmr/03_your_first_3D_spectrum.md) |
| 4 | [Viewing and phasing the 3D](nmr/04_viewing_and_phasing_the_3D.md) |
| 4b | [Phasing with p1](nmr/04b_phasing_with_p1.md) |
| 5 | [DSS referencing](nmr/05_dss_referencing.md) |
| 6 | [Referencing your HSQC](nmr/06_reference_your_HSQC.md) |
| 7 | [Displaying your HSQC in CCPN](nmr/07_display_your_HSQC_in_CCPN.md) |
| 8 | [Picking the HNCO](nmr/08_picking_the_HNCO.md) |
| 9 | [Carbonyl assignment from the HNCO](nmr/09_carbonyl_assignment_from_HNCO.md) |
| 10 | [Assigning Cα and Cβ](nmr/10_assigning_CaCb.md) |

## NMR: pulse programs

Bruker pulse programs (F1F2-selective experiments, R2 and R1ρ relaxation dispersion, B1 calibration) and the NMR setup spreadsheet are in [`nmr/pulse_programs`](nmr/pulse_programs).

## Structural biology and simulation

- [Electrostatic surfaces with APBS and PyMOL](structure/01_electrostatics_with_apbs.md)
- [Plotting GROMACS XVG files in Python](gromacs/01_plotting_xvg_files.md)
