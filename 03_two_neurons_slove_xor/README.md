# Episode 3 — Two neurons solve what one could not

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salemsajjad/ML-intro-with-Pytorch/blob/main/03_two_neurons_slove_xor/03_Two_neurons_solve_XOR.ipynb)

Part of the [ML intro with PyTorch](../README.md) series.

## What's in this notebook

Solves the XOR problem that episode 2 proved impossible for one neuron, by
splitting it into two simple questions (OR and NAND) and combining the
answers with a third neuron (AND). All weights are written by hand, no
training involved.

Two plots carry the explanation: the two layer-1 lines cutting a strip out
of the input square, and then the same four cases redrawn the way layer 2
sees them, where both positive cases land on the same spot and one straight
line is suddenly enough.

**Result:** 4 / 4 on XOR with two layers. The takeaway is that layer 1 does
not classify anything, it moves the points somewhere a straight line works.

Ends on the open problem: every weight here was hand-picked, which does not
scale, and the step-function neuron cannot be trained. That sets up
episode 4.

## Files

- `03_Two_neurons_solve_XOR.ipynb` — the notebook (open in Colab above)
- `03_script_Two_neurons_solve_XOR.md` — recording script / narration notes

## Credit

Adapted from the **IntroAI** course by Dr. Ali Sharifi-Zarchi, Sharif
University of Technology
([original repository](https://github.com/SharifiZarchi/IntroAI), CC BY 4.0).
Code rewritten and restructured for video narration.
