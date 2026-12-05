<p align="center">
  <img src="assets/wavespec_logo_banner.png" alt="WaveSpec — Adaptive Speculative Inference Engine" width="100%" />
</p>

### Systems & GPU Inference Engineering

Building **WaveSpec** *(private)* — a lossless (`TV = 0`) adaptive speculative inference engine built from GPU memory-bandwidth physics up for mixed-traffic production serving.

- **Current focus:** CUDA / Triton kernels, heterogeneous ragged Split-KV verification, exact in-graph speculative sampling under penalties, hardware roofline profiling, and tail-SLO burst scheduling.
- **Previously:** Application security & autonomous vulnerability analysis (**VIPER**).
- **Stack:** `CUDA` · `Triton` · `PyTorch` · `FlashInfer` · `Python` · `C++` · `Linux`

---

### WaveSpec · Live-Silicon Results (`Qwen2.5-7B-Instruct` BF16, A100-40GB & L4-24GB)

- **Solo SWE Coding (A100):** `211.7 tok/s` (`4.72 ms/tok`) — **3.15× AR**, **2.35×** stock SGLang EAGLE-3, **1.56×** vLLM V1 EAGLE-3
- **Mixed Concurrent Serving (`C=16`, 2 SWE + 14 Chat, A100):** **3.01×** faster coding stragglers (`19.02 → 6.31 ms/tok`), **1.64×** makespan (`4.55 → 2.77 s`), while short chat peers run **19.1% faster** (`7.70 → 6.23 ms/tok`)
- **Active Penalties (`frequency_penalty > 0`, exact `TV = 0`):** **3.93× AR** on A100 (`4.38 ms/tok`) and **3.40× AR** on L4 (`18.52 ms/tok`) with verified `T = 0` & seeded `T = 0.8` parity, `0` OOM, `0` KV leaks
- **Burst Arrival SLO (`500 ms` short / `4 s` long, A100):** `3/48` → **`39/48`** (`81.25%`)

<p align="center">
  <img src="assets/wavespec_systems_benchmark_deep.png" alt="WaveSpec Cross-GPU Systems Benchmark" width="100%" />
</p>
