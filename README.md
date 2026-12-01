# JPAAS — Judicial API Resilience

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24715468.svg)](https://doi.org/10.5281/zenodo.24715468)

## Research Paper

**Evaluating Hearing-Aware Adaptive Caching for Judicial Case Retrieval Under Simulated API Constraints**

- Author: Pratham Patil
- Published: December 1, 2026
- Latest Zenodo manuscript version: 1.2
- Repository research package: v1.0 (original experimental archive)
- Status: Open-access preprint (not peer-reviewed)

## Research Overview

Judicial Priority-Aware Adaptive Synchronization (JPAAS)
evaluates hearing-aware cache refresh policies under
simulated API failures, latency and request constraints.

This research is motivated by the development of VakilDesk,
a legal technology application for advocates in India.

## Experimental Scale

- 500,000 main algorithm-request evaluations
- 1,220,000 cumulative evaluations, including repeats
- Up to 100,000 synthetic judicial records
- Five simulated API operating conditions
- 60 selected repeatability checks

## Key Findings

- 18.27% fewer API requests than direct retrieval.
- 10.74% fewer API requests than fixed one-hour caching.
- 84.016% mean current revision coverage.
- Longer-duration caching performed better under
  certain restrictive API budgets.

## Research Materials

- Research manuscript (PDF)
- Complete publication package (ZIP)
- Seed-level statistical comparisons (CSV)
- Computational notebook and experimental results
  within the publication package

## Reproducibility

Extract the publication package and open the Python
notebook in Google Colab. Follow the included instructions.

## Limitations

This exploratory study uses synthetic data and simulated
API conditions. It has not been validated against the
live eCourts API or independently replicated.

## AI Assistance

Generative artificial intelligence (ChatGPT, OpenAI) was
used to assist with research development, Python
implementation, computational analysis and manuscript
preparation.

## Publication

- Revised manuscript (v1.2): https://doi.org/10.5281/zenodo.24715468
- Original preprint (v1.0): https://doi.org/10.5281/zenodo.24696553
- All versions: https://doi.org/10.5281/zenodo.24696552

The revised manuscript is available via Zenodo. The original repository files and release are retained for reproducibility.

## License

The Zenodo publication is distributed under CC BY 4.0.
A separate software license has not yet been specified.
