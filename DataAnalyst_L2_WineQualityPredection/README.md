# 🍷 Wine Quality Prediction using Machine Learning

## 📖 About the Project
chemical
This project aims to predict the quality of red wine using Machine Learning techniques based on its physicochemical properties.
The dataset contains various  attributes such as acidity, alcohol, pH, density, sulphates, and more, which are used to determine whether a wine is of good or bad quality.

## 🚀 Project Workflow

- Loaded and explored the Wine Quality dataset.
- Inspected the dataset structure and checked for missing values.
- Analyzed the distribution of wine quality scores.
- Performed Exploratory Data Analysis (EDA) using histograms and correlation heatmaps.
- Studied class imbalance in the target variable.
- Applied feature engineering by converting quality scores into binary classes (Good/Bad).
- Split the dataset into training and testing sets using stratified sampling.
- Trained three Machine Learning models:
  - Random Forest Classifier
  - Stochastic Gradient Descent (SGD) Classifier
  - Support Vector Classifier (SVC)
- Evaluated each model using:
  - Accuracy Score
  - Classification Report
  - Confusion Matrix
- Visualized feature importance using the Random Forest model.
- Compared the performance of all three models.

## 📊 Results

| Model | Accuracy |
|--------|----------|
| Random Forest | **94.38%** |
| Support Vector Classifier (SVC) | **90.00%** |
| SGD Classifier | **86.88%** |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ✅ Conclusion

Among the three models, **Random Forest** achieved the highest accuracy (**94.38%**) and proved to be the most suitable model for predicting wine quality. 
The project demonstrates the complete machine learning workflow, from data preprocessing and visualization to model training, evaluation, and comparison.
