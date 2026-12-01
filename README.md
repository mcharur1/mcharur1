<div align="center">

# Hi, I'm Margarita 👋

**Data Engineer | Business Intelligence | Applied Machine Learning & AI**

MSc Applied Data Science & AI at HSLU. Former Amazon Business Intelligence Engineer with experience building data models, automated pipelines, BI solutions, and machine learning workflows.

My projects explore data engineering, cloud architecture, analytics, NLP, knowledge graphs, and LLM-based information extraction.

**Areas of interest**: Data Engineering · Analytics Engineering · Business Intelligence · Machine Learning · NLP & LLM Applications

</div>

---

## ⭐ Featured Projects

| # | Project | What it shows | Tools | Status | Current state | Next milestone |
|---|---|---|---|---|---|---|
| 1 | [Which Regions Do Legislators Talk About? Extracting Places and Institutions from Parliamentary Speeches with an LLM Pipeline](https://github.com/mcharur1/regional-reference-extraction) | Prompt-tuned LLM extraction (OpenAI Batch API) of places and institutions from 1.4M speeches in Canada and Mexico, with Spain and the USA validated, hand-coded gold sets for validation, repeat-recovery post-processing, geocoding to state level, Streamlit app for non-technical users | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![Google Geocoding](https://img.shields.io/badge/Google_Geocoding-4285F4?style=flat-square&logo=googlemaps&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) | 🔒 Private | LLM extraction run on Canada and Mexico (1.4M speeches), Spain and the USA validated | TODO: next milestone. Due Dec 31 |
| 2 | [Where in the World Are Natural Disasters Happening? A Daily Serverless Lakehouse on AWS, Built with Terraform](https://github.com/mcharur1/natural-disasters-lakehouse) | Serverless medallion lakehouse (S3, Lambda, Glue, Step Functions, Athena), star schema, Tableau dashboards, Terraform IaC, CI/CD | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white) | 🔒 Private | Bronze and silver layers built on AWS, ingesting Ambee disaster data | Daily scheduled run (EventBridge + Step Functions), gold layer and Tableau dashboard. Due Jan 10 |
| 3 | [What Skills Do Employers Really Ask For? A Two-Stage BERT and Gemini Pipeline for Job Advertisements](https://github.com/mcharur1/job-ad-skill-extraction) | Token classification of job-ad zones (multilingual BERT, sliding window, class-weighted loss, seqeval F1), then few-shot LLM skill extraction (Gemini, 2-5 word phrases) | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) | 🔒 Private | TODO: current state | TODO: next milestone |
| 4 | [Who’s Building the Agentic Web? Mapping AI’s Power Players from 12,000 News Articles](https://github.com/mcharur1/agentic-web-knowledge-graph) | Near-duplicate removal (TF-IDF), rule-based NER and entity linking, relation extraction with evidence sentences, knowledge graph with precision and recall checks, trend, sentiment (VADER) and topic (NMF) analysis | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white) ![NLP](https://img.shields.io/badge/NLP-555555?style=flat-square) | 🔒 Private | Complete | — |
| 5 | [What Really Shapes a Tennis Match? An ATP Analytics Pipeline in MongoDB](https://github.com/mcharur1/matchpoint-atp-mongodb) | MongoDB ELT pipeline, nested schema design, aggregation pipelines ($lookup, $out), weather API enrichment | ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) | 🔒 Private | Complete | — |
| 6 | [When Does Zurich’s Traffic Peak? A Multivariate Analysis of 2024 Road Volume for Urban Delivery Planning](https://github.com/mcharur1/zurich-traffic-delivery-planning) | Multi-source data prep (traffic counts, OpenStreetMap, MeteoSwiss weather, holidays), spatial mapping, peak-hour and weather analysis, multiple regression | ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=flat-square&logo=rstudioide&logoColor=white) ![ggplot2](https://img.shields.io/badge/ggplot2-276DC3?style=flat-square) ![sf](https://img.shields.io/badge/sf-276DC3?style=flat-square) | 🔒 Private | Complete | — |
| 7 | [Which Lifestyle Habits Predict Obesity? Six Models Compared in R](https://github.com/mcharur1/obesity-lifestyle-ml-r) | Linear, GAM, logistic, Poisson, SVM (3 kernels) and neural network compared on 2,111 survey records, with cross-validated tuning and threshold selection. Group project (3 people) | ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![caret](https://img.shields.io/badge/caret-276DC3?style=flat-square) ![Poisson](https://img.shields.io/badge/Poisson-Regression-E34F26?style=flat-square) ![SVM](https://img.shields.io/badge/SVM-3_kernels-8E44AD?style=flat-square) | 🔒 Private | Complete | — |
---

## 🧰 Technical Skills

| Area | Tools |
|---|---|
| Data Engineering | Python, SQL, ETL/ELT, Data Pipelines, Data Warehousing, Data Lakes, Lakehouse Architecture, Apache Spark, PySpark, Apache Kafka, Apache Hop |
| Cloud & DevOps | AWS, Microsoft Azure, Databricks, Docker, Terraform, Git, GitHub Actions, CI/CD, REST APIs |
| AI & Machine Learning | PyTorch, Hugging Face Transformers, BERT, NLP, LLMs, RAG, LangGraph, Prompt Engineering, Model Evaluation |
| Databases & Storage | PostgreSQL, MySQL, MongoDB, Amazon Redshift, Parquet, JSON |
| Analytics & Visualization | Power BI, Tableau, Amazon QuickSight, Streamlit, R, Advanced Excel |

---

## 📫 Contact

[LinkedIn](https://www.linkedin.com/in/mmarias-1997) · [Email](mailto:mcharur1@gmail.com)
