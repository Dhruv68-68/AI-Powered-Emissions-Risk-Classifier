# AI-Powered Emissions Risk Classifier

## Overview

This project builds an AI-powered system to classify emissions risk levels for industrial facilities using EPA FLIGHT data. The model helps regulators, policymakers, and ESG teams identify high-risk facilities more efficiently than manual review, enabling faster intervention and data-driven decision-making.

## Business Problem

Environmental regulators and ESG teams are responsible for monitoring greenhouse gas emissions across thousands of industrial facilities. While the EPA requires facilities emitting more than 25,000 metric tons of CO₂e to report annually, this threshold alone does not indicate which facilities pose the greatest operational, environmental, or compliance risk.

In practice, agencies rely heavily on manual analysis to prioritize inspections and interventions. This process is time-consuming, inconsistent across regions, and difficult to scale as emissions data grows year over year. Facilities with similar emissions volumes can represent very different risk profiles depending on factors such as activity type, historical trends, and geographic context.

As a result, high-risk facilities may not be identified early enough, leading to delayed enforcement actions, increased environmental impact, and inefficient use of limited regulatory resources. At the same time, low-risk facilities may receive unnecessary scrutiny, reducing overall system efficiency.

There is a clear need for an automated, data-driven approach that goes beyond static thresholds and helps decision-makers proactively identify, rank, and monitor emissions risk. An AI-powered risk classification system enables regulators to focus attention where it matters most, improve transparency, and support smarter, faster policy and compliance decisions.

## Solution

We developed a neural network–based risk classification system that categorizes facilities into **Low**, **Medium**, or **High** emissions risk using historical emissions data and facility subpart information. Results are delivered through an interactive Streamlit dashboard.

## Objectives

- Automate emissions risk assessment at scale
- Classify facilities into actionable risk categories
- Improve regulatory prioritization and ESG transparency
- Provide interpretable metrics and visual insights

## Dataset

- **Source:** EPA FLIGHT (Facility Level Information on GreenHouse gases Tool)
- **Time Period:** 2011–2023
- **Region:** DMV Area (DC, Maryland, Virginia)
- **Key Features:**
  - Facility-level CO₂e emissions
  - Subpart (emissions activity category)
  - Location metadata
  - EPA reporting threshold flag (>25,000 MT CO₂e)

Methodology (Detailed)

The project follows an end-to-end machine learning workflow designed to ensure scalability, fairness, and real-world usability for emissions risk assessment.

1. Data Collection & Preparation

EPA FLIGHT emissions data from 2011–2023 was collected and filtered for facilities in the DMV region. Raw records were aggregated at the facility and subpart level to capture both emissions magnitude and operational context. Data cleaning steps included handling missing values, normalizing emissions metrics, and standardizing categorical attributes.

2. Risk Labeling Strategy

Instead of relying on a single emissions threshold, facilities were labeled into Low, Medium, and High risk categories using a subpart-aware, quantile-based approach. This ensured that risk classification accounted for differences across facility types and avoided systematic bias against high-emitting but structurally different industries.

3. Feature Engineering

Key features included total CO₂e emissions, encoded subpart categories, and location-based metadata. Categorical variables were encoded to support neural network training, and emissions values were scaled to stabilize model learning. Outlier emissions were capped at the 99th percentile to prevent skewed training.

4. Model Development

A multi-layer neural network was trained to perform multi-class classification. The architecture consisted of fully connected layers with ReLU activation, batch normalization, and dropout for regularization. Softmax activation was used at the output layer to predict risk probabilities across the three categories.

5. Model Evaluation

Model performance was evaluated using accuracy, multi-class ROC-AUC, confusion matrices, and classification reports. These metrics ensured balanced performance across all risk categories rather than over-optimizing for majority classes.

6. Deployment & User Interaction

The trained model was integrated into a Streamlit application, enabling users to perform both single-facility and batch predictions via CSV upload. The dashboard displays predicted risk levels, EPA compliance flags, emissions trends, and model performance visualizations to support interpretability and decision-making.

7. Bias & Fairness Considerations

To mitigate bias, the methodology incorporated subpart-adjusted labeling, quantile-based thresholds, and geographic scope control. Planned fairness evaluations include subgroup performance analysis and SHAP-based explainability to ensure equitable risk assessment across facility types.

## Model Architecture

- Fully connected neural network (128–64–32–3)
- ReLU activation with Batch Normalization
- Dropout regularization
- Softmax output for multi-class classification

## Model Performance

- **Accuracy:** ~75.8%
- **ROC-AUC:** ~0.87
- Multi-class confusion matrix and classification report included

## Streamlit Application

The interactive dashboard allows users to:

- Input a single facility or upload CSVs for batch predictions
- View predicted risk level and compliance flag
- Explore emissions trends by state and subpart
- Review model performance metrics and ROC curves

## Bias & Ethics Considerations

- Subpart-aware labeling to reduce systemic bias
- Quantile-based thresholds to handle emissions skew
- Outlier handling using 99th percentile caps
- Planned fairness evaluation using subgroup analysis and SHAP

## Business Value

- Helps regulators prioritize inspections
- Supports ESG transparency and compliance reporting
- Scalable to additional regions and datasets
- Lays foundation for decision-support and policy simulation tools

## Tools & Technologies

- Python
- Pandas, NumPy
- TensorFlow / Keras
- Scikit-learn
- Streamlit
- Matplotlib / Seaborn

## How to Run

1. Clone the repository
2. Install required dependencies
3. Run the backend notebooks for preprocessing and model training
4. Launch the Streamlit app for interactive predictions

## Project Context

Developed as part of a Data Analytics / AI coursework project focused on applying machine learning to real-world environmental and policy challenges.

## Contributors

- Dhruv Narula
- Team Members (as applicable)

## Disclaimer

This project is for academic and analytical purposes only and does not represent official EPA or government decision systems.
