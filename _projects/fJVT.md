---
title: Transformer-Based Forward Jet Vertex Tagging
description: Using transformers to probe more correlations for better fJVT
img: assets/img/fJVT/fjvt_scheme.png
category: Pileup Mitigation
importance: 1
math: true
---

## Description

We propose to investigate a transformer-based approach to the identification and rejection of forward pileup jets in ATLAS, building upon the forward jet vertex tagging (fJVT) technique.

The fJVT algorithm exploits transverse momentum conservation within individual proton–proton interactions to indirectly identify the origin of forward jets beyond the acceptance of the tracking detector. This is achieved by exploiting correlations between forward jets and the recoil activity associated with reconstructed vertices in the central region of the detector.

We propose to generalize this approach using a transformer architecture that exploits a shared event-level representation of tracks, reconstructed vertices, and central and forward jets, preserving their spatial, kinematic, and topological relationships.

The goal is to investigate whether machine learning can exploit more complex correlations between detector measurements associated with individual proton–proton interactions to improve forward pileup jet rejection.

## Motivation 

The central scientific question is:

**Can we improve forward pileup jet rejection by learning correlations between forward jets and the activity associated with individual proton–proton interactions across the entire event?** 

Unlike conventional jet tagging algorithms, which primarily exploit information associated with the jet itself, fJVT relies on correlations between the jet and detector measurements in other regions of the event.

The original fJVT algorithm constructs an estimator of the transverse momentum imbalance associated with each pileup interaction and evaluates its compatibility with the transverse momentum of a forward jet. While this approach exploits the underlying physics of transverse momentum conservation, it compresses the available detector information into a small number of observables. A transformer architecture provides a natural framework to generalize this approach by learning correlations between individual tracks, reconstructed vertices, and jets. In particular, it could exploit the detailed structure of the recoil activity, correlations between multiple jets originating from the same interaction, and the relative compatibility of forward jets with different reconstructed vertices.

This project will explore the potential of event-level representations for indirect jet tagging within the conventional event interpretation of one hard-scatter vertex and multiple pileup interactions.

## Dataset

The project will use simulated events containing central and forward jets, charged-particle tracks, reconstructed vertices, and the associations between tracks, vertices, and jets.

Truth-level information will be used to identify hard-scatter and pileup jets and distinguish between QCD and stochastic pileup jets.

## Performance Benchmarks

The performance of the proposed algorithms will be characterized in terms of:
- Hard-scatter jet identification efficiency.
- Pileup jet rejection.
- QCD and stochastic pileup jet rejection.

The performance will be evaluated as a function of:
- Jet transverse momentum and pseudorapidity.
- Pileup.
- Central and forward jet multiplicities.
- Recoil activity associated with individual vertices.
- Angular correlations between jets.
- Event topology.

The performance of the proposed approach will be compared to that of the standard ATLAS fJVT algorithm.

The objective is not only to improve forward pileup jet rejection but also to identify which additional event-level correlations can be exploited for indirect jet tagging.


## Reference

- ATLAS Collaboration, Identification and rejection of pile-up jets at high pseudorapidity with the ATLAS detector, Eur. Phys. J. C 77, 580 (2017).
[arXiv](https://arxiv.org/abs/1705.02211)

## Getting started

The starter code for this project is in the repository **[hfsf2026/fjvt](https://github.com/hfsf2026/fjvt)**. It runs on SLAC S3DF in a shared software environment:

```bash
source /sdf/data/atlas/g/HFSWorkshop/setup.sh            # shared conda env: ROOT, uproot, awkward, mplhep, FastJet, PyTorch, ...
bash /sdf/data/atlas/g/HFSWorkshop/install_kernel.sh     # once: Jupyter kernel "HFSF2026 (shared env)"
git clone https://github.com/hfsf2026/fjvt.git && cd fjvt
nbstripout --install                                     # once per clone: strips notebook outputs from commits
```

On [S3DF OnDemand](https://s3df.slac.stanford.edu/ondemand), start a Jupyter session with the Jupyter instance *Custom Conda Environment...* and the command `source /sdf/data/atlas/g/HFSWorkshop/setup.sh`; for a GPU, choose a SLURM partition with GPUs such as `ampere`.

| Notebook | Content |
|---|---|
| [01_forward_pileup_jets](https://github.com/hfsf2026/fjvt/blob/main/notebooks/01_forward_pileup_jets.ipynb) | Truth categories of forward jets (hard scatter, QCD, out-of-time and stochastic pileup) and a simplified re-implementation of fJVT. |
| [02_bdt_and_transformer](https://github.com/hfsf2026/fjvt/blob/main/notebooks/02_bdt_and_transformer.ipynb) | A BDT with engineered event-context features and a small attention model in which each forward jet attends to the central jets of the event (HL-LHC dijets), compared with the standard fJVT and JVT. |

**Data:** the ttbar and VBF SuperNtuple subsets (μ = 200) and the mc21 μ = 200 dijet foundation H5 files, in `/sdf/data/atlas/g/HFSWorkshop/data/superntuple/ttbar/`, `/sdf/data/atlas/g/HFSWorkshop/data/superntuple/vbf/` and `/sdf/data/atlas/g/HFSWorkshop/data/foundation_h5/mc21mu200/`. Formats, units and known pitfalls are described in [hfsf2026/datasets](https://github.com/hfsf2026/datasets).

**Reference outputs:** executed copies of the notebooks, with all outputs, are on S3DF in `/sdf/data/atlas/g/HFSWorkshop/examples/fjvt/` (open the `.ipynb` files in Jupyter or the `.html` files in a browser), and the figures are in `/sdf/data/atlas/g/HFSWorkshop/plots/fjvt/` (ATLAS internal: please keep them on S3DF).

**First steps:**

- Tune the simplified fJVT (track weight, number of vertices, selection of the central jets) and compare its rejection of QCD and stochastic pileup jets.
- Add vertices and tracks as tokens to the attention model.
- Study the dependence on pileup and on the forward-jet η, inside and beyond the tracker acceptance.
