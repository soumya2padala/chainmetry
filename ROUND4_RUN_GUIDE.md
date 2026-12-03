# Chainmetry 4.0 — Run guide

## What changed

The original six Streamlit views remain, with two additional tabs: **AI alert assistant** and **Cost sensitivity**. The original XGBoost and BTS CatBoost model bytes, calibration, serving threshold (0.29), training data, and final predictions are unchanged. FastAPI's original interfaces remain unchanged. No retraining is needed.

The assistant uses the existing scoring and budget-action services. A deterministic rule-based explanation is always available. With explicit opt-in and a configured OpenAI API key/model, the LLM chooses from approved sentence variants for risk, SHAP factors and action. The verifier rejects malformed JSON, missing/extra/duplicate fields, booleans or out-of-range choices. The final text is rendered locally from approved evidence, never from unrestricted LLM prose. This prevents new model-generated factual claims by construction, but does not independently certify the correctness of upstream inputs or the model itself. The LLM's contribution is intentionally narrow (wording selection); its value over the template baseline has not been established.

## 1. Windows PowerShell (recommended)

Extract the ZIP and open PowerShell in the `Chainmetry_4.0` folder (the folder containing `dashboard`, `src`, `models`, and `requirements-locked.txt`). Install Python 3.12 if needed; use the original project's locked dependency versions. Run:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements-locked.txt
.\.venv\Scripts\python.exe -m pytest -q
$env:PYTHONPATH = "$PWD/src"
.\.venv\Scripts\python.exe -m chainmetry.verify
.\.venv\Scripts\python.exe -m streamlit run dashboard/app.py --server.address 127.0.0.1 --server.port 8501
```

Open http://localhost:8501. The rule-based assistant and cost simulator do not need API credentials or an internet connection after dependency installation. Optional NWS refresh requires internet access. The original dependency lock was preserved, not re-resolved in this environment. If installation fails, retain the error log and use the original project's working Python 3.12 environment rather than silently replacing the model or dependency lock.

## 2. Optional live GenAI mode

Use an API key from your own OpenAI API account and a model available to that account that supports Chat Completions JSON object responses. API usage is separate from a ChatGPT subscription and can incur charges. Set credentials in the same terminal before launching Streamlit. Never commit keys or paste them into the project.

```powershell
$env:OPENAI_API_KEY = Read-Host 'Enter API key' -MaskInput
$env:CHAINMETRY_LLM_MODEL = Read-Host 'Enter supported API model ID'
.\.venv\Scripts\python.exe -m streamlit run dashboard/app.py --server.address 127.0.0.1 --server.port 8501
```

`-MaskInput` requires PowerShell 7. If using older Windows PowerShell, set the key as an environment variable using your OS's secure configuration mechanism. Do not write it into source code. On macOS/Linux use `python3.12 -m venv .venv`, `.venv/bin/python -m pip install -r requirements-locked.txt`, and `PYTHONPATH=src .venv/bin/python -m chainmetry.verify`; launch with `.venv/bin/python -m streamlit run dashboard/app.py`. Set the two environment variables securely before launch if using the LLM.

In the AI tab, choose a shipment and budget. The offline rule-based explanation appears immediately. To make an external API request, check the explicit consent box and click Generate verified AI alert. Only the approved synthetic evidence sentences (risk, threshold, SHAP labels/values/impacts, and selected scenario figures) are sent; the raw shipment table, shipment ID, receiver ID, and outcome labels are not sent. The external provider still receives those sentence contents. Do not use this capstone prototype with confidential customer records. No API calls occur automatically. Provider failure or invalid choices return an explicitly labeled rule-based fallback; raw provider errors and credentials are not displayed. The app does not book freight or execute decisions.

## 3. Shark Tank demonstration

1. Overview: show 20,000 synthetic shipment records and 1,552 diagnostic test shipments; final AUC 0.6869 and threshold 0.29.
2. AI alert assistant: select SH006337, retain its original budget. Existing model outputs: risk 73.85%; modeled expedited scenario 55.26%; estimated cost $143.23; modeled net benefit $42.60. These are associational, not causal intervention outcomes.
3. Show the offline baseline and, only if configured, the verified LLM-assisted variant. If the app reports fallback, present it as fallback, not as a successful LLM response.
4. Change the budget to $0; show that no action is selected. Human review remains necessary.
5. Cost sensitivity: use $1,000 missed-delay and $400 false-alert costs. The original modeled cost is $357,800 compared with $416,400 alert-all and $511,000 alert-none. Change false-alert cost to $200 to demonstrate that the original advantage reverses. Alert-all is an unconstrained reference and exceeds the 40% capacity cap. Threshold and original model are never re-optimized by this tab.
6. Record the actual dashboard playback on your machine after the full test suite passes.

## 4. Verification and tests

The `reports/round4/` directory contains execution logs from the development environment (Python 3.13.5, not the original pinned Python 3.12 environment). Fresh results: 14 new tests passed; 53 non-dashboard tests passed (includes the 14 new tests); original artifact verification returned PASS. The full suite stopped at collection because Streamlit is absent. The extended Streamlit AppTest is included but not executed here. Loading the original pickled XGBoost model in the available environment produced a version warning; the verification still reproduced the saved predictions. Use the pinned environment for the final presentation. Live OpenAI calls were not tested; tests use injected/mock responses, not actual LLM outputs. No claim is made about comparative LLM quality, accuracy on real shipments, or actual savings.

`reports/final/` is the historical research output directory. Its old build manifest intentionally describes the old code, including the pre-4.0 dashboard. Use `reports/round4/release_manifest.json` to check the new package and `python verify_round4_release.py` to verify its hashes. `reports/round4/original_integrity.json` documents byte comparisons against the uploaded ZIP. No original trained models or data were modified. The original saved research reports and notebook files are retained without alteration.

## 5. Remaining research tasks (not completed)

- Live LLM smoke test and a blinded planner/user comparison against the rule-based baseline, measuring clarity, usefulness, unsupported claims and latency; report actual results and failures.
- A fair general-chatbot prediction benchmark on identical prediction-time inputs, if pursued separately.
- Real shipment outcome validation, sourced company-specific cost inputs, and competitor evidence.
- Final presentation update and product recording after local dashboard validation.

These limitations are important: synthetic labels, moderate classification performance, assumptions about feature availability, retrospective diagnostic evaluation, modeled costs and non-causal scenarios remain unchanged. Do not claim commercial validation, actual savings, or a successful live GenAI experiment from these unit tests.
