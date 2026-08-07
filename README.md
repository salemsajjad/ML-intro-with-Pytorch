[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salemsajjad/ml-intro-with-pytorch/blob/main/01_what_is_a_neuron/01_What_is_a_neuron.ipynb)

# ML intro with Pytorch

A series of short, from-scratch machine learning notebooks. Each episode adds
exactly one idea and measures exactly one number, from a single artificial
neuron up to transfer learning with ResNet18.

Every notebook opens directly in Google Colab, free GPU included. No setup
needed.

## Episodes

| # | Title | Notebook | Video |
|---|---|---|---|
| 1 | What is a neuron, really? | [01_what_is_a_neuron](01_what_is_a_neuron/01_What_is_a_neuron.ipynb) | coming soon |
| 2 | Why a single neuron can't learn XOR | coming soon | coming soon |
| 3 | Why we need the sigmoid | coming soon | coming soon |
| 4 | Training a neuron from scratch | coming soon | coming soon |
| 5 | What learning rate actually does | coming soon | coming soon |
| 6 | One hidden layer changes everything | coming soon | coming soon |
| 7 | Digit recognition with 2,410 parameters | coming soon | coming soon |
| 8 | What does the network actually see? | coming soon | coming soon |
| 9 | Your first PyTorch model | coming soon | coming soon |
| 10 | Convolution, built by hand | coming soon | coming soon |
| 11 | From 50% to 69%: the CNN | coming soon | coming soon |
| 12 | Transfer learning: less data, better results | coming soon | coming soon |

New folders are added as each episode is finished and recorded.

## The scoreboard

The thread running through the whole series: the same handful of datasets,
attacked with progressively more powerful tools.

| model | task | result |
|---|---|---|
| one neuron | picnic decision | works |
| one neuron | XOR | fails |
| two-layer network | XOR | works |
| small dense network | handwritten digits (8x8) | ~98% |
| same architecture | CIFAR-10 | ~50% |
| CNN from scratch | CIFAR-10 | ~69% |
| pretrained ResNet18, fine-tuned | CIFAR-10 (1/10 the data) | ~87% |

## Credit

The notebooks in this repository are adapted from the **IntroAI** course by
Dr. Ali Sharifi-Zarchi, Sharif University of Technology
([original repository](https://github.com/SharifiZarchi/IntroAI), released
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Code has
been rewritten, restructured, and extended for video narration; explanatory
text and framing are original to this series.

## About

Made by [Sajjad Salem](https://github.com/salemsajjad) — machine learning
engineer working on computer vision and autonomous systems.