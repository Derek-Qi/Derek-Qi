<img src="./assets/derekqi-animated.gif" alt="Derek Qi — research and engineering. Exploring data, building tools, and testing ideas." width="100%" />

# Derek Qi

Computer Science undergraduate at Liaoning Normal University  
[Personal website](https://derekqi.com/) · [Projects](https://derekqi.com/projects/) · [CV](https://derekqi.com/cv/)

I explore how data, learning systems, and physical prototypes can help people understand and solve practical problems. I care about evaluation, failure cases, and the limits of what a system can actually do.

```python
research_interests = {
    "learning": ["scientific data", "robustness", "uncertainty"],
    "interaction": ["assistive technology", "human-centered systems"],
    "practice": "build, evaluate, and document"
}
```

<img src="./assets/research-to-systems.gif" alt="Research process: explore, build, evaluate, and refine." width="100%" />

## Selected publication

[Multimodal Counterfactual Fusion with Causality-Guided Contrastive Learning for Noise-Robust Recommendation](https://doi.org/10.3390/fi18100551) · *Future Internet*, 2026

Fourth author, published as **Derui Qi**. The author statement credits me with validation, investigation, resources, data curation, and writing—review and editing. My work included preparing data and features for four Amazon datasets, running five-seed experiments and statistical tests, compiling results, and reviewing the manuscript. [Research details](https://derekqi.com/research/)

## Selected work

### [MaterialSense](https://github.com/Derek-Qi/MaterialSense-public)

**Scientific data · machine learning · uncertainty**

A research and educational project predicting concrete compressive strength from mixture ingredients and curing age.

[<img src="https://raw.githubusercontent.com/Derek-Qi/MaterialSense-public/main/reports/explorer-desktop.png" alt="MaterialSense explorer interface" width="720" />](https://github.com/Derek-Qi/MaterialSense-public)

Using the UCI Concrete dataset (1,030 observations), the evaluation groups repeated mixture formulations. Across ten recorded grouped resplits, MAE was **4.157 ± 0.609 MPa** and RMSE **5.641 ± 0.788 MPa**; these are split-to-split variations, not confidence intervals or independent material experiments.

Prediction intervals, novelty warnings, ablations and failure cases are documented. Cross-source assessment is exploratory; the project is **not validated for engineering design**.

### [Respiratory Sound Reliability Lab](https://github.com/Derek-Qi/Intelligent-Auscultation-AI)

**Audio machine learning · robustness · evaluation**

A coursework project comparing respiratory-sound models and review strategies under noise. The repository includes a local interactive demo, evaluation results, and technical documentation. Its output describes acoustic events and is intended for research and education, not diagnosis.

### [FAT12 Disk Lab](https://github.com/Derek-Qi/FAT12-Disk-Lab)

**File systems · software engineering · reproducible experiments**

A local FAT12 disk-image workbench for inspecting allocation, previewing compaction, and applying plans. Its documented checks cover preservation of active file contents and directory metadata. Fixed-seed experiments and interoperability checks are documented in the repository. The project is educational software, not a production filesystem driver.

### [CPU Scheduling Lab](https://github.com/Derek-Qi/cpu-scheduling-lab)

**Operating systems · scheduling · simulation**

A standalone Python model compares preemptive fixed-priority scheduling with round robin using reproducible workloads. Traces and metrics describe simulated behavior in ticks; they do not establish real-time kernel correctness or hardware latency.

### [Assistive Vision Glasses](https://derekqi.com/projects/zhixing-jingling/)

**Assistive interaction · hardware prototyping · team project**

A student team prototype exploring navigation prompts and object finding for people with visual impairments.

[<img src="./assets/assistive-glasses-assembly.webp" alt="Electronics assembled for the assistive glasses prototype" width="720" />](https://derekqi.com/projects/zhixing-jingling/)

I assembled and soldered the electronics, flashed firmware, and worked on software–hardware integration. The team demonstrated core functions mainly with recorded-video input; field navigation performance has not been established. [Explore the project case study](https://derekqi.com/projects/zhixing-jingling/)

## What I am exploring

- **Reliable learning:** grouped evaluation, uncertainty and model behavior under distribution shift
- **Scientific data:** machine learning for materials and physical measurements
- **Human-centered systems:** accessible interaction and assistive prototypes
- **Human motion:** temporal pose representations and action quality assessment *(exploratory)*

I value reproducible work, clear attribution, and honest limits. The links above provide the evidence and scope behind each project.
