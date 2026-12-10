# Statistical Design of Experiments for RYB Colour Mixing

## Project Overview

This project applies **Statistical Design of Experiments (DoE)** to investigate how red, yellow, and blue (RYB) dye compositions influence optical responses using the **Opentrons OT-2 automated liquid-handling platform**.

A structured ternary sampling strategy was developed to systematically explore the colour-mixing space under a limited experimental budget. The resulting optical measurements were analysed using Python to evaluate colour-mixing behaviour and experimental uncertainty.

## Methodology

- **Experimental Design:** Developed a ternary mixture-based sampling strategy for RYB dye combinations.
- **Response Surface Analysis:** Visualised measured optical responses and compared experimental results against a simplified linear mixing model.
- **Error Analysis:** Investigated random and systematic sources of experimental variability.
- **Statistical Analysis:** Applied ANOVA to examine compositional effects and interactions.
- **Experimental Improvements:** Proposed strategies to improve measurement reliability and experimental design.

## Tools & Technologies

Python, Google Colab, NumPy, Pandas, Matplotlib, python-ternary, statsmodels and Opentrons OT-2.

## Files

- **[Statistical DOE.ipynb](./Statistical%20DOE.ipynb)** — Complete experimental methodology, Python code, visualisations, and statistical analysis.
- **[color_results.csv](./color_results.csv)** — Experimental dataset containing RYB dye compositions and corresponding eight-channel optical intensity measurements.

The notebook can be run in Google Colab using the provided dataset without requiring access to the physical experimental platform.
