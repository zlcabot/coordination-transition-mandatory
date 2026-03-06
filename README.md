# Coordination Transition: Mandatory

Analysis code and processed data for:

**Membrane Development and the Self-Sustaining to Mandatory Transition**
Zayin Cabot (2026). *Biosystems* / *Frontiers in Systems Biology*. [Bio01B]

## Overview

This repository contains simulation scripts, empirical analysis pipelines, and processed output data supporting the Bio01B manuscript. The paper formalizes the **membrane principle** (selective permeability, dynamic gating, energetic gradient) and demonstrates that the transition from self-sustaining to mandatory coordination is operationally detectable via a starvation protocol.

Four architectures are tested:
- **Family 2b** (predator-prey recycling): 32/32 clean mandatory collapse
- **Family 2a** (Brusselator + membrane integrity): 74% graded reduction
- **Aufinger ODE** (cell-free genetic clock re-simulation): universal collapse across 15 refresh ratios
- **Guan TIFF** (Xenopus extract droplets): 52% empirical coordination decline

## Structure

```
shared/                  Coordination event ecology pipeline (sim_shared_utils.py)
simulations/
  family_1/              Stage I→II gating sweep (2,000 parameter combinations)
  family_2a/             Brusselator + membrane integrity — graded mandatory collapse
  family_2b/             Predator-prey recycling — clean mandatory collapse + partial starvation control
empirical/
  aufinger_2022/         Cell-free genetic clock: ring coordination + ODE starvation
  floroni_2025/          Thermophoretic protocell: ON/OFF maintenance comparison
  guan_2018/             Xenopus extract droplets: TIFF coordination + population data
  geher_herczegh_2023/   BZ hydrogel beads: Stage I→II detectability
  sharma_cronin_2024/    BZ cell arrays: Stage I→II detectability + robustness tests
figures/                 Figure generation scripts
```

Each subdirectory contains analysis scripts (`.py`) and an `outputs/` folder with processed CSVs and pipeline manifests.

## Requirements

```
pip install -r requirements.txt
```

Python 3.9+ with numpy, pandas, scipy, matplotlib.

## Raw data

Raw experimental data are from published sources:
- Aufinger et al. (2022) — [doi:10.1038/s41467-022-30478-2](https://doi.org/10.1038/s41467-022-30478-2)
- Floroni et al. (2025) — [doi:10.1038/s41567-025-02935-4](https://doi.org/10.1038/s41567-025-02935-4)
- Guan et al. (2018) — [doi:10.7554/eLife.33549](https://doi.org/10.7554/eLife.33549) / [Dryad](https://doi.org/10.5061/dryad.2929bs2)
- Geher-Herczegh (2023) — [doi:10.17864/1947.000467](https://doi.org/10.17864/1947.000467)
- Sharma et al. (2024) — [doi:10.1038/s41467-024-45896-7](https://doi.org/10.1038/s41467-024-45896-7)

## Related work

- **Bio01A**: Temporal coordination capacity as proto-life threshold — [doi:10.5281/ZENODO.17769923](https://doi.org/10.5281/ZENODO.17769923)
- **Bio01C**: From mandatory to conscious (in preparation)

## License

MIT
