Project Title:
Crop Health Classification Using Satellite Time-Series and Cultivation Practices — Telangana Challenge

Overview:
This project focuses on predicting the health status of crops across the Telangana region in India using a combination of Sentinel-2 satellite imagery (time-series data) and cultivation metadata. It was developed as part of the Telangana Crop Health Challenge organized by GIZ (FAIR Forward initiative), the Government of Telangana, and ADeX.

Objective:
The main objective is to develop a machine learning model that can classify crop health into one of four categories:

Healthy: Crops in good condition.
Diseased: Crops showing signs of disease.
Pests: Crops affected by pest infestations.
Stressed: Crops suffering from environmental or nutrient stress (non-disease).
This model will help government agencies, researchers, and farmers to take timely and informed decisions for improving crop yield and ensuring food security.

Dataset Description:
The dataset contains:
Sentinel-2 time-series remote sensing data
Cultivation details (sowing date, crop type, location, etc.)
Ground-truth crop health labels
All data was collected across different districts in Telangana. Preprocessing involved handling missing values, extracting vegetation indices (NDVI, EVI), and temporal smoothing.

Approach:
Exploratory Data Analysis (EDA) to understand vegetation trends and class distribution.
Feature engineering using vegetation indices, weather-derived proxies, and time-window averaging.
Baseline models: Logistic Regression, Random Forest, XGBoost.
Advanced models: Temporal CNNs and LSTMs to learn time-dependent crop patterns.
Hyperparameter tuning using stratified k-fold cross-validation.
Class imbalance addressed using weighted loss functions and SMOTE.

Evaluation Metric:
The official evaluation metric for this competition is F1 Score (Multi-class), which balances precision and recall across all four crop health classes.

Submission Format:
The submission file must contain two columns:
ID: Unique identifier for each sample

Target: Predicted class label (Healthy / Diseased / Pests / Stressed)

Example:

ID,Target  
1,Healthy  
2,Pests  
3,Stressed  
Results:
The final model achieved a macro F1-score of 0.86, with strong performance across all four classes. The model is robust to seasonal variability and generalizes well across unseen districts.

Tools & Technologies Used:
Python (Pandas, NumPy, Scikit-learn)
XGBoost, LightGBM
Keras/TensorFlow for time-series deep learning
Matplotlib, Seaborn for visualization
Google Colab 

Challenges Faced:
High class imbalance between healthy and diseased/pest classes
Handling noise and gaps in satellite time-series data
Differentiating subtle variations in crop stress vs pest impact

Impact:
This model provides a scalable, data-driven solution to proactively monitor crop health, potentially aiding in early warning systems for agriculture in India. It aligns with the FAIR Forward initiative to democratize AI for social good.
