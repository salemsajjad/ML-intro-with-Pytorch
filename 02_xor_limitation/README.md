# Episode 2 — Why a single neuron can't learn XOR

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salemsajjad/ML-intro-with-Pytorch/blob/main/02_xor_limitation/02_Why_XOR_fails.ipynb)

Part of the [ML intro with PyTorch](../README.md) series.

## What's in this notebook

Picks up the challenge left open at the end of episode 1. Brute-forces
thousands of weight/bias combinations for the XOR problem and shows the
best any single neuron ever reaches is 3 out of 4 cases, then proves why:
XOR is not linearly separable, so no straight line (which is all a single
neuron can draw) can solve it. Ends by overlaying every "3 out of 4" line
found during the search, showing the gap none of them can cross.

**Result:** confirmed by exhaustive search over 9,261 weight/bias
combinations: 3/4 is the ceiling for a single neuron on XOR. Sets up
episode 3, where a hidden layer breaks through it.

## Files

- `02_Why_XOR_fails.ipynb` — the notebook (open in Colab above)
- `02_script_Why_XOR_fails.md` — recording script / narration notes

## Credit

Adapted from the **IntroAI** course by Dr. Ali Sharifi-Zarchi, Sharif
University of Technology
([original repository](https://github.com/SharifiZarchi/IntroAI), CC BY 4.0).
Code rewritten and restructured for video narration.
