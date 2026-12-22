# Phase 1 — Experimental methodology

## Objective
Reproduce a diffusion-based motion-planning baseline, quantify open-loop imitation error, and explore whether low prediction error corresponds to safe closed-loop behavior.

## Provenance and dataset
The experiment used the upstream [Diffusion Planner](https://github.com/ZhengYinan-AIR/Diffusion-Planner) training and planning code, adapted for the Kaggle environment. The original source is not copied into this repository because its `setup.py` reports conflicting MIT and non-commercial license metadata.

Data: **nuPlan Mini**. Our custom experiment processed 20,000 training scenarios using 30 eligible training log databases (two batches of 15) and 2,000 validation scenarios from five separate held-out logs. This is not an official nuPlan benchmark split. Scenario arrays were produced using upstream data preprocessing.

Each example includes 2 seconds of past observations (21 time steps including current) and 8 seconds of future targets (80 time steps at 10 Hz). Representations are expressed relative to the ego vehicle for learning, with mapped lane and route features and surrounding-agent state histories.

## Architecture and objective
The original baseline uses a scene encoder and a conditional diffusion Transformer trajectory decoder. The run used 192-dimensional hidden representations, six attention heads, three encoder layers, three decoder layers, and 6,042,628 trainable parameters. The denoising target was the clean trajectory (`x_start` mode). Training jointly predicted the ego trajectory and up to 10 neighboring agents' futures.

The training objective compares the model's denoised trajectory predictions against demonstrated future trajectories, masking invalid neighbor trajectories. A detailed conceptual formulation appears in [mathematical_formulation.md](mathematical_formulation.md).

## Training setup
- Platform: Kaggle with two NVIDIA Tesla T4 GPUs.
- PyTorch distributed data parallel; global batch size 64.
- AdamW optimizer; initial learning rate 0.0005.
- 100 epochs and approximately 31,200 optimizer updates.
- Exponential moving average (EMA) model parameters used for validation.
- Training losses are reported at recorded checkpoint epochs in [training_loss.csv](../results/training_loss.csv).

The initial training run and the subsequent resume were part of the same 100-epoch experiment.

## Open-loop evaluation
Evaluate the EMA checkpoint against the 2,000 custom held-out scenarios, comparing predicted ego `(x,y)` to demonstration positions for each of the 80 future steps.

- **ADE:** mean Euclidean position error across the trajectory.
- **FDE:** Euclidean position error at the final step.

Validation results at epochs 5 and 100 are in [validation_metrics.csv](../results/validation_metrics.csv). These errors do not directly measure collisions, road departures, or real-world driving quality.

## Closed-loop pilot
The same trained checkpoint was integrated into nuPlan's closed-loop simulation with **non-reactive agents**, in which the ego follows generated plans and other traffic behavior does not react to the ego. The preliminary experiments included one stationary scenario and one traversing-intersection scenario.

Both simulation runners completed. The stationary scenario passed the normalized safety/compliance metrics inspected. In the intersection scenario, at-fault collision and time-to-collision metrics failed; thus the reported aggregate score was zero. See [closed_loop_metrics.csv](../results/closed_loop_metrics.csv). Only two scenarios were simulated for this pilot comparison—results are not a representative benchmark.

## Reproducibility caveats
The GitHub repository is initially a **research record**, not a self-contained runnable version of the upstream project. The underlying nuPlan files, original project source, and model weights are excluded pending clarification of redistribution permissions. The original checkpoint and training configuration were preserved separately by the experimenter. We have not established numerical comparability to the publication's reported benchmark.

## Limitations and future tests
The dataset is relatively small, the custom validation distribution is limited, and only two pilot closed-loop scenarios were tested. A single failed intersection identifies a case requiring investigation, not a proven causal mechanism.

Next: more scenarios, per-step collision inspection, systematic failure taxonomy, and controlled comparisons with potential safety-aware guidance.
