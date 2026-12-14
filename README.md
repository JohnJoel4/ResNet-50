# ResNet-50

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JohnJoel4/ResNet-50/blob/main/notebooks/ResNet50_Experiment.ipynb)

## Overview

Classifies an image into one of 1,000 ImageNet categories using a 50-layer residual convolutional network.

- **Task:** Image classification
- **Pretrained checkpoint:** `torchvision ResNet-50 with ImageNet-1K pretrained weights`
- **Training:** This project uses existing pretrained weights for inference. It does not train or fine-tune the model.
- **Experiment notebook:** [Open in Google Colab](https://colab.research.google.com/github/JohnJoel4/ResNet-50/blob/main/notebooks/ResNet50_Experiment.ipynb)

## Run the experiment

1. Open the Colab badge above.
2. Connect to your own Colab runtime. Select a GPU runtime when recommended and available.
3. Run the notebook cells from top to bottom.
4. Try additional inputs and prompts, then record the outputs and observations.

## What to investigate

- What does the model predict or generate?
- How does its output change across different inputs?
- How long does inference take in your runtime?
- What are its failure cases and practical limitations?

## Preliminary sample observation (single image)

Both models were run on the same golden-retriever sample image. Their top-five ImageNet predictions were:

| Rank | ResNet-50 prediction | Score | MobileNetV2 prediction | Score |
|---:|---|---:|---|---:|
| 1 | Golden retriever | 44.347% | Golden retriever | 37.279% |
| 2 | Flat-coated retriever | 1.716% | Labrador retriever | 5.398% |
| 3 | Tennis ball | 0.979% | Saluki | 3.668% |
| 4 | Labrador retriever | 0.677% | Cocker spaniel | 1.693% |
| 5 | Irish setter | 0.552% | Irish setter | 1.669% |

Both models ranked the correct class first for this sample. ResNet-50 assigned it a score 7.068 percentage points higher than MobileNetV2 in this run.

**How to interpret this:** These are softmax scores for one image, not measured accuracy and not calibrated probabilities. This single example does not establish that one model is more accurate overall. A broader labeled test set is needed for top-1/top-5 accuracy and a controlled timing benchmark.

## Limitations

ImageNet-1K label set; top predictions are model scores, not calibrated probabilities.

## Model source

The notebook downloads the pretrained checkpoint from its upstream model repository when needed. Review the model card, license, and terms before redistribution or commercial use.

## Project status

The notebook contains a reproducible pretrained-inference workflow. A preliminary single-image observation is documented below; broader accuracy and performance benchmarks remain future work.
