# Technical Documentation

## 1. System Purpose

The system is designed to classify e-commerce customer enquiries automatically and support intelligent business decision-making.

## 2. Data Preparation

The dataset contains 44,884 customer messages. Data preparation involved:

- Missing-value checks.
- Duplicate detection.
- Text cleaning.
- Message length analysis.
- Mapping 46 original intents into six business categories.
- Stratified 80/20 training and testing split.

## 3. Feature Engineering

TF-IDF (Term Frequency–Inverse Document Frequency) was used to convert customer messages into numerical features.

The vectorizer was fitted exclusively on the training data to prevent data leakage.

| Dataset | Samples | Features |
|---|---:|---:|
| Training | 35,907 | 4,862 |
| Testing | 8,977 | 4,862 |

## 4. Model Selection

Logistic Regression was selected as the baseline classification algorithm because of its computational efficiency, interpretability and suitability for sparse text features.

Model configuration:

- Maximum iterations: 1,000
- Random state for data splitting: 42
- Classification type: Multiclass supervised learning

## 5. Model Evaluation

The model was evaluated using accuracy, precision, recall, F1-score and a confusion matrix.

| Actual category | Correct | Incorrect |
|---|---:|---:|
| Account / Login Problem | 981 | 10 |
| Damaged Product | 196 | 3 |
| Delivery Problem | 1,104 | 15 |
| Other | 3,675 | 18 |
| Payment Problem | 789 | 7 |
| Refund / Return | 2,130 | 49 |
| Total | 8,875 | 102 |

Overall baseline test accuracy: **98.86%**

## 6. Business Applications

Potential business applications include:

- Automated customer enquiry classification.
- Intelligent support ticket routing.
- Customer issue prioritisation.
- Operational decision support.
- AI-assisted customer service.
- Reduced manual administrative workload.

These are intended applications, not measured commercial outcomes.

## 7. Responsible AI and Limitations

The dataset contains generated customer-support messages rather than verified live commercial traffic.

Further work is required to investigate class imbalance, potential template similarities, real-world generalisation, prediction confidence, fairness and robustness.

Future model optimisation will use appropriate validation procedures to avoid test-data contamination.

## 8. Planned System Architecture

Future development will integrate machine learning classification with business decision logic, FastAPI, large language models, retrieval-augmented generation, human oversight, containerisation and cloud deployment.

## 9. Reproducing the Current Work

Open AI_project.ipynb in Google Colab and execute the notebook cells sequentially.

The primary dependencies are Hugging Face Datasets, Pandas and Scikit-learn.

## 10. Development Status

The baseline classification model and initial evaluation have been completed. Detailed error analysis and additional business automation capabilities are under development.

This project represents ongoing practical development in AI engineering and the application of artificial intelligence to business operations.
