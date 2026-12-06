---
title: Enhancing HGTD–Track Time Association with Transformers
description: Improve the association of HGTD hits with reconstructed ITk tracks using transformers
img: assets/img/HGTD/frontimg_hgtd.jpg
category: Tracking & Timing
importance: 1
math: true
---

## Overview

We propose to investigate a transformer-based approach to improve the association of HGTD hits with reconstructed ITk tracks in the presence of hadronic showering within the detector material.

At the HL-LHC, the High-Granularity Timing Detector (HGTD) will provide precision timing information for forward tracks, enabling the separation of overlapping proton–proton interactions in space and time.

However, particles traversing the ITk and the material in front of the HGTD can initiate hadronic showers, producing secondary particles and complex patterns of HGTD hits. These interactions represent a major challenge for track-time reconstruction, leading to incorrect or failed track-time associations.

We propose to exploit the spatial and temporal correlations between HGTD hits and extrapolated ITk tracks using a transformer architecture, with two main objectives:
- Identify tracks affected by hadronic showering and assess the reliability of their reconstructed times.
- Recover track timing information in the presence of showering by learning to associate the relevant HGTD hits with the corresponding ITk tracks.


## Motivation

The central scientific question is:

**Can we exploit the space-time structure of hadronic showers to improve the efficiency and purity of HGTD track-time reconstruction?**

Conventional track-time association algorithms rely primarily on the spatial compatibility of HGTD hits with extrapolated ITk tracks and on the consistency of measurements across HGTD layers.

Hadronic interactions in the detector material produce complex spatial and temporal hit patterns that are difficult to interpret using conventional track extrapolation and quality selection criteria.

A transformer architecture provides a natural framework for learning these patterns by simultaneously processing multiple HGTD hits across detector layers, preserving their spatial and temporal relationships and their compatibility with reconstructed tracks.

Rather than treating showering exclusively as a source of contamination, we propose to investigate whether the structure of the shower itself contains information that can be exploited to recover the time of the incident particle.

Improving track-time reconstruction efficiency and reducing the misassociation rate are essential to achieving the ultimate performance of HGTD, particularly for vertex time reconstruction, forward pileup jet rejection, and missing transverse momentum reconstruction.

<div class="row" style="justify-content: center;">
<img src="{{ '/assets/img/HGTD/hgtd.png' | relative_url }}" alt="HGTD" >
</div>


<div class="row" style="justify-content: center;">
<img src="{{ '/assets/img/HGTD/hgtd_eventdisplay.png' | relative_url }}" alt="HGTD Event Display" >
</div>

## Dataset

The initial studies will use simulated single-pion events with and without hadronic interactions in the detector material, followed by studies using simulated HL-LHC collision events with pileup.

The proposed inputs include:
- Reconstructed ITk track parameters and hits
- Extrapolated track positions and uncertainties at each HGTD layer.
- Spatial coordinates and time measurements of HGTD hits in the vicinity of each track.
- HGTD layer information.

Truth-level information will be used to identify hadronic interactions, determine the origin of HGTD hits, and evaluate the quality of reconstructed track times.

## Performance

The performance of the proposed algorithms will be characterized in terms of:
- Efficiency and purity of showering-track identification.
- Efficiency of correct track-time reconstruction.
- Track-time misassociation rate.
- Track-time resolution and non-Gaussian tails.
- Fraction of showered tracks for which reliable timing information can be recovered.

The performance will be evaluated as a function of:
- Track transverse momentum and pseudorapidity.
- Location of the hadronic interaction within the detector.
- HGTD hit multiplicity and shower topology.
- Pileup and local detector occupancy.

The performance will be compared to that of the standard HGTD track-time association algorithm.

A longer-term objective is to investigate whether similar techniques can be applied to identify hadronic interactions within the ITk itself and improve track reconstruction and flavor tagging.

## Getting started

The starter code for this project is in the repository **[hfsf2026/hgtd](https://github.com/hfsf2026/hgtd)**. It runs on SLAC S3DF in a shared software environment:

```bash
source /sdf/data/atlas/g/HFSWorkshop/setup.sh            # shared conda env: ROOT, uproot, awkward, mplhep, FastJet, PyTorch, ...
bash /sdf/data/atlas/g/HFSWorkshop/install_kernel.sh     # once: Jupyter kernel "HFSF2026 (shared env)"
git clone https://github.com/hfsf2026/hgtd.git && cd hgtd
nbstripout --install                                     # once per clone: strips notebook outputs from commits
```

On [S3DF OnDemand](https://s3df.slac.stanford.edu/ondemand), start a Jupyter session with the Jupyter instance *Custom Conda Environment...* and the command `source /sdf/data/atlas/g/HFSWorkshop/setup.sh`; for a GPU, choose a SLURM partition with GPUs such as `ampere`.

| Notebook | Content |
|---|---|
| [01_track_times](https://github.com/hfsf2026/hgtd/blob/main/notebooks/01_track_times.ipynb) | HGTD acceptance and track-time residuals with respect to the truth hard-scatter vertex time, including the non-Gaussian tails. |
| [02_bad_time_classifier](https://github.com/hfsf2026/hgtd/blob/main/notebooks/02_bad_time_classifier.ipynb) | BDTs that flag tracks with an unreliable time from reconstruction-level features (track quality, number of HGTD hits, nearby tracks, compatibility with the PV0 time). |

**Data:** the ttbar SuperNtuple subset (μ = 200), in `/sdf/data/atlas/g/HFSWorkshop/data/superntuple/ttbar/`. It contains the reconstructed track times but no HGTD hits; single-pion samples with HGTD hits are not available yet. Formats, units and known pitfalls are described in [hfsf2026/datasets](https://github.com/hfsf2026/datasets).

**Reference outputs:** executed copies of the notebooks, with all outputs, are on S3DF in `/sdf/data/atlas/g/HFSWorkshop/examples/hgtd/` (open the `.ipynb` files in Jupyter or the `.html` files in a browser), and the figures are in `/sdf/data/atlas/g/HFSWorkshop/plots/hgtd/` (ATLAS internal: please keep them on S3DF).

**First steps:**

- Characterize the time tails versus pT, η, the number of hits and the local track density.
- Build a vertex time from the track times, weighted by the score of the classifier trained without PV0 features, and compare it with the reconstructed PV0 time.
- Prepare a hit-level transformer for when samples with HGTD hits become available.
