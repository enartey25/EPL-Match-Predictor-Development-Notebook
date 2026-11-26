<!-- readme-art:start -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
  <img src="assets/readme/hero-light.svg" width="100%" alt="EPL Predictor: Dev Notebook: The notebook where the EPL meta-model was built: features, base learners, stacking and evaluation, step by step.">
</picture>

<img src="https://img.shields.io/badge/status-notebook-ffd23f?style=for-the-badge&labelColor=0f1a14" alt="status: notebook"> <img src="https://img.shields.io/badge/production-see%20EPL--Meta--Model%20repo-ffd23f?style=for-the-badge&labelColor=0f1a14" alt="production: see EPL-Meta-Model repo">

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/stats-dark.svg">
  <img src="assets/readme/stats-light.svg" width="100%" alt="1.0235 holdout log loss (final model); 2 base learners stacked; 1 notebook, top to bottom">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/flow-dark.svg">
  <img src="assets/readme/flow-light.svg" width="100%" alt="How it works: Load → Features → Train → Stack → Score">
</picture>

<p align="center"><img src="https://skillicons.dev/icons?i=python,sklearn&theme=dark" alt="Built with: python, sklearn"></p>
<!-- readme-art:end -->

## About

The research notebook behind the [EPL Meta-Model](https://github.com/enartey25/EPL-Meta-Model-and-Poisson-Goal-Model-System). It covers feature engineering, the base learners, stacking and evaluation, in order. The production code, app and full write-up live in that repo.

The final model reaches a **holdout log loss of 1.0235**, against 1.0790 for a naive baseline.

## Run it

Open `EPL_Match_Predictor_(GitHub_Version).ipynb` and run all cells.
