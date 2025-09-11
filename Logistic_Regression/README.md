# Logistic Regression Models

This directory contains Jupyter Notebooks demonstrating the application of logistic regression using different datasets. Logistic regression is used for classification tasks, and these notebooks illustrate how to classify data into distinct categories based on feature values.

## Notebooks

### 1. **Digit Classification using Logistic Regression.ipynb**

This notebook demonstrates the use of logistic regression to classify digits from the famous MNIST dataset. It shows how logistic regression can be applied to a multi-class classification problem, where the goal is to identify the digit (0-9) in an image.

Key Concepts:

* Multi-class classification with logistic regression
* Data preprocessing and feature scaling
* Model evaluation using accuracy and confusion matrix
* Visualizing misclassifications

### 2. **Logistic Regression using Iris Dataset.ipynb**

This notebook applies logistic regression to classify flowers from the Iris dataset into three species: Setosa, Versicolor, and Virginica. It shows how logistic regression can be used for multi-class classification problems with more than two categories.

Key Concepts:

* Binary vs. multi-class classification
* Feature selection and normalization
* Performance metrics (accuracy, precision, recall, F1-score)
* Visualizing decision boundaries

## Setup and Installation

### Prerequisites

Ensure you have the following installed:

* **Python 3.6+**
* **PyTorch 1.7+**
* **Pandas**
* **NumPy**
* **Matplotlib** (for visualizations)
* **Scikit-learn** (for dataset loading and evaluation metrics)


### Running the Notebooks

1. Clone this repository to your local machine:

```bash
git clone https://github.com/yourusername/deep-learning-pytorch.git
cd deep-learning-pytorch/Logistic_Regression
```

2. Open the desired notebook:

```bash
jupyter notebook Digit_Classification_using_Logistic_Regression.ipynb
```

3. Follow the instructions in the notebook to execute the code and visualize the results.

## Data Sources

* **MNIST Dataset:** The MNIST dataset is available from the [official site](http://yann.lecun.com/exdb/mnist/) or can be loaded using `torchvision.datasets.MNIST`.
* **Iris Dataset:** The Iris dataset is available through the `sklearn.datasets.load_iris` function, or it can be downloaded from the UCI Machine Learning Repository.

## Contributing

We welcome contributions to improve this repository! If you'd like to contribute, fork the repository, create a new branch, and submit a pull request. Please ensure your contributions are well-documented and tested.

