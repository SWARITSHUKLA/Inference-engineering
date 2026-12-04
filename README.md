# Inference-engineering
The projects for my youtube Inference engineering series

## Chapter 1: LLM Inference & Streaming Benchmark
Notebook: [`chapter 1/llm_inference_benchmark.ipynb`](chapter%201/llm_inference_benchmark.ipynb)

### What We Did
- Downloaded and loaded **`gpt2`** (`124.4M` params) and **`Qwen/Qwen3-1.7B`** (`1,720.6M` params) from Hugging Face on Apple M4 (`mps`, `torch.float16`). *(Note: `Qwen3.8` checkpoints on Hugging Face start at `27B`, so `Qwen/Qwen3-1.7B` was used for the 1–2B model.)*
- Set up an interactive Hugging Face `text-generation` pipeline cell (`input()` prompt with fallback default).
- Exposed a local FastAPI + Uvicorn SSE streaming endpoint (`POST /generate`) with a custom per-token `BaseStreamer`.
- Warmed up each model and sent `24` varied streaming requests (`max_new_tokens=32`, `concurrency=1`) using `httpx` to measure **E2E latency**, **TTFT**, **ITL** (mean, median, p50, p95, p99), **output tokens/sec**, and **requests/sec**.
- Plotted **Number of Requests** (and **Number of Token Steps** for ITL) vs latency (`ms`) using count-scaled KDE curves + histograms with **P50 / P95 / P99** points and vertical lines, alongside a **P50 / P95 / P99** percentile comparison bar chart.

### Results (Apple M4 MPS, 24 requests × 32 output tokens = 768 tokens)

| Model | Params | RPS | Output tok/s | Wall Time (s) | Metric (ms) | Mean | Median | p50 | p95 | p99 |
| --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: |
| `gpt2` | 124.4M | 2.97 | 94.92 | 8.09 | E2E Latency | 337.11 | 336.68 | 336.68 | 403.85 | 450.83 |
| `gpt2` | 124.4M | — | — | — | TTFT | 49.00 | 44.38 | 44.38 | 69.19 | 74.63 |
| `gpt2` | 124.4M | — | — | — | ITL | 9.29 | 8.81 | 8.81 | 14.53 | 17.36 |
| `Qwen/Qwen3-1.7B` | 1720.6M | 0.66 | 21.07 | 36.44 | E2E Latency | 1518.46 | 1487.71 | 1487.71 | 1694.22 | 1705.81 |
| `Qwen/Qwen3-1.7B` | 1720.6M | — | — | — | TTFT | 120.43 | 99.73 | 99.73 | 216.20 | 224.10 |
| `Qwen/Qwen3-1.7B` | 1720.6M | — | — | — | ITL | 45.09 | 44.38 | 44.38 | 50.90 | 59.18 |

