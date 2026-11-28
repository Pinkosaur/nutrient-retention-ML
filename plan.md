# KIV/BPR Realisation Plan: Estimating Missing Nutrient-Retention Factors

**Working title:** *Machine Learning-Based Estimation of Missing Nutrient Retention Factors During Food Preparation*  
**Target workload:** approximately 198 hours (KIV/BPR); presentation preparation should be budgeted separately if required by the course.  
**Primary objective:** implement and evaluate methods for estimating missing nutrient-retention factors from food, nutrient, preparation-method and (where reliably available) food-composition information.

## Project scope

- **Core deliverables**
  - Reproducible data-ingestion and preprocessing pipeline.
  - Dataset audit and documented feasibility decision.
  - Statistical imputation baseline, k-nearest neighbours (k-NN) and Random Forest models.
  - Controlled masking and grouped-validation framework.
  - Comparative experiments, error analysis and documented conclusions.
  - Small demonstrator that calls the same prediction code used by the experiments.
- **Optional only if time/data permit**
  - FoodData Central feature enrichment.
  - Gradient Boosting, matrix completion or prediction-uncertainty estimates.
- **Out of scope**
  - Full nutrition-tracking application, recipe generation, meal planning, user accounts, cloud services, deep learning and laboratory cooking experiments.
- **Guiding research questions**
  - RQ1: Do ML methods estimate missing factors more accurately than statistical baselines?
  - RQ2: How well do methods generalise to retention records or foods not represented in training?
  - RQ3: Which food, nutrient, preparation and composition features contribute to prediction quality?

---

## Tasks and subtasks

### 0. Set up project and working practices — **6 h**
- [ ] Create Git repository and Python virtual environment.
- [ ] Install initial tools: pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter and pytest.
- [ ] Create folders for raw/interim/processed data, source code, tests, experiments, results and documentation.
- [ ] Establish naming conventions, experiment logging and a risk register.
- **Output:** reproducible development environment and project skeleton.
- **Annotation:** keep original source files immutable; generated files must be reproducible.

### 1. Research methods and specify the problem — **14 h**
- [ ] Read USDA retention-factor documentation; understand true vs. apparent retention, factor derivation, rounding, capping and imputation provenance.
- [ ] Review missing-data methods: group mean/median, hierarchical imputation, k-NN, Random Forest, Gradient Boosting and matrix completion.
- [ ] Review relevant related work, especially Naravane & Tagkopoulos (2023); document how cooked-nutrient prediction differs from missing retention-factor reconstruction.
- [ ] Define inputs, prediction target, eligible missing combinations, research questions and candidate evaluation metrics.
- **Output:** `literature_review.md`, `method_comparison.md`, `technical_specification.md`.
- **Annotation:** do not claim a novel algorithm; the contribution is a well-defined reconstruction task, implementation and rigorous comparison.

### 2. Acquire data and record provenance — **8 h**
- [ ] Download USDA Table of Nutrient Retention Factors, Release 6 (CSV and data dictionary).
- [ ] Save original documentation and record source URL, release, download date and SHA-256 checksum.
- [ ] Keep all original files in `data/raw/` without editing them.
- [ ] Defer FoodData Central downloads until the audit shows that extra composition features are worthwhile.
- **Output:** versioned source files and a data manifest.
- **Annotation:** the USDA retention-factor table is the primary target dataset; FoodData Central is supplementary, not a substitute for retention factors.

### 3. Audit dataset coverage and quality — **14 h**
- [ ] Inspect the actual CSV schema and data dictionary; confirm record structure and identifiers before designing the internal schema.
- [ ] Count records, unique retention codes, food groups, food descriptions, nutrients, methods and non-missing factors.
- [ ] Measure coverage by nutrient, food group and preparation method; produce tables and missingness plots.
- [ ] Identify duplicates, invalid/out-of-range values, inconsistent labels and sparse categories.
- [ ] Distinguish known values, artificially masked values, unreported combinations and combinations that are not applicable or cannot reasonably be estimated.
- [ ] Record provenance where available (e.g. measured, calculated or imputed reference factors).
- **Output:** `results/data_audit/` containing summary tables, plots, exclusions and a feasibility report.
- **Decision gate A:** proceed only if selected nutrients/methods support meaningful training and grouped validation. Otherwise narrow the target scope before model implementation.
- **Annotation:** absence from the table does not automatically mean a value is missing-at-random or scientifically predictable.

### 4. Implement data ingestion and normalisation — **16 h**
- [ ] Implement a loader that validates required columns, preserves identifier formatting and reports malformed records.
- [ ] Implement normalisation into a canonical observation format, retaining original IDs and descriptions.
- [ ] Define data types, valid-value checks, duplicate handling and explicit exclusion reasons.
- [ ] Add unit tests for loading, schema validation, conversion, IDs, duplicates and invalid values.
- [ ] Make processed data rebuildable from the raw files with one command.
- **Output:** `src/data/` modules and `data/processed/retention_factors.*`.
- **Annotation:** inspect the source format first; do not assume nutrient factors are laid out in a particular wide/long format.

### 5. Extract features; optionally enrich data — **12 h**
- [ ] Create a feature extractor for food group/category, nutrient identity and preparation method.
- [ ] Normalise food and preparation descriptions; preserve source descriptions and review ambiguous mappings manually.
- [ ] Define a documented feature dictionary and handle unknown categories consistently.
- [ ] **Optional:** investigate FoodData Central SR Legacy matching only where food identity and preparation state can be verified.
- [ ] If enrichment is used, maintain a reviewed mapping table with match status and exclude ambiguous links.
- **Output:** validated feature matrix and feature dictionary.
- **Annotation / fallback:** if reliable matching takes too long, omit FoodData Central features. The core project must remain viable with the retention table alone.

### 6. Build validation and experiment infrastructure — **18 h**
- [ ] Research leakage, random masking, grouped splitting, cross-validation and hyperparameter selection.
- [ ] Implement controlled masking that retains the original hidden targets separately for evaluation.
- [ ] Implement random-cell masking for reconstruction of partially known records.
- [ ] Implement grouped holdout by retention code; use food-level grouping only if food identity can be established reliably.
- [ ] Implement MAE, RMSE, R² (secondary), prediction coverage and percentages within 5/10 percentage points.
- [ ] Implement a common experiment runner that records dataset version, features, model, parameters, split, random seed, predictions and metrics.
- [ ] Test that held-out targets never enter training, preprocessing is fitted on training data only, and groups do not cross partitions in grouped tests.
- **Output:** reusable masking, split, metric, runner and reporting modules.
- **Annotation:** implement and verify validation *before* model tuning; random and grouped validation answer different questions and must be reported separately.

### 7. Implement statistical baselines — **12 h**
- [ ] Implement nutrient-wide median baseline.
- [ ] Implement hierarchical median fallback, from specific food-group/nutrient/method matches to broader categories and finally nutrient/global fallback.
- [ ] Record which fallback level produced each estimate and whether no defensible estimate was possible.
- [ ] Evaluate baselines using the experiment runner.
- **Output:** baseline estimator and initial benchmark report.
- **Annotation:** the baseline defines the minimum useful performance that ML models should be compared against; it is also a fallback when a model cannot predict reliably.

### 8. Implement ML estimators — **24 h**
- [ ] Implement k-NN regression with appropriate categorical encoding, numerical scaling and distance weighting.
- [ ] Consider mixed-feature distance (e.g. Gower-style) only if justified and feasible.
- [ ] Implement Random Forest regression with controlled parameters and a consistent preprocessing pipeline.
- [ ] Give all estimators a common `fit`/`predict` interface.
- [ ] Add tests for training, output shape, finite values, unknown categories, small training sets and reproducibility.
- [ ] Constrain or post-process predictions to the valid factor range (normally 0–100%) and report the effect of clipping.
- **Output:** baseline, k-NN and Random Forest estimators integrated with the experiment runner.
- **Annotation:** Gradient Boosting is optional; exclude neural networks unless the audit unexpectedly supports a larger dataset.

### 9. Run the main experiments — **30 h**
- [ ] **Experiment A — random reconstruction:** mask 10%, 20% and 30% of eligible known values; repeat with multiple seeds; compare models.
- [ ] **Experiment B — grouped generalisation:** hold out complete retention codes using an appropriate grouped split.
- [ ] **Experiment C — feature ablation:** compare nutrient+method, plus food group/category, plus composition features if available.
- [ ] **Experiment D — parameter sensitivity:** tune a small, preselected set of k-NN and Random Forest parameters using training/validation data only.
- [ ] Save per-observation predictions and experiment configurations, not only aggregate metrics.
- **Output:** metrics tables, predictions and figures answering RQ1–RQ3.
- **Annotation:** do not use final test results to select features or hyperparameters. Report performance per nutrient/method as well as overall.

### 10. Analyse errors and robustness — **10 h**
- [ ] Compare errors by nutrient, food group and preparation method.
- [ ] Inspect largest errors and determine whether they relate to sparsity, outliers, reference provenance or feature mismatch.
- [ ] Compare random and grouped validation outcomes; explain the generalisation gap, if any.
- [ ] Examine the impact of rounding and capping in the reference data.
- [ ] If practical, calculate uncertainty intervals using a method appropriate to the available data and assess their coverage.
- **Output:** error-analysis report, robustness tables and documented limitations.
- **Annotation:** uncertainty estimation is optional; do not label model predictions as “high confidence” without a validated uncertainty measure.

### 11. Build a minimal demonstrator — **8 h**
- [ ] Implement a small Streamlit or command-line interface for food/category, nutrient and preparation-method selection.
- [ ] Call the same feature-extraction and prediction modules used in experiments.
- [ ] Display the estimated factor, model, relevant support information and an explicit estimate/not-measurement warning.
- [ ] Handle unsupported or poorly represented combinations by refusing the estimate or clearly flagging it.
- [ ] Test the end-to-end input-to-prediction pipeline.
- **Output:** working demonstrator.
- **Annotation:** do not build a nutrition app. The demonstrator is a thin front end to the validated prediction engine.

### 12. Documentation, reproducibility and final testing — **14 h**
- [ ] Document architecture, data schema, algorithms, installation, usage and experiment commands.
- [ ] Document data provenance, exclusions, validation methodology, results and limitations.
- [ ] Run the complete workflow from a clean environment: install, rebuild data, run tests, train, evaluate, recreate plots and launch demonstrator.
- [ ] Ensure all manual steps are documented or automated.
- **Output:** complete, reproducible codebase and project documentation.
- **Annotation:** write notes and record results throughout the project; reserve this step for consolidation and final verification.

### 13. Contingency reserve — **12 h**
- [ ] Keep unallocated for data quirks, mapping corrections, validation bugs, reruns or supervisor feedback.
- [ ] Use this reserve before cutting core evaluation or documentation.
- **Output:** resolved critical issues and schedule buffer.
- **Annotation:** do not spend this reserve on optional UI polish or extra algorithms while core milestones remain incomplete.

---

## Schedule (13 weeks; approximately 198 h)

| Week | Planned work | Hours |
|---:|---|---:|
| 1 | Setup; begin literature review and problem specification | 14 |
| 2 | Finish literature review; acquire data; begin audit | 16 |
| 3 | Complete audit and feasibility decision; begin data pipeline | 16 |
| 4 | Complete ingestion/normalisation; begin feature extraction | 16 |
| 5 | Finish features; begin validation framework | 16 |
| 6 | Finish validation; implement statistical baselines | 16 |
| 7 | Finish baselines; implement ML estimators | 16 |
| 8 | Finish ML estimators; begin main experiments | 16 |
| 9 | Main experiments | 16 |
| 10 | Finish experiments; begin error/robustness analysis | 16 |
| 11 | Finish analysis; demonstrator; documentation | 16 |
| 12 | Documentation, clean-run verification; contingency | 16 |
| 13 | Contingency and final adjustments | 8 |
| **Total** | | **198** |

**Dependency rule:** do not begin substantial model tuning until the data audit, canonical dataset and validation framework are complete. Documentation should be updated throughout, not left entirely to the final weeks.

---

## Decision gates and fallback routes

- **Gate A — after Step 3: data feasibility**
  - **Pass:** enough usable observations across several nutrients/methods for meaningful grouped evaluation → continue.
  - **Narrow:** coverage is uneven → restrict nutrients and preparation methods to well-supported subsets.
  - **Fail:** insufficient grouped coverage → discuss a changed target with the supervisor before building models.
- **FDC enrichment fails:** omit composition features; keep the USDA-only feature set.
- **Food descriptions cannot be mapped reliably:** use verified food-group codes and retain original descriptions; do not fabricate food identities.
- **ML does not beat the baseline:** report this honestly; identify the conditions where it helps and explain the limitations. A negative result can still answer the research questions.
- **Grouped results are much worse than random-mask results:** treat this as evidence of limited generalisation, not a reason to report only the more favourable random split.
- **Primary dataset is unsuitable:** last-resort alternatives are (1) a carefully justified matrix-completion experiment if the matrix structure supports it, or (2) a supervisor-approved change to raw-to-cooked nutrient-composition prediction. The latter overlaps with existing 2023 research and needs a distinct contribution.

## Suggested project structure

```text
nutrient-retention/
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
├── notebooks/
├── src/
│   ├── data/          # loading, normalisation, audit
│   ├── features/      # feature extraction and optional FDC linking
│   ├── models/        # baseline, k-NN, Random Forest
│   ├── evaluation/    # masking, splitting, metrics, experiment runner
│   └── prediction/    # shared prediction interface
├── experiments/
├── results/
│   ├── metrics/
│   ├── predictions/
│   └── figures/
├── app/
├── tests/
├── docs/
├── requirements.txt
└── README.md
```

## Key sources

- [USDA Table of Nutrient Retention Factors, Release 6 — Data.gov](https://catalog.data.gov/dataset/usda-table-of-nutrient-retention-factors-release-6-2007)
- [USDA retention-factor CSV](https://ndownloader.figshare.com/files/44488754)
- [USDA retention-factor data dictionary](https://ndownloader.figshare.com/files/44488757)
- [USDA original retention-factor documentation (PDF)](https://www.ars.usda.gov/ARSUserFiles/80400535/Data/retn/retn06.pdf)
- [USDA FoodData Central downloads](https://fdc.nal.usda.gov/download-datasets/)
- [Naravane & Tagkopoulos (2023), *Machine learning models to predict micronutrient profile in food after processing*](https://pmc.ncbi.nlm.nih.gov/articles/PMC10160345/)
- [ZČU KIV/BPR course information](https://portal.zcu.cz/ects/predmet/KIV/BPR?lang=cs&rocnik=3)
- [KIV project topics](https://www.kiv.zcu.cz/cz/pro-studenty/temata-projektu/)

**Final planning principle:** the first substantial technical deliverable is the data-audit report. It determines the actual prediction scope. The project should be narrowed based on evidence from that audit, rather than assuming in advance that every nutrient and preparation method can be modelled.
