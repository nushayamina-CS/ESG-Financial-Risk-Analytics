# **ESG Financial Analytics**

## **Overview**

This project explores the relationship between Environmental, Social, and Governance (ESG) risk ratings and financial market performance.

It combines S\&P 500 stock market data with company ESG ratings to prepare a unified dataset, apply machine learning models, and develop an interactive financial analytics dashboard.

The project aims to make ESG and financial information easier to explore, analyze, and understand.

## **Project Components**

### **1\. Data Collection and Merging**

* Combines S\&P 500 stock market data with company ESG risk ratings.  
* Matches financial and ESG information using company stock tickers.  
* Prepares a unified dataset for further analysis.

### **2\. Data Cleaning and Preprocessing**

* Handles missing values and duplicate records.  
* Standardizes column names and data types.  
* Removes incomplete or invalid records.  
* Prepares the dataset for machine learning and visualization.

### **3\. Machine Learning**

* Applies multiple machine learning algorithms to classify companies based on their ESG risk levels.  
* Compares models such as Random Forest, LightGBM, CatBoost, XGBoost, Linear SVC, and MLP.  
* Explores ensemble learning approaches to evaluate model performance.  
* Uses accuracy, precision, recall, F1-score, and execution time for model comparison.

### **4\. Interactive ESG Dashboard**

* Developed using Streamlit.  
* Explores ESG ratings alongside stock market performance.  
* Visualizes stock prices, volatility, trading volume, and environmental, social, and governance risk scores.  
* Provides company, year, and ESG-level filters.  
* Includes financial metrics, company rankings, and CSV export functionality.  
* Includes a separate stock-price prediction component using LightGBM regression.

## **Technologies Used**

* Python  
* Pandas  
* NumPy  
* Scikit-learn  
* LightGBM  
* XGBoost  
* CatBoost  
* Streamlit  
* Plotly  
* Statsmodels

## **Repository Structure**

```
ESG-Financial-Analytics/
├──README.md
├──End-to-End Pipeline for ESG Financial Risk Level Prediction.png
├──ESG Dashboard_page-0001.jpg
├── esg_financial_visual_analytics_preprocessed_data.csv
└── ESG_Dashboard/
│   ├── app.py
│   ├── utils.py
│   ├── requirements.txt
│   └── dataset.csv
└── Data Preparation/
   	├──Data preparation process flowchart.png
	├── cleaning_dataset.ipynb
	├── merging_dataset.ipynb
	├── processing_dataset
	└──Raw Data/
		├──SP 500 ESG Risk Ratings.csv
		└──SP500_Data_10Y-20261225T150552Z-1-001.zip
```

*Note: The structure above represents the main project components. Dataset files and dashboard dependencies may need to be added separately.*

## **Running the Dashboard**

1. Install Python on your computer.  
2. Clone or download this repository.  
3. Open the project folder in VS Code or another Python editor.  
4. Install the required dependencies:

```
pip install -r requirements.txt
```

5. Make sure the required dataset (dataset.csv) is available in the dashboard folder.  
6. Run the dashboard:

```
streamlit run app.py
```

The dashboard will open in your web browser.

## **Project Focus**

This project brings together financial data analysis, ESG risk assessment, machine learning, and interactive data visualization to explore how sustainability-related risk information can be examined alongside stock market performance.

