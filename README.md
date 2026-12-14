# Task 7 - Machine Learning and Git

In this task, I worked on Linear Regression, practised Git and GitHub commands, and prepared a report on different machine learning algorithms.

## 1. Linear Regression

I used the `weatherAUS.csv` dataset to predict tomorrow's rainfall in millimetres using today's weather conditions. I implemented the model using Linear Regression from scikit-learn in Jupyter Notebook.

The dataset contains 145,460 records, 23 columns and weather observations from 49 locations in Australia.

### What I did

- Loaded the dataset and checked its columns, data types and statistical values.
- Analysed missing values, duplicate records, outliers and correlations using graphs.
- Created tomorrow's actual rainfall target by matching the next day's rainfall at the same location.
- Handled missing values using median imputation and encoded categorical columns using one-hot encoding.
- Created additional features using temperature, humidity, pressure, past rainfall and seasonal weather patterns.
- Split the data based on dates to avoid using future information during training.
- Trained Linear Regression models and compared different feature combinations using validation data.
- Compared actual and predicted rainfall and analysed prediction errors.

### Model results

I combined location-based polynomial Linear Regression and log-transformed Linear Regression to improve rainfall amount prediction. I also used the log-transformed model to predict whether it would rain tomorrow.

| Metric | Result |
| --- | ---: |
| Mean Absolute Error | 2.6283 mm |
| Root Mean Squared Error | 6.7802 mm |
| R² Score | 0.2868 |
| Rain Tomorrow Accuracy | 83.04% |
| F1 Score (Rain) | 0.6301 |
| ROC-AUC | 0.8619 |
| Predictions within 5 mm | 85.99% |

The accuracy of 83.04% is for Yes/No rain prediction, not rainfall amount prediction. The model still has difficulty predicting heavy rainfall. I used historical observations for testing, and the test period was examined during earlier experiments.

[Linear Regression notebook and dataset](Linear_Regression/)

## 2. Git and GitHub

I practised Git commands using the Learn Git Branching exercises. I worked on both local and remote Git operations and prepared write-ups explaining the commands and what I understood from each exercise.

The topics include commits, branching, merging, rebasing, relative references, cherry-picking, tags, cloning, fetching, pulling, pushing and handling remote rejection.

[Git and GitHub exercises](Git_and_GitHub/)

## 3. Machine Learning Report

I prepared a report on the following machine learning algorithms:

- Logistic Regression
- K-Means Clustering
- K-Nearest Neighbours (KNN)
- DBSCAN
- HDBSCAN

The report covers how each algorithm works, its mathematical idea, important parameters, advantages, limitations and real-world applications.

[Machine Learning report](ML_Report/)

## Repository Structure

```text
task7/
├── README.md
├── Linear_Regression/
│   ├── weatherAUS.csv
│   └── linear_regression.ipynb
├── Git_and_GitHub/
│   ├── Main/
│   │   ├── Introduction_Sequence/
│   │   ├── Ramping_Up/
│   │   ├── Moving_and_Staging_Work/
│   │   └── A_Mixed_Bag/
│   └── Remote/
│       └── Push_and_Pull/
└── ML_Report/
    └── ML_Algorithms_Report.pdf
```

## How to Run the Notebook

Install the required Python libraries:

```bash
python -m pip install notebook pandas numpy matplotlib seaborn scikit-learn scipy
```

Open the `Linear_Regression` folder and start Jupyter Notebook:

```bash
cd Linear_Regression
python -m notebook
```

Open `linear_regression.ipynb` and run the cells in order. Keep `weatherAUS.csv` in the same folder as the notebook. Enter a historical location and date when prompted.

## What I Learned

Through this task, I understood how data cleaning and feature engineering affect model performance. I also learned how to compare models using different evaluation metrics instead of depending only on accuracy. The Git exercises helped me understand how to manage changes in a repository and work with remote branches.
