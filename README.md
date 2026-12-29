# Machine Learning Portfolio

Welcome to my Machine Learning repository. This repository documents hands-on experiments, algorithms, and practical implementations.

## Projects Directory

| # | Project Name | Tech Stack | Description | Notebook |
|---|---|---|---|---|
| 01 | Pet Store Recommendation System | Python, Scikit-learn, Pandas, NumPy | An item-based collaborative recommendation engine using K-Nearest Neighbors (KNN) and Euclidean distance to recommend missing pet products to customers. | [View Project](01-customer-recommendation-system.ipynb) |
| 02 | User-Genre Movie Recommender | Python, Scikit-learn, Pandas, NumPy | A user-based collaborative filtering recommender using K-Nearest Neighbors (KNN) and Euclidean distance to recommend unviewed movie genres. | [View Project](02-movies-simple-recommendation-system.ipynb) |
| 03 | IMDB Content-Based Movie Recommender | Python, Scikit-learn, Pandas, NumPy | A content-based movie recommendation system using text vectorization (CountVectorizer) and Cosine Similarity over metadata features (cast, director, genres). | [View Project](03-movie-recommendation-system.ipynb) |
| 04 | Synthetic Data & Train/Test Split | Python, NumPy | Generates a synthetic linear dataset with noise, shuffles the samples, and splits them into training and test sets (80/20). | [View Project](04-SyntheticData-TrainTestSplit.ipynb) |
| 05 | Linear Model Prediction (Matrix Operations) | Python, NumPy | Implements vectorized linear model inference using matrix multiplication (X @ w + b) across multi-feature sample observations. | [View Project](05-linear-model-prediction.ipynb) |
| 06 | Linear Regression via Normal Equation | Python, NumPy | Implements closed-form Linear Regression from scratch using NumPy Normal Equation, evaluates performance on unseen test data with MSE and R² score. | [View Project](./06-linear-regression-normal-equation.ipynb) |
| 07 | Linear Regression via Gradient Descent | Python, NumPy, Matplotlib | Implements batch Gradient Descent optimization from scratch, iteratively minimizing Mean Squared Error (MSE) cost function and updating regression weights. | [View Project](./07-linear-regression-gradient-descent.ipynb) |
| 08 | House Price Prediction (Gradient Descent) | Python, Pandas, NumPy, Matplotlib | Implements univariate Linear Regression from scratch with scaled Gradient Descent on real housing data to predict property prices based on area. | [View Project](./08-house-price-prediction-gradient-descent.ipynb) · [Download Dataset](./HousePricePrediction.xlsx) |
| 09 | House Price Prediction (Scikit-Learn) | Python, Scikit-learn, Pandas, NumPy | Implements univariate Linear Regression using Scikit-Learn on real housing data to predict property prices, evaluates regression metrics (MSE, MAE, MAPE, RMSE, R²), and creates an interactive inference prompt. | [View Project](./09-house-price-prediction-scikit-learn.ipynb)  .  [Download Dataset](./HousePricePrediction.xlsx) |
| 10 | House Price Prediction (Scikit-Learn — Train/Test Split) | Python, Scikit-Learn, Pandas, NumPy | Implements univariate Linear Regression using Scikit-Learn, evaluates predictions on a held-out test set using MSE, MAE, RMSE, MAPE, and R², and includes an interactive price prediction. | [View Project](./10-house-price-prediction-train-test-split.ipynb) · [Download Dataset](./HousePricePrediction.xlsx) |
| 11 | House Price Prediction (Linear vs. Huber Regression) | Python, Scikit-Learn, Pandas, NumPy | Compares Linear Regression and Huber Regression for house price prediction using `LotArea`, and evaluates both models on a held-out test set using MSE and R². | [View Project](./11-huber-regression-house-price.ipynb) · [Download Dataset](./HousePricePrediction.xlsx) |
| 12 | SGD Regressor on Synthetic Data (Overfitting & Baseline Evaluation) | Python, Scikit-Learn, NumPy, Matplotlib | Implements univariate Stochastic Gradient Descent regression on synthetic data without train/test split or feature scaling, evaluating baseline metrics and analyzing optimistic evaluation / overfitting risks. | [View Project](./12-sgd-regressor-synthetic-data.ipynb) |
| 13 | Regularized Regression Models with a Noise Feature | Python, NumPy, Matplotlib, Scikit-learn | Compares SGDRegressor, Lasso, Ridge, and ElasticNet on synthetic regression data, adding a random noise feature to visualize predictions and inspect model coefficients. | [View Project](./13-regularized-regression-noise-feature-analysis.ipynb) |
| 14 | Diabetes Regression with SGD & Lasso Regularization | Python, Scikit-Learn, Pandas, NumPy | Implements linear regression via SGDRegressor on standardized Diabetes data, evaluates generalization across metrics (MSE, RMSE, MAE, MAPE, R²), and inspects Lasso feature shrinkage. | [View Project](./14-diabetes-regression-regularization.ipynb) |
15 | Diabetes Regression & Lasso Feature Selection | Python, Scikit-Learn, Pandas, NumPy, Matplotlib | Implements SGDRegressor on the Diabetes dataset, performs multi-split metric evaluation (MSE, MAE, MAPE, RMSE, R²), and identifies active predictive features via Lasso L1 penalty shrinkage. | [View Project](./15-diabetes-feature-selection-lasso.ipynb) |
| 16 | Diabetes Hyperparameter Tuning with GridSearchCV | Python, Scikit-Learn, Pandas, NumPy | Optimizes SGDRegressor hyperparameters on the Diabetes dataset using 5-fold cross-validated GridSearchCV ($R^2$ scoring) to determine optimal learning rates and convergence thresholds. | [View Project](./16-diabetes-hyperparameter-tuning-gridsearch.ipynb) |
| 17 | Caltech-101 Visual Object Classifier using HOG & Tuned SVM | Python, OpenCV, Scikit-Learn, Scikit-Image, NumPy, Pandas | Multi-class image classification on Caltech-101 using aspect-ratio-preserving padding, HOG feature extraction (8,100 dims), and SVM tuned with GridSearchCV. | [View Project](./17-caltech101-object-classifier-hog-svm.ipynb) |
| 18 | Density-Based Spatial Clustering (DBSCAN) | Python, Scikit-Learn, NumPy, Matplotlib | Unsupervised spatial clustering on synthetic blob distributions using DBSCAN, exploring neighborhood radius ($\varepsilon$), core sample density thresholds, and automated noise separation. | [View Project](./18-dbscan-clustering-synthetic-data.ipynb) |
| 19 | Optimal K Selection via Elbow Method | Python, Scikit-Learn, NumPy, Matplotlib | Unsupervised hyperparameter optimization in K-Means clustering, iteratively tracking Within-Cluster Sum of Squares (WCSS / Inertia) across candidate $K$ values to detect optimal cluster counts. | [View Project](./19-kmeans-elbow-method-optimal-k.ipynb) |
| 20 | Olivetti Face Recognition via AdaBoost | Python, Scikit-learn, NumPy, Matplotlib, Seaborn | A multi-class face recognition pipeline using AdaBoostClassifier built upon Decision Tree base estimators on the Olivetti Faces dataset (4096 flattened pixel features). | [View Project](020-face-recognition-adaboost.ipynb) |
| 21 | Olivetti Face Recognition via Linear SVC | Python, Scikit-learn, NumPy, Matplotlib, Seaborn | High-accuracy multi-class face recognition using a Support Vector Classifier (SVC with linear kernel) on high-dimensional image pixel vectors achieving 97% accuracy. | [View Project](021-face-recognition-svc.ipynb.ipynb) |
















---

## Project 01: Pet Store Recommendation System Overview

### Objective
Analyze customer order histories in a pet store, find the most behaviorally similar customer using vector distance metrics, and suggest items they have not purchased yet.

### Workflow and Architecture
1. **Data Preprocessing**: Exploding nested order lists into granular product rows.
2. **Feature Engineering**: Creating an interaction matrix using pandas crosstab.
3. **Similarity Modeling**: Fitting NearestNeighbors on customer vectors using Euclidean metric.
4. **Recommendation Logic**: Vector subtraction between the nearest customer and the new customer to identify unpurchased items.

### Skills and Technologies
- **Languages**: Python 3
- **Data Manipulation**: Pandas, NumPy
- **Machine Learning**: Scikit-Learn (NearestNeighbors, Distance Metrics)
- **Tools**: Jupyter Notebook, Git, GitHub

---

## Project 02: User-Genre Movie Recommender Overview

### Objective
Recommend unviewed movie genres to a new user (`user_id = 7`) by quantifying behavioral similarity across user genre interaction histories using K-Nearest Neighbors and Euclidean distance.

### Workflow and Architecture
1. **Data Preprocessing**: Expanding user watch histories containing genre lists into individual observation records.
2. **Feature Engineering**: Constructing a user-genre frequency matrix using `pandas.crosstab` (7 users × 11 genre features).
3. **Similarity Modeling**: Fitting `NearestNeighbors` on historical user vectors with the Euclidean distance metric ($K=5$).
4. **Recommendation Logic**: Filtering out genres already watched by the target user from the preference profile of the most similar historical user ($D \approx 1.732$, User 6).

### Output and Example Results
```text
Neighbors Distance : [1.73205081, 2.23606798, 2.64575131, 2.64575131, 3.0]
Nearest Neighbor   : User ID 6 (Index 5)
Target User Genres : ['mystery', 'thriller', 'adventure']
Nearest User Genres: ['mystery', 'sci-fi', 'thriller']
Recommendation Output: ['sci-fi']
--------------------------------------------------
```
---
## Project 03: IMDB Content-Based Movie Recommender Overview

### Objective
Develop a content-based recommendation engine on the IMDB Top 1000 dataset to suggest the top 5 most similar movies given an input movie title, evaluated via text token similarity across directors, main cast members, and movie genres.

### Workflow and Architecture
1. **Feature Selection & Missing Value Handling**: Filtered the essential feature subset (`Series_Title`, `Genre`, `Director`, `Star1`, `Star2`, and `Star3`) and handled potential missing records across metadata columns using `.fillna('')`.
2. **Text Preprocessing & Normalization**: Normalized multi-word entity names (directors and actors) by replacing spaces with underscores (`_`) to ensure full names are treated as distinct, single tokens during tokenization (e.g., `Christopher Nolan` $\rightarrow$ `Christopher_Nolan`). Cleaned commas and whitespace from the `Genre` strings.
3. **Feature Combination (`Movie_vector`)**: Combined all processed metadata attributes into a single comprehensive text representation per movie row using string aggregation (`.agg(' '.join, axis=1)`).
4. **Vectorization (`CountVectorizer`)**: Built a token count matrix ($1000 \times M$) converting combined text metadata into bag-of-words sparse vectors.
5. **Similarity Modeling (Cosine Similarity)**: Computed pairwise angular distances across all 1,000 films to produce a $1000 \times 1000$ symmetric similarity matrix.
6. **Recommendation Logic**: Queried movie index by title, extracted corresponding pairwise similarity scores, sorted in descending order, excluded the queried movie itself, and retrieved the top 5 nearest movie titles with their respective similarity metrics.

### Skills and Technologies
- **Languages**: Python 3
- **Data Manipulation**: Pandas, NumPy
- **Natural Language Processing / Vectorization**: Scikit-Learn (`CountVectorizer`)
- **Metric Computation**: Scikit-Learn (`cosine_similarity`)
- **Tools**: Jupyter Notebook, Git, GitHub

### Output and Example Results
Given an input movie title, the system successfully filters, vectorizes, and computes similarity scores to output the top 5 most contextually relevant movie recommendations based on shared cast, directors, and genres.

---

## Project 04: Synthetic Data & Train/Test Split

### Objective
Generate a simple synthetic dataset that follows a linear relationship, add random noise, and split the data into training and test sets.

### Description
This project uses NumPy to generate data based on the relationship `y = 3x + 2 + noise`. The samples are shuffled and divided into training (80%) and test (20%) sets.

### Tech Stack
- Python
- NumPy

### What I Practiced
- Generating reproducible random data
- Creating noise with a normal distribution
- Shuffling sample indices
- Splitting features and targets into training and test sets

### Output
- Training set: 80 samples
- Test set: 20 samples
---

## Project 05: Linear Model Prediction Overview

### Objective
Demonstrate vectorized linear model prediction across multiple data observations and features using NumPy matrix multiplication and broadcasted bias addition.

### Workflow and Architecture
1. **Feature Representation**: Formulating input observations as a 2D feature matrix (e.g., housing area and room count).
2. **Parameter Definition**: Initializing the weight vector corresponding to each feature dimension alongside a scalar bias (intercept).
3. **Vectorized Inference**: Executing simultaneous batch prediction via the matrix multiplication operator (`@`) and linear offset (`X @ w + b`).

### Skills and Technologies
- **Languages**: Python 3
- **Data Manipulation**: NumPy (Array Operations, Matrix Multiplication, Broadcasting)
- **Machine Learning**: Linear Hypothesis Formulation, Forward Pass Mechanics
- **Tools**: Jupyter Notebook, Git, GitHub

---
## Project 06: Linear Regression via Normal Equation

### Objective
Demonstrate closed-form analytical solution of Ordinary Least Squares (OLS) Linear Regression from scratch using NumPy's Normal Equation $(X^T X)^{-1} X^T y$, followed by vectorized prediction and model evaluation on unseen test data.

### Workflow and Architecture
1. **Synthetic Dataset Generation:** Synthesizing linear data with controllable Gaussian noise ($y = 3x + 2 + \epsilon$).
2. **Train/Test Splitting:** Shuffling indices via pseudo-random permutation to partition samples into 80% training and 20% testing sets.
3. **Design Matrix Construction:** Appending a leading bias column of ones ($np.ones$) to input features to jointly estimate the intercept and slope vector.
4. **Closed-Form Optimization:** Solving the normal equation system $(X^T X) w = X^T y$ using `np.linalg.solve` for numerical stability.
5. **Inference & Metric Evaluation:** Vectorized forward prediction on unseen test observations (`X[Test_idx] @ w`) and measuring performance via Mean Squared Error (MSE) and Coefficient of Determination ($R^2$).

### Skills and Technologies
- **Languages:** Python 3
- **Linear Algebra & Vectorization:** NumPy (`np.linalg.solve`, Matrix Transpose `.T`, Matrix Multiplication `@`, `column_stack`)
- **Evaluation Metrics:** Mean Squared Error (MSE), Residual Sum of Squares ($SS_{res}$), Total Sum of Squares ($SS_{tot}$), $R^2$ Score
- **Tools:** Jupyter Notebook, Git, GitHub
---

## Project 07: Linear Regression via Gradient Descent Overview

### Objective
Implement an iterative Gradient Descent optimization algorithm from scratch using NumPy to train a simple Linear Regression model, tracking the convergence of the Mean Squared Error (MSE) cost function across iterations.

### Workflow and Architecture
1. **Synthetic Data Generation**: Generated 1D linear regression samples with controlled Gaussian noise using Scikit-Learn's `make_regression`.
2. **Loss Formulation (MSE Cost Function)**: Formulated the objective cost function as Mean Squared Error (MSE):
   $$J(a, b) = \frac{1}{n} \sum_{i=1}^{n} (\hat{y}_i - y_i)^2$$
3. **Analytical Gradients Computation**:
   - Gradient with respect to slope ($a$): $\frac{\partial J}{\partial a} = \frac{2}{n} X^T (\hat{y} - y)$
   - Gradient with respect to bias ($b$): $\frac{\partial J}{\partial b} = \frac{2}{n} \sum (\hat{y} - y)$
4. **Parameter Updates**: Iteratively adjusted parameters in the opposite direction of the gradients:
   $$a := a - \alpha \cdot \frac{\partial J}{\partial a}, \quad b := b - \alpha \cdot \frac{\partial J}{\partial b}$$
5. **Convergence Visualization**: Visualized the cost function decrease across iterations to verify stable convergence.

### Skills and Technologies
- **Languages**: Python 3
- **Data Manipulation**: NumPy, Pandas
- **Optimization**: Gradient Descent (First-Order Optimization)
- **Visualization**: Matplotlib
- **Tools**: Jupyter Notebook, Git, GitHub
---

## Project 08: House Price Prediction Overview

### Objective
Predict residential real estate values given property area (square footage) by implementing a univariate Linear Regression model optimized via batch Gradient Descent from scratch, trained on tabular housing data imported from an Excel (`.xlsx`) dataset.

### Workflow and Architecture
1. **Data Ingestion & Extraction**: Loaded tabular housing transaction data using `pandas.read_excel`, extracting house area as the independent variable ($X$) and property valuation as the dependent target ($y$).
2. **Feature Scaling & Preprocessing**: Scaled continuous area metrics ($X / 1000$) to mitigate vanishing/exploding gradients and ensure numerical stability across large property square footage values.
3. **Iterative Parameter Optimization**: Initialized slope ($a$) and intercept ($b$) at zero, iteratively calculating hypothesis predictions ($\hat{y} = X \cdot a + b$), computing Mean Squared Error (MSE) loss, and updating parameters using analytical partial derivatives and a tuned learning rate ($\alpha = 0.001$).
4. **Convergence Monitoring**: Tracked epoch-wise loss reduction to verify smooth mathematical convergence across optimization steps.
5. **Inference Pipeline**: Built an interactive prediction routine scaling user input queries to output estimated market values.

### Skills and Technologies
- **Languages**: Python 3
- **Data Manipulation**: Pandas, NumPy
- **Visualization**: Matplotlib
- **Concepts**: Linear Regression, Batch Gradient Descent, Feature Scaling, Loss Function Optimization (MSE)
- **Tools**: Jupyter Notebook, Git, GitHub

---

## Project 09: House Price Prediction (Scikit-Learn) Overview

### Objective
Predict residential real estate values given property area (square footage) by implementing a univariate Linear Regression model using Scikit-Learn's `LinearRegression` estimator, trained on tabular housing data imported from an Excel (`.xlsx`) dataset, and assess model goodness-of-fit using industry-standard regression metrics.

### Workflow and Architecture
1. **Data Ingestion & Integrity Check:** Loaded tabular housing transaction data using `pandas.read_excel`, checked for target missingness via `isnull().sum()`, and pruned null targets using `.dropna()` to establish a clean analytical baseline.
2. **Feature & Target Extraction:** Isolated property area (`LotArea`) as the single independent explanatory variable ($X$) and property sale price (`SalePrice`) as the continuous dependent target ($y$).
3. **Model Fitting & Parameter Extraction:** Fitted Scikit-Learn's `LinearRegression` estimator via Ordinary Least Squares (OLS) closed-form optimization, extracting the learned slope coefficient ($\beta_1 \approx 2.0999$) and $y$-intercept ($\beta_0 \approx 158836.15$).
4. **Performance & Residual Evaluation:** Quantified regression error and predictive power across multiple evaluation metrics:
   - **$R^2$ Score:** $\approx 0.0696$ (quantifying target variance explained by lot area alone)
   - **MSE:** $\approx 5.867 \times 10^9$
   - **MAE:** $\approx 55,121.71$
   - **MAPE:** $\approx 0.3447$ ($34.47\%$ relative deviation)
   - **RMSE:** $\approx 76,601.25$
5. **Inference Pipeline:** Implemented an interactive CLI prompt accepting user-specified area inputs and serving instant property valuation estimates based on the fitted parameter equation ($\hat{y} = w \cdot x + b$).

### Skills and Technologies
- **Languages:** Python 3
- **Data Manipulation:** NumPy, Pandas
- **Machine Learning:** Scikit-Learn (`LinearRegression`, `metrics`)
- **Evaluation Metrics:** $R^2$ Score, MSE, MAE, MAPE, RMSE
- **Tools:** Jupyter Notebook, Git, GitHub

---

## Project 10: House Price Prediction with a Train/Test Split Overview

### Objective

Train a univariate Linear Regression model using Scikit-Learn to predict residential sale prices from lot area (`LotArea`). Evaluate the model on a held-out test set to obtain a more realistic estimate of its performance on unseen data.

### Workflow and Architecture

1. **Data Loading and Inspection:** Load the housing dataset and inspect its dimensions and columns.
2. **Missing-Value Handling:** Remove rows with missing values to prepare the data for modeling.
3. **Feature and Target Selection:** Use `LotArea` as the single input feature (`X`) and `SalePrice` as the target (`y`).
4. **Train/Test Split:** Split the observations into training and test sets using an 80/20 ratio and a fixed random state for reproducibility.
5. **Model Training and Prediction:** Fit Scikit-Learn's `LinearRegression` model on the training set and generate predictions for the test set.
6. **Model Evaluation:** Calculate MSE, MAE, RMSE, MAPE, and R² using the held-out test observations.
7. **Interactive Prediction:** Accept a lot-area value and use the fitted model to estimate a sale price.
8. **Result Interpretation:** Assess the limitations of using `LotArea` alone and identify the need to explore additional predictive features.

### Results and Interpretation

On the held-out test set, the model achieved an R² score of approximately **0.063**, an MAE of approximately **59,875**, an RMSE of approximately **84,789**, and a MAPE of approximately **39.3%**. These results indicate that `LotArea` alone has limited predictive power for `SalePrice`.

Project 09 evaluated the model on its training data, while Project 10 uses a held-out test set. Because the evaluation procedures differ, their metrics should not be treated as a direct model-to-model comparison. The test-set evaluation in Project 10 provides a more informative estimate of performance on unseen data.

### Skills and Technologies

- **Language:** Python 3
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning:** Scikit-Learn (`LinearRegression`, `train_test_split`)
- **Evaluation:** MSE, MAE, RMSE, MAPE, R²
- **Tools:** Jupyter Notebook, Git, GitHub

---
## Project 11: Robust Linear Regression with Huber Regressor & Comparison

### Objective

Compare standard Linear Regression with Huber Regression for predicting house prices. The experiment uses `LotArea` as the input feature and `SalePrice` as the target.

### Workflow

1. **Data Preparation:** Load the house price dataset and select `LotArea` and `SalePrice`.
2. **Train/Test Split:** Divide the data into training and testing sets.
3. **Model Training:** Train `LinearRegression` and `HuberRegressor` using the training data.
4. **Model Evaluation:** Evaluate both models on the same test set using Mean Squared Error (MSE) and R².
5. **Result Comparison:** Compare the evaluation metrics to determine which model performed better in this experiment.

### Results and Interpretation

On the held-out test set, Linear Regression achieved an MSE of approximately **610,454,639.94** and an R² score of approximately **0.0411**. Huber Regression achieved an MSE of approximately **638,153,757.70** and an R² score of approximately **-0.0024**.

Based on these metrics, Linear Regression performed better than Huber Regression in this experiment: it had a lower MSE and a higher R² score. However, both models used only `LotArea` to predict `SalePrice`, and the results indicate that this single feature has limited predictive power.

Huber Regression is designed to be less sensitive to large residuals, but it does not necessarily outperform standard Linear Regression on every dataset.

### Difference from Project 10

Project 10 focuses on training and evaluating a Linear Regression model using a train/test split. Project 11 builds on that workflow by comparing Linear Regression with Huber Regression on the same feature and test set.

### Skills and Technologies

- **Language:** Python 3
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, Linear Regression, Huber Regression
- **Model Evaluation:** MSE, R²
- **Tools:** Jupyter Notebook, Git, GitHub

---
## Project 12: SGD Regressor on Synthetic Data & Evaluation Analysis

### Objective
Implement Stochastic Gradient Descent (`SGDRegressor`) on a univariate synthetic dataset generated with Gaussian noise, examine regression fit visually, and evaluate baseline training performance metrics. The project deliberately demonstrates the pitfalls of omitting data scaling and train-test splits, illustrating why overly optimistic metrics can reflect data leakage and overfitting rather than true generalization.

### Workflow & Key Concepts
1. **Synthetic Data Generation:** Generates a controlled single-feature dataset ($N=50$) using Scikit-Learn's `make_regression` with target noise ($\sigma = 5$).
2. **Model Training via SGD:** Fits an unregularized/default `SGDRegressor` directly on raw feature values without applying feature normalization.
3. **Visual Verification:** Plots the raw data points alongside the fitted linear regression trajectory using Matplotlib.
4. **Performance Evaluation:** Computes standard regression evaluation metrics ($R^2$, MSE, MAE, RMSE, MAPE) on the training set.
5. **Critical Assessment & Limitations:** Highlights the methodological risks of evaluating models strictly on training data without a held-out test set or cross-validation.

### Evaluation Results & Diagnostics

| Metric | Score / Value | Interpretation |
| :--- | :--- | :--- |
| **$R^2$ Score** | ~0.9936 | Appears exceptionally strong, but is overly optimistic due to evaluating directly on training samples. |
| **Mean Squared Error (MSE)** | ~20.76 | Reflects average squared residual variance aligned with synthetic generator noise. |
| **Mean Absolute Error (MAE)** | ~3.58 | Average absolute deviation between predictions and training ground truth. |
| **Root Mean Squared Error (RMSE)** | ~4.56 | Square root of MSE; penalizes larger residual deviations in target scale. |
| **Mean Absolute Percentage Error (MAPE)** | ~0.185 (18.5%) | Relative average percentage prediction discrepancy across samples. |

### Technical Takeaway & Best Practices
- **Overfitting Risk & Data Leakage:** Achieving $R^2 \approx 0.99$ on small synthetic datasets without a held-out validation set hides true generalization errors. In real-world workflows, a strict train/test split or K-Fold validation is essential.
- **Importance of Feature Scaling:** `SGDRegressor` optimizes weights via iterative gradient steps and is mathematically sensitive to feature scales. While standard scaling was imported (`StandardScaler`), omitting it in gradient-based algorithms can cause slower convergence or numerical instability on multi-scale datasets.

---
## Project 13: Regularized Regression Models with a Noise Feature

### Objective
Explore how adding a random noise feature affects regression models with different regularization methods. The project generates a synthetic dataset, fits `SGDRegressor` on the original feature, then adds a random feature and compares the fitted predictions and coefficients of `Lasso`, `Ridge`, and `ElasticNet`.

### Workflow & Key Concepts
1. **Synthetic Data Generation:** Generates a single-feature regression dataset ($N=50$) using Scikit-Learn's `make_regression` with target noise ($\sigma = 5$).
2. **Baseline SGD Regression:** Fits `SGDRegressor` using the original feature and examines its predictions.
3. **Adding a Noise Feature:** Creates an additional random feature with `np.random.random(50)` and combines it with the original feature. In the resulting matrix, the first column is the random feature and the second column is the original feature.
4. **Regularized Model Training:** Fits `Lasso`, `Ridge`, and `ElasticNet` on the two-feature dataset to examine their predictions and learned coefficients.
5. **Visual Comparison:** Plots the models’ predictions and examines their coefficients to compare how the regularized models behave with the added noise feature.

### Evaluation Results & Diagnostics

| Model / Diagnostic | Result | Interpretation |
| :--- | :--- | :--- |
| **SGDRegressor** | Visualized | Fitted on the original feature; no numerical evaluation metrics are reported. |
| **Lasso** | Visualized | Fitted on the original and random features; predictions and coefficients are examined. |
| **Ridge** | Visualized | Fitted on the original and random features; predictions and coefficients are examined. |
| **ElasticNet** | Visualized | Fitted on the original and random features; predictions and coefficients are examined. |
| **Numerical Metrics** | Not reported | The shown code does not calculate metrics such as $R^2$, MSE, MAE, RMSE, or MAPE. |

### Technical Takeaway & Best Practices
- **Effect of a Noise Feature:** Adding an unrelated random feature makes it possible to inspect how each regularization model assigns coefficients when given a potentially uninformative input. The coefficient values and prediction plots should be interpreted as observations from this dataset, not as proof that a model always removes noise.
- **Comparing Regularization Methods:** `Lasso`, `Ridge`, and `ElasticNet` apply different forms of regularization. Comparing their fitted coefficients and predictions helps illustrate how their behavior differs on the same feature set.
- **Reproducibility:** `random_state=42` in `make_regression` makes the generated regression data reproducible, but the added feature created with `np.random.random(50)` is not fixed by that argument. Therefore, the noise feature—and potentially the model results—can change between runs.
- **Evaluation Limitation:** The models are fitted and examined on the generated data; the shown workflow does not include a train/test split or report held-out evaluation metrics. The plots and coefficients describe the fitted data, but do not establish generalization performance.

---

## Project 14: Diabetes Regression with SGD and Lasso Regularization

### Objective
Apply `SGDRegressor` to the Scikit-Learn Diabetes dataset, evaluate its regression performance on training and testing data, and use `Lasso` regularization to examine how an L1 penalty affects feature coefficients.

### Workflow & Key Concepts
1. **Dataset Loading and Inspection:** Loaded the Diabetes dataset with `load_diabetes` and inspected its feature data using a pandas DataFrame.
2. **Feature and Target Preparation:** Retrieved the feature matrix `X` and continuous target `y` using `load_diabetes(return_X_y=True)`.
3. **Train-Test Split:** Divided the data into training and testing subsets with `train_test_split` to evaluate the model on held-out samples.
4. **Feature Scaling:** Used `StandardScaler`, fitting it on the training features and applying the fitted transformation to both training and testing data.
5. **SGD Regression:** Trained an `SGDRegressor` on the scaled training data and generated predictions for both data subsets.
6. **Model Evaluation:** Compared training and testing performance using MSE, RMSE, MAE, MAPE, and R².
7. **Lasso Regularization:** Trained a `Lasso` model with an L1 penalty and inspected its learned coefficients.

### Evaluation & Observations
The model was evaluated on both training and testing data using multiple regression metrics. Comparing the two sets of results helps assess how well the model generalizes to unseen samples.

The coefficient of determination, R², describes how much of the target variation is explained by the model. Error metrics such as MSE, RMSE, and MAE summarize prediction errors in different ways. MAPE expresses error as a relative percentage; its interpretation should be considered carefully for targets whose values may be close to zero.

### Technical Takeaways
- **Scaling for Gradient-Based Models:** Standardizing features helps `SGDRegressor` optimize more consistently when input features have different scales.
- **Avoiding Data Leakage:** The scaler should be fitted only on the training data. The same fitted scaler is then used to transform the test data.
- **Train-Test Comparison:** Evaluating both subsets provides a useful view of model fit and generalization; neither score alone gives the full picture.
- **Interpreting Lasso Coefficients:** Lasso shrinks coefficients through an L1 penalty. A coefficient’s magnitude indicates the strength of its contribution within the fitted model, while its sign indicates the direction of the relationship.
- **Feature Selection:** Lasso can set some coefficients exactly to zero, but this depends on the data and the chosen regularization strength. A small coefficient is not automatically zero or proof that a feature is unimportant in every context.

---
## Project 15: Diabetes Regression & Lasso Feature Selection

### Objective
Fit an SGD-based linear model on the Scikit-Learn Diabetes dataset, evaluate prediction performance across train, test, and pooled datasets using multiple error and goodness-of-fit metrics, and leverage Lasso (L1) regularization to perform feature selection by identifying active non-zero predictor coefficients.

### Workflow & Key Concepts
1. **Dataset Loading & Formatting**: Loaded the Diabetes benchmark dataset into a pandas DataFrame and extracted the predictor matrix and target vector using `load_diabetes(return_X_y=True, as_frame=True)`.
2. **Train-Test Partitioning**: Partitioned the observations into an 80% training split and a 20% held-out test split with sample shuffling (`shuffle=True`).
3. **SGD Regression Modeling**: Configured `SGDRegressor` using iterative learning rate control, an L2 default penalty, and convergence criteria (`early_stopping=True`, `tol=1e-6`, `n_iter_no_change=20`).
4. **Residual Inspection**: Plotted prediction residual differences on the training set to observe model behavior and baseline fit.
5. **Multi-Subset Metric Evaluation**: Assessed model performance comprehensively across the full dataset, training subset, and test subset using:
   - Mean Squared Error (MSE)
   - Mean Absolute Error (MAE)
   - Mean Absolute Percentage Error (MAPE)
   - Root Mean Squared Error (RMSE)
   - Coefficient of Determination (R²)
6. **Lasso Regularization**: Trained a `Lasso` estimator (`alpha=0.05`) to apply L1 penalty shrinkage directly on feature weights.
7. **Feature Selection**: Inspected coefficient vector sparsity (`coef_`), isolated indices of non-zero predictors (`sex`, `bmi`, `bp`, `s1`, `s3`, `s5`, `s6`), and extracted the retained feature subset.

### Evaluation & Observations
- Evaluating the model across separate training and testing subsets highlighted generalization performance on unseen samples compared to baseline pooled data metrics.
- Comparing error metrics (MSE, MAE, RMSE) and goodness-of-fit ($R^2$) between train and test partitions confirmed consistent model stability without extreme variance inflation.
- Lasso regularization drove selected weak or redundant feature coefficients toward zero, verifying L1 penalty effectiveness as an automated feature-selection mechanism for linear estimators.

### Technical Takeaways
- **Evaluating Across Partitions**: Monitoring metrics across both train and test splits is essential to detect overfitting that pooled whole-dataset evaluation typically hides.
- **Metric Diversity**: Using $R^2$ together with scale-dependent metrics (MSE, RMSE, MAE) and percentage-based metrics (MAPE) provides a complete picture of residual dispersion and relative predictive accuracy.
- **L1 Sparsity for Feature Selection**: Unlike L2 regularization (Ridge) which merely scales down weights, L1 regularization (Lasso) can force coefficients to exactly zero, isolating a sparse subset of informative explanatory variables.
- **Dimensional Alignment**: Feature filtering through Lasso requires matching selected column indices identically between training and inference data pipelines to maintain input dimensional consistency.

---

## Project 16: Diabetes Hyperparameter Tuning via GridSearchCV Overview

### Objective
Systematically identify the optimal hyperparameter configuration for a Stochastic Gradient Descent Regressor (`SGDRegressor`) on the Scikit-Learn Diabetes dataset, preventing underfitting and premature convergence while evaluating cross-validation generalization performance.

### Workflow and Architecture
1. **Data Preprocessing & Splitting:** Partitioned the standardized Diabetes feature matrix into an 80/20 train-test ratio.
2. **Search Space Formulation:** Constructed a structured grid exploring learning rates (`eta0`), convergence criteria (`tol`, `max_iter`), and early stopping patience (`n_iter_no_change`).
3. **Cross-Validated Grid Search:** Fitted candidate models across 5 folds scored against the $R^2$ metric, utilizing parallel CPU scheduling (`n_jobs=-1`) for fast execution.
4. **Model Selection:** Extracted the best-performing estimator and optimal parameter dictionary.

### Optimal Hyperparameters Found
* **Initial Learning Rate (`eta0`):** `0.1`
* **Maximum Iterations (`max_iter`):** `100`
* **Tolerance (`tol`):** `0.001`
* **Patience (`n_iter_no_change`):** `5`

### Technical Takeaways
* **Automated Optimization vs. Manual Tuning:** `GridSearchCV` eliminates guesswork by systematically evaluating model permutations across independent data folds.
* **Sensitivity to Learning Rate:** SGD convergence is heavily influenced by `eta0`; a balanced learning rate prevents both gradient explosion and slow plateauing.
* **Computational Efficiency:** Leveraging parallel jobs (`n_jobs=-1`) reduces hyperparameter search time when evaluating multiple cross-validation folds.
---
## Project 17: Caltech-101 Visual Object Classifier using HOG & Tuned SVM Overview

### Objective

Classify real-world multi-class images from the benchmark Caltech-101 dataset by building an end-to-end Classical Computer Vision and Machine Learning pipeline, utilizing aspect-ratio-preserving padding, dense Histogram of Oriented Gradients (`HOG`) feature descriptors, and hyperparameter optimization via `GridSearchCV` on a Support Vector Machine (`SVC`) classifier.

### Workflow and Architecture

1. **Dataset Ingestion & Class Cleaning:** Ingested 102 category directories from the Caltech-101 dataset, filtered out the background category (`BACKGROUND_Google`), and retained 101 distinct visual object classes comprising 8,677 total images.
2. **Aspect-Ratio-Preserving Preprocessing:** Addressed diverse image resolutions by resizing while preserving native aspect ratios through proportional scaling and zero-padding (letterboxing) to a standardized shape of $128 \times 128$ pixels in single-channel grayscale (`cv2.cvtColor`, `cv2.resize`, `cv2.copyMakeBorder`).
3. **Dense Feature Extraction (`HOG`):** Computed directional gradient histograms using `skimage.feature.hog` with `orientations=9`, `pixels_per_cell=(16, 16)`, and `cells_per_block=(2, 2)`, producing a uniform, compact 8,100-dimensional numerical representation per image (`(8677, 8100)`).
4. **Data Splitting & Feature Scaling:** Stratified the dataset into training (80%) and testing (20%) partitions via `train_test_split`, followed by zero-mean unit-variance feature standardization using `StandardScaler`.
5. **Hyperparameter Tuning & Optimization:** Conducted systematic cross-validated parameter optimization via `GridSearchCV` across kernel types (`'rbf'`, `'linear'`), regularization penalty $C \in [1, 10]$, and kernel coefficient $\gamma \in [\text{'scale'}, 0.01]$ to identify the optimal margin configuration.
6. **Per-Class Granular Evaluation:** Computed model test performance (~43.3% multi-class accuracy across 101 challenging categories) and generated a structured Pandas DataFrame mapping file names, true classes, model predictions, and confidence percentages.

### Skills and Technologies

- **Languages:** Python 3
- **Data Manipulation:** NumPy, Pandas
- **Computer Vision & Image Processing:** OpenCV (`cv2`), Scikit-Image (`skimage.feature.hog`), PIL
- **Machine Learning & Model Tuning:** Scikit-Learn (`SVC`, `GridSearchCV`, `StandardScaler`, `train_test_split`, `classification_report`)
- **Visualization:** Matplotlib
- **Tools:** Google Colab, Jupyter Notebook, Git, GitHub

### Output and Example Results

The trained RBF-kernel SVM classifier ($C=10, \gamma=\text{'scale'}$) achieved ~43.3% multi-class accuracy across 101 visual classes on the test set. Class-level granular analysis revealed distinct performance groupings: 10 high-performing classes (>70% accuracy) characterized by rigid geometry and high contrast (e.g., motorbikes, airplanes), 9 moderate-performing classes (30% to 70%), and 82 challenging classes (<30%) influenced by strong intra-class variance and Caltech-101 sample count imbalance.

---

## Project 18: Density-Based Spatial Clustering (DBSCAN) Overview

### Objective
Implement an unsupervised density-based spatial clustering pipeline using DBSCAN on synthetic Gaussian distributions, demonstrating arbitrary cluster identification without predefining cluster counts ($k$), while automatically filtering sparse anomalies and noise points.

### Workflow and Architecture
1. **Synthetic Data Synthesis**: Generating isotropic 2D Gaussian point distributions using `make_blobs` with controlled variance and sample density.
2. **Ground-Truth Exploration**: Mapping coordinate features via 2D scatter plots to observe spatial separation and class overlap.
3. **Density-Based Modeling**: Fitting `DBSCAN` with defined maximum neighborhood radius ($\varepsilon = 0.4$) and density threshold (`min_samples = 4`).
4. **Cluster Assignment & Noise Segregation**: Extracting dense core clusters and segregating outlier samples assigned to label `-1`.
5. **Categorical Color Mapping**: Visualizing clustered coordinate spaces using the `viridis` colormap to evaluate boundary discrimination.

### Skills and Technologies
- **Languages**: Python 3
- **Machine Learning**: Scikit-Learn (DBSCAN, make_blobs)
- **Data Manipulation**: NumPy (Array Slicing, Boolean Indexing)
- **Data Visualization**: Matplotlib (2D Scatter Plots, Colormaps)
- **Tools**: Jupyter Notebook, Git, GitHub

---

## Project 19: Optimal K Selection via Elbow Method Overview

### Objective
Implement an unsupervised hyperparameter optimization workflow using the Elbow Method to determine the optimal cluster count ($K$) in K-Means clustering, analyzing Within-Cluster Sum of Squares (WCSS / Inertia) across multiple centroid configurations.

### Workflow and Architecture
1. **Synthetic Data Synthesis**: Generating isotropic 2D Gaussian cluster distributions using `make_blobs` with known cluster centers and standard deviation.
2. **Exploratory Spatial Mapping**: Rendering coordinate feature scatter plots to evaluate spatial density and cluster boundaries.
3. **Iterative K-Means Modeling**: Fitting independent `KMeans` estimators across an evaluation range of $K \in [1, 10]$ with fixed random seeds for reproducible convergence.
4. **WCSS / Inertia Extraction**: Computing intra-cluster squared Euclidean distances (`inertia_`) per candidate model to evaluate clustering compactness.
5. **Elbow Curve Diagnostics**: Plotting inertia progression against cluster counts to identify the geometric inflection point indicating the most parsimonious $K$.

### Skills and Technologies
- **Languages**: Python 3
- **Machine Learning**: Scikit-Learn (KMeans, make_blobs)
- **Data Manipulation**: NumPy (Array Operations)

---
# Project 20: Multi-Class Face Recognition via AdaBoost Classifier

## Project Overview
This project implements a multi-class face classification pipeline on the benchmark **Olivetti Faces** dataset using an ensemble **AdaBoostClassifier** powered by Decision Tree base estimators. It processes high-dimensional flattened image tensors (4,096 features per sample across 40 distinct subjects) to evaluate the performance of boosting methods on raw pixel space.

## Key Objectives:
- Load and inspect the Olivetti Faces dataset (400 samples, 64x64 grayscale images flattened to 4,096 features, 40 classes).
- Perform stratified train-test splitting (80/20 ratio) to preserve class distribution across folds.
- Construct and configure an ensemble AdaBoost model (`AdaBoostClassifier` with 100 estimators and Decision Tree base learners).
- Evaluate multi-class performance using classification reports (`precision`, `recall`, `f1-score`) and visualize error patterns via Seaborn confusion matrix heatmaps.

## Skills and Technologies:
- **Languages:** Python 3
- **Data Manipulation:** NumPy, Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (`fetch_olivetti_faces`, `train_test_split`, `AdaBoostClassifier`, `DecisionTreeClassifier`, `classification_report`, `confusion_matrix`)
- **Tools:** Jupyter Notebook, PyCharm, Git, GitHub

---
# Project 21: High-Accuracy Face Recognition via Linear Support Vector Classifier (SVC)

## Project Overview
This project explores high-dimensional multi-class image classification on the **Olivetti Faces** dataset using a **Linear Support Vector Classifier (SVC)**. Given the high-dimensional sparse nature of flattened pixel vectors (4,096 dimensions), linear SVMs excel at finding optimal hyperplane margins between distinct facial classes, achieving exceptional classification accuracy (97%).

## Key Objectives:
- Initialize and preprocess the Olivetti Faces image benchmark (400 samples, 4,096 flattened pixel features, 40 classes).
- Execute stratified 80/20 train-test partitioning to ensure balanced evaluation across all 40 subjects.
- Fit a Support Vector Classifier with a linear kernel (`SVC(kernel='linear', C=1.0)`) to the high-dimensional feature space.
- Generate comprehensive classification metrics and visualize multi-class prediction accuracy using Seaborn confusion matrix heatmaps.

## Skills and Technologies:
- **Languages:** Python 3
- **Data Manipulation:** NumPy, Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (`fetch_olivetti_faces`, `train_test_split`, `SVC`, `classification_report`, `confusion_matrix`)
- **Tools:** Jupyter Notebook, PyCharm, Git, GitHub

- **Data Visualization**: Matplotlib (Line Plots, Markers, Coordinate Scatters)
- **Tools**: Jupyter Notebook, Git, GitHub
