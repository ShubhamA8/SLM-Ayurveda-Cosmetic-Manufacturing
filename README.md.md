# SLM for Ayurveda and Cosmetic Manufacturing

An AI-assisted, source-grounded research platform for retrieving, organizing, and analyzing Ayurvedic Granthas, formulation references, and pharmacopeial quality standards.

## Overview
Traditional Ayurvedic knowledge is spread across classical texts (Granthas), scanned books, research papers, and varying editions. This project combines a **Small Language Model (SLM)**, **Retrieval-Augmented Generation (RAG)**, **hybrid search (lexical + semantic)**, and a **structured Knowledge Graph** to deliver traceable, citation-backed answers with an **expert verification workflow**.

## Key Features
* **Document Ingestion & OCR:** Processes born-digital PDFs and scanned classical texts while preserving source metadata (title, edition, page, chapter, verse).
* **Hybrid Retrieval:** Combines keyword search (BM25) and semantic vector search (`pgvector`) with alias normalization for Sanskrit, botanical, and modern terminology.
* **Evidence-Bound Question Answering:** Generates structured answers strictly from retrieved passages with claim-level citation verification and abstention (`No evidence`) when support is insufficient.
* **Formulation Intelligence:** Organizes and compares documented ingredients (*Dravya*), formulations (*Yoga*), preparation methods, dosage forms, and indications (*Roga*).
* **Pharmacopeial Mapping:** Gated similarity mapping against modern standards (USP, IP, BP, BIS) as a reviewable decision-support aid.
* **Expert Verification:** Human-in-the-loop review workflow (Approve, Correct, Reject) with version history and audit logging.

## Proposed Tech Stack
* **Frontend:** React / Next.js
* **Backend:** Python, FastAPI (REST APIs)
* **Database & Search:** PostgreSQL, `pgvector`, Knowledge Graph
* **AI / NLP:** Sentence Transformers (Embeddings), RAG Pipeline, Small Language Model (SLM)
* **Document Processing:** PyMuPDF, Tesseract OCR
* **Deployment:** Docker

## Documentation
* [Stage I Project Report (DOCX)](docs/SLM_Ayurveda_Cosmetic_Stage_I_Project_Report.docx)
* [Stage I Presentation (PPTX)](docs/Final_sem_1_ppt.pptx)

## Team (B.E. Computer Engineering, 2026–27)
**Institution:** Trinity College of Engineering and Research (TCOER), Pune — Affiliated to Savitribai Phule Pune University (SPPU)  
**Guide:** Prof. Snehal Y. Kulkarni

* **Shubham Avhad**
* **Mayur Jadhav**
* **Sanket Burke**
* **Abhay Gogawale**

## Disclaimer
This platform is designed for research and reference support. It does not perform autonomous medical diagnosis, prescribe treatments, or automatically certify regulatory compliance or clinical equivalence.