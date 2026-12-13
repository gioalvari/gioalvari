# Giordano Alvari

**LLM systems · ML evaluation · Computational biology**

I'm a Senior AI / ML Engineer at **Enel** in Florence. I build production LLM
systems and forecasting pipelines, and I care most about the evaluation that
tells us whether they work.

I started in computational biology: an MSc in Quantitative and Computational
Biology at the University of Trento, then single-cell eQTL work at **DKFZ** in
Heidelberg, in collaboration with EMBL. Outside work I bring the two together in
open-source benchmarks that test machine learning on biological data and drug
discovery tasks.

[Website](https://gioalvari.github.io) ·
[CV](https://gioalvari.github.io/cv/) ·
[LinkedIn](https://www.linkedin.com/in/giordano-alvari-137b7b10a/) ·
[Email](mailto:giordano.alvari@gmail.com)

## Work

**Senior AI / ML Engineer, Enel** · Florence · 2023–present

Technical ownership and delivery of LLM, retrieval and forecasting systems used
in operational and planning workflows across Italy and Spain.

- **Operational assistants**: tool-using systems that follow documented
  procedures, query monitoring and network interfaces, and write findings back
  to ticketing workflows.
- **Forecasting**: hierarchical churn and disconnection models with conformal
  intervals and price-scenario simulation.
- **Controlled retrieval**: authorization-aware RAG for audit documentation,
  with source citations and governed deployment.

I own architecture, backend implementation, model evaluation and delivery,
coordinate a small team, and work with operational and executive stakeholders.

**Machine Learning Engineer, Enel** · Rome · 2020–2023

Predictive systems on distributed customer and energy data: churn and
claim-prediction pipelines from ETL to serving, scenario forecasting,
segmentation and cross-selling, edge-deployable anomaly detection for battery
energy storage, and MLOps standards.

**Computational Biologist, DKFZ** · Heidelberg · 2019–2020

Designed and benchmarked a reproducible single-cell eQTL mapping pipeline with
EMBL, published in [*Genome Biology*](https://doi.org/10.1186/s13059-021-02407-x)
(2021).

## Projects

| Project | What it is |
| --- | --- |
| **[dwarfstar-mini](https://github.com/gioalvari/dwarfstar-mini)** | Small LLM inference engine for Apple Silicon in plain C and Metal, no dependencies. Runs Qwen3, Qwen3-MoE and hybrid Gated DeltaNet models; on an M4 Pro, Qwen3.6-35B-A3B decodes at 55.4 tok/s (llama.cpp 55.6) and prefills at 522 tok/s (llama.cpp 351). `C` `Metal` |
| **[sc-fm-bench](https://github.com/gioalvari/sc-fm-bench)** | Reproducible audit of perturbation-effect prediction on the Norman 2019 Perturb-seq screen. A training-free additive baseline scored a Pearson Δ of 0.746 against 0.616 for GEARS, which took about 17 CPU hours per seed. `Python` |
| **[RadixForge](https://github.com/gioalvari/radixforge)** | Radix-tree KV-cache orchestration that shares prompt prefixes across concurrent agents through native `llama.cpp` APIs: 288 ms vs 1,857 ms time to first token for 8 agents. `C++` |
| **[GridCast](https://github.com/gioalvari/gridcast)** | Leakage-safe probabilistic energy forecasting with PJM load, ERA5 weather, LightGBM and conformal calibration, plus a versioned serving API. `Python` |
| **[Agent Memory Layer](https://github.com/gioalvari/agent-memory-layer)** | OpenAI-compatible proxy giving agents persistent local memory with `llama.cpp` embeddings and SQLite. `C++17` |
| **[LocalLLM Bench](https://github.com/gioalvari/local-llm-bench)** | Reproducible local-inference evaluation across quality, throughput and memory. `Python` |
| **[target-agent-eval](https://github.com/gioalvari/target-agent-eval)** | Whether data tools help LLM agents in target discovery, with ground truth from a versioned Open Targets release. Work in progress. `Python` |

## Notes

- [Retrieved is not readable: calibrating an agent memory proxy](https://gioalvari.github.io/notes/conformal-memory/)
- [My benchmark found four bugs in my inference server](https://gioalvari.github.io/notes/prefix-sharing/)

## Stack

`Python` `C++` `C` `SQL` · LangChain · LlamaIndex · AWS Bedrock · FastAPI ·
Kubernetes · PySpark · MLflow · Airflow · Terraform · `llama.cpp` · Metal
