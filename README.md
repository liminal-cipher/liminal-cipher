<p align="center">
<img src="https://github.com/liminal-cipher.png?size=460" width="150" />
</p>

# Hey, I'm liminal-cipher. 👋

I'm interested in **AI/ML engineering**, from model experiments to the systems that make them useful.

I like building things with models. I also like finding out when a simpler approach works better.

I studied **Technological Systems Management** with a minor in **Computer Science**, then completed the **Microsoft AI School, 9th cohort, from December 2025 to June 2026**.

I'm currently looking for opportunities in **AI/ML Engineering**, especially work involving machine learning, RAG, backend systems, and LLMOps.

## 💻 Featured Projects

Six months. Three team projects. An unhealthy number of Azure deployments.

### [E-Nudge](https://github.com/liminal-cipher/e-nudge) 🥇

*When more data wasn't the answer.*

A content moderation service that evaluates text and images, then chooses **normal publishing, a nudge, or a block** based on risk.

As **Team Lead and Dev Lead**, I built the **Decision Engine** combining text and image risk signals. I also contributed to the FastAPI backend and pseudo-labelling pipeline, and interpreted the KcELECTRA controlled experiments.

On the same human test set, KcELECTRA trained on 6,316 human-labelled examples reached **0.739 hate F1**; adding all 371,459 pseudo-labelled examples reduced it to **0.589**. The controlled experiments suggested that label quality and noise were likely bottlenecks under those conditions.

We deployed **TF-IDF + ComplementNB**, balancing accuracy, latency, and delivery time on Azure App Service without a GPU, despite KcELECTRA's stronger offline performance.

`Python` `FastAPI` `scikit-learn` `TF-IDF` `Azure`

### [이사이상무](https://github.com/liminal-cipher/isa-isangmu)

*Some of the best AI decisions were Python rules.*

An AI moving assistant offering **personalised guidance** for Korean moving procedures using statutes and public agency information.

I led the team, designed the architecture and RAG pipeline, and built the **Azure AI Search indexes** for statutes and public guides, queried in parallel with hybrid search. The design combined LLM-assisted retrieval and structuring with deterministic Python rules that guaranteed required checklist items.

> **Use LLMs where flexibility helps. Keep deterministic logic where correctness matters.**

A **30-query benchmark on 20 April 2026** reached **96.9% mean recall of expected checklist items with 0 predefined must-not violations**. Citation coverage and deadline accuracy were separate metrics and remained imperfect; at that stage, the LLM still proposed deadline day counts. A later optimisation served requests without free text from deterministic rules alone, bypassing LLM calls and search.

`Python` `FastAPI` `Azure OpenAI` `Azure AI Search` `Document Intelligence` `RAG`

### [회랑 (Mind Palace)](https://github.com/liminal-cipher/mind-palace-graphrag)

*The model finished. The engineering didn't.*

A 3D spatial learning service that turns study materials into a first-person mind palace using **GraphRAG**.

I built the **GraphRAG backend and live orchestrator** connecting upload, preprocessing, indexing, Palace generation, and RAG serving. Long-running jobs kept their records in **Cosmos DB** across application restarts, stored artefacts in **Blob Storage**, and ran heavy stages in separate subprocesses.

I also ran indexing experiments and model sweeps, added token and cost tracking, and maintained reproducible golden snapshots. The final Korean history snapshot contained **357 entities**, and cached Palace builds reproduced the golden output field for field, excluding timestamps.

`Python` `FastAPI` `Microsoft GraphRAG` `Azure OpenAI` `Cosmos DB` `Blob Storage` `LLMOps`

## 🧪 Side Projects

### [Tri-Lens News](https://github.com/liminal-cipher/tri-lens-news)

*A newsletter for an audience of one: me.*

A personal AI news pipeline sending **two news items and one paper every morning**. Each item takes one reader through three lenses: **Everyone**, **Developers**, and **Researchers**, from plain context to implementation details and research questions.

It runs on **GitHub Actions**. An LLM, configurable between Gemini and Groq, selects the news items and writes the interpretations; the paper is the most-upvoted Hugging Face Daily Paper. Deterministic rules check output constraints, regenerating an interpretation once if needed. Delivered digests are saved as Markdown.

A weekly **Concept Radar** identifies reusable technical terms from sampled news sources and delivered digests, checks supporting articles, and suppresses recently delivered terms. Its findings describe those sampled sources, not industry-wide trends.

`Python` `Gemini API` `Groq API` `GitHub Actions` `Prompt Engineering`

### [We Are Checking](https://github.com/liminal-cipher/we-are-checking) *(In Progress)*

*Predictions before lights out. No hindsight upgrades.*

A personal ML project predicting whether each Formula 1 driver will finish in the top 10. The goal is to commit probabilities before each race, then evaluate them after the chequered flag.

I have built the historical data pipeline, leakage checks, baselines, and **validation over expanding time windows**. Adding form over the previous five races improved accuracy in the 2022 and 2023 validation seasons but reduced it in 2024. That mixed result does not establish a final feature choice.

Next is prospective evaluation: committing predictions before races and tracking their calibration against actual results.

`Python` `pandas` `scikit-learn` `Machine Learning` `Model Evaluation`

## 🔍 What I Care About

* **Machine learning:** model comparison, evaluation, data quality, and controlled experiments
* **Applied AI systems:** turning ML and LLM components into usable services
* **RAG and GraphRAG:** retrieval architecture, grounding, and provenance
* **LLMOps:** orchestration, observability, reproducibility, latency, and cost
* **Reliable AI design:** deciding when a probabilistic model helps and when deterministic logic is safer

I like models. I probably like figuring out how they fit into a system just as much.

## 🛠️ Core Stack

**AI / ML**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

**Backend**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Cloud / Data**

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)

**Also worked with:** Azure OpenAI · Azure AI Search · Cosmos DB · Blob Storage · Document Intelligence · Microsoft GraphRAG

## ☕ About Me

I've always liked **liminal spaces**, that strange, quiet feeling of being somewhere in between. That's where the username came from.

Outside of code, I'm mostly powered by **music and coffee**. My playlists change more often than my tech stack.

## 💬 Let's Chat

I'm fairly introverted, but I genuinely enjoy talking to people over shared interests, whether that's RAG architecture, an annoying FastAPI edge case, ML experiments, AI system design decisions, or a playlist you've had on repeat.

Feel free to [open an issue on this profile repository](https://github.com/liminal-cipher/liminal-cipher/issues/new).

**Current status:** 🧠 Looking for my next role in AI/ML Engineering