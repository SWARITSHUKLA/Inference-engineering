# Inference-engineering
The projects for my youtube Inference engineering series

## Chapter 1: LLM Inference & Streaming Benchmark
Notebook: [`chapter 1/llm_inference_benchmark.ipynb`](chapter%201/llm_inference_benchmark.ipynb)

### What We Did
- Downloaded and loaded **`gpt2`** (`124.4M` params) and **`Qwen/Qwen3-1.7B`** (`1,720.6M` params) from Hugging Face on Apple M4 (`mps`, `torch.float16`). *(Note: `Qwen3.8` checkpoints on Hugging Face start at `27B`, so `Qwen/Qwen3-1.7B` was used for the 1–2B model.)*
- Set up an interactive Hugging Face `text-generation` pipeline cell (`input()` prompt with fallback default).
- Exposed a local FastAPI + Uvicorn SSE streaming endpoint (`POST /generate`) with a custom per-token `BaseStreamer`.
- Warmed up each model and sent `12` streaming requests (`max_new_tokens=32`, `concurrency=1`) using `httpx` to measure **E2E latency**, **TTFT**, **ITL** (mean, median, p50, p95, p99), **output tokens/sec**, and **requests/sec**.

### Results (Apple M4 MPS, 12 requests × 32 output tokens = 384 tokens)

| Model | Params | RPS | Output tok/s | Wall Time (s) | Metric (ms) | Mean | Median | p50 | p95 | p99 |
| --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: |
| `gpt2` | 124.4M | 2.74 | 87.78 | 4.37 | E2E Latency | 364.56 | 290.43 | 290.43 | 531.47 | 535.76 |
| `gpt2` | 124.4M | — | — | — | TTFT | 140.98 | 42.14 | 42.14 | 304.72 | 304.81 |
| `gpt2` | 124.4M | — | — | — | ITL | 7.21 | 7.29 | 7.29 | 10.17 | 12.09 |
| `Qwen/Qwen3-1.7B` | 1720.6M | 0.63 | 20.25 | 18.97 | E2E Latency | 1580.52 | 1478.00 | 1478.00 | 1801.01 | 1837.65 |
| `Qwen/Qwen3-1.7B` | 1720.6M | — | — | — | TTFT | 213.64 | 107.05 | 107.05 | 431.08 | 479.09 |
| `Qwen/Qwen3-1.7B` | 1720.6M | — | — | — | ITL | 44.08 | 44.07 | 44.07 | 48.47 | 51.53 |

