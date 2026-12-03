# Chainmetry 3.0 — Phase 1 (ocean freight / U.S. ports)

**This is an additive experimental extension. Chainmetry 2.0 remains unchanged.**

## Real-data source
Download a real export from [U.S. BTS Port Performance](https://www.bts.gov/ports), preferably the **Weekly Vessel Berthing Statistics by Port** dataset. This is genuine port operational measurement; it is **not** a vessel-level scheduled/actual ETA or shipment label. An alternative future source is [NOAA MarineCadastre AIS](https://marinecadastre.gov/ais/) (large geospatial datasets, require vessel-to-port event engineering). Both sources may use different field layouts; the importer deliberately rejects unsupported column names instead of guessing units.

## Colab / local steps
1. Copy this entire project somewhere separate from your 2.0 reference copy. Run commands from the `chainmetry` root.
2. `pip install -r requirements-chainmetry3.txt`
3. Download official BTS port performance CSV and inspect its column names/units. Create a **renamed copy** with `port`, `observed_date`, and at least one of `berth_hours` or `vessel_calls`. If the official measure is *days*, convert to hours explicitly in your processing, do not just rename.
4. `python -m chainmetry3.ingest --csv /path/to/BTS_export.csv`
5. `python -m chainmetry3.benchmark --input data/processed/chainmetry_20k_model_ready.csv`
6. `python -m pytest tests/test_chainmetry3_phase1.py -q` and existing `pytest tests/ -q`.

If the model-ready dataset says `OFFLINE_DEMO` in `reports/metrics.json`, rerun v2 on real NOAA/NY Fed inputs *before* representing benchmarks as trained on those real external signals.

## Files and meaning
- `chainmetry3/port_data.py`: schema validation, verified-source manifest, and strictly backward-looking port observations (`asof_port_join`).
- `chainmetry3/benchmark.py`: XGBoost/LightGBM/CatBoost comparisons on the **existing synthetic-labeled dataset**, using identical chronological splits, feature encoding, calibration, costs, and test period. **Does not deploy a winning model or claim real-world accuracy.**
- `data/external/bts_port/bts_port_performance.csv`: created only after a real official CSV is supplied.
- `reports/chainmetry3/model_comparison.csv`: created after models are installed and benchmarked.

## Safety against leakage and fabrication
- The port join only uses dates `<=` prediction dates, with configurable 45-day freshness window; missing matches stay NaN.
- No synthetic port observations are presented as real. No automatic port-name mapping, no data sourced from arbitrary unofficial URLs.
- Port traffic / vessel call counts are proxies for congestion, not guaranteed observed queue times.
- Current synthetic delivery labels **cannot** validate claims about real ocean shipment delivery. Real ETA prediction needs published schedule records and observed arrival events paired by vessel/voyage and time.

## Remaining Phase 2 work
Confirm BTS source field mapping/port identifiers, measure match coverage, align release dates, integrate verified as-of port features into a newly trained ocean-only model, add real AIS-derived historical port calls and a credible observed outcome, and independently validate on later time periods. Existing NWS weather drift limitation persists.
