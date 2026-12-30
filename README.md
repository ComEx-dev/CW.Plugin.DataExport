# CW.Plugin.DataExport

Reference ComEx-Worker plugin that provides the `comex.data.export` task type
through the documented plugin runtime API. Imports only `conductor-python` and
`comex_worker.plugin_api`.

## Install

```bash
comex-worker plugin install cw.plugin.dataexport
```

The plugin registers its task definition on startup with
`register_task_def=True`. Worker Management must still approve `comex.data.export`
for the target worker before tasks are dispatched.

## Task input

`request_id`, `artifact_id`, `destination_id`; optional `output_format`,
`compression`, `expires_in_seconds`, `limits`.

## Output

An `ArtifactManifest` dict produced by `runtime.artifacts.write`, with the
export artifact ID derived from `comex.data.export` and the task
`idempotency_key`.

## Failure behavior

- Missing `request_id`, `artifact_id` or `destination_id`:
  `PluginError("INVALID_INPUT", ...)` — task fails without writing an artifact.
- Source artifact missing/expired/invalid or without resource scope: the
  runtime raises `PluginError` (`ARTIFACT_NOT_FOUND`, `ARTIFACT_EXPIRED`,
  `ARTIFACT_INVALID`, `ARTIFACT_SCOPE_MISSING`); no destination artifact is committed.
- Destination/format authorization or storage failures: runtime raises
  `PluginError` and staging is aborted.

## Local check

```bash
uv sync
uv run python -c "import importlib.util; spec = importlib.util.spec_from_file_location('plugin', 'data_export.py'); module = importlib.util.module_from_spec(spec); spec.loader.exec_module(module); print('ok')"
```

Full install/runner verification requires ComEx-Worker's plugin harness.
