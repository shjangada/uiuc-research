# Parallel Block Diffusion for Language Modeling

**Tia Kashyap, Shreya Jangada, Mihir Pamnani, Yongjoo Park**
CS STARS Research Scholars · Poster, December 2026

![Poster](poster.png)

## Summary

Masked diffusion language models such as LLaDA generate text in blocks, and each block must finish denoising before the next one starts. That brings back the sequential bottleneck diffusion was meant to remove. We test **diagonal parallel sampling**: block *n+1* starts denoising as soon as block *n* has completed a single step, using block *n*'s partially denoised tokens as context. No retraining is needed.

With N blocks and S steps per block, sequential sampling needs N·S forward passes, while diagonal parallel sampling needs S + N − 1.

## Key results

Setup: LLaDA-8B-Instruct, greedy decoding, 128 generated tokens in 32 blocks of 4 tokens, 4 steps per block, 500 GSM8K problems.

| Sampler    | Forward passes | Avg latency | GSM8K accuracy |
|------------|---------------:|------------:|---------------:|
| Sequential | 128            | 3.74 s      | 80.2%          |
| Parallel   | 35             | 1.04 s      | 75.2%          |

Parallel sampling is **3.6× faster** and keeps most of the accuracy. The speedup comes from overlapping denoising steps across blocks; each block still receives all of its updates.

## References

1. S. Nie et al., "Large Language Diffusion Models," arXiv:2502.09992, 2025.
2. M. Arriola et al., "Block Diffusion: Interpolating Between Autoregressive and Diffusion Language Models," ICLR 2025.
3. K. Cobbe et al., "Training Verifiers to Solve Math Word Problems," arXiv:2110.14168, 2021.
4. X. Wang et al., "Diffusion LLMs Can Do Faster-Than-AR Inference via Discrete Diffusion Forcing," ICLR 2026. (Related approach that trains the model for inter-block parallel decoding.)
