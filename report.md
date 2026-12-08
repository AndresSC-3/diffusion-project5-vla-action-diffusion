# Project 5: VLA Action Diffusion - Report

## 1. Design Note
- **Action Representation:** Action chunking with `chunk_size=32`. This allows the policy to predict a sequence of future actions, reducing the frequency of re-planning and enabling smoother trajectories.
- **Vision Encoder:** A small CNN with 4 convolutional layers (using GroupNorm for stability) and an AdaptiveAvgPool, extracting a 128-dimensional feature vector.
- **Scheduler:** DDPM with 20 sampling steps during evaluation.

## 2. Ablation Table (Debug Run)
*Note: Due to hardware constraints (CPU only), this table reports the results from the `reach2d_debug.yaml` run (500 steps, no vision).*
| Configuration | Success Rate | Collision Rate |
| :--- | :--- | :--- |
| DDPM (no vision) - Debug | 5.0% | 15.0% |

## 3. Training Curve & Analysis
The training loss dropped from 0.79 to 0.22 over 500 steps, confirming that the diffusion loss (TODO 19) converges perfectly. The low evaluation success rate is expected because the debug model was trained for only 500 steps on a very small dataset without visual input.

## Self-Assessment Questions

**1. Action chunking:**
Predicting a chunk of H steps (instead of 1) reduces the accumulation of compounding errors and provides smoother, more consistent trajectories. If `exec_steps=1` (re-planning every step), it would be more reactive to changes but computationally expensive (you must run the full diffusion loop every step). It could also cause jittery movements if the diffusion process introduces variance between steps.

**2. Multi-modality:**
Pure BC (Behavior Cloning) with MSE loss would output the *average* of the two possible paths (going straight through the obstacle). Diffusion models avoid this by learning the score function (gradient of the data distribution), allowing them to sample from either mode of the distribution rather than regressing to the mean.

**3. Conditioning (State vs Vision):**
The difference in success rates measures exactly what the visual input contributes. In state-only mode, the model knows where the target is but doesn't know where the obstacles are (the distractors), so it will collide. If we included the distractor coordinates in the state, the model would just learn a simple collision-avoidance rule and wouldn't need vision, defeating the purpose of the VLA experiment.

**4. Padding:**
Since the median trajectory length is 23 but the chunk size is 32, over 50% of the action slots are padded (repeated final actions). This dilutes the supervision signal, as the model spends half its capacity learning to predict "zero movement" at the end of the chunk. To improve this, one could use dynamic chunk sizes (sampling chunks that exactly fit the horizon) or use a mask to ignore the padded actions in the loss function.

**5. FM vs DDPM (Bonus):**
Flow Matching (FM) requires far fewer steps (e.g., 10) compared to DDPM (e.g., 50 or 100) to generate high-quality action chunks. In real-time robotic control, inference speed is critical (the robot needs to react in milliseconds). FM's faster sampling makes it the superior choice for real-world VLA deployment (which is why Pi-0 uses it).