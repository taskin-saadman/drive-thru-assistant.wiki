# M1: Ollama behind an LLMClient interface

**PR:** [#2](https://github.com/taskin-saadman/drive-thru-assistant/pull/2) · **Merged:** 2026-12-21 · **Refs:** D2, D9

## Goal

Connect the project to the local language model behind an interface that the agent can rely on, and prove that the model returns **structured tool calls**: the mechanism the agent will use to change the cart.

## What was built (`src/drivethru/llm/`)

| File | Contents |
| --- | --- |
| `types.py` | Neutral dataclasses: `Message`, `ToolSpec`, `ToolCall`, `ChatResponse` |
| `client.py` | The `LLMClient` protocol (`chat(messages, tools) -> ChatResponse`) and `LLMError` |
| `ollama.py` | `OllamaClient`: translates our types to Ollama's `/api/chat` format and back |
| `__main__.py` | Smoke script: `uv run python -m drivethru.llm` |

### How a tool call works

The model is given a list of tools (name, description, JSON Schema for the arguments). Instead of answering in prose, it can reply with a structured request:

```
> Add two large fries to my order
tool call: add_item({"item_id": "fries", "size": "large", "quantity": 2})
```

The **code** then runs the tool and sends the result back as a `tool` message, and the model writes its spoken reply from that result. The model decides *what* should happen; the code makes it happen and stays the source of truth for the cart and prices.

## Design decisions

- **Interface plus adapter.** The plan already says Ollama will be replaced by llama.cpp in v0.2. The agent will depend only on `LLMClient` and our own types, so that swap means writing one new adapter, not rewriting the agent.
- **`think: false` is hard-coded (D9).** Qwen's thinking mode writes long hidden reasoning before answering, which costs seconds per turn on a 4 GB GPU. Hard-coding it means nobody can enable it by accident.
- **No streaming.** The app handles one turn at a time and speaks whole sentences, so waiting for the complete reply keeps the code simpler.
- **One error type with hints.** Connection failures, missing models, timeouts and malformed tool calls all become `LLMError` with an actionable hint ("is `ollama serve` running?", "run `ollama pull …`").
- **Tool-call ids are carried through.** Each `ToolCall.id` is sent back with the assistant's tool calls, and tool results set `Message.tool_call_id`. Ollama pairs results by order and ignores these fields, but llama.cpp's OpenAI-style server pairs them by id. Without ids, a turn like "two fries and a coke" (two calls in one reply) would be ambiguous after the swap. This was added after code review.
- **`httpx` as the HTTP client.** It's a plain HTTP client, so it works for Ollama, llama.cpp's server and FastAPI's test client in M6. It also lets the tests fake Ollama completely.

## Testing

- **Offline suite** (`tests/test_llm_ollama.py`) fakes Ollama with `httpx.MockTransport`. It checks the request shape (including `think: false`), tool-call parsing, id round-tripping, every error path, and that `OllamaClient.chat` has exactly the same signature as the interface.
- **Live test** (`tests/test_llm_ollama_live.py`) calls the real model. It is marked `ollama` and deselected by default, so CI needs no GPU.

## How to verify

```bash
ollama pull qwen3.5:4b
uv run python -m drivethru.llm     # prints an add_item(...) tool call, exits 0
uv run pytest                      # offline suite
uv run pytest -m ollama            # live test against the local model
```

## Known limitations

- On the 4 GB GPU the model runs partly on the CPU (about 39% CPU / 61% GPU with a 4096-token context), and the first call takes several seconds while the model loads. Latency targets are out of scope for v0.1.0.
