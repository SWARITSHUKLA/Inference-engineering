# Inference-engineering
The projects for my youtube Inference engineering series

## Chapter 1: LLM Inference & Streaming Benchmark
Notebook: [`chapter 1/llm_inference_benchmark.ipynb`](chapter%201/llm_inference_benchmark.ipynb)

### What We Did
- Downloaded and loaded **`gpt2`** (`124.4M` params) and **`Qwen/Qwen3-1.7B`** (`1,720.6M` params) from Hugging Face on Apple M4 (`mps`, `torch.float16`). *(Note: `Qwen3.8` checkpoints on Hugging Face start at `27B`, so `Qwen/Qwen3-1.7B` was used for the 1–2B model.)*
- Set up an interactive Hugging Face `text-generation` pipeline cell (`input()` prompt with fallback default).
- Exposed a local FastAPI + Uvicorn SSE streaming endpoint (`POST /generate`) with a custom per-token `BaseStreamer`.
- Warmed up each model and sent `24` varied streaming requests (`max_new_tokens=32`, `concurrency=1`) using `httpx` to measure **E2E latency**, **TTFT**, **ITL** (mean, median, p50, p95, p99), **output tokens/sec**, and **requests/sec**.
- Plotted the empirical latency distributions with **P50 / P95 / P99** vertical markers (confirming right-skewed latency tails across E2E, TTFT, and ITL) alongside a **P50 / P95 / P99** percentile comparison bar chart.

### Results (Apple M4 MPS, 24 requests × 32 output tokens = 768 tokens)

| Model | Params | RPS | Output tok/s | Wall Time (s) | Metric (ms) | Mean | Median | p50 | p95 | p99 |
| --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: |
| `gpt2` | 124.4M | 2.83 | 90.43 | 8.49 | E2E Latency | 353.87 | 310.51 | 310.51 | 529.57 | 804.44 |
| `gpt2` | 124.4M | — | — | — | TTFT | 64.19 | 41.84 | 41.84 | 232.95 | 275.35 |
| `gpt2` | 124.4M | — | — | — | ITL | 9.34 | 8.27 | 8.27 | 14.85 | 32.03 |
| `Qwen/Qwen3-1.7B` | 1720.6M | 0.61 | 19.37 | 39.66 | E2E Latency | 1652.42 | 1577.80 | 1577.80 | 2003.43 | 2324.57 |
| `Qwen/Qwen3-1.7B` | 1720.6M | — | — | — | TTFT | 145.74 | 106.35 | 106.35 | 378.71 | 440.26 |
| `Qwen/Qwen3-1.7B` | 1720.6M | — | — | — | ITL | 48.59 | 45.73 | 45.73 | 68.21 | 117.68 |

