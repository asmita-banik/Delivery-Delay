# E-Commerce Delivery Delay Prediction

### (Using Machine Learning)

*Machine Learning – Project Based Learning (PBL)*

A Machine Learning project focused on predicting the likelihood of e-commerce delivery delays using shipment details, customer information, product characteristics and a Random Forest classification algorithm.

## Academic Information

| **Field** | **Details** |
|---|---|
| University | Brainware University |
| Course | BCA (MAWT) |
| Student Name | Asmita Banik |
| Student Code | BWU/BCM/24/011 |
| Subject | Machine Learning |
| Project Type | Project Based Learning (PBL) |
| Project Topic | E-Commerce Delivery Delay Prediction |

## Project Overview

Delivery delays are a major challenge in the e-commerce industry that can affect customer satisfaction and business performance.

This project uses Machine Learning techniques to analyze shipping data and predict whether an order is likely to be delivered on time or delayed.

The system uses a Random Forest Classifier to identify delivery delay risks based on various shipment and customer-related parameters.

It also provides an interactive prediction interface where users can enter order details and obtain an estimated delivery delay probability.

## Objectives

* Analyze e-commerce shipping and delivery data.
* Perform data cleaning and preprocessing.
* Handle missing values and duplicate records.
* Encode categorical variables and scale numerical features.
* Train a Random Forest classification model.
* Evaluate model performance using classification metrics.
* Predict the probability of delivery delays.
* Develop an interactive delivery delay prediction interface.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* KaggleHub
* Jupyter Notebook
* IPyWidgets
* IPython

## Dataset

**E-Commerce Shipping Dataset**

Source: [Kaggle – E-Commerce Shipping Data](https://www.kaggle.com/datasets/prachi13/e-commerce-shipping-data)

The project attempts to download the dataset automatically using KaggleHub.

If the Kaggle dataset is unavailable, the system automatically generates a synthetic shipping dataset containing 6,000 records and 12 columns.

The recorded project execution uses the synthetic fallback dataset.

### Dataset Features

* ID
* Warehouse Block
* Mode of Shipment
* Customer Care Calls
* Customer Rating
* Cost of the Product
* Prior Purchases
* Product Importance
* Gender
* Discount Offered
* Weight in Grams
* Reached on Time (Target Variable)

The ID column is removed before model training because it is not required for prediction.

### Target Variable

The notebook transforms the target variable into two delivery status categories:

* 0 = On Time
* 1 = Delayed

### Dataset Distribution

| **Delivery Status** | **Number of Records** | **Percentage** |
|---|---:|---:|
| On Time | 2,884 | 48.07% |
| Delayed | 3,116 | 51.93% |
| Total | 6,000 | 100% |

## Data Preprocessing

The following preprocessing techniques are applied before model training:

* Removal of duplicate records.
* Removal of unnecessary ID column.
* Median imputation for numerical missing values.
* Most frequent value imputation for categorical missing values.
* StandardScaler for numerical feature scaling.
* One-Hot Encoding for categorical variables.
* Stratified training and testing split (80:20).
* ColumnTransformer for combining preprocessing operations.

## Machine Learning Algorithm

This project implements the Random Forest classification algorithm.

### Random Forest Classifier

Random Forest is an ensemble Machine Learning algorithm that combines multiple decision trees to generate a classification result.

The model uses the following configuration:

* Number of decision trees: 200
* Maximum tree depth: 12
* Balanced class weights
* Random state: 42
* Parallel processing using all available CPU cores

A Scikit-learn Pipeline combines data preprocessing and model training into a single workflow.

## Project Workflow

1. Automatic dataset acquisition and loading.
2. Synthetic dataset generation if the download fails.
3. Data exploration and summary statistics.
4. Data cleaning and duplicate removal.
5. Target variable transformation.
6. Missing value handling.
7. Numerical feature scaling.
8. Categorical feature encoding.
9. Training and testing split (80:20).
10. Random Forest model training.
11. Model performance evaluation.
12. Classification report generation.
13. Confusion matrix visualization.
14. Interactive delivery delay risk prediction.

## Model Evaluation

The model is evaluated using the following performance metrics:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Average Precision Score (reported as PR-AUC)
* Classification Report
* Confusion Matrix

### Model Performance

The following results were obtained during the project execution using the synthetic dataset:

| **Evaluation Metric** | **Result** |
|---|---:|
| Accuracy | 62% |
| ROC-AUC Score | 67.03% |
| Average Precision Score | 68.14% |
| Weighted Average Precision | 62% |
| Weighted Average Recall | 62% |
| Weighted Average F1-Score | 62% |

### Classification Report

| **Delivery Status** | **Precision** | **Recall** | **F1-Score** | **Support** |
|---|---:|---:|---:|---:|
| On Time | 0.59 | 0.67 | 0.63 | 577 |
| Delayed | 0.65 | 0.58 | 0.61 | 623 |

**Implemented Model:** Random Forest Classifier

**Training Records:** 4,800

**Testing Records:** 1,200

## Data Visualization

The project uses Matplotlib and Seaborn to visualize model performance.

A confusion matrix heatmap is generated to compare actual delivery statuses with predicted delivery statuses.

It helps identify correct predictions and classification errors made by the model.

## Interactive Prediction System

The project includes an interactive delivery delay prediction interface using IPyWidgets.

Users can enter the following details:

* Warehouse Block
* Mode of Shipment
* Product Priority Level
* Product Cost
* Discount Offered
* Product Weight
* Customer Support Calls
* Prior Purchases
* Customer Rating
* Delay Alert Cutoff

The trained model processes the entered values and generates the following results:

* Predicted Delivery Delay Probability
* Selected Delay Alert Cutoff
* Predicted Delivery Risk Status

The interface displays one of the following statuses:

* **HIGH DELAY RISK:** Order Likely to Be Late.
* **ON-TIME LIKELY:** Order Expected Within SLA.

Users can also adjust the delay alert cutoff to control the threshold used for identifying high-risk deliveries.

## Applications

* E-commerce delivery management.
* Supply chain and logistics management.
* Shipment risk analysis.
* Warehouse management.
* Customer satisfaction improvement.
* Early identification of potential delivery delays.

## Project Limitations

* The recorded model evaluation is based on synthetic shipping data.
* Model performance may vary when trained on real-world shipping data.
* Predictions are estimates and do not guarantee actual delivery outcomes.
* Further model optimization and testing are required before real-world deployment.

## Future Enhancements

* Train and evaluate the model using real-world shipping data.
* Compare multiple Machine Learning classification algorithms.
* Improve model accuracy through hyperparameter tuning.
* Add feature importance visualization.
* Save the trained model using Joblib.
* Develop a web-based delivery prediction application.
* Integrate real-time shipment tracking data.

## How to Run

1. Download or clone this repository.
2. Open `pbl_ml2.ipynb` using Jupyter Notebook, Google Colab or Kaggle Notebook.
3. Install the required dependencies using the following command:

```bash
pip install kagglehub pandas numpy scikit-learn matplotlib seaborn ipywidgets
```

4. Execute the notebook cells.
5. Allow KaggleHub to download the dataset.
6. If the download fails, the system automatically generates a synthetic dataset.
7. Explore the model evaluation results and confusion matrix.
8. Enter shipment details in the interactive prediction interface.
9. Click the **Predict Delay Risk** button to obtain the prediction.

## Repository Contents

```text
E-Commerce-Delivery-Delay-Prediction/
│
├── pbl_ml2.ipynb
└── README.md
```

## Conclusion

This project demonstrates how Machine Learning can be applied to e-commerce logistics and delivery risk prediction.

The Random Forest Classifier analyzes various shipment and customer-related factors to estimate the probability of delivery delays.

The interactive prediction system provides a simple and user-friendly approach to identifying potential delivery risks.

This project is developed for academic and educational purposes.

---

**Developed by:** Asmita Banik  
**Student Code:** BWU/BCM/24/011  
**Course:** BCA (MAWT)  
**University:** Brainware University  

*Machine Learning – Project Based Learning (PBL)*
