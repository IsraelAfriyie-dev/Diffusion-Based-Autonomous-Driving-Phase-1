# Mathematical formulation — Phase 1

This document explains the main mathematical ideas of the **original diffusion-based planning baseline**. It is a conceptual account of the training experiment, not a claim of a newly derived diffusion algorithm.

## 1. Conditional driving trajectories
Let $`c`$ represent context: the ego vehicle's past motion, other road users' history, road geometry and route information. A planning trajectory consists of future positions and orientation representations for the ego vehicle and selected nearby agents.

The goal is to learn a conditional distribution over plausible future trajectories:

```math
p_\theta(X_{\mathrm{future}}\mid c)
```

A distribution can represent multiple maneuvers consistent with a road scene, unlike a single deterministic regressor.

## 2. Forward noise process
The diffusion training process perturbs a clean expert trajectory $`x_0`$ using Gaussian noise $`\epsilon`$ at a sampled noise level $`t`$:

```math
x_t = \alpha(t)x_0 + \sigma(t)\epsilon,\qquad \epsilon\sim\mathcal{N}(0,I)
```

At high noise, the model must recover more of the driving structure from context. The upstream training routine samples diffusion noise levels and constructs noisy trajectories; observed current states can remain unnoised as conditioning information.

## 3. Denoising network
The conditional Diffusion Transformer predicts a clean future trajectory from the noisy trajectory, diffusion time and encoded driving context:

```math
\hat{x}_0=f_\theta(x_t,t,c)
```

Our run used the upstream `x_start` prediction mode, which minimizes an error between $`\hat{x}_0`$ and the expert target $`x_0`$. This is distinct from epsilon-prediction variants.

## 4. Supervised imitation loss
Conceptually, with ego trajectory $`E`$, neighbor trajectories $`N_i`$, and validity mask $`m_i`$, the loss is of the form:

```math
\begin{aligned}
\mathcal{L} &= \lambda_{\mathrm{ego}}\mathcal{L}_{\mathrm{ego}}+\mathcal{L}_{\mathrm{neighbors}} \\
\mathcal{L}_{\mathrm{ego}} &= \operatorname{mean}\!\left(\lVert\hat E-E\rVert_2^2\right) \\
\mathcal{L}_{\mathrm{neighbors}} &= \operatorname{masked\_mean}_i\!\left(\lVert\hat N_i-N_i\rVert_2^2\right)
\end{aligned}
```

The experiment used `alpha_planning_loss = 1` for the ego planning term. The exact axes of averaging and the masking/normalization implementation are defined by the original authors' code. This formulation is explanatory rather than an exact line-by-line reproduction.

## 5. Self-attention
Transformer attention computes relationships among feature tokens:

```math
\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^{\mathsf T}}{\sqrt{d_k}}\right)V
```

Here $`Q`$, $`K`$, and $`V`$ are learned projections of input features. Context-conditioned attention helps combine information about surrounding vehicles, map features and planned trajectories. An attention weight by itself is **not** a calibrated collision-risk probability.

## 6. Normalization
Each applicable continuous feature is normalized using the upstream configuration's feature-wise means and standard deviations:

```math
z=\frac{x-\mu}{\sigma}
```

Generated positions must be interpreted in the correctly restored physical coordinate frame when evaluating errors in meters.

## 7. Evaluation measures
For an ego trajectory with $`T = 80`$ predicted future positions, ground truth $`p_t`$, and estimate $`\hat{p}_t`$:

```math
\begin{aligned}
\mathrm{ADE} &= \frac{1}{T}\sum_{t=1}^{T}\lVert\hat p_t-p_t\rVert_2 \\
\mathrm{FDE} &= \lVert\hat p_T-p_T\rVert_2
\end{aligned}
```

The results summarize these per-scenario quantities across the held-out dataset. The epoch-100 mean ADE was **4.6941 m** and mean FDE was **10.1018 m**.

## 8. Why closed-loop testing matters
Open-loop prediction assumes recorded historical inputs. In closed-loop execution, the vehicle's actions influence its subsequent observations. Small prediction or tracking errors can accumulate, so open-loop displacement metrics alone cannot establish safety. In the pilot intersection simulation, collision and time-to-collision indicators failed despite several other metrics passing.

## 9. Future extensions (not yet implemented)
Possible directions include collision-risk guidance, time-to-collision penalties, road-boundary constraints, or uncertainty-aware trajectory selection. These are **proposals for Phase 2**, not components of the Phase 1 training objective.
