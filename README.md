# Frozen-Orbit Design, Estimation Fidelity and Station-Keeping Around Asteroid (162173) Ryugu

*A polyhedral-truth study. An independent solo research project, December 2026.*

Author: Ajith Virat Sridhara Narasimhan (independent research, no institutional affiliation)

How far can a simple J2+J4 frozen-orbit model be trusted against the real gravity field of a small, irregular asteroid? What does the mismatch do to orbit estimation and manoeuvre detection, and what does it cost to keep a spacecraft on its reference orbit?

This repository holds the notebook, the saved stage outputs and the figures behind the thesis. All results are simulation results.

**Thesis:** see the [`thesis/`](thesis/) folder.

## Method in brief

- **Truth gravity:** a constant-density polyhedral model built from the Hayabusa2 SfM shape model of Ryugu (49,152 faces).
- **Design model:** J2+J4 only, with frozen inclinations from second-order Brouwer theory.
- **Flights:** 30-day orbits flown in the full polyhedral field and compared with the J2+J4 prediction.
- **Estimation:** an unscented Kalman filter that knows only J2+J4.
- **Operations:** manoeuvre detection, minimum-fuel recovery and a one-year station-keeping budget.

## Key results

| Question | Result (simulation) |
|---|---|
| Where does J2+J4 stop being reliable? | It keeps position within 50 m over 30 days in at least half of the starting phases only from 1,500 m altitude (prograde) and 2,000 m (retrograde) upward. Tesseral terms, led by C22, are the main cause. |
| Can a filter that knows only J2+J4 cope? | On the 600 m reference orbit the filter stays statistically consistent, with position errors of about 5 m. |
| How small a burn can it detect? | Burns along the line of sight are detected from about 1-2 mm/s. Burns perpendicular to the line of sight are not detected below 10 mm/s. |
| What does a late detection cost? | Minimum-fuel recovery costs 1.05-1.62 times the unplanned burn. A 2-hour detection delay makes recovering a 5 mm/s burn about 5 times costlier. |
| What does station-keeping cost? | A scheduled 30-day reset strategy needs about 0.084 m/s per year, assuming a fixed solar distance of 1.18 AU for solar radiation pressure. |
| Does the choice of shape model matter? | The disagreement between two published Ryugu shape models moves the frozen inclination by at most 0.15 degrees. |

The thesis states its gap and contributions only within the literature it reviewed.

## Limitations

- Simulation only. No flight data were used.
- Constant-density shape model.
- No eclipses.
- Solar radiation pressure uses a fixed 1.18 AU assumption.

The thesis gives the full list of assumptions and limitations, each with its reference.

## Repository contents

```
.
├── README.md
├── LICENSE
├── notebook/
│   └── ryugu_project_gpu.ipynb      all computations, Phases 1-7B
├── outputs/
│   └── ryugu_phase*.npz             saved stage outputs used for the thesis (11 files, under 1 MB in total)
├── Thesis_figures_used/
│   └── Figure_01 ... Figure_15      the 15 thesis figures, numbered as in the thesis
└── thesis/                          the thesis report
```

The shape model files are not stored here (see below).

## How to reproduce the results

1. Download `SHAPE_SFM_49k_v20180804.obj` from the JAXA DARTS archive: <https://data.darts.isas.jaxa.jp/pub/hayabusa2/paper/Watanabe_2019/>
2. Open `notebook/ryugu_project_gpu.ipynb` in Google Colab. A GPU is optional (a T4 was used); without one the notebook falls back to CPU.
3. Run the cells in order, starting at Phase 1, which asks you to upload the `.obj` file. On a clean run, skip the two recovery cells at the top (save to Drive, and RESTORE). They are for resuming after a Colab disconnect.
4. The notebook downloads the 3M-face shape model and the SfM-SPC difference file from DARTS by itself. Each phase writes `ryugu_phaseN_outputs.npz` and offers it for download.
5. Colab wipes its storage when a session ends, so run the save-to-Drive cell after each study.
6. Compare your files with the reference results in `outputs/`:

```python
import numpy as np
print(np.load("outputs/ryugu_phase6_outputs.npz").files)
```

**Versions.** The notebook installs its packages at run time without pinned versions. The recorded versions of the two main ones are heyoka 7.13.2 and pygmo 2.20.0. Other versions may give slightly different numbers, so the files in `outputs/` are the reference.

**Figures.** The figures were plotted from the saved outputs with separate plotting code that is not included in this repository. The numbers behind them come from the notebook and the files in `outputs/`.

## Data and credit

The shape model is the Hayabusa2 SfM model of Ryugu from the JAXA DARTS archive. It is not redistributed here. Please download it from the source above and follow the terms given there.

> S. Watanabe et al., "Hayabusa2 arrives at the carbonaceous asteroid 162173 Ryugu - A spinning top-shaped rubble pile," *Science*, vol. 364, no. 6437, pp. 268-272, 2019, doi: 10.1126/science.aav8032.

## Citation

Ajith Virat Sridhara Narasimhan (2026). *Frozen-Orbit Design, Estimation Fidelity and Station-Keeping Around Asteroid (162173) Ryugu: A Polyhedral-Truth Study.* Independent thesis report. GitHub repository: <https://github.com/ajth-virat/Ryugu_Frozen_orbit>

## License

- Code and notebook: MIT.
- Thesis text and figures: CC BY 4.0.
- Shape model data: not part of this repository; see the DARTS terms.
