AI and Machine Learning Internship – Task 1
Data Cleaning and Preprocessing
📌 Objective

The main objective of this task is to understand the process of cleaning and preprocessing the raw data for feeding it into machine learning algorithms.

📂 Dataset Used

Titanic Dataset

This dataset includes attributes of passengers like:

Age
Gender
Fare
Class
Port of Embarkation
Survival Status
🛠️ Tools and Libraries Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn


🛠️ Data Pre-processing Pipeline (5 Steps + Final Verification)
1. Dataset Loading & Inspection
- Load dataset using Pandas library
- Show initial few entries of data
- Check shape, types, and information about data

2. Imputation of Null/Missing Data
- Replace null value of Age with Median
- Replace null value of Embarked with Mode
- Drop Cabin column because too many values are missing in it

3. Encoding Categorical Data
- Encode Sex to numerical form (0 or 1)
- Perform one-hot encoding of Embarked feature

4. Normalizing Numeric Features
- Use MinMaxScaler to normalize data
- Apply normalization on Age and Fare features

5. Removing Outliers
- Detect outliers using Box plot visualization
- Remove outliers using IQR technique

✅ Final Verification
- Double-check null value imputation
- Verify the final data shape and format


Results
Missing values dealt with effectively
Categorical data encoded numerically
Features standardized correctly
Outliers detected and cleaned
Prepared dataset fit for Machine Learning
📈 Results
Dataset had missing values in Age, Cabin, and Embarked
Column 'Cabin' had many missing values and dropped from dataset
Column 'Age' had few missing values that were imputed with median
Outliers primarily existed in Fare column
Preprocessed dataset was ready for Machine Learning models
🎯 Learnings
Data Cleaning Techniques
Dealing with Missing Values
Encoding of Categorical Features
Feature Standardization
Detecting Outliers
Importance of Data Preprocessing
📁 Project Files
AI-ML-Task-1
│
├── titanic.csv
├── data_cleaning.ipynb
├── README.md
✅ Conclusion

Data preprocessing is essential in Machine Learning.
The preprocessed dataset is now ready for modeling.

👨‍💻 Author

Divya Chaudhary
AI & ML Internship Task 1
