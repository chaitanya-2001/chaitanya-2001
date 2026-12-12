<h1 align="center">Hi, I'm Chaitanya Kumar Ponali 👋</h1>
<h3 align="center">Python Developer · Backend Engineering · Generative AI · LLM Applications</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/chaitanya-kumar-ponali-11577b253"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:chaitanyak493@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Bengaluru%2C%20India-2E7D32?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location"/>
</p>

---

I build **backend services and practical AI applications** in Python. I have 3+ years of professional experience shipping REST APIs, data pipelines and containerised services, and I build Retrieval-Augmented Generation (RAG) systems that answer questions from real documents.

- 🌾 **Now:** building AI features for **KhetiSahayak**, a farmer-assistance app live on the Google Play Store
- 💼 **Day job:** Python Developer at **North IT Go** (FastAPI · Django · ETL)
- 🧠 **Learning:** deep learning, LLM evaluation and production RAG
- 🤝 **Open to:** roles in AI/ML engineering, GenAI applications and Python backend

---

## 🌾 Currently building: KhetiSahayak

<img src="https://img.shields.io/badge/Live%20on-Google%20Play-414141?style=for-the-badge&logo=googleplay&logoColor=white" alt="Live on Google Play"/>

**KhetiSahayak** ("farming helper") is a digital assistant for Indian farmers, now live on the Google Play Store. It is an Android app backed by Spring Boot microservices, with two AI features at its core.

| Feature | What it does | Under the hood |
|---|---|---|
| **AI Crop Doctor** | Farmer photographs a leaf and gets a likely disease and next steps, even offline | On-device MobileNetV2 (TensorFlow Lite) image classifier; the photo never leaves the phone |
| **Ask Kheti** | Farmer asks a farming question in plain language and gets a grounded answer | RAG over a farming knowledge base: pgvector + `all-MiniLM-L6-v2` embeddings, Groq / Gemini LLMs, with a safety policy that refers chemical dosing to the local Krishi Vigyan Kendra |

**My contributions**
- **Ask Kheti (RAG):** work on retrieval over pgvector, prompt design and grounded answers from Groq / Gemini, applying the patterns from my enterprise knowledge assistant
- **AI Crop Doctor:** work on the on-device disease classifier and post-launch improvements, including handling low-confidence and non-crop photos and extending coverage to Indian crops such as rice, cotton, chilli and mango
- **ML training pipeline:** train and export crop-disease models (EfficientNet-B0 → ONNX), starting with rice disease classes
- **Backend APIs:** build and maintain Spring Boot microservice endpoints, including the diagnosis service that stores Crop Doctor results
- Follow the team's engineering process: issue-first changes, feature branches, pull requests and multi-role code review

`Kotlin` `Spring Boot` `PostgreSQL + pgvector` `TensorFlow Lite` `EfficientNet` `ONNX` `RAG` `Groq` `Gemini`

---

## 🚀 Featured project

### 📚 Enterprise SOP & Policy Knowledge Assistant
A Generative AI assistant that answers questions over enterprise SOPs, HR policies and technical documents.

```
Documents ──▶ Ingest & chunk ──▶ OpenAI embeddings ──▶ FAISS / ChromaDB
                                                             │
User question ──▶ Semantic search ◀──────────────────────────┘
                        │
                        ▼
               Retrieved context + LLM ──▶ Context-aware answer
```

- Designed the end-to-end RAG pipeline: document ingestion, text chunking, embeddings and semantic retrieval
- Built the API with **FastAPI** and the chat UI with **Streamlit**, then deployed it

`Python` `LangChain` `FastAPI` `Streamlit` `FAISS` `ChromaDB` `OpenAI Embeddings`

---

## 🛠️ Tech stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white"/>
</p>

**Generative AI & ML**
<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/RAG-FF6F00?style=flat-square"/>
  <img src="https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
</p>

**Vector stores & databases**
<p>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square"/>
  <img src="https://img.shields.io/badge/ChromaDB-FF4F64?style=flat-square"/>
  <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
</p>

**Backend & apps**
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/REST%20APIs-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white"/>
</p>

**DevOps & tools**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
</p>

---

## 💼 Experience

**Python Developer · North IT Go** — *May 2023 – Present · Bengaluru*
- Build scalable backend services and REST APIs with **FastAPI** and **Django**
- Automated ETL and web-scraping pipelines (Pandas, BeautifulSoup) that **save 15+ hours of manual work every week**
- Optimised database queries for high-traffic workloads
- Containerised services with **Docker** and shipped them to the cloud through CI/CD pipelines

**Web Development Intern · Teachnook** — *Oct – Dec 2022*
- Built a responsive weather-forecast app (HTML, CSS, JavaScript) on a public weather API, with live conditions and dynamic icons

---

## 🎓 Education & training

- **Bachelor's Degree, Computer Science** — Parvathaneni Brahmayya Siddhartha College of Arts & Science *(2020 – 2023)*
- **AI/ML & Data Science Program** — V Cube Software Solutions *(Aug 2025 – May 2026)*
- **Certifications:** Python Essentials 1 · Foundation: Introduction to LangChain (Python)

---

## 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=chaitanya-2001&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=chaitanya-2001&layout=compact&hide_border=true" alt="Top languages"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=chaitanya-2001&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center"><i>Building AI that's useful in the real world, one pipeline at a time.</i></p>
