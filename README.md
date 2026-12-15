# Structural Damage Detection and Segmentation

Two Google Colab experiments for detecting cracks in structural images and segmenting the affected pixels using the OmniCrack30k dataset. This repository is a snapshot of work completed so far; the notebooks include saved training, validation, and held-out test outputs.

## Experiments

| Notebook | Model | Best validation Dice | Held-out test Dice | Held-out test IoU |
| --- | --- | ---: | ---: | ---: |
| [U-Net baseline](notebooks/unet_baseline.ipynb) | U-Net trained from scratch | 0.5129 | 0.5955 | 0.4240 |
| [ResNeXt-50 U-Net](notebooks/resnext50_unet.ipynb) | U-Net decoder with an ImageNet-pretrained ResNeXt-50 encoder | 0.6094 | 0.6757 | 0.5102 |

These figures are the outputs recorded in the notebooks, not the result of a fresh run for this repository. The notebooks also report image-level crack classification metrics and show predicted masks over test images. The ResNeXt notebook's final visualization selects eight cracked and two uncracked test images.

## Data and workflow

The notebooks use the OmniCrack30k 256 × 256 image, mask, and baseline archives, split into 14,641 training, 2,421 validation, and 1,748 test images. They mount Google Drive in Colab, extract the archives, train on a T4 GPU, select the best validation checkpoint, and evaluate it on the held-out test set. The dataset archives and model checkpoints are not included here because of their size. Update the Drive path in the setup cell to match your own authorized copy of the dataset.

Open either notebook in Google Colab and run its cells in order. The code uses PyTorch, torchvision, Pillow, NumPy, and Matplotlib. The ResNeXt experiment downloads official torchvision pretrained weights on its first run.

## Current status

This is an experiment record, not a packaged inference service. The portfolio illustration is a manually outlined demo image; it is not one of the model predictions. The notebooks contain the actual model implementation, evaluation, and saved outputs.

