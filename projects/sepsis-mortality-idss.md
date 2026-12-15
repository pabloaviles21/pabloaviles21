# Sepsis Mortality Intelligent Decision Support System

A collaborative project for the Processes of Intelligent Data Analysis course at Universitat Politècnica de Catalunya (UPC). The team built a web prototype that combines hospital mortality prediction for ICU patients with sepsis, exploratory patient profiling and contextual explanations. It was developed for coursework and has not been clinically validated.

## My contribution

I contributed across the project as part of the team. The repository records contributions from Paula Esteve Sabater, Joel Blanco, verooo0, Landusky, marinatlj and me.

## Method

- The preprocessing workflow examined missing values and used k-nearest-neighbour imputation. Exploratory analysis used interquartile-range and z-score rules to review outliers.
- A class-weighted XGBoost classifier estimated hospital mortality. Tree-based feature contributions identified which variables drove individual predictions.
- An exploratory clustering workflow compared methods including K-means and BIRCH. A FastAPI interface combined the prediction, feature contributions and cluster context. A local language model used a text knowledge base based on clinical guidelines to generate a structured explanation in Spanish.

## Evaluation

On the saved stratified 20% internal hold-out, the mortality classifier achieved a ROC AUC of **0.915** and average precision of **0.661**. At a classification threshold of 0.50, mortality-class precision was **37.61%** and recall was **82.32%**. The modelling workflow starts with a prepared cohort, so the split does not establish that upstream imputation was isolated from test data. These are internal results and do not establish clinical utility or performance on an external cohort.

[Back to profile](https://github.com/pabloaviles21)
