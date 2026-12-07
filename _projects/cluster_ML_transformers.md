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

Of the observed issues with the DNN used in the HGM topo-cluster calibration is the lack of extrapolation for topo-clusters that have a feature set that have not been part of the training sample. Here transformer networks seem to be a promising alternative which can provide meaningful calibration functions even for topo-clusters with feature sets outside of the space covered in the network training. We suggest to look into implementing such a network as a replacement of the DNN but possibly using the same or a similar HGM loss function. 

In the remainder of this page the DNN is referred to as __HGM DNN__, while the transformer-based model is __HGM TNN__. 

## Project

### Basics

The presently used DNN employing a probabilistic loss is learned from the feature set $$\mathcal{X}\_{\text{clus}}$$ for each topo-cluster. The model learns the parameters of the Gaussian mixture<a name="eq_gm"></a>

$$
\mathcal{P}(\mathcal{X}_{\text{clus}};\mathcal{R}_{\text{clus}}^{\text{EM}}) = \sum_{i=1}^{3} \alpha_{i}(\mathcal{X}_{\text{clus}}) \mathcal{N}\left(\mu_{i}(\mathcal{X}_{\text{clus}}),\sigma_{i}(\mathcal{X}_{\text{clus}});\mathcal{R}_{\text{clus}}^{\text{EM}}\right)\;\hspace{10em}\text{(1)}
$$

where the response prediction $$\mathcal{R}\_{\text{clus}}^{\text{HGM}}$$ is the mode (most probable value) of $$\mathcal{P}(\mathcal{X}\_{\text{clus}};\mathcal{R}\_{\text{clus}}^{\text{EM}})$$ for a topo-cluster with the true response $$\mathcal{R}\_{\text{clus}}^{\text{EM}}$$. With this respect, $$\mathcal{R}\_{\text{clus}}^{\text{EM}} = E\_{\text{clus}}^{\text{EM}}/E\_{\text{clus}}^{\text{dep}}$$ is the _calibration target_. It is the simulated response of the cluster at electromagnetic (EM) scale, with $$E_{\text{clus}}^{\text{EM}}$$ being the signal at that scale (including pile-up) and $$E_{\text{clus}}^{\text{dep}}$$ the energy deposited by particles emerging from the hard scatter interaction and deposited into this cluster. The parameters describing the Gaussian mixture are the weight $\alpha_{i}$ of Gaussian $i$ in the mixture, with $\sum_{i=1}^{3} \alpha_{i} = 1$, its mean $\mu_{i}$ and its width $\sigma_{i}$. The learned uncertainty $\sigma\_{\text{clus}}^{\text{HGM}}$ of the prediction $\mathcal{R}\_{\text{clus}}^{\text{HGM}}$ is constructed from $\mathcal{P}$ following [this approach](https://en.wikipedia.org/wiki/Mixture_distribution).
 
#### HGM DNN

The principal ML model for the HGM DNN is depicted in the Figure [1](#hgm_dnn_schema). 

<div class="row" style="justify-content: center;">
<img src="../assets/img/TransformerClusterML/ml-scheme_hgm_dnn.png" alt="ML Scheme HGM DNN" >
</div>
<div class="caption" style="width: 70%; margin: 0 auto;">
<a name="hgm_dnn_schema"><b>Figure 1</b></a> HGM DNN model schematics. The model is trained cluster by cluster, without any considerations for other topo-clusters in the training data sample. It therefore lacks extrapolation power when inferred on topo-clusters with feature sets not represented in the training sample.
</div>

#### HGM TNN

The HGM TNN model learns the response and its uncertainty for any individual topo-cluster not only from the feature set of this cluster, but also considers the relations to other clusters in the training sample. This means its learning is not limited to a _local_ gradient minimization, rather it learns from _global_ gradients as well. The influence (contribution) of other clusters on the global gradients is controlled by an attention mechanism. This principally introduces an ability to extrapolate beyond the space of feature sets populated by the training sample. Figure [2](#hgm_tnn_schema) shows a schematic of this model.  

<div class="row" style = "justify-content: center;">
<img src="../assets/img/TransformerClusterML/ml-scheme_hgm_transformer.png" alt="ML Scheme HGM TNN">
</div>
<div class="caption" style="width: 70%; margin: 0 auto; ">
<a name="hgm_tnn_schema"><b>Figure 2:</b></a> HGM TNN model schematics. This model learns not only from the features of individual topo-clusters, but considers feature space of the whole training sample during training.  
</div>

### Goal of this project

The principal goal is to replace the HGM DNN shown in Figure [1](#hgm_dnn_schema) with the transformer model sketched in Figure [2](#hgm_tnn_schema), using the same feature set $\mathcal{X}_{\text{clus}}$ and maintaining the functional form of the loss function given in Equation [(1)](#eq_gm). After training with this new network model, the predictions need to be tested and the resulting calibration performance needs to be evaluated. 

### Code 

A toolkit is available on __git-for-cluster-ML__ (please check with [Jad](mailto:jad.sardain@cern.ch) for details). It contains all the code to run the HGM DNN training and testing, including a lot of plotting code. 

### Data

The data are full MC23 simulations of LHC Run 3 _pp_ collisions with pile-up applied. The most important content for this study of this data are topo-clusters extracted from calorimeter jets (fully calibrated and truth-jet-matched anti-<i>k<sub>t</sub></i> 'EMTopo' jets, $R = 0.4$, with $p_{\text{T,jet}}^{\text{JES}}>20\\,\text{GeV}$ and $y_{\text{jet}}^{\text{JES}}<2$). These clusters have all relevant cluster moments comprising of the features and additional data useful to evaluate the calibration performance, like MC truth information.   

The data file(s) intended to use for this workshop are available at the US Analysis Center Tier3 at the University of Chicago and, if needed, at SLAC.

### Performance evaluations

The performance of the learned calibration function can be tested using two metrics, the _prediction power_ measured by $\Delta\_{\mathcal{R}}$, with 

$$
\Delta_{\mathcal{R}} = \frac{\mathcal{R}_{\text{clus}}^{\text{ML}}}{\mathcal{R}_{\text{clus}}^{\text{EM}}} - 1
$$

and the _deviation from signal linearity_ $\Delta\_{E}$ measured by

$$
\Delta_{E} = \frac{E_{\text{clus}}^{\text{ML}}}{E_{\text{clus}}^{\text{dep}}} - 1 .
$$

Here $\mathcal{R}\_{\text{clus}}^{\text{ML}}$ is the response learned for a given topo-cluster from its feature set, and $\mathcal{R}\_{\text{clus}}^{\text{EM}} = E\_{\text{clus}}^{\text{EM}}/E\_{\text{clus}}^{\text{dep}}$ is the _calibration target_, that is the simulated response of the cluster at electromagnetic (EM) scale, with $E_{\text{clus}}^{\text{EM}}$ being the signal at that scale (including pile-up) and $E_{\text{clus}}^{\text{dep}}$ the energy deposited by particles emerging from the hard scatter interaction and deposited into this cluster. 

For the predicted uncertainties, a simple cluster-by-cluster comparison between the one from the HGM DNN ($\sigma\_{\text{clus}}^{\text{HGM}}$) and the one from the TNN ($\sigma\_{\text{clus}}^{\text{TNN}}$) is sufficient for now. This comparison ideally comprises the inclusive evaluation of $\sigma\_{\text{clus}}^{\text{TNN}}$ versus $\sigma\_{\text{clus}}^{\text{HGM}}$ in a two-dimensional scatter plot as well as the evaluation of $\sigma\_{\text{clus}}^{\text{TNN}}/\sigma\_{\text{clus}}^{\text{HGM}}$ as a function of $E\_{\text{clus}}^{\text{truth}}$ and the individual features in $\mathcal{X}\_{\text{clus}}$, again in a two-dimensional scatter plot. Commonly, the measure of centrality extracted from these plots is the median of the distribution of the value on the $y$-axis in the bins of the quantity displayed of the $x$-axis.   

### Producing results

Most of the data preparation, training, inference and plotting code is already available in the code repository from the studies of the HGM DNN. It strongly suggested to only change the trained model to a TNN for starters.   


## Getting started: warm-up on S3DF

The data and the HGM toolkit for this project are provided by the project organizers (see *Code* and *Data* above). As a warm-up on SLAC S3DF, the [hfsf2026/datasets](https://github.com/hfsf2026/datasets) repository contains the notebook [03_topoclusters_h5](https://github.com/hfsf2026/datasets/blob/main/notebooks/03_topoclusters_h5.ipynb). It explores the topo-cluster moments and the stored LCW and ML calibrations in Run 3 (mc23a) dijet events, and trains a toy three-component Gaussian-mixture (HGM-style) network. Its target is the logarithm of the standard LCW calibration factor, `log(calE/rawE)`, not the deposited-energy target of this project. An executed copy with all outputs is on S3DF in `/sdf/data/atlas/g/HFSWorkshop/examples/datasets/` (ATLAS internal: please keep it on S3DF).

```bash
source /sdf/data/atlas/g/HFSWorkshop/setup.sh            # shared conda env: ROOT, uproot, h5py, PyTorch, ...
bash /sdf/data/atlas/g/HFSWorkshop/install_kernel.sh     # once: Jupyter kernel "HFSF2026 (shared env)"
git clone https://github.com/hfsf2026/datasets.git && cd datasets
nbstripout --install                                     # once per clone: strips notebook outputs from commits
```

