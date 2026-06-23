# Product Issue Classification — Multi-Model Machine Learning in R

**Author:** Nupur Negi  
**Tools:** R, glmnet, MASS, caret, pROC, ggplot2  
**Context:** MSc Business Analytics — Advanced Analytics & Machine Learning, Queen's University Belfast (2024)

---

## What this project does

Classifies product issues across cardiovascular and unknown product categories using a multi-model machine learning approach, comparing Lasso regression, Logistic Regression and Linear Discriminant Analysis (LDA) on a 75,000-row dataset.

## The question it answers

> Which factors are most strongly associated with product issues, and which classification model best identifies them?

## Key findings

- **Lasso regression** identified the most predictive features by shrinking irrelevant coefficients to zero, producing a parsimonious model interpretable by non-technical stakeholders.
- **Logistic Regression** applied to specific data subsets provided clear performance metrics — accuracy, sensitivity and specificity — enabling direct comparison across product categories.
- **LDA** classified product issues across segments and served as a robust benchmark against the regression-based approaches.
- Multi-model comparison demonstrated that no single model dominates across all performance metrics; model selection depends on whether the priority is interpretability, sensitivity or overall accuracy.

## Methodology

1. Data ingestion and preprocessing — recoding to factors, handling missing values, subsetting to 75,000 rows
2. Exploratory analysis — distribution of issue types across Cardiovascular and Unknown product categories
3. Lasso regression — feature selection via regularisation (glmnet), lambda tuning via cross-validation
4. Logistic regression — subset-level models with confusion matrix evaluation (accuracy, sensitivity, specificity)
5. LDA — multi-class classification using MASS, performance compared against logistic models
6. ROC curve analysis — AUC comparison across models using pROC
7. Stakeholder-facing summary — targeted strategies for addressing product concerns by category

## Repository structure

```
product-issue-classification/
├── notebooks/
│   ├── Advanced_analytics_code.Rmd         # Full R Markdown analysis
│   └── AA-ML_Assignment2.html              # Rendered HTML report
└── README.md
```

## How to reproduce

1. Open `notebooks/Advanced_analytics_code.Rmd` in RStudio
2. Install required packages: `tidyverse`, `glmnet`, `caTools`, `MASS`, `caret`, `pROC`, `ggplot2`
3. Load your dataset (75,000-row product issue dataset) and knit the document

## Skills demonstrated

- Multi-model comparison and evaluation in R
- Regularisation techniques (Lasso) for feature selection
- Classification model assessment (confusion matrix, ROC/AUC)
- R Markdown for reproducible, stakeholder-facing reporting
