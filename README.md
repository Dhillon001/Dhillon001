<div align="center">

# 👋 Hi, I'm Harsharandeep Dhillon

### 🎓 Applied Mathematics & Data Science @ UC Berkeley

**Software Engineer • Data Scientist • AI/ML • Automation**

<p>
  <a href="https://github.com/Dhillon001">
    <img src="https://img.shields.io/badge/GitHub-Dhillon001-181717?style=for-the-badge&logo=github">
  </a>
  <a href="https://www.linkedin.com/in/harsharandeep-dhillon-26b291267/">
    <img src="https://img.shields.io/badge/LinkedIn-Harsharandeep-0A66C2?style=for-the-badge&logo=linkedin">
  </a>
  <a href="https://my-application1-eight.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-Live-00C7B7?style=for-the-badge&logo=vercel">
  </a>
</p>

![Profile Views](https://komarev.com/ghpvc/?username=Dhillon001&color=blueviolet&style=flat-square)

</div>

---

## 🧑‍💻 About Me

I'm an **Applied Mathematics & Data Science student at UC Berkeley** focused on building software that combines:

- 🤖 **Artificial Intelligence & Machine Learning**
- 💻 **Software Engineering**
- ⚙️ **Automation & Engineering Systems**
- 📊 **Data Engineering & Analytics**
- ☁️ **Cloud Infrastructure**
- 🔬 **Scientific Computing**

I enjoy working at the intersection of **software, data, AI, and real-world engineering** — turning complex problems into practical and measurable solutions.

🎓 **UC Berkeley** — Applied Mathematics & Data Science  
📅 **Expected Graduation:** 2027  
📍 **Berkeley, California**

---

# 💼 Experience

## 🚗 Zoox — AI / Automation

Working on AI, automation, software, and data-driven engineering workflows within the **Supply Chain, Quality & Reliability** organization.

- 🤖 Building and working with **AI-powered automation workflows**
- ☁️ Working with **AWS and cloud infrastructure**
- 🏗️ Using **Terraform** for infrastructure automation
- ☸️ Working with **Kubernetes-based environments**
- 📊 Applying **data engineering and machine learning** to engineering workflows
- 💻 Developing software solutions for real-world operational and engineering problems
- 🧠 Working across **system design, automation, AI, and engineering systems**

---

## 🔬 Multibeam Corporation — Process Engineering / Data Engineering

Working at the intersection of **semiconductor engineering, machine learning, and automation**.

- 🧠 Built an **ML pipeline for SEM image classification**
- ⚡ Reduced **manual image review by ~80%** through automation
- 🔬 Worked with **wafer processing, SEM workflows, and process experiments**
- 🐍 Used **Python and Logistic Regression** for image classification
- 📊 Used **JMP and data analysis** for engineering process evaluation

---

## 🤖 KPMG × Break Through Tech AI — Machine Learning Fellow

Developed data-driven tools for **enterprise AI adoption and responsible AI**.

- 📈 Analyzed **40K+ LLM runs** from Hugging Face datasets
- 🌱 Studied **energy consumption, CO₂ emissions, and token efficiency**
- 💰 Built an interactive **ROI & sustainability dashboard**
- 🐍 Used **Python, Pandas, NumPy, Scikit-learn, and Streamlit**
- 📊 Developed visualizations to compare AI models across cost and sustainability metrics

---

## 📡 UL Solutions — Wireless Testing Intern

- 📡 Worked with **spectrum analyzers and oscilloscopes**
- 🐍 Developed and used **Python automation scripts**
- 🔧 Supported wireless testing and engineering analysis
- 📊 Worked with technical measurement and laboratory workflows

---

# 🚀 Featured Projects

## 🕵️ Agentic Code Review

[![Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github)](https://github.com/Dhillon001/agentic-code-review)
![Claude](https://img.shields.io/badge/powered%20by-Claude-d97757?style=flat-square)
![Tests](https://img.shields.io/badge/76%20tests-offline-8b5cf6?style=flat-square)

A **multi-agent pull-request reviewer** that would rather say nothing than say something wrong. Four specialist agents review a PR in parallel, then a **stronger verifier model** re-checks every finding against the real code — only verified comments get posted.

### ✨ Highlights

- 🧠🔒⚡🧪 **4 parallel specialists** — correctness, security, performance and tests — returning structured findings via forced tool-use JSON schemas
- 🕵️ **Verifier pass** rejects speculative findings; a missing verdict counts as a rejection
- 🎯 **Ranking & placement** — dedupe, severity floor, per-PR comment cap, and comments snapped onto real diff lines
- 📚 **Context retrieval** pulls in call sites of changed symbols across the repo
- 🧹 **Noise filtering** skips lockfiles, minified bundles and generated code before any tokens are spent
- 📊 **Eval harness** measures precision, recall and F1 on labelled PRs, including clean ones where the right answer is silence
- 📦 Ships as a **GitHub Action** or an **HMAC-verified FastAPI webhook** in Docker

### 🛠️ Stack

`Python` `Claude API` `Multi-Agent` `FastAPI` `Pydantic` `Docker` `GitHub API` `pytest`

---

## 🧪 ai-eval — LLM Evaluation Framework

[![Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github)](https://github.com/Dhillon001/ai-eval)
[![CI](https://github.com/Dhillon001/ai-eval/actions/workflows/ci.yml/badge.svg)](https://github.com/Dhillon001/ai-eval/actions/workflows/ci.yml)
![Tests](https://img.shields.io/badge/140%20tests-passing-2ea44f?style=flat-square)

**Test your LLM apps the way you test your code.** An offline evaluation runner for LLM, RAG and agent systems — JSONL test cases in, scored runs out, regressions caught before they merge.

### ✨ Highlights

- 🎯 **6 scorers** — exact, checklist, LLM-as-judge, RAG faithfulness, retrieval (`recall@k`, `hit_rate`, `MRR`) and agent tool-call trajectories
- 🔌 **4 adapters** — OpenAI, Anthropic, any HTTP service, or a deterministic offline mock
- 🚦 **CI regression gate** — GitHub Actions evaluates the base commit and the PR head, and blocks the merge on pass→fail flips or score drops
- ♻️ **Production-grade reliability** — exponential backoff on 429/5xx, SHA-256 judge cache, parallel runs
- 💸 **Cost tracking** — per-run USD cost split between the system under test and the judge
- 🗂️ **Run history** — SQLite store with HTML reports and per-tag / per-scorer breakdowns

### 🛠️ Stack

`Python` `Typer` `Pydantic` `httpx` `SQLite` `OpenAI API` `Anthropic API` `GitHub Actions`

---

## 🚕 Robotaxi Dispatch Simulator

[![Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github)](https://github.com/Dhillon001/robotaxi-dispatch-sim)
![Tests](https://img.shields.io/badge/47%20tests-passing-2ea44f?style=flat-square)
![OpenStreetMap](https://img.shields.io/badge/data-OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)

**How should a robotaxi fleet dispatch, charge and maintain its cars?** A live, interactive simulator that runs a fleet on real city roads in 3D and compares strategies on wait time, utilization, breakdowns and battery health.

### ✨ Highlights

- 🗺️ **Real cities** — OpenStreetMap road networks for San Francisco, Las Vegas, Austin, Miami and Los Angeles, with a 3D buildings view, satellite toggle, light and dark themes
- 🧠 **3 dispatch strategies** — greedy nearest-car, batched optimal assignment (Hungarian algorithm) and demand-aware repositioning
- 🔧 **Reliability model** — cars wear out on a Weibull curve and strand riders when they fail; compare reactive repair with predictive maintenance
- 🔋 **Battery and charging** — cars route to the least-busy charger and queue for plugs; click the map to place chargers and ask "what if one more?"
- 🏁 **Strategy race** — two strategies side by side on identical riders with a live scoreboard
- 🎥 **Follow a car** — a chase camera with turn-by-turn navigation for any robotaxi
- 📈 **Live charts, demand heatmap and surge events**, plus a one-click headless policy comparison across random seeds
- 📉 **Result:** batched dispatch cut average wait about 62% (318 s to 122 s) versus nearest-car on the test city; predictive maintenance cut breakdowns about 37%

### 🛠️ Stack

`Python` `FastAPI` `NumPy` `SciPy` `NetworkX` `OSMnx` `MapLibre GL` `pytest`

---

## 🤖 AI Meeting Assistant

[![Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github)](https://github.com/Dhillon001/AI-Meeting-Assistant)
![OpenAI](https://img.shields.io/badge/GPT--4.1--mini-structured%20outputs-412991?style=flat-square&logo=openai&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=next.js&logoColor=white)

A **second brain for meetings.** Paste a raw transcript and get back a summary, the projects and features discussed, and a TODO list with owners and deadlines — organized like a product manager would.

### ✨ Highlights

- 📝 **Transcript in, structured insight out** — summary, projects, features discussed, and tasks (each with owner, deadline and project)
- 🔒 **Strict JSON-schema output** — OpenAI structured outputs with `strict: true`, so the UI renders typed data instead of parsing free text
- 🚫 **Built not to make things up** — the prompt forbids inventing details, and anything unmentioned (owner, deadline, project) comes back empty instead of guessed
- 🔑 **Server-side API route** — the OpenAI key never reaches the browser; input is validated (20 to 100,000 characters) with clean error responses
- 🧩 **Typed end to end** — shared TypeScript types between API and UI, with prompts kept separate from code for easy tuning
- 🗄️ **Persistence-ready** — Supabase client scaffolded for saving meetings by project

### 🛠️ Stack

`Next.js 15` `TypeScript` `React` `Tailwind CSS` `OpenAI API` `Node.js` `Supabase` `Vercel`

---

## 📊 KPMG Trusted AI — Carbon, Cost & ROI of LLMs

[![Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github)](https://github.com/Dhillon001/kpmg-trusted-ai-dashboard)
![Fellowship](https://img.shields.io/badge/Break%20Through%20Tech%20AI%20%C3%97%20KPMG-00338d?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**Which LLM is actually worth running?** A fellowship project with KPMG's Trusted AI team, *"Quantifying the Carbon, Cost, and ROI Footprint of LLMs"*: a data analysis across three sources, turned into an interactive dashboard that compares models on cost, energy, emissions and ROI.

### ✨ Highlights

- 🗃️ **Three data sources combined** — the Hugging Face LLM Energy dataset, the Harvard/BCG Productivity Study and the Anthropic Economic Index
- 🔍 **Finding:** text complexity barely affects energy use (correlation under 0.1); **model size and response length** drive it, confirmed with PCA and a decision tree where response token length was the top predictor
- ♻️ **Smaller models win on ROI** — e.g. Gemma-2B beats Llama-70B on tokens per dollar and emissions, with cost and CO₂ scaling roughly with model size
- 📐 **Data-driven ROI model** plus a combined **ROI-sustainability score** (tokens per dollar ÷ grams of CO₂)
- 📊 **Interactive Streamlit dashboard** comparing 6 open models (Gemma, Llama 3, CodeLlama) with a metric selector, bar charts and a cost-vs-emissions trade-off plot
- 👥 Built with a team of five through the Break Through Tech AI fellowship

### 🛠️ Stack

`Python` `Pandas` `NumPy` `Scikit-learn` `Streamlit` `Matplotlib` `Seaborn` `Plotly`

---

## 🏙️ NYC Airbnb Price Classification

[![Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github)](https://github.com/Dhillon001/NYC-Airbnb)
![Accuracy](https://img.shields.io/badge/accuracy-~82%25-2ea44f?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)

**Is this listing over $100 a night?** An end-to-end machine learning project, from problem definition to a tuned model, that predicts whether an NYC Airbnb listing is priced above $100 using listing and host features.

### ✨ Highlights

- 🧾 **~28,000 listings** with 50+ features, reduced to 8 complete, interpretable ones (superhost, room type, capacity, bedrooms, bathrooms, beds, review ratings)
- 🔍 **Full workflow** — EDA (price distribution, class balance, correlation heatmap), cleaning, one-hot encoding and scaling
- 🧠 **Two models** — a Logistic Regression baseline, then a Random Forest tuned with `GridSearchCV`
- 📈 **Results:** Logistic Regression ~81% accuracy; tuned Random Forest ~82% accuracy with 84% recall on the over-$100 class
- 📊 **Evaluated beyond accuracy** — precision, recall, F1 and confusion matrix

| Model | Accuracy |
|---|---:|
| Logistic Regression | ~81% |
| Random Forest (tuned) | ~82% |

### 🛠️ Stack

`Python` `Pandas` `NumPy` `Scikit-learn` `Seaborn` `Matplotlib` `Jupyter`

---

## 🌐 Full-Stack Portfolio

[![Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github)](https://github.com/Dhillon001/MyApplication1)
[![Live Site](https://img.shields.io/badge/Live%20Portfolio-00C7B7?style=flat-square&logo=vercel)](https://my-application1-eight.vercel.app)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=next.js&logoColor=white)

**My personal site, built like a production app.** A responsive portfolio with a working contact form that validates on the server and saves messages to a real PostgreSQL database.

### ✨ Highlights

- 🎨 **Responsive, animated UI** — Next.js 15, React 19, Tailwind CSS 4 and Framer Motion
- 📬 **Working contact form** — server-side validation with Zod, saved to PostgreSQL through Prisma
- 🗄️ **Real database** — Neon-hosted PostgreSQL with Prisma migrations
- 📄 **Resume and experience** presented as sections, with resume download and LinkedIn links
- 🚀 **Deployed on Vercel** with a build script that runs the database migrations

### 🛠️ Stack

`Next.js 15` `React 19` `TypeScript` `Tailwind CSS` `Framer Motion` `Prisma` `PostgreSQL` `Zod` `Vercel`

---

# ⭐ More Projects

| Project | Description | Technologies |
|---|---|---|
| 🏙️ [NYC Airbnb](https://github.com/Dhillon001/NYC-Airbnb) | ML classification of Airbnb pricing | Python • Pandas • Scikit-learn |
| 📊 [GDP Dashboard](https://github.com/Dhillon001/gdp-dashboard) | Economic data visualization dashboard | Python • Data Visualization |
| 🌦️ [Weather API](https://github.com/Dhillon001/WeatherApp.API) | API-focused application | C# • .NET |
| 🧠 [LeetCode](https://github.com/Dhillon001/Leetcode) | Algorithm and data structure practice | Python • C++ |
| 🧩 [NeetCode](https://github.com/Dhillon001/neetcode-submissions) | Interview-focused problem solving | Python |

---

# 🧰 Technical Skills

## 👨‍💻 Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)

`Python` `C++` `Java` `SQL` `JavaScript` `TypeScript` `R` `Scheme`

---

## 🤖 AI / Machine Learning

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Hugging Face](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)

`Machine Learning`  
`LLMs`  
`OpenAI API`  
`Hugging Face`  
`Prompt Engineering`  
`AI Evaluation`  
`Statistical Modeling`  
`Classification`  
`Feature Engineering`

---

## 📊 Data Engineering

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)

`Pandas` `NumPy` `Apache Spark` `Apache Airflow`  
`ETL` `Data Pipelines` `Data Processing` `Data Analysis` `Automation`

---

## 💻 Software Engineering

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react)
![Node](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

`Next.js` `React` `Node.js` `REST APIs`  
`PostgreSQL` `Prisma` `Zod` `Git` `GitHub` `Vercel`

---

## ☁️ Cloud & Infrastructure

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux)

`AWS` `Terraform` `Kubernetes`  
`Cloud Infrastructure` `Linux/Unix` `Bash`  
`Infrastructure Automation` `System Design`

---

## 📈 Data & Visualization

`Streamlit` `Matplotlib` `Plotly`  
`Jupyter` `Statistical Analysis` `Data Visualization`

---

# ⚙️ Engineering & Technical Areas

```text
🤖 AI / Machine Learning
💻 Software Engineering
⚙️ Automation
📊 Data Engineering
☁️ Cloud Infrastructure
🏗️ Infrastructure as Code
☸️ Kubernetes
🔬 Semiconductor Engineering
🧪 Scientific Computing
🐧 Linux Systems
📐 System Design
📈 Data Analytics
