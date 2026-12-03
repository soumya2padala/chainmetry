# Weather coverage and drift code update

- Live scoring retains the original 7-day shadow shipments and the saved trained model.
- `nws_within_horizon` and `nws_beyond_horizon` are new explanatory columns in `reports/live/live_scored_orders.csv` after the next live scoring run.
- `reports/live/live_summary.json` now contains `weather_coverage`, `nonzero_weather_coverage`, and `drift_psi_within_horizon` alongside the original drift PSI metrics.
- Dashboard Live radar shows an auto-updating warning about out-of-horizon shipments after refreshing live NWS scoring.
- No matching active NWS alert never proves safe weather. The service remains an active-alert feed, not complete forecast coverage; high PSI is monitored, not artificially suppressed.
- Run `python -m pytest -q` to test; use the notebook's existing launcher to open Streamlit after replacing the project directory. In the dashboard choose `Refresh live NWS alerts` to populate the new fields (internet access required).
- The original `reports/live` snapshots in this archive are preserved; refresh for current results.
- Testing: 22 tests passed; fixture-driven live scoring completed with 300 replayed shipments. Model-loading emitted dependency version warnings in this environment. Verify model environment/version consistency before deploying outside the capstone demo.
