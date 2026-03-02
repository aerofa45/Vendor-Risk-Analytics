# Vendor-Risk-Analytics

## Overview

This project quantitatively evaluates technology vendors by analyzing product security performance using web scraping, LLM data enrichment, and statistical modeling.

## Features

* **Data Pipeline**: Scraped CISA KEV catalog to build a security dataset.
* **LLM Mapping**: Used LLMs to map vulnerabilities to NIST SP 800 and ISA/IEC 62443.
* **Risk Scoring**: Created a 0.0-1.0 score based on vulnerability counts and exploit age.
* **Trend Forecasting**: Used Poisson Regression (GLM) to predict vulnerability trends, fixing the negative values found in linear models.

## Results

* **Imbalance Handling**: Used Logistic Regression with balanced weights to address 80/20 data bias.
* **Detection**: Achieved 66% recall for critical vulnerabilities to minimize false negatives.
* **Trend Correction**: Shifted from a negative linear prediction to a realistic 4.36 Poisson prediction for Microsoft.

## Technical Stack

* **Python**: Pandas, NumPy, Scikit-Learn, Statsmodels.
* **LLM**: bart-large-mnli
* **Frameworks**: CISA KEV, CVSS, NIST, IEC 62443.
