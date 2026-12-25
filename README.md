# The Self-Improving Persona Adapter

**A Feasibility Study of Complete LoRA Personality Lifecycles on Device and in the Cloud**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25630250.svg)](https://doi.org/10.5281/zenodo.25630250)

Author: **Yao Ling** (Independent Researcher)  
ORCID: [0009-0002-7357-6919](https://orcid.org/0009-0002-7357-6919)

## Preprint

This repository mirrors the manuscript files for the preprint archived on Zenodo:

- **Zenodo record**: https://zenodo.org/records/25630250
- **DOI**: [10.5281/zenodo.25630250](https://doi.org/10.5281/zenodo.25630250)
- **Publication date**: 2026-12-25 (v1)
- **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Files

- [`paper/main.pdf`](paper/main.pdf) — compiled manuscript
- [`paper/main.tex`](paper/main.tex) — LaTeX source
- [`paper/fig_*.pdf`](paper/) — vector figures used in the manuscript

## Citation

```bibtex
@misc{ling2026selfimproving,
  author    = {Ling, Yao},
  title     = {The Self-Improving Persona Adapter: A Feasibility Study of Complete LoRA Personality Lifecycles on Device and in the Cloud},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25630250},
  url       = {https://doi.org/10.5281/zenodo.25630250}
}
```

## Scope

The paper measures an on-device lifecycle for a persona LoRA adapter: corpus production, CPU training, auditing, deployment, hot-swapping, and recursive retraining on a self-contained testbed of 0.5B–2B models. It reports a measured coexistence band, silent failure modes (tokenizer-template artefacts, adapter stacking, self-consumption, persona drift), and a six-rule protocol for closing the loop on device.

The testbed, raw logs, and reproduction scripts are available from the corresponding author upon reasonable request.
