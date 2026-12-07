# Predictive-Analytics-Project-2
<img width="723" height="408" alt="image" src="https://github.com/user-attachments/assets/00329c72-0eb2-4e92-82ee-8fb77a0c7a52" />

# 📊 Customer Campaign Response Prediction (RFM + CHAID)

**A Marketing Predictive Analytics Pipeline Using IBM SPSS Modeler 18.0**

An end-to-end marketing analytics workflow combining **RFM (Recency, Frequency, Monetary) Analysis** with a **CHAID Decision Tree** to predict customer campaign responses, identify high-propensity buyers, and generate a targeted marketing contact list.

---

## 📌 Project Overview

Sending promotional campaigns to an entire customer database often results in low conversion rates, unnecessary marketing expenses, and inefficient resource allocation.

This project develops a predictive analytics solution using **IBM SPSS Modeler 18.0** to identify customers who are most likely to respond to a marketing campaign.

Using a dataset of 30,000 customers, a 10,000-record test-mailing sample was isolated to train a CHAID classification model. The trained model was then applied to the remaining customer population to identify potential campaign responders.

By analyzing customer purchasing behavior through RFM attributes, the project identifies important response patterns and generates a confidence-scored contact list for targeted marketing campaigns.

The workflow follows the **CRISP-DM methodology**, covering data understanding, preparation, modeling, evaluation, and deployment.

---

## 🎯 Project Objectives

- Analyze customer purchasing behavior using RFM attributes.
- Identify the major factors influencing marketing campaign responses.
- Build a classification model using the CHAID Decision Tree algorithm.
- Discover high-propensity customer segments.
- Apply the trained model to customers outside the test-mailing sample.
- Generate customer response predictions with confidence scores.
- Create a targeted contact list to improve marketing campaign efficiency.

---

## 🛠️ Technology Stack

| Component | Technology / Details |
|---|---|
| Analytics Platform | IBM SPSS Modeler 18.0 |
| Methodology | CRISP-DM |
| Customer Segmentation | RFM Analysis |
| Machine Learning Algorithm | CHAID Decision Tree |
| Dataset | `ACME customer and rfm data.sav` |
| Total Records | 30,000 |
| Total Fields | 12 |
| Training Subset | 10,000 records |
| Baseline Response Rate | 3.61% |
| Output Format | Flat File (`.dat`) |

---

## 📂 Dataset Description

**Dataset:** `ACME customer and rfm data.sav`

The dataset contains 30,000 customer records with 12 fields, including customer demographic information and historical purchasing behavior.

### Training Data

- Total Dataset: 30,000 records
- Test-Mailing Sample: 10,000 records
- Baseline Response Rate: 3.61%
- Remaining Customers: Scored using the trained model

### Input Features

| Feature | Description |
|---|---|
| `gender` | Customer gender |
| `monetary_value_01_01_2011` | Monetary value of customer purchases |
| `frequency_01_01_2011` | Frequency of customer purchases |
| `recency_01_01_2011` | Time since the customer's last purchase |

### Target Variable

`response_to_test_mailing_02_01_2011`

The target variable represents whether a customer responded to the test marketing campaign.

- `T` – Responded
- `F` – Did Not Respond

### Generated Scoring Fields

| Field | Description |
|---|---|
| `$R-response_to_test_mailing_02_01_2011` | Predicted campaign response |
| `$RC-response_to_test_mailing_02_01_2011` | Prediction confidence score |

---

## ⚙️ Workflow Architecture (IBM SPSS Modeler)

The project was implemented through a structured IBM SPSS Modeler stream consisting of data ingestion, customer selection, metadata preparation, model training, deployment, and output generation.

### 1. Data Ingestion & Inspection

- Imported `ACME customer and rfm data.sav` using a Statistics File source node.
- Connected a Table node to inspect the incoming dataset.
- Verified the dataset structure containing 30,000 records and 12 fields.

### 2. Test-Mailing Isolation

- Added a Select node named `in test mailing`.
- Isolated the 10,000 test-mailing customer records.
- Verified the selected subset using a downstream Table node.

### 3. Metadata & Role Configuration

- Added a Type node and configured field metadata using the Read Values option.
- Assigned the following fields as model inputs:
  - `gender`
  - `monetary_value_01_01_2011`
  - `frequency_01_01_2011`
  - `recency_01_01_2011`
- Assigned `response_to_test_mailing_02_01_2011` as the Target variable.

### 4. CHAID Modeling & Decision Tree Analysis

- Configured and executed the CHAID model node.
- Generated the CHAID Model Nugget.
- Examined decision tree splits to identify the most influential customer characteristics.
- Analyzed response differences across monetary, frequency, and recency segments.

### 5. Out-of-Sample Scoring & Export

- Applied the trained CHAID Model Nugget to customers outside the test-mailing sample.
- Generated predicted response classes and confidence scores.
- Created a Select node named `predicted to buy` to filter likely campaign responders.
- Added a Filter node to retain three essential fields:
  - `customer_id`
  - Predicted response
  - Prediction confidence
- Connected the processed records to a Flat File node.
- Exported the final targeted customer contact list as `customers_to_contact`.

---

## 🌳 Machine Learning Algorithm: CHAID

**CHAID (Chi-squared Automatic Interaction Detection)** is a decision tree classification algorithm that identifies statistically significant relationships between predictor variables and a target variable.

In this project, CHAID was used to discover customer purchasing patterns associated with marketing campaign responses.

### Why CHAID?

- Identifies important customer characteristics influencing campaign response.
- Supports customer segmentation through decision tree splits.
- Produces interpretable and understandable decision rules.
- Helps identify high-propensity customer groups.
- Supports targeted marketing and campaign optimization.

---

## 📈 Key Insights & Findings

The CHAID decision tree revealed that customer monetary value was the primary factor influencing campaign response.

### 1. Monetary Value as the Primary Predictor

The monetary value variable emerged as the root decision-tree split.

Customers were segmented into three monetary groups:

| Customer Segment | Response Rate |
|---|---:|
| High Monetary Value | 8.94% |
| Medium Monetary Value | 1.28% |
| Low Monetary Value | 0.42% |
| Overall Baseline | 3.61% |

### 2. High-Value Customer Identification

The high-monetary segment achieved an **8.94% response rate**, approximately 2.48 times the overall baseline response rate.

This indicates that customers with higher historical monetary value were substantially more likely to respond to the test mailing.

### 3. Secondary Predictive Factors

The decision tree also identified the following variables as important segmentation factors:

- Purchase frequency
- Purchase recency
- Customer gender

These variables contributed to further customer segmentation through secondary decision-tree splits.

### 4. Targeted Campaign Execution

The deployment workflow narrowed the non-test customer population into a targeted list of **259 predicted responders** in the filtered contact preview.

Each selected customer record included a prediction confidence score to support campaign prioritization.

*Note: Response rates represent observed customer segment distributions. The 2.48x figure represents response lift relative to the baseline, not model accuracy.*

---

## 🚀 Model Deployment & Output

After model training, the CHAID Model Nugget was applied to the remaining customer database to generate out-of-sample predictions.

### Final Deliverable

**Output File:** `customers_to_contact`

The exported file contains three essential fields:

1. `customer_id`
2. Predicted campaign response
3. Prediction confidence score

### Business Applications

The generated contact list can support:

- Targeted direct marketing campaigns.
- Customer prioritization.
- Personalized promotional offers.
- Improved marketing resource allocation.
- Reduction in unnecessary campaign spending.
- Data-driven campaign planning.

---

## 🔄 CRISP-DM Methodology

| CRISP-DM Phase | Project Implementation |
|---|---|
| Business Understanding | Improve marketing campaign response rates |
| Data Understanding | Explore customer demographics and RFM attributes |
| Data Preparation | Isolate test-mailing records and configure input variables |
| Modeling | Train CHAID Decision Tree |
| Evaluation | Analyze decision tree splits and segment response rates |
| Deployment | Score remaining customers and export targeted contact records |

---

## 📁 Recommended Project Structure

```text
Customer-Campaign-Response-Prediction/
│
├── README.md
│
├── dataset/
│   └── ACME customer and rfm data.sav
│
├── model/
│   └── CHAID_Model_Nugget/
│
├── output/
│   └── customers_to_contact.dat
│
├── screenshots/
│   ├── workflow_architecture.png
│   ├── chaid_decision_tree.png
│   ├── customer_segmentation.png
│   └── campaign_response_output.png
│
└── documentation/
    └── project_report.pdf
```

*This is a suggested repository structure. Include only files actually available in your project.*

---

## 💡 Business Impact

This project demonstrates how predictive analytics and customer segmentation can improve the effectiveness of direct marketing campaigns.

By combining RFM customer attributes with CHAID classification, the solution helps businesses identify potential responders before launching promotional campaigns.

The resulting confidence-scored contact list provides a practical foundation for:

- Increasing campaign response rates.
- Improving marketing ROI.
- Prioritizing high-value customers.
- Reducing unnecessary promotional expenses.
- Making data-driven marketing decisions.

---

## 👨‍💻 Author

**Vishal Kumar Singh**

| Academic Details | Information |
|---|---|
| Roll Number | 1240258499 |
| Batch | BCADS35 |
| University | Babu Banarasi Das University |
| Course | Predictive Analytics (BCADSN15301) |
| Academic Session | 2026–27 |
| Submitted To | Mr. Karan Raj |

---

## ⭐ Acknowledgment

This project was developed as part of the Predictive Analytics coursework at Babu Banarasi Das University.

It demonstrates the practical application of RFM analysis, customer segmentation, decision tree classification, and predictive marketing analytics using IBM SPSS Modeler 18.0.

**Thank you for exploring this project!**
