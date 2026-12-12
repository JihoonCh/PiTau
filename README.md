# PiTau: Learning Dimensionless Physical Relationships for Image-to-Video Generation

[![Project Page](https://img.shields.io/badge/Project%20Page-PiTau-blue)](https://jihoonch.github.io/PiTau-Learning-Dimensionless-Physical-Relationships-for-Image-to-Video-Generation/)

<p align="center">
  <img src="assets/teaser.png" width="100%" alt="PiTau teaser: requested vs. read-back coefficients at three zooms for floor bounce, collision and pendulum">
</p>

## Abstract

Despite advances in visual realism, generated videos often exhibit motion inconsistent with physical laws. Achieving physically consistent video generation requires models to capture how physical properties govern motion, rather than merely producing different motions for different parameter values. For image-to-video models operating on pixels and frames without calibrated spatial or temporal scales, this raises a fundamental question: what physical information can be meaningfully specified to a video generator and verified from its output? Motivated by the Buckingham π theorem, we formulate four criteria for selecting dimensionless physical conditions that govern the motion and can be read back from the generated video. We propose **PiTau**, which conditions a pretrained diffusion transformer on dimensionless physical coefficients and an event-relative clock through frame-wise modulation. Trained on rendered similarity scene families, PiTau learns quantitative relationships between requested coefficients and observable motion responses. Experiments on unseen photorealistic first frames show stronger coefficient–response alignment than competing learned generators across bouncing, collision, and pendulum systems. In bouncing scenes, PiTau achieves a response slope closer to proportionality and lower coefficient error than a matched dimensional-conditioning baseline. These coefficient–response relationships also remain consistent under spatial and temporal scale changes across all three systems. These findings demonstrate how dimensionless physical conditioning can connect numerical physical requests to observable motion responses in video generation.

## Overview

<p align="center">
  <img src="assets/pitau_architecture.png" width="100%" alt="PiTau architecture">
</p>

## Citation

```bibtex
@misc{choi2026pitau,
  title  = {PiTau: Learning Dimensionless Physical Relationships for Image-to-Video Generation},
  author = {Choi, Jihoon and Aisha, Qurat Ul Ain and Lee, Han-Seul and Choi, Se-In and Park, Young-ho and Kim, Byung-Gyu},
  year   = {2026}
}
```
