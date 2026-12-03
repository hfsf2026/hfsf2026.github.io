---
title: Calibration of Overlapping Jets at the HL-LHC
description: Improve the association of HGTD hits with reconstructed ITk tracks using transformers
img: assets/img/hybridjets/hybrid-reclustering-scheme.png
category: Jet Definitions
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
<img src="{{ '/assets/img/overlapping/overlapping_HS_new.png' | relative_url }}" alt="Large-R track multiplicity">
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
