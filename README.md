# The Radial Acceleration Relation — From Earth's Surface to the Cosmic Frontier

**[Launch the Explorer](https://habitante.github.io/rar-explorer/sparc_rar_explorer.html)**

An interactive visualization of the Radial Acceleration Relation (RAR), spanning 12+ decades of gravitational acceleration — from the surface of the Earth to the weak-lensing frontier beyond individual galaxies.

---

## What this shows

The RAR is one of the tightest empirical regularities in galaxy dynamics. It plots the observed gravitational acceleration (from rotation curves) against the acceleration predicted by visible baryonic matter alone. In Newtonian gravity with no dark matter, all points would fall on the 1:1 line. They don't.

The departure from the 1:1 line — and the extraordinary tightness of the relation across 175 galaxies with vastly different masses, sizes, morphologies, and gas fractions — is the central observational puzzle of galactic dynamics.

## Features

- **3,391 kinematic data points** from 175 SPARC galaxies
- **Solar system reference** — planets on the 1:1 Newtonian line, for context
- **Weak gravitational lensing** extension to ultra-low accelerations (Mistele et al. 2024)
- **Galaxy cluster** data showing the known offset (Sanders 2003, Li et al. 2023)
- **MOND interpolation function** overlay (McGaugh et al. 2016)
- **Three view presets** — Full 12-decade range, SPARC detail, low-acceleration frontier
- **Six color modes** — stellar mass, surface brightness, gas fraction, morphological type, quality flag
- **Click any point** to select a galaxy and view its full rotation curve decomposition, with the baryonic components (disk, gas, bulge) separated

## Data sources

All galaxy data from the **SPARC** database (Spitzer Photometry and Accurate Rotation Curves):

> Lelli, F., McGaugh, S.S., & Schombert, J.M. (2016). *SPARC: Mass Models for 175 Disk Galaxies with Spitzer Photometry and Accurate Rotation Curves.* AJ, 152, 157. [arXiv:1606.09251](https://arxiv.org/abs/1606.09251)

The RAR was established in:

> McGaugh, S.S., Lelli, F., & Schombert, J.M. (2016). *Radial Acceleration Relation in Rotationally Supported Galaxies.* PRL, 117, 201101. [arXiv:1609.05917](https://arxiv.org/abs/1609.05917)

Weak-lensing extension:

> Mistele, T., McGaugh, S.S., Lelli, F., Schombert, J.M., & Li, P. (2024). *Radial acceleration relation of galaxies with joint kinematic and weak-lensing data.* [arXiv:2310.15248](https://arxiv.org/abs/2310.15248)

Mass model assumptions: Υ_disk = 0.5 M☉/L☉, Υ_bulge = 0.7 M☉/L☉ at 3.6μm, as recommended by the SPARC authors.

## Technical

Self-contained single HTML file. No dependencies, no build step, no server. All data embedded. Open in any modern browser.

## Author

Daniel Navarro — software developer, Valencia, Spain.

Built as part of a broader methodological inquiry into cosmological tensions. Not a physics paper; an engineer's tool for looking at the data clearly.

## License

MIT
