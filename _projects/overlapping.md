---
title: Calibration of Overlapping Jets at the HL-LHC
description: Disentangle and correct overlapping in-time and out-of-time pileup jets
img: assets/img/overlapping/frontimg_overlapping.png
category: Jet Calibration
importance: 1
math: true
---

## Overview 

We propose to investigate new approaches to jet energy calibration in the presence of overlapping in-time and out-of-time pileup jets at the HL-LHC.

At high pileup, the probability of a hard-scatter jet overlapping with a genuine QCD jet originating from another proton–proton interaction increases significantly. In addition, the calorimeter response to particles produced in neighbouring bunch crossings introduces further sources of localized energy contamination.

Unlike conventional diffuse pileup contributions, overlapping pileup jets produce spatially correlated energy deposits that can significantly distort the reconstructed jet energy, direction, and substructure.

We propose to investigate machine learning approaches that exploit the spatial, longitudinal, and temporal structure of calorimeter energy deposits, together with tracking and vertex information, to identify and correct the contributions from overlapping pileup jets.

## Motivation

The central scientific question is:
**Can we disentangle the detector signatures of overlapping jets originating from different proton–proton interactions and recover the energy of the hard-scatter jet?**

Conventional pileup corrections are primarily designed to mitigate the effects of diffuse pileup activity. However, overlapping QCD pileup jets introduce localized energy fluctuations that cannot be adequately described by an average pileup energy density.

The detector signatures of overlapping jets may contain information that allows their individual contributions to be disentangled:
- Spatial structure and multiple energy cores within the jet.
- Track–vertex associations.
- Longitudinal development of calorimeter showers.
- Calorimeter timing and pulse-shape information.
- Correlations with other jets and reconstructed vertices in the event.

In-time and out-of-time pileup jets present different experimental challenges. While tracking and vertex information can help identify in-time pileup contributions, calorimeter timing and signal information may provide particularly powerful discrimination against out-of-time contributions.

This project will investigate whether these complementary sources of information can be exploited to develop a new class of pileup corrections specifically targeting overlapping jets.

<div class="row" style="justify-content: center;">
<img src="{{ '/assets/img/overlapping/overlapping.png' | relative_url }}" alt="Overlapping method" >
</div>


<div class="row">
<img src="{{ '/assets/img/overlapping/overlapping_hs_new.png' | relative_url }}" alt="Large-R track multiplicity">
<img src="{{ '/assets/img/overlapping/overlapping_HS.png' | relative_url }}" alt="Track-based large-R jet mass">
</div>
<div class="caption">Ratio of the reconstructed jet momentum to the hard scatter jet for conventional method (left) and  with the proposed method (right).</div>

## Dataset 

The project will use simulated collision events with high pileup, including hard-scatter jets overlapping with in-time and out-of-time QCD pileup jets.

The proposed detector-level inputs include calorimeter cell energies and times, charged-particle tracks, reconstructed vertices, and reconstructed jets.

Truth-level information will be used to identify overlapping jets, characterize the contributions from different proton–proton interactions, and determine the target hard-scatter jet energy.

## Performance

The performance of the proposed algorithms will be characterized in terms of:
- Jet energy response and calibration closure.
- Jet energy and transverse momentum resolution.
- Non-Gaussian response tails.
- Jet angular resolution.
- Recovery of jet mass and substructure observables.

The performance will be evaluated as a function of:
- Angular separation between the hard-scatter and pileup jets.
- Relative transverse momentum of the overlapping jets.
- Jet transverse momentum and pseudorapidity.
- Pileup conditions.
- Time separation between the overlapping interactions.
- In-time and out-of-time pileup contamination.

The performance will be compared to that of standard ATLAS jet calibration and pileup correction algorithms.

Particular emphasis will be placed on understanding the limits of our ability to disentangle overlapping hadronic activity and identifying the detector information that provides the greatest discrimination power.

## Getting started

The starter code for this project is in the repository **[hfsf2026/overlapping](https://github.com/hfsf2026/overlapping)**. It runs on SLAC S3DF in a shared software environment:

```bash
source /sdf/data/atlas/g/HFSWorkshop/setup.sh            # shared conda env: ROOT, uproot, awkward, mplhep, FastJet, PyTorch, ...
bash /sdf/data/atlas/g/HFSWorkshop/install_kernel.sh     # once: Jupyter kernel "HFSF2026 (shared env)"
git clone https://github.com/hfsf2026/overlapping.git && cd overlapping
nbstripout --install                                     # once per clone: strips notebook outputs from commits
```

On [S3DF OnDemand](https://s3df.slac.stanford.edu/ondemand), start a Jupyter session with the Jupyter instance *Custom Conda Environment...* and the command `source /sdf/data/atlas/g/HFSWorkshop/setup.sh`; for a GPU, choose a SLURM partition with GPUs such as `ampere`.

| Notebook | Content |
|---|---|
| [01_overlap_categories](https://github.com/hfsf2026/overlapping/blob/main/notebooks/01_overlap_categories.ipynb) | Classify hard-scatter jets by the nearest in-time and out-of-time pileup truth jets, and look at the response, cell timing and track–vertex signatures. |
| [02_baseline_correction](https://github.com/hfsf2026/overlapping/blob/main/notebooks/02_baseline_correction.ipynb) | A regression of the jet pT (BDT and an optional MLP) from jet-level, timing and vertex features on HL-LHC dijets, compared with the standard calibration per overlap category. |

**Data:** the ttbar SuperNtuple subset (μ = 200) and the mc21 μ = 200 dijet foundation H5 files, in `/sdf/data/atlas/g/HFSWorkshop/data/superntuple/ttbar/` and `/sdf/data/atlas/g/HFSWorkshop/data/foundation_h5/mc21mu200/`. Formats, units and known pitfalls are described in [hfsf2026/datasets](https://github.com/hfsf2026/datasets).

**Reference outputs:** executed copies of the notebooks, with all outputs, are on S3DF in `/sdf/data/atlas/g/HFSWorkshop/examples/overlapping/` (open the `.ipynb` files in Jupyter or the `.html` files in a browser), and the figures are in `/sdf/data/atlas/g/HFSWorkshop/plots/overlapping/` (ATLAS internal: please keep them on S3DF).

**First steps:**

- Study the response tails versus the overlap ΔR and transverse-momentum ratio.
- Add constituent-level inputs (clusters with time, tracks with vertex information) to the correction.
- Treat in-time and out-of-time overlaps separately and compare with the standard calibration.
