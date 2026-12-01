# Hi, I'm Sachin Yadav 👋

**Data Scientist · Applied ML · ML Engineering · LLM Applications**

I build machine-learning systems that hold up outside a notebook: leakage-aware evaluation,
honest metrics on imbalanced data, durable scoring APIs and drift monitoring. I'm especially
interested in risk and fraud problems in financial services.
M.Tech + B.Tech (dual degree) in AI/ML applications from **IIT Kharagpur**.

[![Portfolio](https://img.shields.io/badge/Portfolio-2563EB?style=flat-square)](https://sachinyadav.me/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/sachinjyadav) [![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/u/sachin2967/)

## Featured work

### Risk, fraud & monitoring

| Project | Highlights |
| --- | --- |
| [**Fraud Risk Scoring Pipeline**](https://github.com/sachin2967/fraud-risk-scoring-pipeline) | Real ULB card-fraud data (0.12% prevalence), chronological split, and validation-only threshold selection. Test average precision was 0.743 for tuned LightGBM and 0.708 for the logistic regression baseline. FastAPI service with an idempotent, restart-safe decision ledger and delayed labels. |
| [**Model Monitoring & Drift Platform**](https://github.com/sachin2967/model-monitoring-drift-platform) | PSI, KS, Wasserstein, chi-square and missingness checks; controlled drift experiments; consumes the fraud service's prediction exports. |
| [**Seller Quality Intelligence**](https://github.com/sachin2967/seller-quality-intelligence) | Point-in-time marketplace risk features on Olist, temporal holdout and rolling validation, Cox survival analysis. |

### LLMs, agents & recommendation

| Project | Highlights |
| --- | --- |
| [**Google ADK Multi-Agent Analyst**](https://github.com/sachin2967/google-adk-multi-agent-analyst) | Planner / executor / verifier agents over read-only, parameterized MCP analytics tools; frozen question set for evaluation. |
| [**LeetCode Knowledge System**](https://github.com/sachin2967/leetcode-knowledge-system) | Concept prerequisite graph, learner profiles, explainable practice ranking evaluated with NDCG, and guarded Socratic hints. |
| [Verdict AI](https://github.com/sachin2967/verdict-ai) | Retrieval-augmented Q&A over Indian statute texts with page-level citations (educational, not legal advice). |
| [PersonaMatch](https://github.com/sachin2967/PersonaMatch) | Hybrid semantic + lifestyle recommender with feedback re-ranking ([hosted demo](https://personamatch.streamlit.app/)). |

### Research

- [**DP-Based UAV Charge Scheduling**](https://github.com/sachin2967/DP-UAV-Charge-Scheduling): C++ reference implementation for the co-authored manuscript *"DP-based Charge Scheduling and Detouring for Minimum Energy RT Fixed-route UAV Missions"*, with scripts that reproduce its experiments.

### Smaller ML studies

- [Image Clustering](https://github.com/sachin2967/Image-Clustering): K-Means / GMM on CIFAR-10 with ResNet-50 vs CLIP features.
- [Deep-ML Solutions](https://github.com/sachin2967/deep-ml): my solutions to ML, math and SQL problems on [deep-ml.com](https://www.deep-ml.com), synced automatically as I solve them.
- [Mumbai Rainfall Prediction](https://github.com/sachin2967/Mumbai-Rainfall-Prediction-MLvsDL): classical ML vs an MLP for next-day rain, with imbalance-aware metrics.
- [Student Performance Prediction](https://github.com/sachin2967/student-performance-prediction) · [Least-Squares MNIST](https://github.com/sachin2967/least-squares-mnist)

<details>
<summary>Earlier web projects (2023)</summary>

[CryptoTrackr](https://github.com/sachin2967/CryptoTrackr-App) (React) ·
[Browser Whiteboard](https://github.com/sachin2967/whiteboard) ([demo](https://whiteboard-mocha-alpha.vercel.app/)) ·
[Flask Portfolio Starter](https://github.com/sachin2967/flask-template) ·
[QuickSummary](https://github.com/sachin2967/QuickSummary-App) ·
[TechNews](https://github.com/sachin2967/TECHNEWS-App)

</details>

## Toolkit

**Languages:** Python, SQL, C++ · **ML:** scikit-learn, LightGBM, PyTorch, lifelines, Sentence-Transformers ·
**Serving & data:** FastAPI, SQLite, pandas, Docker, GitHub Actions · **LLMs:** Google ADK, MCP, LangChain, RAG ·
**Apps:** Streamlit, Flask

## How I work

Freeze the evaluation before tuning, compare against simple baselines, report metrics that
fit the base rate, test the failure paths, and write down what a result does **not** show.
Every featured README states its data, evaluation scope and limitations.
