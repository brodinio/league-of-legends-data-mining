# League of Legends Data Mining Project

A data mining and machine learning project based on League of Legends match data.

The goal of the project is to analyze early-game match statistics and build models that can predict the final match outcome.

## Project structure

```txt
league-of-legends-data-mining/
├── README.md
├── .gitignore
├── data_analysis.ipynb
└── machine_learning_models.ipynb
```

## Notebooks

### `data_analysis.ipynb`

This notebook contains the first part of the project.

It focuses on:

- loading the dataset
- understanding the available features
- checking data types and missing values
- exploratory data analysis
- visualizing relationships between variables
- preparing the data for machine learning

### `machine_learning_models.ipynb`

This notebook contains the second part of the project.

It focuses on:

- selecting input features and the target variable
- splitting the data into training and test sets
- preparing the data for classification
- training machine learning models
- evaluating model performance
- comparing the results of different models

## Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Main goal

The main goal is to determine whether early-game statistics can be used to predict which team will win a League of Legends match.

The project combines data exploration, preprocessing, visualization, classification, and model evaluation.

## How to run

Open the project in Jupyter Notebook or Visual Studio Code.

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter kagglehub
```

Then start Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebooks in this order:

```txt
1. data_analysis.ipynb
2. machine_learning_models.ipynb
```

## What I learned

During this project, I practiced the complete data mining workflow.

I learned how to explore a dataset, clean and prepare data, visualize relationships between variables, train classification models, evaluate their performance, and compare different machine learning approaches.

## Project status

Finished as a university data mining project.