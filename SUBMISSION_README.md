# Chainmetry 4.0 final programming submission

Start with `START_HERE_COLAB.ipynb` for Google Colab, or `ROUND4_RUN_GUIDE.md` and `GEMINI_COLAB_GUIDE.md` for local execution. The notebook expects `Chainmetry_4.0_Final_Submission.zip`. For local Gemini use, set `CHAINMETRY_LLM_PROVIDER=gemini`, `GEMINI_API_KEY` securely, and `CHAINMETRY_GEMINI_MODEL` to an available compatible model ID. The default follows the recovered newer notebook, not a live availability check. No credentials are bundled intentionally.

All eight dashboard tabs are present, including AI alert assistant and Cost sensitivity. The assistant selects approved evidence sentences and falls back to rule-based text; the cost tool uses the fixed threshold and hypothetical costs. The original trained models and shipment data are preserved.

`reports/ai_evaluation_archived/` contains previously saved evaluation results, not newly executed experiments. Its summary reports 30 attempts, 30 accepted, zero fallbacks. These are recorded acceptance outcomes, not independent proof of predictive accuracy or human preference. The older run guide describes the earlier release before this evaluation.

Verification for this packaging run: 22 focused Gemini and cost-sensitivity tests passed (one model-integration test deselected); original release manifest passed before updates. Streamlit is absent from the packaging environment, so the complete dashboard suite and live Gemini requests were not rerun. Use the original pinned environment for demonstration.

Run `python verify_round4_release.py` to check the updated release manifest. No retraining was performed. The synthetic outcomes and hypothetical costs are not real-world operational validation.
