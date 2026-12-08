<div align="center">
  <a href="https://rushikeshgholap.com/#closing-cta-heading">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/argon-hero-dark.webp" type="image/webp">
      <source media="(prefers-color-scheme: light)" srcset="./assets/argon-hero-light.webp" type="image/webp">
      <img alt="Rushikesh Gholap · Forward Deployed Engineer" src="./assets/argon-hero-dark.webp" width="100%">
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://rushikeshgholap.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-portfolio-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/pill-portfolio-light.svg"><img alt="rushikeshgholap.com" src="./assets/pill-portfolio-dark.svg" height="31"></picture></a>
  <a href="https://rushikeshgholap.com/projects/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-specs-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/pill-specs-light.svg"><img alt="11 System Specs" src="./assets/pill-specs-dark.svg" height="31"></picture></a>
  <a href="https://rushikeshgholap.com/work/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-notes-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/pill-notes-light.svg"><img alt="ADRs & Notes" src="./assets/pill-notes-dark.svg" height="31"></picture></a>
  <a href="https://www.linkedin.com/in/rushikeshgholap"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-linkedin-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/pill-linkedin-light.svg"><img alt="LinkedIn" src="./assets/pill-linkedin-dark.svg" height="31"></picture></a>
  <a href="https://ieeexplore.ieee.org/document/10119420"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-ieee-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/pill-ieee-light.svg"><img alt="IEEE #10119420" src="./assets/pill-ieee-dark.svg" height="31"></picture></a>
  <a href="mailto:rushikeshgholap13@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-email-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/pill-email-light.svg"><img alt="Contact" src="./assets/pill-email-dark.svg" height="31"></picture></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/argon-bento-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/argon-bento-light.svg">
  <img alt="Engineering Focus Domains" src="./assets/argon-bento-dark.svg" width="100%">
</picture>

### Systems & Open-Source Blueprints

<details>
<summary><b>NativeBrain v3.0</b> · Multi-Tenant Agent Control Plane &amp; Hybrid GraphRAG &nbsp;<code>LangGraph · 5 MCP · Postgres RLS</code></summary>

<br/>

```mermaid
flowchart LR
    In["Inbound Text"] --> PII["ONNX GLiNER + Luhn (<25ms PCI/PHI)"]
    PII --> LG["LangGraph Control Plane"]
    LG --> Views["7 Read-Only Postgres Views (halfvec + tsvector RRF · 85 pgTap)"]
    LG --> PPR["Tenant-Sliced Neo4j 5 CSR PageRank (<180ms P95)"]
    PPR -->|"UUID Re-Join"| Views
    LG --> MCP["5 Zero-DML JSON-RPC 2.0 MCP Servers"]
    MCP --> WP["22-Col WriteProposal + SSE Claim Guard"]
```

- **Database-Kernel Isolation:** `nb_ai_worker` runs under a `300ms` statement timeout with zero base-table grants, querying strictly through `7` `security_barrier = true` views verified by `85` `pgTap` SQL assertions.
- **Governed MCP & Mutation Holdbacks:** Role-scoped `tools/list` discovery, SHA-256 JSON-Schema handshake pinning, reversible JSONB pre-image staging, and local quantized `vLLM` inference (`130` `pytest`, `477` `Vitest`, `85` `pgTap`).
- **Blueprint:** [Architecture Specification](https://rushikeshgholap.com/projects/nativebrain-causal-graphrag/)

</details>

<details>
<summary><b>FastChain</b> · Corrective Claim-Verification &amp; OTel LLM FinOps Engine &nbsp;<code>FastAPI · 3-Way RRF · DSPy · NLI</code></summary>

<br/>

```mermaid
flowchart LR
    Q["Enterprise Query"] --> RRF["3-Way RRF (pgvector + tsvector + Neo4j 2-3 Hop)"]
    RRF --> CE["Cross-Encoder Rerank"]
    CE --> DSPy["DSPy Atomic Claim Decomposer"]
    DSPy --> NLI["Span-Level NLI Gate (<=2 Hops · 4.5s Circuit Breaker)"]
    NLI -->|"Entailed"| Out["Verified Response + OTel Spans"]
    NLI -->|"Unentailed / SLA Cap"| Abs["Deterministic Abstention"]
```

- **Scale-Invariant Retrieval & Guardrails:** Fuses dense vector, lexical cover-density, and multi-hop entity-graph paths via `k=60` 3-way RRF before bounded `<= 2`-hop span-level NLI self-reflection.
- **FinOps & Latency Telemetry:** Exports per-request `OpenTelemetry` stage traces capturing `TTFT`, `tokens/sec`, NLI retry hops, and `cost-per-request`.
- **Blueprint:** [Architecture Specification](https://rushikeshgholap.com/projects/factchain-mini/) · [Engineering ADR](https://rushikeshgholap.com/work/factchain-mini/)

</details>

<details>
<summary><b>Healthcare Lakehouse GenAI</b> · Clinical RAG, GraphFrames &amp; Parallel HITL &nbsp;<code>AWS · Databricks · PySpark</code></summary>

<br/>

- **Multi-Application Lakehouse Spine:** Reusable `Terraform`-provisioned `AWS ECS` + `Databricks Unity Catalog` ingestion, retrieval, and governance substrate powering `6` clinical and regulatory applications (`~3.0s P95` `Databricks Apps` & `Mosaic AI Vector Search` assistant routed via `Mosaic AI Gateway` fallbacks, cost-per-request quotas, and citation gates).
- **Deterministic Simulation & GxP Sign-Off:** `PySpark GraphFrames` cross-jurisdictional `US FDA / EU EMA` and `HEOR` dependency graphs paired with parallel `15+` section `LangGraph` `Send()` / `interrupt()` clinician diff queues (`< 2 min` runtime, `Delta Lake` lineage, `400`-case evaluation gate).
- **Blueprint:** [Architecture Specification](https://rushikeshgholap.com/projects/healthcare-genai-platform/) · [Engineering ADR](https://rushikeshgholap.com/work/healthcare-genai-platform/)

</details>

<details>
<summary><b>0.68s Duplex Voice &amp; FinTech ML</b> · GPU Telephony, 28-Lang NLP &amp; Risk &nbsp;<code>GCP L4 · Whisper · TreeSHAP</code></summary>

<br/>

- **Full-Duplex Telephony Speech (`0.68s P95`):** `Asterisk ARI` RTP bridging + `160ms` `Silero VAD` barge-in debounce + `INT8/FP16 CTranslate2 Whisper` (`5x` concurrent channels per `24GB` `GCP L4` / `AWS A10G` GPU) + `Redis` dialogue FSM + streaming `Google Cloud Neural2` TTS.
- **Explainable Credit, Multilingual NLP & Spectral CV:** `105`-feature `XGBoost/LightGBM` credit underwriting (`< 10 min` SLA, `< 15ms` grouped `TreeSHAP`), `28`-language `Google MuRIL` + `Pinecone` fraud-escalation (`-28%` false negatives under `2%` alert cap), `< 50ms P95` `CatBoost + Redis` personalization, and `91%` F1 `OpenCV 2D-FFT` Moire tamper forensics.
- **Blueprints:** [Voice Agent Spec](https://rushikeshgholap.com/projects/realtime-multilingual-voice-agent/) · [Underwriting Spec](https://rushikeshgholap.com/projects/pdb-bank-loan-onboarding/) · [Multilingual NLP Spec](https://rushikeshgholap.com/projects/pay-me-loan-management/) · [2D-FFT CV Spec](https://rushikeshgholap.com/projects/adani-electricity-billing/)

</details>

<details>
<summary><b>RecSys, Diffusion &amp; Forecasting</b> · 1M+ SVD++, PLANNER DDPM &amp; IEEE Paper &nbsp;<code>PyTorch · Spark · Postgres</code></summary>

<br/>

- **Smart Local Guide (`1M+` Google Local Reviews):** Partitioned `PostgreSQL` interaction graph, 3-stage SQL bot/burst denoising, Transformer aspect-sentiment calibration, and `SVD++` ranking (`NDCG@K`, `MAP@K`) · [GitHub Repo](https://github.com/RushikeshGholap/Smart-Local-Guide) · [System Spec](https://rushikeshgholap.com/projects/smart-local-guide/)
- **DiffuNarrate (`PyTorch` Latent Diffusion):** Replication of Apple's NeurIPS 2023 PLANNER architecture pairing a warmup beta-annealed `Transformer VAE` with `1,000`-step cosine `DDPM` and `50`-step `DDIM` latent denoising · [System Spec](https://rushikeshgholap.com/projects/diffunarrate/)
- **Distributed Spark & Nonlinear Signal Dynamics:** [PySpark Clinical ML Pipeline (`DSCI_632_Project`)](https://github.com/RushikeshGholap/DSCI_632_Project) · [Nonlinear Fractal & Lyapunov Time-Series (`FractalAnalysis`)](https://github.com/RushikeshGholap/FractalAnalysis) · [Peer-Reviewed IEEE Xplore `#10119420` Grid Load Forecasting](https://ieeexplore.ieee.org/document/10119420)

</details>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/argon-stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/argon-stack-light.svg">
  <img alt="Technical Stack" src="./assets/argon-stack-dark.svg" width="100%">
</picture>
