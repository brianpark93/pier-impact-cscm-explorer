# RC Pier Impact — CSCM Explorer

Interactive companion to the paper on calibrating the CSCM concrete model
(LS-DYNA `*MAT_CSCM_CONCRETE`) for an RC pier under lateral impact, against
Tests 1 and 2 of Chen et al. (2022).

**https://brianpark93.github.io/pier-impact-cscm-explorer/**

The paper keeps its figures readable by leaving the dense datasets out. They
live here instead, where they can be stepped through. The site contains no
result that is not in the paper.

## What is in it

| View | What it shows |
|---|---|
| **Sensitivity** (`#ofat`) | One parameter moved at a time about the generated CSCM default (×0.25 … ×4), on Test 1, on M20 (*h* = 20 mm). 21 completed solves. Four values are inadmissible because CSCM requires α > λ and the solver rejects them at initialization. Three more are flagged `unsound` (energy ratio below 0.40) and one `penetrated` (impactor travel beyond 200 mm); they completed but are numerical failures, and one of them (θ ×0.5) has the lowest misfit of the study. |
| **Mesh refinement** (`#mesh`) | Nine levels at the generated default, Test 1 without gravity, *h* = 174 → 13 mm, each on its own mesh. M40 (*h* = 40 mm) and M20 (*h* = 20 mm) are the two levels carried through the paper. Two levels are flagged `unsound`. |
| **Calibrated models** (`#calib`) | The M40 and M20 calibrated sets, each on its own mesh, and the generated default solved on M20, for both tests. |

Every view gives the contact force, the P1 and P4 lateral displacements and a
3D per-face damage view of the pier. P1 sits near the pier top (4800 mm) and
P4 at the impact height (1500 mm) on a 4840 mm pier.

Curves are processed as in the paper. Displacements are low-passed at 20 Hz by
a padded zero-phase Butterworth filter and measured from rest (zero). The force
is unfiltered. Every curve, simulated or measured, is shifted only in time, to
the first crossing of 3% of its own peak.

The **Sensitivity** view also shows the material response: the CSCM failure
envelope in the J1–sqrt(J2) plane, computed in the browser from the CSCM
formula, and the uniaxial stress–strain and damage curves of one 19.8 mm
element (the M20 element size) under quasi-static straining, from 42
single-element LS-DYNA solves.

## Headline numbers

Misfit (lower is better): means and standard deviations over five repeats per
test.

| Parameter set | Joint misfit *J* | C<sub>Test1</sub> | C<sub>Test2</sub> |
|---|---|---|---|
| M40 calibrated | 105.3 ± 4.8 | 63.5 ± 3.0 | 41.7 ± 3.8 |
| M20 calibrated | 98.2 ± 2.7 | 54.0 ± 1.6 | 44.1 ± 2.2 |
| Generated default (M40) | 378.4 ± 20.2 | 271.0 ± 13.1 | 107.3 ± 15.4 |
| Generated default (M20) | 291.1 ± 17.1 | 211.3 ± 16.3 | 79.8 ± 5.0 |

| Parameter | default | M40 | M20 |
|---|---|---|---|
| θ | 0.2851 | 0.5152 | 0.1909 |
| α | 13.96 | 19.108 | 14.815 |
| *E* (GPa) | 25.23 | 21.59 | 18.36 |
| GFC (N/mm) | 4.515 | 4.592 | 8.525 |
| GFT (N/mm) | 0.04515 | 0.07442 | 0.12694 |

LS-DYNA's shared-memory reduction order is not deterministic here, so
byte-identical decks return different results. The curves served for each
case are a repeat within one standard deviation of the mean of five, not the
best of them.

## Data

Static site, no backend. Everything under `data/` is pre-computed from LS-DYNA
solves by `export_site_data_v2.py` in the solver repository:

- `meta.json` — cases, their parameters and checks
- `curves.json` — downsampled force and displacement histories
- `mesh_*.bin` — surface geometry, `uint32` header then `float32` vertices and
  `uint32` quad indices, surface-only and re-indexed
- `damage_*.bin` — one `uint8` per surface face per case, concatenated
- `exp_ref.json` — the digitized measurements
- `element/` — single-element stress–strain and damage curves

## Local preview

A static site cannot `fetch()` local files without a server:

```
python -m http.server 8000
```

then open `http://localhost:8000/`.
