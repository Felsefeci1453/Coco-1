# COCO-1 Phase 6.3.3 — Resumable Shard Pipeline Validation

Run from the project root in PowerShell:

```powershell
$env:COCO_STORAGE_DEPS = $env:TEMP
.\.venv\Scripts\python.exe storage\phase6_3_3_shard_pipeline_validation\SCRIPTS\run_validation.py
```

The script requires the existing project venv and the temporary Phase 6.3.2 dependency directory (PyArrow is not needed here; Zstandard is loaded from that directory). It uses CPU only and writes candidate-specific 250k-token shards under `ARTIFACTS_V4`. The 500M production proposal is never allocated. It refuses to start below the 50 GiB free-space guard. All writes are far below the 10 GB limit.

See `REPORT.md`, the design documents, `RESULTS.json`, CSV and logs for measured results and limits. This phase stops before tokenizer approval and pretraining. Kaggle has not been connected.
