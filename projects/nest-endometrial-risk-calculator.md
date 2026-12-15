# NEST Endometrial Cancer Risk Calculator

NEST (NSMP Endometrial Stratification Tool) is a collaborative research prototype for exploring recurrence and survival in endometrial cancer, with a focus on the No Specific Molecular Profile subgroup. We developed it for the **Hack the Uterus!** challenge at UPC's [#bitsxlaMarató 2025 hackathon](https://www.fib.upc.edu/en/news/hackathon-bitsxlamarato-2025).

## My contribution

I focused on data preprocessing and contributed to statistical model development. Paula Esteve Sabater is credited in the original project documentation. The repository also records contributions from Joel Blanco, martina-ignacia-hernandez and me.

## Method

- We standardised clinical fields, used nearest-neighbour imputation for selected missing values and explored patient profiles with K-means.
- We compared disease-free and overall survival across clusters using Kaplan–Meier estimates and multigroup log-rank tests.
- A Streamlit interface fitted separate Cox proportional hazards models for disease-free and overall survival and displayed how individual variables contributed to the fitted log hazard score.

## Evaluation

The saved notebook reports log-rank statistics of **119.741** for disease-free survival and **16.140** for overall survival. These are exploratory comparisons within the development cohort. The application is a research prototype and has not been independently or clinically validated.

[Back to profile](https://github.com/pabloaviles21)
