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
  <a href="#performance">Performance</a> &nbsp; | &nbsp;
  <a href="#code-release">Code release</a> &nbsp; | &nbsp;
  <a href="#citation">Citation</a>
</p>

> **Release status:** This is the official project repository for AC-NLL and AC-NLL-RA. The implementation is planned for public release upon acceptance of the associated article. The manuscript has not yet been announced as accepted or published.

## Overview

Heterogeneous foundation models can produce complementary predictions even when their standalone reliability differs. Combining their predictions is challenging because validation reliability alone does not determine corrective utility, and differences in margin scales can alter effective expert influence.

We introduce **Anchor-and-Correct Negative Log-Likelihood fusion (AC-NLL)**, a reliability-guided prediction-space method that selects an anchor expert using validation NLL and estimates a bounded scalar correction. **AC-NLL-RA** extends the approach with source-referenced ridge-affine calibration of the fixed fused margin.

The framework is evaluated on clip-level lesion or polyp presence prediction with independently trained temporal DINOv2 and concept-conditioned BiomedCLIP experts, using 3,540 clips from three colonoscopy datasets.

## Method

| Component | Description |
| --- | --- |
| Temporal expert | Frozen DINOv2 visual encoder, temporal Transformer and learned attention pooling. |
| Semantic expert | Frozen BiomedCLIP encoders with biomedical text anchors, trainable concept residuals and evidence pooling. |
| AC-NLL | Validation-guided anchor selection and bounded convex scalar correction in prediction space. |
| AC-NLL-RA | Source-referenced ridge-affine calibration that preserves fitted fusion weights within each component. |

The mathematical analysis characterizes corrective utility, optimality, restriction cost and effective expert influence under heterogeneous margin scales. AC-NLL-RA addresses calibration stability when labelled calibration support is limited and source-reference information is retained.

## Datasets

| Dataset | Recording groups | Clips |
| --- | ---: | ---: |
| Colon-Bench | 60 | 790 |
| LDPolypVideo | 160 | 2,437 |
| PolypGen | 18 | 313 |
| **Total** | **238** | **3,540** |

Colon-Bench uses four-fold leave-one-centre-out evaluation. LDPolypVideo and PolypGen use fixed group-disjoint partitions. Annotation endpoints are dataset-specific.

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

Planned documentation will cover environment setup, dataset preparation, expert training, AC-NLL fusion, AC-NLL-RA calibration and evaluation. Installation commands, checkpoint availability and reproducibility instructions will be added when the implementation is released.

## License

Code licensing information will be announced with the public implementation. Dataset access remains subject to the respective dataset providers' terms.

## Citation

The associated manuscript is not yet announced as published. A verified paper link, publication details and BibTeX entry will be added when available.

**Manuscript title:** When to Trust and When to Fuse: Reliable Foundation Model Fusion for Colonoscopy Video Understanding

**Authors:** Mukhtiar Khan, Adil Shahzad, Sarfraz Hussain, Ruey-Feng Chang, and Yennun Huang.
