# Statistical Population Estimation using Capture-Recapture Models

## 📌 Project Overview
This research project focuses on estimating population sizes using **Capture-Recapture** methodology. It implements various log-linear models to account for capture probabilities and evaluates model performance using information criteria.

## 🚀 Statistical Methodologies
* **Generalized Linear Models (GLM)**: Implemented Poisson regression models (M0, M1, M2, M3) to estimate the latent population parameter $N$.
* **Model Selection**: Utilized **Akaike Information Criterion (AIC)** to compare model fits and determine the most parsimonious representation of capture histories.
* **Confidence Interval Estimation**: Developed a custom R function to calculate 95% confidence intervals for $\hat{N}$ using the Delta method and intercept variance.
* **Data Synthesis**: Conducted longitudinal analysis across 6 capture occasions to observe the impact of data volume on estimate precision.

## 🛠 Tech Stack
* **Language**: R
* **Libraries**: `dplyr`, `ggplot2`, `Rcapture`
* **Environment**: R Markdown for reproducible research

## 📈 Key Findings
* Demonstrated that increasing capture occasions leads to significantly narrower confidence intervals, enhancing the reliability of the statistical inference.
