# Native Balanced-Ternary Arithmetic for Certified Polynomial-Coefficient Construction

**Author:** Younus M. Younus  
**Artifact version:** v1.0.0  
**Release date:** 2026-05-09

This repository/archive contains the computational artifact associated with the manuscript:

> *Native Balanced-Ternary Arithmetic for Certified Polynomial-Coefficient Construction*

The artifact supports the reported `m = 10` campaign for native balanced-ternary polynomial-coefficient construction under separated Certified and Non-Certified paths, UCC-governed adaptive rebuild, matched-depth fairness control, and reproducible artifact governance.

## Contents

- `PythonApplication140.2.zip` — source package for the native BTNS/Sahar-3 campaign.
- `sahar3_m10_output_140.2.zip` — archived output package for the reported `m = 10` campaign.
- `README.md` — this file.
- `requirements.txt` — Python dependency list.
- `reproducibility_environment.txt` — reference environment for the reported campaign.
- `SHA256SUMS.txt` — SHA-256 hashes for the source and output packages.
- `CITATION.cff` — citation metadata template for GitHub/Zenodo.
- `LICENSE` — dual-license notice for code and data/results.
- `LICENSE-CODE-MIT.txt` — MIT license text for source code.
- `LICENSE-DATA-CC-BY-4.0.txt` — CC BY 4.0 notice for data, outputs, documentation, and evidence artifacts.

## Main runner

The main campaign runner inside the source package is expected to be:

```bash
run_m10_campaign.py
```

## Reproduction

After extracting `PythonApplication140.2.zip`, run the campaign from the extracted source directory using:

```bash
python run_m10_campaign.py --roots sample_roots_m10.csv --output-dir sahar3_m10_output_140.2 --degree 10 --initial-k-min -20 -30 -40 -50
```

The command is intended to reproduce the `m = 10` campaign output structure. The archived output package included here is `sahar3_m10_output_140.2.zip`.

## Expected campaign results

The reported campaign covers:

- Polynomial degree: `m = 10`
- Root groups: `10`
- Initial `k_min` values: `-20, -30, -40, -50`
- Coefficients per polynomial: `11`
- Total coefficient cases: `440`

Expected campaign-level summary:

- `VALID_RUN`
- `PROMOTABLE_RUN`
- `TRUE = 440`
- `TUBE = 0`
- `FALSE = 0`
- `unresolved_tube_count = 0`
- Fixed-depth comparison: `IMPROVED = 330`, `EQUAL = 110`, `WORSE = 0`
- Matched-depth comparison: `EQUAL = 440/440`
- `CERT_PATH_DISTINCT_FROM_NONCERT = 440`
- `CERT_PATH_IDENTICAL_TO_NONCERT_INVALID = 0`

The evidence supports certified adaptive precision-depth governance within the reported native BTNS coefficient-construction campaign. It does not claim intrinsic equal-depth Certified superiority, universal radix superiority, arbitrary-degree closure, hardware feasibility, or exhaustive WFC ablation.

## SHA-256 hashes

```text
7508B2A03EB247FF0BD4B929A0F8073B0F5226AB0B030040EA7B5099A7E44DAF  PythonApplication140.2.zip
099C9E2C07CB99266D87D3AC404519356619670BF9DC97C55BAD7E1EC8C561AE  sahar3_m10_output_140.2.zip
```

## Reference environment

```text
Python version: Python 3.13.13
Operating system: Windows 10, version 10.0.19045, SP0
Dependency list: Python standard library; openpyxl==3.1.5
No stochastic component is used in the reported campaign; therefore, no random seed is required.
```

## Citation information

A `CITATION.cff` file is included. Before the final public GitHub/Zenodo release, replace the placeholder repository/DOI comments with the final public repository URL and Zenodo DOI.

Suggested citation after Zenodo release:

```text
Younus, Y. M. (2026). Native Balanced-Ternary Arithmetic for Certified Polynomial-Coefficient Construction: Paper I Artifact (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.<record-number>
```

## License

This artifact uses a dual-license structure:

- Source code and scripts: MIT License.
- Data, outputs, documentation, tables, and evidence artifacts: Creative Commons Attribution 4.0 International (CC BY 4.0).

See `LICENSE`, `LICENSE-CODE-MIT.txt`, and `LICENSE-DATA-CC-BY-4.0.txt`.
