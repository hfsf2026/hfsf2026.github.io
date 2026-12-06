---
title: Topo-cluster calibration with a transformer network
description: Calibrating topological cell signal clusters in the ATLAS calorimeter with a transformer network
img: assets/img/TransformerClusterML/cluster_img.jpg
contact: Peter Loch (topo-cluster calibration), Jad Sardain (technical support)
category: Constituent Calibration
importance: 1
math: true
---

## Overview

The application of machine-learning-based local calibrations for clusters of topologically connected cell signals (topo-clusters) in the ATLAS calorimeters has been shown to perform significantly better than the standard <u>l</u>ocal (hadronic) <u>c</u>ell <u>w</u>eighting (LCW) calibration that first employs a classification with respect to the cluster signal source, followed by a hadronic calibration and out-of-cluster and dead material corrections. The LCW calibration shows limitations in its performance due to its implementation that is based on multi-dimensional binned lookup tables filled with average probability or scale factors derived from single particle MC simulations. These tables can introduce steep bin-to-bin transitions and, due to the independent averaging, the loss of correlations between the inputs.

Most of the performance improvements in terms of accuracy (signal linearity) and precision (signal resolution) achieved with the ML-based calibrations arise from the use of more inputs (features), including measures for the pile-up activity in the collision event, and the smooth multi-dimensional calibration function learned for each cluster from those. The calibration models used so far implement deep neural networks (DNN) either with a leaky Gaussian loss function \[[ATL-PHYS-PUB-2023-019](https://cds.cern.ch/record/2866591/files/ATL-PHYS-PUB-2023-019.pdf)\] or, better performing and with the additional benefit of predicting an uncertainty for the learned calibration function, with a probabilistic loss function implementing a Gaussian mixture PDF in a Bayesian neural network (BNN) \[[SciPost Phys. 19, 155(2025)](https://scipost.org/SciPostPhys.19.6.155)\] with weight functions connecting nodes. This latter approach requires complex inference software. A more straight forward inference is possible with the recently studied DNN with scalar weights employing a <u>H</u>eteroscedastic <u>G</u>aussian <u>M</u>ixture (HGM) loss function that also learns the calibration and the associated uncertainties (a paper is in preparation, for now see [summary by Isabel Sainz (Heidelberg)](https://indico.cern.ch/event/1686481/contributions/7094802/attachments/3275541/5852243/MLCluster_meeting_15.05.26.pdf)).   

Of of the observed issues with the DNN used in the HGM topo-cluster calibration is the lack of extrapolation for clusters that have a feature set that have not been part of the training sample. Here transformer networks seem to be a promising alternative which can provide meaningful calibration functions even for topo-clusters with feature sets outside of the space covered in the network training. We suggest to look into implementing such a network as a replacement of the DNN but possibly using the same or a similar HGM loss function. 

## Project

### Basics

The presently used DNN employing a probabilistic loss is learned from the feature set $$\mathcal{X}_{\text{clus}}$$ for each topo-cluster. The model learns the parameters of the Gaussian mixture 

$$
\mathcal{P}(\mathcal{X}_{\text{clus}};\mathcal{R}_{\text{clus}}^{\text{EM}}) = \sum_{i=1}^{3} \alpha_{i}(\mathcal{X}_{\text{clus}}) \mathcal{N}(\mu_{i}(\mathcal{X}_{\text{clus}}),\sigma_{i}(\mathcal{X}_{\text{clus}});\mathcal{R}_{\text{clus}}^{\text{EM}})\;,
$$

where the response prediction $$\mathcal{R}\_{\text{clus}}^{\text{HGM}}$$ is the mode (most probable value) of $$\mathcal{P}(\mathcal{X}\_{\text{clus}};\mathcal{R}\_{\text{clus}}^{\text{EM}})$$ for a topo-cluster with the true response $$\mathcal{R}\_{\text{clus}}^{\text{EM}}$$. With this respect, $$\mathcal{R}\_{\text{clus}}^{\text{EM}} = E\_{\text{clus}}^{\text{EM}}/E\_{\text{clus}}^{\text{dep}}$$ is the _calibration target_. It is the simulated response of the cluster at electromagnetic (EM) scale, with $$E_{\text{clus}}^{\text{EM}}$$ being the signal at that scale (including pile-up) and $$E_{\text{clus}}^{\text{dep}}$$ the energy deposited by particles emerging from the hard scatter interaction and deposited into this cluster. The principal ML model for the HGM DNN is depicted in the schematics below.

<div class="row" style="justify-content: center;">
<img src="{{ '/assets/img/TransformerClusterML/ml-scheme_hgm_dnn.png' | relative_url }}" alt="ML Scheme HGM DNN" >
</div>
<div class="caption">
HGM DNN model schematics
</div>

<!-- ![HGM DNN model schematics](assets/img/TransformerClusterML/ml-scheme_hgm_dnn.png) -->


The data file(s) intended to use for this workshop are available at the US Analysis Center Tier3 at the University of Chicago.

<!-- ### Prerequisites

It is extremely helpful to have an account at the Chicago facility for working on this project. The facility is accessible through the [af.uchicago.edu](https://af.uchicago.edu/) webpage, either to sign up in case you don't have an account yet, or to log into an existing account. 
> *It is highly recommended to sign up prior to the workshop, as it may take up to 24 hours to be registered.*

:new: Recent news from the Chicago analysis facility indicate that there is a maintenance period starting on Monday, December 7, 2026, with an unspecified end. As basically all services used for analysis are affected, you have been invited to request a user account at SLAC as a backup. -->



### Code 

A toolkit is available on __git-for-cluster-ML__. It contains all the code to run the HGM DNN training and testing, including a lot of plotting code. 

### Data

The data are full MC23 simulations of LHC Run 3 _pp_ collisions with pile-up applied. The most relevant content of this data are topo-clusters with all relevant cluster moments 

### Performance evaluations

The performance of the learned calibration function can be tested using two metrics, the _prediction power_ measured by $\Delta\_{\mathcal{R}}$, with 

$$
\Delta_{\mathcal{R}} = \frac{\mathcal{R}_{\text{clus}}^{\text{ML}}}{\mathcal{R}_{\text{clus}}^{\text{EM}}} - 1
$$

and the (deviation from) _signal linearity_ $\Delta\_{E}$ measured by

$$
\Delta_{E} = \frac{E_{\text{clus}}^{\text{ML}}}{E_{\text{clus}}^{\text{dep}}} - 1\;.
$$

Here $\mathcal{R}\_{\text{clus}}^{\text{ML}}$ is the response learned for a given topo-cluster from its feature set, and $\mathcal{R}\_{\text{clus}}^{\text{EM}} = E\_{\text{clus}}^{\text{EM}}/E\_{\text{clus}}^{\text{dep}}$ is the _calibration target_, that is the simulated response of the cluster at electromagnetic (EM) scale, with $E_{\text{clus}}^{\text{EM}}$ being the signal at that scale (including pile-up) and $E_{\text{clus}}^{\text{dep}}$ the energy deposited by particles emerging from the hard scatter interaction and deposited into this cluster. 

## Getting started: warm-up on S3DF

The data and the HGM toolkit for this project are provided by the project organizers (see *Code* and *Data* above). As a warm-up on SLAC S3DF, the [hfsf2026/datasets](https://github.com/hfsf2026/datasets) repository contains the notebook [03_topoclusters_h5](https://github.com/hfsf2026/datasets/blob/main/notebooks/03_topoclusters_h5.ipynb). It explores the topo-cluster moments and the stored LCW and ML calibrations in Run 3 (mc23a) dijet events, and trains a toy three-component Gaussian-mixture (HGM-style) network. Its target is the logarithm of the standard LCW calibration factor, `log(calE/rawE)`, not the deposited-energy target of this project. An executed copy with all outputs is on S3DF in `/sdf/data/atlas/g/HFSWorkshop/examples/datasets/` (ATLAS internal: please keep it on S3DF).

```bash
source /sdf/data/atlas/g/HFSWorkshop/setup.sh            # shared conda env: ROOT, uproot, h5py, PyTorch, ...
bash /sdf/data/atlas/g/HFSWorkshop/install_kernel.sh     # once: Jupyter kernel "HFSF2026 (shared env)"
git clone https://github.com/hfsf2026/datasets.git && cd datasets
nbstripout --install                                     # once per clone: strips notebook outputs from commits
```
