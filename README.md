# Research Posters & Reports · Shreya Jangada
 
Undergraduate research in human-centered AI, language model inference, and computational climate science.
 
| Project | Format | Advisor / Collaborators |
|---|---|---|
| [What Precipitation Isotopes Can and Cannot Tell Us About the Atmosphere](SESE_Identifiability_Poster.pdf) | Poster | Anders Lab |
| [AIRA: Structured Query Interpretation and Relevance Scoring for Scientific Literature Search](AIRA_Project_Report_Jangada.pdf) | Report | Prof. Kevin Chang |
| [Parallel Block Diffusion for Language Modeling](Parallel_Block_Diffusion_Poster.pdf) | Poster | Prof. Yongjoo Park, DAIS Lab |
| [Visualizing Transformer Attention Dynamics for KV-Cache Optimization](Visualizing_Inference_in_RAG_Poster.pdf) | Poster | Prof. Yongjoo Park, DAIS Lab |
 
## Summaries
 
**Precipitation Isotopes (Inverse Modeling).** Inverted a seven-parameter orographic precipitation and isotope model against δD at 93 sites. Long-term δD constrains the drift distance (wind speed × cloud delay, 40–58 km) but not speed or delay separately. Profile analysis, transfer-function analysis and synthetic recovery explain why. A vectorized Python port of the model runs about 170× faster than the original MATLAB.
 
**AIRA (Literature Search).** A retrieval assistant that parses research queries into structured intents and scores papers for relevance, built to make scientific search more transparent and controllable.
 
**Parallel Block Diffusion (LLM Inference).** Lets each block of a diffusion language model (LLaDA-8B) start denoising from its predecessor's partial state. This cuts forward passes from 128 to 35. On 500 GSM8K problems, latency drops from 3.74 s to 1.04 s (3.6×) and accuracy from 80.2% to 75.2%.
 
**Attention Visualization (Interpretability).** An interactive PyTorch + D3.js tool for inspecting multi-layer attention and Value-vector geometry in GPT-2. It surfaces sparse, anchor-heavy attention and redundant token representations that can inform KV-cache eviction.
 