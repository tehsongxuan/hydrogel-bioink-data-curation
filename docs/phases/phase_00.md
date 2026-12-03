# Phase 0 — Scope and source registry

[← Back to project README](../../README.md)

- Notebook: [`notebooks/00_scope_and_source_registry.ipynb`](../../notebooks/00_scope_and_source_registry.ipynb)
- Executed report: [`reports/00_scope_and_source_registry.html`](../../reports/00_scope_and_source_registry.html) · [view in browser](https://htmlpreview.github.io/?https://github.com/tehsongxuan/hydrogel-bioink-data-curation/blob/main/reports/00_scope_and_source_registry.html)

## Reproducible run (current version)

**Result:** `Phase 00: 6 of 6 checks passed, 0 warning(s), 0 failure(s).` Published run: 3 December 2026, on Windows with the pinned environment, after all three source files were downloaded with `python scripts/download_data.py --images`. Without `images.zip`, check P00-06 gives a warning instead, because only Phase 06 needs that file.

**How to run.** From the repository root, download the source files with `python scripts/download_data.py`. Open the notebook, select the kernel built from `environment.yml`, then choose **Kernel → Restart Kernel and Run All Cells**. Phases run in order, because each phase reads the outputs of the phase before it.

Phase 00 does not open or change any data. It confirms that the notebook is running in the project folder, that the Python packages match `environment.yml`, and that the source files are byte-identical to the files audited in Phase 01. It then writes a source registry and a run record to `data/metadata/phase00/`.

| Check | What is checked | Result in the published run |
|---|---|---|
| P00-01 | Project folder located | Pass — repository root found |
| P00-02 | Python version matches `environment.yml` | Pass — Python 3.12 |
| P00-03 | Package versions match `environment.yml` | Pass — 8 of 8 match |
| P00-04 | Source file `ALG-Ph_HA-Ph_rheology_data.zip` present and identical to the audited file (MD5) | Pass |
| P00-05 | Source file `image_index.csv` present and identical to the audited file (MD5) | Pass |
| P00-06 | Source file `images.zip` present (needed for Phase 06 only) | Pass — present (459.8 MiB) |

A different package version is reported as a warning, not a failure: the workflow still runs, but numerical outputs are only expected to match the published reports exactly under the pinned versions. A missing package or a changed source file is a failure, and the notebook stops.

| Finding | Status | Meaning |
|---|---|---|
| Rheology archive and image index are identical to the files audited in Phase 01 | Verified | Later phases read the same bytes as the published reports |
| Python packages match `environment.yml` | Verified | Numerical outputs are expected to match the reports |
| `images.zip` available for Phase 06 | Verified | Phase 06 image audit can run |
| Source release is Zenodo v0.0.2 | Assumption | Version label read from the record page; the checksums, not the label, identify the files |
| Dataset licence: Creative Commons Attribution 4.0 (CC BY 4.0), as stated on Zenodo record 19602891 | Verified | Reuse and redistribution, including derived tables and figures, are allowed with credit to the dataset; raw files are still downloaded rather than committed |
| Physical-sample identity across rheology files and images | Unresolved | No sample identifiers link the files; later phases treat matches as candidates only |

| Output (in `data/metadata/phase00/`) | Contents |
|---|---|
| `source_registry.csv` | One row per source file: role, relative path, size, MD5 and source DOI |
| `phase00_checks.csv` | Every check from the run, with its status and detail |
| `phase00_run_record.json` | Run time, Python and package versions, and the check summary |

## Scope and method

**Question:** What does each source contain, and what conclusions can it support?
Record each source URL or DOI, dataset/API identifier, version, retrieval date, access and reuse terms, source type, citation, and local file details or checksum where practical. Confirm the Zenodo version and files; select a bounded Materials Project query; identify the exact Matbench task and protocol; and distinguish Citrine/GEMD documentation from access to Citrination datasets.
**Data-science concept:** provenance starts at acquisition. A property value is not fully described without its source, unit, experiment or material identifier, and processing history.
**Output and handoff:** a project-scope note and source manifest. This manifest controls what is audited in Phase 1 and records the project’s non-goals. Exit when each source and version has a defined, limited purpose.
