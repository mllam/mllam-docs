# Research paper catalog

This collection covers Neural-LAM, its extensions and research using MLLAM tools.
See [papers.yaml](papers.yaml) for full author lists, descriptions and publication details.

## Inclusion criteria

Include papers that introduce, extend, apply or evaluate Neural-LAM, its
model implementations or related MLLAM tools. A citation alone is insufficient.
Preprints, workshop papers and published articles are welcome.

## Core publications and extensions

These papers introduce Neural-LAM models or develop regional forecasting methods in the same research line.

| Year | Paper | Venue | Connection to Neural-LAM | Code |
| --- | --- | --- | --- | --- |
| 2026 | [CRPS-LAM: Probabilistic Regional Weather Forecasting with Continuous Ranked Probability Score](https://arxiv.org/abs/2510.09484v3) · [2025 workshop version](https://arxiv.org/abs/2510.09484v1) | arXiv (v3) preprint | Benchmarks regional ensemble generation against Diffusion-LAM, a Neural-LAM extension. | — |
| 2025 | [Building Machine Learning Limited Area Models: Kilometer-Scale Weather Forecasting in Realistic Settings](https://arxiv.org/abs/2504.09340) | arXiv preprint | Uses the Neural-LAM development code for kilometer-scale forecasting. | [Code](https://github.com/joeloskarsson/neural-lam-dev) |
| 2025 | [Diffusion-LAM: Probabilistic Limited Area Weather Forecasting with Diffusion](https://arxiv.org/abs/2502.07532) | ICLR 2025 workshop | Probabilistic limited-area forecasting approach built on the Neural-LAM codebase | — |
| 2024 | [Probabilistic Weather Forecasting with Hierarchical Graph Neural Networks](https://arxiv.org/abs/2406.04759) | NeurIPS | Probabilistic extension of Neural-LAM using hierarchical graph neural networks | [Code](https://github.com/mllam/neural-lam/tree/prob_model_lam) |
| 2023 | [Graph-based Neural Weather Prediction for Limited Area Modeling](https://arxiv.org/abs/2309.17370) | NeurIPS workshop | Original Neural-LAM paper | [Code](https://github.com/mllam/neural-lam/tree/ccai_paper_2023) |

## Community applications and evaluations

These papers adapt the software to other tasks or evaluate its models.

| Year | Paper | Venue | Connection to Neural-LAM | Code |
| --- | --- | --- | --- | --- |
| 2026 | [Njord: A Probabilistic Graph Neural Network for Ensemble Ocean Forecasting](https://arxiv.org/abs/2605.15470) | NeurIPS 2026 | Adapts Neural-LAM to ocean grids and uses MLLAM Data Prep. | [Code](https://github.com/deinal/njord) |
| 2025 | [Graph-based Neural Space Weather Forecasting](https://arxiv.org/abs/2509.19605) | NeurIPS 2025 workshop | SpaceCast research project whose code is based on Neural-LAM | [Code](https://github.com/fmihpc/spacecast) |
| 2025 | [Hierarchical Graph Networks for Accurate Weather Forecasting via Lightweight Training](https://arxiv.org/abs/2510.22094) | arXiv preprint | Implementation builds on a fork of Neural-LAM | — |
| 2024 | [Valid Error Bars for Neural Weather Models using Conformal Prediction](https://arxiv.org/abs/2406.14483) | ICML workshop | Evaluates conformal prediction on Hi-LAM forecasts for the Nordic region. | — |

## Contributing a paper

1. Check for an existing entry. Update it when a newer version of the same work appears.
2. Copy an entry in [papers.yaml](papers.yaml). Verify the title, author order, year and venue against the linked version.
3. Choose `core` or `community` and set `status` to `preprint`, `workshop` or `published`.
   Explain how the work uses or evaluates Neural-LAM. Include `code_url` only for a confirmed implementation.
4. Add the matching row above, newest first within its section. Use an em dash when no code link is listed.
5. Preview the table, check the links and open a pull request. If the connection is unclear, open an issue for discussion.
