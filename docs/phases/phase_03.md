# Phase 3 — Standardisation and quality checks

[← Back to project README](../../README.md)

- Notebook: [`notebooks/03_standardisation_and_quality_checks.ipynb`](../../notebooks/03_standardisation_and_quality_checks.ipynb)
- Executed report: [`reports/03_standardisation_and_quality_checks.html`](../../reports/03_standardisation_and_quality_checks.html) · [view in browser](https://htmlpreview.github.io/?https://github.com/tehsongxuan/hydrogel-bioink-data-curation/blob/main/reports/03_standardisation_and_quality_checks.html)

## Reproducible run (current version)

**Result:** `Phase 03: 12 of 12 checks passed, 0 warning(s), 0 failure(s).` The detailed ledger (`validation_summary.csv`) records 674 of 674 checks passed. Published run: 27 November 2026, on Windows with the pinned environment, after Phases 00–02.

**How to run.** From the repository root, download the source files with `python scripts/download_data.py`. Open the notebook, select the kernel built from `environment.yml`, then choose **Kernel → Restart Kernel and Run All Cells**. Phases run in order, because each phase reads the outputs of the phase before it.

| Check | What is checked | Result in the published run |
|---|---|---|
| P03-01 | Project folder located | Pass |
| P03-02 | Phase 01 and Phase 02 manifests present | Pass |
| P03-03 | All inputs match their manifests, counts and schemas | Pass — 41 files verified; 133 handoff checks passed |
| P03-04 | Phase 02 tables identical to the reference run | Pass — 26 of 26 tables identical |
| P03-05 | Every source cell and image record matches the original files | Pass — 39,100 cells and 1,031 image records reconciled |
| P03-06 | Transformations applied only where supported | Pass — applied 29,900; text preserved 4,600; unit semantics deferred 4,600 |
| P03-07 | Strain conversion matches the preview and reverses exactly | Pass — 100 percentage cells divided by 100; 2,200 fraction cells kept |
| P03-08 | Image blanks unchanged and dates standardised | Pass — 1,031 of 1,031 dates; blanks kept as unknown |
| P03-09 | QC findings linked to exact cells and records | Pass — 25 findings (24 from Phase 02, 1 new); 2,302 links; 415 shear-rate cells below 0.01 s⁻¹ |
| P03-10 | Structural ledger | Pass — 674 of 674 |
| P03-11 | Inputs unchanged and outputs written | Pass — 41 inputs unchanged; 13 tables and the run manifest written |
| P03-12 | Output tables identical to the reference run (SHA-256) | Pass — 11 of 11 comparable tables identical |

What the checks establish:
- **Standardisation reproduces exactly.** 11 of the 13 output tables are byte-identical to the reference run (P03-12). The other two, `input_verification.csv` and `validation_summary.csv`, record checksums of the Phase 01 and Phase 02 run manifests, which contain run times; they are saved but not compared.
- **Supporting documents are references only.** Checksums of the publication and supplementary files are kept as reference records; the notebook does not need them to run.
- **Standard project paths.** The notebook finds the project folder by looking for `README.md`, `environment.yml` and `notebooks/`, and reads every input from its standard location. Paths in the notebook, report and outputs are relative to the project folder, so no personal folder names appear.
- **Outputs written only after the checks pass.** If any earlier check in the same run fails, the notebook stops with the reason and writes nothing.
- **Findings with status labels.** The notebook's final section lists its findings as **Verified**, **Preliminary**, **Assumption** or **Unresolved**.

## Scope and method

**Question:** Can equivalent information be represented consistently without losing the original evidence?
Standardize field names, labels, types, and units only where meaning is clear. Keep original values and units alongside standardized values, units, and conversion rules. Do not convert an ambiguous unit by guessing. Distinguish zero from not measured, not reported, not applicable, unknown, and unavailable.
Validate required fields, ID uniqueness, foreign keys, duplicate records, numeric types, row counts, unit consistency, and scientifically justified ranges. Treat range checks as flags for review, not automatic correction. Keep a decision trail in the issue log.
**Data-science concept:** executable checks make assumptions repeatable and expose violations. Passing checks does not prove that a scientific relationship is true. **Polymer concept:** `G′` in pascals and viscosity in pascal-seconds describe different properties; even equal units do not ensure comparability if frequency or temperature differs.
**Output and handoff:** standardized tables, validation summary, and transformation lineage. Their verified identifiers support Phase 4. Exit when transformations are reproducible and unresolved problems remain visible.

## Phase 3 implementation status

The original Phase 3 scope above is retained in full. The executed `03_standardisation_and_quality_checks.ipynb` implements a production standardisation-and-quality-control layer on top of the verified Phase 2 checkpoint. It does not rebuild Phases 1 or 2, does not infer physical sample identity, and does not treat successful software joins as proof of experimental relationships.
The implemented scope includes:
- SHA-256 verification of the raw source files, the Phase 1 checkpoint, the Phase 2 manifest and all 26 Phase 2 exports, read from their standard project folders;
- runtime recording for Python, pandas, NumPy, openpyxl and IPython;
- exact reconciliation of source coordinates against the original rheology ZIP;
- a 13-rule transformation register tied to the observed Phase 2 source-header mapping;
- source-preserving standardisation of supported numerical quantities;
- percent-to-fraction strain conversion only where the source explicitly uses `%`;
- retention of source-labelled fractional strain without clipping or reinterpretation;
- explicit deferral of `mPas` viscosity conversion because the raw unit token remains insufficiently defined;
- conservative image-metadata handling in which blanks remain `unknown_blank`;
- lossless ISO date-format standardisation for all 1,031 valid source dates without assigning an event meaning;
- carry-forward of all 24 Phase 2 QC finding records plus one Phase 3 document-range review finding;
- source-coordinate links between QC findings and affected observations;
- an observation-preserving 4,600-row point view that keeps rheological acquisition conditions attached;
- deterministic export of 13 CSV tables plus one JSON run manifest; and
- a final preservation check confirming that the protected inputs remained byte-identical.

The notebook runs from top to bottom after **Kernel → Restart Kernel and Run All Cells**. Inputs are read from their standard project folders and accepted only when their bytes match the checksums recorded in the upstream manifests, so file identity is established by content rather than by file name.

## Phase 3 verified results and scientific interpretation

| Phase 3 item | Verified result | Interpretation |
|---|---|---|
| Controlled input verification | 41 hash-pinned dependencies resolved and recorded | The Phase 3 run is tied to the raw source snapshot plus the complete Phase 1 and Phase 2 checkpoints rather than to similarly named files |
| Runtime environment | Python 3.12; pandas 2.2.3; NumPy 2.5.3; openpyxl 3.1.5 (pinned in `environment.yml`) | The same pinned environment is used by every phase |
| Source worksheets | 92 retained | Digital source records; not 92 independent physical samples |
| Measurement points | 4,600 retained | Nested observations within source worksheets |
| Source measurement cells | 39,100 retained | Original Phase 2 cell-level evidence remains available alongside Phase 3 standardisation fields |
| Image-index records | 1,031 retained | Source metadata records; not automatically formulations, physical samples or validated print-quality outcomes |
| Transformation rules | 13 | One explicit rule per observed rheology source header in the verified mapping |
| Strain cells | 2,300 total: 2,200 source-labelled fractions and 100 source-labelled percentages | Explicit percentages are divided by 100; source-labelled fractions are preserved without clipping |
| Viscosity conversion | 4,600 viscosity cells retained with unresolved `mPas` semantics | No unsupported Pa·s conversion is manufactured |
| Image date format | 1,031 dates standardised losslessly to an additional ISO representation | Format is harmonised without inferring whether the date represents printing, imaging or another event |
| Image missingness | `completeness_sam`: 943 blanks; `contain_sps`: 922 blanks | Blank remains unknown rather than being converted to yes, no, zero, success or reagent absence |
| QC finding records | 25 | The original 24 Phase 2 findings remain visible and one Phase 3 document-range review finding is added |
| QC observation links | 2,302 | Provenance associations between findings and affected source coordinates; not 2,302 samples or independent findings |
| Unresolved review items | 4 | Viscosity notation, LVR selection, publication-range difference and modelling-population reconciliation remain open |
| Phase 3 validation checks | 674 passed | The implemented integrity, transformation, preservation and export contracts passed in the submitted run |
| Phase 3 exports | 13 CSV files plus 1 JSON run manifest | Reproducible local handoff to Phase 4 |
| Physical-sample linkage | Unresolved | No physical-sample, replicate, formulation, printing or rheology-to-image identity is asserted |
| Model readiness | Not established | Passing structural and standardisation checks is not evidence that the data support a leakage-safe predictive model |

### Data-science rationale

**Content-checked provenance.** Phase 3 reads its inputs from the standard project folders and accepts each one only when its SHA-256 checksum matches the value recorded in the upstream manifest. A file with the right name but altered content is rejected.
**Source-preserving transformation.** `measurement_values_standardised.csv` retains every original Phase 2 measurement-value column and adds canonical-field, rule, evidence, standardised-value, standardised-unit and transformation-status fields. A standardised representation therefore does not erase the source scalar, source unit or exact source coordinate.
**Validation versus cleaning.** The workflow tests rules without silently repairing the source. A QC finding remains a review signal. Flagged values are not automatically deleted, clipped, imputed, winsorised or replaced.
**Measurement hierarchy and pseudoreplication.** The 39,100 source cells are nested within 4,600 measurement points and 92 source worksheets. They are not 39,100 independent materials. Preserving this hierarchy is necessary before later summaries, record linkage or model validation.
**Missingness semantics.** Blank image annotations remain observed unknowns. Structural absence, a literal source token, a numeric zero and a deferred transformation are represented differently so later analysis does not manufacture labels from missing metadata.
**Idempotence and reproducibility.** The notebook recreates its named outputs from verified inputs and does not append duplicate records on rerun. Rerunning from a clean download reproduces 11 of the 13 output tables byte for byte; the two remaining tables record checksums of the upstream run manifests, which contain run times.

### Polymer, hydrogel and rheology interpretation

**Strain.** Strain is dimensionless but may be represented as a fraction or percentage. A 1% strain corresponds to a fraction of 0.01. Phase 3 divides by 100 only where the source explicitly labels strain as `%`, and a round-trip check verifies the arithmetic. The source-labelled `ɣ in -` values are retained rather than reinterpreted solely because some values appear unusual.
**Storage and loss moduli.** `G′` represents the elastic contribution and `G″` the viscous/dissipative contribution under the recorded oscillatory conditions. Standardising their representation does not establish gelation, an LVR, printability or equivalence across experiments.
**Viscosity quantities.** Apparent steady-shear viscosity and oscillatory complex-viscosity magnitude `|η*|` remain separate observables. The source token `mPas` is retained because the reviewed evidence does not define the raw export notation strongly enough to approve production conversion to Pa·s.
**Acquisition conditions.** Temperature, strain, frequency, shear rate, time, segment time and stress remain attached to their source observations where present. The same hydrogel can exhibit different measured behaviour under different deformation and thermal conditions, so those axes are part of the scientific meaning of the measurement.
**QC findings.** Nonpositive rheological values and source values outside a nominal publication range remain evidence to review, not automatic reasons for deletion. Their numerical sign or range does not identify the physical cause.
**Record-linkage boundary.** Source-coordinate provenance is not physical-sample identity. Similar filenames, matching stems or a successful software join cannot establish that two records describe the same formulation, batch, aliquot, rheology specimen, printing run or image. Those questions remain Phase 4.

### Phase 3 output inventory

The Phase 3 notebook writes the following outputs to `data/processed/standardisation_and_quality_checks/`.
| Generated filename | Rows | Purpose |
|---|---:|---|
| `input_verification.csv` | 41 | Canonical logical paths, resolved local filenames, hashes and verification notes for protected dependencies |
| `document_evidence_register.csv` | 3 | Document-level evidence used for Phase 3 scientific decisions |
| `standardisation_decisions.csv` | 7 | Explicit Phase 3 decisions, evidence and resolution status |
| `phase3_issue_decisions.csv` | 15 | Phase 3 dispositions linked to the carried Phase 1/2 issue history |
| `transformation_rules.csv` | 13 | One machine-readable transformation rule per observed rheology source header |
| `measurement_values_standardised.csv` | 39,100 | Source-preserving long table with added canonical fields, transformation lineage and QC provenance |
| `measurement_points_view.csv` | 4,600 | Convenience view with one row per verified source measurement point |
| `image_records_standardised.csv` | 1,031 | Source-preserving image metadata with conservative date-format and QC additions |
| `qc_findings.csv` | 25 | Carried Phase 2 findings plus the Phase 3 document-range review finding |
| `qc_observation_links.csv` | 2,302 | Finding-to-source-coordinate associations; association count is not an independent-sample count |
| `acquisition_context_coverage.csv` | 18 | Coverage summary for recorded measurement conditions and response fields |
| `unresolved_review_items.csv` | 4 | Open review topics carried forward without forced resolution |
| `validation_summary.csv` | 674 | Complete structured ledger of Phase 3 validation checks |
| `standardisation_run_manifest.json` | — | Runtime, input hashes, output row counts, output hashes, transformation/QC summaries and unresolved decisions |

### Phase 3 handoff

The verified Phase 3 outputs form the controlled computational handoff to conceptual Phase 4. In this project, a **handoff** means that the next workflow stage receives documented, validated outputs together with provenance, transformation rules, QC status and unresolved issues. It does not mean that uncertainty has disappeared or that physical relationships have been proven.
The long standardised measurement table remains traceable to the original archive member, worksheet, Excel row, column position, source header, source scalar and source unit. The point view is a convenience representation, not a replacement for the source-preserving long table. The image table preserves original tokens and missingness states. An empty standardised viscosity value means conversion was deliberately deferred; it does not mean that the source measurement is missing.
The next project stage is evidence-led record linkage in `04_record_linkage_and_analysis_ready_evidence_layer.ipynb`. It should use the verified identifiers and provenance produced here to assess which formulation, rheology, printing and image records can genuinely be connected. Curve fitting, formulation comparison and machine learning should not begin merely because the Phase 3 software checks passed.
