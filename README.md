# Machine Learning with Python

How do you estimate a salary, predict whether someone will buy a product after seeing an ad, or group customers without predefined labels? This collection of 18 Jupyter notebooks explores those questions through regression, classification, and clustering.

**New here?** Start with [data preprocessing](./Data%20Preprocessing/Data_preprocessing.ipynb) and its [placement dataset](./Data%20Preprocessing/Placement.csv). Then choose a project below based on the kind of prediction you want to make.

## Project guide

| Goal | Dataset | What to explore |
| --- | --- | --- |
| [Prepare placement data](./Data%20Preprocessing/) | `Placement.csv` | Inspect the data before modeling. Follow along with the [preprocessing PDF](./Data%20Preprocessing/Data_preprocessing.pdf). |
| [Predict salary](./Regression/Salary_Predict_Linear_Regression/) | `Salary_dataset.csv` | Explore simple linear regression and see the [prediction interface](./Regression/Salary_Predict_Linear_Regression/Salaryprdict_ss.jpg). |
| [Model startup outcomes](./Regression/MULTIPLE_INPUT_LINEAR_REGRESSION/) | Startup data | Examine how multiple inputs contribute to a linear prediction. |
| [Compare a tree with a forest](./Regression/Decision_tree_and_Random_forest_regressor/) | `Startups_dataset.csv` | Compare one decision tree with predictions averaged across many trees. |
| [Explore support vector regression](./Regression/Support_Vector_Regressor/) | See [notebook](./Regression/Support_Vector_Regressor/svm.ipynb) | Review the model alongside the [R² score notes](./Regression/Support_Vector_Regressor/r2_score.pdf). |
| [Explore boosting](./Regression/Boosting%20Algorithms/) | `insurance.csv` | Compare three boosting notebooks on insurance data. |
| [Predict purchases](./Grid%20Classification/) | `Social_Network_Ads.csv` | Explore six classifiers using the same dataset. |
| [Segment mall customers](./Clustering/) | `Mall_Customers.csv` | Compare how two clustering methods group customers. |

## Compare models side by side

### Classification

Open the [classification report](./Grid%20Classification/Classification%20-%20Grid.pdf) or jump directly to a notebook.

| Approach | Notebooks |
| --- | --- |
| Linear and probabilistic models | [Logistic regression](./Grid%20Classification/Logistic_reg_clf_grid.ipynb) · [Naive Bayes](./Grid%20Classification/Navies_bayes_clf_grid.ipynb) |
| Neighbors and separating boundaries | [K-nearest neighbors](./Grid%20Classification/KNN_clf_grid.ipynb) · [Support vector classifier](./Grid%20Classification/SVC_CLF_GRID.ipynb) |
| Tree-based models | [Decision tree](./Grid%20Classification/Decision_tree_clf_grid.ipynb) · [Random forest](./Grid%20Classification/Random_forest_clf_grid.ipynb) |

When comparing models, use the same test rows. For the ads dataset, consider two different mistakes. How often does the model miss a buyer? How often does it predict a purchase that never happens?

### Clustering

[K-means](./Clustering/K-means.ipynb) assigns customers to the nearest cluster center. [Agglomerative clustering](./Clustering/Algomerative.ipynb) starts with individual customers and merges groups step by step. Use the [clustering PDF](./Clustering/Clustering.pdf) to review the two approaches.

## Run locally

With Git and Python 3 installed, run these commands in a terminal.

```bash
git clone https://github.com/kalyanisundarams93/Machine-Learning.git
cd Machine-Learning
python -m venv .venv
```

Activate the environment using the command for your terminal.

| Terminal | Command |
| --- | --- |
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |
| Windows Command Prompt | `.venv\Scripts\activate.bat` |
| macOS or Linux | `source .venv/bin/activate` |

Install a starting set of packages and launch Jupyter.

```bash
python -m pip install notebook numpy pandas matplotlib seaborn scikit-learn
python -m notebook
```

1. Open `Data Preprocessing/Data_preprocessing.ipynb`.
2. Check the data-loading cell. If it points to a different computer, use `pd.read_csv("Placement.csv")` when running from the notebook folder with pandas imported as `pd`.
3. Run the cells in order. Check the imports in each additional notebook for extra packages, especially for boosting.

## Author

[Kalyani Sundaram S](https://github.com/kalyanisundarams93)
