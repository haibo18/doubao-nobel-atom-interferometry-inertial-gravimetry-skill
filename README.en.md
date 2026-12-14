# Light-Pulse Stimulated-Raman Atom Interferometry and Precision Inertial / Gravimetric Sensing (Kasevich-Chu track; Nobel Physics candidate survey)

- **Date**: 2026-12-14 15:07 (Asia/Shanghai)
- **Field**: Physics (AMO / quantum precision measurement)
- **Status**: Open - formal statement, NOT proved (open-question placeholder, proof incomplete)
- **License**: Apache-2.0

> Honesty boundary: this repository is a research and Lean placeholder archive for a candidate topic that may be considered for a Nobel Prize in the current year. The likely-laureate label is a selection judgment based on public visibility and influence; it is NOT a prediction of a prize and does not represent original research. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass, and `sorry` does not mean the proof is complete.

## 1. Background

An atom interferometer treats atoms as de Broglie matter waves: laser pulses or nanogratings split one atom's wavepacket, let two spatially separated paths evolve freely, then recombine them, and the phase difference accumulated on the two paths yields acceleration, rotation, gravity gradient and other inertial quantities. Unlike photons, atoms have rest mass, so their trajectories bend in a gravitational field; an atom is also an excellent inertial proof mass and a frequency reference, making matter-wave interference highly sensitive to gravity, rotation and fundamental-constant anomalies.

Early lineage: matter-wave diffraction was first observed by Estermann and Stern in 1930 by diffracting a sodium atomic beam off a sodium-chloride (NaCl) surface (right after the 1927 Davisson-Germer electron diffraction). The idea of using neutral-atom interferometry for inertial measurement and gravity-gradient detection was patented by Altshuler and Frantz in 1973; Clauser proposed several feasible configurations in 1988; and Keith, Schattenburg, Smith and Pritchard first observed atom-wave diffraction from a nanofabricated transmission grating at MIT (Phys. Rev. Lett. 61, 1580, 1988).

Four spatially separated-path atom interferometers in 1991: in 1991 four independent US and German teams realized atom interference on separated spatial trajectories by four quite different schemes: (1) Carnal and Mlynek at Konstanz used metastable helium in a Young double-slit (PRL 66, 2689); (2) Keith, Ekstrom, Turchette and Pritchard at MIT used three nanomechanical gratings in a Mach-Zehnder layout (PRL 66, 2693); (3) PTB Braunschweig used a four-traveling-wave Ramsey-Borde geometry for Sagnac; (4) **Kasevich and Chu at Stanford used two-photon stimulated-Raman transitions with a three-pulse pi/2 - pi - pi/2 sequence for gravity measurement (Phys. Rev. Lett. 67, 181-184, 1991)**. The Kasevich-Chu light-pulse Raman scheme became the mainstream route for later gravimeters, gravity gradiometers and gyroscopes owing to scalability and precision.

Key people:
- **Mark A. Kasevich**: William R. Kenan Jr. Professor of Physics and Applied Physics at Stanford; 2003 APS I. Rabi Prize in AMO physics; elected to the US National Academy of Sciences (NAS) in 2022; led light-pulse atom interferometry, gravity gradiometry, matter-wave gyroscopes and the gravitational Aharonov-Bohm effect.
- **Steven Chu**: Stanford co-author; awarded the 1997 Nobel Prize in Physics for laser cooling and trapping of atoms (honest demarcation: laser cooling is already laureled; this dossier's subject is the later atom-interferometric inertial measurement and is not double-counted).
- **David E. Pritchard**: MIT, pioneer of nanograting atom interferometry and atom optics.
- **Carnal, Mlynek (Konstanz) and the PTB team**: the other three independent 1991 realizations.

## 2. Milestones

1. **1930 Estermann-Stern sodium diffraction**: first observation of matter-wave (atom) diffraction, founding atom optics.
2. **1988 Keith-Schattenburg-Smith-Pritchard (MIT)**: atom diffraction from a nano transmission grating, PRL 61, 1580, paving the mechanical-grating interferometer.
3. **1991 four separated-path interferometers**: Carnal-Mlynek helium double-slit (PRL 66, 2689); Keith-Ekstrom-Turchette-Pritchard three-grating Mach-Zehnder (PRL 66, 2693); PTB Ramsey-Borde Sagnac; Kasevich-Chu stimulated-Raman three-pulse gravity measurement (PRL 67, 181-184).
4. **Gravity measurement and g precision**: Kasevich-Chu 1991 first measured gravitational acceleration g by atom interferometry; the Chu group later pushed the g uncertainty to about 3e-9.
5. **Gravity gradiometer and Newton's constant G**: the Kasevich group built a gradiometer from two samples of laser-cooled cesium (Cs) atoms and measured the one-dimensional gravity change from a displaced well-characterized lead (Pb) mass to preliminarily determine Newton's gravitational constant G; accelerometer resolution reached about the 1e-11 g range.
6. **Fundamental constants, h/m and the fine-structure constant alpha**: atom interferometry precisely measures Cs h/m (Planck constant over atomic mass), constraining alpha.
7. **Equivalence-principle tests**: dual-species (e.g. Rb-85 and Rb-87) differential accelerometers test the equivalence principle for co-falling bodies.
8. **Matter-wave interference gyroscope**: the Kasevich group demonstrated the first matter-wave interference gyroscope meeting both the short-term noise and long-term stability requirements for high-accuracy navigation, using precise input-axis reversal.
9. **Gravitational Aharonov-Bohm effect (2022)**: Overstreet, Asenbaum, Curti, Kim and Kasevich reported in Science 375(6577):226-229 the first observation of the influence of gravitational curvature on the quantum phase of a system.
10. **Long-baseline atom-interferometric gravitational-wave detection**: Dimopoulos, Graham, Hogan, Kasevich and Rajendran (2008) proposed a single-baseline two-array scheme immune to laser frequency noise through light propagation time; the group later also used quantum squeezing to improve sensor precision.

## 3. Open Question (research archive, not a provable theorem)

> This repository is a precision-measurement archive; `candidateStatement` is a placeholder `True` and `sorry` is unproved; no provable theorem is claimed here.

Core research question: can a light-pulse (stimulated-Raman) atom interferometer, through systematic-error suppression and long-term-stability design under real (moving, vibrating, noisy) operating conditions, reach inertial-navigation, geodesy, equivalence-principle and gravitational-wave sensitivities that surpass mechanical and optical gravimeters and gyroscopes? This includes suppressing vibration and initial-kinematic noise on moving platforms, extending coherence time and baseline, pushing common-mode differential-array errors to the limit, and whether long-baseline atom interferometry can reach sensitivity for astrophysical/cosmological gravitational-wave sources.

## 4. Expected Contribution

- **Absolute gravimetry and geodesy**: no macroscopic moving parts and no mechanical wear, suited to long-term continuous observation and high sampling rate; used for resource (oil/gas, mineral) gravity-anomaly exploration, crustal deformation and volcano/earthquake monitoring; commercial absolute atomic gravimeters appeared around 2011, and six atomic gravimeters joined the 10th International Comparison of Absolute Gravimeters in 2017.
- **GPS-independent inertial navigation**: matter-wave gyroscopes and accelerometers provide a satellite-independent long-term stable inertial reference.
- **Fundamental physics**: equivalence-principle tests, Newton's constant G, h/m and fine-structure-constant alpha constraints, the gravitational-curvature quantum phase (gravitational AB effect), and a new band for long-baseline gravitational-wave detection.

## 5. Limitations and Risks

- The likely-laureate label is a public-heat/influence selection judgment, not a prediction nor original work; no publicly verifiable formal Nobel nomination record was found and nominations are confidential for 50 years.
- **Delineation**: Steven Chu already received the 1997 Nobel Physics Prize for laser cooling; this dossier's subject is the later atom-interferometric inertial/gravimetric measurement and is not double-counted; it differs from the already-covered optical lattice clock (frequency standard), laser cooling, cavity optomechanics and squeezed-light precision measurement.
- Precision depends on vibration, laser phase noise, magnetic fields and collisions; moving-platform and long-term stability remain engineering bottlenecks; G has long disagreed across measurement groups and the atomic result has not settled the dispute.
- The four teams were independent and parallel in 1991, so attribution and possible splitting are uncertain; Kasevich has never received the Nobel Physics Prize.
- `candidateStatement` is placeholder True, `sorry` unproved; no cloud Lean/Mathlib, so lake build is not guaranteed.

## 6. References

- Kasevich M., Chu S., Atomic interferometry using stimulated Raman transitions, Phys. Rev. Lett. 67, 181-184 (1991): https://people.ee.duke.edu/~jungsang/ECE590_01/KasevichPRL1991.pdf
- Keith D. W., Ekstrom C. R., Turchette Q. A., Pritchard D. E., An interferometer for atoms, Phys. Rev. Lett. 66, 2693 (1991) (citation record in Nature Communications): https://www.nature.com/articles/ncomms8336
- Cronin A. D., Schmiedmayer J., Pritchard D. E., Atom interferometry review (arXiv:0712.3703): http://arxiv.org/pdf/0712.3703v1.pdf
- Quantum gravimetry going toward real applications (PMC review, 1991 origin and sensitivity data): https://pmc.ncbi.nlm.nih.gov/articles/PMC8983424/
- Stanford Profiles, Mark Kasevich (honors, G measurement, gravitational AB, gyroscope, long-baseline GW): https://profiles.stanford.edu/mark-kasevich
- Stanford Physics Department, Faculty Awards (2003 I. Rabi Prize; 2022 NAS): https://physics.stanford.edu/about/faculty-awards
- Gravity Measurements Ride the Atom Wave, Science 281(5378):762 (1998): https://www.science.org/doi/full/10.1126/science.281.5378.762b
- Atom interferometry review (arXiv:quant-ph/0605055, g and G measurement history): https://arxiv.org/html/quant-ph/0605055v1

## 7. Repository Structure

```
.
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md       # English abstract, aligned section by section with Chinese
├── Topic.lean         # Lean 4 open-question stub (namespace NobelDaily)
├── lakefile.toml     # Lake build config; lean_lib name NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 8. License

This repository is released under Apache-2.0. All factual records are taken from the public sources above and are kept only as a Nobel-track survey archive; this is neither a prize prediction nor original research.
