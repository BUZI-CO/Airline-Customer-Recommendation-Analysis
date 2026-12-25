# Aurevia – Airline Customer Recommendation Analysis

## Project Overview

A predictive analytics project examining the factors that
influence whether passengers would recommend Aurevia,
a fictional airline.

This repository documents the technical workflow, from
dataset preparation to predictive modeling, model
evaluation, and identification of key customer
recommendation drivers.

**Tools & Technologies:** SAS Viya | SAS Model Studio | Excel

---

## 1. Data Acquisition and Preparation

Generated a synthetic dataset of 100,000 airline customer
reviews containing passenger characteristics, service
ratings, and customer recommendation outcomes.

<img width="959" height="548" alt="Screenshot 2026-11-27 035543" src="https://github.com/user-attachments/assets/fdba8a36-7366-4f1a-a344-d32144b2de81" />

---

## 2. Data Exploration

Examined the dataset and its variables to establish
their suitability for predictive modeling, using
customer recommendation as the target variable.

<img width="911" height="418" alt="Screenshot 2026-11-27 040552" src="https://github.com/user-attachments/assets/0c67adf8-4367-4767-a440-b063b5ddcbf6" />

---

## 3. Predictive Model Development

Developed eight predictive modeling pipelines in SAS Viya
Model Studio using logistic regression, decision trees and gradient boosting to predict whether
a passenger would recommend the airline.

<img width="959" height="504" alt="Screenshot 2026-12-12 185658" src="https://github.com/user-attachments/assets/5f389cff-d67a-40fa-9b82-c5bab06fa575" />

<img width="959" height="505" alt="Screenshot 2026-12-12 185639" src="https://github.com/user-attachments/assets/8b09726c-ca4c-4be7-96b1-87d19b530803" />

<img width="958" height="503" alt="Screenshot 2026-12-12 185616" src="https://github.com/user-attachments/assets/0951b6fe-dc5f-43c9-bb17-02171a2bf221" />

<img width="959" height="504" alt="Screenshot 2026-12-12 185549" src="https://github.com/user-attachments/assets/e7992ae5-5078-4a94-9f54-b5c5ded704f2" />

<img width="959" height="506" alt="Screenshot 2026-12-12 185524" src="https://github.com/user-attachments/assets/87a98ed4-f01e-46ca-afda-855f301b4568" />

<img width="958" height="504" alt="Screenshot 2026-12-12 185504" src="https://github.com/user-attachments/assets/6f440cd5-b5b7-443f-97ce-48540903ff02" />

<img width="959" height="506" alt="Screenshot 2026-12-12 185449" src="https://github.com/user-attachments/assets/97e3fc2e-48e5-4314-b4f8-ad23ec3ad4da" />

<img width="957" height="507" alt="Screenshot 2026-12-12 185434" src="https://github.com/user-attachments/assets/a7188e16-672d-4adf-8560-79abc2d3a9d4" />

---

## 4. Model Comparison and Evaluation

Compared model performance to identify the most effective
model for predicting customer recommendations.

The selected model achieved the following results:

| Performance Metric | Result |
|---|---:|
| Classification Accuracy | 97.1% |
| Misclassification Rate | 2.9% |
| KS Statistic | 0.9315 |

<img width="959" height="504" alt="Screenshot 2026-12-12 151009" src="https://github.com/user-attachments/assets/da6789ca-6db5-4c10-88e4-c8265747b2ed" />

---

## 5. Variable Importance

Identified the top 5 influential factors associated with
customer recommendation decisions, providing insights
into potential opportunities for improving the
passenger experience.

<img width="910" height="455" alt="Screenshot 2026-12-12 153556" src="https://github.com/user-attachments/assets/defcb671-958c-4b89-891c-58570d3a079a" />

<img width="910" height="457" alt="Screenshot 2026-12-12 153629" src="https://github.com/user-attachments/assets/bede79ab-1010-4ae0-8196-7fc5f848ed15" />

<img width="910" height="458" alt="Screenshot 2026-12-12 153702" src="https://github.com/user-attachments/assets/7d7a0bea-0334-4000-ad12-348923c4dbf8" />

<img width="908" height="455" alt="Screenshot 2026-12-12 153726" src="https://github.com/user-attachments/assets/7ce92d1f-bcba-461f-8c5e-285b4390f2eb" />

<img width="910" height="457" alt="Screenshot 2026-12-12 153751" src="https://github.com/user-attachments/assets/81223b96-33a0-48a2-98e8-16231e3b39a8" />

---

## 6. Model Interpretation

Interpreted the selected model's results to translate
predictive insights into potential business
recommendations for airline management.

<img width="846" height="306" alt="Screenshot 2026-12-12 185904" src="https://github.com/user-attachments/assets/f8e4b6b0-6224-496a-91eb-4385baeab5ab" />

<img width="848" height="306" alt="Screenshot 2026-12-12 185925" src="https://github.com/user-attachments/assets/847c4436-96d1-47f8-9b26-448577ca08c3" />

<img width="847" height="307" alt="Screenshot 2026-12-12 185946" src="https://github.com/user-attachments/assets/64d53ca8-d9d7-448f-840b-f729efcf4ec0" />

<img width="846" height="306" alt="Screenshot 2026-12-12 190015" src="https://github.com/user-attachments/assets/50d7892d-8a0f-47a8-9629-296e92f5ed6a" />

<img width="846" height="307" alt="Screenshot 2026-12-12 190033" src="https://github.com/user-attachments/assets/5f06035a-c2fa-46ef-9875-6a999d48868f" />

[score_code_Gradient Boosting (2).zip](https://github.com/user-attachments/files/36257564/score_code_Gradient.Boosting.2.zip)

---

## Data Source

This project utilizes synthetic airline customer data
created for predictive analytics and educational purposes.
Aurevia is a fictional airline.
