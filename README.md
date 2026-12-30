# Yume

Public academic release and reproducibility repository for **Yume / YumeMind** research.

> 本仓库为公开学术发布仓库，用于存放已发布论文的复现代码、评测协议、配置文件、汇总结果表及外部权重校验清单。

This repository hosts self-contained reproduction packages, evaluation harnesses, experiment configurations, aggregated result tables, and artifact manifests corresponding to public preprints and conference papers.

## Published Papers & Reproduction Index

| ID | Title | Preprint / Venue | Reproduction Package | Status |
| :--- | :--- | :--- | :--- | :--- |
| — | *Packages will be added here upon each preprint / conference release.* | — | — | Upcoming |

## Repository Structure

```text
Yume/
├── CITATION.cff          # Machine-readable citation metadata
├── LICENSE               # MIT License
├── README.md             # Release index and reproducibility overview
└── papers/
    ├── README.md         # Checklist and layout for paper release packages
    └── <paper-slug>/     # Self-contained reproduction package per paper
        ├── README.md     # Setup, exact commands, hardware notes, and BibTeX
        ├── configs/      # Locked experiment and evaluation configs
        ├── scripts/      # Training, evaluation, and table-generation scripts
        ├── results/      # Aggregated JSON/CSV summaries (zero raw logs bloat)
        └── MANIFEST.sha256  # Checksums for externally hosted weights/datasets
```

## Reproducibility Standards

Every reproduction package published in this repository aims to satisfy:

1. **Pinned environments**: explicit dependency versions and deterministic random seeds.
2. **Strict split separation**: clear distinction between development/validation splits, retired re-evaluations, and single-shot blind test evaluations.
3. **Verifiable provenance**: SHA-256 checksum manifests for externally hosted checkpoints and datasets, paired with scripts that reproduce reported summary tables from raw JSON/CSV metrics.
4. **Honest scope & negative results**: explicit reporting of hardware constraints, backbone scope, confidence intervals where applicable, and known failure boundaries.

## Author & Citation

- **Author**: Senanana ([ORCID: 0009-0004-0003-9607](https://orcid.org/0009-0004-0003-9607))
- **Citation**: See [CITATION.cff](CITATION.cff) for repository-level citation metadata, or use the paper-specific BibTeX block inside each package under `papers/<paper-slug>/README.md`.

## License

This repository is released under the [MIT License](LICENSE), unless otherwise stated inside an individual paper package.
