# Awesome Financial Benchmarks

> Benchmarks for financial LLMs and agents: from fixed-input reasoning to interactive research, workflows, and decision-making.

📄 Paper (Coming soon), Website (Coming soon)

We will launch the website and open-source its code once the review is complete.

This repository is a task-oriented companion to **Toward Reliable Intelligence in High-Stakes Domains: A Survey of Financial Benchmarks**.

## Benchmark Map

- **[Static Financial Benchmarks](#static-financial-benchmarks)**: fixed-input knowledge, understanding, calculation, judgment, generation, and prediction.
- **[Agent Financial Benchmarks](#agent-financial-benchmarks)**: interactive research, business workflows, and sequential financial decisions.
- **[Suites and Multi-Task Benchmarks](#suites-and-multi-task-benchmarks)**: cross-task suites, shared tasks, and financial evaluation collections.

## Comparison Framework

The survey compares benchmarks along three groups of dimensions:

- **Data curation:** scale and coverage, construction and validation, and realism.
- **Evaluation properties:** scoring reliability, difficulty and saturation.
- **Provenance and adoption:** institutional expertise, documented research or model-report use, and citation impact.

These three dimension groups support benchmark selection. 


<!-- BEGIN GENERATED CATALOG -->
## Static Financial Benchmarks

<a id="knowledge-and-rule-qa"></a>

<details>
<summary><strong>Knowledge and Rule QA</strong> (7 resources)</summary>

- **AEPC-QA** (2026). [Benchmarking Large Language Models for Quebec Insurance: From Closed-Book to Retrieval-Augmented Generation](https://arxiv.org/abs/2603.07825).
- **FinForge** (2026). [Semi-Synthetic Financial Benchmark Generation](https://arxiv.org/abs/2601.06747).
- **INS-ActBench** (2026). [A Comprehensive Benchmark for Assessing Professional Actuarial Capability of Large Language Models](https://arxiv.org/abs/2607.24273).
- **CFinBench** (2025). [A Comprehensive Chinese Financial Benchmark for Large Language Models](https://aclanthology.org/2025.naacl-long.40/).
- **FinLake-Bench** (2025). [Profit Mirage: Revisiting Information Leakage in LLM-based Financial Agents](https://arxiv.org/abs/2510.07920).
- **FinEval** (2024). [A Chinese Financial Domain Knowledge Evaluation Benchmark for Large Language Models](https://arxiv.org/abs/2308.09975v2). [Code](https://github.com/SUFE-AIFLM-Lab/FinEval) [Data](https://huggingface.co/datasets/SUFE-AIFLM-Lab/FinEval) [Checked notes](docs/catalog.md#fineval-2023-knowledge).
- **KRX-Bench-POC** (2024). [KRX Bench: Automating Financial Benchmark Creation via Large Language Models](https://aclanthology.org/2024.finnlp-1.2/).

</details>

<a id="information-extraction-and-understanding"></a>

<details>
<summary><strong>Information Extraction and Understanding</strong> (15 resources)</summary>

- **Earnings25** (2026). [A Comprehensive 500-Hour Speech Benchmark for Finance](https://arxiv.org/abs/2607.23813).
- **FinRank** (2026). [An Evidence-Grounded Benchmark for Financial Question Answering and Retrieval over SEC Filings](https://arxiv.org/abs/2608.07400).
- **JFinTEB** (2026). [Japanese Financial Text Embedding Benchmark](https://arxiv.org/abs/2604.15882).
- **FinAgentBench** (2025). [A Benchmark Dataset for Agentic Retrieval in Financial Question Answering](https://arxiv.org/abs/2508.14052).
- **FinCriticalED** (2025). [A Visual Benchmark for Financial Fact-Level OCR](https://arxiv.org/abs/2511.14998).
- **FinMTEB** (2025). [Finance Massive Text Embedding Benchmark](https://arxiv.org/abs/2502.10990).
- **SPGISpeech 2.0** (2025). [Transcribed multi-speaker financial audio for speaker-tagged transcription](https://arxiv.org/abs/2508.05554).
- **SustainableQA** (2025). [A Comprehensive Question Answering Dataset for Corporate Sustainability and EU Taxonomy Reporting](https://arxiv.org/abs/2508.03000).
- **ClimRetrieve** (2024). [A Benchmarking Dataset for Information Retrieval from Corporate Climate Disclosures](https://aclanthology.org/2024.emnlp-main.969/).
- **SubjECTive-QA** (2024). [Measuring Subjectivity in Earnings Call Transcripts' QA Through Six-Dimensional Feature Analysis](https://arxiv.org/abs/2410.20651).
- **FinanceBench** (2023). [A New Benchmark for Financial Question Answering](https://arxiv.org/abs/2311.11944). [Data](https://github.com/patronus-ai/financebench/tree/main/data) [Site](https://github.com/patronus-ai/financebench) [Checked notes](docs/catalog.md#financebench-public-150).
- **FLUE** (2022). [When FLUE Meets FLANG: Benchmarks and Large Pretrained Language Model for Financial Domain](https://aclanthology.org/2022.emnlp-main.148/).
- [**FinRED: A Dataset for Relation Extraction in Financial Domain**](https://arxiv.org/abs/2306.03736) (2022).
- **BANKING77** (2020). [Efficient Intent Detection with Dual Sentence Encoders](https://arxiv.org/abs/2003.04807).
- **Financial PhraseBank** (2014). [Good debt or bad debt: Detecting semantic orientations in economic texts](https://research.aalto.fi/en/publications/good-debt-or-bad-debt-detecting-semantic-orientations-in-economic/).

</details>

<a id="financial-calculation-and-quantitative-analysis"></a>

<details>
<summary><strong>Financial Calculation and Quantitative Analysis</strong> (13 resources)</summary>

- **AlphaForgeBench** (2026). [Benchmarking End-to-End Trading Strategy Design with Large Language Models](https://arxiv.org/abs/2602.18481).
- **BankMathBench** (2026). [A Benchmark for Numerical Reasoning in Banking Scenarios](https://arxiv.org/abs/2602.17072).
- **CreditCardQA** (2026). [Credit Cards, Confusion, Computation, and Consequences: What Can We Uncover About Language Model Reasoning?](https://arxiv.org/abs/2607.26952).
- **FinChain** (2026). [A Symbolic Benchmark for Verifiable Chain-of-Thought Financial Reasoning](https://aclanthology.org/2026.acl-long.662/).
- **FinMathBench** (2026). [A Formula-Driven Benchmark for Evaluating LLMs' Math Reasoning Capabilities in Finance](https://ojs.aaai.org/index.php/AAAI/article/view/40358).
- **FinPlanBench** (2026). [Can a Language Model Execute Financial Math?](https://worthune.com/benchmark).
- **RusFinChain** (2026). [A Russian Benchmark for Verifiable Chain-of-Thought Reasoning in Finance with Fuzzy-Aligned Evaluation](https://arxiv.org/abs/2607.01388).
- **V-FiLLM** (2026). [Verified Financial LLM Reasoning Benchmark](https://arxiv.org/abs/2608.11047).
- **FinanceReasoning** (2025). [Benchmarking Financial Numerical Reasoning More Credible, Comprehensive and Challenging](https://arxiv.org/abs/2506.05828).
- **DocFinQA** (2024). [A Long-Context Financial Reasoning Dataset](https://aclanthology.org/2024.acl-short.42/).
- **DocMath-Eval** (2023). [Evaluating Math Reasoning Capabilities of LLMs in Understanding Long and Specialized Documents](https://arxiv.org/abs/2311.09805).
- **FinanceMath** (2023). [Knowledge-Intensive Math Reasoning in Finance Domains](https://arxiv.org/abs/2311.09797).
- **FinQA** (2021). [A Dataset of Numerical Reasoning over Financial Data](https://aclanthology.org/2021.emnlp-main.300/). [Code](https://github.com/czyssrs/FinQA) [Data](https://github.com/czyssrs/FinQA/tree/main/dataset) [Checked notes](docs/catalog.md#finqa-public).

</details>

<a id="rule-application-and-logical-judgment"></a>

<details>
<summary><strong>Rule Application and Logical Judgment</strong> (11 resources)</summary>

- **AuditFraudBench** (2026). [Benchmarking Audit Judgment in Detecting Fraudulent Misstatements](https://arxiv.org/abs/2606.08345).
- **Conv-FinRe** (2026). [A Conversational and Longitudinal Benchmark for Utility-Grounded Financial Recommendation](https://arxiv.org/abs/2602.16990).
- **FinGuard-Bench** (2026). [FinGuard: Detecting Financial Regulatory Non-Compliance in LLM Interactions](https://arxiv.org/abs/2605.29427).
- **FinMCP-Bench** (2026). [Benchmarking LLM Agents for Real-World Financial Tool Use under the Model Context Protocol](https://arxiv.org/abs/2603.24943v1).
- [**FinRule-Bench: A Benchmark for Joint Reasoning over Financial Tables and Principles**](https://arxiv.org/abs/2603.11339v1) (2026).
- **INSURBIAS** (2026). [Beyond the Binary: Gender Bias in LLM-Evaluated Insurance Claims](https://huggingface.co/datasets/feihuangfh/INSURBIAS).
- **RFC-Bench** (2026). [All That Glisters Is Not Gold: A Benchmark for Reference-Free Counterfactual Financial Misinformation Detection](https://aclanthology.org/2026.acl-long.492/).
- **RealFin** (2026). [How Well Do LLMs Reason About Finance When Users Leave Things Unsaid?](https://aclanthology.org/2026.findings-acl.1255/).
- **SteuerEx** (2026). [SteuerLLM: local specialized large language model for German tax law analysis](https://www.nature.com/articles/s41598-026-58485-z).
- **FISCAL-data** (2025). [FISCAL: Financial Synthetic Claim-document Augmented Learning for Efficient Fact-Checking](https://arxiv.org/abs/2511.19671).
- **finLLM-Eval** (2025). [finLLM-Eval](https://github.com/Tencent/finLLM-Eval).

</details>

<a id="analytical-synthesis-and-content-generation"></a>

<details>
<summary><strong>Analytical Synthesis and Content Generation</strong> (11 resources)</summary>

- **FinCon Bench** (2026). [Grading Consumer-Facing Financial Assistants against Named Conduct Clauses in Four Jurisdictions](https://www.financialconductbench.com/methodology).
- **FinDocResearch** (2026). [Technical Report for Financial Deep Document (FinDDR) Competition @ ACM ICAIF 2025](https://www.preprints.org/manuscript/202601.0702).
- **FinProBench** (2026). [Evaluating Financial AI Agents with Role-Grounded Rubrics Derived from Professional Deliverables](https://arxiv.org/abs/2608.04077).
- **FinReportBench** (2026). [Measuring and Improving Institution-Grade Financial Report Generation](https://arxiv.org/abs/2608.04374).
- **FinRisk-Bench** (2026). [Learning to Conceal Risk: Controllable Multi-turn Red Teaming for LLMs in the Financial Domain](https://aclanthology.org/2026.acl-long.1903/).
- **FinSafetyBench** (2026). [Evaluating LLM Safety in Real-World Financial Scenarios](https://arxiv.org/abs/2605.00706).
- **DOLFIN** (2025). [Document-Level Financial Test-Set for Machine Translation](https://aclanthology.org/2025.findings-naacl.307/).
- **FIFE** (2025). [Financial Instruction Following Evaluation (FIFE)](https://arxiv.org/abs/2512.08965).
- **FinRpt** (2025). [Dataset, Evaluation System and LLM-based Multi-agent Framework for Equity Research Report Generation](https://arxiv.org/abs/2511.07322).
- **PRBench-Finance** (2025). [PRBench: Large-Scale Expert Rubrics for Evaluating High-Stakes Professional Reasoning](https://arxiv.org/abs/2511.11562v1).
- **ECTSum** (2022). [A New Benchmark Dataset For Bullet Point Summarization of Long Earnings Call Transcripts](https://aclanthology.org/2022.emnlp-main.748/).

</details>

<a id="prediction"></a>

<details>
<summary><strong>Prediction</strong> (10 resources)</summary>

- **ExAnte** (2026). [A Benchmark for Ex-Ante Inference in Large Language Models](https://aclanthology.org/2026.eacl-long.72/).
- **FinBench: Calibration Pilot** (2026). [FinBench: Time-Gated Calibration and Uncertainty Benchmarking for Agentic Financial Forecasting](https://arxiv.org/abs/2607.16229).
- **FinEvolveBench** (2026). [A Benchmark for Self-Evolving Agents on Low-Repetition Tasks with Implicit Rewards](https://arxiv.org/abs/2606.06960).
- **FinFraudBench** (2026). [A Heterogeneous Graph Benchmark for Financial Fraud Detection](https://arxiv.org/abs/2608.15177).
- **FraudBench** (2026). [Protocol-Sensitive Benchmarking of Adversarial Robustness for Financial Risk Assessment](https://arxiv.org/abs/2608.24551).
- **PolyBench** (2026). [Benchmarking LLM Forecasting and Trading Capabilities on Live Prediction Market Data](https://arxiv.org/abs/2604.14199).
- **FinArena** (2025). [A Human-Agent Collaboration Framework for Financial Market Analysis and Forecasting](https://arxiv.org/abs/2503.02692).
- **InsurAgent** (2025). [A Large Language Model-Empowered Agent for Simulating Individual Behavior in Purchasing Flood Insurance](https://arxiv.org/abs/2511.02119).
- **StockNet** (2018). [Stock Movement Prediction from Tweets and Historical Prices](https://aclanthology.org/P18-1183/).
- **FinCrimeBench** (year unknown). [The Independent Benchmark for AI in Fraud and AML](https://fincrimebench.ai/). **Source unresolved.**

</details>

## Agent Financial Benchmarks

<a id="financial-information-gathering-and-research"></a>

<details>
<summary><strong>Financial Information Gathering and Research</strong> (16 resources)</summary>

- **Backtrader-Bench** (2026). [Benchmarking LLM Agents on Algorithmic Trading with Self-Generated MCQs](https://arxiv.org/abs/2608.11232).
- **BigFinanceBench** (2026). [A Workflow-Grounded Benchmark for Financial-Research Agents](https://arxiv.org/abs/2606.03829v1).
- **ESGAgent** (2026). [Advancing ESG Intelligence: An Expert-level Agent and Comprehensive Benchmark for Sustainable Finance](https://arxiv.org/abs/2601.08676).
- **FinDeepForecast** (2026). [A Live Multi-Agent System for Benchmarking Deep Research Agents in Financial Forecasting](https://arxiv.org/abs/2601.05039).
- **FinEvo-Bench** (2026). [A Longitudinal Benchmark for Self-Evolving Agents in Professional Financial Workflows](https://arxiv.org/abs/2608.06144).
- [**FinFIRST: Benchmarking Search Agents for Financial Information Retrieval, Sourcing and Traceability**](https://huggingface.co/datasets/inclusionAI/FinFIRST) (2026).
- [**Finance Agent v2: Leaderboard and Methodology**](https://www.vals.ai/benchmarks/fabv2) (2026).
- **Frontier Financial Judgement** (2026). [Can agents tell what might move a stock?](https://arxiv.org/abs/2607.20645).
- **SnorkelFinance** (2026). [Building FinQA: An Open RL Environment for Financial Reasoning Agents](https://snorkel.ai/blog/building-finqa-an-open-rl-environment-for-financial-reasoning-agents/).
- **DABstep** (2025). [Data Agent Benchmark for Multi-step Reasoning](https://arxiv.org/abs/2506.23719). [Data](https://huggingface.co/datasets/adyen/DABstep) [Site](https://huggingface.co/spaces/adyen/DABstep) [Checked notes](docs/catalog.md#dabstep).
- **FinResearchBench I** (2025). [FinResearchBench: A Logic Tree based Agent-as-a-Judge Evaluation Framework for Financial Research Agents](https://arxiv.org/abs/2507.16248).
- **FinSearchComp** (2025). [Towards a Realistic, Expert-Level Evaluation of Financial Search and Reasoning](https://arxiv.org/abs/2509.13160).
- **Finance Agent Benchmark** (2025). [Benchmarking LLMs on Real-world Financial Research Tasks](https://arxiv.org/abs/2508.00828). [Code](https://zenodo.org/records/15428823) [Data](https://www.vals.ai/benchmarks/finance_agent_v1) [Checked notes](docs/catalog.md#finance-agent-v1).
- **FinSearchBench-24** (2024). [An Agent Framework for Real-Time Financial Information Searching with Large Language Models](https://arxiv.org/abs/2502.15684).
- **REALFIN** (year unknown). [Benchmarking Agent Skills for Multi-Tool Orchestration under Tool Explosion](https://openreview.net/forum?id=r1w50GBcon). **Source unresolved.**
- [**TaxBench**](https://www.rivet.tax/taxbench) (year unknown).

</details>

<a id="financial-business-workflow-execution"></a>

<details>
<summary><strong>Financial Business Workflow Execution</strong> (21 resources)</summary>

- **AUDITFLOW** (2026). [Executable Symbolic Environments for Structured Financial Reporting Verification](https://arxiv.org/abs/2606.03031).
- [**Alipay-PIBench: A Realistic Payment Integration Benchmark for Coding Agents**](https://arxiv.org/abs/2607.14573v4) (2026).
- **BacktestBench** (2026). [Benchmarking Large Language Models for Automated Quantitative Strategy Backtesting](https://arxiv.org/abs/2605.17937).
- **BankerToolBench** (2026). [Evaluating AI Agents in End-to-End Investment Banking Workflows](https://arxiv.org/abs/2604.11304v1).
- **CFAgentBench** (2026). [A Reproducible Environment and Benchmark for Autonomous Construction-Finance Agents](https://arxiv.org/abs/2606.22000).
- **DFAH-Bench** (2026). [Benchmarking Observable Agent Instability in Financial Decision-Making](https://arxiv.org/abs/2607.20491v3).
- **FinAudit-Benchmark** (2026). [FinAudit-Benchmark v0.9.1](https://zenodo.org/records/25722442). [Code](https://github.com/robertmtolan/FinAudit-Benchmark) [Data](https://huggingface.co/datasets/robertmtolan/FinAudit-Benchmark)
- **FinToolBench** (2026). [Evaluating LLM Agents for Real-World Financial Tool Use](https://arxiv.org/abs/2603.08262v2).
- **FinTrace** (2026). [Holistic Trajectory-Level Evaluation of LLM Tool Calling for Long-Horizon Financial Tasks](https://arxiv.org/abs/2604.10015v3).
- **FinVault** (2026). [Benchmarking Financial Agent Safety in Execution-Grounded Environments](https://arxiv.org/abs/2601.07853).
- **FinancialAuditBench** (2026). [Benchmark Construction under Differential Privacy Using Real-World Priors](https://arxiv.org/abs/2609.32835v1).
- **GAUGE** (2026). [One Analyst Is Not Ground Truth: Grading Agent-Built Financial Models Against Observed Professional Practice](https://arxiv.org/abs/2607.24889).
- **SpreadsheetBench 2(Financial Modeling)** (2026). [SpreadsheetBench 2: Evaluating Agents on End-to-End Business Spreadsheet Workflows](https://arxiv.org/abs/2606.29955).
- **Stripe Integration Benchmark** (2026). [Can AI Agents Build Real Stripe Integrations? We Built a Benchmark to Find Out](https://stripe.com/blog/can-ai-agents-build-real-stripe-integrations).
- **tau-Banking / tau-Knowledge** (2026). [$\tau$-Knowledge: Evaluating Conversational Agents over Unstructured Knowledge](https://arxiv.org/abs/2603.04370v1).
- [**Benchmarking LLM Agents for Wealth-Management Workflows**](https://arxiv.org/abs/2512.02230) (2025).
- **CrAIBench** (2025). [Real AI Agents with Fake Memories: Fatal Context Manipulation Attacks on Web3 Agents](https://arxiv.org/abs/2503.16248).
- **DSBench** (2025). [How Far Are Data Science Agents from Becoming Data Science Experts?](https://arxiv.org/abs/2409.07703).
- [**Finch: Benchmarking Finance &amp; Accounting across Spreadsheet-Centric Enterprise Workflows**](https://arxiv.org/abs/2512.13168v1) (2025).
- **AccountingBench** (year unknown). [Can LLMs Do Accounting?](https://accounting.penrose.com/).
- **SpreadsheetBench** (year unknown). [SpreadsheetBench](https://spreadsheetbench.github.io/).

</details>

<a id="sequential-financial-decision-making-and-control"></a>

<details>
<summary><strong>Sequential Financial Decision-Making and Control</strong> (13 resources)</summary>

- **RISCTrade** (2027). [A Dynamic Multi-Market Benchmark for Risk-Mandate Compliance of Large Language Models in Closed-Loop Trading](https://risctrade.github.io/).
- **BizFinBench.v2** (2026). [Towards Reliable LLMs in Finance via Real-User Data and Offline/Online Bilingual Evaluation](https://arxiv.org/abs/2601.06401v2).
- **CN-Buzz2Portfolio** (2026). [A Chinese-Market Dataset and Benchmark for LLM-Based Macro and Sector Asset Allocation from Daily Trending Financial News](https://arxiv.org/abs/2603.22305).
- **FinSABER** (2026). [Can LLM-based Financial Investing Strategies Outperform the Market in Long Run?](https://arxiv.org/abs/2505.07078v6).
- **KTD-Fin** (2026). [From Knowing to Doing: A Memory-Controlled Benchmark for LLM Trading Agents on Stock Markets](https://arxiv.org/abs/2605.28359).
- **MultiFinBen** (2026). [Benchmarking Large Language Models for Multilingual and Multimodal Financial Application](https://arxiv.org/abs/2506.14028).
- [**StockBench: Can LLM Agents Trade Stocks Profitably In Real-world Markets?**](https://arxiv.org/abs/2510.02209v2) (2026).
- **AI-Trader** (2025). [Benchmarking Autonomous Agents in Real-Time Financial Markets](https://arxiv.org/abs/2512.10971).
- **Agent Market Arena** (2025). [When Agents Trade: Live Multi-Market Trading Benchmark for LLM Agents](https://arxiv.org/abs/2510.11695).
- **Agent Trading Arena** (2025). [A Study on Numerical Understanding in LLM-Based Agents](https://aclanthology.org/2025.findings-emnlp.294/).
- **DeepFund** (2025). [Time Travel is Cheating: Going Live with DeepFund for Real-Time Fund Investment Benchmarking](https://arxiv.org/abs/2505.11065).
- [**INVESTORBENCH: A Benchmark for Financial Decision-Making Tasks with LLM-based Agent**](https://aclanthology.org/2025.acl-long.126/) (2025). [Code](https://github.com/felis33/INVESTOR-BENCH) [Data](https://github.com/felis33/INVESTOR-BENCH/tree/main/data) [Checked notes](docs/catalog.md#investorbench-equity-crypto).
- **Alpha Arena** (year unknown). [Alpha Arena](https://www.nof1.ai/).

</details>

## Suites and Multi-Task Benchmarks

<a id="cross-task-suites-and-shared-tasks"></a>

<details>
<summary><strong>Cross-Task Suites and Shared Tasks</strong> (29 resources)</summary>

- [**APEX-Agents**](https://arxiv.org/abs/2601.14242) (2026).
- **BenchCompass** (2026). [From Scores to Signals for Training and Harness Decisions in Payment-Domain LLMs](https://arxiv.org/abs/2609.18270).
- **FinMMEval 2026** (2026). [FinMMEval](https://clef2026.clef-initiative.eu/labs/finmmeval/).
- [**FinSkillBench: Evaluating AI Agents and Domain Skills for Investment Management**](https://arxiv.org/abs/2608.18099) (2026).
- [**Herculean: An Agentic Benchmark for Financial Intelligence**](https://arxiv.org/abs/2605.14355) (2026).
- [**IB-bench: A Benchmark for Investment Banking LLM Agents**](https://github.com/daaa1m/ib-bench) (2026).
- **IndiaFinBench** (2026). [An Evaluation Benchmark for Large Language Model Performance on Indian Financial Regulatory Text](https://arxiv.org/abs/2604.19298).
- **MortarBench** (2026). [Evaluating Mortgage Loan Origination Agents](https://arxiv.org/abs/2606.19416).
- [**OpenFinGym: A Verifiable Multi-Task Gym Environment for Evaluating Quant Agents**](https://arxiv.org/abs/2606.26350) (2026).
- **Portfolio Optimization Benchmark Framework** (2026). [Constructing a Portfolio Optimization Benchmark Framework for Evaluating Large Language Models](https://arxiv.org/abs/2603.09301).
- **ReguBench** (2026). [ReguSim: Evaluating LLM Agent Rule Grounding in Financial Compliance](https://arxiv.org/abs/2608.19974).
- [**Towards Professional-Grade Financial Agents: Benchmarking, Tooling, and Structured Reasoning**](https://proceedings.mlr.press/v306/huang26ap.html) (2026).
- [**TraderBench: A Dynamic Multi-Dimensional Benchmark for Evaluating AI Finance Agents**](https://github.com/yxc20089/TraderBench) (2026).
- **Compliance-to-Code** (2025). [Enhancing Financial Compliance Checking via Code Generation](https://arxiv.org/abs/2505.19804).
- **FinMME** (2025). [Benchmark Dataset for Financial Multi-Modal Reasoning Evaluation](https://arxiv.org/abs/2505.24714).
- **SECQUE** (2025). [A Benchmark for Evaluating Real-World Financial Analysis Capabilities](https://arxiv.org/abs/2504.04596).
- **XFinBench** (2025). [Benchmarking LLMs in Complex Financial Problem Solving and Reasoning](https://arxiv.org/abs/2508.15861).
- **CFLUE** (2024). [Benchmarking Large Language Models on CFLUE -- A Chinese Financial Language Understanding Evaluation Dataset](https://arxiv.org/abs/2405.10542).
- **FinBen** (2024). [A Holistic Financial Benchmark for Large Language Models](https://papers.nips.cc/paper_files/paper/2024/hash/adb1d9fa8be4576d28703b396b82ba1b-Abstract-Datasets_and_Benchmarks_Track.html). [Code](https://github.com/The-FinAI/PIXIU) [Data](https://huggingface.co/collections/TheFinAI/finben-and-pixiu-english-financial-evaluation-658f515911f68f12ea193194) [Site](https://github.com/The-FinAI/FinBen) [Checked notes](docs/catalog.md#finben-2024).
- [**FinNLP-AgentScen-2024 Shared Task: Financial Challenges in Large Language Models - FinLLMs**](https://aclanthology.org/2024.finnlp-2.11/) (2024).
- [**OpenFinData**](https://github.com/open-compass/OpenFinData) (2024).
- **BizBench** (2023). [A Quantitative Reasoning Benchmark for Business and Finance](https://arxiv.org/abs/2311.06602).
- **ConvFinQA** (2022). [Exploring the Chain of Numerical Reasoning in Conversational Finance Question Answering](https://aclanthology.org/2022.emnlp-main.421/). [Code](https://github.com/czyssrs/ConvFinQA) [Data](https://github.com/czyssrs/ConvFinQA/blob/main/data.zip) [Checked notes](docs/catalog.md#convfinqa).
- **MultiHiertt** (2022). [Numerical Reasoning over Multi Hierarchical Tabular and Textual Data](https://aclanthology.org/2022.acl-long.454).
- **TAT-DQA** (2022). [Towards Complex Document Understanding By Discrete Reasoning](https://arxiv.org/abs/2207.11871).
- **TAT-HQA** (2022). [Learning to Imagine: Integrating Counterfactual Thinking in Neural Discrete Reasoning](https://aclanthology.org/2022.acl-long.5/).
- **TAT-QA** (2021). [A Question Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance](https://aclanthology.org/2021.acl-long.254/). [Code](https://github.com/NExTplusplus/TAT-QA) [Data](https://github.com/NExTplusplus/TAT-QA/tree/master/dataset_raw) [Site](https://nextplusplus.github.io/TAT-QA/) [Checked notes](docs/catalog.md#tat-qa).
- [**WWW'18 Open Challenge: Financial Opinion Mining and Question Answering**](https://doi.org/10.1145/3184558.3192301) (2018).
- **TELLER** (year unknown). [Bench: Tool-Enhanced LLM Agent Evaluation for Real-World Banking](https://openreview.net/forum?id=poy05Mbbx2). **Source unresolved.**

</details>


