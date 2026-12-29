# Phase 6.3.2 Storage Pilot

This directory contains a CPU-only format benchmark and storage design proposal. It does not select a tokenizer, modify previous phase artifacts, train a language model, or upload data.

## Reproduce on Windows PowerShell

Requirements: the project `.venv` with `tokenizers`, `sentencepiece`, and `numpy`; PyArrow 27.0.0 and zstandard 0.26.0 are installed to a task-scoped temporary target, not system-wide.

```powershell
$deps = Join-Path $env:TEMP 'coco_storage_pilot_deps'
if (-not (Test-Path $deps)) {
  .\.venv\Scripts\python.exe -m pip install --target $deps pyarrow==27.0.0 zstandard==0.26.0
}
$env:COCO_STORAGE_DEPS = $env:TEMP
.\.venv\Scripts\python.exe storage\phase6_3_2_storage_pilot\SCRIPTS\run_pilot.py
```

The script refuses to start below 50 GiB free space on the project drive. It creates benchmark files under an automatically cleaned temporary directory inside this phase directory. It does not write tokenized corpus binaries as permanent deliverables. Results, input membership metadata and rejection reasons remain for audit. Re-running regenerates only files in this phase directory.

## Files

- `PILOT_RESULTS.json` / `.csv`: actual measured sizes, timings, hashes and token counts.
- `PILOT_INPUT_MANIFEST.jsonl`: accepted document IDs, hashes, source/license fields and deterministic order.
- `LOGS/`: exclusion reasons and language/domain/source counts.
- `CONFIGS/pilot.json`: settings.
- `SCRIPTS/run_pilot.py`: benchmark implementation.
- `STORAGE_ARCHITECTURE.md`, `STORAGE_FORECAST.md`, `FORMAT_COMPARISON.md`, `SHARD_SPECIFICATION.md`, `DATASET_CARD.md`, `REPORT.md`: analysis and limitations.
- `MANIFEST.sha256`: hashes of deliverables, excluding itself.

The sample is the Phase 6.1.3 `release_v6/train.jsonl` training split only. The report states that 100M tokens were not achieved and that Kaggle account-specific storage was not tested.
