# Chainmetry 4.0 — Gemini provider update

Gemini is opt-in via CHAINMETRY_LLM_PROVIDER=gemini; the default remains OpenAI for backwards compatibility. No additional packages or retraining required. Uses the existing requests dependency and Google Gemini REST API. Default Gemini model follows the recovered Colab notebook (gemini-3.5-flash-lite); use a supported free-tier model available to your account. Free-tier limits apply; Google may use submitted content to improve products. Send synthetic evidence only, never confidential records. No automatic provider switching or automatic external calls.

## Existing Colab session
1. Download Chainmetry_Gemini_Colab_Patch.zip, upload with google.colab.files.upload(), then extract into /content/Chainmetry_4.0 (not /content). The patch targets the original 4.0 release; if you have customized the affected files, back them up first. The refreshed manifest targets the complete original release plus these changes.
2. Create a Gemini API key in https://aistudio.google.com/apikey on a free-tier project. Add GEMINI_API_KEY to Colab Secrets and enable notebook access. Never put the key into source or logs.
3. Run:
```python
import os
from google.colab import userdata
os.chdir('/content/Chainmetry_4.0')
os.environ['PYTHONPATH'] = '/content/Chainmetry_4.0/src'
os.environ['GEMINI_API_KEY'] = userdata.get('GEMINI_API_KEY')
os.environ['CHAINMETRY_LLM_PROVIDER'] = 'gemini'
os.environ['CHAINMETRY_GEMINI_MODEL'] = 'gemini-3.5-flash-lite'
print('Gemini configured:', bool(os.environ['GEMINI_API_KEY']))
```
4. Run `!python verify_round4_release.py` and `!python -m pytest -q tests/test_gemini_provider.py tests/test_round4.py`.
5. Stop the existing Streamlit process (`process.terminate()` if that is your launch variable, otherwise stop the prior launch process) and rerun your previously successful launch cell. Select AI alert assistant, SH006337, consent, Generate verified AI alert. Expect `LLM-assisted — Verified sentence choices` and `Provider: gemini` only if the actual API response passes verification. Otherwise the deterministic baseline is displayed.

## Fresh installation
Extract the full ZIP into /content; follow the original ROUND4_RUN_GUIDE.md installation steps, then configure Gemini as above.

## Tests and limitations
Nine Gemini adapter tests and thirteen existing non-inference Round 4 tests passed in the development environment (22 total, one deselected). Provider responses are mocked. Live Gemini, the full dashboard suite and the model integration test were not rerun for this patch. All unchanged original archive members were compared byte-for-byte. The original trained models, datasets and historical reports were not edited. The assistant selects approved sentence variants; it does not generate independent factual claims or establish an improvement in clarity. No new experiment results are claimed.
