# Task 1: Titanic Dataset Preprocessing & Outlier Treatment

This repository contains the completed deliverables for Task 1: Data Cleaning and Exploratory Preprocessing of the Titanic Dataset.

## 📁 Deliverables Included
1. **`titanic_cleaned.csv`**: The final preprocessed, cleaned, and standardized dataset.
2. **`outliers_before.png`**: Boxplot visualizations showing original outlier distributions in `Age` and `Fare` variables.
3. **`outliers_after.png`**: Boxplot visualizations showing corrected distributions after IQR-based outlier treatment.

## 🛠️ Preprocessing Workflow
- **Column Drop**: Removed irrelevant/redundant features (`deck`, `embark_town`, `alive`, `who`, `adult_male`, `alone`).
- **Imputation**: Handled missing `age` values using the column median, and missing `embarked` values using the mode.
- **Categorical Encoding**: Mapped binary classifications (`sex`), encoded ordinal values (`class`), and performed one-hot encoding on nominal features (`embarked_Q`, `embarked_S`).
- **Outlier Treatment**: Detected and filtered statistical anomalies in numeric variables (`Age`, `Fare`) using the standard Interquartile Range (IQR) method.
- **Feature Scaling**: Standardized numerical features (`age`, `fare`, `sibsp`, `parch`) using standard z-score normalization (`StandardScaler`).
