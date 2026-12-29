# Hi, I'm Yejoo 🌱

### AI & Data Engineer · RAG · Multimodal · Data Pipelines

> **New-grad engineer building RAG, multimodal, and agent features — and the data pipelines behind them.**

데이터를 모으고 정제하는 단계부터 RAG · Multimodal · Agent를 서비스에 붙이고 결과를 평가하는 단계까지, 전 과정을 믿을 수 있게 만드는 일에 관심이 있습니다.

[![Email](https://img.shields.io/badge/yeju321qaz@gmail.com-333333?style=flat-square&logo=gmail&logoColor=white)](mailto:yeju321qaz@gmail.com)

---

## Selected Work

- 🏦 **[Yesom24](https://github.com/likelion-8/kdic-rag-chatbot)** `2026.07 – 09`<br/>
  RAG chatbot for the Korea Deposit Insurance Corporation that answers only from official sources.<br/>
  Team lead of 5 · **Crawling & indexing pipeline, RAG, evaluation, admin backend**
  - Recall@5 **0.956** (89 held-out questions) · strict accuracy **83.5%** (79 questions, human-reviewed)
  - LLM cost **₩2.24 per question** (138 web queries)

- 👟 **[Autique](https://github.com/hamyeon/autique)** `2026.03 – 12`<br/>
  Used-sneaker auction platform with photo-based listing, AI pricing, and a purchase agent that bids for the buyer.<br/>
  Team of 3 · **Data collection & cleaning, Vision analysis, pricing, purchase agent AI components**
  - Price tables built from **46,998** collected listings cleaned to **6,173** in 5 steps
  - Vision analysis **14.9s → 4.7s** vs. GPT-4o at similar cost · **-64%** cost vs. running every step on Sonnet 5 (14 listings)
  - Listing match accuracy **92% → 97%**, 0 wrong matches accepted (59 real listings)

- 🧅 **[Tor Website Fingerprinting](https://github.com/kiak-team/ML)** `2026.10 – 12`<br/>
  Identifying visited websites from encrypted Tor traffic using only packet direction and timing.<br/>
  ML course team project · **Data preprocessing, feature extraction, closed-world test, final report**
  - Final closed-world test accuracy **98.79%** across 95 sites (7-model stacking, team result)
  - Early page-load features raised Random Forest from **87.9% to 95.5%** (5-fold CV)

- 🔎 **[Model Scout](https://github.com/Model-Scout/Model_Scout)** `2026.09 – `<br/>
  Turns a service idea into Korean-capable Hugging Face models and public datasets to use, with evidence — and says "unknown" instead of guessing.<br/>
  Team lead of 4 · **Evaluation design, intent routing & clarification (LangGraph), backend API**
  - Hit@3 **90.6%** for models (32 roles) · **97.7%** for public datasets (43 questions) — team result · [Demo](https://www.youtube.com/watch?v=wYUFb9cDD3Y)
  - 1,170 candidates judged by hand · 2 retriever defects found from the BM25 baseline

- 🎤 **[TOKI · AI Interview Coach](https://github.com/yeju321qaz/toki-interview-coach)** `2026 Fall`<br/>
  Mock-interview coach that tells you in real time when your answer drifts away from the question.<br/>
  Human-AI Interaction course · team of 4 · **Data analysis, general LLM vs. TOKI experiment, prompt iterations, labeling tool**
  - Correct alert decisions **74 → 104** of 150 answers vs. the same model with a generic prompt (McNemar p < 0.001)
  - False alerts on on-topic answers **36% → 8%**, at the cost of later alerts (median 7s → 22s)

- 🃏 **[RUMOR](https://github.com/Offbeat444/B01-Offbeat)** `2026.12` · 1-day hackathon · [Play](https://b01-offbeat.vercel.app)<br/>
  Card strategy game where the rumors you spread come true — the game engine computes every number, and the LLM gives the villagers their voices.<br/>
  Campus War: AI Game Build · team of 4 · **AI server, prompts, response validation & fallback**
  - Pre-tested models on 16 game situations: `gpt-5.4-mini` passed **31/32** checks with p90 latency **1.8s** under a 3s budget
  - Game ships with 584 tests and 72,000 simulated games for balance (team)

- 🖼️ **[Visual Token Compression](https://github.com/yeju321qaz/artificial-intelligence-course-project)** `2026 Spring`<br/>
  Training-free visual token selection for LLaVA-Phi-3-Mini.<br/>
  Individual · AI course
  - Visual tokens **576 → 64** with 80.0% VQA accuracy (30 questions)

- 🔧 **[Jetson · CUDA Labs](https://github.com/yeju321qaz/embedded-systems-jetson)** `2024.11 – 12`<br/>
  GPIO register control and CUDA image processing on NVIDIA Jetson.<br/>
  Individual · Embedded Systems course

---

## Highlights

**Building and checking data pipelines**
- Collected 46,998 used-sneaker listings from two marketplaces, following robots.txt with request delays, and cleaned them in 5 steps — model mapping, filtering out kids', collaboration, and bundle listings, price range, and a minimum sample size per model — down to 6,173 records for 65 models. · [Crawler & calibration](https://github.com/hamyeon/autique-be-ai/tree/main/crawler)

**Finding and fixing evaluation errors**
- Intent classification scored 100%, which made me suspicious. The test questions had been generated from the same pages used for training. A leave-page-out evaluation, which removes every question from the same page, showed the real accuracy was **81.5%**. · [Classifier comparison](https://github.com/likelion-8/kdic-rag-chatbot/blob/main/docs/intent_classifier_comparison.md)
- Model Scout's BM25 baseline (hit@5 1/24) was suspiciously low, so I checked the retriever first. Correct models were being dropped at the deduplication step (11 cases), and non-commercial models were being recommended for commercial requests.
- In the Tor project, the monitored-vs-unmonitored score came out at 1.0000. The direction of the 8th cell alone separated the two datasets 99.99% of the time — a trace of the collection setup, not of the websites. I dropped the first 14 cells and recomputed the features. · [Open-world experiments](https://github.com/kiak-team/ML/blob/main/docs/OPENWORLD.md)

**Improving response structure and server-side checks**
- Even after three rounds of prompt fixes, the model still invented source URLs. I stopped asking the model for URLs and had code attach them from the index, which raised source accuracy from **0.317 to 0.785**.
- I found that an AI price estimate sent by the seller's app was used directly to set bidding caps. I moved the price calculation to the server so sellers cannot manipulate it.
- For TOKI, a detailed rubric prompt alone barely beat a generic prompt (74 → 80 of 150, p=0.29). Server rules — alert only after two off-topic sentences in a row, hold when the model is unsure — raised it to 104, so the LLM now only labels each sentence and the server decides when to alert. · [Experiment code](https://github.com/yeju321qaz/toki-interview-coach/tree/main/06_llm_prompting)

**Trading off quality, cost, and latency**
- Two generation models tied at 83.5% strict accuracy, so I chose the one at about 1/5 of the price. · [Generation model comparison](https://github.com/likelion-8/kdic-rag-chatbot/blob/main/docs/generation_model_ab_hcx007_vs_dash002_2026-08-26.md)

---

## Stack

**AI · ML**

![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![HyperCLOVA X](https://img.shields.io/badge/HyperCLOVA_X-03C75A?style=flat-square&logo=naver&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![Structured Outputs](https://img.shields.io/badge/Structured_Outputs-555555?style=flat-square)
![BGE-M3](https://img.shields.io/badge/BGE--M3-555555?style=flat-square)
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square)

**Data**

![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2F%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_Streams-DC382D?style=flat-square&logo=redis&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-555555?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**Backend · Infra**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_(RDS%2C_S3)-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Systems · Embedded**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA_Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Android**

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit_%2F_OkHttp-48B983?style=flat-square&logo=square&logoColor=white)
![Coroutines](https://img.shields.io/badge/Coroutines-7F52FF?style=flat-square&logo=kotlin&logoColor=white)

---

## Other Repositories

| Repository | Description |
| --- | --- |
| [compiler-course-projects](https://github.com/yeju321qaz/compiler-course-projects) | Compiler course projects · lexer, parser, type checker, and IR translation for a C-like language in F# |
| [Team-MuMuk / FE](https://github.com/Team-MuMuk/FE) | Recipe recommendation Android app · frontend team of 3 · sign-up, social login, bookmarks, recently viewed recipes API integration |

---

## Education

- B.S. in Computer Science and Engineering, Ewha Womans University (2023.03 – expected 2027.02)
- Exchange student in Computer Science, RWTH Aachen University (2025.09 – 2026.02)
