---
title: Jet Hadronic Energy Reconstruction with Cells and Tracks
description: Infer the jet energy without reconstructing individual particle constituents
img: assets/img/JetRecCellsTracks/frontimg_jetrec.png
category: Jet Reconstruction
importance: 1
math: true
---

## Overview

We propose to investigate a novel approach to hadronic jet energy reconstruction using calorimeter cells and charged-particle tracks in simulated $t\bar{t}$ events. The approach exploits a shared representation of low-level detector information, preserving the spatial topology of calorimeter energy deposits and the relationships between tracks, calorimeter cells, and reconstructed jets.
In contrast to particle flow, which aims to reconstruct individual particles by combining tracking and calorimeter information, this approach follows a global reconstruction strategy in which the jet energy is inferred directly from the combined detector measurements, without explicitly reconstructing individual particle constituents.
The goal is to investigate whether machine learning can exploit correlations between tracking measurements and the spatial, longitudinal, and potentially temporal structure of hadronic showers to mitigate the dominant sources of fluctuations in hadronic energy measurements, including fluctuations in the electromagnetic shower fraction, invisible energy, shower leakage, and the overlap of charged and neutral hadronic showers.
This project will explore the potential of low-level, multimodal detector representations to improve jet energy resolution and establish an alternative paradigm for hadronic energy reconstruction.

## Motivation

The central scientific question is:

**Can we achieve better hadronic energy resolution by learning the joint detector response to an ensemble of particles rather than attempting to reconstruct each particle independently?**

We consider three conceptually different approaches:
- Calorimeter-based reconstruction: calorimeter cells are combined into clusters, calibrated, and used to reconstruct jets.
- Particle flow: tracking and calorimeter measurements are combined to reconstruct individual particle candidates, which are subsequently used to reconstruct jets.
- Global hadronic energy reconstruction: calorimeter cells and tracks are combined into a shared detector representation from which the jet energy is directly inferred.

The important conceptual difference is that the proposed method does not impose individual particle reconstruction as an intermediate constraint on the energy inference problem.

While particle flow already exploits correlations between tracking and calorimeter measurements, the question is whether explicitly resolving individual particles is the optimal intermediate representation when the final observable of interest is the total jet energy.


<div class="row" style="justify-content: center;">
<img src="{{ '/assets/img/JetRecCellsTracks/JetRec_CellsTracks.png' | relative_url }}" alt="JetRec CellsTracks" >
</div>
<div class="caption">
Different approaches for jet reconstruction
</div>

## Dataset

The project will use simulated $t\bar{t}$ events containing low-level calorimeter and tracking information, together with reconstructed and truth-level jets for defining the reconstruction targets and evaluating performance.

## Performance Benchmarks

The primary observable will be the jet energy response, defined as the ratio of reconstructed to truth jet energy:

$$
\mathcal{R} = \frac{E^{\text{reco}}}{E^{\text{truth}}}
$$

The performance of the proposed reconstruction algorithms will be characterized in terms of:
- Mean jet energy response and calibration closure.
- Jet energy resolution.
- Non-Gaussian response tails.

The performance will be evaluated as a function of:
- Jet energy, transverse momentum, and pseudorapidity.
- Charged-particle energy fraction.
- Electromagnetic energy fraction.
- Neutral hadronic energy fraction.
- Jet flavour.
- Particle multiplicity and shower overlap.
- Pileup.
- Angular separation from neighbouring jets.

The objective is not only to establish whether the proposed approach improves jet energy resolution, but also to identify the physical mechanisms responsible for any observed improvements and the regions of phase space in which the approach provides the greatest benefit.

## Reference

- HCW2026 contribution [Indico](https://indico.cern.ch/event/1665288/contributions/7214848/)

## Getting started

The starter code for this project is in the repository **[hfsf2026/jetrec](https://github.com/hfsf2026/jetrec)**. It runs on SLAC S3DF in a shared software environment:

```bash
source /sdf/data/atlas/g/HFSWorkshop/setup.sh            # shared conda env: ROOT, uproot, awkward, mplhep, FastJet, PyTorch, ...
bash /sdf/data/atlas/g/HFSWorkshop/install_kernel.sh     # once: Jupyter kernel "HFSF2026 (shared env)"
git clone https://github.com/hfsf2026/jetrec.git && cd jetrec
nbstripout --install                                     # once per clone: strips notebook outputs from commits
```

On [S3DF OnDemand](https://s3df.slac.stanford.edu/ondemand), start a Jupyter session with the Jupyter instance *Custom Conda Environment...* and the command `source /sdf/data/atlas/g/HFSWorkshop/setup.sh`; for a GPU, choose a SLURM partition with GPUs such as `ampere`.

| Notebook | Content |
|---|---|
| [01_jets_cells_tracks](https://github.com/hfsf2026/jetrec/blob/main/notebooks/01_jets_cells_tracks.ipynb) | Response and resolution of PFlow and EMTopo jets with respect to truth jets; calorimeter cells and PV-compatible tracks inside jets; an event display. |
| [02_baseline_energy_regression](https://github.com/hfsf2026/jetrec/blob/main/notebooks/02_baseline_energy_regression.ipynb) | Regression of the jet energy from cell and track summaries (BDT and MLP, optional DeepSets over cells and tracks), compared with PFlow and EMTopo jets. |

**Data:** the ttbar SuperNtuple subset (μ = 200) with calorimeter cells, tracks, vertices and truth jets, in `/sdf/data/atlas/g/HFSWorkshop/data/superntuple/ttbar/`. Formats, units and known pitfalls are described in [hfsf2026/datasets](https://github.com/hfsf2026/datasets).

**Reference outputs:** executed copies of the notebooks, with all outputs, are on S3DF in `/sdf/data/atlas/g/HFSWorkshop/examples/jetrec/` (open the `.ipynb` files in Jupyter or the `.html` files in a browser), and the figures are in `/sdf/data/atlas/g/HFSWorkshop/plots/jetrec/` (ATLAS internal: please keep them on S3DF).

**First steps:**

- Run both notebooks and compare with the executed examples.
- Replace the summary features by the full sets of cells and tracks (switch on the DeepSets section, then try attention).
- Find where the gain comes from: response versus charged and electromagnetic fractions, η and pileup.
- Go beyond ΔR = 0.4 cones, towards an event-level formulation.
