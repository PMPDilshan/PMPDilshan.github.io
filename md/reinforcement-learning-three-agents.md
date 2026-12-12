*Originally published on [Medium](https://medium.com/@pmpdilshan/i-built-three-reinforcement-learning-agents-the-improved-ones-lost-9be147431c34).*

![Smoothed learning curves for REINFORCE, REINFORCE with baseline and A3C](https://miro.medium.com/v2/resize:fit:1400/1*Di98ffe6Zk2ZiYddd-XcgA.png)

Most reinforcement learning tutorials present algorithms in a clean progression: REINFORCE, then REINFORCE with a baseline, then actor-critic methods like A3C. Each is framed as strictly better than the last, backed by a proof that the baseline doesn't bias the gradient and only reduces its variance.

For my Advanced AI module at the University of Moratuwa, I built and trained all three on the same task, with the same network, the same learning rate and the same five random seeds. The theoretically "improved" versions lost to the simple one.

This is what I built, what happened, and why the result says more about experimental design than about any of the three algorithms.

## The task

The environment is **InvertedPendulum-v4**, a continuous-control task from Gymnasium built on MuJoCo. A cart on a track has to balance a pole by applying continuous force left or right. The agent gets +1 reward per timestep the pole stays upright, capped at 1000 steps.

Three algorithms, identical setup:

- **REINFORCE** — Monte Carlo policy gradient with no variance correction
- **REINFORCE with a learned baseline** — a critic head predicts expected return; the policy update uses the advantage instead of the raw return
- **A3C** — four parallel worker processes, each with its own environment, pushing gradients into one shared network with no locking

Each algorithm trained for 5000 episodes on five seeds (1, 2, 3, 5, 8): fifteen full training runs.

## REINFORCE: high variance, high ceiling

![REINFORCE learning curve](https://miro.medium.com/v2/resize:fit:1400/1*3Ektdkdp9BLv6MrkNx0nTg.png)

REINFORCE runs an episode, computes the discounted return at every step and updates the policy using that return directly. Across five seeds the results diverged sharply:

- Best seed: **795.34** mean return over the last 100 episodes
- Worst seed: **203.16**
- Standard deviation across seeds: **280.44**

Same code, same hyperparameters; only the seed changed. One seed also took about 30 minutes to train against 8–15 for the others. A policy that balances well produces longer episodes, which take longer to simulate and backpropagate through, so training time turned out to be a downstream signal of policy quality.

## Adding a baseline: lower variance, lower ceiling

![REINFORCE with baseline learning curve](https://miro.medium.com/v2/resize:fit:1400/1*n2pqSM0FUVs1Muio_ocO7w.png)

The standard fix is a learned baseline: subtract what the model expected to get from that state, leaving the **advantage**. I added a critic head trained with mean squared error against the actual return. A state-dependent baseline is provably unbiased; it should only reduce gradient variance.

- Mean return, last 100 episodes: **25.73**
- Standard deviation across seeds: **1.2**

Variance dropped from 280 to 1.2, exactly as theory predicts. But the mean dropped from 554.65 to 25.73.

The critic shares the policy's tiny learning rate and most of its layers. Early on its value estimates are poor, so the advantage is still noisy, just differently noisy. That appears to damp the larger, riskier updates that let REINFORCE find a good solution on its better seeds. **Reducing variance is not the same as improving performance.**

## Building A3C

![A3C learning curve](https://miro.medium.com/v2/resize:fit:1400/1*U9u6KEQtIPLEgTKOIAWciQ.png)

A3C needed real engineering:

- Four worker processes, each running InvertedPendulum-v4 independently
- One shared network with a shared Adam optimiser whose moment buffers live in shared memory
- 20-step rollouts per update, with an entropy bonus to keep exploration active
- No locking (Hogwild-style updates)

One detail broke on a platform switch: I developed with Python's `fork` start method on Linux, and Windows only supports `spawn`. A one-line fix, and a reminder that multiprocessing code is less portable than it looks.

- Mean return, last 100 episodes: **35.7**
- Standard deviation across seeds: **5.21**

A3C finished all five seeds in under seven minutes combined, against well over an hour for REINFORCE. But part of that speed came from never escaping the low-return range: its episodes stayed short. Fast training here was a symptom, not a win.

## What the numbers actually say

![Per-seed learning curves](https://miro.medium.com/v2/resize:fit:1400/1*FWWCHTmCRrdzriWsHJRsEw.png)

![Raw curves with standard deviation bands](https://miro.medium.com/v2/resize:fit:1400/1*o9A3oFvSIVk2E3jSZ-8DsQ.png)

| Algorithm | Mean return (last 100 ep) | Std across seeds | Best seed | Worst seed |
|---|---|---|---|---|
| REINFORCE | 554.65 | 280.44 | 795.34 | 203.16 |
| REINFORCE + baseline | 25.73 | 1.2 | 27.2 | 24.38 |
| A3C | 35.7 | 5.21 | 41.93 | 28.55 |

Report only the mean and REINFORCE wins. Report only the standard deviation and it loses. Either view alone lets you reach whatever conclusion you wanted going in.

The honest read: REINFORCE's mean is carried by one or two seeds that found a working policy. The baseline and A3C methods reduce variance as designed, but with hyperparameters not tuned per method, that stability cost them the ceiling.

## What I learned

- **Seed count changes conclusions, not just confidence intervals.** A sixth seed could plausibly flip which algorithm looks best on the mean.
- **A shared actor/critic learning rate is a design decision, not a neutral default.** It is the most likely reason both extensions plateaued.
- **Cross-platform multiprocessing bugs appear when you least want them.**
- **Training speed can be a symptom.** Short episodes meant A3C never left the low-return regime.

## What this means

None of this says baselines or actor-critic methods are worse than REINFORCE in general. It says that comparing algorithms on a handful of seeds, with hyperparameters shared rather than tuned per method, gives a fragile comparison. The next experiment is an independently tuned, faster critic learning rate, to see whether the variance reduction can be kept without giving up the returns REINFORCE occasionally reaches.

## Technical details

- **Environment:** InvertedPendulum-v4 (MuJoCo via Gymnasium)
- **Runs:** seeds 1, 2, 3, 5, 8; 5000 episodes per seed per algorithm; 15 runs
- **Network:** shared 16–32 unit MLP trunk (Tanh), identical across methods
- **Optimiser:** Adam/AdamW, learning rate 1e-4, γ = 0.99
- **A3C:** 4 workers, 20-step rollouts, entropy coef 1e-3, value loss coef 0.5, grad-norm clip 40
- **Stack:** Python, PyTorch, Gymnasium, torch.multiprocessing with a shared-memory Adam optimiser

**References:** Williams (1992), *Machine Learning* 8:229–256; Mnih et al. (2016), *Asynchronous Methods for Deep Reinforcement Learning*, ICML; Sutton & Barto (2018), *Reinforcement Learning: An Introduction*, 2nd ed.

---

**Pathum Dilshan** is a Network Planning & Optimization Engineer at Mobitel and an MSc student in Data Science & AI at the University of Moratuwa. This project was part of the module CS5801 Advanced Artificial Intelligence. [More writing →](https://pmpdilshan.github.io/)
