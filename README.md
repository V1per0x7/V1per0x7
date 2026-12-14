Working on GPU inference systems and speculative decoding.

Right now, I work on WaveSpec (currently private), a speculative serving engine that preserves model distribution (TV = 0). My work focuses on heterogeneous ragged verification, custom Triton and CUDA kernels, and reducing mixed batch tail latency across enterprise GPUs. Previously, I've worked in application security and built automated vulnerability tools.

WaveSpec full multi-GPU benchmarks, on almost all vital GPUs, raw logs, and a formal TV = 0 proof releasing soon.

X: [@viperssec](https://x.com/viperssec)

**WaveSpec v1.2 · A100 / L4 Benchmarks (`Qwen2.5-7B`, `Qwen3-8B` & `Qwen3-14B`)**

![WaveSpec Benchmarks](assets/wavespec_systems_benchmark_deep.png)
