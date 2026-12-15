# Derek Qi

Computer Science and Technology undergraduate at Liaoning Normal University · Expected June 2027

[Portfolio](https://derekqi.com/) · [Academic CV](https://derekqi.com/cv/) · [Research](https://derekqi.com/research/) · [Projects](https://derekqi.com/projects/)

**When should a model ask for a second look?** I study how machine learning systems handle unfamiliar data, noisy signals and unreliable examples. My projects range from predicting concrete strength to assessing human movement.

## Current research

[![Undergraduate thesis: in progress](./assets/profile-thesis.svg)](https://derekqi.com/projects/aqa-reference-trust/)

In my [undergraduate thesis](https://derekqi.com/projects/aqa-reference-trust/), I use skeleton sequences to study how the choice of a demonstration affects feedback on squats and sit-to-stand movements. I want to know when a poor reference makes the assessment less reliable. I’ve completed three exploratory rounds: reference comparisons, stress tests and preliminary calibration. Formal evaluation and the web implementation are still in progress.

## Publication

[![Future Internet: published](./assets/profile-paper.svg)](https://doi.org/10.3390/fi18100551)

[Multimodal Counterfactual Fusion with Causality-Guided Contrastive Learning for Noise-Robust Recommendation](https://doi.org/10.3390/fi18100551)

S. Fang, J. Wang, X. Shao, **Derui Qi** and F. Chen · *Future Internet* **18**(10), 551 · 13 October 2026

I publish as **Derui Qi**. My contributions to this paper were validation, investigation, resources, data curation and manuscript review and editing.

## Selected projects

| Project | What I tested or built | Evidence |
| --- | --- | --- |
| [MaterialSense](https://github.com/Derek-Qi/MaterialSense-public) | Do prediction intervals and novelty warnings hold up on concrete data from another source? | [Frozen-model results](https://github.com/Derek-Qi/MaterialSense-public/blob/main/reports/external-exploration/wu2019/README.md) |
| [Respiratory Sound Reliability Lab](https://github.com/Derek-Qi/Intelligent-Auscultation-AI) | Compared two classifiers on patient-separated data under added noise. This is an audio coursework project, not a diagnostic tool. | [Technical report](https://github.com/Derek-Qi/Intelligent-Auscultation-AI/blob/main/research/Technical_Report_EN.md) |
| [FAT12 Disk Lab](https://github.com/Derek-Qi/FAT12-Disk-Lab) | Checked that compaction preserves active files and their metadata on three synthetic disk images. | [Experiment](https://github.com/Derek-Qi/FAT12-Disk-Lab/blob/main/docs/experiments.md) |
| [CPU Scheduling Lab](https://github.com/Derek-Qi/cpu-scheduling-lab) | Compared fixed priority and round robin on identical workloads in a Python simulator. The traces measure ticks, not hardware latency. | [Case study](https://github.com/Derek-Qi/cpu-scheduling-lab/blob/main/CASE-STUDY.md) |
| [Assistive Vision Glasses](https://derekqi.com/projects/zhixing-jingling/) | Assembled electronics, flashed firmware and helped integrate a team prototype. We demonstrated it mainly with recorded video. | [Prototype](https://derekqi.com/projects/zhixing-jingling/) |

### A failure worth inspecting

In MaterialSense, a frozen model predicted **40.5 MPa** for a concrete mix whose reported 14-day mean was **61.5 MPa**. The input-distance check raised no warning. Across seven mixes at five ages, the model underpredicted all 35 reported means. Its conformalized quantile regression intervals contained just 11 of them.

The sources may differ in how they measured strength. This [cross-source comparison](https://github.com/Derek-Qi/MaterialSense-public/blob/main/reports/external-exploration/wu2019/README.md) is exploratory, not validation for engineering design. It’s why I check what happens when a warning stays silent.
