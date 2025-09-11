# Linear Regression Models

This directory contains Jupyter Notebooks demonstrating different types of linear regression models using PyTorch. The notebooks utilize various datasets to apply linear regression, showcasing both single-variable and multiple-variable regression techniques.

## Notebooks

### 1. **Linear Regression on Fetch California Housing.ipynb**

This notebook demonstrates the application of linear regression to predict housing prices in California using the well-known California housing dataset. The model learns to predict the median house value for California districts, based on various features such as average income, house age, and number of rooms.

Key Concepts:

* Data preprocessing (missing value handling, normalization)
* Feature selection
* Model evaluation (R² score, mean squared error)

### 2. **Linear Regression with Multiple Variables - Advertising Data.ipynb**

This notebook demonstrates multiple linear regression using the advertising dataset. The goal is to predict sales based on multiple factors such as TV, radio, and newspaper advertising budgets.

Key Concepts:

* Multiple linear regression with more than one independent variable
* Feature scaling and normalization
* Visualization of feature importance
* Performance metrics for model evaluation

### 3. **Linear Regression with Single Variable - Ice Cream Sales.ipynb**

In this notebook, linear regression is applied to a dataset that tracks the relationship between temperature and ice cream sales. The model uses a single independent variable (temperature) to predict ice cream sales.

Key Concepts:

* Simple linear regression with one independent variable
* Visualizing the regression line
* Model evaluation using R² and error metrics

## Setup and Installation

### Prerequisites

Ensure you have the following installed:

* **Python 3.6+**
* **PyTorch 1.7+**
* **Pandas**
* **NumPy**
* **Matplotlib** (for visualizations)

To install all the dependencies, you can use:

```bash
pip install -r requirements.txt
```

### Running the Notebooks

1. Clone this repository to your local machine:

```bash
git clone https://github.com/yourusername/deep-learning-pytorch.git
cd deep-learning-pytorch/Linear_Regression
```

2. Open the desired notebook:

```bash
jupyter notebook Linear_Regression_on_Fetch_California_Housing.ipynb
```

3. Follow the instructions in the notebook to execute the code and visualize the results.

## Data Sources

* **California Housing Dataset:** Available from the [California Housing dataset](https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset) used for regression.
* **Advertising Data:** Available from the "Advertising" dataset used in linear regression (source: [Data source](https://www.kaggle.com/)).
* **Ice Cream Sales Dataset:** This dataset is typically a simple example dataset for demonstrating linear regression, but it can be found in many beginner machine learning tutorials or constructed based on synthetic data.

## Contributing

We welcome contributions to enhance this repository! Feel free to fork the repository, create a new branch, and submit a pull request. Please ensure your contributions are well-documented and tested.





Make sure to modify the GitHub URL and adjust other details as needed.
