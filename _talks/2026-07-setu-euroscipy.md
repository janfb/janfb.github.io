---
title: "setu: Bridging Simulators to Probabilistic Programming in JAX"
date: 2026-07-21
venue: EuroSciPy 2026
event_url: https://pretalx.com/euroscipy-2026/talk/QJRACH/
coauthors: Seth Axen
type: conference
---

EuroSciPy 2026 talk (jointly with Seth Axen) introducing `setu`, a JAX-native package that turns a simulator without a tractable likelihood into one you can use inside a probabilistic programming language. `setu` trains a neural network on simulated data to learn a surrogate likelihood and exports it to PyMC or NumPyro, so the simulator can become one part of a larger Bayesian model. Follows up on our 2025 talk on combining `sbi` and Pyro.

- **Code**: [aai-institute/setu](https://github.com/aai-institute/setu) (`pip install setu-sbi`)
- **Conference page**: [EuroSciPy 2026 talk](https://pretalx.com/euroscipy-2026/talk/QJRACH/)
