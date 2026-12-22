<!-- Draft profile README for github.com/umangjzx/umangjzx. Copy over the repo's README.md. -->
<a href="https://portfolio-umangjaiswal.vercel.app">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Umang%20Jaiswal%20N&fontSize=58&fontColor=ffffff&fontAlignY=36&desc=AI%2FML%20Developer%20%C2%B7%20Full-Stack%20Engineer&descSize=18&descAlignY=58&animation=fadeIn" alt="Umang Jaiswal N" />
</a>

<div align="center">

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1000&color=6366F1&center=true&vCenter=true&width=560&lines=Building+agentic+AI+systems+end+to+end;Multi-agent+%C2%B7+RAG+%C2%B7+LLM+pipelines;Cybersecurity+%C2%B7+Supply+chain+%C2%B7+Social+impact;M.Sc.+Decision+%26+Computing+Sciences" alt="Typing SVG" />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=todoist&logoColor=white)](https://portfolio-umangjaiswal.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/umang-jaiswal-n)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:umang2468jaiswal@gmail.com)

</div>

## 👋 About

AI/ML developer and full-stack engineer from Coimbatore, India. **M.Sc. Decision & Computing Sciences**, Coimbatore Institute of Technology (CGPA 8.2). I build production-shaped systems end to end, with a bias toward things that are **auditable, human-supervised, and actually shippable**.

- 🔭 **Now:** agentic AI with human-in-the-loop control (SOC analyst agents, supply-chain copilots) and GenAI document intelligence for the Ministry of Coal (Smart India Hackathon 2026)
- 🌱 **Going deep on:** multi-agent orchestration, retrieval-augmented generation, on-prem LLM deployment
- 💬 **Ask me about:** FastAPI + pgvector, Ollama pipelines, LLM tool calling, ML explainability (SHAP), Power BI
- ⚡ **Off-screen:** football

## 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| **[🛡️ Sentinel SOC](https://github.com/umangjzx/sentinel-soc)** | Multi-agent AI SOC analyst: every claim carries a verified citation, prompt-injection is defended against, and response actions need human approval. | Python · multi-agent LLMs |
| **[📦 Supply-Chain Copilot](https://github.com/umangjzx/supply-chain-copilot)** | Agentic AI on a Databricks lakehouse: LLM tool calling, text-to-SQL, demand forecasting, contract RAG and human-approved purchase orders. | Databricks · DuckDB · MLflow · Streamlit · OpenAI |
| **[🪨 CoalMind AI](https://github.com/umangjzx/CoalMind)** | Document intelligence for Coal India: cited facts from decades of mining PDFs, confidence scoring, hash-chained audit trail, RAG Q&A that refuses to guess. *SIH 2026.* | FastAPI · React · pgvector · Ollama · Tesseract |
| **[📈 MW StockMarket Analytics](https://github.com/umangjzx/stockmarket-intelligence)** | Discovers, transcribes and analyses YouTube market commentary, pairs it with live quotes, filings and technicals, plus a RAG chat assistant. | FastAPI · Next.js · pgvector · Celery · Groq Whisper |
| **[🌾 AgriLens](https://github.com/umangjzx/Agrilens)** | CNN plant-disease detection, crop/soil/irrigation engines, weather and market prices, LLM chatbot with demo-mode fallback. | React · Node/Express · MongoDB · CNN |
| **[🎯 PrepVise](https://github.com/umangjzx/PrepVise)** | Interview prep with a 53k-question bank, adaptive mock sessions, Leitner spaced repetition and percentile analytics. | React · Node/Express · MongoDB · JWT |

## 🧪 Recent builds: measured, with the caveats stated

Each of these reports results against a baseline or a held-out split, and says where it falls short.

| Project | What it shows | Result |
|---|---|---|
| **[🚁 SkySweep](https://github.com/umangjzx/SkySweep)** | Search-and-rescue drone sim (PyBullet + PPO). Evaluated against stationary, random and lawnmower-sweep baselines. | A plain sweep finds ~96% of victims; the trained policy ~43%, below a random walk. The README explains why (misaligned reward). |
| **[✋ HandsFree](https://github.com/umangjzx/HandsFree)** | Gesture and voice desktop control (MediaPipe, FastAPI). Time-blocked cross-validation instead of a leaky random split. | ~92% held-out accuracy; a shifted hand drops the original model to 40% and the retrained one stays at 92%. |
| **[🎙️ InterviewIQ](https://github.com/umangjzx/InterviewIQ)** | AI interview platform (Django REST + React). LLM and upload keys moved off the browser behind a rate-limited proxy; ownership checks on every view. | 26 tests; a bundle scan finds none of the secrets. |
| **[🔁 MLOps Model Lifecycle](https://github.com/umangjzx/mlops-model-lifecycle)** | MLflow registry, promotion gate, PSI + KS drift detection and a retrain loop. | Simulated scanner swap: accuracy 93% → 58%, retrain restores 91%. AUC stayed 0.989, so only the threshold broke. |
| **[📚 RAG Evaluation Harness](https://github.com/umangjzx/rag-eval-harness)** | Retrieval and refusal measured on a dev/test split of 70 questions. | Right chunk in top 5 for 82%; every quote is verbatim; 60% of unanswerable test questions refused. |
| **[🗣️ MigrantVoice](https://github.com/umangjzx/migrantvoice)** | Multilingual helpline triage with a zero-shot router and human hand-off. | Supervised model: 98% on the provided split but 17% on unseen templates; zero-shot router 72%. |

<details>
<summary><b>More projects</b></summary>

<br/>

- **[🧠 PEWS](https://github.com/umangjzx/Procrastination-Early-Warning-System-PEWS-)**: Chrome extension + FastAPI backend; a PyTorch LSTM scores distraction risk offline.
- **[🚔 Indian Crime Data Analytics](https://github.com/umangjzx/Indian-Crime-Data-Analytics-ML-Platform)**: Streamlit dashboard with EDA, prediction and clustering across Indian states.
- **[▶️ YouTube MCP Server](https://github.com/umangjzx/Video-Summarizer-Youtube)**: remote Model Context Protocol server bridging the YouTube Data API to Claude.
- **[✋ Sign Language Translator](https://github.com/umangjzx/real-time-sign-language-translator)**: MediaPipe landmark MLP, 95% on 1,275 held-out letter images (single hand, one letter at a time).
- **[🤖 Agentic AI tasks](https://github.com/umangjzx/agentic-ai-tasks)**: workflows from scratch and a human-in-the-loop agent.

</details>

## 🛠️ Tech Stack

**Languages**: Python · JavaScript · TypeScript · R · C · SQL · Bash
**AI / ML**: PyTorch · TensorFlow · scikit-learn · XGBoost · OpenCV · MediaPipe · Stable-Baselines3 · SHAP · spaCy
**GenAI / Agents**: multi-agent systems · RAG · tool calling · Ollama · Groq · OpenAI · pgvector · MCP · MLflow
**Web**: FastAPI · Django REST · Flask · Next.js · React · Node/Express · Tailwind
**Data & Cloud**: PostgreSQL · MongoDB · Redis · DuckDB · Databricks · Celery · Docker · Firebase · GCP
**Viz & BI**: Power BI · Plotly · Streamlit

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,js,ts,pytorch,tensorflow,sklearn,fastapi,nextjs,react&perline=9" alt="skills" />
  <br/>
  <img src="https://skillicons.dev/icons?i=nodejs,postgres,mongodb,redis,docker,gcp,git,github,tailwind&perline=9" alt="skills" />
</div>

## 📊 GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=umangjzx&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=umangjzx&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="top languages" />

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/umangjzx/umangjzx/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/umangjzx/umangjzx/output/github-contribution-grid-snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/umangjzx/umangjzx/output/github-contribution-grid-snake.svg" />
</picture>

</div>

## 🏆 Highlights

- 🥇 **Winner**: Data Science Hackathon, Techgyan @ IIT Madras (2024)
- 🥇 **Winner**: Player 456 Revenge, Melinia @ CIT (2024)
- 🏅 **Finalist**: Hackdemia, Bangalore · Spark Grant Seed Fund, CIT (2024)
- 📄 **Publication**: *Phishing Detection and Cybersecurity: A Hybrid AI Approach*, IJRMSET (2025)
- 💼 **Data Analytics Intern**: Codtech IT Solutions (2025)
- 🎓 **Certifications**: Power BI (Be10x / OfficeMaster), Storytelling with Power BI (WsCube), Business Analysis & Process Management (Coursera)

<i>Full CV and case studies on my <a href="https://portfolio-umangjaiswal.vercel.app">portfolio</a>.</i>

## 🤝 Let's build something

Open to collaboration on **agentic AI, AI for social good, FinTech and healthcare tech**.

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" alt="footer" />

</div>
