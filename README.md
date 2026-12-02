### Hi, I'm Jianheng Li

MS Computer Engineering @ USC Viterbi (class of 2028), based in Los Angeles. I build AI systems and the tooling around them — MCP servers, agent infrastructure, and ROCm/local-inference plumbing.

Currently contributing upstream to [huggingface/peft](https://github.com/huggingface/peft) and [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp).

#### Selected work

- **[godot-mcp](https://github.com/lide4144/godot-mcp)** — MCP server bridging AI agents to the Godot 4 editor/runtime: JSON-RPC 2.0 over TCP with NDJSON framing, 25 allow-listed tools, arbitrary code execution excluded by design. Found an engine-level UndoRedo crash (reproduced on 4.6 and 4.7.1).
- **[RAG_Assistant](https://github.com/lide4144/RAG_Assistant)** — research-paper RAG: ingestion, hybrid vector+BM25 retrieval, query rewriting, graph expansion, evidence gating; FastAPI SSE + Node WebSocket gateway. nDCG@10 0.682 (+5.9% over the BM25 baseline).
- **[GameAgent](https://github.com/lide4144/GameAgent)** — multi-agent Red-Green-Refactor pipeline (Designer/Tester/Programmer/Reviewer) turning natural-language game descriptions into Godot 4 code + GUT tests, executed in a real headless engine loop.
- **[pi-vision-agent](https://github.com/lide4144/pi-vision-agent) / [pi-terminal-tmux](https://github.com/lide4144/pi-terminal-tmux)** — vision (containerized Qwen3-VL via llama.cpp, p50 RTT 3.7 ms) and real-TTY control extensions for the pi coding agent.
- **[camera-record](https://github.com/lide4144/camera-record)** — zero-reencode camera recorder: MJPEG passthrough straight to MKV with live preview, ~0% CPU.

#### Upstream

- **llama.cpp** — confirmed [PR #29791](https://github.com/ggml-org/llama.cpp/pull/29791) fixes the Strix Halo Vulkan perf regression ([#33401](https://github.com/ggml-org/llama.cpp/issues/33401)) with a single-commit A/B (13.1× prefill, 5.0× decode); HIP/gfx1151 verification for [PR #33474](https://github.com/ggml-org/llama.cpp/pull/33474); discrete-vs-unified-memory scoping for the ROCm load lockup ([#33491](https://github.com/ggml-org/llama.cpp/issues/33491)).
- **peft** — troubleshooting-docs contribution ([#4280](https://github.com/huggingface/peft/issues/4280)).

#### Paper

*A General Review of Large Language Model Agents in Game Applications* — ICCSIT 2025 · [DOI: 10.1145/3783862.3783876](https://doi.org/10.1145/3783862.3783876)
