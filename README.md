# Healthcare_Readmission_Prediction
Machine learning model to predict 30-day hospital readmission risk for diabetic patients. Features comprehensive EDA, feature engineering, and interpretable ML with SHAP analysis.

This project develops a machine learning solution to predict 30-day hospital readmission risk for diabetic patients using electronic health record data from 130 US hospitals. The focus is on creating clinically interpretable predictions to enable targeted interventions for high-risk patients.

Business Impact: Hospital readmissions cost $25+ billion annually, with diabetic patients facing particularly high risks. This tool helps healthcare providers identify high-risk patients before discharge for targeted care transition support.

Key Features
Comprehensive EDA with clinical insights and data quality assessment

Advanced Feature Engineering transforming raw EHR data into meaningful predictors

Multiple ML Models including Logistic Regression, Random Forest, and XGBoost

Model Interpretability using SHAP values for clinical transparency

Class Imbalance Handling through strategic sampling and weighting techniques

Dataset
Source: Diabetes 130-US Hospitals Dataset from UCI Machine Learning Repository

Size: 100,000+ patient encounters, 50+ clinical features

Target: Binary classification for readmission within 30 days

Key Insights
Data Discovery
Significant class imbalance (11.2% readmission rate)

"Missing" test data actually represents clinical "test not ordered" decisions

Young diabetic patients (20-30 years) have highest readmission rates (14.3%)

Clinical Risk Factors
Insulin usage patterns show 26% higher readmission risk

Medication changes during hospitalization signal higher risk

Past healthcare utilization strongly predicts future readmissions

Model Performance
Best Model: Tuned Random Forest

ROC-AUC: 0.647

Recall: 45% (catches nearly half of actual readmissions)

Precision: 18% (clinically useful for risk stratification)

 Installation & Usage
Clone the repository

bash
git clone https://github.com/jordanshamu/Healthcare_Readmission_Prediction.git
cd Healthcare_Readmission_Prediction
Install dependencies

bash
pip install -r HRP-Requirement.txt
Run the analysis

Open notebooks/EDA, Feature Engineering, and Modeling .ipynb

Execute cells sequentially to reproduce the analysis

Technical Implementation

Technical Implementation
Technologies Used
Python: Pandas, NumPy, Scikit-learn, XGBoost

Visualization: Matplotlib, Seaborn, SHAP

Modeling: Logistic Regression, Random Forest, XGBoost

Evaluation: ROC-AUC, Precision-Recall, Classification Metrics

Key Methodologies
Clinical feature engineering and ICD-9 code grouping

Strategic handling of healthcare-specific data patterns

Model interpretability for clinical decision support

Comprehensive evaluation with healthcare context

Results & Impact
The model successfully:

Identifies high-risk patients with 45% recall

Provides interpretable risk factors using SHAP analysis

Enables targeted interventions for preventable readmissions

Demonstrates real-world clinical utility and actionability

Contributing
This is a portfolio project, but suggestions and improvements are welcome! Feel free to fork the repository and submit pull requests.

License
This project is open source and available under the MIT License.

Author
Jordan Shamukiga

LinkedIn: https://www.linkedin.com/in/jordan-shamukiga-6464502b0/

Portfolio: datascienceportfol.io/jordanshamu
