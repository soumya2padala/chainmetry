# Chainmetry 4.0: supply-chain risk intelligence

An integrated capstone prototype for estimating shipment risk, explaining contributing factors and comparing mitigation scenarios under a receiver budget.

**Start:** follow [ROUND4_RUN_GUIDE.md](ROUND4_RUN_GUIDE.md) to run the upgraded dashboard with the existing trained models. The original notebooks and [FINAL_HANDOVER.md](FINAL_HANDOVER.md) remain historical research records; do not rebuild the model just to run the upgraded app.

**Final submission:** see [SUBMISSION_README.md](SUBMISSION_README.md) and `START_HERE_COLAB.ipynb`.

## Capabilities

- Grounded optional LLM alert composition with exact sentence-choice verification and offline fallback.
- Interactive fixed-threshold cost sensitivity and CSV export.

- Calibrated XGBoost serving model with SHAP explanations.
- Date-defined training, tuning, calibration, policy and test cohorts with outcome-maturity checks.
- Shared inference and input validation across Streamlit and FastAPI.
- Budget-aware scenario recommendations, human review and no automatic bookings.
- Verified historical XGBoost/LightGBM/CatBoost comparisons and portable original CatBoost BTS challenger.
- Integrated historical BTS explorer and optional live NWS context.
- Training-only distribution drift reference, source timestamps and failure handling.
- Locked dependencies, artifact hashes, regression tests and GitHub Actions checks.

## Evidence

| Experiment | Test rows | ROC-AUC | Interpretation |
|---|---:|---:|---|
| Final operations model | 1,552 | 0.68693 | Diagnostic temporal evaluation, synthetic outcomes |
| Original CatBoost + BTS | 790 | 0.73036 | Historical experiment, different dates/protocol |

These scores are not a head-to-head comparison. Operational forecasting on real shipment outcomes remains unvalidated. Weather does not alter the final serving score; historical weather/GSCPI in the uploaded artifacts are simulated. Live NWS alerts are shown as separate context.

## Local use

```bash
python -m pip install -r requirements-locked.txt
python -m pytest -q
PYTHONPATH=src python -m chainmetry.verify
python -m streamlit run dashboard/app.py
# Separate terminal
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000
```

On PowerShell, set `$env:PYTHONPATH = "$PWD/src"` before running package commands. See the handover for exact results, source provenance, budget assumptions, API examples, Colab setup and claim boundaries.

## Repository contents

`src/chainmetry` contains the model and application logic. `dashboard/app.py` is the unified app. `api/main.py` exposes shared inference. `data` holds original existing data. `models/final` and `reports/final` hold the integrated serving artifacts and audit evidence. `models/chainmetry3` and `reports/chainmetry3` preserve the original BTS experiment. `legacy` preserves superseded instructions and scripts.

## Reuse and attribution

Dataset source authenticity and redistribution terms must be checked against the original BTS export source before public redistribution. Team-generated code and synthetic data are supplied for capstone review; no open-source license grant is implied. Do not publish secrets or claim institutional sponsorship. AI assisted review/debugging/documentation, with team verification required.
