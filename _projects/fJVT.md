---
title: Jet Hadronic Energy Reconstruction with Cells and Tracks
description: Infer the jet energy without reconstructing individual particle constituents
img: assets/img/hybridjets/hybrid-reclustering-scheme.png
category: Jet Reconstruction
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
