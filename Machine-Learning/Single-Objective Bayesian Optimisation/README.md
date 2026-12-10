# Single-Objective Bayesian Optimisation for RYB Colour Mixing

## Project Overview

This project applies **Bayesian Optimisation and Active Learning** to identify the optimal red, yellow, and blue (RYB) dye compositions that reproduce a target optical response using the **Opentrons OT-2 automated liquid-handling platform**.

Building upon experimental data collected from a previous Statistical Design of Experiments (DoE) study, a **Gaussian Process Regression (GPR)** surrogate model was developed to predict optical responses and guide subsequent experiments. An acquisition function was used to iteratively select promising dye compositions, balancing predicted performance and uncertainty to improve experimental efficiency.

## Methodology

- **Surrogate Modelling:** Developed a GPR model to predict optical responses from RYB dye compositions.
- **Objective Function:** Quantified the difference between predicted and target eight-channel optical responses.
- **Bayesian Optimisation:** Applied an acquisition function to guide the selection of new experimental compositions.
- **Active Learning:** Iteratively incorporated new experimental measurements to update the surrogate model.
- **Performance Evaluation:** Analysed prediction accuracy, uncertainty evolution, and convergence towards the target response.

## Tools & Technologies

Python, Google Colab, NumPy, Pandas, Matplotlib, scikit-learn, Gaussian Process Regression, Bayesian Optimisation and Opentrons OT-2.

## Files

All datasets are available in this repository:

- **[color_results.csv](./color_results.csv)** — Initial experimental dataset from the previous DoE study.
- **[students_data.zip](./students_data.zip)** — Supplementary experimental data.
- **[1.csv](./1.csv), [2.csv](./2.csv), [3.csv](./3.csv)** — Experimental measurements collected during active learning iterations.
- **[Final_Collected_Data.csv](./Final_Collected_Data.csv)** — Consolidated experimental dataset.
- **[History.csv](./History.csv)** — Recorded optimisation history.

**To reproduce the analysis:** Download the required datasets and upload them to your Google Colab session before running the notebook. The saved experimental results can be analysed without access to the physical OT-2 platform, although live experimental acquisition requires the equipment.
