# VISTA

**Visual Instance and Subregion Training-Free Auditing** · [简体中文](README.zh-CN.md)

If you can check only 20 of 100 satellite scenes before training a land-cover model, **which 20 should you open, and where should you look?**

VISTA checks existing segmentation labels against visual references from the same dataset. It ranks scenes for review and highlights suspect regions in each image. Reviewers can compare each highlighted region with the retrieved examples before editing a label.

> **Manuscript submitted.** This repository is a project preview. The implementation and instructions for running VISTA will be released here.

## Two errors in one scene

![Illustration of a farm, its segmentation mask and two review prompts. A marks an entire pond labeled as cropland. B marks a field boundary extending into the river.](assets/audit.svg)

*Schematic example, not benchmark imagery or model output.*

**A · Whole-instance mislabeling.** The outline follows the pond, but the label says *Cropland*. VISTA compares the entire polygon with labeled examples to check for a class conflict.

**B · Local annexation.** The field is mostly correct. Its outline extends into the river, and averaging features over the field can hide that narrow strip. VISTA checks coherent subregions inside the remaining eligible polygons to find conflicts at this scale.

Both stages share one frozen, satellite-pretrained [DINOv3](https://github.com/facebookresearch/dinov3) encoder. No segmentation model needs to be trained for the audit. Scenes are ranked by the fraction of their area covered by either stage’s prompts, counting each pixel once.

## How much of the defect area is in the top 20?

The **Northwest China 2 m Multi-Source Land-Cover Dataset (NW-2)** was compiled for regional mapping. Experts inspected 100 of its 626 scenes. The first 20 scenes in VISTA’s queue contained **90.93%** of all expert-marked defect pixels. Prompts in those scenes directly overlapped **63.09%** of the same total.

![Of all expert-marked defect pixels on NW-2, 63.09% fall inside prompts in the top 20, 27.84% elsewhere in those scenes and 9.07% in the remaining 80.](assets/nw-2.svg)

The gap between **Reach@20** and **Direct hit@20** is a reason to look beyond the highlighted regions. Another 27.84% of all defect pixels lie elsewhere in those same scenes. The chart derives this share and the remaining 9.07% from the two rounded metrics.

<details>
<summary><strong>Ranking and localization across all 100 NW-2 scenes</strong></summary>

| Metric | VISTA | What it measures |
| --- | ---: | --- |
| Spearman ρ | 0.812 | Agreement between scene priority and expert-marked defect area |
| Coverage | 67.56% | Share of all expert-marked pixels covered by prompts |
| Extra-review area | 0.327% | Prompted pixels outside the expert reference, divided by all scene pixels |
| Pixel IoU | 0.613 | Intersection over union of the prompt and expert masks |

</details>

## Transfer to LoveDA

On [LoveDA](https://doi.org/10.5281/zenodo.5706578), we applied the same audit settings to 0.3 m imagery with controlled label errors. Each method selected 505 of 2,522 training scenes for review. VISTA ranked first among the evaluated methods on both **Reach@505** and **Direct hit@505** in all six local-annexation trials.

A separate experiment tested whether the review order helped downstream training. In one trial with 20% whole-instance corruption, we restored the original labels of **all** corrupted pixels in each selected scene. Selecting scenes with VISTA restored **2.86×** as many corrupted pixels as random selection. Validation mIoU reached **46.96%**, compared with **44.79%** after random restoration and **45.40%** with noisy labels.

## Manuscript and data

*VISTA: Visual Instance and Subregion Training-Free Auditing of High-Resolution Remote Sensing Segmentation Annotations*

- **NW-2** is available from the corresponding author upon reasonable request.
- **LoveDA** is available through [Zenodo](https://doi.org/10.5281/zenodo.5706578).
- **Code** is not yet public. To receive release notifications, select **Watch → Custom → Releases** on GitHub.
