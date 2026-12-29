# COCO-1 tokenizer engineering

CPU-based corpus preparation, tokenizer training, export and evaluation. No language-model training is included.

## Installation

Use Python 3.12 in a virtual environment from the `COCO_1` directory.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$python = ".\.venv\Scripts\python.exe"
& $python -m pytest tokenizer/tests -q
```

Commands below use PowerShell and assume that directory. Each output directory must be new. Existing results and input corpora are never overwritten by the commands.

## Corpus preparation

Provide UTF-8 JSONL with string fields `doc_id`, `text`, `language`, `domain`, `source`, `license` and `split`. Use `train` and `test` for the experiment. Keep other splits separate. Supply only material you are authorized to process and omit private credentials and unnecessary personal data. The pipeline records supplied provenance without independently verifying licenses.

```powershell
& $python tokenizer/source/prepare_corpus.py path/to/input.jsonl tokenizer/corpus/my_prepared --config tokenizer/configs/experiment.json
```

The output includes normalized documents, a rejection log, a SQLite deduplication index and a manifest. Sampling is deterministic hash-based acceptance, with optional `language_weights` and `domain_weights` in the range 0–1. Missing weights default to 1. Both acceptance tests must pass. Exact and near duplicates are checked across splits in input order. Near detection uses case-folded word shingles for comparison only and a 64-bit SimHash Hamming threshold of at most 3. It can yield false positives and miss semantic duplicates. Reorder or revise the source deliberately if split priority matters.

Invalid UTF-8, malformed JSON, missing fields, empty text, replacement characters, selected control characters and literal U+2581 are logged as rejections. U+2581 is reserved by SentencePiece's whitespace representation. Review rejection counts before training.

## Train and evaluate

```powershell
& $python tokenizer/source/run_experiment.py tokenizer/corpus/my_prepared/documents.jsonl tokenizer/configs/experiment.json tokenizer/benchmarks/my_run
& $python tokenizer/source/compatibility_audit.py tokenizer/benchmarks/my_run tokenizer/corpus/my_prepared/documents.jsonl tokenizer/manifests/my_run_compatibility.json
```

The runner trains each configured algorithm and vocabulary target independently, exports to HF, evaluates the test split, and writes comparison tables and per-step logs. Inspect `run.json` for failures. A successful export means files were written. Inspect `compatibility.json` and the audit for actual parity.

Individual steps can also be run directly.

```powershell
& $python tokenizer/source/train_sentencepiece.py tokenizer/corpus/my_prepared/documents.jsonl tokenizer/candidates/my_sp --algorithm bpe --size 32000
& $python tokenizer/source/train_hf_bpe.py tokenizer/corpus/my_prepared/documents.jsonl tokenizer/candidates/my_hf --size 32000
& $python tokenizer/source/export.py tokenizer/candidates/my_sp tokenizer/candidates/my_sp_hf
& $python tokenizer/source/evaluate.py tokenizer/candidates/my_sp tokenizer/corpus/my_prepared/documents.jsonl tokenizer/benchmarks/my_sp
```

SentencePiece uses byte fallback and identity internal normalization. The configured external normalization is applied during preparation. Training processes nonempty newline-separated lines and rejects lines longer than 16,384 UTF-8 bytes. Split long source documents explicitly with traceable IDs. Inference may encode longer text. Byte-level BPE uses a full byte alphabet. Neither trainer guarantees the requested vocabulary if the corpus is too small. Compare actual sizes in `training.json`.

## Reproduce the included fixtures

```powershell
& $python tokenizer/source/make_demo.py tokenizer/corpus/new_demo
& $python tokenizer/source/prepare_corpus.py tokenizer/corpus/new_demo/demo.jsonl tokenizer/corpus/new_demo_prepared --config tokenizer/configs/experiment.json
& $python tokenizer/source/run_experiment.py tokenizer/corpus/new_demo_prepared/documents.jsonl tokenizer/configs/experiment.json tokenizer/benchmarks/new_demo_run
& $python tokenizer/source/make_stress.py tokenizer/corpus/new_demo/demo.jsonl tokenizer/corpus/new_stress
& $python tokenizer/source/prepare_corpus.py tokenizer/corpus/new_stress/stress.jsonl tokenizer/corpus/new_stress_prepared --config tokenizer/configs/experiment.json
& $python tokenizer/source/run_experiment.py tokenizer/corpus/new_stress_prepared/documents.jsonl tokenizer/configs/experiment.json tokenizer/benchmarks/new_stress_run
```

The fixtures are authored and generated synthetic text. The stress fixture adds nonce words to exercise larger vocabularies. Neither is a representative Turkish corpus. The held-out set contains only 22 documents. See `../docs/results.md` for the observed results and limitations.

## Integrity and normalization

```powershell
& $python tokenizer/source/normalization_report.py tokenizer/manifests/normalization.json
& $python tokenizer/source/manifest.py tokenizer/benchmarks/my_run tokenizer/manifests/my_run_sha256.json
& $python tokenizer/source/manifest.py tokenizer/benchmarks/my_run tokenizer/manifests/my_run_sha256.json --verify
```

The SHA-256 inventory covers files under the specified directory. Retain the source corpus, preparation manifest, configuration, code and dependency versions to reconstruct a run. The checked-in requirements pin direct dependencies. The tested full environment is recorded in `manifests/pip-freeze.txt`.

## Integration

Load the exported directory with `transformers.PreTrainedTokenizerFast.from_pretrained(path, local_files_only=True)`. Set `add_special_tokens=False` for parity tests and insert BOS/EOS explicitly when constructing training sequences. Decode with `skip_special_tokens=False` to preserve markers. Apply the same external normalization used for training. Raw SentencePiece control spellings differ from HF added-token matching, as documented in the compatibility report.

For native SentencePiece, `tokenizer_api.special_id` inserts reserved IDs explicitly and `decode_preserving_specials` renders them literally. Native SentencePiece normally omits control IDs during decoding. Insert structural IDs only at application-defined boundaries.

GGUF conversion requires a concrete model configuration and tensors plus a supported llama.cpp converter. No model was supplied, so conversion remains untested. Before deployment, test the chosen architecture and compare token IDs using the actual llama.cpp runtime.
