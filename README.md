# Seeing Is Not Knowing: Evaluating the Fidelity of Spatial Gene Expression Prediction from Histopathology Images

**Amritpal Singh** · **Dharini Raghavan** · **Bhakti Baheti** · **Anant Madabhushi**<br>
Emory University · Georgia Institute of Technology<br>
[NeurIPS 2026 Workshop on GenAI for Health](https://genai4health.github.io/) · Position Paper Track

[![Project page](Figures/links/project.svg)](https://amritpal-001.github.io/seeing_is_not_knowing_page/) [![NeurIPS](Figures/links/neurips.svg)](https://neurips.cc/virtual/2026/177685) [![OpenReview](Figures/links/openreview.svg)](https://openreview.net/forum?id=BcCGzwGK9R) [![Workshop paper (PDF)](Figures/links/paper.svg)](https://openreview.net/pdf?id=BcCGzwGK9R) [![Poster PDF](Figures/links/poster.svg)](https://amritpal-001.github.io/seeing_is_not_knowing_page/static/neurips-2026-poster.pdf) [![Video](Figures/links/video.svg)](#video) [![Code](Figures/links/code.svg)](#code) [![Citation](Figures/links/citation.svg)](#citation)

## Overview

A model can predict where an immune gene is highly expressed by spotting clusters of lymphocytes on a slide. **Can it tell which of two regions with the same density of lymphocytes has higher expression?**

We show how a high slide-wide correlation can hide missed differences within a tissue compartment. We then ask whether using predicted RNA changes the gene networks we infer. Across 24 melanoma Visium samples, the STPath cohort network included every connection in the measured RNA network, plus all 17 gene pairs absent from it.

## Video

[![Watch the workshop video on how predicted gene expression can change an inferred gene network](Figures/takeaway-poster.jpg)](https://amritpal-001.github.io/seeing_is_not_knowing_page/#video)

[Watch the 40-second overview](https://amritpal-001.github.io/seeing_is_not_knowing_page/#video) · [View the MP4 in this repository](Figures/takeaway.mp4)

## Abstract

In computational pathology, deep learning methods, including multimodal foundation models, predict spatial gene expression from hematoxylin and eosin (H&E) histopathology images. However, the extent to which these cross-modal predictions preserve specimen-specific molecular variation and relationships among genes remains poorly characterized. We investigate this question through mathematical analysis and an empirical evaluation of SEAL and STPath across 24 melanoma Visium samples. We formalize image-based molecular recoverability through conditional prediction risk, separating uncertainty introduced by learned visual representations from uncertainty inherent in the image and acquisition setting. We analytically demonstrate that a predictor recovering only tissue-compartment means can achieve a Pearson correlation of 0.90 when compartment identity explains 81% of expression variance, despite recovering no within-compartment variation. We develop a multidimensional framework for evaluating expression accuracy, spatial fidelity, and gene-network preservation in image-to-expression prediction. We introduce within-compartment residual correlation and high-confidence molecular discordance as complementary evaluation criteria for assessing local molecular heterogeneity and predictive reliability. To assess structural fidelity, we compare gene networks estimated from measured and predicted expression using a common bootstrap-consensus procedure. Mean per-sample adjacency Jaccard overlap was 0.45 for SEAL and 0.54 for STPath. At the cohort level, STPath recovered all 28 reference edges while retaining all 45 candidate gene pairs, demonstrating how complete edge recall can coexist with indiscriminate connectivity. These findings support joint evaluation of expression accuracy, spatial specificity, and network selectivity. See <https://github.com/Amritpal-001/SeeingIsNotKnowing>.

## Code

The analysis code will be released here soon.

## Citation

To cite the original NeurIPS workshop paper, use its published title.

```bibtex
@inproceedings{singh2026seeing,
  title = {Seeing Is Not Knowing: Current Limits of Virtual Staining for Spatial Transcriptomics from Histology},
  author = {Amritpal Singh and Dharini Raghavan and Bhakti Baheti and Anant Madabhushi},
  booktitle = {The Third Workshop on GenAI for Health: Agentic Systems, Clinical Trust, and Future Potential - Position Paper Track},
  year = {2026},
  url = {https://openreview.net/forum?id=BcCGzwGK9R}
}
```
