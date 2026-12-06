---
title: Multi-Vertex Jet Association
description: Simultaneously associates multiple jets with multiple reconstructed vertices, exploiting a shared event-level representation of tracks, jets, and vertices
img: assets/img/MVJA/frontimg_mvja.png
category: Pileup Mitigation
importance: 1
math: true
---

## Description
We propose to investigate a new approach to jet tagging based on a multi-vertex interpretation of proton–proton collision events at the LHC.

The conventional event reconstruction paradigm assumes a single hard-scatter vertex accompanied by multiple pileup interactions. Jet tagging algorithms such as JVF and JVT are designed within this paradigm to discriminate between jets originating from the selected primary vertex and jets originating from pileup interactions.

At the HL-LHC, the increasing probability of multiple interactions producing high-transverse-momentum jets motivates a more general approach in which jets are associated with their production vertices rather than classified as hard-scatter or pileup jets.

We propose to investigate a transformer-based architecture that simultaneously associates multiple jets with multiple reconstructed vertices, exploiting a shared event-level representation of tracks, jets, and vertices.

## Motivation

The central scientific question is:

**Can we improve event reconstruction and physics acceptance by replacing the conventional single-hard-scatter event interpretation with a multi-vertex association of reconstructed jets?**

The presence of multiple hard interactions in the same bunch crossing introduces an ambiguity in the identification of the primary vertex, particularly in physics processes characterized by limited central tracking activity, such as vector boson fusion.

In the conventional approach, primary vertex selection and jet tagging are treated as separate reconstruction tasks. An incorrect primary vertex selection can therefore lead to the rejection of jets originating from the physics process of interest.

We propose to investigate a more general event interpretation in which multiple candidate hard vertices are retained and jets are associated with these vertices. This approach would preserve multiple hypotheses for the interpretation of the event and allow the identification of the physics interaction of interest at the analysis level.

A transformer architecture provides a natural framework for this task, allowing the simultaneous inference of jet–vertex associations across the entire event. The approach could exploit both direct associations through charged-particle tracks and indirect associations through kinematic correlations between jets and vertices.

An initial study will investigate the performance of retaining the two most significant hard-vertex candidates, with the possibility of extending the approach to an arbitrary number of vertices.

This project could provide the foundation for a more general multi-vertex event reconstruction paradigm, including future developments in global multi-vertex particle flow.



<div class="row" style="justify-content: center;">
<img src="{{ '/assets/img/MVJA/MVJA_interpretation.png' | relative_url }}" alt="MVJA interpretation" >
</div>
<div class="caption">
Comparison between the current conventional method and the proposed multi-vertex event interpretation
</div>


<div class="row" style="justify-content: center;">
<img src="{{ '/assets/img/MVJA/MVJA_associationMatrix.png' | relative_url }}" alt="MVJA interpretation" >
</div>
<div class="caption">
Association probabilities between the jets and the vertices 
</div>



## Dataset

The project will use simulated events containing central and forward jets, charged-particle tracks, reconstructed vertices, and the associations between tracks, vertices, and jets.

Truth-level information will be used to determine the production vertices of jets and evaluate the performance of jet–vertex associations.

Particular emphasis will be placed on events containing multiple hard interactions and physics topologies in which the identification of a unique primary vertex is challenging, such as vector boson fusion.


## Performance Benchmarks

The performance of the proposed algorithms will be characterized in terms of:
- Jet–vertex association efficiency and purity.
- Efficiency for correctly associating multiple jets originating from the same interaction.
- Rejection of jets originating from vertices outside the selected set of hard-vertex candidates.
- Recovery of events with incorrect primary vertex selection.

The performance will be evaluated as a function of:
- Jet transverse momentum and pseudorapidity.
- Pileup.
- Number of candidate hard vertices.
- Longitudinal separation between vertices.
- Relative activity of the candidate hard vertices.
- Central and forward jet multiplicities.
- Event topology.

The performance will be compared to that of conventional single-vertex jet tagging algorithms and existing jet–vertex association methods.

Particular emphasis will be placed on understanding the potential improvements in physics acceptance and determining the optimal number of hard-vertex candidates to retain in the event reconstruction.

## Getting started

The starter code for this project is in the repository **[hfsf2026/mvja](https://github.com/hfsf2026/mvja)**. It runs on SLAC S3DF in a shared software environment:

```bash
source /sdf/data/atlas/g/HFSWorkshop/setup.sh            # shared conda env: ROOT, uproot, awkward, mplhep, FastJet, PyTorch, ...
bash /sdf/data/atlas/g/HFSWorkshop/install_kernel.sh     # once: Jupyter kernel "HFSF2026 (shared env)"
git clone https://github.com/hfsf2026/mvja.git && cd mvja
nbstripout --install                                     # once per clone: strips notebook outputs from commits
```

On [S3DF OnDemand](https://s3df.slac.stanford.edu/ondemand), start a Jupyter session with the Jupyter instance *Custom Conda Environment...* and the command `source /sdf/data/atlas/g/HFSWorkshop/setup.sh`; for a GPU, choose a SLURM partition with GPUs such as `ampere`.

| Notebook | Content |
|---|---|
| [01_vertices_and_association](https://github.com/hfsf2026/mvja/blob/main/notebooks/01_vertices_and_association.ipynb) | How often PV0, the vertex with the largest Σ pT², is not the hard-scatter vertex; jet–vertex association matrices built from tracks and a first association baseline. |
| [02_vertex_candidate_scorer](https://github.com/hfsf2026/mvja/blob/main/notebooks/02_vertex_candidate_scorer.ipynb) | A per-jet neural network that picks the hard-scatter vertex among the jet's vertex candidates (HL-LHC dijets), compared with PV0 and simple track-based rules. |

**Data:** the VBF and ttbar SuperNtuple subsets (μ = 200) and the mc21 μ = 200 dijet foundation H5 files, in `/sdf/data/atlas/g/HFSWorkshop/data/superntuple/vbf/`, `/sdf/data/atlas/g/HFSWorkshop/data/superntuple/ttbar/` and `/sdf/data/atlas/g/HFSWorkshop/data/foundation_h5/mc21mu200/`. Formats, units and known pitfalls are described in [hfsf2026/datasets](https://github.com/hfsf2026/datasets).

**Reference outputs:** executed copies of the notebooks, with all outputs, are on S3DF in `/sdf/data/atlas/g/HFSWorkshop/examples/mvja/` (open the `.ipynb` files in Jupyter or the `.html` files in a browser), and the figures are in `/sdf/data/atlas/g/HFSWorkshop/plots/mvja/` (ATLAS internal: please keep them on S3DF).

**First steps:**

- Keep the two leading vertex candidates and measure how many hard-scatter jets are recovered in events where PV0 is not the hard-scatter vertex, and how many pileup jets are associated with the second candidate.
- Go from per-jet scoring to a joint, event-level association of all jets and vertices.
- Extend the association to forward jets and VBF topologies, and add vertex timing.
