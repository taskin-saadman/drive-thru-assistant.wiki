# Drive-Thru Voice Ordering Agent

A local web app where a customer places a fast-food order entirely by voice, the way they would at a real drive-thru. The customer clicks **Start order** once; after that, every exchange is spoken. Speech is transcribed on the CPU, a small open-source language model on the GPU decides what to do with the order, and the reply is spoken back.

The project runs on a single laptop (4 GB VRAM GPU, 16 GB RAM) and uses no paid APIs.

## Current status

| Version | Status |
| --- | --- |
| `v0.1.0`: skeleton prototype | In progress: **M0**, **M1**, **M2** and **M3** done, **M4** next |

See [[Milestones]] for the full roadmap.

## Guiding principles

- **Voice only.** There is no text box or typed fallback anywhere in the UI.
- **The code owns the order.** The cart, prices and totals are computed in code. The model only chooses which tool to call; it never states prices.
- **The order always ends with a check.** The agent asks "anything else?" after each item and reads back the full order and total before closing. This is enforced in code, not left to the model.
- **Everything local.** Open-source models only, all running on one machine.

## Pages

- [[Architecture]]: how a single spoken turn flows through the system
- [[Decisions]]: the project's decision log and the reasoning behind each decision
- [[Milestones]]: roadmap and per-milestone write-ups
- [[Development Setup|Development-Setup]]: installing, running and testing locally
