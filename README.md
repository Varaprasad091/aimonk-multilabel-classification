# AIMonk Multilabel Image Classification Assignment

## Problem Description
This project addresses a multilabel image classification problem where each image may contain multiple attributes. Some attribute labels are missing (marked as NA), and the dataset is imbalanced.

## Dataset
- Images: ~972 images
- Attributes: 4 binary attributes per image
- Missing labels handled explicitly
- Some label entries referred to missing image files

## Model Architecture
- Backbone: ResNet50 pretrained on ImageNet
- Final classification layer modified to output 4 logits
- Backbone layers frozen to prevent overfitting

## Handling Missing Labels (NA)
Missing attribute labels were converted to -1 and ignored during training using a masked Binary Cross Entropy loss. This ensures no loss contribution from unavailable annotations while retaining all images.

## Handling Missing Images
Some annotation entries referenced image files that were not present. These samples were programmatically filtered during dataset construction to ensure stable training.

## Loss Function
- Masked BCEWithLogitsLoss
- Computes loss only on valid labels

## Training
- Optimizer: Adam
- Learning Rate: 1e-3
- Batch Size: 16
- Epochs: 5
- Training loss plotted per iteration

## Imbalance Handling (Possible Improvements)
- Class-wise positive weighting
- Focal Loss
- Stratified sampling
- Per-attribute threshold tuning

## Data Augmentation
- Random horizontal flip
- ImageNet normalization

## Inference
Inference script loads a trained model and prints the list of predicted attributes for a given image.

## Files
- Training notebook: `Aimonk_Multilabel_Assignment.ipynb`
- Model weights: `multilabel_model.pth`
- Loss curve plot generated during training