---
layout: archive
title: "Garden"
permalink: /Garden/
author_profile: true
redirect_from:
  - /Garden
---

## Diffusion Models

### Score-Based Generative Modeling through Stochastic Differential Equations

**Yang Song, Jascha Sohl-Dickstein, Diederik P. Kingma, Abhishek Kumar, Stefano Ermon, and Ben Poole. ICLR 2021 (Oral).**

[Paper](https://arxiv.org/abs/2011.13456) · [PDF](https://arxiv.org/pdf/2011.13456)

A continuous-time framework that unifies score-based generative models and diffusion probabilistic models. A forward stochastic differential equation (SDE) gradually adds noise to data; a reverse-time SDE generates samples using a learned score, the gradient of the log density of the noisy data distribution. The paper also introduces predictor-corrector sampling and a probability flow ODE with the same time-dependent marginal distributions, enabling likelihood computation.
