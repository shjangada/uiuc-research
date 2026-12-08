# Visualizing Transformer Attention Dynamics for KV-Cache Optimization
 
Shreya Jangada, Tia Kashyap, Prof. Yongjoo Park, Haocheng Xia, Mihir Pamnani, Hanxi Wang · DAIS Lab, University of Illinois Urbana-Champaign

## Motivation
 
Long-context LLM and RAG inference stores key and value (KV) tensors for every prompt token, so GPU memory and time-to-first-token grow with context length. Most prompt tokens receive little attention during decoding, which means many KV entries could be evicted or merged. Designing those policies requires seeing which tokens attract attention and how value representations cluster across layers. Existing attention visualizers are not built to answer that question.
 
## Research Questions
 
1. **Attention sparsity:** How sparsely do decoder heads distribute weight across prompt tokens, and which tokens act as persistent anchors?
2. **Value-vector redundancy:** Do tokens form distinct clusters in value space, indicating opportunities for KV merging?
3. **Layer-wise dynamics:** How do token dependencies shift from early syntactic layers to deeper semantic ones?
 
## The Tool
 
An interactive browser tool that runs a forward pass, extracts per-layer, per-head attention matrices and value vectors, and renders them in linked views:
 
- **Layer-wise attention heatmap:** scrub through all 12 layers × 12 heads of GPT-2, with syntactic token highlighting and top-3 attention filtering.
- **Prompt-attention sequence view:** a 2D PCA projection of value vectors with k-means clusters, linked to arcs from each token to its three most-attended predecessors.
 
**Stack:** PyTorch + Hugging Face Transformers (extraction) · Flask (API) · scikit-learn (k-means, PCA) · Vue 3 + D3.js (interactive views)
 
## Findings
 
- **Attention concentration:** across layers and heads, attention mass concentrates on a small set of initial anchor tokens and key content words, while filler tokens receive little weight.
- **Value clusters:** k-means on value vectors groups tokens by syntactic and semantic similarity, suggesting that neighboring KV entries could be compressed or merged.
- **Layer specialization:** early layers attend diffusely and locally, while middle and late layers settle on a sparse set of high-signal context tokens.
 
## Limitations & Next Steps
 
The findings are qualitative, from GPT-2 on short prompts, with no latency or perplexity measurements under active eviction. Next steps are to scale the tool to long-context RAG prompts (4k–32k tokens) on Llama-3-8B and Mistral-7B, quantify cumulative attention sparsity to set adaptive eviction thresholds, and test attention-guided KV pruning in vLLM for memory and time-to-first-token savings.
 