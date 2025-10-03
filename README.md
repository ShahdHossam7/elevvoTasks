# Machine Learning Internship Tasks 

This repository contains solutions for **Machine Learning tasks** from the internship program.  
The tasks cover supervised and unsupervised learning, recommendation systems, and time series forecasting.  

---

## Completed Tasks

### Task 3: Forest Cover Type Classification
- **Goal**: Predict the type of forest cover based on cartographic and environmental features.
- **Steps**:
  - Preprocessed data and handled categorical variables.
  - Trained multi-class classification models (Random Forest, XGBoost).
  - Visualized results with confusion matrix and feature importance.
- **Bonus**: Hyperparameter tuning and model comparison.

---

### Task 4: Loan Approval Prediction
- **Goal**: Predict whether a loan application will be approved.
- **Steps**:
  - Cleaned dataset and encoded categorical features.
  - Trained models on imbalanced data.
  - Evaluated performance using precision, recall, and F1-score.
- **Bonus**: Applied SMOTE and compared logistic regression vs. decision tree.

---

### Task 5: Movie Recommendation System
- **Goal**: Recommend movies to users based on similarity.
- **Steps**:
  - Built a user-item matrix from MovieLens dataset.
  - Computed similarity scores and recommended unseen movies.
  - Evaluated recommendations using precision at K.
- **Bonus**: Implemented item-based collaborative filtering.

---

### Task 6: Music Genre Classification
- **Goal**: Classify songs into genres using audio features.
- **Steps**:
  - Extracted MFCCs and spectrograms with Librosa.
  - Trained classifiers (tabular + CNN-based).
  - Evaluated models on GTZAN dataset.
- **Bonus**: Used transfer learning on spectrogram images.

---

### Task 7: Sales Forecasting
- **Goal**: Predict future sales based on historical data.
- **Steps**:
  - Created time-based features (day, month, lag values).
  - Trained regression models to forecast next period sales.
  - Plotted actual vs. predicted values over time.
- **Bonus**: Applied rolling averages, seasonal decomposition, and compared XGBoost/LightGBM.

---

## Tools & Libraries
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- XGBoost / LightGBM  
- Librosa (for audio tasks)  
- TensorFlow / Keras (for deep learning tasks)  

---

## 📂 Project Structure
