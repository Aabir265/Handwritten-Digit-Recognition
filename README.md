# MNIST Handwritten Digit Recognition

A Machine Learning project focused on recognizing handwritten digits (0–9) using the MNIST dataset.

## Project Overview

This project explores and compares three supervised machine learning algorithms:

- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Decision Tree Classifier

Each model is evaluated using multiple hyperparameter configurations to understand their effect on classification performance.

## Dataset

- Dataset: MNIST Handwritten Digits
- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Classes: 10 (digits 0–9)

## Models and Results

| Model | Configuration | Test Accuracy |
|---|---|---:|
| KNN | k = 3 | 97.02% |
| KNN | k = 5 | 96.88% |
| Decision Tree | max_depth = 10 | 86.63% |
| Decision Tree | max_depth = 20 | 88.18% |
| SVM | Linear, C = 1 | 94.04% |
| SVM | RBF, C = 0.8 | 97.77% |

## Evaluation

The models were evaluated using:

- Test accuracy
- Confusion matrices
- Hyperparameter comparisons

## Key Observation

The SVM with an RBF kernel and C = 0.8 achieved the highest test accuracy of 97.77%, followed by KNN with k = 3 at 97.02%.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras (for loading MNIST)

## Project Structure

See the repository folders for the notebook, evaluation results and final report.

## How to Run

1. Clone this repository.
2. Install the required dependencies using `pip install -r requirements.txt`.
3. Open the notebook using Jupyter Notebook or VS Code.
4. Run the cells sequentially.

## Author

A Computer Engineering student exploring Machine Learning and Artificial Intelligence.
