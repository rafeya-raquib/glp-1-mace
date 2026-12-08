# Data deposit: semaglutide vs tirzepatide and cardiovascular outcomes

Metadata and results for the article below, a target trial emulation comparing initiators of semaglutide (Wegovy) and tirzepatide (Zepbound) on major adverse cardiovascular events, among adults with overweight or obesity and established atherosclerotic cardiovascular disease, without diabetes. The study uses Komodo Health claims.

**Article:** Aubrac G, et al. Cardiovascular Outcomes in Semaglutide Versus Tirzepatide Users With Obesity and Atherosclerotic Disease: A Target Trial Emulation. *Diabetes, Obesity and Metabolism*. 2026. https://doi.org/10.1111/dom.71550

**Funding:** Robert Wood Johnson Foundation (grant no. 81311) and American Heart Association (award 25GLP1434734)

**Contact:** Gwen Aubrac (gaubrac@bu.edu)

**License:** MIT (see `LICENSE`). The license covers the files in this deposit; the article is published separately under CC BY-NC.

## What is and is not in this deposit

| | Included | Reason |
|---|---|---|
| Metadata | Yes | Data sources, code lists, variable dictionary and analysis definitions: everything needed to rebuild the cohort and variables from the same source data |
| Output | Yes | Every data-driven table and figure in the published article and its supplement, the numbers quoted in the text, and the cohort flow counts |
| Data | No | Komodo Health claims are licensed and cannot be redistributed. No patient-level or claim-level data are included |
| Code | No | Not shared |

All output is aggregate. Nothing in this deposit is at the patient level.

## Data access

The source data are Komodo Health's de-identified US claims (medical and pharmacy claims, enrollment, mortality), licensed to the investigators. Researchers can request access from Komodo Health (https://www.komodohealth.com) under their own license, subject to the vendor's data use agreement and fees. With access to the same tables, the files in `metadata/` define the cohort, exposure, outcomes, covariates and analyses.

## Contents

```
data_deposit/
  README.md
  metadata/
    data_sources.csv                   source tables and what each was used for
    code_list_diagnosis_procedure.csv  ICD-10-CM, ICD-10-PCS and CPT/HCPCS codes for inclusion,
                                       exclusion, outcomes and covariates, with claim setting,
                                       diagnosis position and time window
    code_list_ndc.csv                  National Drug Codes for the study drugs (with product and
                                       dose), liraglutide and other obesity medications
    code_list_drug_classes.csv         baseline and follow-up drug classes, identified by generic name
    variable_dictionary.csv            variables of the analysis files (not shared), with values
                                       and derivations
    analyses.csv                       the main analysis and the sensitivity analyses in the article
  output/
    output_manifest.csv                every output file: published item and title, analysis
    figures/                           .jpg
    tables/                            .rtf (formatted), .png (image of the same table), .csv, .xlsx
```

## Study design

- **Design:** target trial emulation, new-user active-comparator cohort.
- **Population:** adults aged 35 to 84 with a diagnosis of overweight or obesity, BMI of 27 or above, and atherosclerotic cardiovascular disease, without diabetes. Exclusions are listed step by step in `output/tables/consort_counts_2026_10_14.csv`.
- **Index date:** first paid fill of semaglutide or tirzepatide between 8 Nov 2023 and 30 Nov 2025. The main analysis keeps fills of Wegovy and Zepbound.
- **Baseline period:** the 365 days before the index date, with continuous medical and pharmacy enrollment.
- **Follow-up:** from the index date to the first of the outcome, treatment discontinuation (90-day grace period), treatment switch, loss of coverage, bariatric surgery, 30 Apr 2026, and 365 days.
- **Primary outcome:** revised 5-point MACE (stroke, myocardial infarction, hospitalization for heart failure or unstable angina, coronary revascularization, all-cause death). Secondary outcomes: revised 3-point MACE (stroke, myocardial infarction, death) and each component.
- **Main outcome definition:** stroke and myocardial infarction from inpatient or emergency department claims, any diagnosis position; hospitalization for heart failure or unstable angina from inpatient claims, any diagnosis position. Patients with a stroke or myocardial infarction claim in the 180 days before the index date are excluded.
- **Estimand:** per-protocol hazard ratio, semaglutide vs tirzepatide. A hazard ratio above 1 means a higher hazard on semaglutide.
- **Estimation:** stabilized inverse probability of treatment weights multiplied by time-varying inverse probability of censoring weights (discontinuation and switch, 30-day intervals, fitted by arm); weighted Cox models; weighted incidence rates per 1,000 person-years; percentile confidence intervals from 1,000 bootstrap replicates that refit all weights. The covariates of the weight models are the 34 baseline variables in `metadata/variable_dictionary.csv` (`year` through `sglt2_washout`).

## Output

`output/output_manifest.csv` maps each file to its item and title in the published article and supplement. File names follow `<id>_<name>_<date>.<ext>`:

| Prefix | Content |
|---|---|
| `fig03`, `fig04` | Figures 3 and 4 |
| `otab05` to `otab12` | Online Tables 5 to 12 |
| `ofig01` to `ofig15` | Online Figures 1 to 15 |
| `text_` | Numbers quoted in the text (crude event counts, crude stroke incidence, dose) |
| `consort_counts` | Counts behind Figure 2 (cohort flow diagram) |
| `phtest_summary` | Proportional hazards test statistics |

The date in the file names (`2026_10_14`) is the date the cohort was built, not the date the output was produced.

Not produced from data, so not in this deposit: Figure 1 (study design), Figure 2 (drawn from `consort_counts`), and Online Tables 1 to 4 (emulation components and code lists; the code lists are in `metadata/`).

Notes on reading the output:

- Table and figure numbers follow the published supplement.
- `otab10`, `otab12` and `phtest_summary` include a row for all-cause mortality that the published Online Tables 10 and 12 omit (too few deaths). The other values are the same.
- In forest plots, all-cause mortality is shown as "-" where there were too few deaths for a stable estimate.
- In `consort_counts`, steps 5, 41 and 42 are reconciliation steps between processing stages, not exclusion criteria. Steps 44 and 45 give the analytic cohort by arm (6,817 semaglutide, 8,526 tirzepatide).
- `otab05` codes age group and BMI category by the lower bound of each category (see `metadata/variable_dictionary.csv`).

## Software

Cohort construction used Stata; weighting, estimation, tables and figures used R.
