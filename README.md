# Cats vs Dogs Classification

A CNN-based image classification project to distinguish between cats and dogs using deep learning.

## Project Structure

### 📁 Notebooks

1. **cats_vs_dogs_classification.ipynb**
   - Downloads dataset from Kaggle (Dogs vs Cats)
   - Builds 3-layer CNN model with batch normalization and dropout
   - Trains for 10 epochs using Adam optimizer
   - Visualizes accuracy and loss metrics
   - Training accuracy: 95.83%
   - Validation accuracy: 82.4%
   
2. **data_augmentation.ipynb**
   - Demonstrates image augmentation techniques
   - Applies rotations, shifts, zooms, and flips
   - Generates augmented samples for improved model robustness

## Requirements

- TensorFlow/Keras
- Matplotlib
- Kaggle API

## Setup

1. Add `kaggle.json` credentials to workspace
2. Run cells in `cats_vs_dogs_classification.ipynb` sequentially
3. Optionally explore data augmentation in `data_augmentation.ipynb`

## Model Architecture

- Input: 256×256 RGB images
- 3 convolutional blocks (32→64→128 filters)
- Max pooling + batch normalization per block
- Dense layers: 128 → 64 → 1 (sigmoid output)
- Binary classification: Cat vs Dog

## Output

- Training history plots (accuracy & loss)
- Augmented image samples
