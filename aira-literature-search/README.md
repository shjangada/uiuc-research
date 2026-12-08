# AIRA: AI Research Assistant
 
**Structured Query Interpretation and Relevance Scoring for Scientific Literature Search**
 
Shreya Jangada · Forward Data Lab, University of Illinois Urbana-Champaign · Advised by Prof. Kevin Chang
 
  
## Overview
 
Researchers rarely search with keywords alone. A request like *"recent EMNLP papers about RAG evaluation"* combines a topic, a venue, a time window and an idea of what counts as relevant. AIRA is a retrieval-augmented generation system for finding, comparing and synthesizing scientific literature. Its central design choice is to make the system's interpretation of each request explicit, inspectable and editable.
 
## System
 
- **Index:** arXiv cs.CL papers, extended through references and citations (Semantic Scholar), split into 800-token windows with 200-token overlap. About 3.9M chunks.
- **Query Analyzer:** one JSON-constrained LLM call extracts the topic, authors, venues, time range, query type and weighted relevance criteria. Outputs are validated, and the analyzer falls back to a broad search if parsing fails.
- **Retrieval:** ten parallel query rewrites over Elasticsearch, combined with reciprocal rank fusion and diversified at the paper level.
- **Relevance scoring:** weighted, interpretable scores shown with each result, plus a second-level semantic check that penalizes papers sharing a query's vocabulary but not its substance.
- **Interface:** filters fill from the analyzer's output, so users can see how their request was read and refine it.
- **Generation:** grounded on a deduplicated evidence set, with sources streamed before the summary. A full-paper mode covers questions where a single chunk lacks context.
 
## My Contributions
 
I led a three-person student team. I designed and built the Query Analyzer and its test suite, relevance scoring and the semantic check, paper-level deduplication and ranking fixes, and the dynamic filter interface. I also analyzed chunking failures and ran the evaluation.
 
## Evaluation
 
BM25 keyword baseline on [LitSearch](https://arxiv.org/abs/2407.18940):
 
| Method | Hit@1 | Hit@10 | Hit@100 | MRR@10 |
|---|---|---|---|---|
| BM25 | 0.273 | 0.526 | 0.749 | 0.352 |
 
The target paper is usually retrieved but rarely ranked first. Qualitative review surfaced failures these metrics miss: papers that are adjacent but not citable, chunks that identify the right paper but omit the evidence needed to use it, and results that vary across repeated runs.
 
## Next Steps
 
Measure and reduce run-to-run variation, preserve document context with late chunking or hierarchical retrieval, and evaluate the full pipeline against the BM25 baseline on LitSearch.
 