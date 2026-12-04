# Hi, I'm Sachin Yadav

**Data Scientist · Applied ML · ML Engineering · LLM Applications**

I'm a data scientist at Bandhan Bank in Kolkata, where I work on credit-risk analytics (scorecards, vintage and roll-rate analysis) and built an internal RAG knowledge assistant on AWS. My portfolio projects focus on fraud scoring, model monitoring, and testing models on data from later time periods. I completed my B.Tech and M.Tech at **IIT Kharagpur**, where my thesis focused on UAV mission planning.

[![Portfolio](https://img.shields.io/badge/Portfolio-2563EB?style=flat-square)](https://sachinyadav.me/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/sachin2967/) [![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/u/sachin2967/)

## Featured work

### Risk, fraud & monitoring

| Project | Highlights |
| --- | --- |
| [**Fraud Risk Scoring Pipeline**](https://github.com/sachin2967/fraud-risk-scoring-pipeline) | Historical ULB/Worldline card-fraud data with a chronological split and validation-selected thresholds. On a previously inspected test window with 0.12% fraud prevalence, average precision was 0.743 for tuned LightGBM and 0.708 for logistic regression. FastAPI service with an idempotent, restart-safe decision ledger and delayed labels. |
| [**Model Monitoring & Drift Platform**](https://github.com/sachin2967/model-monitoring-drift-platform) | Tests drift and missingness checks on simulated shifts. The platform also reads prediction exports from the fraud scoring service. |
| [**Seller Quality Intelligence**](https://github.com/sachin2967/seller-quality-intelligence) | Point-in-time marketplace risk features on Olist. 0.812 average precision against a 0.604 base rate on a later holdout, rolling validation and Cox survival analysis. **[Live demo](https://seller-quality-demo.onrender.com)** |

### LLMs, agents & recommendation

| Project | Highlights |
| --- | --- |
| [**Google ADK Multi-Agent Analyst**](https://github.com/sachin2967/google-adk-multi-agent-analyst) | Compared one agent with a three-agent workflow on 33 authored questions using a synthetic commerce database. Across two complete repeats, the single agent passed 57 of 66 trials. The three-agent workflow passed 50 of 65 scored trials with one provider error and used 1.89× the tokens per scored trial. |
| [**LeetCode Knowledge System**](https://github.com/sachin2967/leetcode-knowledge-system) | Concept prerequisite graph, learner profiles, practice ranking checked on a small benchmark with supplied target concepts, and guarded Socratic hints. |
| [Verdict AI](https://github.com/sachin2967/verdict-ai) | Educational retrieval-augmented Q&A over Indian legal texts using Flask, LangChain, FAISS, and Gemini. |

### Research

- **Peer-reviewed, ECRTS 2025:** [*A Multi-UAV Router and Scheduler for Executing Spatially Scattered Real-Time Tasks*](https://doi.org/10.4230/LIPIcs.ECRTS.2025.4). S. Mukherjee, **S. Yadav**, Y. A. Kumar, A. Sarkar. 37th Euromicro Conference on Real-Time Systems, LIPIcs 335.
- [**DP-Based UAV Charge Scheduling**](https://github.com/sachin2967/DP-UAV-Charge-Scheduling): C++ reference implementation for the co-authored manuscript *"DP-based Charge Scheduling and Detouring for Minimum Energy RT Fixed-route UAV Missions"*, with scripts that reproduce its experiments.

### Supporting ML projects

- [PersonaMatch](https://github.com/sachin2967/PersonaMatch) explores hybrid recommendation with feedback-based re-ranking.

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

## Professional training

- **AWS Cloud Practitioner Essentials** · AWS Training & Certification · Completed December 4, 2026 · [Completion certificate (PDF)](https://github.com/sachin2967/sachin2967/blob/main/certificates/aws-cloud-practitioner-essentials.pdf)

## Toolkit

**Languages:** Python, SQL, C++ · **ML:** scikit-learn, LightGBM, PyTorch, lifelines, Sentence-Transformers ·
**Serving & data:** FastAPI, SQLite, pandas, Docker, GitHub Actions · **LLMs:** Google ADK, MCP, LangChain, RAG ·
**Apps:** Streamlit, Flask
