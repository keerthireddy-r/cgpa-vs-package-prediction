# cgpa-vs-package-prediction

1. **Project Title**

   * CGPA vs Package Linear Regression

2. **Project Overview**

   * Brief description: Predict student placement package based on CGPA using **simple linear regression**.
   * Highlight main goal: Understand correlation and make predictions.

3. **Dataset**

   * Source: kaggle dataset
   * Columns:

     * `cgpa` – Student CGPA
     * `package` – Placement package (LPA)
   * Note: Check for missing values before training

4. **Tools / Libraries Used**

   * Python
   * Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `sklearn`

5. **Methodology / Steps**

   * Load and inspect data
   * Visualize CGPA vs Package (scatter plot)
   * Create bins for stratified train-test split
   * Split data into train and test sets
   * Train a **Linear Regression** model
   * Predict test data
   * Evaluate model with **R² score**
   * Plot regression line

6. **Results / Findings**

   * R² score (model accuracy)
   * Example prediction (e.g., CGPA=5.0 → predicted package)
   * Regression line shows correlation trend


