# R_Project_Splicing-Events
# 🧬 Exploratory Data Analysis & Predictive Modeling of Synthetic Splicing Events in R

This project explores the relationships between gene splicing factors and splicing events using a synthetic biomedical dataset. Developed during my graduate coursework in Biomedical Information Processing, it combines statistical analysis, data visualization, and linear regression modeling to identify key predictors of splicing behavior.

## 📌 Objectives

- Perform exploratory data analysis (EDA) on splicing factor expression levels  
- Identify outliers and assess variable distributions using boxplots and histograms  
- Generate correlation matrices to evaluate relationships between predictors and outcomes  
- Build and evaluate a linear regression model to predict splicing events  

## 🧪 Dataset Overview

- **Subject_ID**: Identifier for each observation  
- **SplicingFactor1, SplicingFactor2, SplicingFactor3**: Independent variables  
- **SplicingEvent**: Dependent variable representing gene splicing activity  

## 📊 Key Analyses

### Exploratory Data Analysis  
- Summary statistics and distribution plots for each variable  
- Boxplots to detect outliers in splicing factor expression  
- Histograms to visualize skewness and central tendency  
- Correlation matrix with p-values to assess statistical significance  

### Predictive Modeling  
- Linear regression using training (70%) and testing (30%) splits  
- Evaluation using R-squared and Mean Squared Error (MSE)  
- Interpretation of model coefficients to identify strongest predictors  

## 🔍 Key Findings

- **SplicingFactor1**: Strong positive correlation with SplicingEvent (statistically significant)  
- **SplicingFactor2**: Strong negative correlation with SplicingEvent (statistically significant)  
- **SplicingFactor3**: No significant relationship with SplicingEvent  
- Model explained ~68% variance on training data and ~50% on testing data  
- MSE ≈ 4.125 on test set, indicating moderate predictive accuracy  

## 📦 Tools & Libraries

- R, ggplot2, caTools, base R functions for modeling and visualization
