# Production AI Support & Decision Platform

## Project Overview

An ongoing end-to-end Artificial Intelligence and Machine Learning project focused on improving customer support operations and intelligent business decision-making within the e-commerce sector.

The project explores how AI can transform unstructured customer messages into actionable business information, supporting operational efficiency, automation and customer experience.

## Business Objectives

- Automate customer support issue classification.
- Reduce repetitive manual work.
- Support intelligent department routing.
- Identify urgent customer issues.
- Improve operational efficiency.
- Enable responsible AI-assisted business decisions.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF
- Logistic Regression
- Hugging Face Datasets
- Google Colab

## Dataset

The project uses the publicly available [Bitext Retail E-commerce Customer Support Dataset](https://huggingface.co/datasets/bitext/Bitext-retail-ecommerce-llm-chatbot-training-dataset).

- Total customer messages: 44,884
- Original customer intents: 46
- Business issue categories: 6
- Training samples: 35,907
- Testing samples: 8,977

The original intents were mapped into six business-oriented categories:

- Delivery Problem
- Refund / Return
- Payment Problem
- Damaged Product
- Account / Login Problem
- Other

## Machine Learning Workflow

1. Business problem definition
2. Data collection and exploration
3. Data cleaning and validation
4. Business-oriented label engineering
5. Stratified training and testing split
6. TF-IDF feature extraction
7. Logistic Regression model training
8. Model prediction and evaluation
9. Confusion matrix analysis
10. Error analysis — in progress

## Baseline Model Performance

| Metric | Result |
|---|---:|
| Test accuracy | 98.86% |
| Macro F1-score | ~0.99 |
| Weighted F1-score | ~0.99 |
| Correct predictions | 8,875 |
| Incorrect predictions | 102 |

These preliminary results were obtained using a generated customer-support dataset. Further validation is required before drawing conclusions about real-world commercial performance.

## Development Roadmap

- [x] Data collection and preparation
- [x] Data cleaning and validation
- [x] NLP feature engineering
- [x] Machine learning classification
- [x] Model evaluation
- [x] Confusion matrix analysis
- [ ] Detailed error analysis
- [ ] Model comparison and optimisation
- [ ] Intelligent priority assessment
- [ ] Automated department routing
- [ ] Confidence scoring and human oversight
- [ ] MLflow experiment tracking
- [ ] FastAPI integration
- [ ] Large Language Models (LLMs)
- [ ] Retrieval-Augmented Generation (RAG)
- [ ] Explainable and Responsible AI
- [ ] Docker containerisation
- [ ] CI/CD and cloud deployment
- [ ] Production monitoring

## AI for Business Development

This project connects technical AI knowledge with practical business requirements. Its wider objective is to investigate how artificial intelligence can support business transformation, process automation, operational decision-making and organisational productivity.

## Project Status

**Active development — baseline machine learning classifier completed.**

This independent project forms part of my ongoing professional development in Artificial Intelligence, Machine Learning and AI-driven business solutions.

The repository will be progressively updated with source code, technical documentation, evaluation results and additional system capabilities.
