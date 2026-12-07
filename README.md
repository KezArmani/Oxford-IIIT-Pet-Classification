# 🐶🐱 Oxford-IIIT Pet Breed Classification

Multiclass pet breed classification using PyTorch, pretrained ResNet-18, transfer learning, data augmentation and fine-tuning. Achieved 89.53% test accuracy across 37 pet breeds.


## Project Overview

This project implements a deep learning image classification model
using PyTorch and a pretrained ResNet-18 CNN to classify 37 breeds
of cats and dogs.

## Objective

To investigate the effectiveness of transfer learning and partial
fine-tuning in fine-grained image classification without training
a convolutional neural network from scratch.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Dataset

Oxford-IIIT Pet Dataset

- 37 pet breeds
- 12 cat breeds
- 25 dog breeds
- 2,944 training images
- 736 validation images
- 3,669 test images

## Methodology

1. Dataset preparation
2. Data augmentation and normalization
3. Loading pretrained ResNet-18
4. Replacing the classifier head
5. Frozen feature extraction
6. Partial fine-tuning
7. Model evaluation
8. Error analysis and visualization

## Experimental Results

| Metric | Frozen Model | Fine-tuned Model |
|---|---:|---:|
| Final training accuracy | 93.14% | 99.86% |
| Best validation accuracy | 90.76% | 92.53% |
| Test accuracy | 88.63% | 89.53% |
| Test loss | 0.4063 | 0.3756 |
| Correct predictions | 3,252 | 3,285 |

Fine-tuning improved test accuracy by 0.90 percentage
points, resulting in 33 additional correct predictions.

## Accuracy Comparison

![Accuracy Comparison](results/accuracy_comparison.png)

## Learning Curves

![Learning Curves](results/learning_curves.png)

## Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

## Sample Predictions

![Sample Predictions](results/sample_predictions.png)

## Key Lessons Learned

- Transfer learning reduces the need to train an entire CNN
  from scratch.
- Fine-tuning can improve classification performance.
- Data augmentation supports model generalization.
- High training accuracy does not guarantee strong test accuracy.
- High prediction confidence does not guarantee correctness.
- Validation-based checkpoint selection helps manage overfitting.
- Class-level recall reveals weaknesses hidden by overall accuracy.

## Limitations

- Visually similar breeds can be difficult to distinguish.
- Overfitting was observed during fine-tuning.
- The model is limited to the 37 breeds in the dataset.

## Future Improvements

- Experiment with ResNet-50 and EfficientNet.
- Apply stronger regularization and early stopping.
- Evaluate confidence calibration.
- Build an interactive Streamlit application.

## Running the Project

Install the dependencies:

pip install -r requirements.txt

Open the Jupyter notebook using Google Colab or Jupyter Notebook
and execute the cells sequentially. A GPU is recommended.

## Author

Okezie Njoku

AI Engineering | Machine Learning | Deep Learning | Computer Vision
