# Statistical-Analysis
### 📘 Project Overview

This repository contains three R Markdown files performing different statistical analyses on employment and salary data.

### 💻 Files Description
**1. ANOVA.Rmd**
Purpose: Analysis of Variance (ANOVA) to examine salary differences based on job mismatch

**Key Analyses:**

* Linear regression model (USD ~ Mismatch)
* ANOVA test
* Tukey's HSD post-hoc test for multiple comparisons

**Output:** Statistical comparison of salary means across different mismatch categories

**2. Chi Square.Rmd**
Purpose: Chi-square tests of independence between categorical variables

**Key Analyses**:

* Chi-square tests for: Gender, Location, Major, Foreign Language, and Degree against Mismatch Type
* Automated loop for multiple chi-square tests
* Effect size calculation using Cramer's V
* Standardized residuals analysis
* Mosaic plot visualization

**Output**: Tests of association between demographic variables and job mismatch types

**3. Correlation.Rmd**
Purpose: Comprehensive analysis including regression and correlation methods

**Key Analyses**:
* ANOVA with multiple predictors
* Multinomial logistic regression for mismatch type prediction
* Linear regression for salary prediction
* Chi-square tests with residual analysis
* Correlation plots and contribution matrices
**Output**: Multivariate models predicting both salary and job mismatch types

### 🗂️ Dataset 
All analyses use Excel data files containing variables such as:

(Salary (USD) ~ continuous variable

(Mismatch type) ~ categorical variable

(Gender) ~ categorical variable

(Major) ~ categorical variable

(Foreign language proficiency)~ categorical variable

(Degree/Grade)~ categorical variable

(Location)~ categorical variable
