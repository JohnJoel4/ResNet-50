---
title: ResNet-50
emoji: 🧠
colorFrom: blue
colorTo: indigo
sdk: gradio
app_file: app.py
pinned: false
---

# ResNet-50

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JohnJoel4/ResNet-50/blob/main/notebooks/experiment.ipynb)

## Overview

Classifies an image into one of 1,000 ImageNet categories using a 50-layer residual convolutional network.

- **Task:** Image classification
- **Pretrained checkpoint:** `torchvision ResNet-50 (ImageNet-1K pretrained weights)`
- **Training:** No training or fine-tuning; this project uses pretrained weights for inference.
- **Notebook:** [Open the experiment in Google Colab](https://colab.research.google.com/github/JohnJoel4/ResNet-50/blob/main/notebooks/experiment.ipynb)

## Repository structure

```text
ResNet-50/
├── app.py
├── requirements.txt
└── notebooks/
    └── experiment.ipynb
```

## Run the notebook

1. Open the Colab badge above.
2. Select a GPU runtime when recommended by the notebook.
3. Run the cells from top to bottom.
4. Try different inputs and record output quality, limitations, and runtime.

## Run the interactive demo locally

```bash
python -m venv .venv
# Activate the environment, then:
pip install -r requirements.txt
python app.py
```

The Gradio app is prepared for a Hugging Face Gradio Space. A live Space URL will be added after the Space is created and successfully deployed; no live URL is claimed yet.

## Experiments and evaluation

This repository is an inference-focused learning experiment. The notebook includes a reproducible smoke test and prompts further evaluation across multiple inputs. Before treating results as a benchmark, run a larger representative test set and report the hardware and evaluation method.

## Limitations

ImageNet-1K label set; top predictions are model scores, not calibrated probabilities.

## Model source

The checkpoint is loaded from its upstream model repository at runtime. Please review its model card, terms, and license before redistribution or commercial use.

## Scope

This project is educational and demonstrates how to load and use a pretrained model. It does not claim that the model is universally accurate or suitable for high-stakes decisions.
