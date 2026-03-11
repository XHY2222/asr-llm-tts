# AGENTS.md

Operational guide for coding agents working in this repository.

## Scope and Layout

- Git repository root: `/root/Realtime-chat`
- Main project source lives in: `/root/Realtime-chat/Realtime-chat`
- Treat `/root/Realtime-chat/Realtime-chat` as the application root for most code edits and command execution.

## Rule Files Check

- Cursor rules (`.cursor/rules/` or `.cursorrules`): **not found**
- Copilot rules (`.github/copilot-instructions.md`): **not found**
- If these files are added later, read and follow them before making changes.

## Environment and Setup

### Python version and virtualenv

- Use Python 3.10+ (3.11 also works in most environments).
- Create and activate a virtual environment before installing dependencies.

```bash
cd /root/Realtime-chat/Realtime-chat
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
```

### Install dependencies

- Primary dependencies:

```bash
pip install -r requirements.txt
```

- Reference lock-style dependency list exists at `requirements_common.txt`.
- GPU mode requires additional CUDA/cuDNN/PyTorch steps documented in `README.md`.

## Build / Run / Lint / Test Commands

Run all commands from:

```bash
cd /root/Realtime-chat/Realtime-chat
```

### Build

- No formal build pipeline is configured.
- Sanity-check Python syntax for the project:

```bash
python -m compileall RealtimeSTT utils tests
```

### Run

- Launch NiceGUI web UI:

```bash
python webui.py
```

- Launch backend websocket service:

```bash
python RealtimeSTT_server2.py
```

- Alternate server entrypoint:

```bash
python RealtimeSTT_server.py
```

### Lint / Format

- No mandatory linter/formatter config is present in repo (`ruff.toml`, `pyproject.toml`, `.flake8`, etc. not found).
- If linting is requested, use ad-hoc checks and keep edits style-consistent with surrounding code.
- Optional local lint command (only if tool installed):

```bash
ruff check RealtimeSTT utils tests
```

### Test

- There is no pytest/unittest suite configured; `tests/` contains runnable scenario scripts.
- Run a script-based test:

```bash
python tests/simple_test.py
```

- Real-time transcription demo test:

```bash
python tests/realtimestt_test.py
```

- Wake word demo test:

```bash
python tests/wakeword_test.py
```

### Running a single test (important)

- "Single test" in this repo means running one script in `tests/`.
- Use:

```bash
python tests/<script_name>.py
```

- Examples:

```bash
python tests/realtime_loop_test.py
python tests/translator.py
python tests/openai_voice_interface.py
```

## Code Style Guidelines (Repository-Specific)

Follow existing local conventions first. This codebase is mixed Chinese/English and favors pragmatic scripting patterns.

### Imports

- Keep imports at module top unless lazy import is required for optional dependencies.
- Preserve existing style when touching a file:
  - Some files group multiple modules on one line (for example `import sys, os, json`).
  - New files should prefer one import per line for readability.
- Order for new/cleaned modules:
  1. Standard library
  2. Third-party packages
  3. Local application imports (`from utils...`, `from RealtimeSTT...`)

### Formatting

- Use 4-space indentation; do not use tabs.
- Keep lines reasonably short (~88-120 chars) unless existing block uses longer lines.
- Keep existing quote style in touched files (both `'` and `"` appear in repo).
- Avoid large, unrelated reformatting passes.

### Types and Annotations

- Type hints are partial in this repo; add annotations for new public functions where practical.
- Do not block simple bugfixes on full type coverage.
- Prefer clear parameter names and explicit return behavior over heavy typing retrofits.

### Naming Conventions

- Existing conventions are mixed:
  - `snake_case` for most functions/variables
  - occasional `CamelCase` classes (`Common`, `Config`)
  - occasional non-PEP8 names (for compatibility)
- Match the style already used in the target file.
- Avoid renaming public functions/classes unless required by task.

### Error Handling and Logging

- Prefer `try/except` around network/audio/subprocess boundaries.
- Log exceptions with useful context; current code often uses:
  - `logging.error(...)`
  - `my_logger.error(traceback.format_exc())`
- When catching broad exceptions, either:
  - return a clear fallback (`None`/error dict), or
  - re-raise with context if failure should be fatal.
- Do not silently swallow exceptions.

### Configuration and Paths

- Runtime config is JSON-based via `utils/config.py` and `config.json`.
- Use `os.path.join` and repository-relative paths derived from `__file__` pattern already used.
- Ensure expected runtime directories exist before writing (`log/`, `out/`).

### Concurrency / Async / Realtime

- Code mixes threads, asyncio, websockets, and audio streaming.
- Keep thread/event-loop boundaries explicit; avoid blocking calls in async paths unless already present and acceptable.
- For long-running loops, preserve responsiveness and interruption behavior.

### Testing and Validation Expectations for Changes

- Minimum validation after Python edits:
  1. `python -m compileall RealtimeSTT utils tests`
  2. Run one relevant script in `tests/` or run affected entrypoint.
- For websocket/server changes, validate both text and audio channels if touched.
- For config-related changes, verify app starts with existing `config.json`.

## Change Management Guidance for Agents

- Keep patches focused and minimal.
- Do not introduce new heavy dependencies without clear need.
- Preserve backward-compatible behavior for existing scripts and config keys.
- Update `README.md` when user-facing run/setup behavior changes.
- If rule files are added later (`.cursorrules`, `.cursor/rules/*`, `.github/copilot-instructions.md`), update this guide accordingly.
