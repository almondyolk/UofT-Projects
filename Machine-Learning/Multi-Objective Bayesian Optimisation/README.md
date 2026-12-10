# Multi-Objective Bayesian Optimisation for Corrosion Studies

## Project Overview

This project applies **Multi-Objective Bayesian Optimisation and Active Learning** to investigate acid–base mixing behaviour and pitting corrosion in stainless steel using experimental data from a self-driving laboratory platform.

The study develops surrogate models to predict experimental responses, estimate model uncertainty and guide the selection of informative experiments. The optimisation framework aims to improve predictive performance while progressively exploring the trade-offs between multiple objectives.

## Methodology

- **Surrogate Modelling:** Developed predictive models to estimate pH-related responses and pitting corrosion potential from experimental inputs.
- **Multi-Objective Optimisation:** Investigated competing objectives and identified Pareto-optimal experimental conditions.
- **Active Learning:** Applied an acquisition strategy to select informative experimental conditions and iteratively update the models.
- **Uncertainty Quantification:** Evaluated model confidence and predictive uncertainty across the experimental space.
- **Performance Evaluation:** Analysed predictive accuracy, convergence behaviour, and the evolution of the Pareto frontier.

## Tools & Technologies

Python, Google Colab, NumPy, Pandas, Matplotlib, machine learning, Bayesian optimisation and active learning.

## Files

- **[full data.csv](./full%20data.csv)** — Experimental dataset used for surrogate modelling, active learning, and multi-objective optimisation.

**To reproduce the analysis:** Download `full data.csv` from this repository and upload it to your Google Colab session before running the notebook. Ensure the dataset path matches the path referenced in the code.
