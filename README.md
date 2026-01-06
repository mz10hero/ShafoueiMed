🇮🇶 Iraqi Medical AI

🧠 Mind Map (Textual)

Iraqi Medical AI
│
├── User Interface (UI)
│   ├── Web App (Gradio)
│   │   ├── Question input (Arabic / English)
│   │   ├── Answer display
│   │   ├── Iraqi drugs panel
│   │   └── Educational disclaimer
│   └── Future
│       ├── Mobile PWA
│       ├── Offline mode
│       └── Quiz / Exam mode
│
├── Backend (Python)
│   ├── FastAPI / Local functions
│   ├── Request handling
│   ├── Language detection
│   └── Connects UI ↔ AI Engine
│
├── AI Engine
│   ├── Base Model: Llama 3.1 8B Instruct
│   ├── Fine-tuning: Unsloth (LoRA)
│   ├── Prompt system
│   │   ├── Iraqi medical teaching style
│   │   ├── Arabic + English
│   │   └── Safety / educational rules
│   └── Answer generation
│
├── RAG System (Knowledge)
│   ├── Medical texts (notes, summaries)
│   ├── PubMed abstracts
│   ├── Embeddings (sentence-transformers)
│   ├── Vector DB (FAISS)
│   └── Context retrieval
│
├── Drug Database (Iraq-specific)
│   ├── JSON file
│   ├── Generic drug names
│   ├── Arabic names
│   ├── Iraqi brands
│   └── Availability info
│
├── External Services
│   ├── PubMed (NCBI E-utilities API)
│   └── Deep links (UpToDate – later)
│
└── Future Extensions
    ├── 3D Anatomy (Z-Anatomy)
    ├── Voice (Whisper)
    ├── User accounts
    └── University partnerships


---

📘 README.md

🇮🇶 Iraqi Medical AI Assistant

An educational medical AI assistant designed specifically for Iraqi medical students.
The system explains medical concepts clearly in Arabic and English, references PubMed research, and lists drugs available in Iraqi pharmacies.

> ⚠️ Educational use only. Not for diagnosis or treatment decisions.




---

🎯 Project Goals

Help Iraqi medical students understand pathophysiology & clinical concepts

Use localized drug information instead of US-only databases

Support Arabic + English naturally

Work with free & open-source tools



---

🧩 System Architecture

User
 ↓
Gradio Web UI
 ↓
Python Backend
 ↓
LLM (Llama 3.1)
 ↓
RAG (FAISS + Medical Texts)
 ↓
Iraqi Drug JSON + PubMed API


---

🛠️ Tech Stack

Layer	Tool	Purpose

Language	Python	Main development language
UI	Gradio	Fast web interface
Model	Llama 3.1 8B	Core AI reasoning
Fine-tuning	Unsloth (LoRA)	Faster + cheaper training
RAG	FAISS	Knowledge retrieval
Embeddings	sentence-transformers	Multilingual support
Drugs DB	JSON	Iraqi formulary
Research	PubMed API	Verified sources



---

📂 Project Structure

iraqi-medical-ai/
│
├── app.py                  # Web UI (Gradio)
├── model/
│   ├── load_model.py       # Load LLM
│   ├── prompts.py          # System prompts
│   └── generate.py         # Answer generation
│
├── rag/
│   ├── search.py           # FAISS search
│   └── data/
│       └── medical_texts.txt
│
├── drugs/
│   └── iraq_drugs.json     # Local drug database
│
├── pubmed/
│   └── fetch_pubmed.py     # PubMed API access
│
├── requirements.txt
└── README.md


---

🚀 How to Run (Local)

pip install -r requirements.txt
python app.py

Then open the local Gradio link in your browser.


---

📚 Data Sources

Medical explanations: Student notes, summaries, translations

Research: PubMed abstracts (NCBI E-utilities)

Drugs: Iraqi pharmacy / hospital lists (manual JSON)



---

🧪 Current Features (Beta)

Ask medical questions in Arabic or English

Clear pathophysiology explanations

Context from trusted medical texts

Iraqi drug availability display



---

🛣️ Roadmap

Month 1

Core Q&A

RAG integration

5–10 student testers


Month 2

Exam-style questions

Better Arabic


Month 3

Mobile PWA

Offline mode


Future

3D anatomy (Arabic/Kurdish)

Voice interaction

Official university use



---

🤝 Contributing

This project is built by and for Iraqi medical students.
Contributions in Arabic content, drug data, or testing feedback are welcome.


---

⚠️ Disclaimer

This software is for educational purposes only and does not replace professional medical judgment.


---

🇮🇶 Built to empower Iraqi medical education

تمام
