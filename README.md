<!-- Generated from content/profile.json, checked metadata and scripts/render-profile.mjs. -->
# Hey, I'm Sourodeep 👋

![From models to working systems. AI systems, machine learning and dependable software.](assets/showcase-header.svg)

**Agentic AI · Machine learning · Dependable software**

I like the point where a model becomes a system: when its data changes, its tools fail, its memory fills up, and someone still needs an answer they can inspect.

My background connects machine-learning research, constrained computation and healthcare software engineering. I am pursuing an **M.Tech. in CSE at VIT Vellore** (CGPA 9.28/10, Rank 3), alongside my work as an **SDE Apprentice in AI, Healthcare & Android at Philips R&D Bengaluru** (May 2026 – May 2027). My record spans eight peer-reviewed IEEE, Springer, and CRC papers (IEEE IC-SIT 2024 Best Paper), an accepted *Frontiers in Artificial Intelligence* article, eight CGPDTM-published Indian patent applications, and Indian Industrial Design 435501-001.

I enjoy moving between the mathematics and the implementation: understanding an objective, building the mechanism, finding a stronger baseline, and tracing what broke. This page connects that work to code you can inspect, experiments with stated limits, and the research record behind it.

[Portfolio Hub](https://sourodeepkundu2025-hub.github.io/) · [Formal Portfolio](https://sourodeepkundu2025-hub.github.io/formal-portfolio/) · [Visual Portfolio](https://sourodeepkundu2025-hub.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/sourodeep-kundu-460b69270/) · [Google Scholar](https://scholar.google.com/citations?user=n7Fe3fsAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0001-1249-7136) · [ResearchGate](https://www.researchgate.net/profile/Sourodeep-Kundu) · [Email](mailto:sourodeepkundu9@gmail.com)

[Flagship repos](#flagship-open-source--research-artifacts) · [Public labs](#public-engineering-labs) · [Published research](#selected-published-research) · [Patents & design](#published-patent-applications--industrial-design) · [Research in progress](#research-in-progress) · [Experience](#selected-experience) · [Honors](#honors--competitive-programmes) · [Capabilities](#capabilities-with-an-evidence-trail)

## Flagship open-source & research artifacts

Verified public repositories publishing code, harnesses, and reproducible research artifacts:

| Public repository | Scope & inspectable artifacts |
| --- | --- |
| **[wandfuse](https://github.com/sourodeepkundu2025-hub/wandfuse)** | Rust hybrid retrieval engine: Block-Max WAND BM25+ + FP32/SQ8/BQ1 HNSW + zero-ML Entropy-Dispersion Adaptive Fusion (EDAF) + Anytime SLA latency controller. |
| **[quantcascade](https://github.com/sourodeepkundu2025-hub/quantcascade)** | Rust multi-precision (FP32/FP16/INT8/INT4) quantized ColBERT MaxSim + MarginMSE-distilled cross-interaction cascade reranker with 3D Pareto frontier evaluator. |
| **[rc-cite](https://github.com/sourodeepkundu2025-hub/rc-cite)** | Rust successor to Evidence Gate Lab: D4/D5 numeric/unit/inequality/negation hard veto, hybrid semantic verifier, conflict detection, Split-Conformal Risk-Controlled abstention (RC-Cite), and stdio MCP server. |
| **[academic-prose-humanizer](https://github.com/sourodeepkundu2025-hub/academic-prose-humanizer)** | Contract-driven 9-event LLM harness with 21-tool JSON-RPC 2.0 MCP server, declarative TOML hooks, SHA-256 locks, and stylometry checks. |
| **[calframe-results-artifact](https://github.com/sourodeepkundu2025-hub/calframe-results-artifact)** | Sanitized three-QPU IBM Heron r2 benchmark results and Pauli-frame / OpenQASM 3 dynamic compilation artifacts for CalFrame & CalLeap. |
| **[dequint-modular-interconnect](https://github.com/sourodeepkundu2025-hub/dequint-modular-interconnect)** | Confirmatory modular quantum interconnect engines, Stim/PyMatching decoded surface-code QEC benchmarks, sanitized IBM Heron r2 dynamic-circuit counts, and Source Data tables. |
| **[dequint-research](https://github.com/sourodeepkundu2025-hub/dequint-research)** | DEQUINT baseline discrete-event SeQUeNCe 1.3.0 simulation archive, native photonic checks, and 1,258 hash-pinned lineage records. |
| **[aura-q-data](https://github.com/sourodeepkundu2025-hub/aura-q-data)** | Curated intent benchmark and feasibility-aware QPU routing dataset with explicit abstention controls. |

## Public engineering labs

These are owned, runnable reference implementations. They demonstrate specific mechanisms; they do not stand in for private professional code or reproduce earlier research papers by association.

### 01 / Agent Reliability Lab

**Question:** what should a stateful workflow do when a tool fails—or commits an action but loses the acknowledgement?

The lab implements an exactly-once synthetic ledger, strict action/observation contracts, typed fault traces, idempotent replay, call budgets and paired task-level analysis. Failed requests are charged. The evaluator's state and fault schedule stay outside the controller interface.

[![Actual synthetic recovery results; step retry and checkpoint both achieve 99.5% success, with zero model calls.](assets/agent-results.svg)](https://github.com/sourodeepkundu2025-hub/agent-reliability-lab/blob/main/docs/AMENDMENT.md)

**Evidence:** the content-disjoint amendment has 40 tasks × five seeds × four controllers. Strong step retry and checkpoint recovery both reach **99.5% success**, with **7.18 mean tool calls** and zero paired advantage. The weaker restart comparison and the subsequent correction are both retained. This is a useful baseline/control finding, **not a novel checkpoint method or an LLM result**.

[Source & run instructions](https://github.com/sourodeepkundu2025-hub/agent-reliability-lab) · [Frozen results](https://github.com/sourodeepkundu2025-hub/agent-reliability-lab/tree/d919938e44ffdde2f26ddeb13b0c40da297dff3d/artifacts/amendment-content-disjoint-audit) · [CI](https://github.com/sourodeepkundu2025-hub/agent-reliability-lab/actions)

### 02 / Evidence Gate Lab

**Question:** can a retrieval system show what supports its output, respect a resource limit, and explicitly say when it cannot answer?

[![Implemented Evidence Gate pipeline: rank public passages, fit whole passages to a word budget, and check quotations. Authorized extractive reads or explicit abstention; no LLM.](assets/evidence-pipeline.svg)](https://sourodeepkundu2025-hub.github.io/evidence-gate-lab/)

The shared JavaScript core powers a browser instrument, CLI and regression tests. It validates source identities, excludes private-labelled fixtures, ranks by lexical coverage, selects complete passages and checks normalized quotations. Reduce the word budget, ask an unsupported question or request a write: the decision trace explains the result.

**Boundary:** invented documents and deterministic extraction, not semantic RAG, model reasoning or a production authorization boundary. Quote provenance does not establish truth or entailment.

[Try the interactive demo](https://sourodeepkundu2025-hub.github.io/evidence-gate-lab/) · [Code & tests](https://github.com/sourodeepkundu2025-hub/evidence-gate-lab) · [Actual browser preview](assets/evidence-demo.png)

### 03 / Circuit Route Lab

**Question:** how does limited connectivity change a circuit—and what does ideal quantum teleportation actually require?

[![Actual Circuit Route Lab browser view, with mesh routing, logical/physical mapping and a separate ideal teleportation panel.](assets/circuit-demo.png)](https://sourodeepkundu2025-hub.github.io/circuit-route-lab/)

Play a routing sequence, step through SWAP events and inspect the updated logical-to-physical mapping. The separate three-qubit statevector panel exposes measurement branches and conditional corrections. It connects earlier architecture research to an inspectable educational implementation.

**Boundary:** greedy routing is not globally optimal; ideal simulated fidelity is not a hardware result. The routing and teleportation panels do not claim to implement a physical quantum interconnect.

[Try the interactive demo](https://sourodeepkundu2025-hub.github.io/circuit-route-lab/) · [Code, tests & assumptions](https://github.com/sourodeepkundu2025-hub/circuit-route-lab)

### More application work

| Repository | What you can inspect |
| --- | --- |
| [Digital Art Commission](https://github.com/sourodeepkundu2025-hub/digital-art-commission) | Full-stack case-study application for commission records and business-rule validation. |
| [AI Resume Screening System](https://github.com/sourodeepkundu2025-hub/AI-Resume-Screening-System) | A screening prototype with a web interface, Python integration and documented output formats. |
| [Ticket Reservation System](https://github.com/sourodeepkundu2025-hub/ticket-reservation-system) | A Java application repository; the original project remains available for inspection. |

These existing application repositories remain separate from the new reference labs. Their source is linked without importing research results, employer implementations or unmeasured performance claims.

## Selected published research

My publication record includes an accepted journal article, eight Crossref DOI-indexed IEEE/Springer/CRC papers, and a sole-authored Research Square preprint:

- **[HQFL-QNet: Hybrid Quantum Federated Learning with QCNN-AAE Representations and Tensor-Based Optimization](https://doi.org/10.3389/frai.2026.1932714)** (*Peer-Reviewed Journal Article*)<br>
  Kalyanaraman P, Sourodeep Kundu (equal first authors), M. A. Abraham, K. Selvaraj, S. Selvaraj, Lokeshkumar R. Frontiers in Artificial Intelligence · Vol. 9, Art. 1932714 · 2026 (equal first author).

- **[QEA-FAD: Quantum Enhanced Autoencoders for Anomaly Detection in Finance and Healthcare](https://doi.org/10.1109/NETCRYPT65877.2025.11102801)**<br>
  IEEE · NETCRYPT 2025. Registry publication year: 2025. First-listed author.

- **[QEFMLA-FIDO: Quantum Evolution Formulation for ML Advancement: Fidelity-Improved Data Optimization in Quantum-Classical Systems](https://doi.org/10.1109/AESPC63931.2024.10871986)**<br>
  IEEE · AESPC 2024. Registry publication year: 2024. First-listed author.

- **[QLSTM4FM: Quantum Assisted Long Short-Term Memory Framework for Financial Market Trend Forecasting](https://doi.org/10.1109/IC-SIT63503.2024.10862667)** · [**Best Paper Award**](https://i24.ic-sit.in/best-paper/)<br>
  IEEE · IC-SIT 2024. Registry publication year: 2024. First-listed author.

- **[Enhanced Quantum Circuit Layout Optimization: A 2D Nearest Neighbour Approach Leveraging K-Means Clustering and A* Swapping](https://doi.org/10.1007/978-981-95-0497-8_39)**<br>
  Springer · COMSYS 2024 proceedings · 2026. Registry publication year: 2026. Co-author.

- **[Q-PACT: Quantum-Parallel Agentic Coordination Toolkit](https://doi.org/10.21203/rs.3.rs-8492548/v1)** (*Preprint*)<br>
  Sourodeep Kundu (sole author). Research Square Preprint · Jan 2026.

[Complete eight-work DOI bibliography and co-author lists](PUBLICATIONS.md) · [Google Scholar](https://scholar.google.com/citations?user=n7Fe3fsAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0001-1249-7136)

Bibliographic titles and author identities for the eight DOI papers were checked against Crossref. Proceedings/event years and publication years are kept distinct; accepted journal articles and preprints are tracked separately.

## Published patent applications & industrial design

Verified against VIT IPR Cell records and Official Government of India CGPDTM Weekly Patent & Design Journals (published applications are NOT granted patents):

| Application / Design No. | Title & focus | Official status & Gazette journal |
| --- | --- | --- |
| `202641123667` | **RetinaQ-SAGE** — Selective Measured-Reset Quantum Reservoir Processing in Longitudinal Retinal Response Forecasting | Published Indian Patent Application · 2026-10-23 (CGPDTM 43/2026) |
| `202641115417` | **QRS-Capsule** — Method for Securing a Medical Image Using Quantum Syndrome-Control and Reversible Watermarking | Published Indian Patent Application · 2026-10-02 (CGPDTM 40/2026) |
| `202641104991` | **NeuroQ-Wound** — Quantum-Orchestrated Diabetic Foot Ulcer Assessment, Risk Calibration & Reliability-Based Routing | Published Indian Patent Application · 2026-09-11 (CGPDTM 37/2026) |
| `202641102793` | **Edge-RUL** — Budget-Calibrated Pre-Circuit Quantum Assistance for Edge Remaining-Useful-Life Estimation | Published Indian Patent Application · 2026-09-04 (CGPDTM 36/2026) |
| `202641096866` | **HQFL-QNet** — Secure Quantum-Assisted Federated Learning Using QCNN-AAE Latent Compression & Tensor-PUBO Optimization | Published Indian Patent Application · 2026-08-14 (CGPDTM 33/2026) |
| `202641089939` | **QL-GASNet** — Hybrid Quantum-Classical Leukemia Screening System with GAN, QSVM, QLSTM, Digital Twin & Explainable Diagnostics | Published Indian Patent Application · 2026-07-31 (CGPDTM 31/2026) |
| `202641068186` | **DEQUINT** — Quantum Interconnect System for Multi-Core Quantum Processors | Published Indian Patent Application · 2026-06-05 (CGPDTM 23/2026) |
| `202641067679` | **QC-GENScan** — Hybrid Quantum-Classical System for Automated Brain Tumor Screening | Published Indian Patent Application · 2026-06-05 (CGPDTM 23/2026) |
| `435501-001` | **AI-SCOPE** — AI-Based Device for Detection of Sports Pressure Injuries (AI-SCOPE, KIIT-TBI) | Registered Indian Industrial Design · 2024-12-20 (Design Journal 51/2024) |

## Research in progress

Alongside the published work, these research threads are at manuscript or simulation stage—not additional published papers or public clinical systems.

| Thread | Question / method focus | Current evidence class |
| --- | --- | --- |
| **DEQUINT** | Decentralized multicore quantum interconnect co-design (SeQUeNCe + Stim/PyMatching + bounded IBM Heron r2 verification; public repos dequint-modular-interconnect & dequint-research). | Submitted to Springer Nature / npj Quantum Information (Dec 2026) |
| **QC-GENScan v2** | Leak-proof uncertainty-gated neuro-oncology screening across public glioma/MRI cohorts (ICSDP 2025 Track-5 Best Paper recognition). | Under editorial assignment, Frontiers in Digital Health (Dec 2026) |
| **QML-AURA** | Fairness-constrained quantum, cloud & edge resource allocation via QUBO/QAOA and classical fallbacks. | Under review, Expert Systems with Applications |
| **Trusted AI Code & Fairness** | Short-budget Learn-Then-Test code verification (12,130 samples) & proxy-robust Simplex-LP fairness auditing (29,306 records). | Under review, Amazon Trusted AI Symposium 2027 (two posters) |
| **CalFrame & CalLeap** | Calibration-aware Pauli-frame & OpenQASM 3 dynamic compilation benchmarked across three IBM Heron r2 chips (calframe-results-artifact). | Submission-ready Q1 manuscripts |
| **QVoC** | Selective hybrid leukemia inference with patient-disjoint cross-fitting and isolated IBM Quantum noise studies. | Active journal manuscript |

The public labs above are independent reference work, not the original implementations of these manuscripts. Manuscript and simulation status is retained so existing research is not mistaken for additional published results.

## Selected experience

| Period | Context | Work focus |
| --- | --- | --- |
| May 2026–May 2027 | **Philips R&D / AM&D, Bengaluru** — SDE Apprentice — AI, Healthcare & Android | Android/Bluetooth/JNI/AIDL cardiac telemetry, IEC 62304 traceability, and grounded RAG/MCP/document engineering; public summaries describe transferable engineering, not employer source. |
| Sep 2025–May 2026 | **C-DAC Chennai** — Quantum Cloud & Edge Computing Intern | Quantum/cloud/edge scheduling (CUDA-Q, QUBO/QAOA, fairness constraints) and sole-authored Q-PACT Research Square preprint in simulation. |
| Nov–Dec 2025 | **I4C, Ministry of Home Affairs** — Cyber Threat Intelligence Analyst Intern | Prototyped LangChain cyber-investigation workflows alongside network security, OSINT, deepfake detection, and digital forensics. |
| Jul–Aug 2025 | **QWorld (International)** — QIntern 2025 Research Fellow (Project 14) | Researched parameterized quantum neural network resource allocation and empirical scaling. |
| Feb–Jul 2025 | **Recruit CRM, USA (Remote)** — Customer Success & Automation Associate | Workato, Zapier, and Jira-Intercom API automation workflows and onboarding chatbots across HNA, LATAM, and Europe. |
| May–Jul 2024 | **IIT Guwahati · MARS Lab** — Summer Research Intern | Extended SeQUeNCe for 4x4 wireless quantum interconnects, entanglement routing, and teleportation simulation. |
| May–Jun 2023 | **IIEST Shibpur · School of VLSI** — Summer Research Intern | C++/Python 2D quantum circuit placement and look-ahead SWAP routing, launching five published papers. |

<details>
<summary>Additional research contexts and education</summary>

| Period | Context | Work focus |
| --- | --- | --- |
| Nov 2024–Feb 2025 | **IIT Bombay · LOQM** — Research Intern | Modeled multimode waveguides in KLayout/gdsfactory and proposed Optics-Informed Neural Networks. |
| Sep 2024–Jan 2025 | **AI-SCOPE, KIIT-TBI** — Co-Founder & CTO | Built sports-biomechanics analytics venture and designed pressure-injury detection device registered as Indian Design 435501-001. |
| Aug–Oct 2024 | **Creed&Bear, UAE (Remote)** — Quantum Computing Intern | Quantum portfolio forecasting and D-Wave Ocean annealing feature-selection pipelines. |
| Jun–Jul 2024 | **NIT Silchar · S.N. Bose programme** — Summer Research Intern | MPS, PEPS, and MERA tensor-network modeling and QML study in Qiskit/PennyLane (not an appointment at S.N. Bose National Centre). |
| 2024 | **IISER Bhopal** — QML Research Intern | Generative quantum models and quantum error mitigation in Qiskit; year-only date retained from the career record. |
| Dec 2023–Jan 2024 | **IIT Patna** — ANRF (SERB) Project Associate | SERB-supported quantum-neuromorphic architectures and QKD protocol research. |

- M.Tech. Computer Science Engineering (Core), VIT Vellore · 2025–2027 (ongoing, exp. Jun 2027) · CGPA 9.28/10 (Dept. Rank 3, Chancellor's Merit List)
- B.Tech. Computer Science Engineering, KIIT DU · 2021–2025 · CGPA 8.08/10

This is selected career context, not a claim that the public labs are institutional projects or endorsements. Offers and selections that did not become attended roles are not represented as completed experience.

</details>

[Extended research and career overview](CAREER_RECORD.md)

## Honors & competitive programmes

- **Google Antigravity Scientific Research Access Program (Nov 2026):** Selected for competitive scientific research access supporting frontier AI and quantum computing studies.
- **[IEEE IC-SIT 2024 Best Paper Award](https://i24.ic-sit.in/best-paper/):** Awarded for QLSTM4FM financial trend forecasting (IEEE Xplore DOI 10.1109/IC-SIT63503.2024.10862667).
- **ICSDP 2025 Track-5 Best Paper Recognition:** Recognized for QC-GENScan neuro-oncology screening study.
- **Samsung Scholar (Grade II):** IISc, Synopsys & Samsung ISWDP Cohort 7 — completed Levels 1–2 with 92% distinction.
- **VIT Vellore Dept. Rank 3 & Chancellor's Merit List:** M.Tech. CSE Core CGPA 9.28/10 (ongoing, expected Jun 2027).

## Capabilities with an evidence trail

| Area | Mechanisms I work with | Inspectable route / scope |
| --- | --- | --- |
| **ML and model evaluation** | Representation learning, recurrent models, anomaly detection; split design, controls, ablations and uncertainty. | [Published ML research and the manuscript summaries](PUBLICATIONS.md). Published work + manuscripts; no new model benchmark claimed. |
| **Agent runtimes and recovery** | Strict actions, idempotency, typed state transitions, fault injection and budgeted recovery. | [Agent Reliability Lab: source, tests, configs and raw traces](https://github.com/sourodeepkundu2025-hub/agent-reliability-lab). Implemented synthetic reference; not an LLM result. |
| **Retrieval and evidence** | Lexical ranking, whole-passage budgets, quotation provenance and abstention. | [Evidence Gate Lab: browser demo, CLI and shared core](https://github.com/sourodeepkundu2025-hub/evidence-gate-lab). Implemented deterministic reference; not semantic RAG or an LLM. |
| **Dependable software** | Android/service lifecycle, Bluetooth integration, API workflows and observable recovery. | [Professional context and owned public application repositories](CAREER_RECORD.md). Career summary; employer implementations remain private. |
| **Architecture and constrained computation** | Connectivity, mapping, resource accounting and explicit logical/physical state. | [Circuit Route Lab and published circuit-transformation work](https://github.com/sourodeepkundu2025-hub/circuit-route-lab). Educational baseline + publications; no optimality/hardware claim. |

<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,python,pytorch,tensorflow,cpp,java,android,docker,git,linux&amp;theme=dark&amp;perline=10"><img src="https://skillicons.dev/icons?i=rust,python,pytorch,tensorflow,cpp,java,android,docker,git,linux&amp;theme=light&amp;perline=10" alt="Rust, Python, PyTorch, TensorFlow, C++, Java, Android, Docker, Git and Linux" height="48"></picture>

**Languages / systems:** Rust, Python, C++, Java, TypeScript, SQL, Android, APIs and Git-based CI/CD.<br>
**Models / research:** PyTorch, TensorFlow, scikit-learn, OpenCV, Qiskit, PennyLane and SeQUeNCe. Framework familiarity is not a substitute for a measured result.

## Compare notes or build together

I'm interested in research conversations and collaborations around **reliable AI systems, evaluation and efficient learning/inference**. A careful failure analysis, a stronger baseline or a well-designed experiment is a good place to start.

[Portfolio Hub](https://sourodeepkundu2025-hub.github.io/) · [Formal Portfolio](https://sourodeepkundu2025-hub.github.io/formal-portfolio/) · [Visual Portfolio](https://sourodeepkundu2025-hub.github.io/portfolio/) · [Email](mailto:sourodeepkundu9@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sourodeep-kundu-460b69270/) · [Scholar](https://scholar.google.com/citations?user=n7Fe3fsAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0001-1249-7136)

<sub>Source-linked work, not a badge wall. [Visual provenance](VISUAL_SOURCES.md) · [Maintain from any machine](OPERATIONS.md) · Updated 2026-12-13.</sub>
