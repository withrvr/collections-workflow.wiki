```
PS C:\Users\Raghav Rathi> whichllm
Leaderboard fetch failed: Client error '429 Too Many Requests' for url
'https://datasets-server.huggingface.co/rows?dataset=open-llm-leaderboard%2Fcontents&config=default&split=train&offset=4400&length=100'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429
Arena fetch failed: Client error '429 Too Many Requests' for url
'https://datasets-server.huggingface.co/rows?dataset=mathewhe%2Fchatbot-arena-elo&config=default&split=train&offset=0&length=100'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429

╭───────────────────────────────────────────────────────────────────── Hardware Info ──────────────────────────────────────────────────────────────────────╮
│ GPU 0: NVIDIA GeForce RTX 3050 6GB Laptop GPU — 6.0 GB (CUDA 13.0) — BW: N/A                                                                             │
│ CPU: 13th Gen Intel(R) Core(TM) i7-13650HX — 14 cores (AVX2)                                                                                             │
│ RAM: 23.7 GB                                                                                                                                             │
│ Disk free: 67.5 GB                                                                                                                                       │
│ OS: windows                                                                                                                                              │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯

                                               Recommended Models
┏━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━┳━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━┓
┃   # ┃ Model                                    ┃ Params ┃ Quant  ┃ Published  ┃ Downloads ┃ Score ┃ License  ┃
┡━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━╇━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━┩
│   1 │ Qwen/Qwen3-8B                            │   8.2B │ Q4_K_M │ 2025-04-27 │     13.6M │  49.5 │ apache-… │
├─────┼──────────────────────────────────────────┼────────┼────────┼────────────┼───────────┼───────┼──────────┤
│   2 │ Qwen/Qwen3-4B-Thinking-2507              │   4.0B │  Q8_0  │ 2025-08-05 │    366.1K │  47.5 │ apache-… │
├─────┼──────────────────────────────────────────┼────────┼────────┼────────────┼───────────┼───────┼──────────┤
│   3 │ Qwen/Qwen3-4B-Instruct-2507              │   4.0B │  Q8_0  │ 2025-08-05 │      3.5M │  42.2 │ apache-… │
├─────┼──────────────────────────────────────────┼────────┼────────┼────────────┼───────────┼───────┼──────────┤
│   4 │ Qwen/Qwen3.6-27B                         │  27.8B │  Q6_K  │ 2026-04-21 │      5.6M │  56.4 │ apache-… │
├─────┼──────────────────────────────────────────┼────────┼────────┼────────────┼───────────┼───────┼──────────┤
│   5 │ deepseek-ai/DeepSeek-R1-Distill-Llama-8B │   8.0B │ Q4_K_M │ 2025-01-20 │    388.6K │  39.5 │ mit      │
├─────┼──────────────────────────────────────────┼────────┼────────┼────────────┼───────────┼───────┼──────────┤
│   6 │ Qwen/Qwen3-4B                            │   4.0B │  Q8_0  │ 2025-04-27 │      6.4M │  38.9 │ apache-… │
├─────┼──────────────────────────────────────────┼────────┼────────┼────────────┼───────────┼───────┼──────────┤
│   7 │ microsoft/Phi-4-mini-instruct            │   3.8B │  Q8_0  │ 2025-02-19 │    453.2K │  37.3 │ mit      │
├─────┼──────────────────────────────────────────┼────────┼────────┼────────────┼───────────┼───────┼──────────┤
│   8 │ Qwen/Qwen3-32B                           │  32.8B │ Q5_K_M │ 2025-04-27 │      4.9M │  48.8 │ apache-… │
├─────┼──────────────────────────────────────────┼────────┼────────┼────────────┼───────────┼───────┼──────────┤
│   9 │ google/gemma-4-31B-it                    │  31.3B │ Q5_K_M │ 2026-03-11 │      8.3M │  48.7 │ apache-… │
├─────┼──────────────────────────────────────────┼────────┼────────┼────────────┼───────────┼───────┼──────────┤
│  10 │ Qwen/Qwen2.5-7B-Instruct                 │   7.6B │ Q4_K_M │ 2024-09-16 │     10.6M │  33.5 │ apache-… │
└─────┴──────────────────────────────────────────┴────────┴────────┴────────────┴───────────┴───────┴──────────┘
  Top pick confidence: Medium (direct benchmark, gap +2.0)
  Benchmark reference: 2026-05 curated snapshot; live AA / LiveBench / Aider merged when reachable.

PS C:\Users\Raghav Rathi>
```