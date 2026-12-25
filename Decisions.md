# Decisions

The full decision log lives in `docs/PLAN.md` §3. This page summarises each decision and why it was made.

## Project decisions

| ID | Decision | Status | Why |
| --- | --- | --- | --- |
| D1 | v0.1.0 is a skeleton prototype: voice-only ordering + retrieval | Decided | Prove the whole loop works end to end before polishing any single part. |
| D1a | Voice only; no text input anywhere in the UI | Decided | The product is a drive-thru simulation; a typed fallback would undermine the point. |
| D1b | Hands-free turn-taking with VAD; one "Start order" click | Decided | Browsers need a user gesture before they allow mic access; after that, nothing should need hands. |
| D2 | Ollama for v0.1.0, llama.cpp later | Decided | Ollama is the fastest way to prototype. llama.cpp adds grammar-constrained JSON for reliable tool calls. |
| D3 | FastAPI backend, WebSocket, browser frontend | Decided | Bidirectional streaming of audio and state with a small Python stack. |
| D4 | A real fast-food menu as the data source | Decided | Realistic item names, sizes and modifiers make the problem honest. |
| D5 | Every version ships as a GitHub release with a semver tag | Decided | Clear, reviewable checkpoints. |
| D6 | Order state lives in code, not in the model's context | Decided | Small models make arithmetic and memory mistakes; the cart must be exact. |
| D7 | Menu data source: a hand-curated fixture of 15 popular items for v0.1.0; full menu ETL in v0.2.0 | Decided | A full import is a separate project. A small curated menu is enough to build and demo the ordering flow. |
| D8 | Menu storage format: JSON (`data/fixtures/menu_sample.json`) | Decided | Read with the standard library, so no new dependency, and the nested sizes and modifiers fit JSON directly. |
| D9 | `qwen3.5:4b` (Q4_K_M) with thinking disabled (`think: false`) | Decided | It fits in 4 GB of VRAM and supports tool calling. Thinking mode adds seconds of hidden reasoning per turn. |
| D10 | Python 3.14 managed with `uv` | Decided | The newest Python with wheels for the whole planned speech stack; `uv` gives fast, locked, reproducible environments. |

The v0.1.0 menu is the hand-entered fixture of 15 popular items in `data/fixtures/menu_sample.json`. Breakfast is excluded.

## Implementation decisions

| Milestone | Decision | Why |
| --- | --- | --- |
| M0 | `uv.lock` committed; CI and the local Stop hook both use `--locked` | Everyone runs exactly the same dependency versions; a stale lock fails loudly. |
| M0 | CI workflow token limited to read access | Least privilege for third-party actions. |
| M1 | Split into an `LLMClient` interface and backend adapters | The v0.2 llama.cpp swap must not ripple into the agent. |
| M1 | `think: false` hard-coded, not configurable | Enforces D9; nobody can switch thinking on by accident. |
| M1 | No streaming | One turn at a time and whole-sentence TTS make streaming unnecessary for now. |
| M1 | `httpx` as the only runtime dependency | Plain HTTP works for both Ollama and llama.cpp's server, is needed by FastAPI tests in M6, and lets tests fake the backend completely. |
| M1 | Tool-call ids carried through to tool results (`tool_call_id`) | llama.cpp pairs each tool result with its call by id (Ollama pairs by order). Adding the field now keeps M4's tool-result code stable across backends. |
| M1 | Live-model test is opt-in (`pytest -m ollama`) | CI and everyday test runs need no GPU and finish in well under a second. |
| M2 | Money stored as integer cents | Floating-point rounding can make totals wrong by a cent; integers are exact. |
| M2 | Readable string ids (`big-mac`) instead of numbers | The model writes item ids in tool calls, so names it can check are safer than opaque numbers. |
| M2 | A meal has its own price per meal size | Stores price meals as a whole, so storing that price avoids a second set of rules that could disagree. |
| M2 | Quantity capped at 99 per line | Without a cap, one line's total could grow without limit. |
| M2 | Tool errors returned as `{"error": ...}`, not raised | The model can read the message and recover on the next turn. |
| M2 | Only argument-binding failures reported as "invalid arguments" | A real bug inside a handler is raised, so it is not disguised as bad input from the model. |
| M3 | BM25 keyword ranking, not embeddings | An embedding model would compete with the LLM for the 4 GB GPU and can only be tested with fakes in CI. BM25 is deterministic and runs in plain Python. |
| M3 | Standard library only, no new dependency | Keeps the dependency list to what the project has approved. |
| M3 | Item names weighted three times; meal contents not indexed | A customer who says "fries" means the fries item. Indexing a meal's fries would let the meal outrank them. |
| M3 | Whole-word matching | Matching inside words adds noise. The trade-off is that "cheese" does not find "Cheeseburger"; this is recorded as a known limitation. |
| M3 | Speech-friendly normalisation: plurals, accents, filler words, joined word pairs | Spoken orders vary in plurals, accents and compound words ("cheese burger"), and the index should not depend on exact spelling. |
| M3 | `Menu.search` removed, not kept beside the retriever | Two search paths for the same tool would be two sources of truth. |
