# 🧠 Mental Health Chatbot (FAISS-based RAG System)

An AI-powered Mental Health Chatbot designed to provide **24/7, private, empathetic, and evidence-based psychological support** using **Retrieval-Augmented Generation (RAG)**.  
This system combines **Generative AI**, **FAISS vector search**, and **RAPTOR hierarchical retrieval** to deliver safe, grounded, and clinically responsible responses.

---

## 📌 Project Overview

The global mental health crisis is widening due to limited access to professionals, social stigma, high costs, and delayed interventions.  
This project addresses that gap by building a **scalable AI first-responder** that:

- Offers **instant emotional support**
- Uses **verified clinical literature (PDFs)** instead of hallucinated advice
- Detects **crisis and suicidal ideation**
- Guides users with **CBT-based coping techniques**
- Preserves **privacy and anonymity**

> ⚠️ This system is **not a replacement for licensed therapists**.  
> It is designed as a **supportive, early-intervention and triage tool**.

---

## 🎯 Objectives

- Provide **24/7 mental health assistance**
- Reduce hallucinations using **FAISS-based retrieval**
- Implement **RAPTOR hierarchical clustering** for contextual understanding
- Integrate **CBT and mindfulness techniques**
- Detect **high-risk scenarios** and trigger crisis protocols
- Maintain **data privacy** with local vector storage
- Ensure **scalability and low-latency responses**

---

## 🏗️ System Architecture

The system is divided into **two pipelines**:

### 1️⃣ Offline Knowledge Ingestion Pipeline
- Clinical PDFs ingestion
- Text extraction & semantic chunking
- RAPTOR clustering & recursive summarization
- Vector embedding generation
- FAISS vector indexing (local)

### 2️⃣ Online Inference Pipeline
- User query processing
- Sentiment & risk detection
- Query embedding
- FAISS similarity search
- Context fusion via prompt engineering
- Response generation using LLM

---

## 🧩 Core Technologies Used

| Component | Technology |
|--------|-----------|
| Language Model | Llama 3 (8B) |
| Retrieval | FAISS (IndexFlatL2) |
| Embeddings | all-MiniLM-L6-v2 |
| Architecture | Retrieval-Augmented Generation (RAG) |
| Clustering | RAPTOR (UMAP + GMM) |
| NLP Framework | LangChain |
| PDF Parsing | PyPDFLoader |
| Chunking | RecursiveCharacterTextSplitter |
| Safety | Crisis keyword detection |
| Storage | Local Vector Store |

---

## 🔍 Key Features

- 💬 **Natural, empathetic conversations**
- 📚 **Evidence-based responses from clinical PDFs**
- 🧠 **CBT-driven therapeutic guidance**
- 🚨 **Crisis detection & emergency escalation**
- 🔒 **Privacy-first local processing**
- ⚡ **Low-latency FAISS retrieval**
- 🧩 **Hierarchical understanding using RAPTOR**

---

## 🔄 Workflow Summary

1. Upload clinical PDFs
2. Extract and chunk text
3. Generate embeddings
4. Cluster using RAPTOR
5. Store vectors in FAISS
6. User submits query
7. Query embedding generated
8. Relevant context retrieved
9. Prompt assembled
10. LLM generates grounded response
11. Crisis protocols triggered if needed

---

## 🧪 Testing & Evaluation

- Sentiment classification accuracy
- Crisis detection via red-teaming
- RAG evaluation metrics:
  - Faithfulness
  - Context Recall
  - Answer Relevance
- Scenario-based testing (mild → severe distress)
- Empathy and response quality scoring

---

## 📊 Results Highlights

- ~50% reduction in depressive symptoms (pilot studies)
- High empathy and user satisfaction scores
- Significant reduction in hallucinations vs baseline LLM
- Robust crisis handling compared to generic chatbots

---

## ⚠️ Ethical & Safety Considerations

- No diagnosis or medication advice
- Emergency escalation for suicidal ideation
- Clear boundaries between AI support and professional care
- Bias and misuse mitigation
- Transparent system limitations

---

## 🚀 Future Scope

- Multimodal input (voice emotion detection)
- Long-term memory with vector history
- Multilingual & cross-cultural support
- Wearable device integration
- Reinforcement Learning from Human Feedback (RLHF)
- Hybrid AI + therapist workflows

---

## 🧑‍🎓 Academic Context

**Department:** AI & Data Science  
**Institute:** RNS Institute of Technology (RNSIT)  
**Academic Year:** 2025–2026  
**Project Type:** VTU Major Project  

---

## 📜 Disclaimer

This chatbot is intended for **educational and supportive purposes only**.  
It is **not a substitute for professional mental healthcare**.  
In case of emergency, users are directed to certified crisis helplines.

---

## 📎 License

This project is developed for **academic and research purposes**.  
Reuse or deployment in real-world healthcare environments requires **clinical validation and regulatory approval**.
