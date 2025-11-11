**SPA_rebalance: A Tool for Particle Rebalancing by Orientation in Single-Particle Cryo-EM**

**Project Overview**

SPA_rebalance is a particle rebalancing tool designed for single-particle analysis (SPA) in cryogenic electron microscopy (cryo-EM). After obtaining a preliminary reasonable 3D reconstruction, this tool addresses the common experimental challenge of orientation bias by normalizing particle orientation sampling based on Euler angle distributions from either a single dataset or multiple datasets. The result is a higher-quality, more isotropic 3D reconstruction map.

**Core Features**

Supports particle rebalancing for single datasets or multiple datasets (e.g., multi-temperature datasets)
Enables uniform orientation sampling via HEALPix spherical tessellation
Ensures balanced particle distribution through a rigorous layer-wise round-robin sampling algorithm
Outputs rebalanced particle sets directly compatible with homogeneous 3D refinement in cryoSPARC
Integrates 3DFSC and FSO tools for evaluating the isotropy of reconstruction results

**Rebalancing Algorithm Principle**

To mitigate orientation bias in single or merged datasets, we implemented a rigorous layer-wise round-robin sampling algorithm that equilibrates particle distribution over the unit sphere:
Spherical Mapping & Tessellation: Particle angular orientations are mapped onto the unit sphere using azimuth and elevation angles. The sphere is tessellated via HEALPix (nside = 29) to generate 10,092 equal-area pixels (calculation: 12 × nside²).
Multi-Dataset Processing: For multi-temperature datasets, particle lists are concatenated while retaining each particle's source identifier and original row index. The combined particle table is augmented with computed HEALPix pixel indices.
Layer-Wise Iterative Sampling: Hierarchical selection proceeds through discrete layers:
In each layer ℓ: (i) every non-empty pixel is visited once; (ii) one particle is randomly selected without replacement from the first available source.
Layer processing iterates until the target number of particles (N) is collected (premature termination is avoided).
Subsequent Reconstruction: Rebalanced particle sets can be directly imported into cryoSPARC for homogeneous 3D refinement to obtain the final reconstruction.

**Dependencies & Code Sources**

Certain functional modules are built upon open-source tools. We acknowledge the original authors for their contributions:

1. 3DFSC Module
Function: 3D Fourier Shell Correlation (3DFSC) analysis for evaluating reconstruction resolution and isotropy.

Code Source: LyumkisLab/3DFSC

Citation:
Tan, Y., Baldwin, P., Davis, J. et al. Addressing preferred specimen orientation in single-particle cryo-EM through tilting. Nat Methods 14, 793–796 (2017).https://doi.org/10.1038/nmeth.4347

3. FSO Module
Function: Figure of Merit for Anisotropy (FSO) for quantifying the anisotropy of cryo-EM maps.

Code Source: Vilax/FSO

Citation:
Vilas, JL., Tagare, H.D. New measures of anisotropy of cryo-EM maps. Nat Methods 20, 1021–1024 (2023).https://doi.org/10.1038/s41592-023-01874-3

**Usage Instructions**

Environment Requirements
Python 3.8+
Core Dependencies: numpy, pandas, healpy, matplotlib (for visualization, optional)
Cryo-EM Data Processing Dependency: cryosparc-tools (optional, for direct integration with cryoSPARC)

**Acknowledgements**

We thank the developers of the 3DFSC and FSO tools for their open-source code and support.
We acknowledge the authors of all relevant literature for their contributions to the cryo-EM field.

**Citation**

If this tool benefits your research, please cite the original literature of the dependent tools (see above) and reference this repository as follows:

SPA_rebalance: A tool for particle rebalancing by orientation in single-particle cryo-EM. GitHub. [https://github.com/your-username/SPA_rebalance](https://github.com/soothing35/SPA_rebalance) (2025).

**Contact**

For questions or suggestions, please feel free to reach out via GitHub Issues or:
Email: susoothing@foxmail.com
