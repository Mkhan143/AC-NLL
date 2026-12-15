# When to Trust and When to Fuse: Reliable Foundation Model Fusion for Colonoscopy Video Understanding

<p align="center">
  <strong>AC-NLL &nbsp; | &nbsp; AC-NLL-RA</strong><br>
  Reliability-guided prediction-space fusion and source-referenced calibration
</p>

<p align="center">
  Mukhtiar Khan<sup>1,2</sup>, Adil Shahzad<sup>1,2</sup>, Sarfraz Hussain<sup>1,2</sup>, Ruey-Feng Chang<sup>2,†</sup>, Yennun Huang<sup>1,*</sup>
</p>

<p align="center">
  <sup>1</sup> Research Center for Information Technology Innovation, Academia Sinica, Taiwan<br>
  <sup>2</sup> Taiwan International Graduate Program in Artificial Intelligence of Things, Academia Sinica and National Taiwan University, Taiwan<br>
  <sup>†</sup> Co-corresponding author &nbsp; <sup>*</sup> Corresponding author
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp; | &nbsp;
  <a href="#method">Method</a> &nbsp; | &nbsp;
  <a href="#datasets">Datasets &amp; splits</a> &nbsp; | &nbsp;
  <a href="#performance">Performance</a> &nbsp; | &nbsp;
  <a href="#requirements">Requirements</a> &nbsp; | &nbsp;
  <a href="#installation">Installation</a> &nbsp; | &nbsp;
  <a href="#getting-started">Getting started</a> &nbsp; | &nbsp;
  <a href="#acknowledgements">Acknowledgements</a> &nbsp; | &nbsp;
  <a href="#citation">Citation</a>
</p>

> **Release status:** This is the official project repository for AC-NLL and AC-NLL-RA. The implementation is planned for public release upon acceptance of the associated article. The manuscript has not yet been announced as accepted or published.

## Overview

Heterogeneous foundation models can produce complementary predictions even when their standalone reliability differs. Combining their predictions is challenging because validation reliability alone does not determine corrective utility, and differences in margin scales can alter effective expert influence.

We introduce **Anchor-and-Correct Negative Log-Likelihood fusion (AC-NLL)**, a reliability-guided prediction-space method that selects an anchor expert using validation NLL and estimates a bounded scalar correction. **AC-NLL-RA** extends the approach with source-referenced ridge-affine calibration of the fixed fused margin.

The framework is evaluated on clip-level lesion or polyp presence prediction with independently trained temporal DINOv2 and concept-conditioned BiomedCLIP experts, using 3,540 clips from three colonoscopy datasets.

## Method

<p align="center">
  <img src="AC-NNL-Final-Arch.png" alt="Overall architecture of AC-NLL" width="100%">
</p>

<p align="center"><em>Overall architecture of AC-NLL and AC-NLL-RA.</em></p>

| Component | Description |
| --- | --- |
| Temporal expert | Frozen DINOv2 visual encoder, temporal Transformer and learned attention pooling. |
| Semantic expert | Frozen BiomedCLIP encoders with biomedical text anchors, trainable concept residuals and evidence pooling. |
| AC-NLL | Validation-guided anchor selection and bounded convex scalar correction in prediction space. |
| AC-NLL-RA | Source-referenced ridge-affine calibration that preserves fitted fusion weights within each component. |

The mathematical analysis characterizes corrective utility, optimality, restriction cost and effective expert influence under heterogeneous margin scales. AC-NLL-RA addresses calibration stability when labelled calibration support is limited and source-reference information is retained.

## Datasets

We evaluate AC-NLL and AC-NLL-RA on three public colonoscopy benchmarks. REAL-Colon is the upstream data source for Colon-Bench, not a fourth independent evaluation dataset.

### Data sources and access

| Dataset | Official data access | Reference / project |
| --- | --- | --- |
| Colon-Bench (CB) | [Hugging Face dataset card](https://huggingface.co/datasets/ajhamdi/colon-bench/blob/main/README.md) | [Project page](https://abdullahamdi.com/colon-bench) · [Paper](https://arxiv.org/abs/2603.25645) · [Evaluation repository](https://github.com/ajhamdi/colon-bench-eval) |
| REAL-Colon (upstream source) | [Figshare dataset](https://doi.org/10.25452/figshare.plus.22202866) | [Scientific Data paper](https://doi.org/10.1038/s41597-024-03359-0) |
| LDPolypVideo (LD) | [Official repository and download links](https://github.com/dashishi/LDPolypVideo-Benchmark#download) | [MICCAI 2021 paper](https://doi.org/10.1007/978-3-030-87240-3_37) |
| PolypGen (PG) | [Synapse dataset](https://doi.org/10.7303/syn26376615) | [Scientific Data paper](https://doi.org/10.1038/s41597-023-01981-y) |

For Colon-Bench, use the binary lesion-presence classification configuration (790 clips). The public benchmark distributes this configuration as a single evaluation split; our study defines separate procedure-disjoint training, validation and test partitions. For LDPolypVideo, use the 160 fully annotated videos, retaining its official 60-video test partition. For PolypGen, use the sequential data rather than the still-image collection. Obtain access through the respective providers and follow their licensing, citation and responsible-use requirements. Raw clinical data are not redistributed here.

### Dataset characteristics

| Dataset | Recording groups | Clips | Positive clips (%) | Frame observations |
| --- | ---: | ---: | ---: | ---: |
| Colon-Bench | 60 | 790 | 272 (34.4%) | 12,640 |
| LDPolypVideo | 160 | 2,437 | 2,210 (90.7%) | 38,992 |
| PolypGen | 18 | 313 | 105 (33.5%) | 5,008 |
| **Total** | **238** | **3,540** | **2,587** | **56,640** |

Each clip contains 16 ordered RGB observations. Colon-Bench uses deterministic segment-centre sampling and its supplied lesion-presence labels. LDPolypVideo and PolypGen use complete, non-overlapping 16-observation windows from annotated sequences; a clip is positive if any annotated frame contains a polyp. Incomplete or discontinuous windows are excluded according to the dataset-specific preparation protocol.

### Experimental splits

**Recording-group partitions**

| Dataset | Protocol | Training groups | Validation groups | Test groups |
| --- | --- | ---: | ---: | ---: |
| Colon-Bench | Four-fold leave-one-centre-out (LOCO) | 39 | 6 | 15 |
| LDPolypVideo | Fixed video-disjoint split | 80 | 20 | 60 |
| PolypGen | Fixed linked-group-disjoint split | 11 | 3 | 4 |

**Clip-level partitions**

Counts in parentheses denote positive clips. Colon-Bench entries are means across the four outer folds; they are not fractional individual clips. LDPolypVideo and PolypGen entries are fixed counts.

| Dataset | Training clips | Validation clips | Test clips |
| --- | ---: | ---: | ---: |
| Colon-Bench | 512.75 (176.5) | 79.75 (27.5) | 197.5 (68) |
| LDPolypVideo | 1,205 (1,088) | 301 (272) | 931 (850) |
| PolypGen | 191 (64) | 53 (18) | 69 (23) |

- **Colon-Bench:** Each outer fold holds out one of four acquisition cohorts (15 procedures) for testing. Of the remaining 45 procedures, 39 are used for training and six for validation. Pooled held-out predictions cover all 790 clips exactly once per fitting seed.
- **LDPolypVideo:** The official 100-video development set is divided into 80 training and 20 validation videos. The official 60 test videos remain held out. Development partitions are selected from 10,000 seeded candidates.
- **PolypGen:** Sequential folders sharing recording identifiers, recognizable recording prefixes or identical image hashes are linked into groups. The 18 groups are partitioned by exhaustive search into 11 training, three validation and four test groups.
- **Reproducibility:** LD and PG partition selection uses seed `20260902` and balances total, positive and negative clip counts relative to the desired split fractions; both classes must be present in every split. Expert fitting seeds are `20260902`, `20260903` and `20260904`. All splits are recording-group-disjoint.

### Cross-dataset evaluation

All six directional transfers are evaluated: CB → LD, CB → PG, LD → CB, LD → PG, PG → CB and PG → LD. Source-only evaluation retains the fitted source predictors. Supervised target calibration uses labelled target validation groups, retaining the source expert checkpoints and base fusion weights. Target test labels are excluded from parameter fitting.

| Target | Calibration groups | Held-out evaluation clips |
| --- | --- | ---: |
| Colon-Bench | 6 validation procedures per fold | 790 (pooled across folds) |
| LDPolypVideo | 20 validation videos | 931 |
| PolypGen | 3 validation linked groups | 69 |

PolypGen-target evaluations are descriptive because only four independent test groups are available.

### Split manifests and reproducibility

The tables describe the experimental partitions reported in the manuscript. Exact procedure/video/group identifiers, clip manifests and data-preparation scripts are not yet included in this repository. These will be provided with the planned implementation release upon article acceptance. The summary counts alone do not reconstruct the exact split assignments.

## Performance

Selected results from the current manuscript (three fitting seeds; mean values):

| Dataset | AC-NLL macro-F1 ↑ | AC-NLL NLL ↓ | AC-NLL-RA macro-F1 ↑ | AC-NLL-RA NLL ↓ |
| --- | ---: | ---: | ---: | ---: |
| Colon-Bench | 0.8081 | 0.4136 | 0.8070 | 0.3961 |
| LDPolypVideo | 0.6646 | 0.2917 | 0.6751 | 0.2602 |
| PolypGen† | 0.7553 | 1.0527 | 0.7865 | 0.4468 |

† PolypGen-target results are descriptive because only four independent test groups are available. NLL denotes negative log-likelihood. AC-NLL-RA uses additional calibration supervision.

- Relative to AC-NLL, AC-NLL-RA reduces mean NLL by 4.2%, 10.8% and 57.6% on Colon-Bench, LDPolypVideo and PolypGen, respectively.
- With one labelled calibration group and a retained source reference, AC-NLL-RA reduces mean NLL by 27.4–80.6% relative to conventional affine calibration across nine evaluation settings.
- Supervised target calibration improves mean macro-F1 in all six cross-dataset transfer directions and reduces NLL in five.

Unrestricted fusion and conventional calibration remain competitive under full validation support. These comparisons do not establish universal superiority, and supervised target calibration does not establish target-free generalization.

## Code release

The implementation is planned for public release upon article acceptance. This repository currently serves as the project landing page.

## Requirements

The following is a preliminary environment guide for the planned Python/PyTorch implementation. Exact package versions, supported CUDA configurations and hardware requirements will be documented and verified at release.

| Component | Purpose |
| --- | --- |
| Python 3 | Programming environment |
| PyTorch and torchvision | Neural networks, training and image preprocessing |
| OpenCLIP (open_clip_torch) | BiomedCLIP model and text encoder |
| NumPy and SciPy | Numerical operations and optimization |
| pandas and scikit-learn | Data handling and evaluation |
| Pillow | RGB image loading and processing |
| Matplotlib | Performance and calibration visualizations |
| NVIDIA GPU with compatible CUDA-enabled PyTorch | Recommended for video feature extraction and expert training |

The full dependency manifest and tested versions will accompany the source code. GPU acceleration is recommended for feature extraction and training; fusion and calibration of precomputed margins are lightweight numerical operations.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Mkhan143/AC-NLL.git
cd AC-NLL
```

### 2. Prepare an isolated environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

On Windows, activate the environment with `.venv\Scripts\activate` (Command Prompt) or `.\.venv\Scripts\Activate.ps1` (PowerShell).

### 3. Install dependencies after code release

The following command is intended for the public implementation release, when the tested dependency manifest is available:

```bash
python -m pip install -r requirements.txt
```

Install the appropriate PyTorch build for your platform and accelerator using the [official PyTorch installation guide](https://pytorch.org/get-started/locally/). The repository currently contains documentation only; `requirements.txt`, executable scripts and trained checkpoints are not yet available.

## Getting started

The planned workflow for reproducing the experiments is:

1. Obtain Colon-Bench, LDPolypVideo or PolypGen through the relevant dataset provider and prepare the group-disjoint splits used in the study.
2. Prepare ordered clips of 16 RGB frames and extract frozen DINOv2 and BiomedCLIP features.
3. Train the temporal and concept-conditioned semantic experts independently.
4. Generate expert margins on the validation and held-out test sets.
5. Fit AC-NLL on labelled validation margins by selecting the lower-NLL expert as the anchor and estimating the bounded correction coefficient.
6. For AC-NLL-RA, fit the source-referenced ridge-affine calibration objective on the designated labelled calibration set, retaining the fitted fusion weights.
7. Apply the fitted transformation to held-out test margins and compute discrimination and calibration metrics, including macro-F1, NLL and Brier score.

For cross-dataset evaluation with supervised target calibration, keep target calibration groups disjoint from target test groups. Do not fit fusion or calibration parameters using held-out test labels.

Exact training and inference commands, configuration files, data-preparation instructions and checkpoint details will be provided with the implementation. The framework is intended for research evaluation, not clinical diagnosis.

## Acknowledgements

We thank the developers of [DINOv2](https://github.com/facebookresearch/dinov2), BiomedCLIP, [OpenCLIP](https://github.com/mlfoundations/open_clip) and [PyTorch](https://pytorch.org/) for making their research and software available to the community. We are grateful to the researchers, clinicians and annotators who contributed to REAL-Colon, Colon-Bench, LDPolypVideo and PolypGen. Their efforts support reproducible research in gastrointestinal endoscopy.

We also thank the open-source research community for the numerical computing, machine learning and visualization tools that support this work.

## License

Code licensing information will be announced with the public implementation. Dataset access remains subject to the respective dataset providers' terms.

## Citation

The associated manuscript is not yet announced as published. A verified paper link, publication details and BibTeX entry will be added when available.

**Manuscript title:** When to Trust and When to Fuse: Reliable Foundation Model Fusion for Colonoscopy Video Understanding

**Authors:** Mukhtiar Khan, Adil Shahzad, Sarfraz Hussain, Ruey-Feng Chang, and Yennun Huang.
