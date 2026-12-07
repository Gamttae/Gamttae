Hi, I'm **Tae-kyung** — an indie game developer based in Seoul.

I build bite-sized games for PC and mobile web, and experiment with local LLMs and AI agent workflows.

**Focus**
- Gameplay & client engineering (Unity · C# · TypeScript · HTML5)
- Build & asset size optimization for web/desktop games
- Local LLM & developer workflow tooling (Python)

**Open Source**
- [cjk-font-subset](https://github.com/Gamttae/cjk-font-subset) `v0.1.1` — Lightweight CLI to trim CJK/Korean web fonts to used glyphs
- [gguf-fit](https://github.com/Gamttae/gguf-fit) `v0.1.3` — Check if a GGUF model fits your VRAM & RAM with partial offload estimates before downloading
- [llm-speed-diff](https://github.com/Gamttae/llm-speed-diff) `v0.1.4` — Benchmark and diff local/remote OpenAI-compatible LLM streaming speed with answer checks
- [eval-diff](https://github.com/Gamttae/eval-diff) `v0.1.3` — Zero-dependency Python CLI to diff two LLM `.jsonl` evaluation runs (accuracy, latency p50/p95, cost, per-sample regressions) with a CI gate and a self-contained HTML report
- [canvas-dpi-fix](https://github.com/Gamttae/canvas-dpi-fix) `v0.1.2` — Crisp HiDPI/5K HTML5 canvas scaling and accurate pointer coordinate mapping
- [srt-vtt-clean](https://github.com/Gamttae/srt-vtt-clean) `v0.1.3` — Clean Whisper/YouTube SRT & VTT transcripts into readable Markdown, text, or SRT
- [unity-build-size](https://github.com/Gamttae/unity-build-size) `v0.1.2` — Parse Unity Editor.log build reports, diff builds, and enforce size budgets in CI
- [context-pack](https://github.com/Gamttae/context-pack) `v0.1.1` — Pack a codebase into a token-budgeted LLM prompt with AST signature fallback and secret redaction
- [mcp-schema-lint](https://github.com/Gamttae/mcp-schema-lint) `v0.1.2` — Zero-dependency linter & token budget analyzer for MCP / OpenAI / Anthropic tool JSON schemas
- [sprite-sheet-pack](https://github.com/Gamttae/sprite-sheet-pack) `v0.1.2` — Zero-dependency PNG sprite atlas packer with trim, extrude, dedupe, and JSON/CSS/Godot/Unity export
- [palette-quant](https://github.com/Gamttae/palette-quant) `v0.1.1` — Zero-dependency PNG palette quantizer and ditherer (PICO-8, Game Boy, Endesga-32, `.gpl`/`.hex`, median cut, Bayer & Floyd-Steinberg)
- [wav-loop-trim](https://github.com/Gamttae/wav-loop-trim) `v0.1.3` — Zero-dependency WAV analyzer and click-free seamless loop trimmer for game audio
- [llm-log-scrub](https://github.com/Gamttae/llm-log-scrub) `v0.1.1` — Scrub or pseudonymize API keys, tokens, emails, and IPs from LLM `.jsonl` traces & prompts
- [retro-sfx](https://github.com/Gamttae/retro-sfx) `v0.1.0` — Zero-dependency procedural 8-bit/retro game SFX synthesizer CLI (WAV output, seeds, JSON presets)
- [jsonl-dataset-lint](https://github.com/Gamttae/jsonl-dataset-lint) `v0.1.2` — Zero-dependency CLI to lint, deduplicate, and check train/val leakage in LLM fine-tuning `.jsonl` datasets, with a streaming mode and measured MinHash benchmarks
- [glb-budget-check](https://github.com/Gamttae/glb-budget-check) `v0.1.1` — Zero-dependency `.glb`/`.gltf` 3D asset inspector and CI budget gate (triangles, draw calls, textures incl. KTX2, bones, bytes)
- [gguf-inspect](https://github.com/Gamttae/gguf-inspect) `v0.1.1` — Zero-dependency GGUF v2/v3 model file inspector and diff CLI (metadata KV, chat templates, per-tensor quantization breakdown, split multi-shard files)
- [rag-chunk-lint](https://github.com/Gamttae/rag-chunk-lint) `v0.1.1` — Zero-dependency RAG chunk quality linter (RCL001–008) and chunking strategy benchmark with BM25 query-set retrieval evaluation
- [prompt-cache-lint](https://github.com/Gamttae/prompt-cache-lint) `v0.1.0` — Zero-dependency CLI that lints LLM request traces for prompt-cache killers and estimates cache hit rate and cost
- [mcp-probe](https://github.com/Gamttae/mcp-probe) `v0.1.0` — Zero-dependency CLI that spawns a local MCP stdio server, detects stdout pollution, times the JSON-RPC lifecycle and runs declarative smoke tests
