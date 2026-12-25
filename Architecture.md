# Architecture

## One turn, end to end

![One spoken turn: from microphone to reply](images/architecture-turn-flow.svg)

*Each column is a module in `src/drivethru/`. The highlighted step is built (M1); the rest is the planned design for M4–M6. The menu and cart behind the agent's tools are built in M2; see [[M2: Menu and cart|M2-Menu-Cart]]. Retrieval is built in M3; see [[M3: Retrieval|M3-Retrieval]]. The diagram's PlantUML source is [`images/architecture-turn-flow.puml`](images/architecture-turn-flow.puml).*

1. **Voice activity detection** (Silero VAD) decides when the customer has stopped speaking.
2. **Speech-to-text** (faster-whisper, CPU) turns the audio into text.
3. **Retrieval** picks the menu items most relevant to what was said. Only those items are given to the model, which keeps prompts small and stops the model from inventing items.
4. **The agent** sends the conversation and the available tools to the **LLM** (Ollama on the GPU). The model replies with tool calls such as `add_item`. The code runs each tool against the cart and sends the results back to the model.
5. **Text-to-speech** (Piper, CPU) speaks the reply.

Only one turn happens at a time: the microphone is closed while the agent speaks.

## Modules (`src/drivethru/`)

| Module | Responsibility | Status |
| --- | --- | --- |
| `llm/` | `LLMClient` interface and the Ollama adapter | **Built in M1** |
| `menu/` | Menu loading and the item model | **Built in M2** |
| `cart/` | Order state and the agent tools (`search_menu`, `add_item`, `update_item`, `remove_item`, `get_order`) | **Built in M2** |
| `retrieval/` | `Retriever` interface and a stdlib BM25 implementation | **Built in M3**, see [[M3: Retrieval\|M3-Retrieval]] |
| `agent/` | Turn loop and the order-phase state machine | M4 |
| `voice/` | VAD, STT and TTS wrappers | M5 |
| `web/` | FastAPI app, WebSocket mic streaming, read-only frontend | M6 |

## The LLM layer (built)

![The LLM layer: one interface, swappable backends](images/llm-layer.svg)

*Highlighted boxes are built (M1); dashed grey boxes are planned. PlantUML source: [`images/llm-layer.puml`](images/llm-layer.puml).*

- **Neutral types:** `Message`, `ToolSpec`, `ToolCall` and `ChatResponse` are plain dataclasses that belong to this project, not to any backend.
- **One method:** `LLMClient.chat(messages, tools) -> ChatResponse`. It doesn't stream and takes one turn at a time.
- **One error type:** every backend failure becomes `LLMError`, so callers only ever catch one exception.

The agent depends only on the interface, so swapping Ollama for llama.cpp in v0.2 means adding a new adapter, not rewriting the agent. See [[M1: LLM Client|M1-LLM-Client]] for the details.

## Agent states

The backend owns the agent state and pushes every change to the browser over the WebSocket. The frontend never works out the state for itself.

| State | Meaning |
| --- | --- |
| Idle | Session not started |
| Listening | Mic open, waiting for or hearing the customer |
| Thinking | Transcribing, retrieving, calling the model; mic closed |
| Speaking | Agent audio playing |
| Done | Order confirmed |
