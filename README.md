<h1 align="center">RAHF: Reward-Amplified Human Feedback<br>for Closed-Loop Policy Fine-Tuning</h1>

<h3 align="center">NeurIPS 2026</h3>

<p align="center">
  <a href="https://github.com/victorique-de-blois"><b>Haoyuan Cai</b></a>,
  <a href="https://sethzhao506.github.io/"><b>Seth Z. Zhao</b></a>,
  <a href="https://www.linkedin.com/in/jasonszhang/"><b>Jason Zhang</b></a>,
  <a href="https://boleizhou.github.io/"><b>Bolei Zhou</b></a>
  <br>
  Department of Computer Science, University of California, Los Angeles
</p>

<p align="center">
  <a href="https://vail.cs.ucla.edu/rahf/"><b>Project Page</b></a> |
  <a href="https://vail.cs.ucla.edu/assets/projects/rahf/RAHF_Poster.pdf"><b>Poster</b></a> |
  <a href="https://vail.cs.ucla.edu/rahf/#demo-video"><b>Demo Video</b></a> |
  <a href="RAHF_paper.pdf"><b>Paper</b></a>
</p>

<p align="center">
  <a href="https://vail.cs.ucla.edu/rahf/#demo-video"><img src="assets/overview-still.jpg" width="70%" alt="Three BridgeSim driving scenarios. Compare pretrained DrivoR, the Stage 1 policy and the full RAHF policy."></a>
  <br>
  <em>Three BridgeSim driving scenarios: pretrained DrivoR, the Stage 1 policy and the full RAHF policy. Click the image to watch the video on the project page.</em>
</p>

## Summary

**Reward-Amplified Human Feedback (RAHF)** teaches a pretrained policy to recover from its own mistakes with one round of human supervision.

* A human takes over when the policy is about to fail, adding recovery actions to the trajectories the policy can learn from.
* In the second round, a **verifiable reward** scores the improved policy’s proposals and chooses which trajectory to execute. This round runs autonomously.
* A **Policy Adaptation Module (PAM)** learns corrections in a parallel planning branch while keeping the pretrained weights frozen.

On BridgeSim-NavHard, human-guided RAHF raises DrivoR’s driving score from **43.02 to 78.90**. A human monitors **3,000 of the 6,000** closed-loop training samples.

## Motivation

<p align="center"><a href="assets/overview.png"><img src="assets/overview.png" width="70%" alt="A human takes over from the base driving policy. After fine-tuning, a reward selects the best trajectory from the improved policy’s proposals."></a></p>

A driver trained on expert logs sees what to do when the car is in the right lane and facing the right direction. If its own steering drifts, it can reach a state absent from those logs. At that point even its highest-scoring plan may lead to a collision.

A human can show the agent **how to recover** in such a state. Once the policy can propose a recovery, the simulator can cheaply compare its alternatives for safety, comfort and route progress. RAHF uses that division of labor to turn a small set of interventions into a second round of training data.

## Reward-Amplified Human Feedback

**Stage 1 · Human intervention.** The pretrained policy drives under human supervision. At a takeover, we add the human’s trajectory to the policy’s candidate group and score the group with the verifiable reward. Training on these groups gives the policy a wider range of recovery actions.

**Stage 2 · Reward-amplified rollouts.** At each new state, the improved policy proposes several trajectories. The verifiable reward selects the best one to execute. We keep the entire group and its scores for the next update.

<p align="center"><a href="assets/objective.png"><img src="assets/objective.png" width="90%" alt="Groups of candidate trajectories are scored in both stages. Above-average candidates become weighted training targets."></a></p>

**Learning from each group.** Above-average candidates receive positive weights based on their reward advantage. The trajectory loss moves the nearest current proposal toward each target. A second loss teaches the policy’s scorer to estimate the reward for every policy proposal. At test time, the learned scorer chooses the action.

---

**Preserving the pretrained policy.** PAM freezes the perception backbone and original planning head. A trainable copy of the head adds a correction to the original output. Zero-initialized projections let training start from the pretrained behavior.

<p align="center"><a href="assets/pam.png"><img src="assets/pam.png" width="78%" alt="The frozen perception backbone supplies features to a frozen planning head and to a parallel, trainable residual branch."></a></p>

## Experiment

**Closed-loop driving.** We evaluate on 421 held-out BridgeSim-NavHard scenarios. Each fine-tuned model uses the same DrivoR checkpoint and 6,000 closed-loop samples. Driving Score measures route completion together with safety and driving quality.

<div align="center">

| Policy | Teacher | Driving Score ↑ |
|:--|:--|--:|
| DrivoR (pretrained) | — | 43.02 |
| PVP | Human | 64.04 |
| AWR | Human | 65.34 |
| **RAHF** | Human | **78.90** |

</div>

**How much supervision is needed?** RAHF requires about 830 takeover steps during 3,000 monitored steps. PVP uses about 1,290 takeover steps during 6,000 monitored steps. With only Stage 1, RAHF scores 58.31. Applying Stage 2 directly to the pretrained model gives 45.51.

**Zero-shot transfer.** On hard HUGSIM scenes, the pretrained policy scores 19.4 and RAHF scores **30.3** on the HD-Score metric, after training only in BridgeSim. The right panel shows the policies approaching the same vehicle in HUGSIM.

<p align="center"><a href="assets/qualitative.png"><img src="assets/qualitative.png" width="90%" alt="Left, RAHF steers around a truck in MetaDrive. Right, in HUGSIM the pretrained policy collides at four seconds while RAHF passes on the left."></a></p>

**Robotic manipulation.** On RoboSuite Table Wiping, each learned method trains on 5,000 samples. Across 100 evaluation episodes, RAHF succeeds in **93%**, compared with **81%** for reward-weighted regression (RWR) and **79%** for advantage-weighted regression (AWR).

## Related Works from Us

* **[Predictive Preference Learning (NeurIPS 2025)](https://metadriverse.github.io/ppl/)** uses predicted trajectories to help a human anticipate failures and to teach the policy from takeovers.
* **[Adaptive Intervention Mechanism (ICML 2025)](https://metadriverse.github.io/aim/)** learns when a robot should ask a human to take over.
* **[BridgeSim (CoRL 2026)](https://vail-ucla.github.io/BridgeSim/)** reconstructs logged driving scenarios for closed-loop evaluation. RAHF collects its driving rollouts there.

## Reference

**RAHF: Reward-Amplified Human Feedback for Closed-Loop Policy Fine-Tuning (NeurIPS 2026)**

```bibtex
@inproceedings{cai2026rahf,
  title     = {{RAHF}: Reward-Amplified Human Feedback for Closed-Loop Policy Fine-Tuning},
  author    = {Cai, Haoyuan and Zhao, Seth Z. and Zhang, Jason and Zhou, Bolei},
  booktitle = {Advances in Neural Information Processing Systems},
  year      = {2026}
}
```
