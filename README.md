# AgenticPM Approval Routing and Deterministic Control for Risk-Aware Prescriptive Maintenance

Experiments for risk-aware prescriptive maintenance: calibrated failure prediction, cost-sensitive maintenance decisions, and a multi-agent layer with verification and human approval routing, compared against an independently implemented deterministic twin and simpler baselines.

## What is here

- `agenticpm_experiments.ipynb` — the single code file: a self-contained notebook with all experiments: AI4I failure prediction and calibration, SHAP explanations, C-MAPSS remaining-useful-life and horizon prediction, five-fold engine-grouped policy replay (709 engines), fault-detection studies, ablations, latency and narration checks, the paired fault-injection replay, an explanation-on check (500 held-out decision points with explanations enabled vs disabled), cost sensitivity by repricing per-engine replay outcomes, a real compressor data check on MetroPT-3, and a power-consistency check wired into data validation with the AI4I fault studies rerun (unwired control vs wired). In that replay every policy arm sees exactly the same faults at the same decision points (common random numbers), faults are applied to every policy that consumes sensor features, and rolling/trend features are recomputed from the faulted raw sensor value.
- `results/` — result files: per-engine replay outcomes, pooled and per-subset summaries, paired tests, equivalence (TOST) tests, the fault schedule, per-decision explanation-on results (`shap_on_results.csv`), cost sensitivity (`cost_sensitivity.csv`), MetroPT-3 check results (`metropt_results.csv`), and power-consistency fault-study results (`validity_summary.csv`, `validity_by_fault.csv`, `ablation.csv`, `clean_test_check.csv`).

## Datasets

All datasets are downloaded in code from their official sources; no manual upload is needed.

- AI4I 2020 Predictive Maintenance Dataset, UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset (DOI 10.24432/C5HS5C, CC BY 4.0)
- NASA C-MAPSS turbofan engine degradation data (FD001–FD004), NASA Prognostics Data Repository: https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/
- MetroPT-3 metro train air compressor data, UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/791/metropt+3 (DOI 10.24432/C5VW3R, CC BY 4.0)

## How to run

In Google Colab: upload `agenticpm_experiments.ipynb` (File → Upload notebook), then Runtime → Run all. It installs dependencies, writes the project code, downloads the datasets, and runs every experiment with seed 42. Main experiments take a few minutes; the extended experiments about 10 minutes on CPU. Running the paired fault-injection replay section regenerates the replay CSV files in `results/`. The final sections regenerate `results/shap_on_results.csv` (explanation-on check, downloads AI4I in code), `results/cost_sensitivity.csv` (reprices `results/per_engine_replay.csv`, so run it after the replay section or use the committed file), `results/metropt_results.csv` (downloads MetroPT-3 in code; about 208 MB), and the power-consistency section regenerates `results/validity_summary.csv`, `results/validity_by_fault.csv`, `results/ablation.csv`, and `results/clean_test_check.csv` (downloads AI4I in code).

## Notes

- Narration is deterministic and template-based; no language model is used.
- SHAP explanations are evaluated separately. The SHAP explainability agent is disabled during the policy replay runs, so replay numbers describe the decision pipeline without per-decision explanations. The explanation-on check confirms enabling it changes no recommended action or approval flag on 500 held-out points.
- The redundant power channel in the power-consistency check is synthetic (clean mechanical power with 2% noise); wiring the check into data validation raised faulty-case routing to human review from 159/304 (52.3%) to 207/304 (68.1%) and cut incorrect automatic actions from 10/820 to 5/772, with clean-case referral unchanged at 21/696.
- Costs in the replay are assumed values (planned maintenance 500 units, failure 5,000 units), so lifecycle costs are simulation results under those assumptions.

## Headline paired fault result

Under 10% decision-point sensor faults with identical faults for every arm (709 engines): AgenticPM mean lifecycle cost 810.7 units per engine, deterministic twin 810.1, paired difference +0.56 (95% CI 0.07 to 1.41, permutation p = 0.117, 99.4% of engines identical), and no difference from the no-safeguard control. Equivalence within ±10 units per engine holds (TOST p < 0.001). Approval routing, not verification, carried the protective effect in the ablation study.
