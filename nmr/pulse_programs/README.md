# NMR pulse programs (Bruker format)

Pulse programs from the Shirakawa Laboratory download section (Kyoto University), merged here from the lab website (`moleng_01/nmr`). All programs are in Bruker format. "pseudo-3D" versions acquire a series of 2D spectra in one experiment.

Set up the experiments by loading the relevant pulse program and calculating pulse powers etc. with the spreadsheet [`NMR_setup.xlsx`](NMR_setup.xlsx).

## F1F2-selective NMR

Introduced in:

- Walinda E, Morimoto D, Shirakawa M, Sugase K. F1F2-selective NMR spectroscopy. *J Biomol NMR* 2017, 68(1), 41-52. https://link.springer.com/article/10.1007/s10858-017-0113-x
- Nishizawa M, Walinda E, Morimoto D, Sugase K. Pinpoint analysis of a protein in slow exchange using F1F2-selective ZZ-exchange spectroscopy: assignment and kinetic analysis. *J Biomol NMR* 2020. https://link.springer.com/article/10.1007/s10858-020-00309-x

| Experiment | File | Note |
|---|---|---|
| F1F2-selective HN(CA)NH | [`f1f2hncanh`](f1f2hncanh) | |
| F1F2-selective HN(CA)NH | [`f1f2hncanh3d`](f1f2hncanh3d) | pseudo-3D |
| F1F2-selective NOESY-[1H,15N]-HSQC | [`f1f2nNnoesygpsi`](f1f2nNnoesygpsi) | |
| F1F2-selective NOESY-[1H,15N]-HSQC | [`f1f2nNnoesygpsi3d`](f1f2nNnoesygpsi3d) | pseudo-3D |
| F1F2-selective NOESY-[1H,13C]-HSQC | [`f1f2nCnoesygp`](f1f2nCnoesygp) | |
| F1F2-selective NOESY-[1H,13C]-HSQC | [`f1f2nCnoesygp3d`](f1f2nCnoesygp3d) | pseudo-3D |
| F1F2-selective [15N]-R1rho relaxation dispersion | [`f1f2Nr1rho`](f1f2Nr1rho) | |
| F1F2-selective [15N]-R1rho relaxation dispersion | [`f1f2Nr1rho3d`](f1f2Nr1rho3d) | pseudo-3D |
| F1F2-selective [15N]-R1rho relaxation dispersion | [`f1f2Nonr1rho4d`](f1f2Nonr1rho4d) | pseudo-4D |
| F1F2-selective [15N]-ZZ exchange | [`f1f2Nzzhsqcgpsi`](f1f2Nzzhsqcgpsi) | |

## R2 relaxation dispersion

Reviewed in Furukawa A, Konuma T, Yanaka S, Sugase K. Quantitative analysis of protein-ligand interactions by NMR. *Prog Nucl Magn Reson Spectrosc* 96, 47-57 (2016).

| Experiment | File | Note |
|---|---|---|
| [15N] R2 relaxation dispersion | [`hsqcNr2rex`](hsqcNr2rex) | |
| [15N] R2 relaxation dispersion | [`hsqcNr2rex3d`](hsqcNr2rex3d) | pseudo-3D |

Demo data (raw data, processed spectra, GLOVE fits) is on [Google Drive](https://drive.google.com/file/d/0B_coafSLb9NGTVc0SVNzZ2VJMVk/view).

## Misc.: direct measurement of B1 amplitudes

| File | Note |
|---|---|
| [`hsqcCWcalib`](hsqcCWcalib) | |
| [`hsqcCWcalib3d`](hsqcCWcalib3d) | pseudo-3D |

Questions about setting up these experiments are welcome.
