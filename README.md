# SIRD-Model-Fitting-and-Uncertainty-Analysis

## Project Title: Model Fitting and Uncertainty Quantification in a SIRD Epidemic Model

This project focuses on fitting a SIRD (Susceptible–Infectious–Recovered–Deceased) model to noisy synthetic data and assessing parameter uncertainty using both deterministic and Bayesian approaches.

The model is formulated as a system of nonlinear ordinary differential equations describing disease transmission dynamics. Parameters were estimated using Least Squares (LSQ), and uncertainty was quantified using DRAM-MCMC methods.

Two observation schemes were investigated:

* Full observation: all compartments (S, I, R, D)
* Reduced observation: only infectious and deceased compartments (I, D)

Model performance, parameter identifiability, and uncertainty were evaluated using Jacobian-based covariance, posterior credible intervals, and predictive distributions.

Results show that observing all compartments improves parameter identifiability and reduces uncertainty, while reduced observation leads to wider credible intervals and less precise predictions.

#### Methods used: `Least Squares Estimation`, `DRAM-MCMC`, `Uncertainty Quantification`, `Model Validation`

#### Tools used: `MATLAB`.
