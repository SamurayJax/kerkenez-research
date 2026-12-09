# Kerkenez — research notes

Kerkenez is a simulation project where a reinforcement learning (RL) policy learns to fly a small quadrotor (Crazyflie-class, `cf2x` parameters from gym-pybullet-drones) to a target in wind, sensor noise and vehicle variation. This repository is the public summary of the research: what I tried, what worked, what did not, and what I want to study next. The simulator and training code are kept in a private repository for now.

Author: Recep Efe Çakan (12th-grade student, Bursa, Türkiye). Built together with AI coding assistants; see [How this project is built](#how-this-project-is-built).

> **Status (December 2026):** active development. All results below are preliminary: most comparisons use 5 training seeds on one machine.

## The question

Can a second AI that searches for the pilot's weaknesses make the pilot more robust, and why?

In Kerkenez this second AI is called **Puhu**. It generates difficult flight scenarios for the current pilot. Each scenario is only accepted if a model-based oracle (**Kâhin**, an MPC controller with access to the true state) can still solve it. Puhu therefore looks for scenarios that are *hard but solvable*, not impossible ones.

## Setup

- **Simulator:** rigid-body quadrotor physics (RK4), CTBR inner loop and motor mixer, written for this project and checked against MuJoCo.
- **Levels:** Z0 (calm), Z1 (constant hidden wind, sensor and gyro noise, starts up to 3 m away), Z2a (Z1 plus Ornstein–Uhlenbeck wind gusts and per-episode vehicle variation).
- **Learning:** PPO (Stable-Baselines3), 5 seeds per arm, paired seeds across arms.
- **Pass rule (rule 2):** Z2a ≥ 2850/3000 successes with ≤ 30 crashes, and Z1 and Z0 ≥ 980/1000, on held-out scenario sets. An arm "passes" when at least 4 of its 5 seeds pass.
- **Stress test:** a separate ×1.5 Z2a set (wind, gusts, vehicle variation and motor delay all scaled by 1.5).
- **Method rules:** success criteria and comparisons are fixed before results are seen; a hidden final exam is never used for development; a recipe counts only if it holds on two different machines.

## Components

| Component | What it does |
|---|---|
| Puhu v1 | MAP-Elites search for scenarios where the pilot fails but Kâhin succeeds; 174 verified scenarios in 105 cells. 20% of training episodes are drawn from this pool. |
| Puhu v2 | Hunts for new hard scenarios during training against the current policy; sampling weighted by learnability p(1−p). |
| Puhu v3 | Gradually widens the difficulty scale from 1.0× to 1.7×. |
| Puhu v4 | Adds a failure-type quota: the pool is balanced across failure types (gust exit, speed violation, ground dive, lateral drift, overshoot, not catching up, crash) according to the pilot's measured failure profile. |
| Kâhin v2 | Sampling MPC oracle used as the judge. On the ×1.5 stress set it solves 991/1000 scenarios (v1: 827). |
| Point of no return (T\*) | For a failed flight, control is handed to Kâhin at different moments to find the last moment the flight was still recoverable. Produces failure types and corrective (DAgger-style) data without a human expert. |
| GPU engine | A PyTorch re-implementation of the simulator and PPO. On one RTX 3060: ~691k environment steps/s with 4,096 drones and ~1.0M steps/s with 16,384 drones; 10M training steps in ~3.3 min (CPU reference: ~95 min for five seeds). |

## Findings so far

| Finding | Evidence | Confidence |
|---|---|---|
| Training with Puhu helps | Puhu v1 arm passed rule 2 with 4/5 seeds; the same recipe without Puhu passed with 1/5 (same machine, paired seeds). Puhu v2 also reached 4/5. | Preliminary: 5 seeds, one machine. Two-machine check in progress. |
| A bigger network is not simply better | 2×512 beat 2×256 at its peak and on the stress set (716 vs 695), but collapsed harder after the peak (0/5 seeds passed rule 2). | Medium: one comparison, 5 seeds. |
| Learned search vs. simple search | A non-learned local search found more failing scenarios per rollout (31.6% vs 14.6%) but they were clustered; after removing near-duplicates the pool had 41 scenarios in 31 cells (Puhu v1: 174 in 105). | Training comparison still running. |
| The mix of easy and hard scenarios matters | Neither only easy nor only hard training reached the target; the proportion mattered. | Qualitative observation across runs. |
| A better judge matters | Kâhin v2 turned 164 stress scenarios that v1 could not solve into solvable ones without losing any. | Measured on 1000 paired scenarios. |

Negative results and failed recipes are kept in the project log and will be published here as the work matures.

## Related work

- Unsupervised environment design and adversarial curricula (PAIRED and follow-ups); adversarial environment generation for multi-agent RL ([arXiv 2509.03771](https://arxiv.org/abs/2509.03771)).
- Robust adversarial RL for drones under disturbances (REFORMA).
- Sampling for learnability, p(1−p) ([Rutherford et al., NeurIPS 2024](https://arxiv.org/abs/2408.15099)). Puhu v2 uses the same weighting.
- Quality-diversity (MAP-Elites) search for failure scenarios ([Fontaine & Nikolaidis](https://arxiv.org/abs/2012.04283)).
- Failure prediction and expert takeover at a "point of no return" ([FIRE](https://arxiv.org/abs/2007.00245)); DAgger.

What may be new here is the combination: an oracle-verified "hard but solvable" adversary, a curriculum balanced by failure type, and an automatic point-of-no-return analysis without a human expert.

## Open questions

1. How much does Puhu improve success, stress score and crashes, with confidence intervals over 10 seeds?
2. Why does it help? Which failure types drop, and does the point of no return move later?
3. Where is the limit? As Puhu's share (0–40%) and difficulty (1.0×–1.7×) increase, when does learning stall or forget the easy levels? Expected: an inverted-U curve.

## How this project is built

The goals, research questions, experiment design and decisions are mine. Most of the code is written by AI assistants under my direction: Claude writes the simulator, training and analysis tools; Codex writes the dashboards; each reviews the other. They also act as mentors, explaining concepts and criticizing my ideas. I study Python and read the code so I can understand and check what they write. Every file's author is recorded in the project's contribution log.

## Contact

Recep Efe Çakan · recepcakan773@gmail.com · GitHub: [SamurayJax](https://github.com/SamurayJax)
