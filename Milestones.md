# Milestones (v0.1.0)

Each milestone is one branch and one pull request into `main`.

| # | Milestone | Done when | Status |
| --- | --- | --- | --- |
| M0 | [Repo setup with uv](M0-Repo-Setup) | CI passes on an empty test | ✅ Done, [PR #1](https://github.com/taskin-saadman/drive-thru-assistant/pull/1) |
| M1 | [Ollama behind an LLMClient interface](M1-LLM-Client) | A script gets a tool call back from the model | ✅ Done, [PR #2](https://github.com/taskin-saadman/drive-thru-assistant/pull/2) |
| M2 | [Menu and cart](M2-Menu-Cart) | `pytest` covers add, update, remove and totals | ✅ Done, [PR #3](https://github.com/taskin-saadman/drive-thru-assistant/pull/3) |
| M3 | [Retrieval behind a Retriever interface](M3-Retrieval) | Query "large fries" returns the fries item first | ✅ Done, [PR #5](https://github.com/taskin-saadman/drive-thru-assistant/pull/5) |
| M4 | Agent loop and order phases tracked in code | Transcript tests cover a 3-item order, the "anything else?" check, and a correction during read-back | ⏳ Next |
| M5 | Audio pipeline: VAD, faster-whisper, Piper | Recorded WAV orders are transcribed, answered and spoken back by a script | Planned |
| M6 | Web app: FastAPI + WebSocket, state indicator, captions, live order panel | A full order is placed in the browser by voice alone | Planned |
| M7 | README, demo, `v0.1.0` release | GitHub release `v0.1.0` exists | Planned |

## Later versions

- **v0.2.0:** menu ETL (D7, D8), llama.cpp with grammar-constrained tool calls, evaluation suite.
- **v0.3.0:** hybrid retrieval and phonetic matching, streaming speech recognition, barge-in, noise robustness.
- **v1.0.0:** polished demo and write-up.
