#Cricket Elite Performance Classification using Machine Learning

##Project Overview

This project investigates the effectiveness of supervised machine learning models in classifying elite batting performance across multiple cricket formats (Test, ODI, and T20). The study uses statistically derived and engineered performance metrics to identify high-performing players and support data-driven decision-making in team selection.

## Research Objective

To evaluate the extent to which machine learning models can distinguish elite cricket players based on performance metrics and engineered features.

## Dataset

The dataset consists of player-level batting statistics across multiple formats, including:

* Runs, innings, matches
* Balls faced, boundaries, dot balls
* Batting average and strike rate
* Format-specific performance scores

The dataset was originally extracted from JSON format and transformed into a structured dataset for analysis.


## Feature Engineering

To enhance performance representation, the following features were developed:

* **Consistency Index** → Measures reliability of performance
* **Runs per Ball** → Captures scoring efficiency
* **Boundary Rate** → Reflects aggressive scoring ability
* **Dot Ball Pressure** → Indicates scoring stagnation
* **Format Adaptability** → Measures performance across formats


##  Target Variable

A binary target variable (*elite*) was created using a composite performance score:

Elite players = Top 10% of performance score
Non-elite players = Remaining 90%

This enables supervised classification modelling.



## 🤖 Machine Learning Models

The following models were implemented:

* Logistic Regression
* Random Forest ✅ *(Best Performing Model)*
* Support Vector Machine (SVM)

---

## Evaluation Metrics

Model performance was evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score

F1-score was prioritised due to class imbalance.

---

## Hyperparameter Tuning

GridSearchCV was used to optimise model parameters and improve predictive performance.


## Results

* Random Forest achieved the highest F1-score and overall performance
* SVM showed balanced performance but higher computational cost
* Logistic Regression was interpretable but less effective for complex patterns

##  Model Output (Real-World Application)

The final model was used to:

* Generate **elite probability scores**
* Rank players based on predicted performance
* Support **data-driven team selection**



## How to Run the Project

### Install dependencies


pip install -r requirements.txt


### 2. Run the code


python final_code.py


##  Repository Structure

* `final_code.py` → Main implementation
* `player_metrics_all_formats.csv` → Dataset
* `README.md` → Project documentation

---

## GitHub Repository

https://github.com/likith-18-ai/cricket-elite-performance-machine-learning/tree/main


## Author

LIKITH RATHIPINNI

---
