# Development Setup

## Requirements

- Ubuntu, an NVIDIA GPU with 4 GB of VRAM or more, 16 GB RAM
- [`uv`](https://docs.astral.sh/uv/): it installs Python 3.14 automatically from `.python-version`
- [Ollama](https://ollama.com/) for the language model

## First-time setup

```bash
git clone https://github.com/taskin-saadman/drive-thru-assistant.git
cd drive-thru-assistant
uv sync                     # creates .venv from uv.lock
ollama pull qwen3.5:4b      # the D9 model
```

## Everyday commands

```bash
uv run pytest                                    # offline test suite (what CI runs)
uv run pytest -m ollama                          # live test against the local model
uv run pytest tests/path/test_file.py::test_name # a single test
uv run python -m drivethru.llm                   # smoke test: get a tool call from the model
```

Always go through `uv`; never use bare `pip` or `python`. Runtime dependencies are added with `uv add <pkg>` (only after approval), and dev-only tools with `uv add --dev <pkg>`. Commit `uv.lock` whenever `pyproject.toml` changes, because CI runs with `--locked`.

## Workflow

- One milestone per branch (`m<N>-<short-kebab-name>`), one pull request into `main`.
- Commits follow Conventional Commits, e.g. `feat(cart): compute line totals from menu prices`.
- Every PR is code-reviewed before merge, and this wiki is updated after it merges.
