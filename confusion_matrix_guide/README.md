# The confusion matrix, explained with a grain sorter

[![Four pages of the guide](preview.jpg)](Confusion_Matrix_Visual_Guide.pdf)

**A 13-page visual guide to the numbers people use to judge a model.** One machine sorts 1,000 grains into an accept bin
and a reject bin, and every metric comes from those two bins. No hard math.

**[Open the PDF](Confusion_Matrix_Visual_Guide.pdf)** (5 MB) &nbsp; or &nbsp; [download it](https://github.com/salemsajjad/ml-intro-with-pytorch/raw/main/confusion_matrix_guide/Confusion_Matrix_Visual_Guide.pdf)

## What is inside

| page | what you learn |
|---|---|
| 2 | How a machine that does nothing can be 90% accurate |
| 3 | What "positive" really means |
| 4 and 5 | The four boxes, and an easy way to read their names |
| 6 and 7 | Accuracy, recall (sensitivity), specificity and precision |
| 8 | F1, and why a normal average is easy to fool |
| 9 | What happens when you move the line |
| 10 and 11 | The ROC curve and AUC, in plain words |
| 12 | A real example: a small model on 624 chest X-rays |
| 13 | A one-page cheat sheet |

## The numbers at a glance

| | accepted | rejected |
|---|---|---|
| **good grain** | 870 (true negative) | 30 (false positive) |
| **bad grain** | 10 (false negative) | 90 (true positive) |

A bad grain is the "positive", because it is what the machine looks for.

| metric | how | here |
|---|---|---|
| Accuracy | (TP + TN) / all | 96% |
| Recall | TP / (TP + FN) | 90% |
| Specificity | TN / (TN + FP) | 97% |
| Precision | TP / (TP + FP) | 75% |
| F1 | 2TP / (2TP + FP + FN) | 82% |
| AUC | area under the ROC curve | 0.97 |

Video: coming soon.

## Where the numbers come from

- **The grains are made up for teaching.** The 1,000 grains, their scores and the weaker machine B were not measured on a real sorter.
- **The X-ray results are real.** They come from the model in [episode 14](../14_first_medical_model/14_My_first_medical_AI_cheated.ipynb),
  tested on the 624 test images of PneumoniaMNIST: 1 sick child missed, 58 false alarms.
- **X-ray images:** PneumoniaMNIST from [MedMNIST v2](https://medmnist.com/) (Yang et al., 2023), based on Kermany et al., 2018,
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

This is a lesson, not a medical tool. Never use it to judge a real X-ray.

## About

Made by Sajjad Salem: [YouTube @salemsajjad](https://www.youtube.com/@salemsajjad) · [GitHub @salemsajjad](https://github.com/salemsajjad) · [X @sajadist](https://x.com/sajadist)
