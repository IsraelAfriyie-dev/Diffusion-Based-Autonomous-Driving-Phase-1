# Diffusion-Based Autonomous Driving — Phase 1

**Author:** Israel Afriyie

## Overview

This repository documents a research reproduction and initial evaluation of a diffusion-based autonomous vehicle motion planner using the nuPlan dataset. It builds upon **Diffusion-Based Planning for Autonomous Driving with Flexible Guidance** (ICLR 2025) by Zheng Yinan and collaborators.

Phase 1 covers data preprocessing, distributed training, open-loop trajectory evaluation and a small number of closed-loop simulations. This is an experimental baseline, **not** a validated production driving system.

> **Code and data notice:** The original project's `setup.py` contains conflicting licensing metadata (`license="MIT"` and a non-commercial classifier), and no standalone LICENSE file was identified in the repository root. This repository does not redistribute the original source, nuPlan datasets or model checkpoints pending clarification of applicable terms.

## Demonstrations

Both animations show the epoch-100 model. Click either one to open the full-resolution MP4.

### Open-loop evaluation (scenario 857)

The planner's predicted trajectory compared against the recorded human expert, with speed, position error and acceleration over the 8 s horizon. For this scenario, ADE is 1.79 m and FDE is 5.27 m.

[![Open-loop evaluation, scenario 857](media/open_loop_scenario_857.gif)](media/open_loop_scenario_857.mp4)

### Closed-loop pilot (traversing intersection)

The planner driving in nuPlan's closed-loop non-reactive setting, showing executed and planned trajectories. As reported under [Closed-loop pilot evaluation](#closed-loop-pilot-evaluation), this scenario **failed the at-fault collision and time-to-collision metrics**.

[![Closed-loop pilot, traversing intersection](media/closed_loop_intersection.gif)](media/closed_loop_intersection.mp4)

## Baseline architecture

A scene encoder conditions a diffusion Transformer trajectory decoder. The reproduced configuration used:

| Parameter | Value |
|---|---:|
| Trainable parameters | 6,042,628 |
| Hidden dimension | 192 |
| Attention heads | 6 |
| Encoder depth / decoder depth | 3 / 3 |
| Past observation horizon | 2 s |
| Future planning horizon | 8 s (80 steps) |
| Predicted neighboring agents | 10 |

## Training

The experiments used a **custom subset** of nuPlan Mini, with 20,000 training scenarios and 2,000 validation scenarios derived from different driving logs. This is **not** the official nuPlan benchmark split.

| Setting | Value |
|---|---|
| Compute | Kaggle, 2 NVIDIA Tesla T4 GPUs |
| Framework | PyTorch |
| Learning method | Supervised imitation learning |
| Optimizer | AdamW |
| Global batch size | 64 |
| Learning rate | 0.0005 |
| Epochs / updates | 100 / 31,200 |

### Training loss

| Epoch | Loss |
|---:|---:|
| 1 | 2.0549 |
| 5 | 0.4603 |
| 10 | 0.2777 |
| 20 | 0.1815 |
| 40 | 0.1192 |
| 60 | 0.0914 |
| 80 | 0.0748 |
| 100 | 0.0659 |

The observed training loss decreased by approximately **96.79%** from epoch 1 to epoch 100.

## Open-loop results

| Metric | Epoch 5 | Epoch 100 |
|---|---:|---:|
| Mean ADE (m) | 8.4528 | 4.6941 |
| Mean FDE (m) | 16.7356 | 10.1018 |
| Median ADE (m) | 4.5818 | 1.7903 |
| Median FDE (m) | 8.8063 | 4.1266 |

ADE is average displacement error and FDE is final displacement error. These numbers describe trajectory imitation on our custom 2,000-scenario holdout, **not** closed-loop safety.

## Closed-loop pilot evaluation

Initial simulations used nuPlan's **closed-loop non-reactive agent** setting:

- **Stationary scenario:** The normalized metrics reported compliance on the tested route and safety indicators.
- **Traversing-intersection scenario:** The simulation executed successfully and reported progress, comfort, speed-limit and drivable-area compliance, but **failed the at-fault collision and time-to-collision metrics**, resulting in an overall score of **0**.

Only these two pilot scenarios are summarized here. They are insufficient for broader safety or performance claims.

## Reproduction and provenance

The experiments used the authors' implementation with local compatibility changes for the Kaggle runtime, including training arguments, distributed training, checkpoint loading and simulation execution. A complete clean-room reproduction or one-command setup is **not yet available** in this repository.

The original implementation must be obtained separately from its maintainers, subject to their terms:

- [Original Diffusion Planner implementation](https://github.com/ZhengYinan-AIR/Diffusion-Planner)
- [Diffusion-Based Planning for Autonomous Driving with Flexible Guidance](https://arxiv.org/abs/2501.15564)
- [nuPlan dataset](https://www.nuscenes.org/nuplan)

## Next steps

The next research phase will evaluate additional scenarios, inspect collision failures, and investigate collision-risk and uncertainty-aware guidance. All such extensions are future work; they are **not** claimed as implemented in Phase 1.
