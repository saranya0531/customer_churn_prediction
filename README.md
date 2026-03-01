The Customer Churn Prediction System is a Machine Learning project that predicts whether a customer is likely to discontinue a service (churn) based on historical customer data.

The model analyzes customer behavior, service usage, and demographic details to identify high-risk customers, helping businesses take preventive actions.

🎯 Objectives

Identify customers likely to churn

Improve customer retention strategies

Build predictive models using supervised learning

Compare performance of multiple ML algorithms

📊 Dataset Details

Total Records: 15,000+ customer records

Features Included:

Customer demographics

Subscription details

Payment methods

Usage statistics

Tenure

Target Variable:

Churn (Yes / No)

Train-Test Split: 80% Training, 20% Testing

🛠️ Tech Stack

Programming Language:

Python

Data Analysis:

Pandas

NumPy

Visualization:

Matplotlib

Seaborn

Machine Learning:

Scikit-learn

Logistic Regression

Decision Tree Classifier

Database (if used):

SQL

🔄 Project Workflow

Data Collection

Data Cleaning & Preprocessing

Exploratory Data Analysis (EDA)

Feature Encoding & Scaling

Model Training

Model Evaluation

Performance Comparison

📈 Model Performance
Model	Accuracy
Logistic Regression	88%
Decision Tree	85–87%

Evaluation Metrics Used:

Accuracy

Precision

Recall

F1 Score

Confusion Matrix

The final model achieved 88% prediction accuracy.

⚠️ Challenges Faced

Handling missing values

Class imbalance in churn dataset

Feature correlation issues

Model overfitting

💡 Solutions Implemented

Applied data preprocessing techniques

Used feature selection

Tuned hyperparameters

Evaluated multiple algorithms for better performance

📂 Project Structure
customer-churn-prediction/
│
├── dataset/
├── notebooks/
│   └── churn_analysis.ipynb
├── src/
│   ├── preprocess.py
│   ├── train_model.py
│   ├── evaluate.py
│
├── model/
│   └── churn_model.pkl
│
├── requirements.txt
└── README.md
⚙️ Installation & Setup
1️⃣ Clone Repository
git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction
2️⃣ Create Virtual Environment (Optional)
python -m venv venv

Activate:

Windows

venv\Scripts\activate

Mac/Linux

source venv/bin/activate
3️⃣ Install Dependencies
pip install -r requirements.txt
▶️ Run the Project
Train Model
python train_model.py
Evaluate Model
python evaluate.py
🌍 Business Impact

Helps reduce customer attrition

Improves revenue retention

Supports data-driven decision making

Enables targeted marketing strategies

🔮 Future Improvements

Use advanced models (Random Forest, XGBoost)

Handle class imbalance using SMOTE

Deploy as a web app using Flask

Build interactive dashboard (Power BI / Streamlit)


Saranyaa
Data Analytics Intern
Python | SQL | Machine Learning | Data Analysis
