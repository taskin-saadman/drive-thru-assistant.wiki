# M0: Repo setup with uv

**PR:** [#1](https://github.com/taskin-saadman/drive-thru-assistant/pull/1) · **Merged:** 2026-12-21 · **Refs:** D10

## Goal

A reproducible project skeleton with automated tests, so every later milestone starts from a green build.

## What was built

- **Python 3.14 with `uv`** (D10): `pyproject.toml`, a committed `uv.lock`, `.python-version` and the `uv_build` backend, with the package at `src/drivethru/`.
- **Smoke test:** `tests/test_package.py` checks that the package installs from the src layout.
- **Continuous integration:** GitHub Actions runs `uv sync --locked` and `uv run --locked pytest` on every push and pull request. `setup-uv` is pinned to an exact release, and the workflow token is read-only. Later hardening ([PR #4](https://github.com/taskin-saadman/drive-thru-assistant/pull/4)) cancels superseded runs on the same branch, gives the test job a 10-minute timeout, and adds a job that builds the sdist and wheel on every push.
- **Local Stop hook:** `.claude/hooks/run-tests.sh` runs the suite whenever the coding assistant finishes a response and blocks once on failure, so broken tests are caught before they are committed.

## Design decisions

- **Why Python 3.14?** It's the newest release whose wheels cover the whole planned stack (faster-whisper/ctranslate2, piper-tts, silero-vad, onnxruntime, torch, av, numpy, FastAPI). 3.15 lacks onnxruntime wheels.
- **Why `--locked` everywhere?** CI and local runs fail if `uv.lock` is out of date with `pyproject.toml`, so "works on my machine" problems surface immediately.
- **Why no runtime dependencies yet?** Each dependency is added by the milestone that needs it, after approval, which keeps the dependency list small and justified.

## How to verify

```bash
uv sync
uv run pytest
```
