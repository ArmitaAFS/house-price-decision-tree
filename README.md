# house-price-decision-tree
🏠 Housing Price Prediction using Decision Tree Regressor
📌 Project Objective

Predict house prices based on key property features such as number of bedrooms, bathrooms, floor area, land size, and build year.

🧠 Algorithm Overview

This project uses a Decision Tree Regressor combined with K-Fold Cross Validation to evaluate model performance.
The target variable (Price) was transformed using the Log Transform (np.log1p) to reduce the effect of extreme outliers.

🧩 Features Used

Bathrooms

Bedrooms

Floor_area

Land_Size

Build (Year)

⚙️ Workflow

Data Cleaning: Missing values were removed using dropna().

Feature Separation: Independent variables (X) and target variable (y) were defined.

Log Transformation: Applied to the price column to stabilize variance.

Model Optimization:
Used K-Fold Cross Validation to find the best hyperparameter combination:

min_samples_split

max_depth

min_impurity_decrease

Final Model Training:
The best parameters were used to train the main decision tree model.

Evaluation:
Model performance was measured using Mean Squared Error (MSE).

Feature Importance & Visualization:
The importance of each feature was printed, and the regression tree was visualized using plot_tree.

📊 Sample Results

Best Parameters: sample numbers: 4 — depth numbers: None — impurity number: 0.001

Lowest Cross-Validation MSE: 0.0774

Final Test MSE: 0.1107

Feature Importance:

Floor_area → 0.8167

Bedrooms → 0.1471

Land_Size → 0.0248

Build (Year) → 0.0090

Bathrooms → 0.0023

🌳 Visualization

The trained decision tree was plotted using Matplotlib’s plot_tree().
This visualization helps interpret how each feature contributes to predicting housing prices.

🧾 Dependencies

Python 3.x

pandas

numpy

scikit-learn

matplotlib
