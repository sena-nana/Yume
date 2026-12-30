# Paper Reproduction Packages

Each published paper gets a self-contained directory under `papers/<paper-slug>/`.

## Recommended Layout

```text
papers/<paper-slug>/
├── README.md           # Overview, hardware/time budget, exact reproduction commands, BibTeX
├── configs/            # Locked configuration files for training and evaluation
├── scripts/            # Self-contained train, eval, and result-aggregation scripts
├── results/            # Aggregated JSON/CSV result tables matching paper figures/tables
└── MANIFEST.sha256     # SHA-256 checksums for externally hosted weights or datasets
```

## Release Checklist

Before publishing a new paper package:

- [ ] Include exact environment setup instructions and pinned dependencies.
- [ ] Document hardware requirements (GPU/VRAM, CPU, approximate wall-clock time).
- [ ] Specify deterministic random seeds and exact dev vs. blind evaluation split definitions.
- [ ] Provide `MANIFEST.sha256` for any externally hosted checkpoints, datasets, or prebuilt artifacts (do not commit raw weights `*.pt` / `*.safetensors` to git).
- [ ] Include scripts or instructions verifying reported tables directly from `results/`.
- [ ] State known limitations, negative results, and scope boundaries clearly.
- [ ] Add a paper-specific BibTeX citation block and link the preprint / venue URL in the root [README.md](../README.md).
- [ ] Confirm no private paths, credentials, or unreleased internal drafts are included.
