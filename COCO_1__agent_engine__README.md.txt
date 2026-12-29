# COCO-1 Phase 2 task-engine foundation

This directory is independent of the tokenizer project. It contains a local task runner, a SQLite store, demonstration tools and model adapter contracts. It is a foundation and does not implement a complete autonomous assistant.

## Requirements

Python 3.12 was used for testing. The demonstration uses only the standard library. No GPU, model weights, network service or additional package is required.

From `COCO_1/agent_engine` in PowerShell

```powershell
$python = "../.venv/Scripts/python.exe"
& $python -m unittest discover -s tests -v
& $python -m coco_agent.cli --db data/demo.sqlite submit "Merhaba dünya"
& $python -m coco_agent.cli --db data/demo.sqlite work --once
& $python -m coco_agent.cli --db data/demo.sqlite list
```

Use the returned task ID with `status` or `cancel`. Run `work` without `--once` in a separate terminal for a polling worker. Stop it with Ctrl+C. The application does not configure Windows startup.

```powershell
& $python -m coco_agent.cli --db data/demo.sqlite status TASK_ID
& $python -m coco_agent.cli --db data/demo.sqlite cancel TASK_ID
& $python -m coco_agent.cli --db data/demo.sqlite remember project "COCO project notes"
& $python -m coco_agent.cli --db data/demo.sqlite memories --query "COCO"
```

The CLI also exposes `edit-memory MEMORY_ID VERSION CONTENT`, `delete-memory MEMORY_ID` and `mark-interrupted TASK_ID`. Use the last command only after the worker has stopped. It records an interrupted state and does not rerun the task.

## Components

* `coco_agent/engine.py` runs bounded plans and records state transitions.
* `coco_agent/tools.py` supplies in-memory word statistics tools and a deterministic planner.
* `coco_agent/contracts.py` defines planner and inference interfaces and a JSON plan adapter.
* `coco_agent/local_backend.py` provides an optional CPU-first llama-cpp-python adapter.
* `coco_agent/store.py` persists tasks, events and explicitly saved memories.
* `coco_agent/chat.py` provides a JSON-ready task view.

The optional llama.cpp adapter requires a separately installed compatible `llama-cpp-python` package and a local GGUF file. Neither was installed or tested with real weights here. The CLI uses the demonstration planner. A caller can construct `JsonPlanner(LlamaCppBackend(path), tool_descriptions)` and pass it to `Engine` when integrating a model. Model output must be a JSON array of tool/arguments objects. Real model formatting and inference remain unverified.

## Scope and limitations

Only the word-statistics demonstration tools are provided. File, command, web and system adapters are absent. Permission modes, permission enforcement, approval cards and the requested security threat model are unimplemented. No security guarantees are established. Do not use this prototype for real-world tool execution.

Task objectives, plans, tool results and explicitly saved memories are stored in local SQLite without encryption or automatic sensitive-content filtering. Deleting a memory removes its current row, not copies in backups or text already present in task events. Use demonstration text.

See [architecture](docs/architecture.md), [memory](docs/memory.md), [chat integration](docs/chat.md) and [roadmap](docs/roadmap.md) for details and remaining work.
